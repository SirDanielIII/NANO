# NANO manifests

[NANO](../../Revisions/Revision%205.0.0.md) · [Legacy versions](../../LegacyVersions.md)

- Find the exact JARs for each Minecraft version in the [r5.0.0 download list](Downloads-r5.0.0.md).
- Use the [r5.0.0 installer data](Compatibility-r5.0.0.json) for file paths, default settings and compatibility rules.

## Schema version 1

For Minecraft 1.21.5, read `profiles["1.21.5"]`. Each ZIP and Modrinth profile includes its own entry as `NANO/Compatibility.json`. The matching `Compatibility.txt` is for players.

All files are UTF-8. Minecraft versions, loader versions and revisions are strings. Match the exact `minecraft`, `revision`, `loader.id` and `loader.version`. Check `schemaVersion` before reading the rules.

| Field | Meaning |
| --- | --- |
| `archive`, `profile`, `legacy` | ZIP filename, Modrinth filename and legacy flag. |
| `mods` | Map from Fabric mod ID to display name, file paths, group and default state. |
| `mods[id].path` | File inside the NANO ZIP, relative to the pack folder. |
| `mods[id].profilePath` | File in the imported Modrinth instance. Extras end in `.jar.disabled`. |
| `mods[id].group` | `core`, `optional`, `voice`, `recorder`, `voice-addon` or `experimental`. |
| `mods[id].enabledByDefault` | Start with these mods enabled. Keep the core together. |
| `requires` | Each selected ID needs every ID in its list. Follow these links until no more IDs are added. A missing key means no additional rule here. |
| `choices` | Offer the listed voice clients and recorders separately. Each group can be left empty. `recommendedMax` is a preference. |
| `conflicts` | Warn if all listed IDs are active. An ID may refer to a mod added outside NANO. The warning text describes the issue for this Minecraft version. |
| `keepTogether` | Keep the supplied builds paired during updates. This never enables an optional mod. |
| `notes` | Show the text alongside the named mods. Only the structured fields control selection. |

For example, enabling `craftpresence` also enables `unilib`. To record Plasmo Voice with Flashback, offer `pv-addon-flashback` when present. It needs both `plasmovoice` and `flashback`. Choosing a recorder alone should leave voice chat off.

## Getting the files

Use the [Modrinth pack format](https://support.modrinth.com/en/articles/8802351-modrinth-modpack-format-mrpack) for downloads. Match `profilePath` to `files[].path` in `modrinth.index.json`, verify the file size and hashes, then apply `overrides/`. Some JARs are supplied directly at `overrides/<profilePath>`. The `client` field controls which files to fetch. Use `enabledByDefault` to decide which mods start enabled.

For a manual ZIP install, copy each selected JAR from `path` into `mods/` using only its filename. Keep all paths inside the destination instance and avoid installing both the enabled and disabled copies of a mod.

The rules describe the supplied client builds. They cover dependencies between packaged JARs. Fabric still handles nested libraries, aliases and version constraints.
