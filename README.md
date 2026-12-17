# Operandi kit tools

A shared release workflow for [Operandi](https://github.com/operandi3d/operandi)
kits. A kit repo adds one small file; then pushing a version tag puts
ready-to-install downloads on that repo's Releases page.

## Using it in a kit repo

1. Copy [`examples/release-pure-python.yml`](examples/release-pure-python.yml)
   (a kit with no helper program) or
   [`examples/release-with-helper.yml`](examples/release-with-helper.yml)
   (a kit with a helper built per platform by `build-kit.sh`) to
   `.github/workflows/release.yml` in the kit repo and set `test-command`.
   Put `min_operandi = "0.2.0"` (the oldest Operandi the kit works with)
   in kit.toml's `[kit]`: Operandi checks it on install and the release
   notes say "Works with Operandi 0.2.0 or newer".
2. Bump `version` in `kit.toml`, commit, and push a tag `v<version>`
   (e.g. `v0.4.1`). Making a release with that tag on the GitHub website
   works too: the files are added to it.

The workflow checks the tag matches `kit.toml`, builds on each platform
(GitHub's cloud machines), runs the kit's tests, packs the files and
publishes the release with a "works with" line and checksums.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `min-operandi` | from kit.toml | Only for kits without `min_operandi` in kit.toml; must match it when both are set |
| `platforms` | `any` | `any` for a kit with no helper, else a comma list of `macos-aarch64`, `linux-x86_64`, `windows-x86_64` |
| `test-command` | none | Bash run on each platform after building; `$KIT_PLATFORM` names the platform |
| `python-version` | `3.13` | Python used for tests and packing |
| `draft` | `false` | Make the release as a draft to check before publishing |

## File names

`<id>-<version>-<platform>.opkit`, plus `SHA256SUMS.txt`:

- `ae_export-0.2.0-any.opkit`: one file for every computer
- `step_import-1.0.0-macos-aarch64.opkit`: one per platform

An `.opkit` is a zip with `kit.toml` at the top, packed with the same rules
as Operandi's `scripts/package-kit.sh` (see Operandi's `docs/KITS.md`,
"Packaging"). On macOS a double-click installs it.

## Versions of this workflow

Kits call a tag, `@v1`. Changes that keep working for existing callers
move `v1`; anything that would break a caller becomes `v2`.

## Licence

MIT, like the rest of the Operandi kit SDK, so kits that use these workflows can have any licence. See [LICENSE](LICENSE).
