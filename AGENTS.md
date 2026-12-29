# NANO release instructions

Use this workflow when asked to update Na, No OptiFine (NANO). A request such as
“Prepare r5.0.2” covers staging, testing, documentation and local packaging.
“Ship r5.0.2 to GitHub” also covers publishing. Follow any scope or version
overrides in the current request.

## Establish the baseline

1. Check `git status`, the branch, remote and latest release. Preserve unrelated edits.
   On Windows, use PowerShell `-LiteralPath` for this repository's bracketed path.
2. Read [README.md](README.md), especially **Minecraft Versions**, the mod tables
   and installation instructions. Check [CHANGELOG.md](CHANGELOG.md),
   [Manifests/README.md](Manifests/README.md) and the previous release's actual
   ZIPs, Modrinth indexes and notes. Local release folders and `Drafts/` are ignored
   by Git. If missing, use the [GitHub release assets](https://github.com/SirDanielIII/NANO/releases).
   Assets and notes may have been corrected after tagging.
3. Update **current versions only** by default. Leave legacy builds, their revision,
   links and `LegacyVersions.md` intact. Use the requested Fabric Loader for both
   testing and distribution. If unspecified, check the latest stable version at
   [Fabric Meta](https://meta.fabricmc.net/v2/versions/loader). Loader 0.20.1 was
   tested for r5.0.1. Verify compatibility again on each release.
4. Before editing, snapshot the outgoing README in `Revisions/Revision X.Y.Z.md`.
   Archive its download list, compatibility JSON and manifest guide together in
   `Manifests/rX.Y.Z/`. Preserve the original JSON and repair relative links,
   including links from legacy docs. Keep earlier archives and release assets.

## Select and stage mods

- Review every 🟡 cell for newly compatible Fabric builds, then check **every**
  included mod, library and extra for updates. Respect intentional ❌ exclusions.
  Preserve the vanilla OptiFine experience and avoid unrelated changes.
- Query Modrinth project versions for the exact Minecraft version and Fabric.
  The previous `modrinth.index.json` supplies project IDs and file hashes.
  Check the JAR's `fabric.mod.json`, dependencies, bundled libraries and conflicts.
  Verify downloads against published hashes. Identical filenames can contain
  different builds, so identify files by Minecraft version, mod ID and hash.
- Use the newest compatible combination. Recheck existing pins as a group,
  especially Sodium, Iris, Nvidium and settings add-ons, Replay Mod with
  ViaFabricPlus, and voice clients with recorders and Sound Physics Remastered.
  Keep a working older build when needed and explain why.
- Stage each pack in `Drafts/NANO-<mc>-rX.Y.Z/`. Put core JARs at the root.
  Preserve `Optional/`, `Experimental/`, `Proximity Chat & Replays/` and its
  `Flashback/` and `Replay Mod/` subfolders where applicable. Keep scratch work
  outside pack folders and protect any unrecognized user files.

## Test the actual clients

1. Resolve Fabric dependencies for core only, all mods, and relevant optional
   combinations. Confirm that core works without extras.
2. For **each** target, use a fresh isolated game directory, appropriate Java
   runtime and the chosen loader. Copy every staged JAR into the test instance's
   `mods/`, including all extras, both voice clients, both recorders and their
   add-ons when supplied. Check the loaded mod IDs and versions against the staged
   set. Never use the player's normal mods, options or worlds for testing.
3. Launch Minecraft, create a disposable singleplayer world, walk for a few
   seconds, save and quit to the title screen, then close Minecraft completely.
   Check movement, save completion, logs, crash reports and process exit code.
   Delete only the test worlds and recordings you created. Record the version,
   loader, JAR hashes, outcome and any special settings for each run.
4. Isolate failures by changing one mod or combination at a time. Prefer a
   compatible build that works out of the box. Retest after any JAR change.
   Distinguish startup, gameplay, save and process-exit failures. Report blocked
   tests honestly. Dependency checks alone cannot establish a gameplay pass.

### Known r5.0.1 decisions to recheck

- **1.21.10 and 1.21.11 on Windows** — Keep Replay Mod and `pv-addon-replaymod`
  as optional extras. Recording with Replay Mod while Plasmo Voice was active
  caused an OpenAL crash only when closing Minecraft after a successful save
  and return to the title screen. Document this in compatibility and release
  notes while reproducible. Flashback with `pv-addon-flashback` is an alternative.
  Test default audio first. Record any run with `ALSOFT_DRIVERS=dsound`
  separately as a workaround test. Do not change system settings.
- **26.4.1** — Keep Nvidium. Its activation required a compatible NVIDIA GPU,
  **Graphics API → Prefer OpenGL**, shaders off and a restart. Verify activation
  in the log and include the setting in compatibility and release notes.

## Synchronize docs and build

1. Update the README revision, loader, examples, links and per-version status
   cells. Add a changelog entry. Describe newly available builds as “now support
   Minecraft …” unless they were actually removed and reinstated.
2. Follow the [manifest schema](Manifests/README.md). Generate
   `Manifests/Downloads-rX.Y.Z.md` and `Manifests/Compatibility-rX.Y.Z.json`
   from the final inventory. Update the manifest guide. Include each profile as
   `NANO/Compatibility.json` and player instructions as `NANO/Compatibility.txt`
   in both formats. Verify paths, direct URLs, counts, defaults, requirements,
   choices, conflicts, paired versions, notes and Markdown links.
3. After testing, build `rX.Y.Z/NANO-<mc>-rX.Y.Z.zip` with **DEFLATE level 9**
   and no enclosing folder. Create the matching `.mrpack` alongside it. Match
   the previous release's index format, Minecraft and loader dependencies,
   SHA-1/SHA-512 hashes, sizes and download URLs. Core starts enabled in
   `mods/`. Extras end in `.jar.disabled`. Put the compatibility files under
   `overrides/NANO/` in the Modrinth pack.
4. Reopen both archives. Compare every JAR against the tested hashes and both
   manifests. Check that extras, documentation and filenames match, with no
   test data, credentials, caches, scripts or duplicate mods inside.

## Publish when requested

- Review the diff and commit only intended repository files. Push the release
  commit and matching `rX.Y.Z` tag. Keep binaries in GitHub Releases.
- Follow the [r5.0.1 layout](https://github.com/SirDanielIII/NANO/releases/tag/r5.0.1).
  Include tested loader and Minecraft versions, installation and documentation
  links, a newest-first table with both downloads per version, the unchanged
  legacy release link, highlights and known issues.
- Stage uploads in a draft release. Verify asset names, sizes and SHA-256 hashes
  against local files before publishing. Check public download links afterward.
  For a requested correction to an existing release, preserve unaffected assets
  and verify replacements before retiring the old files.
- Leave only the current pack folders in `Drafts/` after verifying any old copies
  are safely archived. Remove your scratch files. Report the release link or
  local output path, changes, tests, limitations and any remaining work.
