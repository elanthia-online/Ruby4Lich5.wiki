# Install scripts

*For players. Describes [`site/install.sh`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/site/install.sh) and
[`site/install.ps1`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/site/install.ps1) as merged from
[#97](https://github.com/elanthia-online/Ruby4Lich5/pull/97) and
[#98](https://github.com/elanthia-online/Ruby4Lich5/pull/98).*

One command installs what Lich needs and then Lich itself.

macOS and Linux:

```sh
curl -fsSL https://ruby4lich5.elanthia.online/install.sh | bash
```

Windows (PowerShell; x64 and ARM64):

```powershell
irm https://ruby4lich5.elanthia.online/install.ps1 | iex
```

`Ruby4Lich5.exe` remains the full Windows installer: it adds a Settings > Apps entry with an
uninstaller and associates `.rb`/`.rbw` files with its Ruby; it adds no shortcuts. The script does the
same (with `-AddShortcut` for Desktop and Start menu shortcuts), and it runs on Windows on ARM.

## macOS and Linux (`site/install.sh`)

It installs the system packages (Homebrew on macOS; apt, pacman or dnf on Linux), then the Ruby
of the Ruby4Lich5 contract, the latest Lich release (verified by SHA-256) and Lich's gems.
Options such as `--no-gtk` and `--dir` go after `bash -s --`, for example
`curl -fsSL https://ruby4lich5.elanthia.online/install.sh | bash -s -- --no-gtk`; see `install.sh --help`.

- **Ruby:** prebuilt, with [rv](https://rv.dev), on macOS 14+ and on Linux (x86_64, arm64) with
  glibc 2.39+ (Ubuntu 24.04, Debian 13, Fedora 40 or newer). The Ruby tarball is checked against the
  SHA-256 GitHub publishes for it. Everywhere else (Debian 12 and Chromebooks, Ubuntu 22.04, older
  macOS) the script compiles Ruby with rbenv, as the gswiki guides do; `--use-rbenv` forces that.
  Gems install with `bundle install --prefer-local`, so the gems Ruby already ships aren't rebuilt.
  Lich's release ships no `Gemfile.lock`, so the gems resolve afresh for the new Ruby, and that lock
  replaces the folder's old one.

- **Ruby version:** the Ruby4Lich5 contract's Ruby (the gem manifest's `ruby_installer_version`,
  which Lich's `.ruby-version` follows), never older than the latest Lich's `REQUIRED_RUBY`.
  `--ruby` picks another.
- **Existing Lich folder:** running the script again upgrades it in place to the latest release.
  `lib/` is replaced whole, as Lich's own updater does. The release's other files, including its
  `scripts/` and `data/` files, are copied over (into a symlinked `scripts/` or `data/` too). Anything
  not in the release (settings, logins, data, logs) is kept. The gems are installed and checked against
  the new release, and every path the upgrade writes is checked, before the folder is touched: the
  release's files, Bundler's `Gemfile.lock` and `.bundle/config`, and `lib/` with every folder in it.
  A failure up to then leaves the previous Lich and Ruby untouched, and a path the upgrade can't write
  (such as a release script linked to your own copy, or a lock left read-only by `sudo bundle
  install`) is named instead. The copy itself writes the release's other files first and swaps `lib/`
  in last: the previous `lib/` is parked inside the Lich folder and the new one moved in. If that
  fails or is interrupted (Ctrl-C, a closed terminal), a partial new `lib/` is removed and the
  previous one put back. A copy that still fails partway, or a run killed outright, may leave some
  release files updated, and a rerun finishes it. It keeps the folder's Bundler setting for which
  gem groups to leave out, so a folder set up with `--no-gtk` stays without GTK (`bundle config
  unset without` in the folder, then a rerun, turns it back on). `--use-rbenv` isn't remembered: pass it on each run.
- **Ruby switch:** the new Ruby becomes the one Lich uses (the rv link, or `rbenv global`) only after
  Lich's gems load with it, so a failed upgrade leaves the previous Ruby working.
- **Intel Macs:** Homebrew no longer supports them, so GTK's dependencies would compile from
  source, which failed or ran for hours in testing. With GTK, the script stops there and points to
  Windows in Parallels (`--allow-intel-mac` tries anyway). `--no-gtk` works on Intel Macs.

## Windows (`site/install.ps1`)

- **Ruby:** rv installs the RubyInstaller build that the live Ruby4Lich5 gem manifest was built for
  (the contract's `ruby_installer_version`, which Lich's `.ruby-version` follows), after the script
  checks the archive's SHA-256. The latest Lich's `REQUIRED_RUBY` is the lowest Ruby it accepts. By default that's Ruby alone; `-DevKit` (below)
  adds the DevKit and MSYS2. The new Ruby becomes the one Lich uses (`current`, below) only after
  Lich's own startup gem check passes with it, so a failed upgrade leaves the previous Ruby working.
- **Gems:** installed prebuilt from that manifest, each checked against its SHA-256, in the
  manifest's order. That's the set Lich's own startup check enforces, so Lich starts without a
  repair and nothing is compiled. A gem is skipped only when that exact build (version and
  platform) is already installed. The caller's `GEM_HOME`/`GEM_PATH` are ignored.
- **Gem selection:** Lich's own recovery policy (`lib/recovery_unit_policy.rb`) picks the manifest
  units for the Lich version being installed, so version ranges and retired gems are handled the way
  Lich handles them. It's read from the new release, staged beside the Lich folder, before the folder
  changes, so the policy is always the current Lich's; an existing folder is upgraded in place only
  afterwards.
- **Ruby folder (`-RubyDir`):** `C:\Ruby4Lich5` by default, laid out like `Ruby4Lich5.exe`'s:
  each Ruby in `<RubyDir>\<version>`, with the junction `<RubyDir>\current` pointing at the one in
  use, re-pointed on upgrades. `current\bin` goes on the user `PATH`. Reruns use the folder recorded
  last time. The script refuses to share a folder `Ruby4Lich5.exe` is installed in. The `PATH` edit
  keeps `%VAR%` entries and the value's registry type, as `update-ruby-path.ps1` does. If another Ruby
  is on the system `PATH`, new windows find it first; the plan says so, and the printed command
  (and `-AddShortcut`'s shortcuts) use Lich's Ruby.
- **Lich folder (`-Dir`):** an existing install is found (the last one this script installed,
  `Desktop\Lich5`, `<RubyDir>\Lich5` or `C:\Ruby4Lich5\Lich5`). Otherwise the script asks, offering the
  same choices as `Ruby4Lich5.exe`: `Desktop\Lich5` for GemStone IV, `<RubyDir>\Lich5` for
  DragonRealms, or a folder of your choice. `-Yes` takes `Desktop\Lich5`. The Ruby folder itself, or a
  folder inside `current` or a Ruby version folder, is refused, since upgrades and uninstalling
  replace those.
- **Upgrading Lich:** an existing folder is upgraded in place to the latest release. `lib\` is replaced
  whole, as Lich's own updater does, and the release's other files (its `scripts\` and `data\` files
  included) are copied over, while settings, logins, data and logs are kept. The gems and Lich's gem check run against the new release
  first, so a failure leaves the previous Lich and Ruby working. With Lich running from this Ruby, the
  script stops before changing anything.
- **Windows integration:**
  - `.rb`/`.rbw` file associations, per user, when nothing else owns them. Associations that open
    with another Ruby (such as `Ruby4Lich5.exe`'s) are left alone.
  - No shortcut by default, like `Ruby4Lich5.exe`. `-AddShortcut` adds "Start Lich5" on the Desktop
    and "Lich5" in the Start menu; later runs keep them pointed at the current Lich and Ruby.
  - A Settings > Apps entry, "Lich5 (Ruby4Lich5 install script)".
- **Uninstall:** from that Apps entry, or with `-Uninstall`. It removes only what the script recorded
  in `%LOCALAPPDATA%\Lich5\install-state.json`, and only while it's still the script's (associations
  that now point elsewhere are left alone). The Lich folder is kept unless `-RemoveLich` is given;
  the Ruby folder is removed once it's empty (a DragonRealms Lich folder kept inside it keeps it).
  It removes only Ruby versions the script installed, runs MSYS2's own uninstaller for a DevKit, and
  deletes folders without following junctions inside them. It stops before changing anything while
  Lich is running from that Ruby.
- **Windows on ARM:** `-UseArmManifest` sets the user variable `LICH_GEM_MANIFEST_URL` to the ARM
  gem manifest ([#62](https://github.com/elanthia-online/Ruby4Lich5/issues/62); see [Platforms and ARM64](Platforms-and-ARM64)): Lich then enforces the ARM gem
  versions at startup and repairs from them. Lich 5.25.1 and earlier need it; the next lich-5
  release picks the ARM manifest on its own (L2), so the option is then unnecessary.
- **DevKit (`-DevKit`):** also installs the RubyInstaller DevKit, MSYS2 and the MINGW toolchain,
  through `ridk install 1 2 3`, for compiling gems yourself. Lich doesn't need it. MSYS2 goes inside
  the Ruby folder, as with `Ruby4Lich5.exe`'s DevKit option, so uninstalling removes it. If ridk
  finds an existing MSYS2 (such as `C:\msys64`), it updates that one instead.
- **Options:** `-Dir`, `-RubyDir`, `-NoPath`, `-NoAssociations`, `-AddShortcut`, `-DevKit`, `-UseArmManifest`,
  `-Uninstall`, `-RemoveLich`, `-Yes`. Pass them with
  `& ([scriptblock]::Create((irm https://ruby4lich5.elanthia.online/install.ps1))) -Dir C:\Games\Lich5`.

## Testing and publishing

The `Install script` workflow tests both scripts on every change to `site/`, and a merge to `main`
publishes `site/` to `ruby4lich5.elanthia.online` only after every test passes. See
[Workflows reference](Workflows-Reference#install-scripts-and-github-pages).

## Problems?

See [FAQ](FAQ) and the player section of [Troubleshooting](Troubleshooting#for-players).
