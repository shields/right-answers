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

# CI

## GitHub Actions

### Workflow dependency locks

Use full-version tags (`actions/checkout@vX.Y.Z`) and commit the generated
[lockfile](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles),
`.github/workflows/actions.lock`, which pins every direct and transitive action
to a commit. Look up current releases; never copy versions from memory or
examples. Review lockfile changes as executable code changes.

Install the pinned `github/gh-actions-lock` extension through
`make actions-lock-install`. Run `make actions-lock` after adding or editing
workflows; never edit the lockfile by hand. Onboard every workflow, including
verification workflows and workflows without action dependencies.

Copy the four targets `actions-lock-install`, `actions-lock`,
`actions-lock-verify-local`, and `actions-lock-verify` from this repository's
[`Makefile`](Makefile) into every participating repository, with a freshly
looked-up `--pin` version. Never pass `--force` to `gh extension install`: it
upgrades to the latest release, unpinned. `gh extension list` and
`gh extension remove` require authentication, so every step that runs
`actions-lock-install`, directly or through `make install`, needs `GH_TOKEN`.
Keep the install command on one line: Renovate's custom manager rewrites the
version in it.

Include offline coverage verification in `make lint`. Run online provenance
verification in a separate read-only CI job named `actions-lock`, passing
`GH_TOKEN: ${{ github.token }}` only to the steps that need it; copy
[`actions-lock.yml`](.github/workflows/actions-lock.yml). Offline checks do not
establish provenance. Require the online check after it has been published and
its exact emitted name has been confirmed.

Lockfiles do not cover external reusable workflow calls or container images.
Keep full commit SHAs with version comments on external `jobs.<job_id>.uses`
references, and digest pins on containers. Preserve same-repository workflow
references. A called reusable workflow's actions must be locked in its source
repository.

Inspect local actions before converting `./path` to `$/path`. `./path` runs from
the checked-out workspace, which can intentionally contain generated or modified
files; `$/path` resolves from the workflow's source commit. Do not change that
behavior just to satisfy the lock tool. Document and review any necessary
exception for a workspace action with remote dependencies.

