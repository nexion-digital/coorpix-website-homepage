# MotionOps 2.0 — Build Plan
**Architecture, stack, roadmap, and the decisions that matter**

---

## 0. The one architectural decision everything hangs on

> **The AI never touches the database.**

Mo does not write SQL, does not mutate records, and does not have an "update anything" tool. Mo has exactly one power: **it calls typed Commands from a registry.**

Every Command is a first-class, versioned, deterministic object that declares:

```ts
interface Command<I, O> {
  id: string;                       // "job.schedule" — stable, versioned
  version: number;
  input: ZodSchema<I>;              // strict, validated, no free-form blobs
  actionClass: 'green' | 'yellow' | 'red';
  preview(input: I, ctx: Ctx): Promise<CanvasNode>;   // what the user sees BEFORE commit
  execute(input: I, ctx: Ctx): Promise<O>;
  compensate(output: O, ctx: Ctx): Promise<void>;     // the Undo. Mandatory.
  requiredPermissions: Permission[];
  idempotencyKey(input: I): string;
  describe(input: I): string;       // the Ledger line, in plain English
}
```

Consequences — all of them load-bearing:

1. **The business logic is deterministic software, not model output.** Invoice totals are computed by code that has unit tests, not by a language model. The model decides *which* command and *with what arguments*; the command decides *what actually happens*.
2. **Undo is guaranteed, not best-effort.** A command without a `compensate` doesn't ship.
3. **Preview is free.** The same code path renders the confirmation card and does the work.
4. **Permissions are enforced at the boundary**, not in the prompt. A tech asking Mo to run payroll gets refused by the permission system, not by the model's judgment.
5. **The Ledger writes itself** from `describe()`.
6. **The whole product is testable without a model in the loop** — and the model layer is testable against a fixed command registry.
7. **Records (the structured UI) and Mo call the same commands.** One implementation, two front doors. No drift.

Everything below is in service of this.

---

## 1. System architecture

```
┌───────────────────────────────────────────────────────────────────────┐
│  CLIENTS                                                              │
│  Web (React/Next)        Mobile (React Native)      Customer portal   │
│  Mo rail + Canvas        Voice-first + offline      Self-serve        │
└──────────────┬────────────────────┬───────────────────────────────────┘
               │ WebSocket + REST   │ WebRTC (voice) + sync protocol
┌──────────────▼────────────────────▼───────────────────────────────────┐
│  EDGE / GATEWAY — auth, tenant routing, rate limit, idempotency        │
└──────────────┬────────────────────────────────────────────────────────┘
               │
┌──────────────▼────────────────────────────────────────────────────────┐
│  AGENT RUNTIME                                                        │
│  ┌─────────────┐ ┌──────────────┐ ┌───────────┐ ┌──────────────────┐  │
│  │ Turn        │ │ Planner      │ │ Policy    │ │ Canvas           │  │
│  │ orchestrator│ │ (Opus 5)     │ │ engine    │ │ composer         │  │
│  │ + streaming │ │ Router/extract│ │ green/    │ │ typed component  │  │
│  │             │ │ (Haiku 4.5)  │ │ yellow/red│ │ tree             │  │
│  └─────────────┘ └──────────────┘ └───────────┘ └──────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │ Context assembler: business rules · entity resolution ·          │ │
│  │ recent turns · RAG over history/price book · role + permissions  │ │
│  └──────────────────────────────────────────────────────────────────┘ │
└──────────────┬────────────────────────────────────────────────────────┘
               │  ONLY via Command Registry
┌──────────────▼────────────────────────────────────────────────────────┐
│  COMMAND REGISTRY  (≈180 typed commands, the entire product surface)   │
└──────────────┬────────────────────────────────────────────────────────┘
               │
┌──────────────▼────────────────────────────────────────────────────────┐
│  DOMAIN CORE — ordinary, boring, well-tested business logic            │
│  CRM · Scheduling · Pricing · Work orders · Billing · Payroll ·        │
│  Inventory · Agreements · Costing · Reporting                          │
└──────────────┬────────────────────────────────────────────────────────┘
               │
┌──────────────▼────────────────────────────────────────────────────────┐
│  DATA — Postgres (RLS per tenant) · Event log/Ledger · pgvector ·      │
│  Redis · S3 (media, recordings, documents)                            │
└──────────────┬────────────────────────────────────────────────────────┘
               │
┌──────────────▼────────────────────────────────────────────────────────┐
│  CHANNELS & INTEGRATIONS                                              │
│  Telephony/SMS · Email · Web chat · Payments · Accounting · Payroll ·  │
│  Suppliers · Maps/traffic · Financing · Review platforms              │
└───────────────────────────────────────────────────────────────────────┘
```

