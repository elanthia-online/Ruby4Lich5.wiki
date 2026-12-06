# Installing Ruby4Lich5

*For players. Verified against `Ruby4Lich5-installer.iss` on `main` at `be236ac`
(installer `R4L5-v040.006.009`).*

## Requirements

- **Windows 11.** The current installer lays down a 64-bit (x64) Ruby. Older Windows
  versions are past end of support and aren't supported.
- **Windows 11 on ARM:** the installer's x64 Ruby runs under Windows 11's x64 emulation. For a
  native ARM64 Ruby, use the PowerShell [install script](Install-Scripts); see also
  [Platforms and ARM64](Platforms-and-ARM64).
- **An internet connection during setup.** The installer downloads the latest Lich5 from
  GitHub while it runs.
- **No administrator rights needed.** Setup installs per-user (`PrivilegesRequired=lowest`).

## Download

> **macOS, Linux, or one command on Windows?** Use the [install scripts](Install-Scripts)
> instead: `curl -fsSL https://ruby4lich5.elanthia.online/install.sh | bash` on macOS and Linux,
> `irm https://ruby4lich5.elanthia.online/install.ps1 | iex` in Windows PowerShell. The rest of
> this page is about `Ruby4Lich5.exe`.

[Latest release](https://github.com/elanthia-online/Ruby4Lich5/releases/latest) →
**`Ruby4Lich5.exe`**.

The installer is **not code-signed yet** ([#60](https://github.com/elanthia-online/Ruby4Lich5/issues/60)),
so Windows SmartScreen may warn you. To check the download, compare its SHA-256 with
`installer_sha256` in the release's `installer-provenance.json`:

```powershell
Get-FileHash .\Ruby4Lich5.exe -Algorithm SHA256
```

## Running the installer

Silent installs (`/SILENT`, `/VERYSILENT`) are **refused on purpose**. Run Setup interactively.

### 1. Install folder

Default: **`C:\Ruby4Lich5`**. Ruby goes into a versioned subfolder, e.g.
`C:\Ruby4Lich5\4.0.10\`.

### 2. Installation type

| Type | Installs |
|---|---|
| **Both Lich and Ruby** (full) | Ruby 4 + all gems, and the latest Lich5 |
| **Lich Installation Only** | Only downloads Lich5 (you already have a suitable Ruby) |
| **Ruby Installation Only** | Only Ruby + gems (you manage Lich yourself) |

### 3. Lich5 folder location

This step appears when Lich is selected, and you must pick one option:

| Option | Folder | Usually preferred by |
|---|---|---|
| Desktop | `%USERPROFILE%\Desktop\Lich5` | GemStone IV players |
| Ruby4Lich5 folder | `C:\Ruby4Lich5\Lich5` | DragonRealms players |
| Choose a different folder... | your choice | anyone |

The custom-folder page is careful:
- If the folder you pick already *is* a Lich folder (named `Lich5`, `Lich-5`, `Lich 5`,
  `Lich_5`, or containing `lich.rbw`), Lich goes straight into it.
- Otherwise it adds a `Lich5` subfolder.
- It refuses folders inside an existing Lich install, inside Setup's own Ruby folder, or
  anywhere you can't write without admin rights.
- It asks before writing into a non-empty folder.

### 4. Finish

Setup then:
1. Copies Ruby and the prebuilt gems.
2. Points **`C:\Ruby4Lich5\current`** at the new Ruby version (a directory junction). Front
   ends can always use `C:\Ruby4Lich5\current\bin\ruby.exe`.
3. Updates **your user `PATH`**: it adds this install's Ruby `bin` and removes stale entries
   from older versions of the same install.
4. Associates `.rb` and `.rbw` files with this Ruby, for your user only.
5. Downloads the latest Lich5 release from GitHub, verifies it by SHA-256, and copies it to
   the folder you chose. GitHub API rate limits are retried, and newer installers (#90,
   once released) fall back to github.com pages.

If the Lich download fails, Ruby is still installed. The finish page says **"Lich was not
installed"**, explains why, and tells you what to do. Run Setup again, or copy the staged
folder yourself.

### Optional: Ruby DevKit

The finish page has an unchecked box: **"Install Ruby DevKit (developers)"**. It runs
`ridk install 2 3`, which downloads about 1.5 GB of MSYS2 so you can compile gems yourself.
**Players don't need it.** All gems Lich uses come prebuilt.

## Upgrading

Run the new `Ruby4Lich5.exe` over the old install:
- The new Ruby version gets its own folder (e.g. `4.0.10\` when upgrading from 4.0.9). `current` and your `PATH` move
  to it.
- Older Ruby version folders are left in place. You can delete them once you've confirmed the
  new one works.
- Your Lich folder isn't touched unless you choose to install Lich again into it.

## Uninstalling

Use **Settings → Apps → Ruby4Lich5**. Uninstall removes the installed files, the `.rb`/`.rbw`
associations and this install's `PATH` entries. Your Lich folder and your data aren't part of
the uninstall if they live outside the install folder.

## After installing

Start Lich as usual (e.g. `C:\Ruby4Lich5\current\bin\rubyw.exe lich.rbw`, or through your
front end).

On every start, Lich checks your gems against the published manifest. If anything is missing
or wrong, it offers to **repair** by downloading the exact approved gems. See
[Lich startup gem check](Lich-Startup-Gem-Check).

## Problems?

See [FAQ](FAQ) and the player section of [Troubleshooting](Troubleshooting#for-players).