After publishing and verifying coverage in every targeted workflow and called
workflow, enable the **Require lockfile** execution policy in each participating
repository's Actions policies. It blocks uncovered workflows even when they
contain no actions. Evaluate mode needs GitHub Enterprise Cloud, which our
accounts lack, so run `make actions-lock-verify` and then set the policy to
Active. Exclude forks and archived repositories from the rollout. Keep the
required online verification check: it reports a stale lockfile on the branch,
where the policy only blocks the run. See GitHub's
[enforcement guide](https://docs.github.com/en/actions/how-tos/administer/enforce-workflow-lockfiles).

### Action sources

Judge an action by its maintainer. GitHub-owned (`actions/*`) and vendor-owned
actions (`oven-sh/setup-bun`, `docker/login-action`) are fine — you already
trust the vendor. Avoid actions from unaffiliated individuals, even popular ones
like `dtolnay/rust-toolchain`: pinning doesn't help if you trust the wrong
maintainer. Toolchains (Rust, Go, Node, Python) are preinstalled on runners, so
a setup action is often unnecessary; failing that, prefer inline shell.

### Runner version

Specify an explicit Ubuntu version (`ubuntu-26.04`) rather than `ubuntu-latest`.
This avoids surprise breakage when GitHub rolls the latest alias forward.

### Triggers

For private repositories whose contributions come from branches in the same
repository, run once per branch push:

```yaml
on:
  push:
    branches: ["**"]
```

A pull request displays the checks attached to its branch commit, so opening a
PR is unnecessary to get CI. These builds test the branch head, not GitHub's
synthetic merge commit. The `branches` filter excludes tags.

Repositories accepting forks need `pull_request`, because a push in a fork does
not trigger the upstream workflow. Use pushes to the default branch plus
`pull_request` when merge-result testing matters. If every branch needs pre-PR
checks as well, retain both triggers and account for their duplicate builds. Do
not add a skipped same-name PR job to deduplicate checks: its successful skip
can obscure the branch build's result.

Path selection on feature branches must cover the full diff from the merge base
with the default branch. Comparing only the latest push can skip an earlier code
change after a docs-only follow-up. Default-branch pushes compare the head SHA
of the workflow's latest successful push run on that branch, so changes from a
failed or cancelled run stay selected until a later run passes. Find it through
the Actions API (`gh api repos/$GITHUB_REPOSITORY/actions/workflows/<file>/runs`
with `branch`, `event=push`, `status=success`, and `per_page=1`) from a job with
`actions: read`, and give only `gh` the token, not the selector's other
commands. A failed lookup fails the run. No successful run, a malformed or
missing commit, or a base that is not an ancestor of the pushed commit runs the
complete checks, as do unknown paths.

Do not require branches to be up to date before merging: each merge would
invalidate every open branch's checks. Pair that with Renovate's
`rebaseWhen: "conflicted"`, since automerge otherwise rebases every update
branch onto each new default-branch commit.

An expensive default-branch job may be skipped when a branch push run of the
same tree (`head_commit.tree_id`) passed every job on GitHub-hosted runners
recently; runner images change, so only a recent result stands in. A job that
needs a skipped job is skipped too, and so are its indirect dependents unless
each overrides the default `success()` with `!cancelled()` and explicit result
checks (actions/runner#2205).

Give every job `timeout-minutes` so stuck work cannot run for GitHub's six-hour
default.

### Concurrency

Cancel superseded branch runs while protecting main. `github.event_name` keeps
push and pull-request runs from cancelling each other, and `github.ref`
(`refs/pull/N/merge` for a PR) stays unique when forks share a branch name:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
```

### Build via Make

Workflows should call Make targets (`make lint`, `make coverage`), not raw tool
commands, so that CI runs what a local commit runs.

### Permissions

Set workflow-level `permissions: contents: read` and elevate (`contents: write`,
`id-token: write`, `pull-requests: write`, and so on) only on the job that needs
it. Job-level permissions apply to every step in that job, so a job that runs
`make test` while also holding `contents: write` lets any transitive lint or
test dependency push to the repo via `GITHUB_TOKEN`.

Split by privilege: a `test` job at `contents: read` runs lint and tests; a
dependent `build` job at `contents: write` runs only compiled tools
(`go tool ko`, `docker/login-action`, etc.) whose code is pinned in `go.mod` or
the workflow lockfile.

Publish the commit that passed the prerequisite checks. On tag-triggered
releases, test the tag's commit; on dependent workflows, check out the tested
run's head SHA. Do not resolve a moving default branch after tests finish.

### Workflow security

Audit workflows in CI with [zizmor](https://docs.zizmor.sh/) through
[`zizmorcore/zizmor-action`](https://github.com/zizmorcore/zizmor-action), using
the pedantic persona so it also reports hardening opportunities. Copy
[`zizmor.yml`](.github/workflows/zizmor.yml), which is clean under pedantic.

We don't use GitHub code scanning; `advanced-security: false` skips the SARIF
upload and makes the run fail directly on findings.

### Repository settings

Protect the default branch before enabling auto-merge. Require meaningful lint,
test, build, coverage, workflow-security, and lockfile checks where applicable.
Bind required checks to GitHub Actions and use the exact names emitted by
successful workflow runs, including matrix suffixes. A conditionally skipped job
can satisfy a required check; ensure path selection and aggregate jobs still
fail when required work fails or is unexpectedly skipped.

Allow administrator bypass; give Renovate none. Block default-branch deletion
and force pushes. Keep workflow tokens read-only by default and disable approval
of pull requests by workflow tokens.

Inspect classic branch protection, effective rulesets, and inherited Actions
policies before changing settings. Update the existing protection layer,
preserve additional restrictions and intentional exceptions, and read settings
back after each change.

## Renovate

Use [Renovate](https://docs.renovatebot.com/) rather than Dependabot. It
regenerates an existing workflow lockfile in the same branch as an action update
([GitHub Actions manager](https://github.com/renovatebot/renovate/blob/main/lib/modules/manager/github-actions/readme.md#github-actions-lockfile-actionslock))
but does not onboard new workflows. Review the workflow and lockfile changes
together.

Use the shared presets from this repository. Place the config in
`.github/renovate.json5`:

```json5
{
  $schema: "https://docs.renovatebot.com/renovate-schema.json",
  extends: ["github>shields/right-answers//renovate/base.json5"],
}
```

| Preset                                  | Policy                                                                                                                                                             |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [base.json5](renovate/base.json5)       | Best practices, plain commit messages, platform automerge, rebasing only on conflict, one group for the Bun packages, and a three-day cooldown for dated releases. |
| [go.json5](renovate/go.json5)           | Run `gomodTidy` after dependency updates to regenerate `go.sum`, including hashes for new transitive dependencies.                                                 |
| [paid-ci.json5](renovate/paid-ci.json5) | Batch non-major npm and GitHub Actions updates separately, allow a daily midnight–4 a.m. window in Los Angeles time, and lift the hourly PR limit.                 |

Optional presets add to the base; they do not include it. For a Go repository
with paid CI:

```json5
{
  $schema: "https://docs.renovatebot.com/renovate-schema.json",
  extends: [
    "github>shields/right-answers//renovate/base.json5",
    "github>shields/right-answers//renovate/go.json5",
    "github>shields/right-answers//renovate/paid-ci.json5",
  ],
}
```

These references follow this repository's default branch, so a merged preset
change reaches consumers on their next Renovate run. Publish a new preset before
referencing it, and confirm on the next Renovate run that it resolves. Keep
custom managers, version restrictions, project-specific exceptions, and
additional ecosystem groups in the consuming repository.

### Automerge

The base preset automerges minor, patch, pin, and digest updates, weekly lock
file maintenance, and every `devDependencies` update, majors included, after
required checks pass. Cooldowns still apply to eligible update types.

### Cooldowns

The base holds new releases for three days, in production and development
dependencies alike. It requires a release timestamp for Go, GitHub, npm, PyPI,
and crates.io. Other sources, such as container registries, are held only when
they supply one, and may date a digest by the last push to its tag.
Vulnerability alerts, version pins, replacements, rollbacks, and our
`gitcalver/` actions are not held. For GitHub tags, which include Actions and
Swift packages, the publisher controls the date: a newly pushed tag on an old
commit with no GitHub release counts as old.

Set the same cooldown in [Bun](typescript.md#tooling), [uv](python.md#tooling),
and [Cargo](rust.md#toolchain) to cover newly resolved transitive dependencies
and lockfile maintenance. See Renovate's
[minimum release age documentation](https://docs.renovatebot.com/key-concepts/minimum-release-age/).

### Paid CI

Add separate groups for the repository's other ecosystems, keeping JavaScript
updates apart from native dependencies so path selection can skip macOS.
`updateNotScheduled: false` also holds routine updates to existing branches
until the window; vulnerability alerts are exempt. Keep `prHourlyLimit: 0`: the
Mend-hosted app often runs only once in the window, so the default of two new
PRs an hour can starve branches late in Renovate's order indefinitely.
`prConcurrentLimit` still caps open PRs.
