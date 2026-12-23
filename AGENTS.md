# provider-upjet-noderings

Crossplane provider for NodeRings, generated with Upjet from the NodeRings Terraform provider.

## Commands

The Makefile comes from the Crossplane `build` submodule: run `make submodules` once after cloning.

- `make check`: full gate (lint, go.mod tidy check, unit tests). Run before finishing.
- `make lint`: golangci-lint v2.16.0, downloaded by the Makefile; the same version CI runs.
- `make fmt`: fix formatting (gofmt, goimports) in hand-written files.
- `make reviewable`: `make generate` plus lint and tests; run it after changing `config/`.
- One package: `go test ./config/...` or `go test ./internal/clients/...`
- `make hooks`: enable the pre-push lint hook (once per clone).

`make e2e` and `make uptest` need a cluster and NodeRings credentials. Do not run them unless asked.

## Generated code

Generated, never edit by hand: every `zz_*.go` file, `apis/` (except `apis/generate.go`, `doc.go`,
`register.go` and `types.go` in the `v1alpha1`/`v1beta1` ProviderConfig packages),
`internal/controller/` (except `providerconfig/`), `package/crds/` and `examples-generated/`.
Change `config/external_name.go`, `config/groups.go` or `config/provider.go`, then run `make generate`
and commit the result with your change. Generated files are excluded from lint.

## Rules

- Never silence a check (nolint, eslint-disable, noqa, type: ignore, `as any`, rubocop:disable) to get
  green. Fix the cause. A suppression needs the specific rule name and a reason, as in
  `//nolint:staticcheck // still handling cluster-scoped behavior`.
- `.golangci.yml` follows the upstream Upjet provider template; keep changes to it small so
  template updates still apply.
- A new Terraform resource needs entries in `config/external_name.go` and `config/groups.go`,
  or `make test` fails.
- CRD kinds, groups and field names are public API: do not rename them.
