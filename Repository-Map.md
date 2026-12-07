# Repository map

*`elanthia-online/Ruby4Lich5` at `615cf07`.*

## Top level

| Path | What |
|---|---|
| `README.md` | Short user-facing overview, download links and links into this wiki. The design-decision record (Phases 1-7) moved to [Design decisions](Design-Decisions) |
| `docs/` | Operator documents (authoritative): `RELEASING.md`, `PLATFORM-GENESIS.md`, `PACKAGE-POLICY.md`, `RUBY-FLOORS.md`, `ACCEPTED-PACKAGE-REUSE.md` |
| `config/` | Reviewed configuration (below) |
| `manifest/` | Checked-in **copies** of live manifests (lag until the sync PR) |
| `vendor/lich5/` | Byte-exact lich-5 code and pins (below) |
| `patches/` | Curated GTK source patches: `cairo`, `cairo-gobject`, `gio2`, `glib2` (`dll-path-and-require-abi.rb`), `gobject-introspection`, `gtk3`, `pango` |
| `lib/ruby4lich5/` | Core Ruby library (~64 files) |
| `bin/` | CLIs called by workflows (~35) |
| `*.ps1` | PowerShell for workflows and the installer |
| `Ruby4Lich5-installer.iss`, `fly64.ico` | Inno Setup script + icon |
| `spec/` | RSpec, Pester, JS tests |
| `site/` | Published to `ruby4lich5.elanthia.online` by GitHub Pages: `install.sh`, `install.ps1` ([Install scripts](Install-Scripts)) and an `index.html` redirect to the repository |
| `.github/` | Workflows, composite actions, helper scripts; `CODEOWNERS` (administrator review for `site/` and `.github/`) |
| `.rubocop/cops/ascii_only_source.rb` | Custom cop |
| `Gemfile`, `Rakefile`, `.ruby-version` (4.0.10) | Dev tooling |

## `config/`

| File | Purpose | Page |
|---|---|---|
| `target-ruby.json` | RubyInstaller version, ABI, GTK version + reviewed sources | [Recipes](Recipes) |
| `platforms.json` | Per-platform runner, MSYS2, toolchain, asset suffix, production tag | [Platforms](Platforms-and-ARM64) |
| `curated-gems.json` | Gem registry | [Curated gem registry](Curated-Gem-Registry) |
| `ruby-floor-baseline.json` | Floor baseline per platform | [Ruby floors](Ruby-Floors) |
| `supported-startup-clients.json` | Registered Lich clients | [Supported Lich clients](Supported-Lich-Clients) |
| `supported-startup-platform-scopes.json` | Per-platform client scope / soak | same |
| `supported-clients/{current,oldest}.Gemfile` | Legacy client Gemfiles | same |
| `recovery-consumers.json` | Legacy recovery consumers (5.23.0, 5.19.0) | [Promotion](Promotion-and-Recovery-Gates) |
| `gem-lifecycle.json` | Retirement rules (empty) | [Gem lifecycle](Gem-Lifecycle-and-Retirement) |
| `runtime-build-tooling.json` | Build-only gems: rake, pkg-config, native-package-installer | — |

## `vendor/lich5/`

| File | Is |
|---|---|
| `runtime_gem_contract.rb` | The shared Gemfile/lock reader |
| `dependency_recovery.rb` | 5.23.0 `current` consumer |
| `dependency_recovery-v5.19.0.rb` | 5.19.0 `oldest` consumer |
| `dependency_recovery-ranged.rb` | Current lich-5 recovery (ranged consumer) |
| `gemcheck.rb`, `gemcheck-v5.19.0.rb` | Startup checkers of the `current` / `oldest` consumers |
| `gemcheck-ranged.rb` | Current lich-5 `lib/gemcheck.rb`, pinned whole (source of the ranged startup sets) |
| `recovery_unit_policy.rb`, `accepted_gem_policy.rb`, `startup_policy_compatibility.rb` | Policy code |
| `archive-reader/` | lich-5's archive reader (`lib/archive*.rb`) |
| `contract-source.json` | Pinned lich-5 commit + `reader_sha256` |
| `ranged-source.json` | Per-file SHA-256s of the ranged consumer (incl. `gemcheck.rb`) + archive reader |
| `supported-startup-clients/vX.Y.Z/` | Byte-exact per-release files for each registered client |

