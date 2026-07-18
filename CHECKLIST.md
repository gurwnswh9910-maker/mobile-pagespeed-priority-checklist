# One-page mobile audit checklist

## 1. Define the page and decision

- [ ] Public URL:
- [ ] Page type: home / product / collection / article / landing / other
- [ ] Primary mobile action: buy / book / submit / read / contact / other
- [ ] Current concern in one sentence:
- [ ] Audit date and time zone:

Stop if the page requires credentials or exposes private customer information.

## 2. Capture reproducible evidence

- [ ] Tool and report URL or exported evidence:
- [ ] Mobile device profile and network preset:
- [ ] Number of runs:
- [ ] Lab metrics captured: LCP / INP proxy or TBT / CLS / FCP / Speed Index
- [ ] Field data present? yes / no / insufficient
- [ ] Visible mobile symptom confirmed? yes / no / uncertain
- [ ] Material test variation noted across runs?

Do not average away a large variation. Record it and lower confidence until the cause is understood.

## 3. Build the candidate list

For each candidate, write the page-specific evidence rather than copying a generic audit label.

| Candidate | Page-specific evidence | Likely cause | User impact | Effort | Confidence | Owner | Dependency |
|---|---|---|---|---|---|---|---|
| 1 |  |  | H/M/L | H/M/L | H/M/L |  |  |
| 2 |  |  | H/M/L | H/M/L | H/M/L |  |  |
| 3 |  |  | H/M/L | H/M/L | H/M/L |  |  |
| 4 |  |  | H/M/L | H/M/L | H/M/L |  |  |
| 5 |  |  | H/M/L | H/M/L | H/M/L |  |  |

## 4. Choose exactly three priorities

Use this order unless page-specific evidence gives a reason not to:

1. Fix a high-impact, high-confidence blocker with a clear owner.
2. Fix the best impact-to-effort opportunity that affects the primary mobile action.
3. Remove a recurring source of delay or layout instability that can be verified after deployment.

- [ ] Priority 1 has an evidence link or screenshot.
- [ ] Priority 2 is not just another wording of Priority 1.
- [ ] Priority 3 is actionable by a named owner.
- [ ] Every omitted candidate has a reason: low impact, low confidence, high dependency, or out of scope.

## 5. Write acceptance criteria

For every priority:

- [ ] State the change without prescribing unsupported implementation details.
- [ ] State who owns it.
- [ ] State what must remain visually or functionally intact.
- [ ] State how to re-test under comparable conditions.
- [ ] State what result would invalidate the original diagnosis.

## 6. Close the loop

- [ ] Implementation owner acknowledged the handoff.
- [ ] Deployment time and version recorded.
- [ ] Re-test used the same page, device profile, and comparable conditions.
- [ ] Visual mobile flow was checked, not just the score.
- [ ] Regression or unresolved dependency was recorded.

An improved score without a stable page and working primary action is not a pass.
