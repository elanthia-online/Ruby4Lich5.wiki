# Platforms and ARM64

*`config/platforms.json`, [`docs/PLATFORM-GENESIS.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/PLATFORM-GENESIS.md),
planner issue [#62](https://github.com/elanthia-online/Ruby4Lich5/issues/62).
Status as of 2026-12-07.*

## Supported platforms

| | `x64-mingw-ucrt` | `aarch64-mingw-ucrt` |
|---|---|---|
| Who | 64-bit Windows Ruby (almost everyone) | Native Windows-on-ARM Ruby |
| CI runner | `windows-latest` | `windows-11-arm` |
| MSYS2 env | `UCRT64` (gcc, `mingw-w64-ucrt-x86_64-*`) | `CLANGARM64` (clang, `mingw-w64-clang-aarch64-*`) |
| Toolchain | `gcc.exe`, `mingw32-make.exe`, `pkg-config.exe`, `objdump.exe` | `clang.exe`, `mingw32-make.exe`, `pkgconf.exe`, `llvm-objdump.exe` |
| RubyInstaller asset | `rubyinstaller-<ver>-x64.7z` | `rubyinstaller-<ver>-arm.7z` |
| Production tag | `R4L5-gem-bundle-x64-mingw-ucrt` | `R4L5-gem-bundle-aarch64-mingw-ucrt` |
| Manifest | **live**, read by default | **live since 2026-11-19**, opt-in only; promoted with x64 since 040.006.009 |
| Installer | `Ruby4Lich5.exe`, or [`install.ps1`](Install-Scripts) | [`install.ps1`](Install-Scripts) (`-UseArmManifest` opts in to this manifest) |
| Clients checked | all registered (16) | `v5_25_0`, `v5_25_1` (soak) + `ranged` |
| `self_build_equivalent` | ox, curses | ox, curses, sqlite3 |

Every platform-aware workflow takes a `platform` input that must be a row of
`config/platforms.json`. x64 is the default, and its names are byte-identical to the
pre-ARM era.

---

## Why ARM64 needs its own build

- RubyInstaller ships ARM64 builds (`rubyinstaller-4.0.10-1-arm.7z`).
- **rubygems.org has no `aarch64-mingw-ucrt` binaries** for sqlite3, ox, curses, glib2, gtk3
  and friends. Every native unit is built from source on ARM with MSYS2 `clangarm64` and
  vendored DLLs.
- sqlite3 is built (not passed through) on ARM, with a **parity check** against upstream's
  x64 gem.
- Before this work, Lich 5.24.0 on native ARM Ruby failed at startup with
  `manifest has no target for Ruby 4.0 on aarch64-mingw-ucrt`. lich-5#2309 added a stopgap
  that falls back to a plain missing-gem check: no version enforcement, no self-repair.

## Genesis

A platform's **first** manifest has no predecessor to compare against, so the ordinary path
refuses ("Accepted predecessor acquisition failed"). **Genesis** is the explicit,
administrator-gated path for exactly that case.

### Prerequisites
- Every startup client the platform's scope names is registered.
- `config/gem-lifecycle.json` has **no** unit rules or ranges. They need predecessor bytes.
- The `r4l5-recovery-promotion` environment has exactly one required-reviewers rule naming
  administrator **users**.

### Steps (as run for aarch64 on 2026-11-18/19)
1. **Publish:** factory with `platform=aarch64-mingw-ucrt`, `genesis=true`, `publish=true`,
   blank `accepted-candidate-tag`, and `lich5-commit` = the v5.25.0 commit.
   - Run 44416075824 → candidate `R4L5-gem-bundle-aarch64-mingw-ucrt-candidate-44416075824-1`.
2. **Inspect:** `mode=inspect`, `genesis=true`. Only `ranged` recovered (since #111
   `ranged-default` and `ranged-default-gtk` recover too); `current`/`oldest` write skip
   markers. `live_sha256` must be `absent`. Record the x64 digest too.
   - Run 44419667462.
3. **Promote:** `mode=promote`, `genesis=true`, the same hashes, `live-sha256=absent`,
   `genesis-confirm=R4L5-gem-bundle-aarch64-mingw-ucrt`. Approve the deployment.
   **Never re-run any failed job of a genesis dispatch.** Approval is accepted on the first
   attempt only.
   - Run 44421060957 → manifest `sha256:a19e327bf970a96c348f18579684ede81f4a7c67704579662ba899c24e88d865`.
4. **Read back** the release asset digest and the public download. Both must equal
   `candidate_sha256`.
5. **Confirm x64 is untouched**: its digest is unchanged.

Gates include:
- admin + default branch;
- the environment reviewer check;
- the production release, bare tag and drafts all absent (re-checked right before the write);
- a genesis-shaped plan (`genesis: true`, `live_sha256: absent`, no rollback);
- full `self_build_equivalent` eligibility;
- recovery receipts carrying the plan's `change_sha256`;
- a recorded first-attempt approval;
- an exact case-sensitive `genesis-confirm`.

After genesis, the platform uses the ordinary path (`genesis=false`). Until its first
ordinary promotion, every GitHub artifact downloads from the genesis candidate prerelease.
For aarch64 that was 040.006.009 (2026-12-02): it now downloads from
`R4L5-gem-bundle-aarch64-mingw-ucrt-candidate-46933408785-1`, and the genesis candidate stays
while that promotion's rollback can be restored. **Never delete either.**

Failure recovery is detailed in `docs/PLATFORM-GENESIS.md` § Failure recovery. The key
point: `gh release create` isn't atomic, so inspect what exists (release, draft, bare tag)
before retrying.

---

## ARM64 roadmap (#62)

| Item | What | Status |
|---|---|---|
| R1-R3 | Parameterize workflows by platform | done (#63, #64, #66) |
| R4-R5 | ARM runner + aarch64 build lane, GTK DLL closure, clean smoke, sqlite3 parity | done (#72, #77) |
| — | Per-platform client scopes + receipts | done (#80) |
| R6 | Genesis path | done (#80-#82, #85, #86) |
| R6d | Register 5.25.0, aarch64 `soak` | done (#93) |
| — | **Genesis promotion** | **done 2026-11-19** |
| — | Ranged gate recovers the real startup sets (`ranged-default`, `ranged-default-gtk`) | done (#111, closes #59) |
| R7 | Soak with volunteers | **ended 2026-12-07**: two machines (existing install on a Surface Pro 11; fresh install in a Windows 11 ARM VM), both passing once lich-5#2549's fix was in place |
| L2 (lich-5) | Pick the manifest URL by platform (`Gem::Platform.local`) instead of the hardwired x64 URL | **merged** 2026-12-10 (lich-5#2550, with #2549); re-pin #114; ships in the next lich-5 release |
| L3 (lich-5) | ARM contract lane in lich-5 CI | not opened |
| — | Proposer, provenance workflow, pin audit for platform 2 | open |
| R8 | Coordinator runs both lanes | unblocked (#53 closed by #112); waits on the first live x64 coordinator run |
| — | ARM installer | replaced by the bootstrap installer design (#70) |

### Until the next lich-5 release

R7 has ended. Until a lich-5 release with L2 is out, Lich **5.25.0 or 5.25.1** on **native
ARM64** RubyInstaller reads the ARM manifest only if you set:

```
LICH_GEM_MANIFEST_URL=https://github.com/elanthia-online/Ruby4Lich5/releases/download/R4L5-gem-bundle-aarch64-mingw-ucrt/R4L5-gem-manifest.json
```

Then start Lich normally and report problems on #62. Install RubyInstaller **for you only**;
an all-users install fails the post-repair check on 5.25.1 (see
[Troubleshooting](Troubleshooting)). Once the next lich-5 release is out, remove the
variable: that release picks the ARM manifest itself. The release also takes `v5_25_0` and
`v5_25_1` out of `soak`.

R7 ended on 2026-12-07 with two machines, a fresh and an existing install, which the
maintainers judged enough; further machines are handled as ordinary bug reports.

### Rollout warning

Once Lich reads the ARM manifest by default (L2), ARM users move from the lenient fallback to
**full enforcement**. Anyone who hand-installed gems below the accepted floors gets a forced
repair at the next start. The ARM target must be complete and verified for every unit; never
publish a partial target.

---

## Linux and macOS

**Install script:** [`install.sh`](Install-Scripts) installs Ruby (prebuilt with rv on macOS 14+
and on Linux with glibc 2.39+, compiled with rbenv elsewhere), Lich's gems and the latest Lich.
It compiles the native gems on the user's machine from system packages; it uses no Ruby4Lich5
gem artifacts and no manifest, and Lich's startup gem check doesn't enforce a manifest there.

**Prebuilt gems:** not scheduled. The [design stance](Design-Decisions#platform-scope) is
"Windows first, deliberately": Windows first, not Windows-only. The schema is already
`platform × ABI`, so Linux/macOS would be new matrix cells, with their own native vendoring
logic.
