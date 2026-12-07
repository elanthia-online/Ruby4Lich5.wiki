# Architecture

*Verified against `main` at `615cf07`. The design history and rationale (Phases 1-7) live in
[Design decisions](Design-Decisions).*

## The two-repo system

```
                 lich-5 (elanthia-online/lich-5)
   Gemfile + Gemfile.lock ──┐        lib/runtime_gem_contract.rb, dependency_recovery.rb,
   (version authority)      │        accepted_gem_policy.rb, recovery_unit_policy.rb, ...
                            │        (the code that READS the manifest at startup)
               lich5-commit │                          ▲
              (factory input)                          │ byte-exact vendored copies
                            ▼                          │ ("re-pin" and "register")
   ┌───────────────────────── Ruby4Lich5 ──────────────┴───────────────────────────┐
   │                                                                               │
   │  FACTORY                    CANDIDATE              PROMOTION        LIVE      │
   │  resolve lock ─► classify   prerelease with        inspect ─►       manifest  │
   │  ─► build natives (MSYS2)   gems + zip +           recover legs ─►  on tag    │
   │  ─► smoke on clean Ruby ─►  R4L5-gem-manifest  ─►  promote     ─►  R4L5-gem- │
   │  ─► generate manifest        .json                 (+ rollback)     bundle-   │
   │                                                                     <platform>│
   │                                                          │                    │
   │  INSTALLER (x64 only)  ◄── accepted candidate ───────────┘                    │
   │  Ruby4Lich5.exe + installer-provenance.json  ─►  draft ─► acceptance ─► Latest│
   └───────────────────────────────────────────────────────────────────────────────┘
                 │                                            │
                 ▼                                            ▼
   lich-5 CI contract check:                    Every Lich 5.24.0+ on Windows:
   live manifest ↔ lich-5 lock, and             download the live manifest at startup,
   Latest provenance ↔ live manifest            enforce it, repair from its URLs
```

## Components

### 1. Front door / factory
`ruby4-bundled-gems-suite.yml` plus `lib/ruby4lich5/*` and `bin/*`. Given a lich-5 commit:
1. Read its Gemfile/lock through the vendored shared reader.
2. Resolve the full closure.
3. Classify each gem (pure, native pass-through, or native self-contained).
4. Build the natives with MSYS2 on Windows, vendoring their DLLs.
5. Smoke-test on a clean RubyInstaller.
6. Generate the manifest.
7. Validate every unit with pinned lich-5 recovery code.
8. Publish a candidate.

See [Gem factory](Gem-Factory).

### 2. Gems server
There's no separate server and no RubyGems index. Gems are **GitHub Release assets** in this
repo, and the manifest maps each `platform × Ruby ABI` to exact files and digests ([Design decisions](Design-Decisions#phase-1-decisions-resolved)
Phase 1). Consumers read it with plain unauthenticated HTTPS.

### 3. Promotion
`promote-gem-candidate.yml`. It compares a candidate with the live manifest, runs real Lich
recovery code on clean Windows runners, checks every registered Lich client, and only then
uploads the new manifest. If the upload or readback fails, it restores an approved rollback.
See [Promotion and recovery gates](Promotion-and-Recovery-Gates).

### 4. Installer assembly
`build-ruby4lich5-installer.yaml` + `Ruby4Lich5-installer.iss`. It takes the **accepted**
candidate's gems, installs them into a stock RubyInstaller tree, and compiles an Inno Setup
installer that fetches Lich at install time. See [Installer internals](Installer-Internals).

## Design principles (and why)

| Principle | Why |
|---|---|
| **Baked, not built on the user's machine** | The prototype proved on-machine compiles were slow, needed two apps and froze Setup. Binary gems vendor their own DLLs, so no MSYS2 is needed at runtime. |
| **Fat-gem / ABI dispatch design** | The index schema is `gem × platform` with no ABI in names (Nokogiri pattern). A new Ruby ABI becomes a matrix cell, not a redesign. *Today only ABI 4.0 exists, and `'4.0'` is hardcoded in places; see [Recipes](Recipes#new-ruby-minor-abi-40--41).* |
| **lich-5 is the version authority** | Lich can gain a gem requirement without Ruby4Lich5 being involved ("one team, two repos"). The contract makes both sides agree byte for byte. |
| **Lich fetched at install time, latest** | Lich's script-update cycle is fluid. Ruby + gems stay baked and pinned. |
| **Admin-only, manual dispatch** | Automation may fire only on an authorized administrator's own action, never on a lower-privileged or external signal. |
| **Candidate → promote with exact hashes** | The manifest is live policy for every Windows Lich. An administrator approves exact `candidate_sha256` / `live_sha256` / `change_sha256`, and nothing else can be promoted. |
| **Fail closed** | Unknown states (API errors, missing digests, ambiguous releases) are refusals, never assumed-OK. |
| **Byte-exact vendoring** | Ruby4Lich5 runs lich-5's real reader and policy code, vendored and hash-checked, so producer and consumer can't drift. |
| **Windows first, not Windows-only** | Prebuilt Linux/macOS gems are future matrix cells; nothing in the schema forecloses them. Today's [install script](Install-Scripts) compiles them locally. |

## Trust and provenance chain

1. **RubyInstaller** archive: verified against the GitHub release asset digest of
   `oneclick/rubyinstaller2` (`verify-archive-download.ps1`).
2. **Upstream gems**: downloaded from rubygems.org and verified against lich-5's lock
   checksums.
3. **GTK sources**: pinned Ruby-GNOME commit + tarball SHA-256 in `config/target-ruby.json`.
4. **Built gems**: hashed into `gem-build-metadata.json` and the manifest. The candidate
   release's asset digests are re-verified after upload.
5. **Manifest**: promoted only with the approved `candidate_sha256`, then read back through
   the public consumer URL.
6. **Installer**: built only from the candidate whose manifest is live.
   `installer-provenance.json` binds `installer_sha256`, `recovery_manifest_sha256` and
   `runtime_contract_sha256`.
7. **lich-5 CI** re-checks 5 and 6 independently.

## Related repositories

- [`elanthia-online/lich-5`](https://github.com/elanthia-online/lich-5): the consumer and
  version authority.
- `Lich5/lich-5`: a plain synced sandbox used for installer-assembly CI design (not a
  GitHub fork, by design).
- `Lich5/lich5-gtk3-gems`: the prototype gem engine this factory generalized.

## Next

[Gem manifest](Gem-Manifest) → [Runtime contract](Runtime-Contract) → [Gem factory](Gem-Factory).
