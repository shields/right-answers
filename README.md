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
tasks (`make build`, `test`, `lint`, `fmt`, `run`). Prefer `make` targets over
documenting raw commands. `make lint` and `make fmt` should cover everything in
the project, including non-code files such as Markdown, JSON, YAML, and TOML.
Format Markdown, JSON, YAML, and TOML with
[`bun fmt`](typescript.md#formatting).

### Test coverage

Require 100% test coverage in every language, and have `make coverage` fail
below it. Each language guide gives the mechanism.

### Git hooks

Use [Lefthook](https://lefthook.dev/) for git hooks, with a single `pre-commit`
command that runs `make lint`, as [`lefthook.yml`](lefthook.yml) does. All
format and lint logic lives in the Makefile, so commits and CI run the same
checks. Don't pass `--no-verify`.

### Unicode

Non-ASCII characters are welcome in documentation, comments, and even variable
names where they improve clarity — for example, en dashes, em dashes, Greek
letters (`θ`, `λ`), and mathematical symbols. Use emoji sparingly.

### Version policy

Always use the latest stable version of languages, tools, and dependencies. Do
not pin to older versions without a specific, documented reason.

### Commit messages

Write plain imperative sentences, without Conventional Commits prefixes (`fix:`,
`feat:`, `chore:`, etc.).

## Guides

- [Python](python.md)
- [Go](go.md)
- [Rust](rust.md)
- [Swift](swift.md)
- [TypeScript/JavaScript](typescript.md)
- [CI](ci.md): GitHub Actions and Renovate
- [Containers](containers.md)
- [Static sites](static-sites.md): Cloudflare Workers Static Assets

## English

Follow the [Chicago Manual of Style](https://www.chicagomanualofstyle.org/) for
prose, documentation, and commit messages. Local rules, including departures
from it:

- Titles and headings use sentence case, not headline (title) case.
- Spell out zero through nine in running text; use numerals for all other
  numbers.
- Em dashes (—) take no surrounding spaces, except in code comments, where they
  do.
- Write "Wi-Fi", not "WiFi".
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

- **MathML.** Its text runs together: one-half reads "12". See [Math](#math).
- **AVIF and JPEG XL images.** They do not decode, and `<picture>` still chooses
  a `<source>` by its `type`, so the fallback `<img>` never loads. Use WebP,
  JPEG, PNG, GIF, or SVG.
- **Fonts with CFF outlines**, which most `.otf` files have. The font is
  rejected, and text takes the next family. Use TrueType (`glyf`) outlines.
- **Variable fonts.** The font loads, but every weight is drawn as the default
  instance. Use static instances.
- **WebAssembly, service workers, IndexedDB, `FileReader`, WebGL, and Web
  Audio.** Each is undefined.

### Math

Render mathematical notation to inline SVG when the site is built, with the
expression in words as its accessible name; do not use MathML, or MathJax or
KaTeX in the browser. Write an expression that needs no two-dimensional layout
as HTML text, with `<var>`, `<sup>`, and `<sub>`.

## Markdown

Markdown for human readers, which will be rendered to HTML, follows the
[HTML](#html) conventions. Markdown for agents (`AGENTS.md`, everything in this
repository) is treated like code comments.

### Diagrams

Use [Mermaid](https://mermaid.js.org/) for diagrams instead of ASCII art.
