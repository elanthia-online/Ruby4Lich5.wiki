# Gem manifest

*Verified against the live x64 manifest (`sha256:fa13b11f...`, 040.006.009) and `main` at `615cf07`.
Producer code: `lib/ruby4lich5/gem_manifest_generator.rb`, `gem_manifest_validator.rb`.
Consumer spec: lich-5 `docs/dependency-recovery/windows-r4l5-gem-manifest.md`.*

## What it is

`R4L5-gem-manifest.json` is an **allow-list**, not a dependency resolver. For one Ruby ABI
on one platform, it lists every gem package Lich accepts, how to download it, its exact
digest, and the order to install it in.

## Where it lives

| Platform | Live URL |
|---|---|
| `x64-mingw-ucrt` | `https://github.com/elanthia-online/Ruby4Lich5/releases/download/R4L5-gem-bundle-x64-mingw-ucrt/R4L5-gem-manifest.json` |
| `aarch64-mingw-ucrt` | `https://github.com/elanthia-online/Ruby4Lich5/releases/download/R4L5-gem-bundle-aarch64-mingw-ucrt/R4L5-gem-manifest.json` |

There is **one manifest per platform**, each on its own production tag (decided in #62).
Each manifest has exactly one target today.

## Shape

Illustrative (versions and URLs are examples, not the live values):

```jsonc
{
  "schema": 1,
  "targets": [
    {
      "platform": "x64-mingw-ucrt",
      "ruby_abi": "4.0",
      "contract": { /* see Runtime contract */ },
      "units": [
        {
          "id": "ox",
          "members": ["ox"],
          "artifact": {
            "url": "https://github.com/elanthia-online/Ruby4Lich5/releases/download/R4L5-gem-bundle-x64-mingw-ucrt-candidate-43766261103-1/R4L5-ox-2.14.29-x64-mingw-ucrt.gem",
            "filename": "R4L5-ox-2.14.29-x64-mingw-ucrt.gem",
            "sha256": "sha256:d5139c94...",
            "archive": "gem"
          },
          "packages": [
            { "name": "ox", "version": "2.14.29",
              "filename": "R4L5-ox-2.14.29-x64-mingw-ucrt.gem",
              "sha256": "sha256:d5139c94...",
              "self_build_equivalent": true }
          ],
          "install_order": ["ox"]
        }
        // ... more units
      ]
    }
  ]
}
```

### Fields

| Field | Meaning |
|---|---|
| `targets[].platform`, `ruby_abi` | Lich picks the target matching its running Ruby exactly. |
| `targets[].contract` | The [runtime contract](Runtime-Contract): what the manifest was built from. |
| `units[]` | A **unit** is what a repair installs as one piece. |
| `unit.id` | Stable name; lifecycle rules and ranges refer to it. Ranged replacements get `<id>-ranged`. |
| `unit.members` | Root gems this unit provides. Lich uses the **first** unit listing a root. |
| `unit.artifact` | One download per unit. `archive` is `gem` (a single `.gem`) or `zip` (a bundle of several gems). |
| `unit.packages[]` | Every gem inside, with exact `version`, `filename` and `sha256`. Optional `minimum` and `self_build_equivalent`; see [Package policy](Package-Policy). |
| `unit.install_order` | Dependencies first. |
| `unit.lich_versions` | *(Ranged units only.)* `min_inclusive` / `max_exclusive` Lich versions this unit applies to. Ranged units also carry `legacy_unit`, the id of the closure they replace. |
| `unit.lifecycle` | *(Obsolete units only.)* `state: obsolete`, optional `until_date` / `floor_lich_version`. |
| `target.range_reader`, `target.withdrawals`, `target.withdrawn_members`, `target.withdrawal_members` | Lifecycle bookkeeping; withdrawal decisions are carried forward from the predecessor. See [Gem lifecycle](Gem-Lifecycle-and-Retirement). |

## Today's x64 units (15)

| Unit | Packages (install order) | Artifact |
|---|---|---|
| `gtk3-runtime` | glib2, atk, red-colors, cairo, cairo-gobject, gobject-introspection, gio2, gdk_pixbuf2, pango, gdk3, gtk3 | bundle `.zip` on candidate `...-46932499204-1` |
| `redis` | connection_pool, redis-client, redis | bundle `.zip` on candidate `...-46932499204-1` |
| `terminal-table` | unicode-emoji, unicode-display_width, terminal-table | bundle `.zip` on candidate `...-46932499204-1` |
| `tzinfo` | concurrent-ruby, tzinfo | bundle `.zip` on candidate `...-46932499204-1` |
| `tzinfo-data` | concurrent-ruby, tzinfo, tzinfo-data | bundle `.zip` on candidate `...-46932499204-1` |
| `curses`, `ox` | one each (R4L5-built native `.gem`) | `.gem` on candidate `...-46932499204-1` |
| `ffi`, `sqlite3` | one each | **rubygems.org** `.gem` (upstream already ships `x64-mingw-ucrt` binaries) |
| `kramdown`, `sequel` | one each (pure) | **rubygems.org** `.gem` (since 040.006.009; before that, the production-tag zip) |
| `ascii_charts`, `concurrent-ruby`, `os`, `webrick` | one each (pure) | **production-tag** bundle `R4L5-gem-bundle-x64-mingw-ucrt.zip` |

Notice that `concurrent-ruby` appears in three units. Shared closures matter a lot for
[retirement](Gem-Lifecycle-and-Retirement).

Where the 15 artifacts live (040.006.009): 7 on the run-numbered candidate prerelease, 4 on
rubygems.org, and **4 on the production tag's `R4L5-gem-bundle-x64-mingw-ucrt.zip`**. That zip is mutable
in principle, so **never delete or replace it**. [#70](https://github.com/elanthia-online/Ruby4Lich5/issues/70)
(D5) proposes requiring immutable URLs.

The aarch64 manifest also has 15 units and 30 distinct gems. Since 040.006.009 its 8 GitHub
artifacts come from candidate `...-46933408785-1` (before that, its genesis candidate) and 7
from rubygems.org, and sqlite3 is built from source there.

## Which manifest are you talking about?

There are several copies, and confusing them causes most mistakes:

| Name | Where | Written by | Notes |
|---|---|---|---|
| **Live** | asset on `R4L5-gem-bundle-<platform>` | `promote-gem-candidate.yml` only (or a documented manual rollback restore) | What every Lich reads. |
| **Candidate** | asset on `R4L5-gem-bundle-<platform>-candidate-<run>-<attempt>` (prerelease) | factory with `publish=true` | Not live until promoted. |
| **Accepted candidate** | the candidate whose manifest is live | — | Needed for reuse (`accepted-candidate-tag`) and for installer builds. |
| **Rollback** | `gem-promotion-result` artifact of a promote run | promote | What promote restores on failure. Expires after 30 days. The lifecycle policy may rewrite it, so it can differ from the old live bytes (`rollback_sha256`). |
| **Checked-in copy** | `manifest/R4L5-gem-manifest.json` (x64), `manifest/aarch64-mingw-ucrt/R4L5-gem-manifest.json` | the post-release sync PR | A byte-for-byte mirror for specs and review. **Lags** until that PR merges. Never treat it as live. |

Related: **`installer-provenance.json`** on each installer release names the manifest the
installer was built for (`recovery_manifest_sha256`). See
[Installer versioning and provenance](Installer-Versioning-and-Provenance).

## Rules the validator enforces (selection)

- HTTPS URLs, `sha256:<64 lowercase hex>` digests.
- Package `version` in canonical RubyGems spelling.
- Copies of one package at one version agree on `minimum` and `self_build_equivalent`.
- `self_build_equivalent` packages are last in `install_order`, and their unit-mates are all
  `ruby`-platform packages.
- No RubyInstaller-supplied gem is shipped (those are covered by [floors](Ruby-Floors)).

## Reading the live manifest

```sh
R=elanthia-online/Ruby4Lich5
M=https://github.com/$R/releases/download/R4L5-gem-bundle-x64-mingw-ucrt/R4L5-gem-manifest.json
curl -fsSL $M | sha256sum                               # live digest
curl -fsSL $M | jq '.targets[].units[].id'              # unit ids
curl -fsSL $M | jq '.targets[].contract | {lich5_commit, lich_version, ruby_installer_version}'
gh release view R4L5-gem-bundle-x64-mingw-ucrt --repo $R --json assets \
  --jq '.assets[] | select(.name=="R4L5-gem-manifest.json") | .digest'
```

The API digest and the CDN download can briefly disagree after a write. Re-read after a minute.
