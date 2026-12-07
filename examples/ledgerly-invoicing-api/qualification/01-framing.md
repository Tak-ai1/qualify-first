# 01 — Framing

- **Phase:** 1
- **Status:** validated
- **Last updated:** 2026-03-12

> Legend: **[FACT]** · **[ASSUMPTION]** · **[REC]**

## Questions

### Q1.1 — Who builds it, and when
- **Question:** Who works on Ledgerly, and how much time per week?
- **Answer:** One developer, about 8 hours a week, evenings and weekends.
- **Status:** ✅ answered
- **Impact:** Increments must fit in 2-3 hour sessions; managed services rather than servers to babysit.
- **Date:** 2026-03-11

### Q1.2 — Target users
- **Question:** Who are the first users, and which currencies do they invoice in?
- **Answer:** Freelancers in the EU; EUR and USD cover all twelve people on the waiting list.
- **Status:** ✅ answered
- **Impact:** Two currencies only in v1 (D-01); no multi-currency accounting.
- **Date:** 2026-03-11

### Q1.3 — Definition of done for v1
- **Question:** What must a user be able to do for v1 to be "done"?
- **Answer:** Create a client, issue an invoice, email it as a PDF, get paid by card, see it marked paid.
- **Status:** ✅ answered
- **Impact:** Five user stories make up the Must list in phase 4.
- **Date:** 2026-03-11

### Q1.4 — Card payments
- **Question:** Should Ledgerly take card details itself, or redirect to a provider's checkout page?
- **Answer:** First answered "take them ourselves, it looks more professional". After seeing the
  compliance cost (PCI DSS), changed to the hosted checkout.
- **Status:** ✅ answered (clarified by Q1.7)
- **Impact:** No card data in scope (D-02, ADR-001); R-002 closed.
- **Date:** 2026-03-12

### Q1.5 — Budget
- **Question:** What is the monthly budget to run Ledgerly before it earns money?
- **Answer:** 40 € per month, until 50 paying users.
- **Status:** ✅ answered
- **Impact:** Rules out a dedicated Kubernetes cluster; favours one small managed platform (D-03).
- **Date:** 2026-03-11

### Q1.6 — Deadline
- **Question:** Is there a date the first version must be live by?
- **Answer:** "No idea, as soon as possible."
- **Status:** ✅ answered (clarified by Q1.8)
- **Impact:** —
- **Date:** 2026-03-11

### Q1.7 — Follow-up on Q1.4: compliance appetite
- **Question:** Follow-up on Q1.4. Taking card data yourself means a PCI DSS assessment every
  year. Is that acceptable for a solo project?
- **Answer:** No. Hosted checkout it is.
- **Status:** ✅ answered
- **Impact:** Q1.4 settled.
- **Date:** 2026-03-12

### Q1.8 — Follow-up on Q1.6: a real milestone
- **Question:** Follow-up on Q1.6. Is there an event that would make a date matter (a launch, a
  first client, a talk)?
- **Answer:** A freelance meetup on 15 June where the first users could sign up.
- **Status:** ✅ answered
- **Impact:** Soft deadline 2026-06-15; the plan must have a usable v1 by 2026-06-01.
- **Date:** 2026-03-12

## Phase summary sheet

- **Key facts:** solo developer, 8 h/week [FACT, Q1.1]; EU freelancers, EUR + USD [FACT, Q1.2];
  40 €/month [FACT, Q1.5]; meetup on 15 June [FACT, Q1.8].
- **Assumptions to confirm:** twelve people on the waiting list will convert to at least five
  paying users [ASSUMPTION], to check at the meetup.
- **Recommendations:** hosted checkout [REC → accepted as ADR-001]; managed database and hosting
  to save evenings [REC].
- **Decisions taken:** D-01, D-02, D-03.
- **Carried over to open questions:** OQ-01 (VAT).
