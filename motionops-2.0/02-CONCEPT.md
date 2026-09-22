# MotionOps 2.0 — Concept
### Field service management, reimagined as a conversation

**One line:** MotionOps 2.0 replaces the field service *app* with a field service *coworker* — an AI office manager you talk to, that runs the business behind you and shows you exactly what it did.

**The promise to a contractor:** *"You already know how to run your business. Stop learning software. Just say it."*

---

## 1. The premise

Contractors have always run their business by talking to a person: the office manager. She books the call, moves the board, texts the customer, closes the ticket, sends the invoice, chases the money, and knows that the Petersons have a dog and a side gate.

Software's contribution to this industry was to replace her with a form.

Every incumbent — Jobber, Housecall Pro, ServiceTitan — has spent 2025–2026 bolting AI *onto* that form. A receptionist that answers the phone. A copilot that drafts a quote. An optimizer that reshuffles routes. All real, all valuable, and all standing *next to* an application the human still has to drive.

MotionOps 2.0 takes the obvious next step that none of them can take without invalidating their own product:

> **The conversation is the application.**

---

## 2. Meet Mo

**Mo** is the AI office manager. Not a chatbot in a corner — the product itself.

- **You talk, Mo works.** "Book the Hendersons for Thursday morning, no heat, send Dave." Done. Customer texted, tech notified, board updated, job created with the right service type.
- **Mo works when you're not talking.** Answers the phone at 9pm. Watches the AR bucket. Notices Thursday is overbooked and Friday is empty. Notices a quote has sat unsigned for six days.
- **Mo shows its work.** Every action Mo takes is a line in the Ledger, with an undo button next to it.
- **Mo has a boss.** You set how much rope it gets, per action class, and you can pull it back at any time.

**Why a name matters:** you can't say "hey, field service management platform." You can say "Hey Mo." The name is the wake word, the mental model, and the thing a crew of twelve actually refers to in the truck. It also sets the correct expectation — a *colleague* who is sometimes wrong and always correctable — rather than a *system* that is assumed infallible.

**Mo's personality brief:** competent, fast, unbothered, never chirpy. Talks like the best office manager you ever had — the one who says "already did it" and "you sure? that's below your usual margin." Zero corporate filler. Answers in one sentence when one sentence is enough.

---

## 3. The five surfaces

Conversation-first does **not** mean conversation-only. That distinction is the whole product. A bookkeeper will not reconcile the year in a chat window, and a dispatcher looking at a blown-up Tuesday needs to *see* the board.

MotionOps 2.0 has exactly five surfaces. Every one of them is reachable by talking.

### 3.1 **Mo** — the conversation
The permanent home. Text or voice. On mobile it's the whole app; on web it's the left rail that never goes away. This is where intent enters the system.

### 3.2 **Canvas** — generative UI
Mo's answers are not walls of text. They **materialize as live, interactive objects** in the conversation:

- "Show me tomorrow" → the actual dispatch board renders inline, draggable, with unassigned jobs on the side.
- "How'd we do on the Miller job?" → a job-costing card with revenue, labor, materials and margin, expandable.
- "Build a quote for a 3-ton changeout" → a real Good/Better/Best proposal, editable in place, with a Send button.
- "Who owes us money?" → an AR aging table you can act on row by row.

The Canvas is the answer to *"isn't chat a worse UI than a dashboard?"* — **Mo assembles the dashboard you needed, for the question you asked, and throws it away after.** No navigation, no menus, no thirty screens you never open. The UI is generated per-intent, not pre-built per-feature.

### 3.3 **Ledger** — what Mo did
A chronological, filterable record of every action Mo took: what it heard, what it decided, what it changed, what it sent, and whether a human approved it. Every entry has **Undo**. This is the single most important trust artifact in the product — the agentic-UX research is unanimous that a visible action history plus reversibility is the closest thing to a universal trust mechanism.

It doubles as the compliance and audit log, and as the answer to a bookkeeper's "why does this invoice say that."

### 3.4 **Records** — the structured world
Customers, properties, equipment, jobs, estimates, invoices, price book, inventory, timesheets, reports. Ordinary, fast, well-built screens. Mo is the front door; Records is the filing cabinet you can always open. It exists because:
- Bookkeepers and accountants need it.
- Bulk work (reconciling 200 invoices) is genuinely better with a table.
- **Nobody trusts a system they can't look inside.**

