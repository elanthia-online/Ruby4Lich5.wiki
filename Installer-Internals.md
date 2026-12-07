# Installer internals

*`Ruby4Lich5-installer.iss`, `.github/workflows/build-ruby4lich5-installer.yaml`,
`fetch-lich.ps1`, `update-ruby-path.ps1`. Verified at `615cf07`. For the player view, see
[Installing Ruby4Lich5](Installing-Ruby4Lich5).*

## The baked model

The installer doesn't compile anything or ship MSYS2:
1. CI extracts a **stock RubyInstaller** (`.exe`, `/components=ruby`) of the version in
   `target-ruby.json`.
2. CI `gem install --local`s the **accepted candidate's** prebuilt gems into that tree.
3. Inno Setup packs the finished tree. Setup just lays it down (file-copy fast).
4. **Lich is fetched at install time** (latest release), so it's never baked.

## Build workflow: `build-ruby4lich5-installer.yaml`

### Inputs
| Input | Meaning |
|---|---|
| `release-request` | Blank for a manual dispatch. Set only by the coordinator (`r4l5-release-<run id>-1-<phase>`) |
| `gem-source` | `accepted-candidate` (release builds) or `actions` (a tested Actions artifact; test builds) |
| `gem-candidate-tag` | The exact accepted candidate tag. Never a production tag. Its manifest must equal the **live** manifest (`Resolve-AcceptedGemCandidate`). |
| `gem-build-run-id` | For `gem-source=actions` |
| `ruby-series` | Default `4.0`; must match the artifact |
| `installer-version` | `NNN.NNN.NNN`; default-branch builds assemble a draft |
| `platform` | Default `x64-mingw-ucrt`. **The job holds to x64** ("Hold the installer to x64-mingw-ucrt"). |

### Jobs
1. **`preflight_version`**: rejects an occupied version before any native work.
2. **`build_installer`** (`windows-latest`):
   - installs RubyInstaller and the gems;
   - checks the installed tree against the accepted manifest (`bin/check_installer_inventory.rb`);
   - compiles with `ISCC`, passing `/DRubyVersion`, `/DGemBundleVersion`, `/DInstallerVersion`;
   - writes `installer-provenance.json`.
3. **`draft_release`** (default branch only; concurrency group
   `gem-manifest-promotion-x64-mingw-ucrt`):
   - creates or resumes a **draft** release owned by this run (`Source:` and `Build run:`
     body lines + provenance);
   - uploads the four assets and writes `installer-release-receipt.json`;
   - rechecks that the live manifest hasn't moved ("Accepted recovery changed; inspect and
     rebuild before release").

**Draft ownership:** only a re-run of the same build run can resume its draft. To rebuild the
same version from a new run, delete the draft **by id**.

### Release assets
`Ruby4Lich5.exe`, `installer-provenance.json`, `resolution-lock.json`, `gem-build-metadata.json`.

## The Inno Setup script

| Setting | Value | Why |
|---|---|---|
| `AppId` | `{edd9ccd7-33cb-4577-a470-fe8fd087eb07}` | **Never change it.** It identifies Lich 5 for upgrades (a new GUID only at Lich 6). |
| `DefaultDirName` | `C:\Ruby4Lich5` | |
| `PrivilegesRequired` | `lowest` | Per-user install, no UAC |
| `DisableWelcomePage`, `DisableReadyPage` | Yes | (#60 asks for visible disclosure of system changes) |
| `UsePreviousAppDir` | No | |
| `AppVerName` | `Ruby4Lich5 Ruby <ver> (Gems <bundle>) -- Lich fetched at install` | The Lich version isn't known at compile time |
| Compression | `lzma2/ultra64`, solid | |
| Silent installs | **Refused** in `InitializeSetup` | Unattended installs aren't supported, by explicit decision |

### Types, components, tasks
- **Types:** `full`, `lichonly`, `rubyonly`.
- **Components:** `lich` (fetch Lich), `rubygem` (Ruby + gems → `{app}\<RubyVersion>\`).
- **Tasks:** `LichGS` (Desktop), `LichDR` (`{app}\Lich5`), `LichCustom` (folder page). All are
  unchecked and exclusive, and one is **required** whenever `lich` is selected.

### Post-install (`CurStepChanged(ssPostInstall)`)
1. **Ruby** (`rubygem` component):
   - `rmdir` the old `{app}\current` junction, then `mklink /J {app}\current {app}\<ver>`.
     Junctions need no elevation. A failure here is non-fatal.
   - Run `update-ruby-path.ps1 -Mode Install`. It rewrites this install root's entries in
     the **user** `PATH`, keeping only `{app}\<ver>\bin`, and broadcasts the environment
     change.
2. **Lich** (`lich` component):
   - Run `fetch-lich.ps1` in `{tmp}`, showing a marquee progress bar and live status text.
   - The script resolves the latest `elanthia-online/lich-5` release (retrying on transient
     failures, with a github.com page fallback for API rate limits).
   - It verifies the `lich-5.zip` SHA-256 and extracts to `{app}\R4LInstall\Lich5`.
   - Then `xcopy` copies the result to the chosen folder. It calls `xcopy.exe` directly, not
     through `cmd /c`, so `%VAR%` in folder names isn't expanded.
   - On failure, **no message box** (it would block UI-automated acceptance runs). The finish
     page shows "Lich was not installed" plus the reason, separating integrity failures from
     network failures.
3. **DevKit** (finish-page checkbox, unchecked): `ridk install 2 3`, `postinstall nowait`
   with a visible console, matching RubyInstaller's own installer.

### Registry
Per user (HKCU), all removed on uninstall:
- `.rb` → `RubyFile`, `.rbw` → `RubyWFile`;
- icons and `shell\open\command` pointing at `{app}\<ver>\bin\ruby(w).exe`.

### Uninstall
`CurUninstallStepChanged(usUninstall)` runs `update-ruby-path.ps1 -Mode Uninstall` to remove
this install root's `PATH` entries. Registry keys use `uninsdelete*` flags.

> [#60](https://github.com/elanthia-online/Ruby4Lich5/issues/60) (code signing) asks for the
> PATH and file-association changes to become **visible, user-choosable tasks**. Today they
> happen without a prompt.

## Acceptance testing the installer

`release-check-installer-acceptance.yml` drives the **real wizard** with UI Automation
(`.github/scripts/drive_installer.ps1`) on clean `windows-latest` runners: full type, the
`LichDR` task, `C:\Ruby4Lich5`. It then starts Lich on the installed Ruby against the live
manifest.

Each leg must report "started with no repair". The legs are:
- `installed`: the Lich the installer fetched;
- `pinned`: the contract's `lich5_commit`;
- each extra ref (default `main`).

See [Release runbook step 7](Release-Runbook#step-7-installer-acceptance).

## Known limitations

- x64 only. ARM64 users get an emulated x64 Ruby. A native installer waits on [#70](https://github.com/elanthia-online/Ruby4Lich5/issues/70).
- The installer is not code-signed yet ([#60](https://github.com/elanthia-online/Ruby4Lich5/issues/60)).
- Every x64 manifest promotion needs a new installer, because lich-5 CI binds Latest to the
  live manifest. #70 (D6) proposes ending that coupling.
- Old `{app}\<version>` trees are kept after upgrades.
