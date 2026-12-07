# 00 — Summary

- **Phase:** cross-cutting
- **Status:** in progress
- **Last updated:** 2026-03-14

> Legend: **[FACT]** · **[ASSUMPTION]** · **[REC]**

> 📘 **Fictional example.** Ledgerly is made up to show what qualify-first produces after two
> short sessions. Names, numbers and answers are invented.

**Read this file first when resuming the project.**

## 1. Project in one paragraph

Ledgerly is an invoicing API for freelancers: create clients, issue invoices in EUR and USD,
send them by email as PDFs, and get paid by card. A solo developer builds it in evenings over
three months; it must stay under 40 €/month to run until it has 50 paying users. [FACT, Q1.1–Q1.5]

## 2. Build gate

- **Gate phrase:** `QUALIFIED — start the build`
- **State:** 🔒 closed. Phase 5 (architecture) is in progress.

## 3. Progress

| Phase | File | Status |
|---|---|---|
| 1. Framing | [01-framing.md](01-framing.md) | ✅ validated (2026-03-12) |
| 2. Audit | — | skipped: greenfield, no existing code or infra |
| 3. Options | merged into 4 | small project |
| 4. Priorities | 04-priorities.md | ✅ validated (2026-03-13) |
| 5. Architecture | 05-architecture.md | in progress |
| 6. Delivery plan | — | not started |

## 4. Key decisions

| ID | Decision | Source |
|---|---|---|
| D-01 | Target users: freelancers in the EU, invoices in EUR and USD only for v1 | Q1.2 |
| D-02 | Payments through a payment provider's hosted checkout: no card data ever touches Ledgerly | Q1.4, [ADR-001](adr/ADR-001-payments-hosted-checkout.md) |
| D-03 | Budget ceiling: 40 €/month until 50 paying users | Q1.5 |
| D-04 | One managed PostgreSQL database, no microservices | Q4.2 |

## 5. Watch points (risks with criticality ≥ 15)

| Risk | Crit. | Mitigation |
|---|---|---|
| [R-001](risks.md) Invoice numbering gaps (legal requirement in several EU countries) | 20 | Sequence per account in a transaction, never reused; test in I1 |
| [R-003](risks.md) Email deliverability (invoices landing in spam) | 16 | Transactional email provider, SPF/DKIM/DMARC before the first real send |

## 6. Open questions

| ID | Question | Blocking? | Planned for |
|---|---|---|---|
| OQ-01 | VAT rules for cross-border B2C invoices: handled in v1 or out of scope? | yes, for phase 5 | next session |
| OQ-02 | Keep invoices for 10 years: on the database or on object storage? | no | phase 5 |

## 7. Next step

Answer OQ-01, then finish the architecture (data model, ADR-002 on PDF generation).
Waiting for the user: OQ-01.