### 3.5 **Channels** — the outside world
Every customer conversation in one thread per customer: calls (recorded + transcribed), SMS, email, web chat, voicemail, online booking. Mo participates here directly — it *is* the receptionist — and everything it hears becomes structured data on the job.

This is where the Emitto acquisition lands: Channels is the substrate that makes ambient intelligence possible.

---

## 4. The interaction grammar

Every single thing in MotionOps 2.0 follows the same six-step spine. Learn it once, and you know the whole product.

```
UTTERANCE  →  INTENT  →  PLAN  →  PREVIEW  →  COMMIT  →  LEDGER
  "..."       what you    what     what it       do it     with
              want        it'll    changes,                undo
                          do       before it
                                   happens
```

**Example — money-class action:**

> **Owner:** "Invoice the Petersons for today and add the surge protector."
>
> **Mo:** Peterson — panel upgrade, completed 2:40pm by Luis.
> *[Canvas: invoice preview]*
> Labor 3.5h · $525 · Materials $310 · Surge protector (SP-200) $189
> **Total $1,024.00**
> Surge protector wasn't on the work order — Luis logged it in materials at 1:12pm. Included it.
> **[Send to Peterson]  [Edit]  [Cancel]**

Note what happened: Mo did the work, showed the numbers, **flagged the one thing it inferred**, and stopped before the irreversible step. It did not ask four clarifying questions. It did not require a form.

---

## 5. The trust model

This is where conversational products die. Ours is built on four mechanisms.

### 5.1 Three action classes

| Class | Examples | Behavior |
|---|---|---|
| 🟢 **Green — just do it** | Notes, statuses, tags, drafts, internal reminders, searches, "on my way" prep, photo filing, transcription | Executes immediately. Logged. Undoable. Never asks. |
| 🟡 **Yellow — preview and confirm** | Anything that leaves the building or moves a person: customer texts/emails, schedule changes, dispatch reassignment, quote sends, booking a slot | One-tap confirm with a preview. Batch-confirmable. Autonomy dial can promote these to Green per-category. |
| 🔴 **Red — read it back** | Money, contracts, payroll, deletions: invoices, payments, refunds, price changes, payroll submission, contract/change-order sends, deleting records | Explicit confirmation with **the numbers read back out loud in voice mode**. Never auto-executes regardless of autonomy setting. Requires the human's identity, not just their device. |

Money is never Green. Ever. An AI that mishears "fourteen" as "forty" on an invoice loses the account permanently — and in a rooftop-unit environment, it *will* mishear.

### 5.2 The autonomy dial
A **primary UI element**, not a buried setting. Four positions, adjustable per category:

**Ask me everything** → **Draft and wait** → **Do it and tell me** → **Handle it**

A new customer starts at "Draft and wait." Mo earns its way up, per category, and the product *tells you* when it's earned it: *"I've drafted 40 on-my-way texts and you've approved all 40. Want me to just send them?"*

### 3-second rule: **Undo is always one tap, always visible, for 30 seconds after any action, and forever in the Ledger.**

### 5.3 Confirm, don't guess
When confidence is low — noise, ambiguity, a name that matches two customers — Mo **stops and asks**, in one short question. Silently guessing is the cardinal sin. On the flip side: when Mo *is* confident, it does not ask permission for Green actions. Over-confirming is how assistants become slower than the form they replaced.

### 5.4 Mo says what it doesn't know
"I don't have a warranty date on that unit." "Two customers named Johnson — which one?" "That quote is 30% below your usual margin on that job type — still send it?"

---

## 6. Ambient intelligence — the real unlock

Reactive assistance (you ask, it does) is table stakes and every competitor has it. The step change is that **a real office manager doesn't wait to be asked.**

Mo continuously watches the Channels and the operational state, and surfaces work:

**From conversations:**
- A tech's voice note — *"gonna need a new blower motor, it's a Trane XR14, I'll come back Thursday"* — becomes: equipment record updated, part looked up and priced, return visit drafted for Thursday, customer text drafted.
- A customer replies "sounds good" to a quote → Mo recognizes approval, drafts the job, proposes a slot.
- An inbound call at 8:40pm → Mo answers, triages, books, and the board is updated before the owner wakes up.
- A customer texts a photo of a leaking water heater → Mo reads the nameplate from the photo, pulls warranty status, tells the tech what to load.

