# Release runbook

> **Authoritative version:** [`docs/RELEASING.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/RELEASING.md).
> This page explains the same procedure with context. **Run the commands from the repo
> document**, which is reviewed and updated with the code. Verified against `615cf07`.

Only repository **administrators** can start these workflows. There are two paths:

- The **coordinator** (`release-installer.yml`, token-free since #112) runs an x64 release end
  to end with two environment approvals. It has not run live yet. See
  [Release with the coordinator](#release-with-the-coordinator).
- The **manual** path below. It's the fallback, and the only path for aarch64 promotions,
  installer-only releases and recovery after a failed coordinator run.

Every release so far used the manual path. The model runs are recorded in
[#62](https://github.com/elanthia-online/Ruby4Lich5/issues/62) (040.004.007, 040.005.008) and
[#101](https://github.com/elanthia-online/Ruby4Lich5/issues/101) (040.006.009, both platforms).

## Which path?

| Change | Path |
|---|---|
| x64 manifest changes (gem bump, minimum, rebuild, Ruby bump) | **Full release**: steps 1-10 |
| x64 manifest change, full release, x64 only | **Coordinator**: `gh workflow run release-installer.yml --repo $R --ref main -f lich5-commit=$LICH5 -f installer-version=$VERSION [-f accepted-candidate-tag=$ACCEPTED]`, then steps 9-10 by hand. See [Release with the coordinator](#release-with-the-coordinator). |
| Only installer inputs change (`.iss`, `fetch-lich.ps1`, ...), live manifest unchanged | **[Installer-only release](#installer-only-release)** |
| aarch64 manifest changes | Steps 1, 2 and 4 with `-f platform=aarch64-mingw-ucrt` (in step 1, leave out `accepted-candidate-tag`), then step 9 (step 3 has no aarch64 option). **No installer, no lich-5 CI window.** |
| A change that reaches both platforms (new RubyInstaller, Ruby-GNOME bump, lich-5 lock refresh) | **Full release for x64, plus the aarch64 steps in the same release.** Promote x64 then aarch64 once both have passed inspect. See `RELEASING.md` § Both platforms. |
| First manifest for a new platform | **Genesis**; see [Platforms and ARM64](Platforms-and-ARM64#genesis) |

## Overview

| # | Step | Workflow | Writes? | Record |
|---|---|---|---|---|
| 0 | Before you start | — | — | `LICH5`, `ACCEPTED` |
| 1 | Build candidate | `ruby4-bundled-gems-suite.yml` | candidate prerelease | run id, `CANDIDATE` |
| 2 | Inspect | `promote-gem-candidate.yml` `mode=inspect` | no | 3 hashes, changes |
| 3 | Older-Ruby check | `release-check-older-ruby.yml` | no | run id |
| 4 | **Promote** | `promote-gem-candidate.yml` `mode=promote` | **live manifest** | run id, UTC time |
| 5 | Propose version | re-run `propose-installer-version.yaml` | PR comment | `VERSION` |
| 6 | Installer draft | `build-ruby4lich5-installer.yaml` | draft release | `BUILD_RUN`, receipt |
| 7 | Acceptance | `release-check-installer-acceptance.yml` | no | run id, legs |
| 8 | **Publish** | manual `gh api` | **Latest** | time, readbacks |
| 9 | Sync checked-in manifest | PR | repo | PR |
| 10 | Clear lich-5 CI | re-run lich-5 jobs | — | results |

**lich-5 CI is red from step 4 until step 8 finishes.** Don't start step 4 unless you can
carry the release through publish.

Keep every recorded value in one place, such as a draft of the release-record comment.
**Copy values; never retype or abbreviate SHAs, tags or hashes.**

```sh
R=elanthia-online/Ruby4Lich5
```

Always dispatch with `--ref main`. Every release workflow refuses non-administrator dispatch
and rerun actors, except a child dispatch from an in-progress coordinator run (see
`RELEASING.md` § Coordinator dispatches). Leave `release-request` blank on a manual dispatch. The
factory and installer build don't refuse other branches, but a release must never use one.

---

## Before you start

- **lich-5 commit (`LICH5`).** Normally the vendored pin:
  `git show origin/main:vendor/lich5/contract-source.json | jq -r .commit`. Any commit whose
  reviewed files are identical also works (see [Supported Lich clients](Supported-Lich-Clients#re-pinning-the-contract-source)).
  For a gem bump, use the lich-5 commit with the new lock.
- **`gemcheck.rb` is pinned whole.** Any lich-5 change to `lib/gemcheck.rb`, wording included,
  needs a re-pin before the factory builds against that commit. If `startup_groups` or
  `required_dependencies` changed, check `Ruby4Lich5::StartupGroups.sets_for` and add any new
  `ranged-<groups>` leg to the `recover` matrix. See `RELEASING.md` § Before you start.
  **Today no published lich-5 tag passes the factory:** the pinned `gemcheck.rb` differs from
  v5.25.0's and v5.25.1's. Build from the pinned commit (`837ff41` until #114 merges, then
  `0c375d6` or a later commit with identical reviewed files) until the next lich-5 release.
- **Accepted candidate (`ACCEPTED`)**, optional, for reuse. It must be the candidate whose
  manifest is live now:
  ```sh
  gh release download --repo $R -p installer-provenance.json -O - | jq -r .gem_candidate_tag
  ```
  Confirm the candidate's `R4L5-gem-manifest.json` digest equals the production tag's. Leave
  it blank for a full build after build-code changes.
- **lich-5 releases registered.** Every published lich-5 release that ships
  `lib/accepted_gem_policy.rb`, prereleases included, must be registered on `main` before
  step 2 ([Supported Lich clients](Supported-Lich-Clients#how-to-register-a-new-lich-5-release)).
  **Agree with lich-5 maintainers that nothing is released between steps 2 and 4.**
- **Time.** Steps 4-8 open the lich-5 CI red window.
- **Nobody else is releasing.** Manual writes (a rollback restore, the publish) can't join
  the `gem-manifest-promotion-<platform>` concurrency groups (one per platform; the
  installer build's `draft_release` job and the coordinator's `publish_latest` job use the x64
  one). Agree with the other administrators, then check that nothing is running. This must print nothing:
  ```sh
  for w in promote-gem-candidate.yml build-ruby4lich5-installer.yaml release-installer.yml; do
    for s in requested queued pending waiting in_progress; do
      gh run list --repo $R --workflow $w --status $s --limit 100 \
        --json databaseId,status,displayTitle --jq '.[]' || echo "error: $w $s"
    done
  done
  ```

## Step 1: Build and publish a candidate

```sh
gh workflow run ruby4-bundled-gems-suite.yml --repo $R --ref main \
  -f publish=true -f lich5-commit=$LICH5 -f accepted-candidate-tag=$ACCEPTED
```

- Omit `accepted-candidate-tag` for a full build.
- Leave everything else at its defaults. `version-overrides` is always unpromotable.
- **Record** the run id and the candidate tag
  `R4L5-gem-bundle-x64-mingw-ucrt-candidate-<run id>-<attempt>` (printed as `Candidate:`).
- **Pass:** the run succeeds, and `gh release view $CANDIDATE --repo $R --json isDraft` shows
  `false`.
- **On failure:** nothing in production changed. Fix the cause and **dispatch fresh**.

## Step 2: Inspect

```sh
gh workflow run promote-gem-candidate.yml --repo $R --ref main \
  -f mode=inspect -f candidate-tag=$CANDIDATE
gh run download $INSPECT_RUN --repo $R -n gem-promotion-preparation -D inspect-$INSPECT_RUN
jq '{candidate_tag, candidate_sha256, live_sha256, change_sha256, source_sha}' inspect-$INSPECT_RUN/promotion-plan.json
```

- Record the three hashes, `package_policy_changes`, and the changed packages. The jq query
  in `RELEASING.md` step 2 prints `added`/`removed` lines tagged `native` or `pure`.
- **For x64, any `native` line means step 3 is required.** (Step 3 has no aarch64 option.)
- **Pass:** `inspect` and all five `recover` legs (`current`, `oldest`, `ranged`,
  `ranged-default`, `ranged-default-gtk`) succeed, `live_sha256` equals the current
  live digest, and the changes are exactly what you meant to ship.

## Step 3: Older-RubyInstaller load check

Required if step 2 shows any `native` line (added **or** removed) or if the floors changed.
It's read-only, so run it whenever you're unsure.

The native packages today are:
- the 10 platform gems of `gtk3-runtime` (every member except `red-colors`);
- `curses`, `ffi`, `ox`, `sqlite3`.

```sh
gh workflow run release-check-older-ruby.yml --repo $R --ref main \
  -f candidate-tag=$CANDIDATE -f candidate-sha256=<candidate_sha256>
```

The workflow:
1. installs the baseline RubyInstaller (4.0.0-1, verified by archive SHA-256);
2. runs Lich's real startup gem check against the candidate (manifest reads are pinned to
   `candidate-sha256`);
3. recovers through the detached helper and relaunches.

**Pass:** the summary ends with *"Lich started on Ruby 4.0.0 (openssl ...) with every unit
loaded, manifest <candidate_sha256>"*.

## Step 4: Promote

```sh
gh workflow run promote-gem-candidate.yml --repo $R --ref main \
  -f mode=promote -f candidate-tag=$CANDIDATE \
  -f candidate-sha256=<candidate_sha256> -f live-sha256=<live_sha256> -f change-sha256=<change_sha256>
```

For aarch64, add `-f platform=aarch64-mingw-ucrt`. Set `P` to the platform you promoted, and
point every readback and manual restore at that platform's live release:
`LIVE_TAG="R4L5-gem-bundle-$P"`.

- **Record** `PROMOTE_RUN` and the **UTC dispatch time**.
- **Pass:** the summary says *"Promotion verified through the consumer URL"*. Independently
  confirm that both of these print `candidate_sha256`:
  ```sh
  gh release view "$LIVE_TAG" --repo $R --json assets \
    --jq '.assets[] | select(.name == "R4L5-gem-manifest.json") | .digest'
  curl -fsSL "https://github.com/$R/releases/download/$LIVE_TAG/R4L5-gem-manifest.json" | sha256sum
  ```
- **On failure: NEVER re-run the failed run or any of its jobs.** See
  [Troubleshooting § Promote failures](Troubleshooting#promote-failures).

## Step 5: Propose the installer version (after promote)

Re-run an existing proposer run whose PR head contains every installer-input change on the
main commit you'll build:

```sh
gh run list --repo $R --workflow propose-installer-version.yaml --limit 10 \
  --json databaseId,headBranch,headSha,displayTitle,createdAt
gh run rerun <proposer run id> --repo $R
gh api "repos/$R/issues/<PR>/comments?per_page=100" \
  --jq '.[] | select(.body | contains("r4l5-version-proposal")) | .body'
```

**Record** `VERSION` (`NNN.NNN.NNN`). If the manifest changed, the Gems field must be bumped.
The rules are in [Installer versioning](Installer-Versioning-and-Provenance).

## Step 6: Build the installer draft

```sh
gh workflow run build-ruby4lich5-installer.yaml --repo $R --ref main \
  -f gem-source=accepted-candidate -f gem-candidate-tag=$CANDIDATE -f installer-version=$VERSION
gh run download $BUILD_RUN --repo $R -n installer-release-receipt -D build-$BUILD_RUN
jq . build-$BUILD_RUN/installer-release-receipt.json
```

- **Record** `release_id`, `tag`, `source_sha`, `assets` and `recovery_manifest_sha256`.
- **Pass:** `preflight_version`, `build_installer` and `draft_release` all succeed.
  `recovery_manifest_sha256` = `candidate_sha256` (without the prefix), and `source_sha` is
  the main commit you dispatched.
- Draft conflicts and how to delete a draft **by id** are covered in
  [Troubleshooting § Installer build failures](Troubleshooting#installer-build-failures).

## Step 7: Installer acceptance

```sh
gh workflow run release-check-installer-acceptance.yml --repo $R --ref main \
  -f installer-run-id=$BUILD_RUN -f installer-sha256=<receipt assets["Ruby4Lich5.exe"]> -f lich5-refs=main
```

The `plan` job verifies the build run, the exe hash, provenance agreement and the
`lich5_commit` match. Each leg (`installed`, `pinned`, plus each ref) installs through the
real wizard on a clean runner and starts Lich.

**Pass:** every leg ends with *"Lich <leg> (...) started with no repair on Ruby <version>,
manifest sha256:<recovery_manifest_sha256>"*.

## Step 8: Publish as Latest

1. Take sole ownership again (see [Before you start](#before-you-start)).
2. Check the draft against the receipt. Expect:
   - exactly one release with the tag, and its id is `release_id`;
   - `draft: true`, `prerelease: false`;
   - `target_commitish` = `source_sha`;
   - exactly 4 assets whose digests match the receipt;
   - the live manifest still hashes to `recovery_manifest_sha256`.

   The exact commands are in `RELEASING.md` step 8.
3. Publish **by release id, never by tag**:
   ```sh
   gh api -X PATCH repos/$R/releases/<release_id> -F draft=false -f make_latest=true --jq '{id, draft, tag_name}'
   ```
4. Read back by id and unauthenticated:
   - `/releases/latest` returns your id;
   - both downloads hash to the receipt;
   - the tag resolves to `source_sha`;
   - the live manifest is unchanged.

   The CDN can lag; re-read after a minute.

## Step 9: Sync the checked-in manifest

Open a PR titled `chore(gems): reconcile <platform> manifest with the promoted live manifest`:

```sh
P=x64-mingw-ucrt
F=manifest/R4L5-gem-manifest.json
[ "$P" = x64-mingw-ucrt ] || F="manifest/$P/R4L5-gem-manifest.json"
curl -fsSL -o "$F" "https://github.com/$R/releases/download/R4L5-gem-bundle-$P/R4L5-gem-manifest.json"
sha256sum "$F"        # must equal candidate_sha256
bundle exec rspec     # some specs compare against this file; fix them if needed (#87, #105 did)
```

If both platforms were promoted, one PR can sync both copies (#105). #105 had to fix two
specs that hard-coded the old manifest's contents (`sequel` and `kramdown` as zip units, redis
6.0.0); make such a spec read the value from the manifest.

## Step 10: Clear lich-5 CI

lich-5's "Windows recovery and installer contract" job (required by `ci-gate`) failed for
every run in the step 4 → step 8 window.

1. Re-run main's job and look for *"R4L5 contract accepted: <n> locked Windows packages;
   matching installer predecessor"*.
2. Then find every PR run created between your recorded step 4 and step 8 times whose
   contract job failed, and re-run it. `RELEASING.md` step 10 has a paging query that
   prints `failed <id>` / `unsettled <id>`.
3. Repeat until it prints nothing.

**If the release shipped a lich-5 lockfile change that altered the accepted x64 Windows contract**
(pinned to the lock PR's unmerged head), main's contract job keeps failing until that PR
merges, because main still has the old lock. Re-run the lock PR's contract job (that also
re-runs its `ci-gate`), merge it, and main's run for the merge commit passes. A
development-only lock change needs none of this: the contract check compares the lock's
Windows projection, not the raw lock, so it passes against the current release. The
projection does include the locked versions of RubyInstaller-supplied gems (json, openssl,
zlib, ...), so a lone `json` bump alters it. With no release in flight, a lich-5 PR needs this
procedure exactly when its contract job fails with "does not match this Windows projection" on
a fresh run against current main. A result from before the last release can show that error
for a development-only change, so refresh the run first.

Every **other** lich-5 PR then needs a **new run** on a merge commit that includes the new
lock: a push, "Update branch", or close and reopen. **Re-running an old run doesn't help.** A
re-run keeps its original `GITHUB_SHA`, which for a pull request is the merge commit built
before the lock changed, so the contract job still checks out the old lock. Before closing out,
check each affected open PR's current contract result. The window starts at the **x64** step 4
dispatch.

## After the release

- [ ] Manifest sync PR open and green.
- [ ] lich-5 main reads "R4L5 contract accepted", and the window query prints nothing.
- [ ] A release record posted on the tracking issue: a table of every run id and result,
  what changed, and any follow-ups.
- [ ] Abandoned drafts deleted (by id), throwaway branches deleted.

---

## Installer-only release

Use this when only installer inputs changed and the live manifest stays the same (e.g. #90).
**No promotion, no lich-5 CI window.**

1. **Candidate** = the accepted candidate (its manifest must equal the live one). A
   `target-ruby.json` change is **not** installer-only.
2. **Version:** re-run the proposer run of the PR that made the change, after it merges.
   Expect a CI bump. If nothing is bumped, there's nothing to release.
3. **Steps 6-8** as written. In step 6, `recovery_manifest_sha256` = the live manifest digest.
4. **lich-5 CI:** just confirm main is green.

## Release with the coordinator

`release-installer.yml` releases **x64 only**, with one administrator dispatch. It dispatches
each child workflow with its own run's token, so no secret is stored. Setup, the dispatch
checks and every failure case are in `RELEASING.md` §§1-4.

```sh
gh workflow run release-installer.yml --repo $R --ref main \
  -f lich5-commit=$LICH5 -f installer-version=$VERSION -f accepted-candidate-tag=$ACCEPTED
```

- **Version:** choose it by hand before you dispatch (see
  [Installer versioning](Installer-Versioning-and-Provenance)). Gems is always +1.
- **Don't push to `main`** until the last child is dispatched. Each dispatch refuses a moved
  `main`.

| # | Job | What it does | Before you approve |
|---|---|---|---|
| 1 | `preflight_version` | Refuses a version that's already a tag, draft or release | — |
| 2 | `prepare` | Factory (step 1), then inspect (step 2) | — |
| 3 | `promote_and_build` | Waits for `r4l5-recovery-promotion`, then promote (step 4) and the installer draft (step 6) | Review the plan as in step 2; run step 3 if needed |
| 4 | `approve_latest` | Waits for `r4l5-installer-latest` | Run acceptance (step 7) and re-run the proposer (step 5) |
| 5 | `publish_latest` | Publishes by release id (step 8), holding the x64 lock | — |

Then do steps 9 and 10 by hand. For aarch64, run its steps 1, 2 and 4 by hand around the
coordinator (`RELEASING.md` § Both platforms with the coordinator).

**Never re-run the coordinator or any job in it.** If a run fails, follow `RELEASING.md` §3.

## Rules (memorize these)

- Dispatch only from `main`, with values copied from recorded outputs.
- **Never re-run a failed promote** or any of its jobs.
- **Never re-run the coordinator** or any job in it. Continue by hand or start a fresh
  coordinator run (`RELEASING.md` §3).
- **Never delete `R4L5-gem-bundle-x64-mingw-ucrt.zip`**, or any candidate a live manifest or
  a restorable rollback references. Since 040.006.009 the aarch64 manifest downloads from
  `R4L5-gem-bundle-aarch64-mingw-ucrt-candidate-46933408785-1`, and its genesis candidate
  (`...-44416075824-1`) is still named by that promotion's rollback. Use the URL-listing script in
  `RELEASING.md` → Rules before pruning anything.
- An unpublished draft belongs to its build run. **Never delete a published release.**
- No lich-5 release that ships `accepted_gem_policy.rb` between inspect and promote.
- Run the older-Ruby check for any x64 native change or floor change.
- Run the proposer **after** promote.
- Publish only after acceptance passes and the assets match the receipt, **by `release_id`**.
- Manual writes take no lock. Make sure nobody else is releasing.
- If the REST release listing prints nothing in step 8, check the tag with `gh release list`
  (GraphQL, includes drafts); the REST listing lagged on 2026-12-02.
- `gh run watch` can exit early while the run continues: check `gh run view <id> --json status`.
