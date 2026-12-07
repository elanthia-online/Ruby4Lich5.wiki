# Promotion and recovery gates

*`.github/workflows/promote-gem-candidate.yml` ("Inspect or promote a tested gem candidate"),
`lib/ruby4lich5/promotion_plan.rb`, `supported_startup_policy.rb`, `recovery_sequence.rb`,
`recovery_receipts.rb`, `startup_groups.rb`, `startup_set_recovery.rb`,
`gem-manifest-promotion.ps1`. Verified at `615cf07`.*

## Why promotion is the scariest step

Promotion replaces the **live** manifest, which every Windows Lich 5.24.0+ downloads at its
next startup. There's no staged rollout. So promotion:
- is **inspected** first;
- runs **real Lich recovery code** on clean machines;
- checks **every registered Lich client**;
- writes only the **exact bytes** an administrator approved, then reads them back through
  the public URL and **rolls back automatically** if that fails.

## Inputs

| Input | Meaning |
|---|---|
| `release-request` | Set only by the coordinator (`r4l5-release-<run id>-1-<phase>`). Leave it blank on a manual dispatch. It grants nothing to a person. |
| `mode` | `inspect` (read-only) or `promote` (writes). |
| `candidate-tag` | Run-numbered candidate prerelease from a successful factory run (not GitHub-immutable; later steps pin its digest). |
| `candidate-sha256` | Candidate manifest digest from the inspected plan (with the `sha256:` prefix). |
| `live-sha256` | The live predecessor's digest from the plan, or `absent` for genesis. |
| `change-sha256` | Digest of the exact change report the admin approved. |
| `platform` | Default `x64-mingw-ucrt`. |
| `genesis`, `genesis-confirm` | First promotion for a platform. See [Platforms and ARM64](Platforms-and-ARM64#genesis). |

## Jobs

```
inspect ──► recover [current | oldest | ranged | ranged-default | ranged-default-gtk] ──► promote (mode=promote only)
```

### `inspect`
1. **Administrator, default branch only.**
2. Acquire and verify the candidate (`Prepare-GemPromotion`) and the live manifest.
3. Build the **promotion plan** (`bin/prepare_promotion.rb` → `PromotionPlan.build`):
   - `candidate_sha256`, `live_sha256`, `rollback_sha256`;
   - `change_sha256`, binding the whole change report;
   - `changes`: per-unit before/after packages;
   - `package_policy_changes`: changes to `minimum` / `self_build_equivalent`;
   - `source_sha`.
4. **Retention check:** every published lich-5 release that ships `accepted_gem_policy.rb`
   must be registered ([Supported Lich clients](Supported-Lich-Clients)).
5. Record the **supported-startup policy identity** (`SupportedStartupPolicy.identity`) and the
   derived `ranged_startup_sets` and `ruby_inventory_gems` in `gate-context.json`.
6. Upload `gem-promotion-preparation` (contains `promotion-plan.json`) and write the plan to
   the step summary.

### `recover` (matrix, on the platform's Windows runner, clean RubyInstaller)
| Leg | Consumer code | Behavior |
|---|---|---|
| `current` | 5.23.0's `dependency_recovery.rb` (`config/recovery-consumers.json`) | Legacy reader. One native unit per recovery. |
| `oldest` | 5.19.0's `dependency_recovery-v5.19.0.rb` | Oldest supported reader. |
| `ranged` | The candidate's own lich-5 recovery (`dependency_recovery-ranged.rb`) | `single_transaction: true`, `force`, `restart`, `preserve_newer`: the same options as 5.24+ Windows startup. |
| `ranged-default` | The candidate's lich-5 recovery, run as `GemCheck.verify_windows!` for `[default]` (a `--no-gtk`/`--no-gui` start) | Own clean RubyInstaller; one restart; must then start with nothing to repair. |
| `ranged-default-gtk` | Same, for `[default, gtk]` (a plain start) | Same. |

Each leg installs the candidate through that consumer, including the **detached helper and
relaunch**, and writes a **receipt**.

The startup sets are derived from the vendored `gemcheck.rb`'s `startup_groups`
(`Ruby4Lich5::StartupGroups`), and re-derived from the candidate's sealed copy in the leg. Each
receipt records `groups`, `covered_roots` and `supplied_roots` (`recovery_receipts.rb`).

Each `ranged*` leg also runs the **served-version gate** (`SupportedStartupPolicy.verify!`):
every registered client in scope runs its real startup checker against the candidate:
- at the floors;
- at the measured RubyInstaller gems;
- at package minimums, if any are set.

On a platform scope that excludes a consumer (aarch64: `current`, `oldest`), the leg loads
no consumer code and writes a **skip marker**. A skip marker is never a receipt.

`ranged` still recovers the **whole** closure, which is stricter than any real startup. Since
#111 the `ranged-default` and `ranged-default-gtk` legs also recover the exact sets Windows
startup requests. `gemcheck.rb` is pinned whole, so any lich-5 change to it needs a re-pin
(`RELEASING.md` § Before you start).

### `promote` (only `mode=promote`)
1. Repeats `inspect` and all `recover` legs, then **checks the receipts**
   (`bin/check_recovery_receipts.rb`).
2. **Rechecks the published lich-5 clients** ("published clients changed after inspection").
3. Rechecks the candidate release.
4. Requires the live digest to still equal `live-sha256` ("Live predecessor changed after
   approval; nothing uploaded.").
5. **Uploads** the candidate manifest over the live one (`gem-manifest-promotion.ps1`).
   Only the manifest is uploaded; the bundle zip is untouched.
6. **Reads it back through the consumer URL.** If the readback fails, it restores the
   approved rollback and verifies that.
7. Uploads `gem-promotion-result` (plan + rollback bytes; kept 30 days).

The summary must say **"Promotion verified through the consumer URL"**.

## Environments and approvals

| Path | Environment | Approval wait |
|---|---|---|
| Ordinary promote | none | none (confirmed on run 44227967048) |
| Coordinator-dispatched promote | none in the child | the coordinator's `promote_and_build` waits for `r4l5-recovery-promotion`; the child's `authorizeDispatch` requires that recorded approval and inputs equal to `release-request.json` |
| Genesis promote | `r4l5-recovery-promotion` | yes: one required-reviewers rule naming administrator **users** (not a team). The run's recorded approval is checked before the write, first attempt only. |

The coordinator's `promote_and_build` binds `r4l5-recovery-promotion` and `approve_latest` binds
`r4l5-installer-latest`.

## Concurrency

Writers of a platform's manifest share that platform's concurrency group,
`gem-manifest-promotion-<platform>`:
- every promote run joins its own platform's group;
- the installer's `draft_release` job and the coordinator's `publish_latest` job join the x64
  group, `gem-manifest-promotion-x64-mingw-ucrt`.

So an x64 promote and an aarch64 promote run side by side. When a release promotes both,
wait for the x64 promote to finish before dispatching the aarch64 one yourself.

**Manual `gh` writes can't join that group.** That covers a rollback restore and the publish
step. So before a manual write, agree that nobody else is releasing and check that no run of
those workflows is active. See [Release runbook § Before you start](Release-Runbook#before-you-start).

## The cardinal rules

- **Never re-run a failed promote run or any of its jobs.** The ordinary path has no
  run-attempt guard, so a re-run could repeat a write against state that has moved. Read the
  error, find out what's live, and start again from inspect.
- **Promote only with the three hashes from the inspect you reviewed.**
- **No lich-5 release between inspect and promote.**
- **Never delete the production bundle zip, or any candidate referenced by a live manifest or
  a restorable rollback.**

The failure-by-failure procedures (including a manual rollback restore) are in
[Troubleshooting](Troubleshooting#promote-failures) and `docs/RELEASING.md` step 4.
