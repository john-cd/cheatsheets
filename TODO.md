<!-- TODO Reviewed 11-23-2026. -->

# TODO

<!-- recommended-issue-order:start -->

## Ready and blocked work

Snapshot: November 23, 2026. GitHub Issues is enabled and has no open issues; this file tracks repository tasks, with links to local sections.

### Blocked

#### Human decisions and reviews

- [Category ownership and last-review metadata](#p1-documentation-quality) — needs an actual owner review; never invent dates.
- [Temporary/LLM file cleanup](#repository-maintenance) — needs an ownership decision per file.

<!-- recommended-issue-order:end -->

GitHub Issues is enabled, with zero open issues on 2026-11-22. This file is the authoritative task backlog.
Use American spelling and LF; record evidence before marking a task complete.

## P1: documentation quality

Problem: maintenance metadata still needs review.

- [ ] [#37](https://github.com/john-cd/cheatsheets/issues/37) Add category ownership and last-review metadata after actual review.

Acceptance: category ownership and review dates reflect actual human review.

## P2: quality gates

Problem: Python checks alone do not validate the maintained documentation/tooling content.

Acceptance: maintained file types have runnable quality gates; commands and results are recorded.
Do not report skipped checks as passing or synchronize full runtime dependencies for formatting.

Validation (2026-11-22): fixed the hosted `just test` failure caused by hard-coded Docker feature version 1.10.1 after Dependabot updated the config and lock to 1.10.3. Local `just check-all` passes all 21 Python tests plus Ruff, dprint, and pinned markdownlint; `just hooks` also passes. Hosted `ci` run [#45111215683](https://github.com/john-cd/cheatsheets/actions/runs/45111215683) and `Prek checks` run [#45111215681](https://github.com/john-cd/cheatsheets/actions/runs/45111215681) both pass on commit `06368f4`.

## P2: dependencies, CI, and containers

Problem: updater coverage and runtime/cache behavior still require verification.

Validation (2026-11-23): the CI image built with the isolated `codex-cheatsheets-check-20261123` BuildKit builder, and the in-image MkDocs build completed. The default Docker Desktop builder still fails even for a minimal `/bin/sh` build (`exec format error`), so it was left untouched. A disposable container reported Python 3.15.2, uv 0.13.7, and just 1.59.0; its generated site served HTTP 200 at `http://127.0.0.1:18083/` with the expected HTML title and 68,442-byte response. The container was stopped; no existing images or caches were pruned. Hosted CI runs #45111215683 and #45111215681 pass. After PR #24 merged, develop push run [#45142181326](https://github.com/john-cd/cheatsheets/actions/runs/45142181326) passed both `validate` and `deploy`.

Validation retry (2026-11-23): Docker Desktop 29.9.3 and WSL2 `docker-desktop` are running. A valid `linux/amd64` build using the default Docker builder still fails on `RUN ["/bin/sh", "-c", "test -x /bin/sh && echo default-builder-shell-ok"]` with `exec /bin/sh: exec format error`; running that base image directly executes `/bin/sh` successfully. Compose CI configuration passes. The pinned CI image (`PYTHON_VERSION=3.15.2`, `UV_VERSION=0.13.7`, `JUST_VERSION=1.59.0`) built successfully with isolated docker-container BuildKit v0.35.1; the in-image MkDocs build generated `/tmp/python-output/code/main/site`. A disposable HTTP server returned 200 with title `John's Cheatsheets` (74,406 bytes). The container and temporary image tar/tag were removed; the isolated BuildKit cache was retained. Build log: `D:\code_build\cheatsheets\main\docker-ci-build-b57dd34195f24279bea24308581c9069.log`. <!-- Partial (2026-11-23): the default Docker BuildKit executor still cannot execute `/bin/sh`; keep this item open until the default builder is repaired or its continued failure receives an explicit disposition. -->

Validation (2026-12-11): the default Docker Desktop `desktop-linux` builder (BuildKit 0.35.1) passed the Linux/amd64 shell probe and built the pinned `ci` image from `6ade75d`. MkDocs generated the site during the build. A disposable container served the homepage over container-local HTTP with status 200, the expected title, and 74,406 bytes. Python 3.15.2, uv 0.13.7, and Just 1.59.0 matched the pins. The November default-builder failure no longer reproduces. The host-forwarded HTTP request aborted, so this check covers serving inside the container.

The Windows loopback retry on December 11 also passed from the same image. A fresh
container published a Docker-assigned port on `127.0.0.1` and returned HTTP 200,
`John's Cheatsheets`, and 74,406 bytes. The disposable container was removed.

Acceptance: dependency roots have explicit coverage/dispositions, pins and build contexts agree,
and hosted/container behavior has logs. Local evidence: Compose base/override/CI configuration validated;
Python 3.15.2 and Docker CLI 29.9.3 run in the container; `just check` passes all 18 tests,
Ruff format, and Ruff lint; `just docs` and the CI image's MkDocs build pass. Schema parsing alone
is not runtime acceptance.

## P3: new content

Problem: requested subjects are not yet covered by reviewed cheat sheets.

<!-- Blocked (2026-11-23): no concrete subjects are listed in this task or in open GitHub issues; propose topics before implementing new pages. -->

Acceptance for each subject: a scoped page with use cases, checked examples, references,
and navigation/cross-links; distinguish proposals from published content.

## Repository maintenance

- [ ] [#37](https://github.com/john-cd/cheatsheets/issues/37) Review candidate temporary/LLM files by ownership/history before cleanup. <!-- Partial (2026-11-22): the 12 archived `trash/` pages and 49 `.orig` snapshots are all tracked and have commit history; Git reports no untracked files. Their tracked history and review markers do not establish that they are disposable, so retain them pending an owner decision. -->

Acceptance: every cleanup target has a recorded disposition and no unrelated work is lost.
Human/account/host blockers belong here with their concrete prerequisites; no upstream-release
wait is currently inventoried. Add a release trigger and review date when one is identified.

## P2: tool pin maintenance

Problem: Dependabot does not update tool versions stored only in formatter configuration or command recipes.

- [x] Configure review-only Dependabot coverage for the `markdownlint-cli2` pin and retain
      `just deps-upgrade` for other tool pins.
- [ ] [#38](https://github.com/john-cd/cheatsheets/issues/38) Verify the first Dependabot PR that updates `markdownlint-cli2` once npm publishes a newer
      release. On December 10, npm still reports the pinned `0.24.2` as latest. The pinned CLI step
      passed in [develop CI](https://github.com/john-cd/cheatsheets/actions/runs/47759773909).

The root `package.json` owns the exact version, and `just markdownlint` passes that pin to `npx`
without installing `node_modules` in the checkout. CI runs the pinned command as a separate step
after the repository hooks. The [Dependabot npm update run](https://github.com/john-cd/cheatsheets/actions/runs/44962740852)
passed. Updates remain review-only.

Acceptance: Dependabot creates reviewable npm update PRs, the Markdown workflow runs the pinned CLI and existing checks, and updates are not auto-merged.

## P2: documentation platform

Problem: Material for MkDocs is in maintenance mode, with upstream critical maintenance ending May 5, 2027.

Assessment (2026-11-21): tested Zensical 0.1.3 against the repository. The real build fails before rendering with `site_dir must be within project root` because `just docs` configures the required absolute external `MKDOCS_SITE_DIR`; this conflicts with the repository rule to keep generated output outside the checkout. A copy under `C:\temp` built successfully with relative `site/` output and no issues. All 84 HTML route paths, all 83 sitemap URLs, and heading IDs on every page matched the Material build; both search indexes contain 790 documents. Navigation destinations matched after normalizing absolute and relative URL forms, apart from Material's home link and a `javascript:void(0)` control. There is no explicit MkDocs `plugins:` list, and the current Markdown/PyMdown configuration, including the custom TOC slugify callable, built successfully in the trial. No redirect plugin or map is configured. Two parity decisions remain: Zensical documents `navigation.indexes` and `toc.integrate` as incompatible, and its rendered search lacks Material's suggestion and share controls. Publishing was not trialled: this repo deploys with `mkdocs gh-deploy` to `gh-pages`, while Zensical has no `gh-deploy` command; its documented Pages artifact workflow requires changing the Pages source and still needs validation for the custom URL and both main/develop deployment triggers. Decision: no-go for migration under the current output-path rule; keep MkDocs. Reopen migration work if Zensical supports external output or the repository's output policy changes, then trial the Pages workflow and resolve the navigation/search choices before switching. See the [Zensical migration guide](https://zensical.org/docs/compatibility/mkdocs/migration/), [plugin compatibility notes](https://zensical.org/docs/compatibility/mkdocs/plugins/), [Python Markdown extension compatibility](https://zensical.org/docs/compatibility/markdown/python-markdown-extensions/), [navigation](https://zensical.org/docs/setup/navigation/), [search](https://zensical.org/docs/setup/search/), and [publishing guide](https://zensical.org/docs/publish-your-site/).

Acceptance: a current-version trial records the migration decision and open compatibility gates; the production builder stays in place until output paths, navigation, search, and publishing are compatible.

## Repository review (2026-11-13)

Validation on 2026-11-12: `uv lock --check`, `uv sync --locked`, Ruff format/lint, 21 Python tests, 4 Node tests, `dprint check`, and the MkDocs build passed. `prek run --all-files` passed its built-in hooks, Markdown lint, and link check; its two Ruff hooks could not start because the repository's Just recipes could not launch the bundled Git Bash shell in this Windows sandbox (`NtCreateDirectoryObject` access denied). The equivalent Ruff checks passed directly. Hosted CI remains unavailable.

Validation on 2026-11-13: `just sync`, format, Ruff lint, Markdown lint, dprint, `just docs`, `prek run --all-files` (including the external link checker), `prek validate-config prek.toml`, and actionlint passed. Python and Node test suites were not run during this maintenance pass. Hosted CI remains unavailable.

## Hosted verification

On `develop`, [ci](https://github.com/john-cd/cheatsheets/actions/runs/46774573879) passed at `04031f48` and [Prek checks](https://github.com/john-cd/cheatsheets/actions/runs/45502093796) passed at `d9456f52`.

The [CI run at `d5b98ea`](https://github.com/john-cd/cheatsheets/actions/runs/48865791381)
passed both validation and deployment after the Windows loopback check.
