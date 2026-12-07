# Gem lifecycle and retirement

*Code: `lib/ruby4lich5/lifecycle_policy.rb`, lich-5 `lib/recovery_unit_policy.rb`.
Design and test results: [#70 Part 2](https://github.com/elanthia-online/Ruby4Lich5/issues/70).
Verified at `615cf07`, where **`config/gem-lifecycle.json` is empty**.*

> **Read this before removing any gem from lich-5's Gemfile.** Removing a gem is the hardest
> change in this system. Several of the planned safety guards haven't landed yet.

## Why you can't just delete a unit

Every Lich version in the wild reads the same live manifest:
- **Lich 5.24.0+** hard-stops with `CoverageError` if a root its Gemfile declares has no unit,
  **even when the gem is installed**. Coverage is checked before installed gems
  (`accepted_gem_policy.rb`).
- **5.19-5.23** fail only if the gem is missing.

5.24.0 through 5.24.2 can't be changed after the fact. So a unit must stay served for as long
as any **supported** client declares it. Ruby4Lich5 already refuses a removal that has no
lifecycle rule.

## `config/gem-lifecycle.json`

```jsonc
{
  "schema": 1,
  "units": {
    // explicit, reviewed transitions; reaching a date or floor never withdraws by itself
    "<unit id>": {
      "state": "obsolete",            // or "withdrawn"
      "until_date": "2027-06-01",     // optional (obsolete metadata)
      "floor_lich_version": "5.26.0", // optional (obsolete metadata)
      "roots": [ ... ],               // optional
      "freeze": true                  // ONLY for gtk3-runtime + obsolete
    }
  },
  "ranges": {
    // split a unit by Lich version: produces "<id>-ranged" replacement units with lich_versions
    "<unit id>": { "min_inclusive": "5.25.0.a", "max_exclusive": "..." }
  },
  "range_reader": null
}
```

| Mechanism | Effect |
|---|---|
| **`obsolete`** | The unit's closure is carried over from the predecessor and kept served (moved to the **front** of the unit list) for clients that still declare it. New clients that don't declare it ignore it. |
| **`withdrawn`** | The unit is removed. The decision is recorded in the target's `withdrawals` and carried forward. The startup gate rejects it if any supported client still declares the gem. |
| **ranges** | The legacy closure stays for older Lich. A `<id>-ranged` replacement with `lich_versions` serves newer Lich. Old clients keep a frozen closure. |
| **GTK freeze** | `freeze: true` on an obsolete `gtk3-runtime` repackages the predecessor's GTK closure as an immutable `R4L5-frozen-gtk-*.zip` on the candidate (`frozen-gtk.ps1`), so retained GTK bytes no longer depend on a mutable asset. |

Historical artifacts are never changed or deleted.

## What works and what bites (from #70's executed scenarios)

| Case | Result | Caught before publish? |
|---|---|---|
| Lich drops a gem, R4L5 keeps serving it | New Lich ignores units it doesn't declare. No needless updates for leaf gems. | n/a |
| R4L5 removes a unit a supported Lich still declares | 5.24.0+ hard-stops. | Yes: refused without a lifecycle rule. With `withdrawn`, the startup gate rejects it. |
| `obsolete` a **leaf** gem | Served to old clients, ignored by new ones. **Works.** | Gate passes, correctly. |
| `obsolete` a gem in a **shared closure** (e.g. `tzinfo-data` shares `concurrent-ruby`/`tzinfo`) | **New Lich is forced to install and activate the retired gem**, and later bumps of the shared gems are **silently shadowed**. | **No. Both gates pass today.** |
| `obsolete` a shared member plus a bump | "conflicting accepted package identities" | Startup gate only |
| Ranges on a shared closure | Correct at the boundary. Old clients never get shared bumps. | Ranged units aren't evaluated at `min_inclusive` before publish |
| A closure shrinks | Consumers are fine | — |
| A RubyInstaller-bundled gem's floor rises between patches | Hard error, no repair path | No |

**Why shared-closure `obsolete` misbehaves:**
1. `obsolete` moves the retained unit to the front.
2. Every consumer generation takes the **first** unit containing each root.
3. So shared roots resolve to the obsolete unit, and all its packages become floors.

## The retirement procedure

1. A lich-5 PR drops gem X. Its `windows_contract` job goes **red**.
2. Ruby4Lich5 adds the lifecycle rule, builds from that lich-5 commit, passes the startup
   gate and promotes (plus an installer release on x64).
3. lich-5 CI goes green, and Lich release N ships.
4. Much later, **withdraw** X, once every supported client that declares X is retired.

**Which mechanism:**
- **Leaf gem** (its closure shares nothing with surviving units): `obsolete`.
- **Shared closure:** **ranges, never `obsolete`.** Use a prerelease-inclusive bound
  (`min_inclusive: "5.25.0.a"`) so betas get the new side. Only one range per connected
  component is allowed.
- **Later, if the freeze hurts:** a `retired_for` unit marker. That needs a lich-5 reader
  change, so it's deferred.

## Guards planned before the first retirement (#70)

**Ruby4Lich5:**
- [ ] Reject `obsolete` (except the GTK freeze) when a unit's members intersect a surviving
  unit, pointing to ranges instead.
- [ ] Startup gate: a **predecessor-floor pass** that rejects any needed package whose served
  version didn't change. This catches forced retired installs, shadowed bumps and
  bundled-floor regressions.
- [ ] Startup gate: a synthetic client at each range's `min_inclusive`.
- [ ] Startup gate: reject selected units outside a client's declared-root closure.
- [ ] A package-identity conflict check in `PromotionPlan`.
- [ ] Member-level closure-shrink decisions.
- [ ] Configurable legacy-client retirement (`SupportedStartupPolicy` hard-requires
  `current` + `oldest` today).
- [ ] Bootstrap installer: install only the units `RecoveryUnitPolicy.select` picks for the
  Lich being installed.

**lich-5 (optional):** make a bundled-gem floor failure repairable or log-only, and possibly
downgrade `CoverageError` to a warning when every uncovered root is installed.

**The first expected retirement is the whole GTK3 suite**, on both platforms.

## Interaction with genesis

A platform's genesis refuses while `gem-lifecycle.json` holds any unit rule or range, because
those need predecessor bytes. A third platform's genesis must run **before** lifecycle rules
land, or the file has to become per-platform.
