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

# TypeScript/JavaScript

## Tooling

Use [Bun](https://bun.sh/) as the package manager and test runner. Use
`bun install` and `bun.lock` for dependency management. Do not use npm, yarn, or
pnpm.

Pin Bun as an ordinary locked dependency, since `bun fmt` and `bun check` take
their versions from Bun. Do not add the `bun` package: its binary comes from a
postinstall script, so with `ignore-scripts=true` (as in a hardened `.npmrc`)
`node_modules/.bin/bun` is a stub, and `bun run` puts it first on `PATH`.
Declare the platform packages, which hold the real binary and need no script, as
optional dependencies at one exact version. `bun install` installs only the one
for the machine, and `bun.lock` holds an integrity hash for each:

```sh
bun add --optional --exact @oven/bun-darwin-aarch64 @oven/bun-linux-aarch64 @oven/bun-linux-x64
```

Also set `"packageManager": "bun@V"` in `package.json`, where `V` is the version
of those packages. CI bootstraps from it: `oven-sh/setup-bun` with
`bun-version-file: package.json` installs that version, where with no version it
downloads the newest Bun unpinned and without a cooldown, in jobs that may hold
deploy tokens. Cloudflare Workers Builds reads it too. Bun ignores
`packageManager` and `setup-bun` ignores `dependencies`, so the two must stay
equal: the shared `base.json5` has Renovate update them and `@types/bun` in one
pull request, and the `Makefile` below fails when this machine's package differs
from `packageManager`.

Run the installed binary in the `Makefile`, with the block below. Every target
that runs Bun depends on `bun-install` and calls `$(BUN)` (`$(BUN) x` for
`bunx`, `$(BUN) run` for scripts). A file target lists `bun-install` after `|`,
as an order-only prerequisite, since a phony prerequisite would rebuild it on
every `make`, and lists `bun.lock` as an ordinary prerequisite if a dependency
update must rebuild it. `bun-install` runs `bun install` on every `make`, so a
fresh checkout and a stale `node_modules` after a Renovate bump install first,
and an up-to-date one changes nothing. Unless `ignore-scripts` is set, each run
also runs the project's own lifecycle scripts, such as `postinstall` and
`prepare`, so keep them fast and safe to repeat. The exported `PATH` gives the
scripts and tools that recipes run the same Bun. A platform with no pinned
package, such as an x86-64 shell under Rosetta, fails before anything is
installed. A build that does not run fails with a message that says how to
replace it. One `make` installs once under `-j`, but Bun does not serialize
installs from separate `make` processes, so on a stale checkout run one `make`
first. Make `install` depend on `bun-install`, and put the block after the
default target or set `.DEFAULT_GOAL`, so that `bun-install` is not the default:

```make
.DEFAULT_GOAL := lint

# package.json pins Bun as its platform builds. Recipes run this machine's as
# $(BUN) because GNU Make 3.81, which macOS ships, finds a recipe's command on
# the PATH it started with; the scripts that recipes run get the exported PATH.
BUN_BUILD := bun-$(shell uname -sm | LC_ALL=C tr 'A-Z ' 'a-z-' | sed 's/arm64/aarch64/; s/x86_64/x64/')
BUN := $(CURDIR)/node_modules/@oven/$(BUN_BUILD)/bin/bun
BUN_VERSION := $(or $(shell sed -n 's/.*"@oven\/$(BUN_BUILD)":[[:space:]]*"\([^"]*\)".*/\1/p' package.json),none)
export PATH := $(dir $(BUN)):$(PATH)

# Every target that runs Bun depends on bun-install, which runs on every make:
# bun install finds what is out of date and changes nothing otherwise. bun.lock
# is a prerequisite because, with no lockfile, bun install --frozen-lockfile
# installs whatever it resolves and succeeds. CI bootstraps from packageManager,
# so it must equal the pinned version. The install runs the pinned build when it
# is current and otherwise a Bun from outside node_modules, since the build it
# replaces may be broken or too old to read bun.lock. Its report goes to stderr
# so that stdout carries only the output of the targets that depend on it. bun
# install only warns when a download fails and keeps an older build, so the
# version is checked afterwards. The recipe deletes nothing in node_modules,
# since another make's install may be writing the build.
.PHONY: bun-install
bun-install: bun.lock
	@grep -q '"packageManager":[[:space:]]*"bun@$(BUN_VERSION)"' package.json || { echo "package.json must pin @oven/$(BUN_BUILD) and set packageManager to bun@ that version." >&2; exit 1; }
	@if test "$$($(BUN) --version 2>/dev/null)" = "$(BUN_VERSION)"; then $(BUN) install --frozen-lockfile >&2; else PATH='$(subst ','\'',$(subst $(dir $(BUN)):,,$(PATH)))' bun install --frozen-lockfile >&2; fi
	@test "$$($(BUN) --version 2>/dev/null)" = "$(BUN_VERSION)" || { echo "bun install did not install Bun $(BUN_VERSION) at $(BUN). Remove node_modules/@oven/$(BUN_BUILD)/package.json and run make again; if that fails, run bun pm cache rm first." >&2; exit 1; }
```

A space in the checkout path is not supported. A repo that builds on Windows
puts the block in the `else` branch of `ifeq ($(OS),Windows_NT)`. Its Windows
branch runs the Bun on `PATH` (`BUN := bun`) and gives `bun-install` the same
`bun.lock` prerequisite and a recipe that only runs
`bun install --frozen-lockfile`, without the checks, which need the computed
path. Hooks and scripts outside make that run Bun compute the same path or call
`make`.

In CI, run `oven-sh/setup-bun` with `bun-version-file: package.json` and
`no-cache: true`, then `make`. Without `no-cache`, `setup-bun` saves its `bun`
binary to the Actions cache when the job ends, after every other step could have
replaced it, and later jobs restore and run that copy.

Run project tools in recipes with `$(BUN) run --bun --no-install <tool>`. This
selects Bun's runtime and disables automatic dependency installation. Bun loads
TypeScript configuration files natively.

Match Renovate's [cooldown](ci.md#cooldowns) with
`install.minimumReleaseAge = 259200` (seconds), as the shared
[`bunfig.toml`](bunfig.toml) does. Exempt a vetted release as `name@1.2.3`, not
by name.

## Type checking

Type-check with `bun check`, Bun's built-in checker. It follows TypeScript 7,
reads `tsconfig.json`, and needs no `typescript` package. typescript-eslint
still needs the 6.0 API, so install that for ESLint, aliased as
[TypeScript 6.0 recommends](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-60):

```sh
bun add -d --exact typescript@npm:@typescript/typescript6
```

If `tsconfig.json` sets `incremental` or `composite`, `bun check` writes
`tsconfig.bun-check.tsbuildinfo`; add `*.tsbuildinfo` to `.gitignore`. If
`package.json` has a script named `check`, `fmt`, `lint` or `compile`,
`bun <name>` runs that script; pass `--no-script` for the built-in command.

## TypeScript configuration

Use TypeScript in type-checking-only mode (`noEmit: true`).

A shared [`tsconfig.json`](tsconfig.json) is provided in this repository. Enable
all strict checks and then some. Key flags beyond `strict`:

- **`noUncheckedIndexedAccess`** — index signatures return `T | undefined`,
  catching a common class of runtime errors.
- **`exactOptionalPropertyTypes`** — distinguishes between a missing property
  and one explicitly set to `undefined`.
- **`erasableSyntaxOnly`** — ensures the code runs under Node.js type stripping
  without a build step.

## Linting

Use [ESLint](https://eslint.org/) with
[typescript-eslint](https://typescript-eslint.io/) and
[eslint-plugin-unicorn](https://github.com/sindresorhus/eslint-plugin-unicorn).

Enable the strictest type-checked rule sets:

- `tseslint.configs.strictTypeChecked`
- `tseslint.configs.stylisticTypeChecked`
- `unicorn.configs.unopinionated`

Require `eqeqeq`. A shared [`eslint.config.ts`](eslint.config.ts) is provided in
this repository. It includes
[eslint-config-prettier](https://github.com/prettier/eslint-config-prettier) as
the final config entry to disable rules that conflict with Prettier.

## Naming

Uppercase acronyms and initialisms in full — `HTTPClient`, `parseHTML`,
`userID`, not `HttpClient`. The ecosystem has no enforced default, so we settle
it here.

## Formatting

Use `bun fmt`, Bun's built-in formatter, for code, Markdown, JSON, YAML and
TOML; `bun fmt --check` verifies it. It follows Prettier's defaults; the shared
[`bunfig.toml`](bunfig.toml) sets only `proseWrap` in `[fmt]`.

Do not add a Prettier configuration (`.prettierrc`, `.prettierrc.*`,
`prettier.config.*`, or a `prettier` key in `package.json`) unless the project
has files that only a Prettier plugin formats, such as Astro. Any of them, in
the project or a directory above it, makes `bun fmt` hand TOML to Prettier's
plugin. Without such files, run `bun fmt --no-config` and
`bun fmt --no-config --check`: they ignore any Prettier configuration, still
apply `[fmt]`, and need no Prettier or plugin. With such files, list
`prettier-plugin-astro` and `prettier-plugin-toml` under `plugins` in
`.prettierrc` and install `prettier` and both plugins; `bun fmt` skips files
whose plugin is missing from the list and fails when a listed plugin is missing
from `node_modules`. `bun fmt` leaves TOML code blocks in Markdown as written.

## Testing

Use `bun test` with 100% coverage thresholds. A shared
[`bunfig.toml`](bunfig.toml) is provided in this repository. Bun enforces
`coverageThreshold` only when coverage collection is on, so the config also sets
`coverage = true`.

Run the tests as `bun test --isolate`. Without the flag, a global that one test
file sets is still there in later files, and the file order differs between
machines. `bunfig.toml` has no setting for it.

## Logging

Use [pino](https://getpino.io/) for structured logging:

```ts
import pino from "pino";

const log = pino();
log.info({ method: req.method, path: req.url }, "request handled");
```
