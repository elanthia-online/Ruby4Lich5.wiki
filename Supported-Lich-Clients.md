# Supported Lich clients

*Why and how Ruby4Lich5 "registers" Lich5 versions, and how that differs from "re-pinning".
Code: `lib/ruby4lich5/supported_startup_policy.rb`, `published_startup_releases.rb`,
`recovery_consumers.rb`. Verified at `615cf07` (16 x64 client-mode checks: `current`, `oldest`,
`v5_24_0` to `v5_25_1` and `ranged`, each in `core` and `gtk`).*

## Three kinds of "pin". Don't mix them up.

| Concept | Files | Question it answers | When you touch it |
|---|---|---|---|
| **Re-pin** (contract source) | `vendor/lich5/runtime_gem_contract.rb`, `dependency_recovery-ranged.rb`, `recovery_unit_policy.rb`, `accepted_gem_policy.rb`, `startup_policy_compatibility.rb`, `gemcheck-ranged.rb`, `archive-reader/`, `contract-source.json`, `ranged-source.json`, `spec/fixtures/lich5-contract/current/` | Which lich-5 **code** does the factory build against and trust? | When lich-5 changes a reviewed file |
| **Register** (startup clients) | `config/supported-startup-clients.json` → `startup`, plus `vendor/lich5/supported-startup-clients/<tag>/` | Which **published** Lich releases must keep starting against any new manifest? | **Every lich-5 release that ships `lib/accepted_gem_policy.rb`** (5.24.0+, prereleases included) |
| **Legacy consumers** | `config/recovery-consumers.json` (recovery + `gemcheck` pins), `vendor/lich5/dependency_recovery.rb`, `gemcheck.rb`, `dependency_recovery-v5.19.0.rb`, `gemcheck-v5.19.0.rb`, `config/supported-clients/{current,oldest}.Gemfile`, `legacy` section | Do the old recovery readers (5.23.0 `current`, 5.19.0 `oldest`) still work? | Rarely. Retiring them is a code change today (#70). |

Plus **platform scopes**, which narrow what's checked per platform.

## Why register Lich versions at all?

1. **The manifest is shared.** Every Lich version in the wild reads the *same* live manifest.
2. **Since 5.24.0, Lich enforces it.** If a root its Gemfile declares isn't covered, 5.24.0+
   **hard-stops** (`CoverageError`), even when the gem is installed. Versions below the floor
   trigger a forced repair.
3. **You can't fix old releases.** 5.24.0 through 5.24.2 will run their policy code forever.
4. **So Ruby4Lich5 must prove, before every promotion, that each published release still
   starts against the candidate.** It does that by running each release's **real, vendored
   policy code** (the served-version gate).

**Registration** is how a release joins that set. The **retention check** makes registration
mandatory. It lists every published, non-draft lich-5 release (prereleases included) and
refuses promotion if any release that ships `accepted_gem_policy.rb` is missing:

```
published policy client is missing from retention: v5.25.0 (5.25.0)
```

If a release is published **between inspect and promote**:

```
published clients changed after inspection
```

## What a registration looks like

`config/supported-startup-clients.json`:

```jsonc
{
  "schema": 1,
  "legacy": {
    "current": { "commit": "89fa0fd7...", "gemfile": "config/supported-clients/current.Gemfile",
                 "gemfile_sha256": "...", "lich_version": "5.23.0" },
    "oldest":  { "commit": "e722a4b8...", "...": "...", "lich_version": "5.19.0" }
  },
  "modes": { "core": ["default", "profanity"], "gtk": ["default", "profanity", "gtk"] },
  "startup": {
    "v5_25_0": {
      "commit": "<tag commit>",
      "lich_version": "5.25.0",
      "gemfile": "vendor/lich5/supported-startup-clients/v5.25.0/Gemfile",
      "gemfile_sha256": "...",
      "source_directory": "vendor/lich5/supported-startup-clients/v5.25.0",
      "files": {
        "lib/runtime_gem_contract.rb": "<sha256>",
        "lib/dependency_recovery.rb": "<sha256>",
        "lib/recovery_unit_policy.rb": "<sha256>",
        "lib/accepted_gem_policy.rb": "<sha256>",
        "lib/startup_policy_compatibility.rb": "<sha256>",
        "lib/gemcheck.rb": "<sha256>"
      }
    }
  }
}
```

Each client is checked in each **mode**: `core` (no GTK) and `gtk`.

Registered today: `v5_24_0`, `v5_24_1`, `v5_24_2`, `v5_25_0`, `v5_25_1`, plus the legacy `current`
(5.23.0) and `oldest` (5.19.0).

## How to register a new lich-5 release

Model commits: `53133c1` (5.25.1, #107), `f639c0b` (5.25.0), `7f837b7` (5.24.2), `9f7c1e6` (5.24.0 + 5.24.1).

1. **Do it as soon as the release is published**, before any inspect.
2. Copy **byte-exact** files from the release tag into
   `vendor/lich5/supported-startup-clients/vX.Y.Z/`:
   - `Gemfile`
   - `lib/version.rb`
   - `lib/runtime_gem_contract.rb`
   - `lib/dependency_recovery.rb`
   - `lib/recovery_unit_policy.rb`
   - `lib/accepted_gem_policy.rb`
   - `lib/startup_policy_compatibility.rb`
   - `lib/gemcheck.rb`

   Their git blob IDs must equal the tag's:
   ```sh
   git -C lich-5 ls-tree vX.Y.Z Gemfile lib/version.rb lib/accepted_gem_policy.rb lib/gemcheck.rb ...
   git hash-object vendor/lich5/supported-startup-clients/vX.Y.Z/<file>
   ```
3. Add the `startup.vX_Y_Z` entry with the commit, version, Gemfile path + SHA-256, source
   directory and per-file SHA-256s. Retention (`PublishedStartupReleases::FILES`) compares
   only the Gemfile and the five policy files, not `gemcheck.rb`. The registered entry must
   still pin `gemcheck.rb`, or `SupportedStartupPolicy` refuses it.
4. Decide the **platform scope**. A new client may go into a platform's `soak` list first (as
   `v5_25_0` and `v5_25_1` did on aarch64).
5. Update `spec/ruby4lich5/supported_startup_policy_spec.rb` (client counts and identities).
6. Note that registering changes x64's approval identity (`configuration_sha256`), so **any
   inspect from before the merge is stale**. Inspect again.
7. Coordinate with lich-5 maintainers: no release between inspect and promote.

A candidate built from **exactly** the new release's sources also passes retention, because
its own `ranged` consumer covers it. Registration is still the documented procedure.

## Platform scopes and soak

`config/supported-startup-platform-scopes.json`:

```json
{ "schema": 1, "platforms": { "aarch64-mingw-ucrt": { "legacy": [], "startup": [], "soak": ["v5_25_0", "v5_25_1"], "ranged": true } } }
```

- A platform **without** an entry (x64) checks **every** registered client.
- A new platform has no history, so checking x64's client history there proves nothing.
  aarch64 checks only `v5_25_0` and `v5_25_1` (in **soak**, i.e. probation until the R7 soak
  ends) plus the candidate's own `ranged` consumer.
- `ranged` must be `true`. No client may be in both `startup` and `soak`.
- **Retention isn't scoped.** All registered clients must still exist.
- The platform comes from the **candidate contract**, not the runner, so an x64 candidate
  relabelled as aarch64 is refused.

## Re-pinning the contract source

The factory checks the `lich5-commit` you pass **by file content** against `vendor/lich5/`.
It doesn't check the commit SHA against `contract-source.json`.

| lich-5 change | Re-pin needed? |
|---|---|
| Only `Gemfile.lock`, scripts, other `lib/` files (not `gemcheck.rb`) | **No.** Pass the new commit to the factory. (For a lockfile refresh, re-pinning the fixture's `Gemfile.lock` anyway keeps `contract-source.json` naming what ships, as #103 `8c8ef53` did.) |
| `lib/runtime_gem_contract.rb`, `dependency_recovery.rb`, `recovery_unit_policy.rb`, `accepted_gem_policy.rb`, `startup_policy_compatibility.rb`, `gemcheck.rb` (pinned whole, so a wording change counts), or `lib/archive*.rb` | **Yes.** Otherwise: "selected lich-5 ... differs from the reviewed ..." |

To re-pin (models: `d902476`, "re-pin reviewed Lich consumers to ef9059e"; gemcheck-only:
`27b8049`, lich-5 `837ff41`):
1. Copy the changed files byte-exact into `vendor/lich5/`. `dependency_recovery.rb` goes in
   as `dependency_recovery-ranged.rb` and `gemcheck.rb` as `gemcheck-ranged.rb` (never
   `vendor/lich5/gemcheck.rb`, which is the 5.23.0 legacy pin).
2. Update `vendor/lich5/contract-source.json` (commit, `reader_sha256`) and
   `vendor/lich5/ranged-source.json` (`source_commit` and per-file SHA-256s).
3. Update `spec/fixtures/lich5-contract/current/` (the files, plus `source.json` commit,
   `files` and `blobs`).
4. If `startup_groups` or `required_dependencies` changed, check
   `Ruby4Lich5::StartupGroups.sets_for`, and add any new `ranged-<groups>` name to the
   `recover` matrix in `promote-gem-candidate.yml`.
5. Run the suite. Many specs pair the producer and consumer code.
6. Note that a re-pin changes the approval identity too (`SupportedStartupPolicy` digests
   `ranged-source.json` as `reviewed_source`), so **any inspect from before the merge is
   stale**. Inspect again.

The legacy consumers (`config/recovery-consumers.json`) are released clients, so a re-pin
leaves them alone. #108 (`5f220a4`, lich-5#2524 → `7c8d706`) is the smallest model: only
`dependency_recovery.rb` changed, so `reader_sha256` stayed the same and only the commit,
the ranged sha256 and the fixture (plus its `lib/version.rb`) moved. `27b8049` (→ lich-5
`837ff41`) is the same shape for a `gemcheck.rb`-only change. #114 (→ lich-5 `0c375d6`,
lich-5#2549 and #2550) moves both `dependency_recovery.rb` and `gemcheck.rb`.

Re-pinning and registering are independent. 5.25.0 was **registered** without a re-pin,
because its policy sources were byte-identical to the `ef9059e` pins.
