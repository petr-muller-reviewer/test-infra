---
pr: kubernetes/test-infra#36714
title: "prow: enable issue-management plugin for kubernetes-sigs/external-dns"
head_sha: 1b5a5d8b1032576d670b5fed0f3521d0a6bab3d8
base: master
reviewed_at: 2026-08-11T14:46:08Z
verdict: needs-discussion
refresh_log:
  - from: 1b5a5d8b1032576d670b5fed0f3521d0a6bab3d8
    to: 1b5a5d8b1032576d670b5fed0f3521d0a6bab3d8
    at: 2026-08-11T14:46:08Z
    summary: "No code change. Author commented 'still required' (2026-08-09) reasserting the request; hold/rotten labels unchanged."
---

## Summary

Adds a 4-line `kubernetes-sigs/external-dns` entry to `config/prow/plugins.yaml` enabling the `issue-management` plugin (`/link-issue`, `/unlink-issue`, org-members-only; also bundles approver-gated `/pin-issue`/`/unpin-issue`, not mentioned in the PR description). Author is an external-dns approver. Diff itself is trivial and correct; the PR is blocked on process/consensus and missing approval, not code.

## Findings

(none — the diff is a mechanically correct, alphabetically-placed config addition with no code-quality issues)

## Checked
- `issue-management` is a real, registered plugin in `kubernetes-sigs/prow` (`pkg/plugins/issue-management/issue_management.go`, `plugins.RegisterGenericCommentHandler`), providing exactly `/link-issue` and `/unlink-issue` as described, gated on `IsMember(org, user)`. Plugin also exposes `/pin-issue`/`/unpin-issue` (approver-gated) — not mentioned in the PR description but not incorrect.
- Plugin needs no additional `plugins.yaml` config block (no `plugins.Configuration` struct fields) — nothing else needs to change.
- Alphabetical placement of the new block: correct (`etcd-manager` → `external-dns` → `gcp-compute-persistent-disk-csi-driver`), matches file convention.
- YAML formatting/indentation matches surrounding entries.
- Author's standing to request this for kubernetes-sigs/external-dns: confirmed via linked OWNERS file (`ivankatliarchuk` is a listed approver).
- Follow-up PRs the author cited as addressing cblecker's objections have both merged: kubernetes-sigs/prow#672 ("Enhancements for link issue plugin", merged 2026-04-08) and kubernetes-sigs/prow#623 ("plugins: add new plugin to pin and unpin issues to a repository", merged 2026-04-07).
- This is the first/only repo in the file enabling `issue-management` — not a defect, just a first-adopter situation.

## Open questions
- `/hold` from cblecker (2026-03-24) questioned whether this plugin/workflow should be enabled at all, preferring contributor education over new tooling (referencing kubernetes-sigs/prow#556 review comments). The follow-up PRs cblecker implicitly asked for have since merged, and petr-muller commented (2026-04-09) with no objection to a single-repo trial — but cblecker never explicitly lifted the hold. Is the hold still a live objection, or just stale?
- PR is still missing OWNERS approval (`config/OWNERS`, approver `chases2`) per the not-approved bot comment, and has now been auto-labeled `lifecycle/rotten` (2026-08-07, same day as this review) after `lifecycle/stale` on 2026-07-08. Is anyone actively pushing this forward?

## Prior context
Full objection/discussion thread on the PR (2026-03-24 to 2026-04-09): cblecker raised `/hold` citing no precedent elsewhere and preference for contributor education over tooling; ivankatliarchuk pushed back (maintainer-scoped need, not a process fix) and filed the two follow-up prow PRs cblecker's review pointed at; petr-muller (this reviewer, in an earlier pass) commented supportively about trialing in a single willing repo. No lgtm/approve has been given since.

2026-08-09: ivankatliarchuk commented "still required", reasserting the request. No response from cblecker or an approver; `do-not-merge/hold` and `lifecycle/rotten` remain in place; no code change.
