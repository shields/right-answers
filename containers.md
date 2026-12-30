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

# Containers

## Base images

Use [Distroless](https://github.com/GoogleContainerTools/distroless) base images
by default, with the `:nonroot` tag. Always pin a base image by digest
(`:nonroot@sha256:<digest>`), not by tag alone. Choose the variant by what the
binary needs:

- **`gcr.io/distroless/static-debian13`** for static binaries (Go with
  `CGO_ENABLED=0`).
- **`gcr.io/distroless/base-debian13`** for dynamically linked binaries that
  need glibc (it also includes libssl).
- **`gcr.io/distroless/cc-debian13`** for binaries that also need libgcc (such
  as Rust) or libstdc++.

## Building Go containers

Use [ko](https://ko.build/) to build Go container images: it needs no Dockerfile
and produces SBOMs. ko's default base is a Chainguard image
(`cgr.dev/chainguard/static`), so set Distroless, pinned by digest, in
`.ko.yaml` at the project root:

```yaml
defaultBaseImage: gcr.io/distroless/static-debian13:nonroot@sha256:<digest>
```

Renovate has no ko manager, so add a custom regex manager to the repository's
Renovate config to keep this digest current.

Build from a Make target with `go tool ko build ./cmd/server`.
