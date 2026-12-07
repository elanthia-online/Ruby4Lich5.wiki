# Workflows reference

*`.github/workflows/`, verified at `615cf07`. All release workflows refuse non-admin actors
through `.github/actions/require-admin-dispatch` (`InstallerRelease#authorizeDispatch`), which
also accepts a `github-actions[bot]` child dispatch bound to an in-progress coordinator run.
Platform-aware ones use `.github/actions/select-target-platform`. All `uses:` are pinned to SHAs.*

## Release pipeline

| Workflow | Name | Trigger | Writes | Jobs |
|---|---|---|---|---|
| `ruby4-bundled-gems-suite.yml` | Build Ruby4 Bundled Gems Suite | dispatch (admin) | candidate prerelease (`publish=true`) | `select_platform` → `build_ruby4_bundled_gems_suite` → `smoke_ruby4_bundled_gems_suite` → `publish_ruby4_bundled_gems_suite` |
| `promote-gem-candidate.yml` | Inspect or promote a tested gem candidate | dispatch (admin) | live manifest (`mode=promote`) | `inspect` → `recover` ×5 (`current`, `oldest`, `ranged`, `ranged-default`, `ranged-default-gtk`) → `promote` |
| `release-check-older-ruby.yml` | Release check: older RubyInstaller load | dispatch (admin) | — | `older_ruby` |
| `propose-installer-version.yaml` | Propose Installer Version | `pull_request` only | PR comment | — |
| `build-ruby4lich5-installer.yaml` | Build Ruby4Lich5 Installer (baked) | dispatch (admin) | installer draft (default branch) | `preflight_version` → `build_installer` → `draft_release` |
| `release-check-installer-acceptance.yml` | Release check: installer acceptance | dispatch (admin) | — | `plan` → `acceptance` (matrix of Lich legs) |
| `release-installer.yml` | Release Ruby4Lich5 installer (coordinator) | dispatch (admin) | everything | `preflight_version` → `prepare` → `promote_and_build` (env `r4l5-recovery-promotion`) → `approve_latest` (env `r4l5-installer-latest`) → `publish_latest`. Dispatches its children with its own run token (`actions: write` on `prepare` and `promote_and_build`); no stored secret (#112). Not yet run live. |

Details: [Gem factory](Gem-Factory), [Promotion and recovery gates](Promotion-and-Recovery-Gates),
[Installer internals](Installer-Internals), [Release runbook](Release-Runbook).

## Diagnostics (read-only)

| Workflow | Purpose |
|---|---|
| `validate-novel-gem.yml` | Does a gem the factory never handled compile with only a **generic** MSYS2 UCRT64 toolchain (no GTK/curses/sqlite packages)? Checks `BuildPlanner` decisions against a real compile. x64 only. |
| `rubyinstaller-provenance.yml` | Trust-anchor check for a RubyInstaller archive: resolve, download, hash, verify, extract, run `ruby.exe`, confirm the platform. Inputs: `ruby-installer-version`, `platform`. |
| `msys2-package-list-diagnostic.yml` | MSYS2 package-list derivation diagnostic. |
| `pin-audit.yaml` | Lists non-SHA `uses:` refs and flags SHA pins that are behind the latest semver tag. `fail_on_find` input. |

## CI (push / pull request)

| Workflow | Runs |
|---|---|
| `rspec_tests.yaml` | `bundle exec rspec` (skipped when only docs/meta paths changed) |
| `pester_tests.yaml` | Pester 6 on **both** Windows PowerShell 5.1 (`powershell`) and PowerShell 7 (`pwsh`) |
| `rubocop.yaml` | RuboCop, including the custom `AsciiOnlySource` cop |
| `ruby_syntax.yaml` | Ruby syntax check |
| `install-script.yml` | The [install scripts](Install-Scripts), when `site/**` or the workflow changes; see below |
| `lint_pr.yaml` | Conventional-commit PR titles (`amannn/action-semantic-pull-request`). Scopes: `gems`, `installer`, `bundle`, `factory`, `ci`, `docs` (optional; no uppercase). |

## Install scripts and GitHub Pages

`install-script.yml` runs on pull requests and pushes to `main` that touch `site/**` or the
workflow, and by manual dispatch.

- **`lint`:** `bash -n` and ShellCheck on `install.sh`.
- **`test`:** `install.sh` piped into bash as users run it, on Ubuntu 26.04 and 24.04 (x64 and
  ARM) and 22.04 (x64), Debian 12 and 13, Fedora 43 and Arch containers, and macOS 26/15
  (Apple Silicon, plus Intel with `--no-gtk`). Each leg asserts which Ruby manager was chosen (rv or rbenv), checks
  Lich and its gems from a fresh login shell, then reruns the script and checks the in-place
  upgrade.
- **`windows`:** `install.ps1` under Windows PowerShell 5.1 on x64 and ARM64, including
  `-RubyDir`, `-AddShortcut`, `-DevKit`, `-UseArmManifest`, a rerun, and uninstall
  through the saved `uninstall.ps1` (with and without `-RemoveLich`).
- **`publish`:** on `main` only (not pull requests), after `test` and `windows` pass, deploys
  `site/` to Pages in the `github-pages` environment. Pages is live:
  https://ruby4lich5.elanthia.online serves `install.sh` and `install.ps1`. The first publish
  (run 47922165726, after #97 and #98 merged) succeeded on 2026-12-07. It skips
  the deploy if `site/` on `main` has moved on since the run's commit. A manual dispatch must
  come from an administrator on the default branch.

Who can change what's published: `.github/CODEOWNERS` and the `main` ruleset's required
code-owner review make an administrator's approval a condition of merging any change to `site/`
or `.github/`, and a later push dismisses it. Once a change is approved, any repository writer
may merge it, or re-run the push run on `main`, and that publishes it.

## Concurrency groups

| Group | Members |
|---|---|
| `gem-manifest-promotion-<platform>` | every promote run for that platform (the group is named from the `platform` input). The installer's `draft_release` and the coordinator's `publish_latest` join the x64 group only. An x64 and an aarch64 promote don't serialize each other. |
| `publish-ruby4-bundled-gems-suite-<platform>` | factory publish |
| `r4l5-release-coordinator` | the whole coordinator run (one at a time; a run waiting for acceptance is not cancelled) |
| `pages`, `install-script-<ref>` | `install-script.yml` publish; per-ref CI (PR runs cancel in progress) |

Manual `gh` writes can't join these groups. See [Release runbook § Before you start](Release-Runbook#before-you-start).

## GitHub environments

| Environment | Reviewers | Used by |
|---|---|---|
| `r4l5-recovery-promotion` | named administrator **users** (any one; self-review allowed; `main` only) | genesis promote; the coordinator's `promote_and_build`; a coordinator-dispatched promote checks that run's recorded approval |
| `r4l5-installer-latest` | same | the coordinator's `approve_latest` |
| `github-pages` | none; deployments only from `main` | `install-script.yml`'s `publish` |

`installer-release.cjs` requires **exactly one** required-reviewers rule whose reviewers are
all named repository administrators. Replacing them with a team would break genesis and the
coordinator.

## Helper scripts used by workflows

| Script | Role |
|---|---|
| `.github/scripts/installer-release.cjs`, `release-common.cjs` | Coordinator/draft/publish logic, environment and approval checks, and child-dispatch authorization (`authorizeDispatch`) (JS-tested in `spec/javascript`) |
| `.github/scripts/drive_installer.ps1` | UI Automation driver for the real Inno wizard (acceptance) |
| `.github/scripts/lich_startup_probe.rb` | Starts Lich and records `run-*.json` markers |
| `.github/scripts/manifest_digest_pin.rb` | Pins Lich's manifest reads to an expected digest during release checks |
| `.github/scripts/mingw_host_cc.c` | Host compiler shim for MinGW builds |
| root `*.ps1` | Download verification, candidate publication, promotion, genesis, PATH and Lich fetch. See [Repository map](Repository-Map). |
