# Ruby floors

*Authority: [`docs/RUBY-FLOORS.md`](https://github.com/elanthia-online/Ruby4Lich5/blob/main/docs/RUBY-FLOORS.md).
Code: `lib/ruby4lich5/ruby_floor_baseline.rb`, `bin/derive_ruby_floor_baseline.rb`.
Verified at `72381b4`.*

## The problem floors solve

RubyInstaller ships about 85 gems of its own (openssl, zlib, resolv, json, ...). Lich's
Gemfile declares some of them. Lich **can't repair** these, because they belong to the Ruby
installation.

Before floors, the contract published the **build** RubyInstaller's exact gem versions. A
bundle built on 4.0.9-1 therefore stopped every user on an older 4.0.x patch with
*"installed RubyInstaller gem openssl does not satisfy its inventory floor"*.

## What's published now

| Contract key | Contents |
|---|---|
| `ruby_inventory` | **Floors**: the gems of the **oldest RubyInstaller Lich accepts**, which is the RubyInstaller release of lich-5's `REQUIRED_RUBY`. Its `ruby_version`/`ruby_abi`/`platform` stay the build's, so lich-5's installer-version check still holds. |
| `measured_ruby_inventory` | The build RubyInstaller's exact capture (provenance). It must name the same gems, each at or above its floor. |

Lich 5.24.0+ refuses to start when a declared RubyInstaller gem is **below its floor**. The
error names each one and says to install or reinstall Ruby4Lich5.

## The baseline

`config/ruby-floor-baseline.json`, one entry per platform:

| Platform | Baseline | Archive SHA-256 |
|---|---|---|
| `x64-mingw-ucrt` | RubyInstaller **4.0.0-1** (Ruby 4.0.0) | `4ca3a8a7...` |
| `aarch64-mingw-ucrt` | RubyInstaller **4.0.0-1** | `32fd28e7...` |

Both ship the same 85 gems. Compared with the 4.0.10-1 build target, the floors that differ
for gems Lich declares are **json 2.18.0, openssl 4.0.0, resolv 0.7.0, zlib 3.2.2**. (json
matched 4.0.9-1; Ruby 4.0.10 moved its default json to 2.18.3.)

The entry is **derived, never hand-written**:

```sh
ruby bin/derive_ruby_floor_baseline.rb <platform> <installer version> <archive.7z> <sha256>
```

It refuses an archive whose SHA-256 differs, extracts only the gemspec directories, and
builds the inventory the same way `bin/capture_ruby_inventory.rb` does on a live install.

## Gates

| Gate | Checks |
|---|---|
| Contract build (`RuntimeContract`) | The baseline Ruby equals lich-5's `REQUIRED_RUBY`, and measured ≥ floors. Resolution, planning and `windows_contract_sha256` use the floors. |
| Lock and smoke (`RuntimeContract.validate!`, `RubyInventory.verify_contract!`) | The clean target RubyInstaller equals the measured capture exactly, and stays ≥ floors. |
| Manifest generation | The candidate publishes exactly the baseline's gems as floors. |
| Served-version gate (`SupportedStartupPolicy.verify!`) | Every supported client starts at the floors, at the measured gems, and at package minimums if any are set. |
| [Older-RubyInstaller release check](Release-Runbook#step-3-older-rubyinstaller-load-check) | Installs the baseline RubyInstaller on a clean runner and starts Lich against the candidate. |

## When floors change

| Change | Floors move? | What to do |
|---|---|---|
| Build RubyInstaller patch bump (4.0.9-1 → 4.0.10-1) | **No** | Users on 4.0.0-4.0.9 keep starting. See [Recipes](Recipes#bump-the-rubyinstaller-patch-version). |
| lich-5 raises `RECOMMENDED_RUBY` | No | Nothing here. |
| lich-5 raises `REQUIRED_RUBY` | **Yes** | One reviewed change in **two repos**: lich-5 raises `REQUIRED_RUBY`, and Ruby4Lich5 re-derives the baseline for that Ruby's RubyInstaller release. A contract build fails until both agree. Run the older-Ruby check. |

A RubyInstaller-bundled gem's floor rising between patches has **no repair path** on the
user's side. `minimum` doesn't apply to bundled gems. #70 lists this as a case no gate
currently catches before publish.
