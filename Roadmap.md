# Roadmap

*Built from the open issues as of **2026-12-07**. The issues are the source of truth. This
page summarizes them.*

| Issue | Theme | State |
|---|---|---|
| [#62](https://github.com/elanthia-online/Ruby4Lich5/issues/62) | **ARM64 (`aarch64-mingw-ucrt`) support**: the planner issue | Genesis done; **R7 soak running** (1 volunteer report; stopping rule undecided) |
| [#70](https://github.com/elanthia-online/Ruby4Lich5/issues/70) | **Bootstrap installer** + safe gem retirement | Design decided (2026-11-13); not started. Form to be re-decided given #97/#98 |
| [#60](https://github.com/elanthia-online/Ruby4Lich5/issues/60) | **Code signing** via SignPath Foundation | Preparation; not applied yet |
| [#53](https://github.com/elanthia-online/Ruby4Lich5/issues/53) | Token-free release coordinator | Done (#112); not yet run live |
| [#59](https://github.com/elanthia-online/Ruby4Lich5/issues/59) | Realistic startup sets in the ranged recovery gate | Done (#111) |

---

## 1. ARM64 / Windows on ARM (#62)

**Goal:** make `aarch64-mingw-ucrt` a real target with enforcement and self-repair. It
replaces lich-5#2309's lenient fallback.

**Done:**
- workflows parameterized by platform (R1-R3);
- ARM runner, build lane, GTK DLL closure, clean smoke and sqlite3 parity (R4-R5);
- per-platform client scopes and receipts;
- the genesis path (R6);
- 5.25.0 registered and put in `soak` (R6d), and 5.25.1 with it on 2026-12-03 (#107);
- **genesis promoted the first ARM manifest on 2026-11-19;**
- the first ordinary ARM promotion shipped with x64 in 040.006.009 (2026-12-02): Ruby 4.0.10,
  GTK 4.4.0.

**Next:**
1. **R7 soak: ended 2026-12-07** on two machines (an existing install on a Surface Pro 11, and
   a fresh install in a Windows 11 ARM VM). The fresh install found an all-users
   RubyInstaller bug, fixed by lich-5#2549.
2. **L2 (lich-5): merged** as lich-5#2550 on 2026-12-10, together with #2549 (lich-5 `0c375d6`).
   The Ruby4Lich5 re-pin to `0c375d6` is #114.
3. **Release:** merge #114, cut the Ruby4Lich5 release, then the lich-5 release containing
   both. Register that release as an aarch64 `startup` client, and take `v5_25_0` and
   `v5_25_1` out of `soak`. Volunteers then drop `LICH_GEM_MANIFEST_URL`.
4. **L3 (lich-5):** an ARM contract lane in lich-5 CI.
5. Make the proposer, provenance workflow and pin audit aware of platform 2.
6. **ARM installer:** folded into #70.
7. **R8:** the coordinator runs both lanes. Unblocked by #112; it waits on the first live x64
   coordinator run.

**Next lich-5 release:** it ships lich-5#2545 (`gemcheck.rb`), #2549 and #2550
(`dependency_recovery.rb`, `gemcheck.rb`). #114 re-pins all of these at `0c375d6`. Register
the release before the next promotion. Until then no published lich-5 tag passes the
factory, because the pinned `gemcheck.rb` differs from v5.25.0's and v5.25.1's. Build from
the pinned commit: `837ff41` until #114 merges, then `0c375d6` or any later commit whose
reviewed files are identical (current `main` is).

**Risk:** when L2 ships, ARM users jump from no enforcement to full enforcement.
Hand-installed gems below the floors trigger a forced repair.

Details: [Platforms and ARM64](Platforms-and-ARM64).

---

## 2. Bootstrap installer (#70)

**Problem:**
- The baked installer is x64-only and must be rebuilt after **every** x64 promotion, because
  lich-5 CI binds Latest to the live manifest.
- Shipping two Ruby trees in one installer (the old R9/R10 plan) was heavy.

**Proposal:** a small bootstrap installer.
1. A 32-bit Inno engine, which runs on x64, Win11 ARM and Win10 ARM via x86 emulation.
   `IsArm64` picks the platform recipe.
2. Fetch a per-platform **install recipe** and verify it, and the manifest it's bound to, by
   digest.
3. Download and verify the RubyInstaller archive, every gem artifact (bundle zips + the
   rubygems.org files from `delivery-map.json`), and Lich.
4. Stage under `{app}\<ruby-version>.staging`, install with the factory's ordered loop, and
   smoke.
5. Swap in only on success: re-point `current`, update `PATH` and associations. The previous
   runtime stays untouched on failure.

**Decisions** (answered on #70, 2026-11-13; all recommendations accepted, D2 with a fallback
to the validated release and D3 with a 7zr.exe fallback):

| # | Decision | Recommended | Alternative |
|---|---|---|---|
| D1 | Recipe format/location | Separate per-platform `R4L5-install-recipe.json` on the accepted tag, written atomically with the manifest by promotion | A target-level sibling key in the manifest |
| D2 | Lich version | Latest Lich within a range promotion validated; Setup refuses outside it | Pin an exact Lich in the recipe |
| D3 | RubyInstaller form | `.7z` (no ARP entry, no Start menu icon, no `icacls` reset; the `.exe` has an x64 engine that won't run on Win10 ARM) | RubyInstaller `.exe` |
| D4 | How gems install | Replay the factory install loop from published assets (no lich-5 change) | A new lich-5 "provision" mode (~30-80 lines) |
| D5 | Artifact URLs | Promotion requires every served URL to be immutable (candidate tag or rubygems.org). 4 of 15 x64 units (ascii_charts, concurrent-ruby, os, webrick) still use the mutable production zip; aarch64 has none. | — |
| D6 | Provenance check | lich-5 validates **recipe ↔ live manifest** and **installer supports recipe schema**, so promotions stop forcing installer rebuilds. Old provenance fields are kept during the transition. | Keep today's coupling |
| D7 | Upgrades | Replace emulated-x64 trees on ARM hardware. Add `[UninstallDelete]` for runtime-created trees. Keep refusing silent installs. | — |

**Before starting the Inno bootstrap,** decide whether `install.ps1` (#97/#98) replaces it, in
whole or in part.

**Gem retirement guards come first.** See [Gem lifecycle](Gem-Lifecycle-and-Retirement#guards-planned-before-the-first-retirement-70).
The first expected retirement is the **whole GTK3 suite**, so the guards must hold on both
platforms.

Also: the #90 rate-limit handling (bounded retries, github.com fallback, no blocking dialogs,
separate integrity vs network errors) should carry over, since a bootstrap fetches much more
at install time.

---

## 3. Code signing (#60)

**Goal:** Authenticode-sign `Ruby4Lich5.exe` through the free **SignPath Foundation** OSS
program.

**How it would work:**
- SignPath keeps the key in its HSM. No `.pfx` and no key in GitHub.
- CI uploads the unsigned exe as an artifact, SignPath verifies it came from a GitHub-hosted
  run of this repo, an approver approves, and the signed exe comes back.
- **Publisher shown by Windows: "SignPath Foundation"**, not Elanthia Online.
- **Only the outer installer is signed.** Bundled Ruby, GTK, MSYS2 and gem binaries stay
  unsigned upstream builds, as the program requires.
- The certificate can be revoked if the terms are broken.

**Status:** not applied yet. Done so far: a **license audit** of the shipped contents. It
found nothing proprietary and nothing commercially dual-licensed. ascii_charts declares no
license but upstream is MIT. A handful of permissive libraries use free licenses that aren't
OSI-listed by name.

**Phase 1: fix before applying**
- [ ] Require **2FA org-wide** on `elanthia-online`. It's off today, and members without 2FA
  are removed when it's enabled, so announce it first.
- [ ] A **"Code signing policy"** page. It must contain:
  - the attribution text;
  - team roles (committers/reviewers, approvers);
  - a privacy statement naming the two user-initiated downloads (Lich from GitHub, MSYS2 via
    DevKit);
  - "only the outer installer is signed";
  - verification instructions.

  Link it from the README and every release body.
- [ ] A **user-facing description** of the installer.
- [ ] **`.iss` disclosure:** make the `PATH` change and `.rb`/`.rbw` associations visible
  tasks, checked by default. Today they happen silently, and the welcome/ready pages are
  disabled.
- [ ] **`.iss` VersionInfo** metadata (product name/version, company, copyright). It must
  match the SignPath artifact configuration.
- [ ] A **third-party notices** file (GPL/LGPL DLLs) + ascii_charts' MIT text.
- [x] License audit.

**Weakest point:** reputation. The repo is new, with few downloads. The application should
lean on lich-5's history (since 2005, BSD-3, 45 forks, community links).

**Phase 2:** apply at signpath.org/apply.

**Phase 3:** SignPath setup:
- MFA;
- the GitHub trusted build system;
- a project + `.signpath/artifact-configuration.xml`;
- signing policies: `test-signing`, and `release-signing` with manual approval, `main` only,
  GitHub-hosted runners, no reruns;
- a CI submitter user;
- a `signing` environment + secrets.

**Phase 4:** CI:
- a `sign` input on `build-ruby4lich5-installer.yaml`;
- upload the unsigned exe, run `signpath/github-action-submit-signing-request`, and verify
  the signature (`Get-AuthenticodeSignature`, subject "SignPath Foundation");
- a longer timeout for the human approval.

---

## 4. Release coordinator (#53)

**Done (#112, 2026-12-07; #53 closed).**
- The coordinator dispatches its children with its own run token (`actions: write` on
  `prepare` and `promote_and_build`). No secrets.
- Children accept such a dispatch through `InstallerRelease#authorizeDispatch` only when it
  names an in-progress, admin-started, first-attempt coordinator run on `main`.
- Promote also needs that run's `r4l5-recovery-promotion` approval. Promote and installer
  inputs are bound to `release-request.json`, and factory inputs to a `factory-request`
  artifact.
- The coordinator's `publish_latest` holds the x64 lock. Manual writes still don't.
- The runbook sections are in `RELEASING.md` §§1-4.

**Declined earlier:** storing an admin PAT (any branch could read it).

It has not run live yet. That first run is also R8's prerequisite.

---

## 5. Ranged gate realism (#59)

**Done (#111, 2026-12-07; #59 closed).** The `recover` matrix adds `ranged-default` and
`ranged-default-gtk`, derived from the vendored `gemcheck.rb` (`StartupGroups`). Receipts
record groups and covered/supplied roots. `gemcheck.rb` is now pinned whole (re-pin on any
lich-5 change).

Not done: the same for `current`/`oldest`.

---

## 6. Longer term

- **Ruby 4.1 / multiple ABIs.** The schema allows it, but the code hardcodes `'4.0'`. See
  [Recipes](Recipes#new-ruby-minor-abi-40--41).
- **Linux / macOS** prebuilt binary gems, after Windows is solid. (The install scripts exist:
  see [Install scripts](Install-Scripts).)
- **Smoke on a dedicated clean job** ([Design decisions](Design-Decisions#phase-5-decisions-resolved) Phase 5).
- **A fail-loud check for unexpected DLLs**, built on the curated benign-DLL list.
- **A CI license check** that fails on a new or unknown license.
