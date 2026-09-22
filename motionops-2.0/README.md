# MotionOps 2.0 — Conversation-First Field Service Management

Research, concept, build plan and mockups for reimagining MotionOps as an **AI office manager**
rather than a field service app with AI features bolted on.

**The thesis in one line:** contractors have always run their business by talking to the office
manager. Software replaced her with a form. The models are now good enough to be her.

## What's here

| File | What it is |
|---|---|
| [`01-RESEARCH.md`](01-RESEARCH.md) | Deep research dossier — what FSM software is, the 11-stage operating loop, the full capability surface, market size and segments, the five roles inside a contractor, where the money leaks (with numbers), full teardowns of Jobber / Housecall Pro / ServiceTitan / MotionOps 1.0, where AI actually is in 2026, and the hard design constraints. Fully sourced. |
| [`02-CONCEPT.md`](02-CONCEPT.md) | The product concept — **Mo**, the five surfaces, the interaction grammar, the three action classes and the trust model, ambient intelligence, role-specific behavior, the full conversational capability map (every FSM feature, expressed as a sentence), the Understudy onboarding, defensibility, failure modes, the demo, positioning. |
| [`03-PLAN.md`](03-PLAN.md) | The build plan — the Command Registry architecture (the AI never touches the database), agent runtime, model strategy, generative-UI safety, offline sync, data model, stack, a six-phase roadmap with gates, the eval harness and the "never" list, security and compliance, metrics, open decisions. |
| [`mockup/`](mockup/) | Source for the nine artboards (four web at 1440×900, five mobile at 390×844), built on the MotionOps design system tokens. |

## The mockup

Live canvas: **https://claude.ai/artifact/22ysq8R9hxq9Q1WrAJnmuN**

_Private until shared from the page's Share menu._

**Web (1440×900)**
- `Main.dc.html` — Mo rail + generative Canvas. Interactive: the chips switch the Canvas between a dispatch board, AR aging and margin analysis, which is the whole "UI generated per question" idea in one screen.
- `Web-Quote.dc.html` — one sentence becomes a Good/Better/Best proposal with financing, plus the red-class send confirmation.
- `Web-Channels.dc.html` — unified customer conversations, an after-hours call Mo answered, and the structured records it pulled out of the transcript.
- `Web-Ledger.dc.html` — every action Mo took with undo, the autonomy dial, and the rules Mo learned this week.

**Mobile (390×844)**
- `Mobile-Truck.dc.html` — hands-free truck mode.
- `Mobile-Job.dc.html` — on site and offline: speech becomes work-order lines, with a change order gated on a signature.
- `Mobile-Confirm.dc.html` — payroll read back before it moves.
- `Mobile-Owner.dc.html` — the owner asks a question and gets an answer plus a root cause.
- `Mobile-Customer.dc.html` — what the homeowner sees.

### A note on the shell

The 1.0 design system defines a navy top bar, a green hero band, a filter strip and a bottom bar,
and says not to invent alternative layouts. 2.0 keeps everything that carries the brand — the 52px
navy top bar, the palette, Inter, gray-50 canvas, white cards with hairline borders, green used
sparingly on primary CTAs — and drops the green hero band and filter strip, because those exist to
label and filter *pages*, and in a conversation-first product there are no pages to label. That is
a deliberate departure, not an oversight.