### 1.1 Agent runtime — turn lifecycle

```
1. CAPTURE      voice (streamed) or text; ASR confidence attached per span
2. RESOLVE      entity resolution BEFORE planning: "the Petersons" → customer_8821
                (ambiguity → clarify immediately, don't plan on a guess)
3. PLAN         model emits: [{command, args, rationale}] — a plan, not prose
4. GATE         policy engine: permissions + action class + confidence threshold
                  green  → execute
                  yellow → preview, await one-tap
                  red    → preview + read-back + explicit confirm
5. EXECUTE      commands run, idempotent, transactional per plan step
6. RENDER       Canvas composer streams a typed component tree
7. LOG          Ledger entry with input, transcript span, confidence, actor, undo token
8. LEARN        corrections captured as candidate business rules (never silent)
```

**Latency budget** (perceived-response target **< 500ms**):
- ASR partial → intent classification (Haiku 4.5): ~120ms
- Green-path optimistic execution starts before planning completes
- Mo starts *speaking/streaming* the acknowledgement while the plan resolves
- Canvas streams progressively (skeleton → data)
- Voice: sub-150ms barge-in cancellation, 200–450ms turn gap

### 1.2 Model strategy

| Job | Model | Why |
|---|---|---|
| Intent classification, entity extraction, routing, transcript cleanup, form filling from speech | **Haiku 4.5** | Cheap, fast, runs on every utterance and every inbound message |
| Planning, multi-step reasoning, ambiguity resolution, analysis ("why is margin down"), proposal drafting, conversation with customers | **Claude Opus 5** | Quality where a mistake is expensive |
| Real-time voice conversation | Speech-to-speech realtime layer + **parallel high-accuracy ASR** for the transcript-of-record | Latency needs S2S; the Ledger needs an accurate transcript. Never use the low-latency transcript for a 🔴 command. |

**Prompt-caching** the business rules + price book + role context per tenant is a major cost lever — the stable prefix is large and reused on every turn.

### 1.3 Canvas — generative UI, safely

The model **does not emit HTML or JSX**. It emits a typed component tree against a server-owned registry:

```json
{ "type": "DispatchBoard", "props": { "date": "2026-09-24", "techIds": ["..."], "editable": true } }
{ "type": "InvoicePreview", "props": { "invoiceId": "inv_...", "flags": [{"lineId":"...","reason":"inferred from materials log"}] } }
```

Why this matters:
- **Security** — no injected markup, no XSS surface from model output.
- **Consistency** — every invoice preview looks the same, every time.
- **Performance** — components are real, optimized, offline-capable React components.
- **Testability** — the composer's output is a JSON tree you can snapshot-test.
- **Design control** — a designer owns the component library; the model owns composition only.

Registry v1 ≈ 40 components: `DispatchBoard`, `JobCard`, `CustomerCard`, `EquipmentCard`, `EstimateBuilder`, `GBBOptions`, `InvoicePreview`, `PaymentSheet`, `ARTable`, `MarginCard`, `TimesheetGrid`, `RouteMap`, `MessageThread`, `PhotoStrip`, `FormRenderer`, `Chart`, `ConfirmCard`, `RuleCard`, `DiffView`, …

### 1.4 Offline & sync (mobile)

Event-sourced outbox, not naive last-write-wins.

- **Local store**: SQLite. Reads are always local; the app never blocks on network.
- **Writes**: every mutation is a local command invocation → appended to a durable outbox with an idempotency key, applied optimistically to local state.
- **Sync**: on reconnect, wait 2–5s for the radio to settle, then batch-push the outbox; server replays commands idempotently; deltas stream back.
- **Conflict policy is per-entity and explicit** (this is a product decision, not a technical default):
  - Notes, photos, materials, time entries → **append-only**, never conflict
  - Job status → **state machine**, illegal transitions surface to a human
  - Money fields → **server authoritative**, client shows "pending"
  - Assignment/schedule → **last-write-wins with a visible diff** and a Ledger entry
- **Offline Mo**: on-device ASR + a small on-device intent classifier covers the ~15 commands a tech needs offline (status, time, materials, photos, notes, signature). Anything else queues with an honest *"I'll do that when you're back on signal."*

### 1.5 Memory and business rules

Two distinct mechanisms — conflating them is how assistants become unpredictable.

