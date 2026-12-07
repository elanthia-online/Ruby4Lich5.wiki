# FAQ

## For players

**What is Ruby4Lich5?**
The installer for Lich5. It installs Ruby 4, GTK3 and the native gems Lich needs, then
downloads the latest Lich5. On Windows the gems are prebuilt, so nothing compiles; that's `Ruby4Lich5.exe` (see
[Installing Ruby4Lich5](Installing-Ruby4Lich5)) or a one-command PowerShell script. On macOS
and Linux, a one-command install script sets up Ruby and builds Lich's gems on your machine. See
[Install scripts](Install-Scripts).

**Do I need the DevKit / MSYS2?**
No. It's only for people who want to compile gems themselves.

**Why does Lich sometimes ask to repair gems when it starts?**
Lich checks your gems against the current approved list on every start. After Ruby4Lich5
publishes a newer approved gem, older installs get offered a repair. Accept it. See
[Lich startup gem check](Lich-Startup-Gem-Check).

**Can I install a newer gem version myself?**
Generally yes. Installed versions **at or above** the accepted version that satisfy Lich's
Gemfile are accepted. For packages marked `self_build_equivalent` (ox, curses, and sqlite3
on ARM), your own `gem install` build of the **same** version is accepted too.

**Lich says a RubyInstaller gem is "below its floor".**
Your Ruby installation itself is too old or damaged. Lich can't fix that. Install or
reinstall the latest Ruby4Lich5. See [Ruby floors](Ruby-Floors).

**I'm on a Windows ARM laptop.**
`Ruby4Lich5.exe` gives you an emulated x64 Ruby, which works. The PowerShell
[install script](Install-Scripts) installs a native ARM64 Ruby with the ARM gems instead. A native ARM manifest
exists and is being soak-tested. Volunteers on Lich 5.25.0 or 5.25.1 with native ARM Ruby can opt in;
see [Platforms and ARM64](Platforms-and-ARM64#r7-soak-how-to-help). A native ARM installer
is planned (#70).

**Why does Windows warn that the installer is from an unknown publisher?**
It isn't code-signed yet. That's planned via SignPath Foundation (#60). You can check the
download's SHA-256 against `installer-provenance.json` on the release.

**Can I do a silent/unattended install?**
No. It's deliberately refused.

**Can I pick a specific Lich version during install?**
No. The installer always fetches the latest Lich release. Older versions are on the
[lich-5 releases page](https://github.com/elanthia-online/lich-5/releases).

**Where do things go?**
- Ruby: `C:\Ruby4Lich5\<ruby version>\`, with `C:\Ruby4Lich5\current` pointing at it.
- Lich: your Desktop, `C:\Ruby4Lich5\Lich5`, or a folder you choose.
- `PATH` and file associations: your user account only.

## For developers and admins

**Where are gem versions decided?**
In **lich-5's `Gemfile.lock`**, except GTK, which Ruby4Lich5 owns (`config/target-ruby.json`).
See [Runtime contract](Runtime-Contract).

**Why is my lich-5 PR's "Windows recovery and installer contract" job red?**
Either your PR changed gem versions or roots (Ruby4Lich5 must promote and release a matching
candidate first), or a Ruby4Lich5 release is mid-flight (the step 4 → 8 window). See
[Troubleshooting § lich-5 CI](Troubleshooting#lich-5-ci-failures).

**Why does every x64 promotion need a new installer?**
lich-5 CI requires Latest's `installer-provenance.json` to name the live manifest. #70 (D6)
proposes ending that coupling.

**Why register every lich-5 release here?**
Every Lich since 5.24.0 enforces the shared live manifest and can't be patched afterwards.
Ruby4Lich5 runs each published release's real policy code against every candidate. See
[Supported Lich clients](Supported-Lich-Clients).

**Do I need to re-pin when lich-5 releases?**
Only if one of the reviewed files changed. Registering and re-pinning are different things.
See [the table](Supported-Lich-Clients#three-kinds-of-pin-dont-mix-them-up).

**Can I skip the startup gem check while developing?**
On lich-5 main after 5.25.1 (not in 5.25.1; lich-5#2514): `--bypass-gemcheck` or
`LICH_BYPASS_GEMCHECK=1`. It skips the check and its repairs, so a missing gem fails where it
loads. For a session Saga starts, set the variable. See
[Lich startup gem check](Lich-Startup-Gem-Check).

**Can I re-run a failed promote?**
**No. Never.** Start again from inspect. See [Troubleshooting](Troubleshooting#promote-failures).

**Can I delete old candidate releases?**
Only ones no live manifest (any platform) and no restorable rollback references. Use the
URL-listing script in `docs/RELEASING.md` → Rules. Never delete the production bundle zip,
the candidates the live manifests download from (since 040.006.009: `...-46932499204-1` and
`...-46933408785-1`), or one a restorable rollback still names (such as the aarch64 genesis
candidate).

**Why is `manifest/R4L5-gem-manifest.json` different from what Lich downloads?**
The checked-in copy lags until the post-release sync PR. Always read the release asset.

**How do I test an installer without releasing it?**
See [Recipes § Throwaway test installer](Recipes#build-a-throwaway-test-installer).

**Why aren't the release workflows automatic on merge?**
By design. Automation may fire only on an authorized administrator's own action, never on a
lower-privileged or external signal ([Design decisions](Design-Decisions#phase-1-decisions-resolved) Phase 1).

**Can I add a gem just in Ruby4Lich5?**
No. Runtime roots must match lich-5's Gemfile. See [Recipes § Add a gem](Recipes#add-a-new-gem).

**Where's the design history?**
[Design decisions](Design-Decisions) (Phases 1-7), and issues #53, #59, #60, #62 and #70.
