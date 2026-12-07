# Risk register

- **Phase:** cross-cutting
- **Status:** in progress
- **Last updated:** 2026-03-13

> Legend: **[FACT]** · **[ASSUMPTION]** · **[REC]**
>
> P = probability, I = impact (1 to 5). Crit. = P × I. IDs are never reused.

| ID | Risk | Category | P | I | Crit. | Mitigation [REC] | Status |
|---|---|---|---|---|---|---|---|
| R-001 | Gaps or duplicates in invoice numbers (illegal in several EU countries) | legal | 4 | 5 | 20 | Per-account sequence assigned in the same transaction as the invoice; property-based test in I1 | open |
| R-002 | Card data handled by Ledgerly brings PCI DSS scope | security | 4 | 5 | 20 | Hosted checkout (ADR-001) | closed by Q1.7 |
| R-003 | Invoices land in spam | operations | 4 | 4 | 16 | Transactional email provider, SPF/DKIM/DMARC, test with three mailbox providers before launch | open |
| R-004 | Forged payment webhook marks an invoice paid | security | 2 | 5 | 10 | Verify signature, 5-minute replay window, idempotent handler | open |
| R-005 | Solo developer unavailable for weeks, deadline slips | schedule | 3 | 3 | 9 | Increments of 2-3 hours; the 15 June meetup is a soft deadline (Q1.8) | accepted |
| R-006 | Hosting bill exceeds 40 €/month | cost | 2 | 3 | 6 | Budget alert at 30 €; one database, no idle services (D-04) | open |
