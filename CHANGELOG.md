# Changelog

All notable changes to the Truvity fork of amazon-eks-pod-identity-webhook are documented here.

## v2.0.18

- Dependency updates.

## v2.1.0

- New value `pki.certManager.certificate.privateKey` (`algorithm`, `size`) chooses the private key of the cert-manager serving certificate. It is empty by default, which renders the same manifests as before.

## v2.0.17

- Dependency updates.

## v2.0.16

- Dependency updates.

## v2.0.15

- Dependency updates.

## v2.0.14

- Dependency updates.

## v2.0.13

- Dependency updates.

## v2.0.12

- Dependency updates.

## v2.0.11

- Dependency updates.

## v2.0.10

- Dependency updates.

## v2.0.9

- Dependency updates.

## v2.0.8

- Dependency updates.

## v2.0.7

- Dependency updates.

## v2.0.6

- Dependency updates.

## v2.0.5

- Dependency updates.

## v2.0.4

- Dependency updates.

## v2.0.3

- Dependency updates.

## v2.0.2

- Dependency updates.

## v2.0.1

Conformance to `truvity/policy`'s component contract (`docs/contracts/component.md`,
rules C3, C4, C5, C7, C8, C9) — no behavioural change to the webhook binary
or the chart's rendered output.

- Added `tests/golden/amazon-eks-pod-identity-webhook/default.yaml` and
  `tests/cases/amazon-eks-pod-identity-webhook/default.yaml` (the values
  the golden is rendered from), plus `tests/invalid/amazon-eks-pod-identity-webhook/`
  fixtures proving `values.schema.json` refuses an unknown top-level key
  and a missing `config.defaultAwsRegion`; `chart-lint` diffs the golden
  and loops every invalid fixture (C3).
- Vendored `hack/leak-canary.sh` from `truvity/ci-workflows` and wired it
  into `just check`, with narrow, per-pattern exclusions for AWS's own
  documented example account IDs in upstream fixtures, the ARN-validating
  regexp in `pkg/cache/cache.go`, the in-cluster DNS suffix built in
  `cmd/webhook/main.go`, and the Kubernetes ServiceAccount token-mount
  convention (C4).
- Reformatted CHANGELOG headings to `## vX.Y.Z — date` (C5).
- `renovate.json`'s `extends` now names only `github>truvity/ci-workflows`,
  with the overrides beyond it documented (C7).
- Restructured `README.md` to the contract's required headings, in order,
  and fixed its worked install example to set the now-required
  `config.defaultAwsRegion` (C8).
- Added `.github/policy-conformance.yaml`, declaring this repository's
  `LICENSE` exempt from the contract's MIT-at-root rule as a derivative
  of the Apache-2.0 `aws/amazon-eks-pod-identity-webhook` (C9).
- Rewrote "Why This Fork Exists" to state the fork's actual purpose —
  packaging (chart, multi-arch images, dependency upkeep, security
  scanning), not carrying a code patch — now that the `admission/v1` fix
  is upstream and this fork's Go source tracks upstream unchanged by
  policy. Added a "When This Fork Goes Away" section naming the two
  exit conditions.

## v2.0.0

**Breaking:** `config.defaultAwsRegion` no longer defaults to `us-east-1`; it is now required and must be set explicitly to the AWS region for your cluster (component contract rule C13: estate facts are inputs, never defaults). Set it via `--set config.defaultAwsRegion=eu-central-1` (or your region) when installing the chart. Helm validation now rejects charts rendered without this value.

## v1.0.9

- Fixed `charts/amazon-eks-pod-identity-webhook/templates/serviceaccount.yaml`: a non-empty `serviceAccount.annotations` failed to render (`expected string; got map`). `tpl` was called as `toYaml . | tpl .`, passing it the piped YAML string as its *template* argument and the annotations map as its *context* argument — backwards. Fixed to `tpl (toYaml .) $`. `chart-lint` now renders a chart with non-empty `serviceAccount.annotations` and checks the ServiceAccount carries them.

## v1.0.8

- Synced with upstream `aws/amazon-eks-pod-identity-webhook` (merge of `81bcb64`; no tree change, the fork was already ahead).
- Kubernetes 1.36 compatibility re-verified: resolved since v0.6.16-truvity.1 (`admission/v1`, `k8s.io/*` on the v0.36 line); README carries a dated `Fork status` section.
- Release notes name the image where it actually publishes (`…/amazon-eks-pod-identity-webhook/webhook`); `renovate.json` extends the shared preset; ci-workflows pins moved to v3.13.1.

