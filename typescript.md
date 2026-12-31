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

Use [Bun](https://bun.sh/) as the package manager and test runner, never npm,
yarn, or pnpm.

Pin Bun as a locked dependency, since `bun fmt` and `bun check` take their
versions from it. Do not add the `bun` package: with `ignore-scripts=true` its
postinstall script is skipped, and the stub left behind shadows the real Bun
under `bun run`. Declare the platform packages as optional dependencies at one
exact version:

```sh
bun add --optional --exact @oven/bun-darwin-aarch64 @oven/bun-linux-aarch64 @oven/bun-linux-x64
```

Also set `"packageManager": "bun@V"` in `package.json`, where `V` is the version
of those packages. `oven-sh/setup-bun` with `bun-version-file: package.json`
installs that version, as does Cloudflare Workers Builds. With no version,
`setup-bun` downloads the newest Bun, without a cooldown, in jobs that may hold
deploy tokens. `packageManager` and the platform packages must stay equal: the
shared `base.json5` has Renovate update them and `@types/bun` in one pull
request, and the `Makefile` block fails when this machine's package differs from
`packageManager`.

Run the installed binary from the `Makefile`: copy the Bun block from this
repository's [`Makefile`](Makefile), from `.DEFAULT_GOAL` through the
`bun-install` recipe, with its comments. Every target that runs Bun depends on
`bun-install` and calls `$(BUN)` (`$(BUN) x` for `bunx`, `$(BUN) run` for
scripts), and `install` depends on `bun-install` too. A file target lists
`bun-install` after `|`, so that the phony target does not rebuild it on every
`make`, and lists `bun.lock` as an ordinary prerequisite if a dependency update
must rebuild it. Keep the project's own lifecycle scripts, such as `postinstall`
and `prepare`, fast and safe to repeat: unless `ignore-scripts` is set, every
`make` runs them. Bun does not serialize installs from separate `make`
processes, so on a stale checkout run one `make` first. Put the block after the
default target or set `.DEFAULT_GOAL`, so that `bun-install` is not the default.

A space in the checkout path is not supported. A repo that builds on Windows
puts the block in the `else` branch of `ifeq ($(OS),Windows_NT)`; the Windows
branch sets `BUN := bun` and gives `bun-install: bun.lock` the one command
`bun install --frozen-lockfile`. Hooks and scripts outside make that run Bun
compute the same path or call `make`.

In CI, run `oven-sh/setup-bun` with `bun-version-file: package.json` and
`no-cache: true`, then `make`. Without `no-cache`, `setup-bun` saves its `bun`
binary to the Actions cache when the job ends, after every other step could have
replaced it, and later jobs restore and run that copy.

Run project tools in recipes with `$(BUN) run --bun --no-install <tool>`:
`--bun` runs the tool on Bun, which loads TypeScript configuration such as
`eslint.config.ts` without `jiti`, and `--no-install` blocks automatic installs.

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

Type-check only (`noEmit: true`), starting from the shared
[`tsconfig.json`](tsconfig.json). Keep `erasableSyntaxOnly`, so that the code
runs under Node.js type stripping.

## Linting

Use [ESLint](https://eslint.org/) with the shared
[`eslint.config.ts`](eslint.config.ts): typescript-eslint's strict and stylistic
type-checked sets, eslint-plugin-unicorn's `unopinionated` set, `eqeqeq`, and
`eslint-config-prettier` last.

## Naming

Uppercase acronyms and initialisms in full — `HTTPClient`, `parseHTML`,
`userID`, not `HttpClient`.

## Formatting

Use `bun fmt`, Bun's built-in formatter, for code, Markdown, JSON, YAML and
TOML; `bun fmt --check` verifies it. It follows Prettier's defaults; the shared
[`bunfig.toml`](bunfig.toml) sets only `proseWrap` in `[fmt]`.

Add no Prettier configuration (`.prettierrc*`, `prettier.config.*`, or a
`prettier` key in `package.json`), and run `bun fmt --no-config` (with `--check`
to verify) so that one in a parent directory cannot apply: any of them makes
`bun fmt` hand TOML to Prettier's plugin. `--no-config` still applies `[fmt]`.
The exception is a project with files that only a Prettier plugin formats, such
as Astro. There, list `prettier-plugin-astro` and `prettier-plugin-toml` under
`plugins` in `.prettierrc`, install both and `prettier`, and drop `--no-config`;
`bun fmt` skips files whose plugin is not listed and fails if a listed one is
not installed. `bun fmt` leaves TOML code blocks in Markdown as written.

## Testing

Use `bun test` with 100% line and function coverage thresholds, from the shared
[`bunfig.toml`](bunfig.toml). Bun checks nothing finer: it accepts a
`statements` threshold and ignores it. Keep `coverage = true`: Bun enforces
thresholds only when coverage is on.

Bun reports only the files that the tests load, so a source file that no test
imports passes unseen. Have one test import every source file.

Run the tests as `bun test --isolate`. Without the flag, a global that one test
file sets is still there in later files, and the file order differs between
machines. `bunfig.toml` has no setting for it.

## Logging

Use [pino](https://getpino.io/) for structured logging.
