---
pr: kubernetes/test-infra#37650
title: "prow: migrate transfer issue plugin to issue-management"
head_sha: ef4e5cea59cde88aecfce0ac966ab69a434f5a97
base: master
reviewed_at: 2026-08-11T14:11:00Z
verdict: approve
---

## What this PR does
- Renames the `transfer-issue` plugin to `issue-management` in `config/prow/plugins.yaml`, in the `kubernetes` org's plugin list (line ~1332).
- Same rename in the `kubernetes-sigs` org's plugin list (line ~1552).
- No other files touched; no config block specific to either plugin name exists in this repo (plugin implementation presumably lives in the prow codebase itself, out of scope for this PR).

## Findings

### [nit] issue-management not moved to alphabetical position (kubernetes org)
- where: `config/prow/plugins.yaml:1332`
- concern: The plugin list is maintained alphabetically throughout the file. The rename replaced `transfer-issue` in place, leaving `issue-management` between `testfreeze` and `trick-or-treat` instead of near `invalidcommitmsg`/`label` where it alphabetically belongs.
- excerpt: |
    - skip
    - slackevents
    - testfreeze
    - issue-management
    - trick-or-treat
    - trigger

### [nit] issue-management not moved to alphabetical position (kubernetes-sigs org)
- where: `config/prow/plugins.yaml:1552`
- concern: Same ordering break as above, in the second list.
- excerpt: |
    - shrug
    - size
    - skip
    - issue-management
    - trick-or-treat
    - trigger

## Checked
- No remaining references to `transfer-issue`/`transfer_issue` anywhere in the repo.
- No duplicate `issue-management` entries introduced in either list.
- No plugin-specific config block exists for either name in this file that would need updating alongside the list entry.

## Open questions
- Should `issue-management` be moved to its alphabetically correct position in both lists, or is in-place replacement acceptable/conventional for this kind of migration?
