# Gem factory

*`.github/workflows/ruby4-bundled-gems-suite.yml` ("Build Ruby4 Bundled Gems Suite"), about 2,300
lines, plus `lib/ruby4lich5/*` and `bin/*`. Verified at `615cf07`.*

## What it does

Given one lich-5 commit, the factory:
1. builds every gem Lich needs for one platform;
2. proves they load on a clean Ruby;
3. generates the manifest;
4. checks that manifest with lich-5's own recovery code;
5. optionally publishes everything as an immutable **candidate** prerelease.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `lich5-commit` | **required** | Full 40-character SHA of the lich-5 commit that owns the Gemfile, lock and shared reader. Its reviewed files must equal `vendor/lich5/` ([Runtime contract](Runtime-Contract#how-the-factory-enforces-it)). |
| `publish` | `false` | `true` publishes a candidate release. `false` keeps only Actions artifacts, so there's nothing to inspect or promote. |
| `accepted-candidate-tag` | blank | Reuse unchanged packages from the **currently accepted** candidate. Blank means a full build. |
| `platform` | `x64-mingw-ucrt` | A row of `config/platforms.json`. |
| `genesis` | `false` | A platform's first manifest (no predecessor). See [Platforms and ARM64](Platforms-and-ARM64#genesis). |
| `ruby-installer-version` | blank | Must equal `config/target-ruby.json` if given. |
| `ruby-gnome-version` | blank | Defaults to `gtk_version`. Must have a reviewed `gtk_sources` entry. |
| `runtime-gems` | blank | Root selection. Blank follows the registry. A complete non-GTK set may omit gtk3. Any other subset is **unpromotable**. |
| `version-overrides` | `{}` | Diagnostic name→version JSON. **Always unpromotable.** |
| `diagnostic-mkmf-logs` | `false` | Keep native build logs. |
| `release-request` | blank | Coordinator correlation ID. Doesn't grant approval. |

Dispatch: administrators only, `workflow_dispatch` only (`require-admin-dispatch`). Always use
`--ref main`. A factory run from another branch **still publishes** a candidate.

```sh
gh workflow run ruby4-bundled-gems-suite.yml --repo elanthia-online/Ruby4Lich5 --ref main \
  -f publish=true -f lich5-commit=<full sha> [-f accepted-candidate-tag=<tag>] [-f platform=aarch64-mingw-ucrt]
```

## Jobs and stages

### Job 1: `select_platform` (ubuntu)
Reads and validates the row from `config/platforms.json`: runner, MSYS2 env, toolchain and
RubyInstaller asset suffix.

### Job 2: `build_ruby4_bundled_gems_suite` (`windows-latest` or `windows-11-arm`)
1. **Validate inputs** against `target-ruby.json` and `gtk_sources`.
2. **Check out the selected lich-5 commit** and verify its identity.
3. **Download and verify RubyInstaller.** Its digest comes from the RubyInstaller GitHub
   release asset (`verify-archive-download.ps1`).
4. **Capture the pristine RubyInstaller inventory**: the gems Ruby ships.
5. **Derive the bundle resolution**:
   - read lich-5's Gemfile/lock with the vendored reader;
   - apply [floors](Ruby-Floors);
   - resolve closures (`Gem::Resolver` / `bundle lock`, no hand-rolled solver);
   - classify every gem (`Classifier`, `ContractPlanner`, `BuildPlanner`);
   - write the **resolution lock** and the MSYS2 package list.
6. **Prepare accepted package reuse** (only if `accepted-candidate-tag` is set; see below).
   It also records patch fingerprints.
7. **Install the MSYS2 build surface** (`UCRT64` gcc or `CLANGARM64` clang) and build a
   sanitized `PATH`.
8. **Download upstream gem sources**, verified against lock checksums.
9. **Prepare native gems** in Ruby (`NativeGemPreparer`): classify, normalize gemspecs
   (`GemspecNormalizer`) and apply curated `patches/` to `gtk` members (`PatchApplier`,
   which asserts exact match counts). Missing GTK patches can be generated (`PatchGenerator`).
10. **Build the GTK3 suite** in `build_order`, then **build and stage the runtime gem
    bundle**. Each native gem's DLL closure is walked and vendored (the PowerShell
    DLL-closure walker). Known-benign system DLLs are on a curated list; anything else is
    reported.
11. **Verify unchanged accepted package bytes** (reuse only) and **revalidate the staged
    bundle** against the resolution lock.

### Job 3: `smoke_ruby4_bundled_gems_suite` (a fresh runner)
1. Install a **clean** RubyInstaller with no MSYS2.
2. Install the packaged bundle with the factory's ordered
   `gem install --local --ignore-dependencies` loop.
3. Run a throwaway `Gemfile` + `Bundler.require`, which gets require order right
   automatically, plus each gem's `smoke_requires`. GTK also runs `Gtk.init`.
4. **sqlite3 parity**: on aarch64, check that the self-built sqlite3 behaves like upstream's
   x64 gem.
5. Stage `gem-build-metadata.json` (checksums, patch fingerprints, build info) and upload.

Bundled upstream test suites are run best-effort and reported, **never** used as a gate.

### Job 4: `publish_ruby4_bundled_gems_suite` (only with `publish=true`)
1. **Generate the candidate manifest** (`bin/generate_gem_manifest.rb`). This applies the
   lifecycle policy against the accepted predecessor and the package policy (`minimum`,
   `self_build_equivalent`).
2. **Validate every candidate unit with pinned lich-5 recovery.**
3. **Publish the run-numbered candidate** `R4L5-gem-bundle-<platform>-candidate-<run id>-<attempt>`
   as a prerelease, then **verify every asset digest** after upload.

   For genesis, it first proves the production release is absent (HTTP 404 for both the
   release and the tag, and no draft with that name).

The step summary prints `Candidate: <tag>`.

## Candidate release contents

| Asset | What |
|---|---|
| `R4L5-gem-manifest.json` | The candidate manifest |
| `R4L5-gem-bundle-<platform>.zip` | The multi-gem bundle (GTK units, pure closures). Includes `runtime-gems-install-targets.txt`, `delivery-map.json`, `verified-source-packages.json` and `gem-build-metadata.json`. |
| `R4L5-<gem>-<ver>-<platform>.gem` | Single native gems (ox, curses, ...) |

Upstream pass-through gems (ffi, x64 sqlite3) aren't re-uploaded. The manifest points at
rubygems.org and `delivery-map.json` records them.

## Accepted package reuse

With `accepted-candidate-tag`, the factory copies the accepted candidate's bytes for every
package that **hasn't changed**, instead of rebuilding. A package is rebuilt when:
1. its resolution-lock entry differs (version, dependencies, classification);
2. its **curated patch fingerprint** (`patches/<name>/`) differs from what the accepted build
   recorded;
3. it's a `native_self_contained` package with a changed runtime dependency (repeated until
   stable);
4. it's in the `gtk` role and **any** GTK member changed. GTK always rebuilds as one unit.

Reuse **requires the currently accepted candidate** ("Reuse requires the currently accepted
candidate.").

**Build-code changes aren't detected:** `GemspecNormalizer`, the `PatchGenerator` template
and inline workflow substitutions. Do a **full build** after changing them. Details:
[`docs/ACCEPTED-PACKAGE-REUSE.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/ACCEPTED-PACKAGE-REUSE.md).

## Failure is cheap

A failed factory run changes nothing in production. The publish job writes only its own new
candidate. Fix the cause and **dispatch fresh**; don't re-run the old one.

## Related diagnostics

- `validate-novel-gem.yml`: does a never-seen gem compile with a generic MSYS2 toolchain?
- `rubyinstaller-provenance.yml`: is this RubyInstaller archive what it claims to be, and
  does its `ruby.exe` run?
- `msys2-package-list-diagnostic.yml`: MSYS2 package-list derivation.
