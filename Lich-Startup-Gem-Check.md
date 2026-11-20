# Lich startup gem check

*What happens on the Lich side. The authority is lich-5's
[`docs/dependency-recovery/windows-r4l5-gem-manifest.md`](https://github.com/elanthia-online/lich-5/blob/main/docs/dependency-recovery/windows-r4l5-gem-manifest.md),
`lib/gemcheck.rb`, `lib/dependency_recovery.rb` and `lib/accepted_gem_policy.rb`.
Verified against lich-5 `main` (5.25.0).*

## In one sentence

On Windows, Lich 5.24.0 and later downloads Ruby4Lich5's gem manifest **every time it
starts**. It refuses to continue with gems the manifest doesn't accept, and offers to repair
them from Ruby4Lich5's approved artifacts.

## Which manifest Lich reads

| Lich | Source |
|---|---|
| Default | `https://github.com/elanthia-online/Ruby4Lich5/releases/download/R4L5-gem-bundle-x64-mingw-ucrt/R4L5-gem-manifest.json` (`DependencyRecovery::DEFAULT_MANIFEST_URL`) |
| Override | environment variable **`LICH_GEM_MANIFEST_URL`** |

Today the default URL is x64 regardless of your platform. Native ARM64 users opt in to the
ARM manifest with `LICH_GEM_MANIFEST_URL` (see [Platforms and ARM64](Platforms-and-ARM64)).
lich-5 work item **L2** will pick the URL by platform automatically.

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

## What a repair does

If something is missing or below its floor:
1. Lich asks for consent.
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
| 5.25.0+ | Also reads `minimum`, `self_build_equivalent` and `LICH_GEM_MANIFEST_URL`-driven ARM recovery |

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
