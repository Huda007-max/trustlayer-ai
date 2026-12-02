# TrustLayer AI

**An agentic GRC layer for financial institutions that turns regulatory requirements into structured, auditable compliance decisions, with human oversight.**

> Compliance teams don't need more documents. They need to know what to do next.

![Status](https://img.shields.io/badge/status-prototype-blue) ![Category](https://img.shields.io/badge/category-RegTech-purple) ![Market](https://img.shields.io/badge/market-Jordan%20%E2%86%92%20MENA%20%E2%86%92%20Global-green)

📍 **Project map:** [WAYFINDER.md](WAYFINDER.md) · ▶️ **Live prototype:** [huda007-max.github.io/trustlayer-ai](https://huda007-max.github.io/trustlayer-ai/) · 📄 **One-pager:** [TrustLayer_AI_One_Pager.pdf](TrustLayer_AI_One_Pager.pdf)

---

## Overview

TrustLayer AI helps fintechs, payment companies and banks turn complex regulations into actionable controls, find compliance gaps, assess risk and keep audit-ready evidence in one place.

The product is designed around specialized AI agents that return **typed decisions with confidence scores**. Every decision is a recommendation that a qualified human reviewer approves. Confidence and impact decide how urgently a decision is reviewed, not whether it is reviewed. Every step is logged.

**MVP workflow (six agents):**

```
REGULATION → REQUIREMENTS → APPLICABILITY → POLICIES & EVIDENCE → RATING → ACTIONS → QUALITY CHECK → HUMAN REVIEW
```

Controls mapping, risk scoring and a Trust Score are part of the longer-term platform vision. They are not part of the MVP (see [Later platform vision](#later-platform-vision-not-in-the-mvp)).

### What exists today

| Item | Status |
|---|---|
| Product spec and agent architecture | ✅ Designed |
| Clickable front-end prototype with sample data | ✅ Built (simulation only, no backend, no real AI calls) |
| Agent prompts tested manually in chat on synthetic data | 🧪 In progress |
| Working MVP | 📋 Planned |
| Pilot with a real organization | 📋 Planned, no pilot partner confirmed yet |

See [WAYFINDER.md](WAYFINDER.md) for the full stage-by-stage plan.

## The Problem

- Financial companies receive hundreds of pages of regulation (KYC/KYB, AML/CFT, monitoring, reporting, third-party risk).
- Compliance teams map requirements to controls by hand and track evidence in spreadsheets.
- Gaps are often found during audits, when they are already costly.
- Leaders lack a clear answer to: *"Are we covered, and what do we fix first?"*

## The Solution

The MVP uses **six agents**:

| # | Agent | What it does |
|---|---|---|
| 1 | Requirements Analyst | Breaks a regulation into structured, checkable requirements, with source article or clause |
| 2 | Applicability Assistant | Judges which requirements apply to the organization |
| 3 | Policy Analyst | Reads the company's written policies and procedures |
| 4 | Evidence Reviewer | Checks the evidence against each requirement and recommends a rating: `compliant`, `partially compliant` or `non-compliant`, with the reasoning and what is missing |
| 5 | Actions Assistant | Lists what is missing and the recommended next actions |
| 6 | Quality Reviewer | Checks the other agents' outputs for consistency and gaps before a human sees them |

If the evidence is incomplete, the agents ask for the missing document instead of guessing. A written policy alone is not treated as proof that a control operates effectively. The agents are coordinated by workflow logic, not by a separate agent.

### Later platform vision (not in the MVP)

| Capability | Description |
|---|---|
| Control mapping | Map each requirement to a control, owner and required evidence |
| Risk scoring | Score likelihood × impact |
| Trust Score | A single readiness indicator for leadership |

**Human-in-the-loop routing (example):**

```
# Every decision is a recommendation. A human reviewer approves each one.
# Confidence and impact set the review priority, not whether review happens.
if confidence >= 0.90 and impact != "high":
    queue_for_review(priority="standard")
else:
    queue_for_review(priority="escalated")
```

> TrustLayer AI provides decision support. It never makes a legal determination of compliance. Final decisions remain with qualified professionals.

## Features (MVP plan)

These are the planned MVP features. Today they exist only as clickable screens in the [live prototype](https://huda007-max.github.io/trustlayer-ai/).

- 📄 Regulatory intake (PDF, DOCX, text)
- 🔎 AI requirement extraction with source traceability
- 🧩 Compliance rating (compliant / partially compliant / non-compliant) with reasoning, evidence used and what is missing
- 👤 Reviewer approval (Accept / Edit / Reject) on every recommendation
- ✅ Action center (owner, priority, due date, status)
- 📁 Evidence center and audit trail
- 💬 Ask TrustLayer copilot (answers cite requirements and evidence)
- 📊 GRC dashboard and executive view
- 🌐 Arabic and English support with right-to-left layout (planned)

**Later, not in the MVP:** requirement → control mapping, risk register (likelihood × impact), Trust Score.

**Not in scope yet:** payment processing, wallets, banking integrations, real-time transaction monitoring, mobile app, automated regulatory filing.

## Architecture (Planned)

```
User
 └─ Web app (Next.js / React)
     └─ API (Python / FastAPI)
         ├─ Workflow coordination → six agents (typed decisions + confidence)
         ├─ RAG layer over approved regulatory sources
         ├─ GRC rules & risk engine
         ├─ PostgreSQL (companies, regulations, requirements, evidence, ratings, actions, reviewer decisions)
         └─ Document storage (e.g., AWS S3)
```

**MVP data model:** Company → Regulations → Requirements → Evidence → Ratings → Actions → Reviewer decisions

**Later:** Controls, Risks and Trust Score are added to the model.

The design is model-agnostic. We are evaluating decision-focused models (e.g., TypeSafe Jev) for the typed decision layer.

## Demo

A clickable front-end prototype with **sample data** for a fictional fintech, *JordanPay*.

- ▶️ Live demo: [https://huda007-max.github.io/trustlayer-ai/](https://huda007-max.github.io/trustlayer-ai/)
- Suggested flow: Dashboard → Regulatory Intake → Requirements → Controls → Risk → Gaps → Actions → Executive View

> The demo is a front-end simulation. It has no backend, real AI calls or real customer data. It also shows the wider platform vision, including screens (Controls, Risk, Trust Score) that are not part of the MVP.

## Roadmap

| Phase | Focus |
|---|---|
| 1 | Product spec, agent architecture and clickable prototype ✅ |
| 2 | Working MVP (six-agent evidence-verification workflow) + Jordan pilots (fintechs, SME platforms, compliance consultants) |
| 3 | MENA regulatory packs (KSA, UAE, Qatar, Bahrain, Oman) |
| 4 | United States regulatory pack |
| 5 | Global multi-jurisdiction GRC intelligence |

Phases 3–5 are long-term vision, not commitments. Phase 2 is the current focus. The detailed plan is in [WAYFINDER.md](WAYFINDER.md).

## Status

🟡 **Early stage:** product defined, agent architecture designed, clickable prototype built. Pre-revenue. Looking for a **technical co-founder** and **design partners**.

## Team

- **Huda Ahmad**: Founder & CEO (Product & Operations)
- **CTO / AI Engineer**: we're hiring. Get in touch!

## Contact

- LinkedIn: [linkedin.com/in/hudaahmad1](https://www.linkedin.com/in/hudaahmad1)
- Email: huda.trustlayerai@gmail.com
- Location: Amman, Jordan

---

*TrustLayer AI: AI agents turn regulation into action. Humans stay in charge of the decisions that matter.*