**Business rules (explicit, structured, user-visible).** "Never book past 4pm Friday." "Diagnostic is $89, waived on repair." "Luis doesn't do commercial." Stored as structured records, rendered as a plain-language list the owner can read and edit, injected as cached context. **Every rule Mo learns is shown to the user when it's created.** Nothing is learned in secret.

**Retrieval (implicit).** Customer history, past jobs on this property, similar jobs for pricing, price book entries, documents — pgvector + structured filters. Retrieved per turn, never "remembered."

There is no fine-tuning on customer data in v1. It's a liability and a support nightmare ("why did it do that?" must always be answerable).

---

## 2. Data model — core entities

```
Organization ─┬─ User (role: owner|office|tech|sales|bookkeeper)
              ├─ BusinessRule            ← the conversational config layer
              ├─ Customer ──┬─ Property ──┬─ Equipment (serial, warranty, history)
              │             │             └─ PropertyNote (gate code, dog, parking)
              │             └─ Agreement (membership) ── RecurringVisit
              ├─ Request (lead) ── Job ──┬─ Appointment (tech, window, status)
              │                          ├─ WorkOrder ──┬─ TimeEntry (payroll vs job time)
              │                          │              ├─ MaterialUse → InventoryTxn
              │                          │              ├─ FormResponse
              │                          │              └─ Media (photo/video/audio)
              │                          ├─ Estimate ──┬─ Option (good/better/best)
              │                          │             └─ Signature
              │                          ├─ ChangeOrder ── Signature
              │                          ├─ Invoice ──┬─ LineItem
              │                          │            └─ Payment (card/ACH/financing)
              │                          └─ JobCost (rollup: rev, labor, mat, OH, margin)
              ├─ PriceBookItem (flat-rate task: labor + materials + markup + media)
              ├─ InventoryLocation (warehouse | truck:tech_id) ── StockLevel
              ├─ PurchaseOrder ── Vendor
              ├─ Conversation (per customer) ── Message (call|sms|email|chat|voicemail)
              │                                   └─ Transcript + extracted entities
              └─ LedgerEntry (actor, command, input, diff, confidence, undo_token)
```

**Two non-obvious modeling calls:**

1. **`Conversation` is a first-class entity, peer to `Job`.** In incumbents, messages are a tab on a record. Here, conversation is where the business actually happens — it needs its own indexing, retrieval and lifecycle.
2. **`LedgerEntry` is immutable and append-only, and *every* mutation writes one** — whether it came from Mo, from the Records UI, or from an integration. It's the audit log, the undo stack, the debugging tool and the "why did it do that" answer, in one table.

---

## 3. Stack

| Layer | Choice | Rationale |
|---|---|---|
| Monorepo | TypeScript, Turborepo | One language across web/mobile/server; share the command registry types end-to-end — this is the big win |
| Web | Next.js (App Router) + React + Tailwind | Streaming UI, server components for Records, fast Canvas rendering |
| Mobile | React Native (Expo, dev client) | One codebase, native modules where needed. Native audio + SQLite modules; ~85% shared logic with web |
| API | Node + Fastify, tRPC for typed client calls | Type safety from command → client with zero codegen drift |
| DB | Postgres + row-level security per tenant | Multi-tenant safety at the database, not in app code |
| ORM | Drizzle | Explicit SQL, no magic, good migrations |
| Vector | pgvector | One database. Don't add a vector store until Postgres actually hurts |
| Cache/queue | Redis + BullMQ | Jobs, schedulers, ambient watchers |
| Realtime | WebSocket (app state) + WebRTC via LiveKit (voice) | LiveKit handles echo cancellation, barge-in, transport |
| Voice | Realtime speech-to-speech + parallel accurate ASR | Latency and accuracy are different problems; solve separately |
| Models | Claude Opus 5 (plan/reason) + Haiku 4.5 (classify/extract) | Cost/latency split; prompt caching on tenant context |
| Telephony/SMS | Twilio (+ 10DLC brand & campaign registration built into onboarding) | Carriers block unregistered A2P traffic — this must be in the signup flow, not a support ticket |
| Payments | Stripe (+ Terminal for tap-to-pay, ACH, financing partner) | PCI scope stays out of our servers |
| Accounting | QuickBooks Online first, Xero second | QBO is non-negotiable for this market |
| Maps | Mapbox + a traffic-aware routing engine | Route optimization with time windows |
| Storage | S3 + CloudFront | Media, recordings, signed documents |
| Observability | OpenTelemetry + a model-eval harness (§5) | Trace every turn: transcript → plan → commands → outcome |

