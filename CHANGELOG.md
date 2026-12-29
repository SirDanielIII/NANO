# NANO Changelog

[Current mod list](README.md#mod-list) · [Legacy mod list](LegacyVersions.md#mod-list) · [Earlier revisions](#earlier-revisions)

## 🔄 Revision 5.0.1

### ✅ New support for Minecraft 26.4.1

- Seven more mods now support **26.4.1**. The core pack now includes **Nvidium**, **Capes**, **CIT Resewn Continuation**, **Continuity**, **Logical Zoom** and **OptiGUI**.
- **Distant Horizons** is available in the Experimental folder. The [26.4.1 pack](Manifests/Downloads-r5.0.1.md#minecraft-2641) includes 53 core mods and 12 extras.
- To use Nvidium on 26.4.1, set **Graphics API** to **Prefer OpenGL** and restart Minecraft with shaders off.

### 🔧 Windows audio fix for 1.21.10 and 1.21.11

- Recording with Replay Mod while Plasmo Voice is active could leave audio devices open and crash Minecraft on exit. These two packs now use **Flashback** and **pv-addon-flashback** for recording. Both voice clients are still included.
- If you installed the original r5.0.1 build for either version, remove **Replay Mod** and **pv-addon-replaymod** or import the updated profile as a new instance. No audio driver override is required.

### 🔧 Mod updates

- Updated BadOptimizations, Entity Model Features, Entity Texture Features, MatLib and Distant Horizons across all six current versions.
- Updated Animatica Refabricated, C2ME and ModernFix-mVUS on 26.x.
- Updated Nvidium, Sodium, Sodium Extra and Reese's Sodium Options together on 26.3.
- Updated Fabric API, ViaFabricPlus, Flashback and Falling Leaves on 26.4.1, plus other compatible builds in the [full download list](Manifests/Downloads-r5.0.1.md).
- Kept Fabric Loader **0.20.1**. All eight [legacy packs](Manifests/r5.0.0/Downloads-r5.0.0.md#legacy) remain on r5.0.0.
- Updated the [installer data](Manifests/README.md) and the compatibility notes in each ZIP and Modrinth profile.

### Compatibility tests

- Tested all six versions in singleplayer with every mod enabled on Fabric Loader 0.20.1. Each test included creating a world, walking, saving and quitting.
- Retested both corrected packs with default Windows audio and all included mods enabled.

## 🔄 Revision 5.0.0

### 📝 Minecraft Versions

- Updated NANO for **1.21.10** and added support for **1.21.11**.
- Added support for **26.1.2, 26.2, 26.3 and 26.4.1**.
- Updated all eight [legacy packages](LegacyVersions.md) for **1.16.5 through 1.21.5** and added `-legacy` to their filenames.
- Added [direct mod downloads](Manifests/r5.0.0/Downloads-r5.0.0.md) for all 14 packages.
- Added Modrinth profiles for all 14 versions, with the core mods enabled and the extras turned off.
- Simplified the compatibility notes and added [installer data](Manifests/r5.0.0/README.md) for each version.

### ✅ Additions & Replacements

- Updated compatible mod builds across current and legacy versions.
- Restored Nvidium on 1.21.4, 1.21.5, 1.21.10, 1.21.11, 26.1.2, 26.2 and 26.3.
- Matched Sodium and its settings add-ons with Nvidium on 1.21.11 and 26.3.
- Removed outdated Flashback restrictions from the current and legacy compatibility notes.
- Kept compatible Simple Voice Chat builds on 1.21.4, 1.21.5 and 1.21.10 so they can run with Sound Physics Remastered.
- Kept earlier Replay Mod builds on 1.21.1 and 1.21.5 to avoid crashes when joining worlds with ViaFabricPlus.
- Matched Replay Mod and ViaFabricPlus builds on 1.21.10, 1.21.11 and 26.1.2 to avoid packet mapping errors.
- Kept a compatible Simple Voice Chat build on 26.1.2 so it can run with Flashback.
- Added AppleSkin, WorldEdit, Technopig, No Chat Reports, Remove Reloading Screen and ViaFabricPlus on 26.4.1, with the libraries they need.
- Restored custom item textures with [CIT Resewn Continuation](https://modrinth.com/mod/cit-resewn-continuation) and replaced Rp Vanilla CIT Fix with [Resource Packs Fusion](https://modrinth.com/mod/rpf) on 1.21.10 through 26.3.
- Restored animated textures with [Animatica Refabricated](https://modrinth.com/mod/animaticarefabricated) on 1.21.10 and later.
- Brought back ThreadTweak on 1.21.10 and 1.21.11, along with Polytone on 1.21.10.
- Restored custom skies with Skyboxify and YACL on 1.21.10. Nuit and Nuit Interop returned on 1.21.11.
- Added Enhanced Block Entities Reloaded, MatLib and ModernFix-mVUS on 1.21.5 and later.
- Added NeoToolTipFix on 1.21.10 and later to keep long tooltips on screen.
- Replaced MixinTrace with MixinTrace Reloaded on 1.21.4 through 1.21.11 and MixinTrace Unofficial-TT-Port on 26.x.
- Switched from Noisium Forked to [Fast Noise](https://modrinth.com/mod/zfastnoise) and ZConfig on 26.3.
- Excluded Dark Loading Screen on 26.1.2 through 26.4.1 because it conflicts with Remove Reloading Screen.

### 📦 Earlier Versions

- Added ImmediatelyFast Backport and MoreCulling + Noisium Backport to the core mods for 1.16.5.
- Corrected the 1.17.1 mod list to reflect the Sound Physics Remastered build in the archive.
- Added Fast Noise on 1.19.4 and replaced Noisium with Noisiumed on 1.20.6 through 1.21.5.
- Removed Polytone from 1.19.4 and 1.20.6, Nvidium from 1.20.6, Indium from 1.21.1 and the incompatible Searchables build from 1.16.5.
- Added the missing Conditional Mixin library for More Culling on 1.20.6.
- Left out Remove Reloading Screen on 1.21.4 to prevent a startup crash with Flashback.
- Removed the standalone Forge Config API Port JAR from 1.21.4. Sodium Options API already includes it.
- Restored custom item textures on 1.21.4 with CitFancy.
- Restored OptiFine skies with Nuit Interop Continued on 1.21.5.
- Added [ScreenshotToClipboard](https://modrinth.com/mod/screenshottoclipboard) on 1.21.5 because of [Screencopy's startup crash with Fabrishot](https://github.com/ImUrX/screencopy/issues/16).

## Earlier revisions

- [Revision 5.0.0](Revisions/Revision%205.0.0.md) · [Downloads and installer data](Manifests/r5.0.0/README.md)
- [Revision 4.0.0](https://github.com/SirDanielIII/NANO/blob/r4.0.0/README.md)
- [Revision 3.2.0](https://github.com/SirDanielIII/NANO/blob/r4.0.0/Revisions/Revision%203.2.0.md)
- [Revision 3.1](https://github.com/SirDanielIII/NANO/blob/r4.0.0/Revisions/Revision%203.1.md)
- [Revision 3.1-pre5](https://github.com/SirDanielIII/NANO/blob/r4.0.0/Revisions/Revision%203.1-pre5.md)
- [Revision 3.0](https://github.com/SirDanielIII/NANO/blob/r4.0.0/Revisions/Revision%203.0.md)
- [Revision 2.1](https://github.com/SirDanielIII/NANO/blob/r4.0.0/Revisions/Revision%202.1.md)
- [Revision 2.0](https://github.com/SirDanielIII/NANO/blob/r4.0.0/Revisions/Revision%202.0.md)
- [Revision 1](https://github.com/SirDanielIII/NANO/blob/r4.0.0/Revisions/Revision%201.md)
