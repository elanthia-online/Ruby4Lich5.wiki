# Package policy: `minimum` and `self_build_equivalent`

*Authority: [`docs/PACKAGE-POLICY.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/PACKAGE-POLICY.md).
Code: `lib/ruby4lich5/package_policy.rb`. Verified at `72381b4`.*

Every manifest package names the exact `version` a repair installs. Two optional keys can
relax Lich's startup check. **Lich 5.25.0+** reads them. Older Lich ignores them and stays
strict.

```json
{ "name": "ox", "version": "2.14.29", "filename": "R4L5-ox-2.14.29-x64-mingw-ucrt.gem",
  "sha256": "sha256:...", "self_build_equivalent": true }
```

Neither key changes served bytes, so neither alone forces an artifact rebuild
(`ReplacementPlan.retain_artifacts!`). But both change the **manifest bytes**, so they ship
as a promotion. On x64 that means a promotion **plus** an installer release.

---

## `minimum`

**Meaning:** the lowest installed version Lich accepts **without a repair**. Anything from
`minimum` up to `version` starts, and the gap is logged.

**Why:**
- Without it, any version bump forces every user through a repair, and a repair reinstalls
  the whole unit (`force: true`).
- With it, users on a still-acceptable older version aren't disturbed.

**Status:** supported since installer `R4L5-v040.005.008`. **No package sets one yet**, and
sqlite3 stays strict at 2.10.2.

### Rules
- Configured **per platform and ABI** in `config/curated-gems.json`:
  `gems.<name>.targets.<platform>.<abi>.minimum`. x64 and aarch64 can differ.
- It must be a **canonical release version**: `Gem::Version.new(v).to_s == v`, with no
  whitespace, no `2.10.1-1`-style rewrites and no prerelease.
- **Written only if below the served version.** An equal value is omitted, so a manifest
  with no minimums is byte-identical to one from before the key existed. A value above the
  served version stops generation.
- **Refused on a package another unit member pins exactly** (any `=` clause, judged from the
  resolution lock). A lower installed copy could never resolve with that dependent. Today's
  exact pins are redis → redis-client, and the Ruby-GNOME `= 4.4.0` pins.
- Decided once per package name and written on every copy (concurrent-ruby and tzinfo appear
  in several units).
- The **served-version gate** reruns every supported client with every package served at its
  minimum.

### How to set one
1. Add `"minimum": "x.y.z"` as the **last** key of the ABI object. The seed merge-back specs
   compare the file byte for byte.
   ```json
   "ox": { "targets": { "x64-mingw-ucrt": { "4.0": {
     "expected_classification": "native_self_contained", "msys2_packages": ["..."], "minimum": "2.14.20" } } } }
   ```
2. Update the three examples in `spec/ruby4lich5/package_policy_spec.rb` under "on the real
   registry and the live x64 manifest":
   - **"configures no minimum anywhere"**: assert the new exact set.
   - **"flags exactly ox and curses on x64, reproducing the live manifest byte for byte"**:
     assert *checked-in manifest + `minimum` on exactly the new package's copies*. Don't edit
     `manifest/R4L5-gem-manifest.json` ahead of the release.
   - **"writes byte-identical manifest JSON when no package minimum is configured..."**: pass
     `RegistryWithoutMinimums.registry` (`spec/support/registry_without_minimums.rb`).

   An aarch64-only minimum moves only the first example.
3. Ship it as an ordinary promotion of that platform: factory (`publish=true`) → inspect
   (`package_policy_changes` should list only the new minimum) → promote. Then, on x64, an
   installer release.

---

## `self_build_equivalent`

**Meaning:** `true` says Ruby4Lich5 built this package from **unchanged upstream source**. A
user's own same-version build (a `ruby`-platform gem from `gem install`) can stand in for
the R4L5 build instead of being "repaired" to it. Ruby4Lich5 only ever writes `true`. An
absent key means strict.

**Derived automatically. Never hand-set.**

### Eligibility (per platform, from the registry)
- `build_role: repack`;
- `native_self_contained` on that target (so Ruby4Lich5 really builds it);
- no files under `patches/<name>/`;
- never `gtk`-role packages (always normalized and patched).

### Generation (from the lock's real dependency edges)
A package is flagged only if, across every unit holding it:
1. **no other member depends on it**; and
2. **it doesn't depend on a native unit-mate**, directly or transitively. A pure unit-mate
   such as `mini_portile2` is fine.

lich-5 checks only the first direction. The second is Ruby4Lich5's to refuse: a flagged gtk3
over an R4L5-built glib2 would start mixed.

### Validator (structural, no registry)
- The value is `true` or `false`.
- Copies agree.
- The flagged package is **last in `install_order`** in every unit holding it.
- Every unit-mate is a `ruby`-platform package.

### Eligibility check (`PackagePolicy.require_eligible_flags!`)
This runs where new bytes are produced or approved:
- the generator CLI;
- promotion (`PromotionPlan.build`);
- genesis (`build_genesis`).

Every `true` must be eligible **today**, unless the accepted live manifest already carried
the flag on the **same package**: same platform/ABI, name, version and `sha256`. A rebuilt
artifact never inherits a flag.

### Today's set
| Platform | Flagged |
|---|---|
| x64 | `ox`, `curses` (since `R4L5-v040.005.008`). sqlite3 is upstream's binary there. |
| aarch64 | `ox`, `curses`, `sqlite3` (built there; its only unit-mate is pure `mini_portile2`) |

### Historical flags and transitions
A flag describes the bytes it was accepted with. If a package later gets a patch, a
reclassification (e.g. aarch64 sqlite3 becoming pass-through) or a `build_role` change:
- accepted documents (live, rollback, a replacement's predecessor, the installer's accepted
  manifest) are checked structurally only, so they **stay valid**;
- the next candidate is simply generated **unflagged**, and `package_policy_changes` shows the
  flag going away;
- retained verbatim closures keep their flag;
- a **rebuilt** artifact still carrying the flag is refused.

**Known limitation:** copies must agree by (name, version) across all units in a target,
including a legacy closure and its `-ranged` replacement. Ranges are empty today.