---

## 4. Roadmap

Six phases. Each has a **gate** — a condition that must be true before the next phase starts. No phase ships on a date alone.

### Phase 0 — Foundations *(6 weeks)*
- Command registry framework: types, policy engine, preview/execute/compensate contract, Ledger
- Domain core for the spine: Customer, Property, Job, Appointment, WorkOrder, Invoice, Payment
- Auth, multi-tenant RLS, roles and permissions
- Canvas component library v1 (12 components) + composer
- Turn orchestrator with text input only — **no voice yet**
- **Gate:** 25 commands live; every one has preview + undo + tests; Records UI and Mo both drive them.

### Phase 1 — Mo can run a day *(8 weeks)*
- Full scheduling & dispatch (board, drag-drop, recurring, capacity, skills)
- Estimates with price book and Good/Better/Best; proposals with e-sign; change orders
- Invoicing, payments, deposits
- Work orders: forms, photos, materials, time
- Web app: Mo rail + Canvas + Records
- Ledger UI with undo; autonomy dial
- **Gate:** an internal operator runs a simulated 10-tech day entirely through Mo, faster than through the Records UI.

### Phase 2 — Voice and the field *(8 weeks)*
- Mobile app: Tech Mo, offline-first, truck mode, wake word, push-to-talk
- Real-time voice on web and mobile, barge-in, semantic turn detection
- Spanish/English simultaneous
- Offline command subset + outbox sync
- On-site: signature, photos, materials, time, checklists — all by voice
- **Gate:** a real technician completes a full job offline, by voice, with gloves on, in a mechanical room. Measured against their current app.

### Phase 3 — Channels and ambient *(8 weeks)*
- Telephony: inbound answering, triage, booking; 10DLC registration in onboarding
- Two-way SMS, email, web chat, voicemail → one thread per customer
- Customer Mo: booking, confirmations, On-My-Way with photo + live ETA, review requests
- Ambient watchers: board imbalance, stale quotes, AR aging, callback patterns, membership renewals
- Morning brief + end-of-day close
- **Gate:** Mo answers 100% of after-hours calls for 5 pilot shops for 30 days with zero booking errors that reach a truck.

### Phase 4 — The full back office *(10 weeks)*
- Memberships/agreements with recurring billing and auto-generated PM visits
- Inventory: truck stock, warehouse, POs, vendors, receiving
- Timesheets → payroll prep, cost codes, OT, commissions
- Job costing and the reporting layer
- QuickBooks sync, payroll integration
- HR docs, certification/license expiry
- **Gate:** a pilot shop's bookkeeper closes a full month in MotionOps 2.0 and signs off on the books.

### Phase 5 — Onboarding, migration, scale *(8 weeks)*
- The Understudy: intake interview, shadow mode, autonomy promotion
- Migration from Jobber, Housecall Pro, ServiceTitan, QuickBooks, CSV
- Marketing: campaigns, segments, attribution, reviews
- Customer portal
- Performance, cost optimization, SOC 2 Type I
- **Gate:** a new shop goes from signup to first booked job in under 60 minutes, unassisted, and to full autonomy in 30 days.

**Total: ~48 weeks to a complete product.** A demonstrable, sellable version exists at the end of Phase 2 (~22 weeks).

### Parallel track: pilot program
Recruit **5 design partners at Phase 0** — ideally 2 solo/small, 2 in the 5–15 tech range, 1 at 25+. Weekly sessions. They get free-for-life pricing. Their corrections are the single highest-value input to the product. **Do not build Phase 3 ambient features without real conversation data from real shops.**

---

## 5. Quality, evals and the "never" list

A conversational product without an eval harness is a product you cannot safely change. This is infrastructure, built in Phase 0.

**The golden set.** A growing corpus of real utterances (from pilots, from support, from the field) annotated with the correct plan. Every one runs on every deploy.
- Start: 200 utterances. Target: 5,000+ by Phase 5.
- Categories: clean intent · ambiguous · multi-step · noisy transcript · Spanish · adversarial ("delete everything") · permission violations · **money-class precision**

**Metrics that gate a release:**

| Metric | Target |
|---|---|
| Intent accuracy (top-1 command) | > 97% |
| Argument extraction F1 | > 95% |
| 🔴 money-class argument accuracy | **100% on the golden set — a regression blocks the release, no exceptions** |
| Unnecessary clarification rate | < 8% |
| Time-to-first-token | < 400ms p50, < 900ms p95 |
| Turn completion (task done, no fallback to Records) | > 90% |
| Undo rate | < 2% of committed actions (high undo = bad planning) |

