# Installer versioning and provenance

*`.github/workflows/propose-installer-version.yaml`, `bin/record_installer_contract.rb`.
Verified against `615cf07`; examples from `R4L5-v040.005.008`.*

## Version format: `RRR.GGG.CCC`

Tag: `R4L5-vRRR.GGG.CCC` (e.g. `R4L5-v040.005.008`). Ruby4Lich5 owns installer versions;
lich-5 doesn't.

| Field | Meaning | Bumps when |
|---|---|---|
| `RRR` Ruby | `ruby_abi` from `config/target-ruby.json`, dot removed, padded to 3 (`4.0` → `040`) | The Ruby ABI changes |
| `GGG` Gems | Counter | The live manifest digest **or** its runtime contract digest differs from the baseline's `recovery_manifest_sha256` / `runtime_contract_sha256` |
| `CCC` CI | Counter | The baseline's `ruby_installer_version` ≠ `target-ruby.json`, **or** any installer input (files in the proposer workflow's `paths:` list, minus the workflow itself) changed between the baseline's `installer_source_sha` and the PR head |

**Counters are independent and never reset.** It isn't semver:
- `040.004.006` → `040.004.007`: CI only.
- `040.004.007` → `040.005.008`: Gems and CI.
- `040.005.008` → `040.006.009`: Gems and CI.

**Baseline:** the **highest-numbered published** release tagged `R4L5-vNNN.NNN.NNN` (not a
draft, not a prerelease). That's usually GitHub "Latest", but not always: an administrator
may have marked an older release Latest during a recovery.

**Never reuse a published version.**

## The proposer

`propose-installer-version.yaml` runs only on `pull_request`, so **it can't be dispatched**.
It posts or updates a `<!-- r4l5-version-proposal -->` comment on the PR.

During a release you **re-run** an existing PR run **after promote**:
- Before promote, it compares against the old manifest and misses the Gems bump. The F3
  release shipped as 040.004.007 that way.
- Pick a run whose PR head contains every installer-input change on the main commit you'll
  build.
- Both the original actor and the rerun actor must be administrators, or you get "Version
  proposal skipped".
- "Version proposal unavailable" means a transient API failure or missing provenance. Re-run
  once, then compute by hand using the table above.

**With the coordinator** (`release-installer.yml`), the version is an input fixed before
promote, so the proposer can't run first. Apply the rules by hand from the same baseline.
Gems is always +1, since a coordinator run always promotes a new candidate. Then re-run the
proposer while `approve_latest` waits. If it proposes another version, reject
`r4l5-installer-latest`, delete the draft by id, and build, accept and publish the proposed
version by hand.

```sh
R=elanthia-online/Ruby4Lich5
BASELINE=$(gh api --paginate "repos/$R/releases?per_page=100" \
  --jq '.[] | select(.draft == false and .prerelease == false) | .tag_name' \
  | grep -E '^R4L5-v[0-9]{3}\.[0-9]{3}\.[0-9]{3}$' | sort | tail -1)
gh release download $BASELINE --repo $R -p installer-provenance.json -O - | jq .
```

## `installer-provenance.json`

Attached to every installer release. Example (040.005.008, abridged):

| Key | Example / meaning |
|---|---|
| `installer_version` | `040.005.008` |
| `installer_source_sha` | Ruby4Lich5 commit the installer was built from |
| `installer_run_id` | Build run |
| `installer_sha256` | Digest of `Ruby4Lich5.exe` |
| `ruby_installer_version` | `4.0.9-1` |
| `ruby_exe_digest` | Digest of the baked `ruby.exe` |
| `gem_source` | `accepted-candidate` |
| `gem_candidate_tag`, `gem_bundle_version` | The candidate the gems came from |
| `gem_candidate_manifest_digest`, `accepted_manifest_digest` | Must equal the live manifest at build time |
| `gem_candidate_archive_digest` | The bundle zip's digest |
| `gem_build_run_id`, `gem_source_sha`, `gem_repository` | Factory provenance |
| `runtime_contract_sha256` | Canonical contract digest (`RuntimeGemContract.digest`) |
| `recovery_manifest_sha256` | **Exact bytes of the manifest this installer was built for** |
| `lich5_commit` | The contract's lich-5 commit |

**lich-5 CI** (`check_r4l5_contract.rb`) requires Latest's `recovery_manifest_sha256` and
`runtime_contract_sha256` to match the live manifest. It also requires
`ruby_installer_version` to match the contract's Ruby, and a valid `installer_sha256`.

## `installer-release-receipt.json`

An Actions artifact of the build run (not a release asset). It records:
- `release_id` (publish **by id**);
- `tag`;
- `source_sha`;
- `assets` (name → digest);
- `recovery_manifest_sha256`.

Step 8 of the runbook checks the draft against it before publishing.