**From operational state:**
- "Thursday's got 11 jobs and Friday has 3. Want me to move the two maintenances?"
- "Quote #1043 to Reyes has been sitting 6 days. Your close rate on follow-ups at day 7 is 40%. Send the nudge?"
- "Dave's third callback this month is at the same address. Want to look at it?"
- "You're at 62% billable utilization this week. Usually 74%."
- "38 memberships renew in the next 90 days. 12 haven't had their fall visit."

**The morning brief** (7:00am, voice while driving) and the **end-of-day close** (jobs to invoice, timesheets to approve, tomorrow's risks) are the two recurring moments that make Mo feel like staff rather than software.

---

## 7. Mo is a different colleague to each person

Same brain, same data, different defaults, permissions and personality.

### 7.1 Owner Mo — *"How's the business?"*
Mobile-first, voice-heavy, often in a truck. Optimized for **questions and decisions**, not data entry.
- "How'd we do this week?" → revenue, margin, close rate, utilization vs. last week.
- "Why is HVAC margin down?" → Mo actually digs: job costing by type, the three jobs that dragged it, materials variance.
- "Can we take on a Friday emergency?" → capacity answer with the trade-off named.
- Approvals arrive as one-tap cards: payroll, discounts over threshold, big quotes.

### 7.2 Office Mo — *"Get through the day"*
Desktop, keyboard-first, high throughput. This person is doing 200 small things.
- Handles the board, the AR, the confirmations, the supply-house calls.
- **Batch conversation**: "Send all four of tomorrow's confirmations" → one preview, one confirm.
- The Canvas does the heavy lifting here — dispatch board, AR table, invoice queue — but every one of them arrives because someone *asked*, not because they navigated.

### 7.3 Tech Mo — *"Don't make me type"*
Phone in a pocket, gloves on, noisy, offline half the time. Voice-first with a large-target touch fallback.
- **Truck mode**: wake-word, fully hands-free, reads the next job, the history, the gate code, the equipment.
- "I'm done" → work order closed, time stopped, photos attached, customer notified, invoice drafted for the office.
- "Add two hours and a capacitor" → materials and labor on the job, priced from the price book.
- "What's the history on this unit?" → last three visits, spoken, in four seconds.
- **Speaks Spanish to the tech and English to the customer, on the same job.** Not a locale setting — simultaneous.
- Everything works offline; syncs when it can.

### 7.4 Customer Mo — *the front desk that never sleeps*
Answers the phone, texts, books, confirms, sends "on my way" with the tech's photo and live ETA, follows up, asks for the review, takes payment. Branded as the company, not as MotionOps. Configurable hours, tone, pricing rules and booking rules. Escalates to a human when it should, and says so.

---

## 8. Capability map — every FSM feature, expressed conversationally

This is the parity contract: **everything MotionOps 1.0 and the incumbents do, MotionOps 2.0 does — by being told.**

| Capability | You say | Mo does | Canvas shows |
|---|---|---|---|
| **Customer / property** | "New customer, Sarah Kim, 1420 Oak, gate code 4471, has a dog" | Creates customer + property + notes | Customer card |
| **Equipment / assets** | "Log the unit — Trane XR14, serial 8829B, installed 2019" | Creates asset, pulls warranty window, links to property | Equipment card + warranty status |
| **Intake — call** | *(phone rings)* | Answers, triages, qualifies, books, attributes to lead source | New job on the board + call transcript |
| **Intake — booking** | *(customer books online)* | Validates against real capacity and skills | Confirmed slot |
| **Estimate / price book** | "Quote a 3-ton changeout, good-better-best" | Builds 3 options from the price book with photos and financing | Editable GBB proposal |
| **Proposal + e-sign** | "Send it to Sarah for signature" | 🔴 reads back the totals, then sends contract with e-sign | Proposal preview + signature status |
| **Change order** | "Job grew — add the return duct, $840" | Drafts change order with photo evidence, routes for signature | Change order card |
| **Schedule** | "Book Thursday morning, send Dave" | Checks skills, license, capacity, drive time; books | Board with the new slot |
| **Dispatch / rebalance** | "Tuesday blew up, fix it" | Proposes a re-plan with trade-offs named | Before/after board diff |
| **Routing** | "What's the best order for Luis today?" | Optimizes with time windows and traffic | Map + sequence |
| **Recurring / PM** | "Set them up on the twice-a-year plan" | Creates agreement, auto-generates PM visits, sets renewal workflow | Membership card |
| **Field execution** | "Starting the Peterson job" | Clocks in to the job + cost code, opens work order | Work order |
| **Forms / checklists** | *(speaks the diagnostic)* | Fills the conditional form from speech | Completed form |
| **Photos** | *(takes photos)* | Files to the job, reads nameplates, tags before/after | Photo strip |
| **Materials** | "Used a 45/5 capacitor and 10 feet of lineset" | Deducts from truck stock, prices, adds to job | Materials list |
| **Purchase order** | "Order two blower motors from Ferguson" | 🟡 drafts PO to preferred vendor | PO preview |
| **Time / payroll** | "Clock the crew out" | Stops time, splits payroll vs. job time, flags OT | Timesheet |
| | "Run payroll" | 🔴 reads back totals per person, then submits | Payroll summary |
| **Invoice** | "Invoice it" | Builds from the work order, flags anything inferred | Invoice preview |
| **Payment** | "Take a card" | 🔴 tap-to-pay in field, or sends a pay link | Payment status |
| **Deposits / progress** | "50% deposit, rest on completion" | Sets the billing schedule | Schedule card |
| **AR** | "Who's overdue?" | Aging by bucket, with one-tap chase per row | AR table |
| **Job costing** | "Did we make money on Miller?" | Revenue − labor − materials − overhead, vs. job-type benchmark | Margin card |
| **Comms** | "Tell her I'm 20 out" | Sends On-My-Way with photo + live ETA | Thread |
| **Reviews** | *(job closes)* | Fires review request 2h later, routes and monitors | Review status |
| **Marketing** | "Text everyone who hasn't had a tune-up since spring" | 🔴 segments, checks consent + quiet hours, drafts campaign | Segment + preview |
| **Inventory** | "What's on Luis's truck?" | Truck as a stocking location, reorder alerts | Stock list |
| **Reporting** | "Revenue by job type, last quarter, vs. the one before" | Generates the analysis | Chart + table |
| **HR / docs** | "Dave's EPA cert expires when?" | Tracks certs and license expiry, warns ahead | Doc card |
| **Setup / migration** | "Import everything from Jobber" | Runs the migration, reports conflicts conversationally | Import summary |
| **Configuration** | "Never book me past 4 on Fridays" | Writes a business rule, permanently | Rule card |

**That last row is the sleeper feature.** In incumbents, configuration is a settings maze nobody finishes. In MotionOps 2.0, *every preference is stated once, in a sentence, and remembered forever.* The business's operating rules accumulate as plain language — readable, editable, and auditable in one list.

---

## 9. Onboarding: the Understudy

Implementation churn is the #1 reason FSM deals die — the gap between demo and daily use. So onboarding is a conversation, and Mo starts as an **understudy**, not a replacement.

**Day 0 — the intake interview (20 minutes, spoken).**
Mo asks what a new office manager would ask: What trades? How many techs? What do you charge for a diagnostic? Do you do flat rate or T&M? What's your service area? Who takes the after-hours calls? Any customers I should know about? — and **writes the business rules as it goes**, showing them to you.

**Day 0 — migration.** "Import from Jobber / Housecall Pro / ServiceTitan / QuickBooks / a spreadsheet." Mo pulls customers, properties, history, price book, open jobs, AR. It reports what it couldn't map, in plain language, and asks.

**Week 1 — shadow mode.** Mo watches. It drafts everything and sends nothing. Every morning: *"Here's what I would have done yesterday."* You correct it in words; those corrections become rules.

**Week 2–4 — earning autonomy.** Category by category, Mo proposes promotion with evidence: *"You've approved 40/40 of my on-my-way texts. Want me to handle those?"*

**Ongoing — the standing invitation.** "What did I get wrong this week?" and Mo shows the corrections, and what it learned.

**Target: booking a real job on day one. Full autonomy within 30 days.** Compare: contractors signing ServiceTitan in spring and still running two systems in August.

---

## 10. Why this is defensible

### 10.1 The incumbents are structurally blocked
Jobber, Housecall Pro and ServiceTitan have each shipped AI *beside* their app. To ship AI *as* the app they would have to invalidate: their entire UI surface, their onboarding, their help center, their training partners, their sales demo, their per-seat pricing, and the muscle memory of hundreds of thousands of users. Incumbents can add a receptionist in a quarter. They cannot delete their own product.

### 10.2 The pricing wedge
Everyone else prices **per user** — Jobber $49–$599/user, ServiceTitan $245–$398/tech. That model assumes seats are the unit of value.

If the product's whole pitch is *"you don't need to hire the office person,"* then charging per seat is incoherent. MotionOps 2.0 should price **per business, scaled by jobs or revenue processed** — and let the contractor add as many techs as they want for free.

That is a message a contractor understands in one sentence: **"Add your whole crew. We charge for the work, not the logins."** It also makes us structurally cheaper exactly where Jobber and ServiceTitan are most expensive — growing shops — which is the segment with the most pain and the most money.

### 10.3 The data flywheel
Because Mo sits in the middle of every conversation — calls, texts, tech voice notes — MotionOps accumulates something no forms-based competitor has: **the unstructured record of how trade businesses actually operate.** That's the training substrate for better triage, better pricing suggestions, better capacity prediction. Forms capture what the software asked for. Conversation captures what actually happened.

### 10.4 MotionOps 1.0's existing edge is preserved
Proposals, change orders, contracts, job costing and payroll prep are where MotionOps already beats Jobber and Housecall Pro. These are the *hardest* things to do in a form and the *most natural* things to do in conversation — "the job grew, add the return duct for $840" is one sentence and about nine form fields. 2.0 doesn't abandon the moat; it's the best demo of the thesis.

---

## 11. What would make this fail

Named honestly, because these are the real risks.

| Risk | Mitigation |
|---|---|
| **Chat is slower than a button for repetitive work** | The Canvas. Frequent actions render as one-tap cards; Mo learns your patterns and pre-stages them. Voice for hands-busy, buttons for hands-free. |
| **A wrong invoice destroys trust forever** | 🔴 class never auto-executes. Numbers read back. Full undo. Anything inferred is visually flagged. |
| **Speech fails in noise / with accents** | Confirm-don't-guess. Confidence thresholds. Push-to-talk default. Text always available. Noise-robust models, and *never* commit a Red action from a low-confidence transcript. |
| **Bookkeepers and accountants reject it** | Records is a first-class surface, not a fallback. Clean exports. QuickBooks sync. The Ledger is an audit trail better than any form-based system has. |
| **"AI" as a scare word with a skeptical trade audience** | Mo is framed as *staff*, not as AI. The demo is "watch it book a job while I drive," not a capability list. Shadow mode means they never have to trust it before it's proven itself. |
| **Latency kills the illusion** | Sub-500ms to first response. Optimistic local execution for Green actions. Streaming Canvas. Mo speaks while it works. |
| **The crew bypasses it with WhatsApp** | Be faster than WhatsApp. A voice note to Mo is *less* effort than a WhatsApp message and it actually does something. Also: ingest WhatsApp/SMS rather than fight it. |
| **Compliance blowback (TCPA / 10DLC)** | Consent state is a first-class field. Quiet hours enforced. STOP handled instantly. Mo refuses non-compliant sends and says why. |

---

## 12. The demo that sells this

Ninety seconds, one take, in a truck.

1. Owner driving. **"Hey Mo, how's today look?"** → *"Nine jobs. Luis is running 40 minutes behind on the Delgado repipe, I already moved his 2pm to Marcus and texted both customers."*
2. Phone rings on the dash, goes unanswered. Mo picks up. Split screen shows the transcript: *no heat, elderly customer, books a 4pm emergency.*
3. **"Mo, quote a 3-ton changeout for the Hendersons, good better best."** → Canvas builds three options with financing. *"Sent. Your average close on this is 41%."*
4. Text arrives from Luis: a voice note, a photo of a rusted-out heat exchanger. Mo files it, drafts the replacement quote, flags the safety issue.
5. **"Invoice Peterson and pay Luis for the week."** → Mo reads back both totals. Owner says "yeah." Done.
6. Owner has not touched the screen once. Truck is still moving.

Then the tagline:

> ### You've got an office manager now. Say hi.

---

## 13. Positioning

**Category:** not "field service management software." That category means forms.
**Category we create:** **an AI office manager for the trades.**

- **vs. Jobber:** "Jobber gives you a nicer form. We give you the person who fills it in."
- **vs. Housecall Pro:** "They gave their AI five job titles. We gave ours your whole office."
- **vs. ServiceTitan:** "Everything ServiceTitan does, without the $30,000 implementation or the year of training — because there's nothing to learn."
- **vs. hiring:** "$X/month vs. $52,000/year, and it doesn't quit in March."

**Tagline candidates:**
- *Just say it.*
- *The office manager you can't afford to hire.*
- *Stop running software. Start running the business.*