## v0.6.17-truvity.1 — 2026-07-04

### Changed
- Go toolchain updated to 1.26.4 via devbox (security: CVE-2026-42504 mime quadratic complexity)
- devbox packages updated (govulncheck 1.3.0→1.5.0, just 1.51.0→1.54.0, just-lsp 0.4.5→0.4.7, helm 4.2.0→4.2.2)
- All Go dependencies updated to latest versions:
  - github.com/aws/aws-sdk-go-v2 v1.42.0→v1.42.1
  - github.com/aws/smithy-go v1.27.1→v1.27.3
  - github.com/go-openapi/swag v0.23.0→v0.27.0 (modularized)
  - github.com/prometheus/common v0.67.5→v0.69.0
  - golang.org/x/net v0.55.0→v0.56.0
  - golang.org/x/oauth2 v0.34.0→v0.36.0
  - sigs.k8s.io/structured-merge-diff/v6 v6.3.2→v6.4.0

### Upstream
- Checked upstream aws/amazon-eks-pod-identity-webhook: only new commit is `golang.org/x/net` CVE bump to v0.55.0 (already included in our previous Renovate update, now superseded by v0.56.0)

### Security
- Go 1.26.4 fixes CVE-2026-42504 (mime: quadratic complexity in WordDecoder.DecodeHeader)
- golang.org/x/net v0.56.0 addresses CVE-2026-33814, CVE-2026-39821, CVE-2026-25680/25681/27136/42502/42506
- govulncheck reports no known vulnerabilities in dependency tree

## v0.6.16-truvity.4 — 2026-06-21

### Fixed
- devbox.json: use `kubernetes-helm` package name (not `helm` — segfaulted in CI)
- devbox.json: add `GOEXPERIMENT=jsonv2` env var
- devbox.json: add `gopls`, `just-lsp` packages (matches org repos)

## v0.6.16-truvity.3 — 2026-06-21

### Changed
- **Build: Dockerfile → GoReleaser + ko** — pure ko-based container image on `distroless/static:nonroot`, no Docker-in-Docker, no bootstrapped Go toolchain
- **CI: devbox + Justfile** — single `just check` job (build + test + lint + vuln), matches org-wide pattern
- **Dependency management: Dependabot → Renovate** — self-hosted renovate bot with automerge for non-major updates
- **Security workflow** — separate `security.yaml` with govulncheck + Trivy (weekly + push/PR)
- **Devbox update workflow** — weekly automated devbox package updates
- **golangci-lint** — v2 config with gocritic, gosec, gocyclo, misspell, unparam, nolintlint
- **devbox.json** — added golangci-lint, goreleaser, just, helm
- **Merged upstream** — Go 1.26.4 bump (v0.6.17 tag content)

### Added
- `Justfile` with standard targets (fmt, build, test, lint, vuln, check, snapshot, helm-lint, helm-package)
- `.golangci.yml` (v2 schema, aligned with org standards)
- `.goreleaser.yaml` (ko-based multi-arch image, binary archives, GitHub release)
- `.editorconfig`
- `renovate.json`
- `CHANGELOG.md`
- README badges (CI, Release, Go Report Card, License)
- Devbox-update, Renovate, Security GitHub workflows

### Removed
- `Dockerfile` (replaced by ko)
- `.go-version` (devbox manages Go)
- `.github/dependabot.yml` (replaced by Renovate)
- `dependabot-auto-merge.yaml` workflow

## v0.6.16-truvity.2 — 2026-05-23

### Fixed
- Restored Helm chart and chart release workflow

## v0.6.16-truvity.1 — 2026-05-22

### Added
- **admission/v1 migration** — webhook uses `admission/v1` (upstream uses deprecated `v1beta1` removed in K8s 1.35)
- Set `TypeMeta` (APIVersion + Kind) on `AdmissionReview` responses (required by v1 API server)
- GitHub Actions CI: build, test, govulncheck, Trivy scanning
- Release workflow: multi-arch Docker image to GHCR
- Devbox environment

### Changed
- Dependencies bumped to k8s.io v0.36.1 (Kubernetes 1.36 / Talos 1.13 compatible)
- `go-jose/v4` bumped to v4.1.4 (CVE fix)

### Removed
- AWS-specific build/test workflows
- Makefile (replaced by `go build`)
