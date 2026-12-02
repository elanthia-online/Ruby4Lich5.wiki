# Workflows reference

*`.github/workflows/`, verified at `72381b4`. All release workflows refuse non-admin actors
through `.github/actions/require-admin-dispatch`. Platform-aware ones use
`.github/actions/select-target-platform`. All `uses:` are pinned to SHAs.*

## Release pipeline

| Workflow | Name | Trigger | Writes | Jobs |
|---|---|---|---|---|
| `ruby4-bundled-gems-suite.yml` | Build Ruby4 Bundled Gems Suite | dispatch (admin) | candidate prerelease (`publish=true`) | `select_platform` → `build_ruby4_bundled_gems_suite` → `smoke_ruby4_bundled_gems_suite` → `publish_ruby4_bundled_gems_suite` |
| `promote-gem-candidate.yml` | Inspect or promote a tested gem candidate | dispatch (admin) | live manifest (`mode=promote`) | `inspect` → `recover` ×3 → `promote` |
| `release-check-older-ruby.yml` | Release check: older RubyInstaller load | dispatch | — | `older_ruby` |
| `propose-installer-version.yaml` | Propose Installer Version | `pull_request` only | PR comment | — |
| `build-ruby4lich5-installer.yaml` | Build Ruby4Lich5 Installer (baked) | dispatch (admin) | installer draft (default branch) | `preflight_version` → `build_installer` → `draft_release` |
| `release-check-installer-acceptance.yml` | Release check: installer acceptance | dispatch | — | `plan` → `acceptance` (matrix of Lich legs) |
| `release-installer.yml` | Release Ruby4Lich5 installer (coordinator) | dispatch | everything | `preflight_version` → `prepare` → `promote_and_build` (env `r4l5-recovery-promotion`) → `approve_latest` (env `r4l5-installer-latest`) → `publish_latest`. **Can't run yet (#53).** |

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
| `lint_pr.yaml` | Conventional-commit PR titles (`amannn/action-semantic-pull-request`). Scopes: `gems`, `installer`, `bundle`, `factory`, `ci`, `docs` (optional; no uppercase). |

## Concurrency groups

| Group | Members |
|---|---|
| `gem-manifest-promotion-<platform>` | every promote run for that platform (the group is named from the `platform` input). The installer's `draft_release` and the coordinator's `publish_latest` join the x64 group only. An x64 and an aarch64 promote don't serialize each other. |
| `publish-ruby4-bundled-gems-suite-<platform>` | factory publish |

Manual `gh` writes can't join these groups. See [Release runbook § Before you start](Release-Runbook#before-you-start).

## GitHub environments

| Environment | Reviewers | Used by |
|---|---|---|
| `r4l5-recovery-promotion` | named administrator **users** (any one; self-review allowed; `main` only) | genesis promote; the coordinator's `promote_and_build` |
| `r4l5-installer-latest` | same | the coordinator's `approve_latest` |

`installer-release.cjs` requires **exactly one** required-reviewers rule whose reviewers are
all named repository administrators. Replacing them with a team would break genesis and the
coordinator.

## Helper scripts used by workflows

| Script | Role |
|---|---|
| `.github/scripts/installer-release.cjs`, `release-common.cjs` | Coordinator/draft/publish logic, environment and approval checks (JS-tested in `spec/javascript`) |
| `.github/scripts/drive_installer.ps1` | UI Automation driver for the real Inno wizard (acceptance) |
| `.github/scripts/lich_startup_probe.rb` | Starts Lich and records `run-*.json` markers |
| `.github/scripts/manifest_digest_pin.rb` | Pins Lich's manifest reads to an expected digest during release checks |
| `.github/scripts/mingw_host_cc.c` | Host compiler shim for MinGW builds |
| root `*.ps1` | Download verification, candidate publication, promotion, genesis, PATH and Lich fetch. See [Repository map](Repository-Map). |
