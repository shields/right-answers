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

Install dependencies with `make install`, then run project tools with
`bun run --bun --no-install <tool>`. This uses installed binaries, selects Bun's
runtime, and disables automatic dependency installation. Bun loads TypeScript
configuration files natively.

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
plugin. A project without such files runs `bun fmt --no-config` and
`bun fmt --no-config --check`, which ignore any Prettier configuration, still
apply `[fmt]`, and need no Prettier or plugin. A project with such files lists
`prettier-plugin-astro` and `prettier-plugin-toml` under `plugins` in
`.prettierrc` and installs `prettier` and both plugins; without the entry
`bun fmt` skips those files, and with the entry but without the packages it
fails. `bun fmt` leaves TOML code blocks in Markdown as written.

## Testing

Use `bun test` with 100% coverage thresholds. A shared
[`bunfig.toml`](bunfig.toml) is provided in this repository. Bun enforces
`coverageThreshold` only when coverage collection is on, so the config also sets
`coverage = true`.

## Logging

Use [pino](https://getpino.io/) for structured logging:

```ts
import pino from "pino";

const log = pino();
log.info({ method: req.method, path: req.url }, "request handled");
```