**The never list — hard-coded refusals, enforced in the policy engine, not the prompt:**
1. Never execute a 🔴 command without explicit human confirmation in the same session.
2. Never send a customer message outside consent + quiet hours.
3. Never take a financial action from a transcript below the confidence threshold — re-ask.
4. Never delete a record; always soft-delete with restore.
5. Never act across tenants. RLS + command-level tenant assertion.
6. Never infer a price not derivable from the price book or a historical job — say "I don't have a price for that."
7. Never change a business rule without showing the user the new rule.

---

## 6. Security & compliance

| Area | Approach |
|---|---|
| **Tenancy** | Postgres RLS + tenant assertion in every command. Cross-tenant access is a build-breaking test. |
| **Permissions** | Role-based, enforced in the policy engine before the command runs. The model's plan is a *request*, not an authorization. |
| **Payments** | Stripe-hosted; card data never touches our servers. PCI SAQ-A scope. |
| **SMS/voice** | A2P 10DLC brand + campaign registration inside onboarding (carriers block unregistered traffic). Consent state per contact per channel. STOP/HELP handled at the gateway. Quiet hours 8am–9pm local, enforced in the command, not the prompt. State mini-TCPA rules (FL, TX SB 140) configured per service area. |
| **Call recording** | Two-party consent states handled with an announcement; per-state config; recordings encrypted, retention configurable. |
| **PII in transcripts** | Redaction before any model call that doesn't need it; encryption at rest; per-tenant deletion honors transcripts and vectors. |
| **E-signature** | ESIGN/UETA-compliant: intent, consent, attribution, tamper-evident audit trail, signed PDF copy. |
| **Model data** | No training on customer data. Documented, and put in the contract — this market will ask. |
| **Certification** | SOC 2 Type I by Phase 5, Type II within 12 months. Required to sell above ~25 techs. |

---

## 7. Success metrics

**Product health**
- % of tasks completed through Mo vs. Records (target > 80% by day 30 — this is *the* thesis metric)
- Median time from utterance to committed action
- Autonomy level attained per category at day 7 / 30 / 90
- Corrections per 100 actions, trending down

**Customer outcomes** (these are the case-study numbers, and they're benchmarked against the research):
- Missed calls → target 0 (ServiceTitan's Contact Center Pro cites −60%)
- Hours/week of admin eliminated (baseline at onboarding, re-measured at day 60)
- Time from job complete → invoice sent (target < 15 min; industry norm is ~2 days)
- Average ticket lift from GBB presentation (benchmark: +18–40%)
- DSO reduction
- Quote close rate

**Business**
- Signup → first booked job: **< 60 minutes**
- 30-day activation (job booked + invoice sent + payment collected through Mo)
- Logo retention, NRR — and the anti-metric: **support tickets containing "how do I"** should fall toward zero. If people are asking how to use it, the thesis is failing.

---

## 8. Open decisions

These need a call before Phase 1 locks.

1. **Pricing model.** Per-business with a job/revenue-based tier is the strategically correct answer (§10.2 of the concept) but it changes unit economics — AI cost scales with usage while price scales with the customer's volume. Needs a cost model per job processed before committing.
2. **Voice provider.** Build on a realtime S2S API vs. compose STT+LLM+TTS ourselves. S2S is faster to ship and lower latency; composed gives control over the transcript-of-record and cost. **Recommendation: S2S for the conversation, independent ASR for the record, from day one.**
3. **Trade breadth at launch.** MotionOps 1.0 serves a wide set (HVAC, plumbing, electrical, landscaping, cleaning, remodeling). The price book and job model differ meaningfully between *service* trades and *project* trades. **Recommendation: launch 2.0 on HVAC + plumbing + electrical** (where the emergency/service loop is tightest and the missed-call pain is most expensive), then widen.
4. **Migration depth.** Full history import is a huge trust win and a large engineering cost. Decide whether Phase 5 imports everything or just open work + customers.
5. **Native mobile vs. React Native.** RN is the recommendation for velocity, but audio quality, wake word and offline reliability in a mechanical room are exactly where RN hurts. **Mitigation: native audio and sync modules behind an RN surface.** Revisit at Phase 2 gate with real device data.
6. **Does Mo ever talk to the customer as itself?** Recommendation: Customer Mo is branded as the company and discloses it's an assistant when asked. Never impersonates a named human. This is both an ethics call and, increasingly, a legal one.
