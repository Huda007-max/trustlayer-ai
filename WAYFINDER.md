# TrustLayer AI Wayfinder

> The step-by-step map of how TrustLayer AI goes from an idea to a tested pilot. It shows what exists today, what is being tested, what is planned, and what is deliberately out of scope for the MVP. Each stage has one clear deliverable and one measurable outcome, and a human reviewer approves every compliance decision at every stage.

## What TrustLayer AI is

TrustLayer AI is an agentic GRC (governance, risk, and compliance) layer for financial institutions. It reads a company's evidence (policies, procedures, logs), rates each regulatory requirement as **compliant**, **partially compliant**, or **non-compliant**, explains why, and records an audit trail. A human reviewer approves every outcome.

Regulations are pre-loaded as shared Arabic/English modules, so customers upload only their own company documents.

**Starting market:** Arabic/English-speaking markets that global GRC tools underserve. Initial users are banks, fintechs, financial institutions, and SMEs in the region.

## Status legend

Used throughout this page so nothing is overstated.

| Mark | Meaning |
|---|---|
| ✅ | Done and verified |
| 🧪 | In testing (manual, in chat, synthetic data only) |
| 🖼️ | Prototype only (clickable screens, not a working AI system) |
| 📋 | Planned, not yet built |
| ⛔ | Out of MVP scope |

## Project links

| Resource | Link | Status |
|---|---|---|
| Live prototype: TrustLayer AI, Agentic GRC Prototype | https://huda007-max.github.io/trustlayer-ai/ | 🖼️ Clickable prototype only. It is not a functioning AI system. |
| One-pager (PDF) | https://huda007-max.github.io/trustlayer-ai/TrustLayer_AI_One_Pager.pdf | Summary of the project for readers new to it |
| GitHub repository | https://github.com/Huda007-max/trustlayer-ai | Public. Home of this Wayfinder and the project documentation. |

Where to start: new readers should open the one-pager first, then the live prototype to see the intended reviewer workflow, then return here to see how far each stage has actually progressed.

## Current position

- **Stage 0:** ✅ Done
- **Stages 1–2:** 🧪 In progress
- **Stage 4:** 🖼️ A clickable prototype exists. It is not a functioning AI system.
- **Stages 3, 5, 6, 7:** 📋 Planned
- **Next step:** Manual chat test of Agent 1 (Requirements Analyst) against the synthetic test pack.

---

## Stage 0: Problem and discovery ✅

- **What:** Two customer-discovery interviews, one with a GRC consultant and one with a fintech founder.
- **Finding:** Both named evidence verification as the biggest pain point. Both supported pre-loaded bilingual regulation modules so customers upload only their own documents.
- **Outcome:** A validated problem and a defined first workflow.
- **Limit:** This is early qualitative signal from two interviews. It is not market proof.

## Stage 1: Scope and synthetic test pack 🧪

- **What:** One synthetic Arabic/English test pack containing a fictional company, requirements, policies, evidence cases, and expected answers.
- **Rule:** Synthetic data only. It is never mixed with real customer documents.
- **Outcome:** A repeatable benchmark for the question "did the agents get it right?"

## Stage 2: Six agents and prompts 🧪

| # | Agent | Role |
|---|---|---|
| 1 | Requirements Analyst | Breaks a regulation into structured, checkable requirements |
| 2 | Applicability Assistant | Judges which requirements apply to the organization |
| 3 | Policy Analyst | Reads the company's written policies and procedures |
| 4 | Evidence Reviewer | Checks evidence against each requirement and proposes a rating |
| 5 | Actions Assistant | Lists what is missing and what to do about it |
| 6 | Quality Reviewer | Checks the other agents' outputs for consistency and gaps |

- **Decision:** The MVP uses these six agents. Risk scoring, control mapping and a Trust Score are later platform vision (see the end of this page).
- **Method:** Test one agent at a time in chat, starting with Agent 1.
- **Conventions:** Prompts are written in English. Agents reply in the language of the documents. JSON keys and status values stay in English.
- **Outcome:** Each agent's output matches the expected answers in the test pack, or the gaps are logged.

## Stage 3: End-to-end manual workflow 📋

- **Depends on:** Stages 1 and 2.
- **What:** Run all six agents in sequence on the test pack. Produce one complete audit trail per requirement: requirement, evidence used, reasoning, outcome, and open questions.
- **Outcome:** Proof that one complete workflow works on synthetic data, with failure cases documented.

## Stage 4: Working MVP 📋 (current prototype: 🖼️)

- **Depends on:** Stage 3 and a chosen regulation.
- **What:** Turn the clickable prototype into a minimum working product for **one regulation and one workflow**. It includes a reviewer approval screen and right-to-left Arabic layout.
- **Outcome:** A reviewer can upload a document, see a recommended rating with reasoning, and approve or override it.
- **Out of scope for the MVP:** ⛔ Full automation, multiple regulations, system integrations, scaling, risk scoring, control mapping, Trust Score.
- **Note:** The clickable prototype also shows screens for Controls, Risk and Trust Score. Those belong to the later platform vision, not the MVP.

## Stage 5: Pilot with one organization 📋

- **Depends on:** A working MVP and a confirmed pilot partner (none confirmed yet).
- **Before it starts:** Written authorization for any use of company documents, and a data-handling plan covering what is stored, where, and who can see it.
- **Outcome:** A measured comparison of reviewer effort and decision traceability, with and without TrustLayer AI.

## Stage 6: Documentation and evidence pack 📋

- **What:** Product description, agent specifications, test results, audit-trail samples, pilot report, and an honest limitations page.
- **Outcome:** Anything a funder, incubator, or auditor asks for can be answered with a document.

## Stage 7: Pitch, incubator, and funding 📋

- **What:** Pitch and application materials built only from what Stages 0–6 actually proved.
- **Outcome:** Applications that describe the product as it really is.
- **Note:** No funding, partnership, or customer adoption is guaranteed or assumed.

---

## Later platform vision (not in the MVP) ⛔

These are part of the longer-term product idea. They are not built, not being tested, and not part of the pilot.

- **Control mapping:** map each requirement to a control, owner and required evidence
- **Risk scoring:** likelihood × impact
- **Trust Score:** a single readiness indicator for leadership
- **More regulations and markets:** MENA regulatory packs, then further jurisdictions (long-term vision, not commitments)

## Outcomes we will measure

Targets will be set after the first test runs.

- Agreement between agent ratings and the expected answers in the test pack
- Reviewer time per requirement, before and after
- Share of decisions with a complete audit trail
- How often reviewers override the agent's recommendation
- Share of Arabic and English cases handled equally well

## Principles (apply at every stage)

- Output is a **recommendation for human review**. It is never a final legal or audit decision, and never a compliance guarantee.
- No requirement is marked as met without supporting evidence. A written policy alone does not prove a control operates effectively.
- Every regulatory claim cites the jurisdiction, regulation, article or clause, publication date, and version, taken from an official source.
- Arabic/English terms that do not map cleanly are flagged, not silently translated.
- Synthetic test data and real company data are never mixed. Confidential documents are not sent to external services without explicit authorization.

## Open decisions

- **First regulation:** Which regulation and jurisdiction the MVP workflow covers. Not yet chosen.
- **Pilot partner:** Which organization, if any, will run the pilot. Not yet confirmed.
- **Success targets:** Numeric targets for the outcome measures above. To be set after the first test runs.
- **Regulation intake:** Whether customers upload regulations or use pre-loaded shared Arabic/English modules. The README's feature list and the discovery interviews currently point in different directions.
