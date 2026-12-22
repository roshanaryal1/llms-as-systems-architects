# Publication history

Moved from the README on 22 December 2026. Data collection, verification, scoring by four
raters, consensus synthesis and publication are all complete. The running log is in
[`CHANGELOG.md`](../CHANGELOG.md); the replies to reviewers are in
[`paper/submission/`](../paper/submission/).

| Date | Event |
| --- | --- |
| 2026-09-01 | Repository renamed from `llm-architecture-eval` to `llm-architects` |
| 2026-09-02 | Submitted to *Cureus Journal of Computer Science* (article 21832); Zenodo v1.0 |
| 2026-09-03 and 2026-09-04 | Two revision rounds before review |
| 2026-09-13 | Reviewer re-review completed |
| 2026-10-17 | Editorial review completed |
| 2026-11-16 | Publication approval deferred: two editorial points (a sentence, casing in Tables 4 to 6) |
| 2026-11-18 | Resubmitted |
| 2026-11-21 | Publication approval deferred again: 15 scientific issues |
| 2026-11-23 | Zenodo v1.1, with the evidence behind the answers |
| 2026-11-25 | Resubmitted, approved and published, [doi:10.7759/s44389-026-00392-5](https://doi.org/10.7759/s44389-026-00392-5) |
| 2026-12-22 | Repository renamed to `llms-as-systems-architects` |

## What the reviews changed

The corrections made for the 15 issues are recorded, not hidden:

- the sensitivity analyses in `analysis/scripts/sensitivity.py`, each labelled with the issue it
  answers (rater exclusion, weak dimensions, rank-based thirds, bootstrap intervals, memory
  assumptions, consensus uncertainty);
- the capture-day audit of all 99 references in one response, in
  [`analysis/citation-audit/`](../analysis/citation-audit/). It replaced an early impression in
  this README that about 60% of them were poor: 2 of the 86 traceable references did not
  support their claim, 13 were primary sources, and 13 more could not be traced to the capture
  day;
- the count of names flagged by the study's own rater, which is 19 in the article. Earlier notes
  say 14.

## Files

- `paper/published.pdf`: the version of record, unchanged.
- `paper/submission/manuscript-cureus.md`: the submitted manuscript.
- `paper/submission/manuscript.md` and `paper/draft-v1.md`: older drafts, not the published text.
- A follow-up on evaluator staleness is a separate study, private until it is submitted.
