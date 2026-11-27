# Reviewed meeting ingestion — 2026-11-20

The [published Minutes](https://notes.typo3.org/s/wwxW_BWCHk) matched the
reviewed local Markdown byte for byte. The overview links that note once.
The source registry records that the Minutes derive from the restricted
transcript; they are not independent evidence.

## Semantic review

| Change | Result and scope |
|---|---|
| CHG-2026-11-20-01 — refine K-000014 | The tested content overlay stops when the first existing translation is hidden, unlike the tested page fallback. Missing and deleted translations are not a stop signal in that content path. This does not equate an unfinished draft with intentional omission. |
| CHG-2026-11-20-02 — refine K-000041 | In the tested content path, including `0` made the default content available last, regardless of position. This does not settle the intended ordering or characterize every query path. Hiding the unused chain field in `free` and explaining default-language reuse in `overlays` are separate proposals. |
| CHG-2026-11-20-03 — create K-000044 | Two participants recommend keeping a hidden page translation's own URL out of public navigation and fallback routing. A URL with a visible fallback slug under the requested language prefix is a distinct case. The recommendation is neither a blanket 404 rule nor a Core decision. |

No contradiction, supersession, implementation or new decision was established.
The meeting did not resolve the broader output policy, choose an editor
workflow for intentional absence, or validate form reloading. The existing
Strict requirement and the rejection of destructive chain cleanup stand.

## Focused external check

- [Gerrit 97535](https://review.typo3.org/c/Packages/TYPO3.CMS/+/97535):
  open, mergeable PS5 (`02aafd49008c`), CI `+1`, no Code-Review vote, two
  unresolved comments. Static comparison found the same patch in the local
  Core inspection revision on a different base. This check did not rerun
  the meeting's browser tests.
- [Gerrit 97455](https://review.typo3.org/c/Packages/TYPO3.CMS/+/97455):
  the alternative remains WIP on mergeable PS7 (`c4bc9e91c3aa`), CI `+1`,
  no Code-Review vote or unresolved comments.
- [Forge 111386](https://forge.typo3.org/issues/111386): Under Review.

Both Current State views include reviewed meetings through 2026-11-20. The
full external audit cutoff remains 2026-10-30; the later observations above
apply only to the checked changes and issue.

## Views and checks

Output Policy, Current Core Work and Evidence and Maintenance were updated
in English and German. The rebuilt files use 88,445 and 99,801 characters,
respectively, within the 100,000-character limit. The ingestion handoff,
validation, backlink check, deterministic build checks, Minutes contract,
offline publication check and `git diff --check` passed. All 51 Knowledge
tests and 16 publisher tests passed. Semantic lint reported 11 advisory
translation-review warnings.

Review the full diff and the three semantic changes, especially the
distinction between observed behavior and recommended routing, the scope of
the `0` result and the equivalence of the updated German sections. The
canonical changes remain pending human review; the Minutes are already reviewed.
