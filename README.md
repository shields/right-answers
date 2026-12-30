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

# Style and best practices

This repository documents shared conventions used across projects. Individual
repositories should reference this as the canonical source.

## General

### Makefiles

Every project should have a `Makefile` as the standard entry point for common
tasks: building, testing, linting, formatting, and running. Prefer `make`
targets over documenting raw commands.

Typical targets:

- `make build`
- `make test`
- `make lint`
- `make fmt`
- `make run`

`make lint` and `make fmt` should cover everything in the project, including
non-code files such as Markdown, JSON, YAML, and TOML.

### Git hooks

Use [Lefthook](https://lefthook.dev/) for git hooks. Single Go binary, no
runtime dependency. The convention is one hook, one command:

```yaml
pre-commit:
  commands:
    lint:
      run: make lint
```

All format and lint logic lives in the Makefile, so local commits and CI run the
same command. If `make lint` fails, run `make fmt` and re-stage. Don't pass
`--no-verify`.

### Unicode

Non-ASCII characters are welcome in documentation, comments, and even variable
names where they improve clarity — for example, en dashes, em dashes, Greek
letters (`θ`, `λ`), and mathematical symbols. Use emoji sparingly.

### Version policy

Always use the latest stable version of languages, tools, and dependencies. Do
not pin to older versions without a specific, documented reason.

### Commit messages

Do not use Conventional Commits prefixes (`fix:`, `feat:`, `chore:`, etc.).
Write plain imperative sentences. Follow the conventions in the
[English](#english) section for prose style.

## Languages

- [Python](python.md) — uv, Ruff, ty
- [Go](go.md) — `go tool`, gofumpt, golangci-lint
- [Rust](rust.md) — edition 2024, strict Clippy, llvm-cov
- [Swift](swift.md) — SwiftPM, swift-format, Swift Testing
- [TypeScript/JavaScript](typescript.md) — Bun, ESLint, typescript-eslint

## CI

See [ci.md](ci.md) for GitHub Actions and Renovate conventions.

## Containers

See [containers.md](containers.md) for container image conventions, including
Distroless base images and ko for Go.

## Static sites

See [static-sites.md](static-sites.md) for sites served from Cloudflare Workers
Static Assets: deployment, URLs, response headers, and assets.

## English

Follow the [Chicago Manual of Style](https://www.chicagomanualofstyle.org/) for
prose, documentation, and commit messages. Notable CMOS conventions:

- Use the serial (Oxford) comma.
- Use an em dash (—) without surrounding spaces.
- Write "Wi-Fi", not "WiFi".

Local rules, including departures from CMOS:

- Titles and headings use sentence case, not headline (title) case.
- Spell out zero through nine in running text; use numerals for all other
  numbers. (This is CMOS's alternative rule, not its general rule.)
- In code comments, surround em dashes with spaces.
- Write "naïve" with a diaeresis, not "naive".
- Write "kB" (1000 bytes) or "KiB" (1024 bytes), never "KB".
- Use "allowlist" and "denylist", not "whitelist" and "blacklist". Applies to
  prose and to code identifiers.

## HTML

### Status pages

- Distinguish what the application requested, what the controller accepted, and
  what the device reported.
- Show the time of the last successful observation separately from the time the
  value last changed.
- If the live connection drops, keep the last readings visible and mark them
  stale. Clear the warning only when a new report arrives.
- Follow the system color scheme without a page-level switch.

### Typography

- Use curly quotes (“ ” ‘ ’), not straight quotes.
- Use en dashes (–) for ranges.
- Use the minus sign (−, U+2212) for negative numbers and subtraction, not a
  hyphen.
- Use a narrow no-break space (U+202F) between a number and its unit, for
  example, “12 km”.

### Lockdown Mode

Pages must work in Safari's
[Lockdown Mode](https://support.apple.com/en-us/105120). It drops the features
below without an error, and markup cannot supply a fallback for any of them, so
do not depend on them:

- **MathML.** The elements are not recognized, and their text runs together:
  one-half reads "12". See [Math](#math).
- **AVIF and JPEG XL images.** They do not decode, and `<picture>` still chooses
  a `<source>` by its `type`, so the fallback `<img>` never loads. Use WebP,
  JPEG, PNG, GIF, or SVG.
- **Fonts with CFF outlines**, which most `.otf` files have. The font is
  rejected, and text takes the next family. Use TrueType (`glyf`) outlines.
- **Variable fonts.** The font loads, but every weight is drawn as the default
  instance. Use static instances.
- **WebAssembly, service workers, IndexedDB, `FileReader`, WebGL, and Web
  Audio.** Each is undefined, so a page must work without them.

### Math

Render mathematical notation to inline SVG when the site is built, with the
expression in words as its accessible name. Do not use MathML, which
[Lockdown Mode](#lockdown-mode) does not render, or MathJax or KaTeX running in
the browser. Write an expression that needs no two-dimensional layout as HTML
text, with `<var>`, `<sup>`, and `<sub>`.

## Markdown

Markdown for human readers, which will be rendered to HTML, follows the
[HTML](#html) conventions. Markdown for agents (`AGENTS.md`, everything in this
repository) is treated like code comments.

### Formatting

Use `bun fmt` to format Markdown, JSON, YAML and TOML, such as
[`.ruff.toml`](.ruff.toml); see [TypeScript](typescript.md#formatting).

### Diagrams

Use [Mermaid](https://mermaid.js.org/) for diagrams instead of ASCII art.
Mermaid renders natively on GitHub and in most documentation tools.

````markdown
```mermaid
graph LR
    A[Input] --> B[Process]
    B --> C[Output]
```
````
