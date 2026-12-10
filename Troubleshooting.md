# Troubleshooting

Error messages, what they mean, and what to do. For administrators, the authority is
[`docs/RELEASING.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/RELEASING.md).

**Contents:**
[For players](#for-players) ·
[Factory failures](#factory-failures) ·
[Inspect failures](#inspect-failures) ·
[Promote failures](#promote-failures) ·
[Installer build failures](#installer-build-failures) ·
[Acceptance failures](#acceptance-failures) ·
[Publish failures](#publish-failures) ·
[lich-5 CI failures](#lich-5-ci-failures)

---

## For players

| Symptom | Meaning | Fix |
|---|---|---|
| Setup says "does not support silent installation" | `/SILENT` or `/VERYSILENT` was used | Run Setup interactively |
| Finish page: **"Lich was not installed"** | The Lich download failed (often a GitHub API rate limit on shared/VPN networks) or the copy failed | Ruby is installed fine. Run Setup again later, choosing "Lich Installation Only", or follow the on-screen copy instruction. The Setup log has details. |
| Lich asks to **repair gems** at startup | Installed gems are missing or below the manifest's accepted versions (normal after a Ruby4Lich5 promotion) | Accept the repair. Lich downloads verified gems, runs a helper, and relaunches. |
| Lich 5.25.1 and earlier: *"Required gems X not installed. Exiting."* Lich after 5.25.1 (not yet released): *"The gem repair prompt was not answered within 2 minutes, so nothing was installed."* (or *"The gem repair was declined, …"* / *"Lich could not show the gem repair prompt, …"*), then "Not installed: …" / "Installed, but need a (version) repair: …" and the log path | The startup repair prompt wasn't approved (timed out, declined, or no dialog available) | Start Lich again and accept the repair. Details are in `<Lich folder>\temp\lich5-missing-gems.log` |
| Repair fails with *"GTK runtime could not load after replacement: … Could not find 'rake' (>= 0)"*, and later `gem` commands print *"Error loading RubyGems plugin … gobject-introspection_plugin.rb"* | RubyInstaller was installed **for all users**, so gems go to your per-user folder (`~\.local\share\gem`). Lich's post-repair check doesn't look in Ruby's own folder, where `rake` is, so the repair rolls back and leaves a stray plugin stub (fixed by lich-5#2549, merged 2026-12-10; ships in the next lich-5 release after 5.25.1) | Delete `%USERPROFILE%\.local\share\gem`, reinstall RubyInstaller with **"Install for me only"**, then start Lich again. Or use the Ruby4Lich5 installer or `install.ps1`, which install Ruby into a folder you can write to |
| Repair keeps coming back | Something reverts the gems, or a download is blocked | Report it on lich-5 with the Lich log, your Ruby version (`ruby -v`) and `gem list` |
| *"Your Ruby is missing newer versions of gems that Ruby itself supplies"* / *"RubyInstaller gems below this Lich's floor"* (Lich 5.25.x); *"installed RubyInstaller gem X does not satisfy its inventory floor"* (Lich 5.24.x) / `BELOW FLOOR` | Your Ruby's own gems are older than Lich accepts. Lich can't fix this. | Install the latest Ruby4Lich5 (or reinstall if you're already on it) |
| `CoverageError`: "accepted recovery policy does not cover required gem X; ask the release maintainer to restore supported-client coverage" | Your Lich declares a gem the live manifest doesn't serve | Report it on Ruby4Lich5. The supported-client gate should catch this before release. |
| *"manifest has no target for Ruby 4.0 on aarch64-mingw-ucrt"* | Native ARM Ruby on an older Lich | Update Lich (5.24.x+ has a fallback; 5.25.0 and 5.25.1 can opt in to the ARM manifest, or use the PowerShell install script's `-UseArmManifest`) |
| SmartScreen warns about `Ruby4Lich5.exe` | The installer isn't code-signed yet (#60) | Verify the SHA-256 against `installer-provenance.json` |
| `ruby` not found in a new terminal | `PATH` changed after the terminal opened | Open a new terminal, or use `C:\Ruby4Lich5\current\bin\ruby.exe` |

## Factory failures

A failed factory run never changes production. **Fix the cause, then dispatch fresh.**

| Message | Cause | Fix |
|---|---|---|
| "selected lich-5 reader differs from the reviewed vendored reader" / "... range policy differs ..." / "... recovery differs from reviewed range consumer" / "... archive reader differs from reviewed source" / "... startup checker differs from reviewed gemcheck" | The lich-5 commit changed a reviewed file | [Re-pin](Supported-Lich-Clients#re-pinning-the-contract-source), or use the pinned commit |
| "Reuse requires the currently accepted candidate." | `accepted-candidate-tag` isn't the live candidate | Use the live one, or leave it blank |
| "RubyInstaller version must match target-ruby.json." | `ruby-installer-version` input ≠ config | Leave it blank, or update `target-ruby.json` |
| "GTK version has no reviewed immutable source." | `ruby-gnome-version` isn't in `gtk_sources` | Add the source pin |
| "lich-5 input requires a full commit SHA" / "lich5-commit must be a full commit SHA." | Abbreviated SHA | Use all 40 characters |
| "measured RubyInstaller inventory differs from target-ruby.json" | Runner Ruby ≠ config | Check `target-ruby.json` / platform row |
| Ruby floor errors (`RubyFloorBaseline`) | Baseline Ruby ≠ lich-5 `REQUIRED_RUBY`, or measured below floors | See [Ruby floors](Ruby-Floors) |
| "Accepted predecessor acquisition failed" | No production release (new platform) | Use genesis |
| "ranges require a legacy predecessor" / "lifecycle transitions require the accepted predecessor" | Genesis with lifecycle rules present | Empty `gem-lifecycle.json` first |
| "unknown lifecycle unit(s): ..." | A rule names a unit the predecessor doesn't have | Fix the rule |
| "freeze is reserved for an explicit obsolete GTK transition" | `freeze` used outside `gtk3-runtime` + obsolete | Remove it |
| A gem not in the registry / classification mismatch | Registry is out of date | Update `config/curated-gems.json` |
| Native build failure | Toolchain/MSYS2/patch issue | Re-dispatch with `diagnostic-mkmf-logs=true` and read the retained logs. For a patch: match-count assertion failed, so upstream source moved. |

## Inspect failures

Inspect has no write job, so nothing changed.

| Message | Fix |
|---|---|
| "published policy client is missing from retention: vX.Y.Z" | [Register](Supported-Lich-Clients#how-to-register-a-new-lich-5-release) that release, merge, then inspect again |
| "Range consumer must already have a published release" | The message names the missing prerequisite |
| A recover leg fails | A real recovery problem: read the leg's log and receipt. Don't promote. |
| `gh failed: release not found` | No live manifest; use genesis for a new platform |

## Promote failures

> **Never re-run a failed promote run or any of its jobs.** Read the error and find out what's
> live. Then start again from inspect, or follow the restore procedure below.

| Message | State | Fix |
|---|---|---|
| A failure in `inspect` or `recover` | `promote` didn't run, nothing changed | Dispatch a fresh promote with the same hashes. If its inspect refuses them, go back to inspect. |
| "published clients changed after inspection" | A lich-5 release appeared after inspect. Nothing uploaded. | Register it if needed, inspect again, promote with the new hashes |
| "Live predecessor changed after approval; nothing uploaded." | Someone changed live | Go back to inspect |
| "... approved rollback sha256:... is live and verified ..." | The upload or readback failed; **production holds the approved rollback** | Go back to inspect for fresh hashes |
| "... restoration is unconfirmed ..." / "Concurrent manifest detected; restoration would overwrite unapproved bytes." | **Stop.** Live may hold someone else's bytes. | Manual restore below |

### Manual restore (only for "restoration is unconfirmed")

1. Take sole ownership: agree with the other admins and check that no promote, installer
   build or coordinator run is active.
2. Download the run's `gem-promotion-result`, record `rollback_sha256`, `candidate_sha256`
   and `live_sha256`, and check that `rollback/R4L5-gem-manifest.json` hashes to
   `rollback_sha256`. If it doesn't, stop.
3. Read the live digest (the exact command is in `RELEASING.md` step 4). It prints a digest,
   `absent`, `unknown` or `read failed`.
   - **= rollback:** already restored. Upload nothing; read back through the consumer URL
     until it matches.
   - **= candidate, = old live, or `absent`:** upload the rollback with
     `gh release upload R4L5-gem-bundle-<platform> <rollback file> --clobber`, then read back.
   - **`read failed` / `unknown`:** upload nothing. Read again.
   - **Any other digest:** **stop**. Someone else wrote live. Find out who and why first.
4. Go back to inspect. **Never delete or replace the bundle zip.**

## Installer build failures

| Message | Fix |
|---|---|
| "Installer version already exists; inspect it and choose a new version" / "Installer version belongs to another build" / "Draft ownership is missing or belongs to another build" | A draft belongs to the build run that made it. To rebuild that version, find the draft with `gh api --paginate "repos/$R/releases?per_page=100" --jq '.[] \| select(.tag_name == "R4L5-v<VERSION>") \| {id, draft}'` and delete it **by id**: `gh api -X DELETE repos/$R/releases/<id>`. Only if `draft` is `true`. If it's published, pick a new version. |
| "Accepted recovery changed; inspect and rebuild before release" | The live manifest moved since the build read it | Find out why before continuing |
| Other `build_installer` / `draft_release` failures | — | `gh run rerun $BUILD_RUN --repo $R --failed` is safe (same run id, same draft ownership) |
| "Version proposal skipped" (proposer) | A non-admin original or rerun actor | An admin must re-run |
| "Version proposal unavailable: ..." | API hiccup or missing provenance | Re-run once, then compute by hand ([rules](Installer-Versioning-and-Provenance)) |

## Acceptance failures

Don't publish. The check is read-only; re-run failed legs with `gh run rerun <id> --failed`.

| Message | Meaning |
|---|---|
| Wizard failed or timed out, and the `install.log` tail shows "Lich was not installed: Setup could not download Lich from GitHub (…)" | GitHub API error (e.g. 403 rate limit) in `fetch-lich.ps1`. Re-run the failed legs. |
| "installer showed a message box ..." | The box text is in the error |
| "manifest ... is sha256:..., not the expected ..." / "Lich read manifest ..., not the draft's ..." | Live isn't the manifest the draft was built for. Something was promoted or restored after step 6. Investigate. |
| "startup needed a repair ..." / "Lich did not reach the loaded state" | Baked gems don't satisfy the live manifest. Find the cause, delete the draft by id, and redo steps 6-7 (or step 1 if the candidate is wrong). |

## Publish failures

| Situation | Fix |
|---|---|
| The PATCH returned an error | Read the release **by id** first; it may already be published |
| A readback doesn't match | Hold release communication. Re-read after a minute (CDN lag). |
| Another release became Latest | Treat re-marking as a **new** publish decision: find out why, re-check ownership and the live manifest, then mark by id |
| Live manifest ≠ `recovery_manifest_sha256` after publish | A promote ran during publish. Hold communication and investigate. |

## lich-5 CI failures

| Message (from `check_r4l5_contract.rb`) | Meaning |
|---|---|
| "recovery version mismatch for X: lock requires Y" | lich-5's lock moved ahead of the live manifest. A Ruby4Lich5 release is needed. |
| "served runtime contract does not match this Windows projection; build and promote this candidate first" | `windows_contract_sha256` differs: lock, roots or floors changed |
| "matching installer predecessor is missing or was built for a different accepted manifest/contract" | Latest installer ≠ live manifest: you're inside a release window (steps 4-8), or publish is pending |
| "installer Ruby version does not match ruby_inventory.ruby_version" | Provenance/contract Ruby mismatch |
| "recovery does not cover X" | A lich-5 root has no unit (a gem was added in lich-5 but not yet released here) |
| "RubyInstaller-supplied gems must not be shipped: ..." | A manifest ships a gem RubyInstaller provides |

After a release, re-run main and every PR run in the window ([runbook step 10](Release-Runbook#step-10-clear-lich-5-ci)). If the release shipped a lich-5 lockfile change that altered the accepted x64 Windows contract, other PRs need a new run (push, Update branch, or close and reopen), not a re-run: a re-run still checks out the old lock.
