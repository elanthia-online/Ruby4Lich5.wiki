# Release history

*From [GitHub Releases](https://github.com/elanthia-online/Ruby4Lich5/releases), as of
2026-12-07. Run ids and full records for recent releases are on
[#62](https://github.com/elanthia-online/Ruby4Lich5/issues/62) (040.004.007, 040.005.008) and
[#101](https://github.com/elanthia-online/Ruby4Lich5/issues/101) (040.006.009).*

## Installers

| Version | Published | Ruby | Notes |
|---|---|---|---|
| **`R4L5-v040.006.009`** (Latest) | 2026-12-02 | 4.0.10 (RubyInstaller 4.0.10-1) | Ruby 4.0.10 security fixes; Ruby-GNOME 4.3.9 → 4.4.0; lich-5's refreshed `Gemfile.lock` (elanthia-online/lich-5#2521: redis 6.1.1, sequel 5.111.0, ox 2.14.30 and more). x64 candidate `...-46932499204-1`. **Both manifests promoted together** (aarch64 candidate `...-46933408785-1`). Gems + CI bump. |
| `R4L5-v040.005.008` | 2026-11-18 | 4.0.9 (RubyInstaller 4.0.9-1) | M2/#75 producer: `self_build_equivalent` on x64 ox and curses; `minimum` support; seven rebuilt GTK members. Candidate `...-44225191843-1`. Gems + CI bump. |
| `R4L5-v040.004.007` | 2026-11-16 | 4.0.9 | "F3": RubyInstaller **floors** published from lich-5's `REQUIRED_RUBY`. Candidate `...-43766261103-1`. Shipped with only a CI bump because the proposer ran before promote, which is why the runbook now says "propose after promote". |
| `R4L5-v040.004.006` | 2026-11-08 | 4.0.9 | Candidate `...-42439882153-1`. Used for the #60 license audit. |
| `R4L5-v040.003.005` | 2026-10-27 | 4.0.9 | First release on Ruby 4.0.9 |
| `R4L5-v040.002.003` | 2026-07-10 | 4.0.x | |
| `R4L5-v040.001.002` | 2026-07-08 | 4.0.x | First Ruby4Lich5 installer |

## Gem manifests (production tags)

| Tag | Platform | Since | Current digest |
|---|---|---|---|
| `R4L5-gem-bundle-x64-mingw-ucrt` | x64 | 2026-07-10 (tag); manifest updated by each promotion | `sha256:fa13b11f...` (2026-12-02, promote run 46935221405) |
| `R4L5-gem-bundle-aarch64-mingw-ucrt` | ARM64 | **2026-11-19** (genesis, run 44421060957) | `sha256:62cb4bff...` (2026-12-02, promote run 46935611336; genesis was `a19e327b...`) |

## Gem candidates (run-numbered prereleases)

| Candidate | Platform | Date | Promoted as |
|---|---|---|---|
| `R4L5-gem-bundle-aarch64-mingw-ucrt-candidate-46933408785-1` | ARM64 | 2026-12-02 | aarch64 for 040.006.009. **Every live aarch64 GitHub artifact lives here.** |
| `R4L5-gem-bundle-x64-mingw-ucrt-candidate-46932499204-1` | x64 | 2026-12-02 | 040.006.009. Serves GTK, ox, curses, redis, terminal-table, tzinfo, tzinfo-data. |
| `R4L5-gem-bundle-aarch64-mingw-ucrt-candidate-44416075824-1` | ARM64 | 2026-11-18 | aarch64 genesis. Named by the 2026-12-02 aarch64 rollback; keep it while that is restorable. |
| `R4L5-gem-bundle-x64-mingw-ucrt-candidate-44225191843-1` | x64 | 2026-11-18 | 040.005.008. Named by the 2026-12-02 x64 rollback. |
| `R4L5-gem-bundle-x64-mingw-ucrt-candidate-43766261103-1` | x64 | 2026-11-15 | 040.004.007. Served ox and curses until 040.006.009; named by the 2026-12-02 x64 rollback. |
| `R4L5-gem-bundle-x64-mingw-ucrt-candidate-42439882153-1` | x64 | 2026-11-08 | 040.004.006 |

**Never delete a candidate that a live manifest or a restorable rollback still references.**
See [Release runbook § Rules](Release-Runbook#rules-memorize-these).

## Earlier formats (historical)

- **2026-10-27:** per-gem releases `R4L5-<gem>-<version>-x64-mingw-ucrt` (atk, cairo-gobject,
  gdk3, gdk_pixbuf2, gio2, glib2, gobject-introspection, gtk3, pango at 4.3.9; curses 1.7.0,
  ox 2.14.29, sqlite3 2.10.1) and a mutable `R4L5-gem-bundle-x64-mingw-ucrt-candidate` tag. This was
  before run-numbered candidates.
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
| 2026-12-02 | Ruby 4.0.10 (#102), Ruby-GNOME 4.4.0 (#104), lich-5 re-pin and lockfile refresh (#103); 040.006.009 with both manifests promoted together (#101). |
| 2026-12-03 | lich-5 5.25.1 registered as a startup client and soaked on aarch64 (#107). Release runbook updated from the 040.006.009 release (#106). lich-5 consumer re-pinned to `7c8d706` for lich-5#2524's `dependency_recovery.rb` change (#108). |
| 2026-12-05 | README rewritten as a user-facing overview (#110). |
| 2026-12-07 | Token-free release coordinator (#112, closes #53; not yet run live). Ranged gate recovers the real startup sets, `gemcheck.rb` pinned whole at lich-5 `837ff41` (#111, closes #59). `install.sh` and `install.ps1` on GitHub Pages (#97, #98). R7 ARM soak ended on two machines. |
| 2026-12-10 | lich-5#2549 (all-users RubyInstaller repair fix) and #2550 (L2: ARM64 reads its own manifest) merged; re-pin to lich-5 `0c375d6` opened (#114). |

Ruby4Lich5 moved from the `Lich5` org to `elanthia-online`.
