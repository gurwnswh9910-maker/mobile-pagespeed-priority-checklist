# Mobile PageSpeed Priority Checklist

> Stop collecting scores. Decide what to fix next.

This free, decision-first checklist helps a non-technical website owner turn one mobile PageSpeed result into three ranked actions a developer, WordPress specialist, or Shopify specialist can execute.

It is intentionally small:

1. **Measure** one public page under a named test condition.
2. **Prioritize** no more than three fixes using impact, effort, confidence, and ownership.
3. **Hand off** each fix with evidence, acceptance criteria, and a re-test step.

## The 10-minute version

| Step | What to record | Decision it unlocks |
|---|---|---|
| 1. Pick one URL | Public page, page type, business purpose | Which experience are we improving? |
| 2. Run a mobile test | Date, tool, device profile, score and key metrics | What did this specific test observe? |
| 3. Separate evidence | Lab finding, field data if available, visible symptom | Is this a repeatable issue or one noisy run? |
| 4. Rank candidates | Expected user impact, effort, confidence, dependencies | Which three fixes deserve attention first? |
| 5. Name the owner | Content, theme, app, hosting, developer, analytics | Who can actually make the change? |
| 6. Define done | Change, acceptance check, re-test condition | How will we know the task is complete? |

Start with [CHECKLIST.md](CHECKLIST.md), then copy [HANDOFF_TEMPLATE.md](HANDOFF_TEMPLATE.md) into your issue tracker. A fictional worked example is in [examples/demo-priority-card.md](examples/demo-priority-card.md).

## Priority rule

Use the smallest useful decision table. Do not rank by score color alone.

| Factor | High | Medium | Low |
|---|---|---|---|
| User impact | Blocks or delays the primary mobile action | Noticeable friction | Cosmetic or unlikely to affect the task |
| Effort | Hours and low coordination | A focused implementation task | Multi-team or architectural work |
| Confidence | Repeated evidence and a clear cause | Plausible evidence, needs confirmation | Generic recommendation with no page-specific proof |

Choose a fix when user impact and confidence are high enough to justify its effort. Record dependencies instead of hiding them.

## Safety boundary

- Test a public URL unless you own the site and deliberately approve private access.
- Never paste passwords, cookies, API keys, customer records, private preview URLs, or payment data into an audit.
- A lab score is evidence from one controlled run, not a promise of rankings, traffic, conversions, or revenue.
- Do not install, delete, or change production code from this checklist alone. Assign implementation to the appropriate owner and re-test after deployment.

See [SECURITY.md](SECURITY.md) before sharing an audit.

## Sample and optional paid review

- [View a three-page demo action plan](https://site-clarity-mobile-audit.ahowaho.chatgpt.site/site-clarity-sample.pdf)
- [See the visual Site Clarity workflow](https://site-clarity-mobile-audit.ahowaho.chatgpt.site)

If you want a second set of eyes, the optional [US$15 Site Clarity Mobile Priority Audit on Fiverr](https://www.fiverr.com/siteclaritylab/deliver-a-mobile-pagespeed-website-audit-and-action-plan) covers one public page, three ranked fixes, and a copy-ready handoff within one day. The free checklist is complete on its own; the paid service is not required.

## What this does not claim

- No guaranteed score, ranking, traffic, sales, or Core Web Vitals pass.
- No code changes, login access, or production deployment.
- No fabricated client result, benchmark, or review.

## License

MIT. Use and adapt the templates with attribution appreciated but not required.
