# Development and testing

*Verified at `72381b4`.*

## Setup

```sh
git clone https://github.com/elanthia-online/Ruby4Lich5.git
cd Ruby4Lich5
# Ruby: .ruby-version pins 4.0.10 (rbenv/RubyInstaller/etc.)
bundle install
```

Development gems: `rspec`, `rubocop` (see `Gemfile`). The `Gemfile` header explains adding
lock platforms (`x64-mingw-ucrt`, `x86_64-linux`, `x86_64-linux-musl`, `arm64-darwin`,
`x86_64-darwin`).

For the PowerShell tests you need **Pester 6.0.0**:
```powershell
Install-Module -Name Pester -RequiredVersion 6.0.0 -Force -SkipPublisherCheck -Scope CurrentUser
```

You also need **Node**: the JS tests for `.github/scripts/*.cjs` run on their own, and from
inside RSpec.

## Running the tests

| Suite | Command | Location | Notes |
|---|---|---|---|
| RSpec | `bundle exec rspec` | `spec/ruby4lich5/` (~78 files), `spec/curated_gems_seed_spec.rb`, `spec/fixtures`, `spec/support` | Main suite. Many specs compare generated output with **checked-in** manifests and config byte for byte. |
| Pester | `Invoke-Pester spec/powershell` | `spec/powershell/*.Tests.ps1` (~25 files) | CI runs it under **both** Windows PowerShell 5.1 and pwsh 7. Keep scripts 5.1-compatible. |
| JS | `node --test spec/javascript/*.test.cjs` | `installer-release.test.cjs`, `release-common.test.cjs` | Coordinator/release logic. RSpec runs these too (`spec/ruby4lich5/installer_release_automation_spec.rb`), so **RSpec needs `node` on `PATH`**. |
| RuboCop | `bundle exec rubocop` | `.rubocop.yml`, custom `.rubocop/cops/ascii_only_source.rb` | **ASCII-only source** |

The real builds (MSYS2 compiles, the installer, recovery on clean Windows) run **only** in
Actions on Windows runners. Locally you can test planning, classification, manifest
generation and validation, promotion plans, the policy gates and the PowerShell logic
(with mocked cmdlets).

## Code layout conventions

- **`lib/ruby4lich5/`**: one class per concern, all in `Ruby4Lich5::`. Pure Ruby, testable on
  any OS.
- **`bin/*.rb`**: thin CLIs the workflows call. Exit codes are documented in each header,
  typically 0 = ok, 1 = operational failure, 2 = deterministic/policy refusal.
- **Root `*.ps1`**: Windows-side logic. Each exposes **plain functions** (dot-sourceable by
  Pester), with a bottom guard that runs only when executed as a script
  (`$MyInvocation.InvocationName -ne '.'`). Functions **throw**; the guard maps that to an
  exit code.
- `gh` calls go through `Invoke-GhNative` (`gh-native.ps1`), so gh's stderr isn't turned into
  a terminating error under `$ErrorActionPreference = 'Stop'`.
- **`vendor/lich5/`**: byte-exact lich-5 files. **Never edit them by hand.** Re-pin or
  register from the lich-5 source.
- **Fail closed:** an unknown state is a refusal. Messages say what was refused and what
  to do.

## Workflow conventions

- Pin every `uses:` to a full SHA with a `# vX.Y.Z` comment (`pin-audit.yaml` checks).
- `persist-credentials: false` on checkouts. Least-privilege `permissions:` per job.
- Read inputs through `env:`, never by splicing `${{ inputs.* }}` into script text.
- Release jobs use `require-admin-dispatch`. Platform-aware jobs use
  `select-target-platform`.

## Things that commonly break specs

- **Checked-in manifests:** after a promotion, the sync PR may need spec updates (#87
  updated one for `self_build_equivalent`).
- **Registry key order:** `spec/curated_gems_seed_spec.rb` compares merge-back output byte
  for byte. New reviewed keys (like `minimum`) go **last**.
- **Package policy examples:** three examples in `spec/ruby4lich5/package_policy_spec.rb` pin
  today's real configuration on purpose. See [Package policy](Package-Policy#how-to-set-one).
- **Supported clients:** registering a client changes counts and identities in
  `supported_startup_policy_spec.rb`.
- **Line endings:** patch fingerprints hash files as the Windows runner checks them out
  (`.gitattributes`). A local fingerprint on Linux/macOS can differ.

## Pull requests

- **Title:** Conventional Commits, enforced by `lint_pr.yaml`. Scopes (optional, lowercase):
  `gems`, `installer`, `bundle`, `factory`, `ci`, `docs`. Examples:
  - `fix(factory): register lich-5 5.25.0 startup client`
  - `chore(gems): reconcile x64-mingw-ucrt manifest with the promoted live manifest`
  - `docs(gems): ...`
- `main` is protected and requires an approving review.
- **CodeRabbit** reviews PRs (`.coderabbit.yaml`).
- A change to installer inputs bumps the installer's CI counter. The proposer comments the
  next version on your PR.
- A merge doesn't release anything. Releases are separate admin actions
  ([Release runbook](Release-Runbook)).

## Useful local commands

```sh
# Validate a manifest
ruby bin/validate_gem_manifest.rb manifest/R4L5-gem-manifest.json

# Compare the live manifest with the checked-in copy
curl -fsSL https://github.com/elanthia-online/Ruby4Lich5/releases/download/R4L5-gem-bundle-x64-mingw-ucrt/R4L5-gem-manifest.json \
  | diff - manifest/R4L5-gem-manifest.json && echo identical

# Derive a floor baseline from an official RubyInstaller archive
ruby bin/derive_ruby_floor_baseline.rb <platform> <installer version> <archive.7z> <sha256>
```

(Check each `bin/` script's header for its exact arguments.)
