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

# Swift

Target **Swift 6.4** with language mode 6 and strict concurrency. Treat warnings
as errors (`SWIFT_TREAT_WARNINGS_AS_ERRORS = YES` in Xcode;
[`.treatAllWarnings(as: .error)`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0480-swiftpm-warning-control.md)
in `swiftSettings` in `Package.swift`).

## Tooling

Use Swift Package Manager for libraries, internal modules, and CLIs. Reserve
Xcode projects for app targets that require resources, entitlements, or
extensions. Do not use CocoaPods or Carthage. Use
[swift-argument-parser](https://github.com/apple/swift-argument-parser) for
command-line tools.

## Linting and formatting

Use [swift-format](https://github.com/swiftlang/swift-format), bundled with the
Swift toolchain. Run `swift format lint --strict -r .` in CI and
`swift format -i -r .` locally. Do not add SwiftLint.

## Testing

Write new tests with
[Swift Testing](https://developer.apple.com/xcode/swift-testing/); migrate
XCTest suites opportunistically.

Gate coverage on regions, not only lines. Run
`swift test --enable-code-coverage`, then `xcrun llvm-cov report` with
`-instr-profile` set to `codecov/default.profdata`, under the directory that
`swift build --show-bin-path` prints. Name the executable of each `.xctest`
bundle in that directory with `-object` (`*.xctest/Contents/MacOS/*` on macOS),
and pass `-ignore-filename-regex='(\.build|Tests)/'`, or the totals include
tests, dependencies and SwiftPM's generated test runner, which keeps them below
100%. `llvm-cov` exits 0 at any coverage, so `make coverage` must read its
totals and fail when a region is uncovered.

## SwiftUI

A string literal passed to `Text`, interpolated or not, becomes a
[`LocalizedStringKey`](https://developer.apple.com/documentation/swiftui/localizedstringkey),
which SwiftUI parses as markdown: `*`, `_`, `` ` ``, `~~` and `[](…)` are eaten
as markup, with no warning. A `String`-typed expression is not parsed.

Keep bare literals for translatable static copy, and use `Text(verbatim:)` for
machine-formatted text, even where the literal looks inert, as in
`Text("\(n) rows")`. `specifier:` exists only on `LocalizedStringKey`
interpolation, so when switching to `verbatim:`, move that formatting out of the
literal.

## Logging

Use [`os.Logger`](https://developer.apple.com/documentation/os/logger) for app
code on Apple platforms. For cross-platform libraries that also run on Linux,
use [swift-log](https://github.com/apple/swift-log).
