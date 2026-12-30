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

# Rust

Use **edition 2024**. For simple CLIs, parse arguments manually rather than
using `clap`.

## Toolchain

Pin the latest stable Rust release in `rust-toolchain.toml` (look it up fresh —
don't guess from memory):

```toml
[toolchain]
channel = "X.Y.Z"  # the current stable release, fully specified
components = ["clippy", "rustfmt"]
profile = "minimal"
```

In CI, run `rustup toolchain install` with no toolchain argument, which reads
the release and components from `rust-toolchain.toml`.

Renovate updates the channel.

Match Renovate's [cooldown](ci.md#cooldowns) with
`global-min-publish-age = "3 days"` under `[registry]` in `.cargo/config.toml`.
Cargo before 1.100 ignores it with only a warning.

## Linting

Set the `all`, `pedantic`, `nursery`, and `cargo` lint groups to `deny`, and opt
in to the safety-relevant `restriction` lints by name —
[Clippy disrecommends enabling all of `restriction`](https://doc.rust-lang.org/stable/clippy/lints.html#restriction)
because it contains contradictory and stylistic lints:

```toml
[workspace.lints.rust]
unsafe_code = "forbid"

[workspace.lints.clippy]
all = { level = "deny", priority = -1 }
pedantic = { level = "deny", priority = -1 }
nursery = { level = "deny", priority = -1 }
cargo = { level = "deny", priority = -1 }
multiple_crate_versions = "allow"

# Panic safety
string_slice = "deny"
indexing_slicing = "deny"
unwrap_used = "deny"
panic = "deny"
todo = "deny"
unimplemented = "deny"
unreachable = "deny"
unwrap_in_result = "deny"
panic_in_result_fn = "deny"
# Silent-failure
unused_result_ok = "deny"
map_err_ignore = "deny"
assertions_on_result_states = "deny"
# Unsafe discipline (redundant with forbid(unsafe_code), kept for portability)
mem_forget = "deny"
undocumented_unsafe_blocks = "deny"
multiple_unsafe_ops_per_block = "deny"
unnecessary_safety_doc = "deny"
unnecessary_safety_comment = "deny"
# Numbers (the rest live in pedantic)
float_cmp_const = "deny"
lossy_float_literal = "deny"
# Easy wins
dbg_macro = "deny"
clone_on_ref_ptr = "deny"
verbose_file_reads = "deny"
tests_outside_test_module = "deny"
# Force every suppression deliberate + documented
allow_attributes = "deny"
allow_attributes_without_reason = "deny"
```

Allow `multiple_crate_versions`: transitive dependencies can require
incompatible versions of a crate. The restriction set follows
[Schwartz](https://emschwartz.me/your-clippy-config-should-be-stricter/), minus
`arithmetic_side_effects`, which fires almost only on capacity hints and bounded
loop counters that can't overflow.

Add a `clippy.toml` at the workspace root so `unwrap`, `panic`, indexing, and
`dbg!` are allowed in test code, including helpers in `#[cfg(test)]` modules and
integration test files:

```toml
allow-indexing-slicing-in-tests = true
allow-panic-in-tests = true
allow-unwrap-in-tests = true
allow-dbg-in-tests = true
```

Integration test files (`tests/*.rs`) keep `#[test]` functions at module root,
so start each with:

```rust
#![expect(
    clippy::tests_outside_test_module,
    reason = "Cargo integration tests live at the file's module root"
)]
```

## Test coverage

Use `cargo llvm-cov` on nightly and require 100% region coverage. In CI coverage
jobs, install nightly and its LLVM tools first:

```sh
rustup toolchain install nightly --profile minimal --component llvm-tools-preview
```

Line coverage can reach 100% while parts of expressions remain untested, so have
`make coverage` run `cargo +nightly llvm-cov --fail-under-regions 100`.

cargo-llvm-cov sets `coverage_nightly` on nightly; cfg-gate `#[coverage(off)]`
on `main()` with it and register the cfg in workspace lints:

```rust
#![cfg_attr(coverage_nightly, feature(coverage_attribute))]

#[cfg_attr(coverage_nightly, coverage(off))]
fn main() -> ExitCode {
```

```toml
unexpected_cfgs = { level = "warn", check-cfg = ["cfg(coverage_nightly)"] }
```
