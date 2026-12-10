# Lich startup gem check

*What happens on the Lich side. The authority is lich-5's
[`docs/dependency-recovery/windows-r4l5-gem-manifest.md`](https://github.com/elanthia-online/lich-5/blob/main/docs/dependency-recovery/windows-r4l5-gem-manifest.md),
`lib/gemcheck.rb`, `lib/dependency_recovery.rb` and `lib/accepted_gem_policy.rb`.
Verified against lich-5 `main` `cad1104` (5.25.1 plus #2514, #2545, #2549 and #2550, which
are in lich-5 after 5.25.1 and unreleased).*

## In one sentence

On Windows, Lich 5.24.0 and later downloads Ruby4Lich5's gem manifest **every time it
starts**. It refuses to continue with gems the manifest doesn't accept, and offers to repair
them from Ruby4Lich5's approved artifacts.

## Which manifest Lich reads

| Lich | Source |
|---|---|
| Default, 5.25.1 and earlier | `https://github.com/elanthia-online/Ruby4Lich5/releases/download/R4L5-gem-bundle-x64-mingw-ucrt/R4L5-gem-manifest.json` (`DependencyRecovery::DEFAULT_MANIFEST_URL`), on every platform |
| Default, next release (lich-5 `main` since #2550) | `.../R4L5-gem-bundle-<platform>/R4L5-gem-manifest.json` (`DependencyRecovery.default_manifest_url`). The platform comes from `RuntimeGemContract.runtime_platform`: native ARM64 Ruby (`aarch64-mingw-ucrt`) reads the ARM manifest, and everything else reads x64 |
| Override | environment variable **`LICH_GEM_MANIFEST_URL`** |

Through 5.25.1 the default URL is x64 regardless of your platform, so native ARM64 users opt
in to the ARM manifest with `LICH_GEM_MANIFEST_URL` (see [Platforms and ARM64](Platforms-and-ARM64)).
lich-5 work item **L2** (#2550, merged 2026-12-10) picks the URL by platform, starting with
the next lich-5 release. After that release the variable is no longer needed.

Lich accepts only:
- the target matching your **exact Ruby ABI and platform**;
- HTTPS URLs;
- `sha256:<hex>` digests.

## What gets checked

1. **Which roots are needed.** These are the `default` Gemfile group, plus `gtk` unless you
   start with `--no-gtk` or `--no-gui`.
2. **Coverage.** Every declared root must be covered by a unit in the manifest. If not,
   5.24.0+ stops with a `CoverageError`, even if the gem is installed. This is why
   Ruby4Lich5 can never just drop a gem; see [Gem lifecycle](Gem-Lifecycle-and-Retirement).
3. **Versions.** Each selected package's floor is its `minimum` if the manifest sets one,
   otherwise its exact `version`.
   - Installed versions **at or above** the floor that satisfy the Gemfile are accepted.
     A newer install stays eligible.
   - `self_build_equivalent` packages also accept your own same-version build.
     See [Package policy](Package-Policy).
4. **RubyInstaller's own gems** (openssl, zlib, resolv, ...) must be at or above their
   **floors** ([Ruby floors](Ruby-Floors)). Lich **cannot repair these**. You get one error
   naming every gem below its floor and telling you to install or reinstall Ruby4Lich5.

**Offline (5.25.1+):** if the manifest can't be downloaded, Lich checks against the last
accepted manifest it saved, or failing that only for missing gems. It never repairs without a
live manifest.

**Skipping the check (in lich-5 after 5.25.1, unreleased; lich-5 #2514):** start with
`--bypass-gemcheck`, or set `LICH_BYPASS_GEMCHECK` to anything except empty, `0`, `false`,
`no` or `off`. Lich then doesn't check, pin or repair gems.

## What a repair does

If something is missing or below its floor:
1. Lich asks for consent. If the prompt is declined, times out (120 s) or can't be shown,
   nothing is installed and Lich exits:
   - **5.24.0 through 5.25.1** say only "Required gems … not installed. Exiting.", even when the
     gems are installed and only need a version repair. The reason is in
     `lich5-missing-gems.log`.
   - **In lich-5 after 5.25.1 (unreleased; lich-5 #2545)** the notice gives the reason (not
     answered within 2 minutes, declined, or prompt unavailable). It lists not-installed gems
     apart from installed ones ("need a version repair" on the accepted-version path,
     otherwise "need a repair") and names `lich5-missing-gems.log`. The log entry starts
     "No gem repair ran: <reason>." macOS Bundler consent uses the same notice.
2. It downloads the unit's artifact from the manifest's URL and verifies its SHA-256.
3. Native units are installed by a **detached helper process**, because a running Ruby can't
   replace DLLs it has loaded.
4. Lich **relaunches** and checks again.

A repair installs the whole **unit** (e.g. all 11 GTK gems) with `force: true`, even if only
one package changed.

## Older Lich versions

| Lich | Behavior |
|---|---|
| before 5.19.0 | Not a Ruby4Lich5 recovery consumer |
| 5.19.0 - 5.23.x | Legacy recovery: fails only if a gem is **missing**, then repairs from the manifest |
| 5.24.0+ | Full enforcement as above (`AcceptedGemPolicy`) |
| 5.25.0+ | Also reads `minimum` and `self_build_equivalent`. (`LICH_GEM_MANIFEST_URL` exists since 5.19.0; the ARM manifest is checked only for 5.25.0 and 5.25.1.) The next release reads the ARM manifest by default on native ARM64 Ruby (L2). |

Ruby4Lich5 keeps all of these working. See [Supported Lich clients](Supported-Lich-Clients).

## lich-5 CI's side of the contract

lich-5 CI runs the job **"Windows recovery and installer contract"**
(`.github/scripts/check_r4l5_contract.rb`), which `ci-gate` requires. It checks that:
- lich-5's lock agrees with the **live** manifest (version per package, upstream checksums,
  `windows_contract_sha256`);
- the **Latest** Ruby4Lich5 installer's `installer-provenance.json` names that exact manifest
  and contract.

So a lich-5 PR that changes gem versions stays red until Ruby4Lich5 promotes a matching
candidate and publishes a matching installer. The same check runs on all PRs, even
unrelated ones, so a release window in Ruby4Lich5 turns every lich-5 PR run in that window
red. See [Release runbook step 10](Release-Runbook#step-10-clear-lich-5-ci).
