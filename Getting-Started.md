# Getting started

A 10-minute orientation. Each section links to the deep-dive page.

## What Ruby4Lich5 produces

| Output | Where it lives | Who consumes it |
|---|---|---|
| **`Ruby4Lich5.exe`** (installer) | GitHub Release `R4L5-vNNN.NNN.NNN`, marked Latest | Players installing Lich on Windows |
| **Gem manifest** `R4L5-gem-manifest.json` | Release tag `R4L5-gem-bundle-<platform>` | Every Lich 5.24.0+ on Windows, at every startup |
| **Gem artifacts** (`.gem` files, bundle `.zip`) | Candidate prereleases `R4L5-gem-bundle-<platform>-candidate-<run>-<attempt>`, plus rubygems.org | Lich's repair (download) and the installer build |
| **`installer-provenance.json`** | Each installer release | lich-5 CI, which checks that Latest matches the live manifest |

## The five ideas you need

1. **Versions come from lich-5.** The factory takes a lich-5 commit and reads its `Gemfile`
   and `Gemfile.lock`. Ruby4Lich5 owns only the GTK versions and *how* gems are built.
   See [Runtime contract](Runtime-Contract).
2. **Binary gems, baked.** Native gems (GTK3 stack, ox, curses, and sqlite3 on ARM) are
   compiled on CI with MSYS2 and carry their own DLLs. Users never compile anything.
   See [Gem factory](Gem-Factory).
3. **The manifest is policy.** Since 5.24.0, Lich refuses to run with gems the manifest
   doesn't accept, and offers to repair them. A bad manifest affects every Windows user at
   once. See [Lich startup gem check](Lich-Startup-Gem-Check).
4. **Candidate, then promote.** Nothing goes live directly. A candidate is built,
   inspected, run through real Lich recovery on clean Windows runners, and only then
   promoted with the exact reviewed hashes. See [Promotion and recovery gates](Promotion-and-Recovery-Gates).
5. **Every published Lich must keep working.** Each lich-5 release that enforces the
   manifest is **registered** here, and every candidate is tested against all of them.
   See [Supported Lich clients](Supported-Lich-Clients).

## The lifecycle of a change

```
lich-5 PR changes Gemfile.lock
        │   (lich-5 CI "Windows recovery and installer contract" goes red)
        ▼
Ruby4Lich5 factory run (lich5-commit = that commit)  ──►  candidate prerelease
        ▼
inspect + recover legs (+ older-Ruby check)          ──►  reviewed hashes
        ▼
promote                                              ──►  live manifest changes
        ▼
propose version → build installer draft → acceptance → publish as Latest
        ▼
sync checked-in manifest; re-run lich-5 CI           ──►  lich-5 CI green again
```

The full procedure is in the [Release runbook](Release-Runbook).

## Vocabulary you'll hit immediately

- **x64 / `x64-mingw-ucrt`**: ordinary 64-bit Windows Ruby.
- **aarch64 / `aarch64-mingw-ucrt`**: native Windows-on-ARM Ruby.
- **Candidate / live / rollback / checked-in copy**: four different manifests. See
  [Gem manifest](Gem-Manifest#which-manifest-are-you-talking-about).
- **Floors**: the minimum versions of the gems RubyInstaller itself ships. See [Ruby floors](Ruby-Floors).
- **Genesis**: a platform's first manifest promotion. See [Platforms and ARM64](Platforms-and-ARM64).

The full list is in the [Glossary](Glossary).

## Where to go next

- Players: [Installing Ruby4Lich5](Installing-Ruby4Lich5).
- Developers and administrators: [Architecture](Architecture).
