# Runtime contract

*Verified against `lib/ruby4lich5/runtime_contract.rb`, `vendor/lich5/runtime_gem_contract.rb`
and the live x64 manifest, at `615cf07` (contract source lich-5 `837ff41`). Consumer-side
spec: lich-5 `docs/dependency-recovery/windows-r4l5-gem-manifest.md`.*

## What it is

Every manifest target carries a `contract` object (schema 2). It records **exactly what the
manifest was built from**, so Ruby4Lich5, lich-5 CI and Lich itself can each prove they agree.

The heart of it is **`lib/runtime_gem_contract.rb`**, a static Gemfile/lock reader that lives
in lich-5 and is vendored byte-exact into `vendor/lich5/`. It never runs Bundler or evaluates
Gemfile plugins. Both sides run the same code.

## Version authority

- **Non-GTK gems:** lich-5's `Gemfile` and `Gemfile.lock` at an explicit full commit SHA.
  The `default` and `profanity` groups apply to Windows. Development, VS Code and GTK groups
  don't.
- **GTK gems:** owned by Ruby4Lich5 (`build_roles.gtk`, `config/target-ruby.json` →
  `gtk_version`). They're exempt from the lock version comparison.
- **RubyInstaller-supplied gems** (openssl, zlib, ...): not shipped. They're bounded by
  [floors](Ruby-Floors).

## Fields

| Key | Meaning |
|---|---|
| `schema` | `2`. Schema 1 contracts are rejected, not reinterpreted. |
| `lich5_commit`, `lich_version` | The lich-5 commit (full SHA) and its `LICH_VERSION`. |
| `gemfile_sha256`, `lock_sha256` | Raw digests of that commit's Gemfile and lock (provenance). |
| `reader_sha256` | Digest of `runtime_gem_contract.rb`. |
| `recovery_consumer` | `{commit, sha256, policy_sha256}` of the ranged recovery consumer and range policy. |
| `ruby_installer_version` | The build's RubyInstaller, e.g. `4.0.10-1`. |
| `ruby_inventory` | **Floors**: `ruby_version`/`ruby_abi`/`platform` of the build, but `gems` from the baseline RubyInstaller (4.0.0-1). |
| `measured_ruby_inventory` | The build Ruby's exact gem capture (provenance only; Lich doesn't read it). |
| `expected_packages` | Packages the resolved runtime closure needs. |
| `locked_packages` | The relevant lock entries. |
| `build_roles` | e.g. `gtk: [...]`. Producer-owned roles are exempt from lock pinning. |
| `build_tooling` | Build-only gems (rake, pkg-config, native-package-installer). |
| `gtk_source` | Ruby-GNOME commit + digest used. |
| `selection` | Which roots were built (normally everything). |
| `overrides` | Must be `{}` for a promotable build. |
| `promotable` | `false` for diagnostic builds (overrides, partial selections). |
| `windows_contract_sha256` | **The semantic identity**: a versioned Windows projection (normalized root requirements, relevant lock packages and checksums, supplied-gem resolution, floors, build roles, advertised unit members). |

Unused development entries, non-Windows variants and comments don't affect
`windows_contract_sha256`. So a dev-only lich-5 change doesn't break the contract, but
changing any applicable version, checksum or requirement does.

## How the factory enforces it

`Ruby4Lich5::RuntimeContract` refuses a lich-5 commit unless:
- `lib/runtime_gem_contract.rb` is byte-identical to `vendor/lich5/runtime_gem_contract.rb`
  ("selected lich-5 reader differs from the reviewed vendored reader");
- `lib/recovery_unit_policy.rb` equals the vendored copy ("... range policy differs ...");
- `lib/dependency_recovery.rb` equals `vendor/lich5/dependency_recovery-ranged.rb`
  ("... recovery differs from reviewed range consumer");
- `lib/gemcheck.rb` equals `vendor/lich5/gemcheck-ranged.rb` ("selected lich-5 startup checker
  differs from reviewed gemcheck"). It is pinned whole because its `startup_groups` decide the
  startup sets the ranged gate recovers;
- the archive reader (`lib/archive*.rb`) matches `vendor/lich5/ranged-source.json`;
- `lib/version.rb` has a valid `LICH_VERSION`, and its `REQUIRED_RUBY` equals the floor
  baseline's Ruby;
- the measured RubyInstaller equals `config/target-ruby.json` and sits at or above the floors;
- the registry's `bundle_default` roots equal lich-5's runtime roots (plus `gtk3`).

**Important:** this checks file **contents**, not the commit SHA. Any lich-5 commit whose
reviewed files are identical is accepted, even one that isn't the `contract-source.json`
commit. (Genesis was built from the v5.25.0 tag while the pin was `ef9059e`.) Since #111 the
reviewed files include `gemcheck.rb`, and **no published lich-5 tag passes the factory today**:
the pinned `gemcheck.rb` differs from v5.25.0's and v5.25.1's. Build from the pinned commit
(`837ff41`; `0c375d6` once #114 merges, which re-pins for lich-5#2549 and #2550) or a later
commit whose reviewed files are identical, until a release contains it. See
[Supported Lich clients § Re-pinning](Supported-Lich-Clients#re-pinning-the-contract-source).

## How lich-5 enforces it

`check_r4l5_contract.rb` in lich-5 CI recomputes `windows_contract_sha256` from **its own**
Gemfile/lock against the live manifest's floors. It then requires that:
- every non-GTK closure package's served version equals the lock ("recovery version mismatch
  for X: lock requires Y");
- rubygems.org-served packages keep the lock checksum;
- no RubyInstaller-supplied gem is shipped;
- the Latest installer's provenance names this exact manifest and contract, and its
  `ruby_installer_version` matches `ruby_inventory.ruby_version`.

That's why a lich-5 gem change is red until Ruby4Lich5 ships, and why a Ruby4Lich5 x64
promotion is red in lich-5 until the matching installer is Latest.
