# Curated gem registry

*`config/curated-gems.json`, validated by `lib/ruby4lich5/curated_gem_registry.rb` (exposed to
the rest of the code as `KnownNativeGems`). Verified at `615cf07`.*

## What it is

The registry is the reviewed list of every gem Ruby4Lich5 is allowed to handle, and how to
handle it on each platform and Ruby ABI. **Versions are not in it.** They come from lich-5's
lock (and `target-ruby.json` for GTK). The registry says *what kind of gem this is and how to
build it*.

A gem that shows up in a resolved closure but isn't in the registry fails the build loudly.

## Schema (v2)

```jsonc
{
  "schema": 2,
  "gems": {
    "ox": {
      "approval": "approved",          // the only allowed value
      "bundle_default": true,          // a runtime ROOT (must match lich-5's Gemfile roots, + gtk3)
      "build_role": "repack",          // gtk | repack | tooling | none
      "smoke_requires": ["ox"],        // require paths the smoke test loads
      "targets": {
        "x64-mingw-ucrt": {
          "4.0": {
            "expected_classification": "native_self_contained",
            "msys2_packages": ["mingw-w64-ucrt-x86_64-..."],  // self-contained only
            "minimum": "2.14.20"        // optional, must be the LAST key (see Package policy)
          }
        },
        "aarch64-mingw-ucrt": { "4.0": { ... } }
      }
    },
    "glib2": { ..., "build_role": "gtk", "build_order": 0 }   // build_order: gtk role only
  }
}
```

| Key | Rules |
|---|---|
| `approval` | Must be `"approved"`. |
| `bundle_default` | Boolean. The set of `true` entries must equal lich-5's runtime roots + `gtk3`, or `RuntimeContract` refuses. |
| `build_role` | `gtk` (Ruby-GNOME suite: patched, normalized, built and rebuilt as one unit), `repack` (compile unchanged upstream source with `gem install`, then repack), `tooling` (build-time only, never shipped), `none`. |
| `build_order` | Integer ≥ 0, `gtk` role only. Sets the order within the GTK build. |
| `smoke_requires` | Optional. If present, a non-empty array of require paths (no `..`). |
| `targets.<platform>.<abi>.expected_classification` | `pure`, `native_pass_through` or `native_self_contained`. The factory **observes** the real classification and fails if it disagrees. |
| `msys2_packages` | Self-contained only. MSYS2 packages to install for the build (and whose DLLs get vendored). |
| `minimum` | Optional. See [Package policy](Package-Policy). |

## Classifications

| Classification | Meaning | Examples |
|---|---|---|
| `pure` | No native extension. Shipped as-is. | kramdown, sequel, tzinfo |
| `native_pass_through` | Upstream already publishes a binary for this exact platform + ABI. Ruby4Lich5 serves upstream's file from rubygems.org. | ffi (both platforms), sqlite3 (x64) |
| `native_self_contained` | Ruby4Lich5 compiles it with MSYS2 and vendors its DLLs into the gem. | GTK stack, ox, curses, sqlite3 (aarch64) |
| *needs system library* | Can't be made self-contained. **Rejected loudly**, never shipped. | — |

There's **no version-hunting fallback**. If the exact requested version has no upstream
binary, Ruby4Lich5 builds it rather than substituting a nearby version that has one.

## Today's registry (32 gems)

| Gem | Role | Root | x64 | aarch64 |
|---|---|---|---|---|
| glib2, atk, cairo, cairo-gobject, gobject-introspection, gio2, gdk_pixbuf2, pango, gdk3 | gtk | no | self-contained | self-contained |
| gtk3 | gtk | **yes** | self-contained | self-contained |
| red-colors | none | no | pure | pure |
| ox, curses | repack | yes | self-contained | self-contained |
| sqlite3 | repack | yes | **pass-through** | **self-contained** |
| mini_portile2 | none | no | — (not used) | pure (sqlite3 build dependency) |
| ffi | none | yes | pass-through | pass-through |
| ascii_charts, concurrent-ruby, kramdown, os, redis, sequel, terminal-table, tzinfo, tzinfo-data, webrick | none | yes | pure | pure |
| connection_pool, redis-client, unicode-display_width, unicode-emoji | none | no | pure | pure |
| pkg-config, native-package-installer | tooling | no | pure | pure |

`rake` is also build tooling (`config/runtime-build-tooling.json`).

## Editing the registry

- The file is compared **byte for byte** by the seed and merge-back specs in
  `spec/curated_gems_seed_spec.rb` (`CuratedGemsSeedBuilder`). Keep key order. Later reviewed
  keys such as `minimum` go **last**.
- Adding a gem: one entry, with a target for every platform whose closure contains it
  (normally all; `mini_portile2` is aarch64-only). See [Recipes § Add a gem](Recipes#add-a-new-gem).
- Changing a classification (e.g. sqlite3 on aarch64 becoming pass-through once upstream
  ships ARM binaries) changes `self_build_equivalent` eligibility. See
  [Package policy § Transitions](Package-Policy#historical-flags-and-transitions).
- For a native gem the factory has never built, run `validate-novel-gem.yml` first. It
  checks whether the gem compiles with only a generic MSYS2 toolchain (x64 only).
