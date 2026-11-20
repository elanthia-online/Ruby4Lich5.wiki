# Release history

*From [GitHub Releases](https://github.com/elanthia-online/Ruby4Lich5/releases), as of
2026-11-20. Run ids and full records for recent releases are on
[#62](https://github.com/elanthia-online/Ruby4Lich5/issues/62).*

## Installers

| Version | Published | Ruby | Notes |
|---|---|---|---|
| **`R4L5-v040.005.008`** (Latest) | 2026-11-18 | 4.0.9 (RubyInstaller 4.0.9-1) | M2/#75 producer: `self_build_equivalent` on x64 ox and curses; `minimum` support; seven rebuilt GTK members. Candidate `...-44225191843-1`. Gems + CI bump. |
| `R4L5-v040.004.007` | 2026-11-16 | 4.0.9 | "F3": RubyInstaller **floors** published from lich-5's `REQUIRED_RUBY`. Candidate `...-43766261103-1`. Shipped with only a CI bump because the proposer ran before promote, which is why the runbook now says "propose after promote". |
| `R4L5-v040.004.006` | 2026-11-08 | 4.0.9 | Candidate `...-42439882153-1`. Used for the #60 license audit. |
| `R4L5-v040.003.005` | 2026-10-27 | 4.0.9 | First release on Ruby 4.0.9 |
| `R4L5-v040.002.003` | 2026-07-10 | 4.0.x | |
| `R4L5-v040.001.002` | 2026-07-08 | 4.0.x | First Ruby4Lich5 installer |

## Gem manifests (production tags)

| Tag | Platform | Since | Current digest |
|---|---|---|---|
| `R4L5-gem-bundle-x64-mingw-ucrt` | x64 | 2026-07-10 (tag); manifest updated by each promotion | `sha256:29977af2...` |
| `R4L5-gem-bundle-aarch64-mingw-ucrt` | ARM64 | **2026-11-19** (genesis, run 44421060957) | `sha256:a19e327b...` |

## Gem candidates (prereleases, immutable)

| Candidate | Platform | Date | Promoted as |
|---|---|---|---|
| `R4L5-gem-bundle-aarch64-mingw-ucrt-candidate-44416075824-1` | ARM64 | 2026-11-18 | aarch64 genesis. **Every aarch64 artifact lives here.** |
| `R4L5-gem-bundle-x64-mingw-ucrt-candidate-44225191843-1` | x64 | 2026-11-18 | 040.005.008 |
| `R4L5-gem-bundle-x64-mingw-ucrt-candidate-43766261103-1` | x64 | 2026-11-15 | 040.004.007. Still serves ox and curses. |
| `R4L5-gem-bundle-x64-mingw-ucrt-candidate-42439882153-1` | x64 | 2026-11-08 | 040.004.006 |

**Never delete a candidate that a live manifest or a restorable rollback still references.**
See [Release runbook § Rules](Release-Runbook#rules-memorize-these).

## Earlier formats (historical)

- **2026-10-27:** per-gem releases `R4L5-<gem>-<version>-x64-mingw-ucrt` (atk, cairo-gobject,
  curses, gdk3, gdk_pixbuf2, gio2, glib2, gobject-introspection, gtk3, ox, pango at 4.3.9,
  sqlite3 2.10.1) and a mutable `R4L5-gem-bundle-x64-mingw-ucrt-candidate` tag. This was
  before immutable run-numbered candidates.
- **2026-07-08 to 07-10:** the first per-gem releases (GTK 4.3.6, sqlite3 2.9.5, ox 2.14.28,
  ffi 1.17.4, curses 1.6.0, cairo 1.18.5) and the prototype-era
  `Lich5-Ruby4.0-*-windows-ucrt64-beta.0` / `-v001` bundles.

## Repository milestones

| Date | Milestone |
|---|---|
| 2026-07 | Phases 1, 2 and 5 design decisions complete. Factory, gems server and installer flow implemented. |
| 2026-10-31 | Shared Lich runtime contract enforced; client retention and withdrawal history |
| 2026-11-12 | Platform parameterization (R1-R3); registry curated for aarch64 |
| 2026-11-15 | aarch64 build lane (#77); Ruby floor baseline (#76) |
| 2026-11-18 | Genesis path (#80-#82, #85, #86); manual release runbook + release checks (#89); 5.25.0 registered (#93) |
| 2026-11-19 | aarch64 genesis; multi-platform retention docs (#96) |

Ruby4Lich5 moved from the `Lich5` org to `elanthia-online`.
