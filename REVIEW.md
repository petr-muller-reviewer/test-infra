---
pr: kubernetes/test-infra#38350
title: "modernise gcsweb"
head_sha: 4edd54322b6574caba754eb9a82cfd6388bdd1a0
base: master
reviewed_at: 2026-11-26T18:57:25Z
verdict: request-changes
---

# Review

## Verdict
Good feature set and decent helper-level tests, but the file-href rewrite silently regresses a supported gcsweb deployment mode and the copy button does not copy what the PR says it copies. Both are small, local fixes.

The listing/JS work is sound: only `li.grid-row` entries are reordered, the parent `..` row and header row are left alone, the third click restores original order, and copy still works after sorting because the handler is delegated on the grid. `formatSize`, `buildBreadcrumbs` and the rendered output are covered by tests, and `go test ./gcsweb/...` plus `go vet` are clean. The two issues I would hold the PR on are both in how a row's URL is computed: for GCS, file rows now link straight to `https://storage.googleapis.com/...`, which bypasses gcsweb's object proxy and breaks credentialed/private-bucket deployments, and the copy button copies whatever that href happens to resolve to rather than a GCS path.

## What this PR does
- Replaces raw byte counts with `formatSize` (B/K/M/G, one decimal).
- Adds client-side sorting for Name/Size/Modified via three-state header toggle buttons.
- Adds a per-row copy-to-clipboard icon on file and directory rows.
- Turns the plain path in the header into per-segment breadcrumb links.
- Drops the `gsutil` variant from the "Download" instructions, keeping `gcloud storage cp -r`.
- Incidental to the copy feature: GCS file rows now point at the anonymous public bucket host instead of gcsweb.

## Findings

### [blocking] GCS file links bypass gcsweb and require anonymous bucket read
- where: `gcsweb/cmd/gcsweb/gcsweb.go:651-656`
- concern: gcsweb explicitly supports serving private buckets (`--oauth-token-file`, `--gcs-credentials-file`, `--use-default-credentials`) and proxies every object through `handleObject`, which also sets the object's content type/encoding/disposition. Pointing file rows at `pkgio.GSAnonHost` means those deployments 403 on every file click, and even for public buckets the primary navigation now silently leaves gcsweb while directory rows stay on it. Nothing in the PR description mentions changing file links, so this looks like a side effect of making the copy value convenient. Keep `href` on `inPath+rec.Name` and travel the external/`gs://` value separately (see next finding).
- excerpt: |
    filePathPrefix := inPath
    if dir.ProwPath.StorageProvider() == providers.GS {
        filePathPrefix = "https://" + pkgio.GSAnonHost + displayPath
    }
    for i := range dir.Contents {
        dir.Contents[i].Render(out, filePathPrefix)
    }

### [should-fix] Copy button copies `link.href`, so its payload varies by row type and provider
- where: `gcsweb/cmd/gcsweb/templates.go:273-277`
- concern: The PR says the icon "gives you the GCS path to the file", but for a GCS file it copies the `storage.googleapis.com` URL, for a directory it copies the gcsweb listing URL, and on S3 it copies the gcsweb URL too. That is three different meanings behind one button. Compute the payload explicitly from `ProwPath` (e.g. `gs://<bucket>/<path>` / `s3://...` for the directory case, `data-copy` on the button or on the row) and copy that. This also removes the need for the href rewrite above.
- excerpt: |
    var link = btn.parentElement && btn.parentElement.querySelector('a');
    if (!link) return;
    copyText(link.href).then(function() {

### [nit] Name sorting starts descending
- where: `gcsweb/cmd/gcsweb/templates.go:194`
- concern: The toggle always goes `none -> desc -> asc`, so the first click on Name gives Z->A; a directory listing conventionally sorts names ascending first (descending is the sensible default only for Size/Modified). Consider a per-column initial direction, and set `aria-sort` on the active header so the state is announced.
- excerpt: |
    var next = current === 'none' ? 'desc' : (current === 'desc' ? 'asc' : 'none');

### [nit] `formatSize` tops out at gigabytes
- where: `gcsweb/cmd/gcsweb/gcsweb.go:668-681`
- concern: `units` stops at `G`, so a 2 TiB object renders as `2048.0G` -- and `TestFormatSize` (`gcsweb/cmd/gcsweb/gcsweb_test.go:951`) asserts that as expected output. Adding `T` (and `P`, or a generic loop to exabytes) is a two-line change; if the current range is deliberate, a comment saying so would help.
- excerpt: |
    units := []string{"K", "M", "G"}
    val := float64(size) / unit
    i := 0
    for i < len(units)-1 && math.Round(val*10)/10 >= unit {

### [nit] Clipboard failures are silently dropped
- where: `gcsweb/cmd/gcsweb/templates.go:276-289`
- concern: `copyText(...).then(...)` has no rejection handler, so when both `navigator.clipboard` and `execCommand('copy')` fail (insecure context, permissions) the user sees nothing and the console gets an unhandled rejection. A `.catch` that flips the title to "Copy failed" would be enough.
- excerpt: |
    copyText(link.href).then(function() {
        var useEl = btn.querySelector('use');
        if (useEl) useEl.setAttribute('href', '#icon-check');

### [question] Paths are interpolated into an `href` with `text/template`
- where: `gcsweb/cmd/gcsweb/templates.go:328`
- concern: `Breadcrumbs` values come from the request path, and the content-header template is parsed with `text/template`, so a path segment containing `"` or `<` is emitted unescaped into attribute and text context. I confirmed this is reachable (`/gcs/bucket/"><script>alert(1)</script>/` renders a live `<script>`), but it is pre-existing -- the same escaped-free echo already existed in `<h3>{{.Path}}</h3>` and in the `..` row's href. This PR adds more sinks to an existing hole, so it is worth a follow-up (switching the listing templates to `html/template` would escape `{{.Name}}`/`{{.URL}}` and reject unsafe schemes) rather than blocking this PR on it.
- excerpt: |
    <h3>/{{range .Breadcrumbs}}<a href="{{.URL}}">{{.Name}}</a>/{{end}}</h3>

## Checked
- `go test ./gcsweb/...` and `go vet ./gcsweb/cmd/gcsweb` pass; `gofmt -l` is clean.
- Breadcrumb URL construction is correct for `/gcs` and `/s3`, including the bucket-root case; `Render` appends a trailing slash before trimming, so `displayPath` is never empty in practice.
- Sorting JS only touches `li.grid-row`; header row, parent `..` row, and the `Next page` anchor stay put, and rows are reinserted before the node that followed the last row. Third click on a column restores the original order from the captured indexes.
- `formatSize` rollover matches the tests, including `1048525 -> 1.0M` and `1023 -> 1023B`.
- The download snippet uses `ProwPath.FullPath`, so it is unaffected by alias rewriting of the request path.
- S3 rows keep relative `/s3/...` hrefs; only the GCS branch changes behavior.

## Open questions
- Was moving GCS file links to `storage.googleapis.com` intentional? If yes, how are deployments using `--oauth-token-file`/`--gcs-credentials-file`/`--use-default-credentials` supposed to keep working? If no, can the href stay as-is and only the copy payload be external?
- Should the copy payload be `gs://bucket/object` (as the description implies, and what `gcloud storage cp` accepts) or the public HTTPS URL? The two are not interchangeable for private buckets.
- Is dropping the `gsutil` instructions acceptable for deployments still on older SDK images, or should it stay alongside `gcloud storage` for a release?
