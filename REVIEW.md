---
pr: kubernetes/test-infra#37845
title: "robots/commenter: allow authentication as GitHub App, maintaining backwards compatibilty"
head_sha: 5b1f15d10befc6d97463cf2ba6874c47203695c9
base: master
reviewed_at: 2026-09-14T22:29:21Z
verdict: request-changes
---

## Findings

### [should-fix] Reject or preserve mixed legacy and GitHubOptions transport settings
- where: `robots/commenter/main.go:178-190`
- concern: Authentication-mode selection only observes `--token`, `--github-token-path`, and the app credential flags. Once `--github-token-path` selects `GitHubOptions`, the legacy `--endpoint` and `--graphql-endpoint` values are silently discarded; conversely, a legacy `--token` causes all supplied `--github-*` transport/throttling settings to be ignored. A deployment moving only its credential flag can therefore redirect an enterprise GitHub client to the public defaults without an error. Reject mixed flag families (as `label_sync` does), or explicitly transfer every legacy setting, and cover the mixed cases with tests.
- excerpt: |
    useGHOpts := o.ghOpts.TokenPath != "" || o.ghOpts.AppID != "" || o.ghOpts.AppPrivateKeyPath != ""
    switch {
    case o.token != "" && useGHOpts:
        return 0, errors.New("--token is mutually exclusive with --github-token-path / --github-app-* flags")
    case useGHOpts:
        ...
    default:
        return authLegacyToken, nil
    }

## Checked

- GitHub App credentials require `--github-org`, and searches route through `FindIssuesWithOrg` so the installation-specific token can be selected.
- Legacy `--token` credentials continue to construct the original client with the legacy endpoint and GraphQL endpoint.
- `git diff --check upstream/master...HEAD` reports no whitespace errors.
- The focused `go test ./robots/commenter` build is still compiling the repository's large transitive dependency graph in this environment; no test result was available at review time.

## Open questions

- Should commenter follow `label_sync` and reject any mixed legacy/new GitHub flag families, rather than silently choosing one?
