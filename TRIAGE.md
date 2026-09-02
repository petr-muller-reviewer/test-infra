---
issue: kubernetes/test-infra#37648
title: "Deck PR status page shows stale contexts for renamed or removed presubmit jobs"
state: closed
labels: needs-sig
main_sha: f8ac6a091adc7306d9a1fade8ae2cfe98c87d09c
triaged_at: 2026-09-02T14:59:50Z
verdict: duplicate
---

## Findings

### [reproducibility] Reported Deck behavior is specific and actionable
- detail: A GitHub status created before a presubmit rename or removal remains in Deck because it has no current ProwJob to replace it; the report supplies a four-step reproduction and identifies the merge direction in `getFullPRContext`.
- evidence: kubernetes/test-infra#37648 issue body.

### [cause] The report was filed in the repository that no longer owns Deck
- detail: The reporter closed this issue on 2026-08-19 and stated that `cmd/deck/static/pr/pr.ts` lives in `kubernetes-sigs/prow`, not `kubernetes/test-infra`. This checkout at the recorded main SHA has no history for that path.
- evidence: kubernetes/test-infra#37648#issuecomment-5239085340; `git log --all -- cmd/deck/static/pr/pr.ts` at f8ac6a091adc7306d9a1fade8ae2cfe98c87d09c returned no commits.

### [related-issue] Correctly refiled upstream issue
- ref: kubernetes-sigs/prow#824
- relevance: Open report with the same title and body; it is labeled `area/deck` and `area/status-reconciler`, so it is the active tracking location.

### [related-issue] Earlier, separate stale-status report
- ref: kubernetes/test-infra#36399
- relevance: The reporter explicitly distinguishes stale Prow bot PR-comment results from Deck's PR-status page; do not treat it as the implementation target for this report.

## Checked
- GitHub issue metadata, timeline, and reporter's closure comment for kubernetes/test-infra#37648.
- GitHub search in kubernetes-sigs/prow for the title and `getFullPRContext`; both identify #824.
- Current test-infra checkout and all refs for the cited Deck TypeScript path.

## Next steps
- Keep kubernetes/test-infra#37648 closed as a duplicate/misfiled issue.
- Track and implement the behavior, if prioritized, in kubernetes-sigs/prow#824; retain its Deck and status-reconciler labels.
- Optionally add a closing cross-link from #37648 to #824 if issue history should be easier to follow.

## Open questions
- Has kubernetes-sigs/prow#824 already acquired a proposed fix or maintainer decision that should be linked back here?
