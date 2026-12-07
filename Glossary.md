# Glossary

| Term | Meaning |
|---|---|
| **R4L5** | Ruby4Lich5 |
| **x64 / `x64-mingw-ucrt`** | 64-bit Windows Ruby (UCRT). The default platform. |
| **aarch64 / `aarch64-mingw-ucrt`** | Native Windows-on-ARM Ruby |
| **ABI** | Ruby's binary interface series, e.g. `4.0`. Native gems are built per ABI. |
| **RubyInstaller** | The upstream Windows Ruby distribution (`oneclick/rubyinstaller2`), e.g. `4.0.9-1` |
| **MSYS2 / RIDK / DevKit** | The Windows build toolchain. Used by the factory. Optional for users (`ridk install`). |
| **Factory / front door** | `ruby4-bundled-gems-suite.yml`: builds and publishes candidates. See [Gem factory](Gem-Factory). |
| **Candidate** | A factory output published as an immutable prerelease `R4L5-gem-bundle-<platform>-candidate-<run>-<attempt>` |
| **Accepted candidate** | The candidate whose manifest is live |
| **Live manifest** | `R4L5-gem-manifest.json` on `R4L5-gem-bundle-<platform>`, which Lich reads |
| **Production tag** | `R4L5-gem-bundle-<platform>` |
| **Checked-in copy** | `manifest/...` in the repo; lags until the sync PR |
| **Promote** | Replace the live manifest with a candidate's after the gates |
| **Inspect** | The read-only first half of promotion; produces the plan and hashes |
| **Promotion plan** | `promotion-plan.json`: `candidate_sha256`, `live_sha256`, `rollback_sha256`, `change_sha256`, `changes`, `package_policy_changes` |
| **Rollback** | The approved manifest that promote restores if upload/readback fails. Kept in `gem-promotion-result` for 30 days. |
| **Genesis** | A platform's first promotion, with no predecessor. See [Platforms](Platforms-and-ARM64#genesis). |
| **Recover legs** | `current` (5.23.0), `oldest` (5.19.0), `ranged` (the candidate's lich-5 recovers its whole range-selected closure), and `ranged-default` / `ranged-default-gtk` (each recovers one real startup set derived from the pinned `gemcheck.rb`'s `startup_groups`: a `--no-gtk` start and a plain start). Each installs the candidate on a clean Windows runner. |
| **Receipt** | Proof a recover leg ran (recovery receipts), or the installer build's `installer-release-receipt.json` |
| **Skip marker** | Written by a recover leg excluded by platform scope. Never a receipt. |
| **Unit** | A group of gems repaired as one piece, e.g. `gtk3-runtime` (11 gems in one zip) |
| **Members** | The root gems a unit provides |
| **Closure** | A gem plus everything it depends on |
| **Root** | A gem declared directly in lich-5's Gemfile (registry `bundle_default: true`, plus gtk3) |
| **Classification** | `pure`, `native_pass_through` (upstream ships the binary), `native_self_contained` (R4L5 compiles it and vendors DLLs). Needs-system-lib is rejected. |
| **Build role** | `gtk` (Ruby-GNOME suite, patched, one unit), `repack` (unchanged upstream source compiled and repacked), `tooling` (build-only), `none` |
| **Runtime contract** | The `contract` object in a manifest target. See [Runtime contract](Runtime-Contract). |
| **`windows_contract_sha256`** | The semantic identity both repos compute |
| **Shared reader** | lich-5's `lib/runtime_gem_contract.rb`, vendored here |
| **Floors** | Minimum versions of RubyInstaller-shipped gems (from RubyInstaller 4.0.0-1). See [Ruby floors](Ruby-Floors). |
| **Measured inventory** | Exact gems of the build's RubyInstaller (provenance) |
| **`REQUIRED_RUBY` / `RECOMMENDED_RUBY`** | lich-5's minimum and recommended Ruby. Only `REQUIRED_RUBY` moves floors. |
| **`minimum`** | Optional per-package lowest accepted version. See [Package policy](Package-Policy). |
| **`self_build_equivalent`** | Optional flag: the user's own same-version build is accepted |
| **Lifecycle** | `config/gem-lifecycle.json`: `obsolete` / `withdrawn` units, `ranges`. See [Gem lifecycle](Gem-Lifecycle-and-Retirement). |
| **Ranged unit** | `<id>-ranged`, applying to a Lich version range (`lich_versions`) |
| **Re-pin** | Update `vendor/lich5/` to newer lich-5 reviewed files |
| **Register** | Add a published lich-5 release as a startup client |
| **Startup client** | A registered published Lich release whose real policy code is run against candidates |
| **Legacy consumer** | `current` (5.23.0) / `oldest` (5.19.0) recovery readers |
| **Retention** | The rule that every published policy-shipping lich-5 release must be registered |
| **Served-version gate** | `SupportedStartupPolicy.verify!`: every client starts against the candidate at the floors, measured gems and minimums |
| **Platform scope** | Which clients are checked on a platform (`supported-startup-platform-scopes.json`) |
| **Soak** | Probation for a client on a new platform; the R7 ARM volunteer test |
| **Coverage / `CoverageError`** | Lich 5.24+ refuses to start if a declared root has no unit |
| **Provenance** | `installer-provenance.json` on each installer |
| **Installer version** | `RRR.GGG.CCC` (Ruby ABI, Gems counter, CI counter). See [Versioning](Installer-Versioning-and-Provenance). |
| **Proposer** | `propose-installer-version.yaml` |
| **Coordinator** | `release-installer.yml`: one dispatch runs factory → promote → installer → publish with its own run token (#112); not yet used for a release |
| **Release checks** | `release-check-older-ruby.yml`, `release-check-installer-acceptance.yml` |
| **Reuse** | `accepted-candidate-tag`: copy unchanged accepted package bytes instead of rebuilding |
| **Patch fingerprint** | SHA-256 over `patches/<name>/` files, recorded in `gem-build-metadata.json` |
| **Delivery map** | `delivery-map.json`: where each package's bytes come from (bundle zip vs rubygems.org) |
| **Bootstrap installer** | The proposed small online installer (#70) |
| **R/L/M/F items** | Planner IDs in #62: R = Ruby4Lich5, L = lich-5, M = manifest keys, F = floors |
| **EO** | Elanthia Online |
