# Recipes

Step-by-step answers to "how do I...". Each recipe ends in the [Release runbook](Release-Runbook)
unless it says otherwise. Verified against `72381b4`.

**Contents**
- [Bump a gem version](#bump-a-gem-version)
- [Add a new gem](#add-a-new-gem)
- [Remove or retire a gem](#remove-or-retire-a-gem)
- [Register a new lich-5 release](#register-a-new-lich-5-release)
- [Re-pin to a newer lich-5](#re-pin-to-a-newer-lich-5)
- [Bump the RubyInstaller patch version](#bump-the-rubyinstaller-patch-version)
- [Raise the Ruby floor](#raise-the-ruby-floor)
- [New Ruby minor (ABI 4.0 → 4.1)](#new-ruby-minor-abi-40--41)
- [Bump GTK / Ruby-GNOME](#bump-gtk--ruby-gnome)
- [Set a package minimum](#set-a-package-minimum)
- [Ship an installer-only change](#ship-an-installer-only-change)
- [Promote an aarch64-only change](#promote-an-aarch64-only-change)
- [Build a throwaway test installer](#build-a-throwaway-test-installer)
- [Add a new platform](#add-a-new-platform)

---

## Bump a gem version

*Example: sqlite3 2.10.2 → 2.10.3.*

Gem versions live in **lich-5's `Gemfile.lock`**, not here.

1. **lich-5 PR** bumps the lock. Its "Windows recovery and installer contract" job goes red
   (*"recovery version mismatch for sqlite3: lock requires 2.10.3"*). That's expected.
2. **Ruby4Lich5:** check whether that lich-5 commit changed a reviewed file
   ([table](Supported-Lich-Clients#re-pinning-the-contract-source)). If so,
   [re-pin](#re-pin-to-a-newer-lich-5) first. Otherwise nothing needs committing here.
3. **Factory:** `lich5-commit=<that lich-5 commit>`, `publish=true`, and
   `accepted-candidate-tag=<live candidate>` to rebuild only what changed.
4. **Inspect:** the change list should show only the bumped package (+ closure).
   A `native` line means you need the **older-Ruby check**.
5. **Promote → propose → installer draft → acceptance → publish → sync → lich-5 CI.**
6. **aarch64:** if the gem is on ARM too, repeat factory + inspect + promote with
   `platform=aarch64-mingw-ucrt`. No installer.
7. lich-5 CI goes green, and the lich-5 PR can merge or release.

The factory's `version-overrides` input is for experiments only. Its output is **never
promotable**.

## Add a new gem

1. **lich-5** adds the gem as a runtime root in `Gemfile` (default or profanity group) and
   updates the lock.
2. **Ruby4Lich5 registry** (`config/curated-gems.json`): add an entry with **every**
   platform's target. See [Curated gem registry](Curated-Gem-Registry).
   - pure: `expected_classification: pure`, `build_role: none`;
   - upstream ships a binary for that platform: `native_pass_through`;
   - needs compiling: `native_self_contained` + `msys2_packages`, `build_role: repack`;
   - `bundle_default: true` for roots (must match lich-5's roots exactly);
   - `smoke_requires: ["<require path>"]`;
   - add entries for its new dependencies too (`bundle_default: false`).
3. For a never-built native gem, dispatch **`validate-novel-gem.yml`** first (x64 only).
4. Specs: the seed/merge-back specs compare the registry byte for byte. Update them.
5. Then [bump](#bump-a-gem-version) from step 3. New native unit means the older-Ruby check
   is required.

## Remove or retire a gem

**Don't do this casually.** Read [Gem lifecycle and retirement](Gem-Lifecycle-and-Retirement)
first. Summary:
- lich-5 drops the gem, so lich-5 CI goes red.
- Ruby4Lich5 adds a lifecycle rule in `config/gem-lifecycle.json`:
  - **leaf** gem: `obsolete`;
  - **shared closure**: **ranges**.
- Build from that lich-5 commit, promote, and release.
- Much later, `withdrawn`, once no supported client declares it.
- The guards planned in #70 should land before the first retirement.

## Register a new lich-5 release

**Do this as soon as lich-5 publishes a release** (5.24.0+, prereleases included). Until you
do, promotion is blocked. Full procedure:
[Supported Lich clients § How to register](Supported-Lich-Clients#how-to-register-a-new-lich-5-release).
Model commit: `f639c0b`.

## Re-pin to a newer lich-5

Needed only when lich-5 changes one of:
- `lib/runtime_gem_contract.rb`
- `lib/dependency_recovery.rb`
- `lib/recovery_unit_policy.rb`
- `lib/accepted_gem_policy.rb`
- `lib/startup_policy_compatibility.rb`
- `lib/archive*.rb`

Procedure: [Supported Lich clients § Re-pinning](Supported-Lich-Clients#re-pinning-the-contract-source).
Model commit: `d902476`.

## Bump the RubyInstaller patch version

*Example: 4.0.9-1 → 4.0.10-1, e.g. to pick up Ruby security fixes. This waits on
RubyInstaller2 publishing that release.*

1. Confirm that `oneclick/rubyinstaller2` published `rubyinstaller-4.0.10-1-x64.7z` (and
   `-arm.7z` for ARM). Optionally dispatch **`rubyinstaller-provenance.yml`** with
   `ruby-installer-version=4.0.10-1` (and `platform=aarch64-mingw-ucrt`).
2. Edit **`config/target-ruby.json`**: `"ruby_installer_version": "4.0.10-1"`.
   - The factory refuses any other version ("RubyInstaller version must match
     target-ruby.json").
   - The archive is verified against the RubyInstaller **release asset digest**, so there's
     no hash to type.
3. Update specs/fixtures that assert the old version. Merge.
4. **Full build** (no reuse): the natives should be rebuilt and smoked on the new Ruby.
5. Run the full release. It's **not** installer-only, because the installer's Ruby comes from
   the candidate's build metadata. Expect:
   - the older-Ruby check is required (native lines);
   - a **CI bump** (RubyInstaller differs from the baseline's) and a **Gems bump** (the
     contract's `ruby_installer_version` and `measured_ruby_inventory` change).
6. **Floors don't move.** Users on 4.0.0-4.0.9 keep starting. lich-5 may raise
   `RECOMMENDED_RUBY` separately.
7. aarch64: the same `target-ruby.json`. Run the aarch64 factory + promote too.

## Raise the Ruby floor

*Make Lich require a newer Ruby, e.g. `REQUIRED_RUBY` 4.0 → 4.0.5.*

1. **lich-5** raises `REQUIRED_RUBY` in `lib/version.rb`.
2. **Ruby4Lich5** re-derives the baseline per platform from the official archive:
   ```sh
   ruby bin/derive_ruby_floor_baseline.rb x64-mingw-ucrt 4.0.5-1 rubyinstaller-4.0.5-1-x64.7z <sha256>
   ruby bin/derive_ruby_floor_baseline.rb aarch64-mingw-ucrt 4.0.5-1 rubyinstaller-4.0.5-1-arm.7z <sha256>
   ```
3. The contract build fails until both agree. Build from the lich-5 commit, then run the
   older-Ruby check (it now installs the new baseline), promote and release.
4. Users below the new floor get a clear "install/reinstall Ruby4Lich5" error. They **can't**
   be auto-repaired.

See [Ruby floors](Ruby-Floors).

## New Ruby minor (ABI 4.0 → 4.1)

**A project, not a recipe.** README Phase 6 describes it as "a parameter value", but today
`'4.0'` is hardcoded in:
- `lib/ruby4lich5/curated_gem_registry.rb` (`CURRENT_RUBY_ABI`)
- `lib/ruby4lich5/default_root_selection.rb` (`RUBY_ABI`)
- `lib/ruby4lich5/runtime_contract.rb` (`ruby_abi == '4.0'`)
- `lib/ruby4lich5/contract_planner.rb`
- `lib/ruby4lich5/sqlite3_recovery_update.rb`
- `build-ruby4lich5-installer.yaml` (`ruby-series` default)
- every `"4.0"` key in `config/curated-gems.json`

It would also need:
- `target-ruby.json` (`ruby_abi`, version);
- new floor baselines;
- lich-5 `REQUIRED_RUBY`;
- the installer version's Ruby field `041`;
- a decision on running both ABIs side by side (the manifest schema allows several targets,
  but generation emits one).

## Bump GTK / Ruby-GNOME

*Example: 4.3.9 → 4.4.0.*

GTK is Ruby4Lich5-owned (the `gtk` build role is exempt from lich-5's lock).

1. Add `gtk_sources["4.4.0"] = { commit, sha256 }` (Ruby-GNOME commit + source tarball) and
   set `gtk_version` in **`config/target-ruby.json`**. The factory refuses a version with no
   reviewed immutable source.
2. Check `patches/<gem>/` (cairo, cairo-gobject, gio2, glib2, gobject-introspection, gtk3,
   pango). Patches assert exact match counts against the fetched source, so update them
   when upstream moved.
3. Check lich-5's Gemfile constraint on `gtk3`.
4. Full build (the GTK role rebuilds as one unit anyway) → older-Ruby check (10 native
   members) → full release. Then repeat for aarch64.

## Set a package minimum

See [Package policy § How to set one](Package-Policy#how-to-set-one). Short version:
1. Add the `minimum` key **last** in the ABI object.
2. Update three named spec examples.
3. Do an ordinary promotion, plus an installer release on x64.

## Ship an installer-only change

Example: a `fetch-lich.ps1` fix. Merge the change, then follow
[Release runbook § Installer-only release](Release-Runbook#installer-only-release).
**#90 is waiting for exactly this.**

## Promote an aarch64-only change

1. Factory with `platform=aarch64-mingw-ucrt`, `publish=true` (`genesis` left `false`).
2. Inspect and promote with `platform=aarch64-mingw-ucrt`. Only `ranged` runs; `current`
   and `oldest` write skip markers.
3. Sync `manifest/aarch64-mingw-ucrt/R4L5-gem-manifest.json`.

No installer and no lich-5 CI window: lich-5 CI binds only the x64 manifest.

## Build a throwaway test installer

For EO/power-user evaluation, without touching any manifest:
- Dispatch `build-ruby4lich5-installer.yaml` with `gem-source=actions`,
  `gem-build-run-id=<a successful factory run>` and a version you won't publish.
- **From a non-default branch it builds but doesn't assemble a draft.** Download the
  `ruby4lich5-installer` artifact.
- Production always goes through the full approval chain.

## Add a new platform

1. Add a row to `config/platforms.json` (runner, MSYS2 env, toolchain, RubyInstaller suffix,
   production tag).
2. Add registry targets for every gem.
3. Add a floor baseline entry.
4. Add a platform scope (clients to check, initially in `soak`).
5. Make sure `gem-lifecycle.json` is empty.
6. Run **genesis**.

See [Platforms and ARM64 § Genesis](Platforms-and-ARM64#genesis) and
[`docs/PLATFORM-GENESIS.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/PLATFORM-GENESIS.md).
