# Nusa ERP · Business Analysis Case Study

**Business / System Analyst** · Portfolio project · December 2026 – July 2027

|                  |                                                                                         |
| ---------------- | --------------------------------------------------------------------------------------- |
| **Company**      | PT Nusa Pangan Distribusi (NPD), a fictional halal food distributor in Jabodetabek      |
| **Scope**        | 7 modules delivered in 8 phases, from sales to payroll                                  |
| **Current phase**| Fase 0, Blueprint (21 Dec 2026 – 3 Jan 2027)                                            |
| **Methods**      | BRD, BPMN 2.0, user stories with Gherkin acceptance criteria, RTM, UML, ERD, OpenAPI     |
| **Stack**        | Python FastAPI · PostgreSQL · Jinja2 + HTMX · Docker Compose · Power BI                 |

> The company, people, products and figures are fictional. Tax and food rules follow Indonesian regulations as of 2026 in simplified form.

This repository holds the analysis and design for an ERP built module by module. Unlike a write-up done after a project ends, every document here is written **before** the code, the way a BA works on a real project. Each phase starts with its own specification and ends with a working module.

---

## Documentation

| # | Document | Contents |
|---|---|---|
| 01 | [Business Requirements](docs/01-BRD.md) | Background, 10 problems, 9 objectives with baselines, 19 stakeholders, scope per phase, interim processes, 37 business rules, risks, open questions |
| 02 | [Functional Specification, Phase 1](docs/02-FSD.md) | 26 user stories in 8 epics, Gherkin acceptance criteria, 9 NFRs, permission matrix for 10 roles, traceability matrix, sprint plan |
| 03 | [Business Process](docs/03-process.md) | Order to cash as-is and to-be in BPMN 2.0, gap analysis, changes per role |
| 04 | [System Design](docs/04-system-design.md) | Use cases with 3 specifications, status models, sequence diagram, architecture, conceptual and physical ERD, data dictionary, API outline, design decisions |
| 05 | [Test Plan, Phase 1](docs/05-testing.md) | Test levels, entry and exit criteria, test data, 26 test cases, non-functional checks, defect severity |

Editable sources (BPMN, Graphviz, OpenAPI) are in [`docs/source/`](docs/source/).

---

## Problem

NPD sells 120 SKUs from 8 partner factories to about 850 outlets. Orders arrive in notebooks and on WhatsApp and are retyped into Excel. Credit is checked against a receivables file updated once a week. Stock has no batch or expiry data, delivery proof is paper, and the monthly close takes 10 days.

![Context diagram](docs/context-diagram.png)

## Roadmap

![Module map](docs/module-map.png)

| Phase | Period | Module |
|---|---|---|
| F0 | 21 Dec 2026 – 3 Jan 2027 | Blueprint (this repository) |
| F1 | 4 Jan – 14 Feb 2027 | Sales and dashboard |
| F2 | 15 Feb – 7 Mar | CRM |
| F3 | 8 Mar – 4 Apr | Warehouse & Stock |
| F4 | 5 – 25 Apr | Delivery |
| F5 | 26 Apr – 16 May | Purchasing |
| F6 | 17 May – 13 Jun | Accounting |
| F7 | 14 Jun – 11 Jul | HR & Payroll |

## Order to cash, Phase 1

Phase 1 changes how an order becomes cash. The salesman enters the order once; the system prices it, routes discounts above 5% for approval, and holds it if the customer is over the limit or more than 7 days overdue.

![To-be process](docs/order-to-cash-to-be-f1.png)

Warehouse and delivery modules come later, so Phase 1 keeps three steps manual on purpose (amber in the diagram). The BRD names each interim step and the phase that replaces it.

## Analysis decisions worth noting

- **Interim processes are written down, not assumed.** Sales goes live before Warehouse and Delivery. Stock checks and driver cash stay manual in F1, and the BRD says who does them and when they move.
- **Rules carry numbers that tests reuse.** The credit check example (Rp 11M open + Rp 2M order against a Rp 12.5M limit) appears in the Gherkin criteria, the unit test and the UAT script.
- **Edge cases are specified.** An order confirmed on Saturday after 15.00 ships on Tuesday because Sunday is not a working day.
- **Credit exposure counts confirmed orders, not only invoices**, so two orders on the same day cannot both pass against one limit.
- **Overdue is calculated, never stored**, so it cannot go stale.
- **The traceability matrix found a gap.** One rule (minimarket shelf life) needs batch data, so it moved from F1 to F3.
- **Open questions are tracked with owners and deadlines** instead of guessed. Four were answered by stakeholders during the blueprint; two remain (Q4 loss reasons, Q5 commission), and both belong to later phases.

## My Role

I am doing the full analysis and design, then building each module:

1. **Business analysis.** Defined the company, its problems and objectives, and the business rules, including credit policy, discount authority, food compliance limits and Indonesian tax.
2. **Process modelling.** Modelled order to cash as-is and to-be in BPMN 2.0, with the interim steps for Phase 1.
3. **Requirements.** Wrote 26 user stories with acceptance criteria, NFRs, a permission matrix and a traceability matrix.
4. **System design.** Designed use cases, status models, the data model (conceptual for all phases, physical for Phase 1), the API outline and the deployment.
5. **Test planning.** Wrote test cases from the acceptance criteria, with entry and exit criteria for go-live.

---

_Case study by Devina Dewi Faustina Basam · [Portfolio](https://pinpinpinaaaaaa.github.io/portfolio/)_
