# Ruby4Lich5 Wiki

**Ruby4Lich5 (R4L5)** is the installer and gem factory for
[Lich5](https://github.com/elanthia-online/lich-5), the scripting proxy for DragonRealms and
GemStone IV. Windows (x64) is supported today, with prebuilt gems; macOS and Linux have a
one-command [install script](Install-Scripts) that builds the gems locally. More platforms and
architectures are planned. On Windows it builds **`Ruby4Lich5.exe`**: one installer that sets up Ruby 4, GTK3, the
native gems Lich needs (prebuilt, with no compiler required) and the latest Lich5.

It also publishes the **gem manifest**. Every Lich 5.24.0 or later on Windows reads it at
startup to check that its gems are correct, and repairs them if they are not.

> **Download the installer:** [Latest release](https://github.com/elanthia-online/Ruby4Lich5/releases/latest)
> → `Ruby4Lich5.exe`.

---

## Start here

| I am... | Read |
|---|---|
| **A player** installing or fixing Lich on Windows | [Installing Ruby4Lich5](Installing-Ruby4Lich5) · [Lich startup gem check](Lich-Startup-Gem-Check) · [FAQ](FAQ) |
| **A lich-5 developer** changing gems or cutting a Lich release | [Architecture](Architecture) · [Supported Lich clients](Supported-Lich-Clients) · [Recipes](Recipes) |
| **A Ruby4Lich5 administrator** cutting a release | [Release runbook](Release-Runbook) · [Troubleshooting](Troubleshooting) · [Workflows reference](Workflows-Reference) |
| **A contributor** to this repo | [Development and testing](Development-and-Testing) · [Repository map](Repository-Map) · [Glossary](Glossary) · [Design decisions](Design-Decisions) |
| **Curious where this is going** | [Roadmap](Roadmap) |

New to all of it? Read these in order: [Getting started](Getting-Started), then
[Architecture](Architecture), then [Glossary](Glossary).

---

## Current status

*Snapshot: 2026-11-20, `main` at `72381b4`. Check [Releases](https://github.com/elanthia-online/Ruby4Lich5/releases)
and the linked issues for anything newer.*

| Area | Status |
|---|---|
| **Latest installer** | `R4L5-v040.006.009` (2026-12-02): Ruby 4.0.10 (RubyInstaller 4.0.10-1), GTK 4.4.0, x64 |
| **x64 gem manifest** (`x64-mingw-ucrt`) | Live, read by every Lich 5.24.0+ by default |
| **ARM64 gem manifest** (`aarch64-mingw-ucrt`) | Live since 2026-11-19 (genesis); on Ruby 4.0.10 and GTK 4.4.0 since 2026-12-02, released together with x64. **Opt-in only** during the R7 soak. See [Platforms and ARM64](Platforms-and-ARM64) |
| **ARM64 installer** | Not yet. Waits on the bootstrap installer design ([#70](https://github.com/elanthia-online/Ruby4Lich5/issues/70)) |
| **Release automation** | Manual, by administrators. The coordinator waits on [#53](https://github.com/elanthia-online/Ruby4Lich5/issues/53) |
| **Code signing** | Not yet. Preparation for SignPath Foundation is tracked in [#60](https://github.com/elanthia-online/Ruby4Lich5/issues/60) |
| **Unreleased merged work** | #90: installer's Lich download survives GitHub rate limits. Needs an installer-only release |

---

## The one-paragraph explanation

lich-5's `Gemfile.lock` decides **which** gem versions Lich needs. Ruby4Lich5 decides **how**
those gems reach a Windows machine:
1. It builds the native ones on Windows CI runners with MSYS2, bundling their DLLs.
2. It smoke-tests them on a clean Ruby.
3. It publishes them as a **candidate**.
4. It runs every published Lich release's real startup code against that candidate.
5. Only then does it **promote** the candidate's manifest to live.
6. It builds an installer that bakes the same gems in.

Because every running Lich trusts that manifest, nearly every step is pinned by SHA-256 and
gated on an administrator. [Architecture](Architecture) has the full picture.

---

## All pages

**Using it**
- [Getting started](Getting-Started)
- [Installing Ruby4Lich5](Installing-Ruby4Lich5)
- [Install scripts (macOS, Linux, Windows PowerShell)](Install-Scripts)
- [Lich startup gem check](Lich-Startup-Gem-Check)
- [FAQ](FAQ)

**How it works**
- [Architecture](Architecture)
- [Gem manifest](Gem-Manifest)
- [Runtime contract](Runtime-Contract)
- [Ruby floors](Ruby-Floors)
- [Curated gem registry](Curated-Gem-Registry)
- [Gem factory](Gem-Factory)
- [Promotion and recovery gates](Promotion-and-Recovery-Gates)
- [Supported Lich clients](Supported-Lich-Clients)
- [Package policy: minimum and self_build_equivalent](Package-Policy)
- [Gem lifecycle and retirement](Gem-Lifecycle-and-Retirement)
- [Installer internals](Installer-Internals)
- [Installer versioning and provenance](Installer-Versioning-and-Provenance)
- [Platforms and ARM64](Platforms-and-ARM64)

**Operating it**
- [Release runbook](Release-Runbook)
- [Recipes](Recipes)
- [Workflows reference](Workflows-Reference)
- [Troubleshooting](Troubleshooting)
- [Release history](Release-History)

**Contributing**
- [Development and testing](Development-and-Testing)
- [Repository map](Repository-Map)
- [Glossary](Glossary)
- [Design decisions](Design-Decisions)
- [Roadmap](Roadmap)

---

## About this wiki

The wiki explains the system. The documents **in the repository** are authoritative for exact
commands and rules, and they change in reviewed PRs:
- [`docs/RELEASING.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/RELEASING.md)
- [`docs/PLATFORM-GENESIS.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/PLATFORM-GENESIS.md)
- [`docs/PACKAGE-POLICY.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/PACKAGE-POLICY.md)
- [`docs/RUBY-FLOORS.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/RUBY-FLOORS.md)
- [`docs/ACCEPTED-PACKAGE-REUSE.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/ACCEPTED-PACKAGE-REUSE.md)

If the wiki and a repo document disagree, the repo wins. Please fix the wiki.

Pages carry a "verified against" line. Digests, counts and statuses are point-in-time.