## `lib/ruby4lich5/` by area

| Area | Classes |
|---|---|
| Contract & inventory | `RuntimeContract`, `RubyInventory`, `RuntimeInventory`, `RubyFloorBaseline`, `RubyBundledGems`, `ReviewedArchiveReader` |
| Registry & classification | `CuratedGemRegistry`, `KnownNativeGems`, `CuratedGemsSeedBuilder`, `CurationManifest`, `Classifier`, `Classification`, `VendoringRoleClassifier`, `TargetPlatform`, `DefaultRootSelection` |
| Resolution & planning | `ContractPlanner`, `BuildPlanner`, `ClosureResolver`, `ClosureMerger`, `InstalledGemClosure`, `PinnedResolverSet`, `ResolutionLock`, `LockedArtifactMapBuilder`, `GemUnitGrouper` |
| Building | `NativeGemPreparer`, `GemspecNormalizer`, `PatchApplier`, `PatchGenerator`, `PatchFingerprint`, `Msys2Bootstrap`, `Msys2PackageListArtifact`, `Glib2Reachability`, `NativeGemDigestFetcher`, `StagedGemSpecFinder`, `StagedClosureRevalidator`, `GemInspector` |
| Smoke | `SmokeRunner`, `SmokeContract`, `RuntimeSmoke`, `BundledTestRunner`, `Sqlite3Parity` |
| Manifest | `GemManifestGenerator`, `GemManifestValidator`, `PackagePolicy`, `LifecyclePolicy`, `DeliveryMap` |
| Promotion & recovery | `PromotionPlan`, `ReplacementPlan`, `RecoveryConsumers`, `RecoveryReceipts`, `RecoverySequence`, `Sqlite3RecoveryUpdate`, `SupportedStartupPolicy`, `PublishedStartupReleases`, `RegistryPolicyGate`, `StartupGroups`, `StartupSetRecovery` |
| Installer | `InstallerInventoryCheck` |
| Utilities | `RubygemsClient`, `VerifiedHttps`, `SubprocessRunner`, `ExecutablePath`, `DigestFormat`, `SafeToken` |

## Root PowerShell

| Script | Role |
|---|---|
| `verify-archive-download.ps1` | Download + SHA-256 verify (RubyInstaller and others) |
| `upstream-gem-acquisition.ps1` | Fetch upstream gems |
| `runtime-build-tooling.ps1`, `read-msys2-package-list.ps1`, `platform-table.ps1`, `lane-path.ps1` | Build surface helpers |
| `bundle-resolution.ps1`, `gem-bundle-artifact.ps1` | Bundle resolution and packaging |
| `gem-candidate-bundle.ps1`, `gem-candidate-publication.ps1` | Candidate acquisition/publication (`Resolve-AcceptedGemCandidate`, release notes) |
| `prepare-gem-promotion.ps1`, `gem-manifest-promotion.ps1`, `accepted-gem-manifest.ps1` | Inspect/promote/rollback |
| `gem-genesis.ps1` | Genesis create + checks |
| `recovery-receipt.ps1` | Recovery receipts |
| `frozen-gtk.ps1` | Immutable frozen GTK closure for an obsolete-freeze transition |
| `gh-native.ps1` | `Invoke-GhNative` |
| `fetch-lich.ps1` | Installer: download latest Lich |
| `update-ruby-path.ps1` | Installer: user `PATH` install/uninstall |

## `.github/`

- `workflows/`: see [Workflows reference](Workflows-Reference).
- `actions/require-admin-dispatch`, `actions/select-target-platform`.
- `scripts/`: `installer-release.cjs`, `release-common.cjs`, `drive_installer.ps1`,
  `lich_startup_probe.rb`, `manifest_digest_pin.rb`, `mingw_host_cc.c`.
