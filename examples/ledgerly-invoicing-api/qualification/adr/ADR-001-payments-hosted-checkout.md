# ADR-001 — Card payments through a hosted checkout

- **Status:** accepted
- **Date:** 2026-03-12
- **Phase:** 1

> Legend: **[FACT]** · **[ASSUMPTION]** · **[REC]**

## Context

- Users must be able to pay an invoice by card (Q1.3). [FACT]
- One developer, 8 hours a week (Q1.1), 40 €/month (Q1.5). [FACT]
- Handling card numbers directly brings PCI DSS obligations: yearly assessment, network
  segmentation, logging. [FACT, checked against the PCI DSS self-assessment guide]

## Options considered

| Criterion | A. Own card form + provider API | B. Provider's hosted checkout | C. Bank transfer only |
|---|---|---|---|
| Card data in scope | yes (largest PCI scope) | no (smallest scope) | none |
| Effort | high | low | lowest |
| User experience | seamless | one redirect | slow, manual matching |
| Cost | provider fees + compliance | provider fees | free |
| Fits Q1.3 ("pay by card") | yes | yes | **no** |

## Decision

**Option B.** The invoice's "Pay" button redirects to the provider's hosted checkout, and a
signed webhook marks the invoice paid. Ledgerly never sees a card number. [REC, accepted by the
user in Q1.7]

## Consequences

- **Positive:** smallest compliance scope; payments work in the first increment that needs them;
  the provider handles 3-D Secure.
- **Negative:** one redirect in the payment flow; tied to one provider's checkout (a switch costs
  one increment).
- **Related risks:** R-002 (closed by this ADR), R-004 (forged webhooks: verify the signature,
  replay window of 5 minutes).
