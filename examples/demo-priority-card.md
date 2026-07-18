# Fictional demo priority card

This is a made-up example for a public product page. It is not a client result and does not claim a measured business outcome.

## Context

- Page: `https://example.com/product/demo`
- Primary mobile action: view the product and start checkout
- Evidence: three comparable mobile lab runs plus a manual narrow-screen check
- Field data: unavailable

## Priority 1 — Make the main product image arrive earlier

- **Observed evidence:** The largest above-the-fold image consistently became the LCP element and started loading after other non-critical assets.
- **User impact:** The primary product content appears late on mobile.
- **Effort:** Medium
- **Confidence:** High for this lab condition; field impact is unconfirmed.
- **Owner:** Theme developer
- **Acceptance criteria:** The intended hero image is requested early, retains correct responsive sizing, and does not introduce layout shift.
- **Re-test:** Repeat the same three-run mobile test and manually verify the product layout.

## Priority 2 — Remove unused app code from the first interaction path

- **Observed evidence:** A third-party app bundle consumed main-thread time before the product options became responsive.
- **User impact:** Product controls may feel delayed under the tested mobile condition.
- **Effort:** Medium
- **Confidence:** Medium until the app owner confirms which features are used on this template.
- **Owner:** Store owner plus app/theme developer
- **Acceptance criteria:** Required app behavior remains intact while unused code no longer loads on this template.
- **Re-test:** Test the same interaction path and verify app features manually.

## Priority 3 — Reserve stable space for the purchase module

- **Observed evidence:** The price and action area shifted after late content appeared in the recorded narrow-screen check.
- **User impact:** The purchase action moves while the visitor is reading.
- **Effort:** Low to medium
- **Confidence:** High for the observed viewport.
- **Owner:** Theme developer
- **Acceptance criteria:** The purchase module remains stable without clipping dynamic messages or sale pricing.
- **Re-test:** Check multiple mobile widths and repeat the lab test.

## Explicit limits

No score, ranking, traffic, conversion, or revenue improvement is promised. The example does not authorize production changes or private access.
