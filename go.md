<!--
Copyright © 2026 Michael Shields

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Go

## Tooling

Use [`go tool`](https://go.dev/doc/modules/managing-tools) to manage
project-specific tool dependencies rather than installing tools globally.

## CI

Set up Go with [`actions/setup-go`](https://github.com/actions/setup-go) and
`go-version-file: go.mod`, not a hardcoded version; the action also caches
modules and builds. Pin it per
[Workflow dependency locks](ci.md#workflow-dependency-locks).

## Linting and formatting

Format with `golangci-lint fmt` and lint with `golangci-lint run`, from
[golangci-lint v2](https://golangci-lint.run/) using the shared
[`.golangci.yml`](.golangci.yml). The config enables
[gofumpt](https://github.com/mvdan/gofumpt) as the formatter, so both commands
apply the same version of it.

## Test coverage

`go tool cover -func` undercounts coverage. It only counts top-level function
declarations (`*ast.FuncDecl`), so statements inside package-level function
literals (`var x = func() { ... }()`) are excluded. Parse the profile directly
instead:

```makefile
@LC_ALL=C awk 'NR>1{t+=$$2;if($$3>0)c+=$$2} \
  END{printf "Coverage: %.1f%%\n",(t>0?100*c/t:0); \
  if(c!=t){print "FAIL: coverage is not 100.0%";exit 1}}' $(COVERAGE_FILE)
```

`LC_ALL=C` keeps the decimal point a period, and comparing statement counts, not
the printed percentage, stops 99.95% rounding up to a passing `100.0%`.

## JSON

Use [`encoding/json/v2`](https://pkg.go.dev/encoding/json/v2) instead of
`encoding/json`, plus
[`encoding/json/jsontext`](https://pkg.go.dev/encoding/json/jsontext) for
token-level work. It has been generally available since Go 1.27; do not set
`GOEXPERIMENT=jsonv2` or add build tags.

The API changed before release, so knowledge of the experimental package may be
stale:

- The tag option that flattens a field into its parent is `embed`, not `inline`.
  Unrecognized tag options are ignored without error, so `inline` quietly
  produces a nested object.
- The `unknown` and `format` tag options are gone; `RejectUnknownMembers` is the
  only control over unknown members.

Defaults that differ from v1:

- Field names match case-sensitively.
- `omitempty` omits fields that encode as an empty JSON value, not Go zero
  values; use `omitzero` for numbers, booleans, and pointers.
- Nil slices and maps marshal as `[]` and `{}`, not `null`.
- Map keys are not sorted; pass `Deterministic(true)` when output must be
  stable.
- `time.Duration` has no default representation and fails to marshal.

The [Migrating to v2](https://pkg.go.dev/encoding/json#hdr-Migrating_to_v2)
section of the `encoding/json` documentation lists every difference and the
option that restores each v1 behavior.

## Logging

Log with [`log/slog`](https://pkg.go.dev/log/slog), not a third-party logging
library such as logrus, zap, or zerolog.
