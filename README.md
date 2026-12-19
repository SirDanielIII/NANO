# Na, No OptiFine (NANO)

The definitive Fabric performance modpack that aims to eliminate the need for OptiFine, **FOREVER**.

#### Modpack Revision: `5.0.0`

#### Fabric Loader: `0.20.1` for all 14 Minecraft versions

[Download NANO](https://github.com/SirDanielIII/NANO/releases/) · [Installation](#how-to-install--use) · [Mod lists](#minecraft-versions) · [Mod downloads](Manifests/Downloads-r5.0.0.md)

<a name="changelog"></a>

### 🔄 Revision 5.0.0 Changelog

<details>
<summary>Changes since revision 4.0.0</summary>

#### 📝 Minecraft Versions

- Updated NANO for **1.21.10** and added support for **1.21.11**.
- Added support for **26.1.2, 26.2, 26.3 and 26.4.1**, replacing 26.4.
- Updated all eight [legacy packages](LegacyVersions.md) for **1.16.5 through 1.21.5** and added `-legacy` to their filenames.
- Added [direct mod downloads](Manifests/Downloads-r5.0.0.md) for all 14 packages.

#### ✅ Additions & Replacements

- Updated compatible mod builds across current and legacy versions.
- Restored Nvidium on 1.21.10, 26.1.2 and 26.2.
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

#### 📦 Earlier Versions

- Added ImmediatelyFast Backport and MoreCulling + Noisium Backport to the core mods for 1.16.5.
- Corrected the 1.17.1 mod list to reflect the Sound Physics Remastered build in the archive.
- Added Fast Noise on 1.19.4 and replaced Noisium with Noisiumed on 1.20.6 through 1.21.5.
- Removed Polytone from 1.19.4 and 1.20.6, Nvidium from 1.20.6, Indium from 1.21.1 and the incompatible Searchables build from 1.16.5.
- Restored custom item textures on 1.21.4 with CitFancy.
- Restored OptiFine skies with Nuit Interop Continued on 1.21.5.
- Added [ScreenshotToClipboard](https://modrinth.com/mod/screenshottoclipboard) on 1.21.5 because of [Screencopy's startup crash with Fabrishot](https://github.com/ImUrX/screencopy/issues/16).

[Revision 4.0.0 changelog and mod list](Revisions/Revision%204.0.0.md)

</details>

## What is [OptiFine](https://www.optifine.net/home) & [Sodium](https://modrinth.com/mod/sodium)?

<details>
OptiFine is a very popular optimization mod that helps improve Minecraft's performance, and adds extra features that the vanilla client doesn't have. However, even while being a
performance mod, it's still very sluggish.

* E.G. Booting up the game or even changing resource packs takes foreverrrrrr...

Furthermore, the closed-source nature and intrusive characteristics of OptiFine pose challenges for other developers aiming to produce mods that are compatible with it.

Sodium is the free & open-source alternative to OptiFine that actually has **better performance**, and is compatible with a wide range of the Fabric mod ecosystem.
However, by itself, it lacks many of the beloved features from OptiFine, such as a zoom key, shader support, dynamic lighting, extreme customization with resource packs, etc.,
which can make transitioning out of OptiFine very difficult.
</details>

## So What Does This Modpack Do?

By using [the following mods](#mod-list), we're able to incorporate ALL of OptiFine's features, while still using Sodium! In addition, there are many quality of life
features & changes that improves the ENTIRE Minecraft experience. However still, the goal of this modpack is to stay as close as possible to "vanilla OptiFine." Hence,
there's no need to worry about mods that add content or change core game mechanics (as those are not included). We're just cloning the OptiFine experience, but
making it better!

* The mods in this modpack are categorized
  into [Performance](#performance), [OptiFine Features](#optifine-features), [Utility](#utility), [Extra Features](#extra-features), and [Libraries](#libraries).
* There are [Optional Mods](#optional), [Proximity Chat & Replay Mods](#proximity-chat--replay-mods), and [Experimental Mods](#experimental-mods) included in each release that you
  can
  add on top of the core mods.

#### Quick Note

This modpack is actually the personal modpack I use, and I thought it'd be a good idea to share it properly on GitHub so everybody else can use it! (It also makes it easier
for me to force it down my friends' throats 😅). Hope you guys enjoy it.

## Minecraft Versions

| Mod list | Minecraft versions | Example ZIP |
| --- | --- | --- |
| [Current](#mod-list) | 1.21.10, 1.21.11, 26.1.2, 26.2, 26.3, 26.4.1 | `NANO-26.4.1-r5.0.0.zip` |
| [Legacy](LegacyVersions.md) | 1.16.5, 1.17.1, 1.18.2, 1.19.4, 1.20.6, 1.21.1, 1.21.4, 1.21.5 | `NANO-1.21.5-r5.0.0-legacy.zip` |

Both groups use revision 5.0.0. The `-legacy` suffix identifies packages for older Minecraft versions.

## How to Install & Use

1. [Install Fabric](https://fabricmc.net/use/installer/) with **Loader 0.20.1** for your exact Minecraft version.
2. Download the matching **r5.0.0** ZIP from [NANO Releases](https://github.com/SirDanielIII/NANO/releases/) and extract it outside your game directory.
3. Open your launcher's game directory. Move any previous mods to a backup folder outside `mods`. Create `mods` if it doesn't exist.
4. Copy only the JARs at the top level of the extracted ZIP into `mods`. Start Minecraft with the Fabric profile.
5. Once the game loads, close it. Copy any extras you want into `mods`.

| Folder in the ZIP | Contents |
| --- | --- |
| `Optional` | Extra features such as falling leaves and controller support. CraftPresence needs UniLib. |
| `Proximity Chat & Replays` | The two [voice clients](#proximity-chat--replay-mods). Choose the one your server uses. |
| `Replay Mod` and `Flashback` inside `Proximity Chat & Replays` | Each folder contains one recorder and its Plasmo Voice add-on where available. Only Plasmo Voice needs the `pv-addon` JAR. |
| `Experimental` | [Experimental mods](#experimental-mods) available for that Minecraft version. |

The ZIP only includes folders with mods available for that version.

<details>
<summary>Where is the mods folder?</summary>

If you set a custom game directory in the launcher, use its `mods` folder. Otherwise, use the default path for your system.

- **Windows** — Press `Win + R`, enter `%APPDATA%\.minecraft` and open `mods`.
- **macOS** — In Finder, press `Command + Shift + G` and enter `~/Library/Application Support/minecraft/mods`.
- **Linux** — Open `~/.minecraft/mods`.

</details>

<details>
<summary>How do I change the memory allocation?</summary>

In the Minecraft Launcher, open **Installations**, edit your Fabric profile and expand **More Options**. In **JVM Arguments**, the `-Xmx` value sets the memory limit. For example, `-Xmx6G` allows up to 6 GB. Leave enough memory for your operating system and other apps.

</details>

## Mod List

`✅ → Included` `🟡 → Awaiting Update` `❌ → Not Included`

### Performance

These mods aim towards making your FPS go brrrr.

| Name | 1.21.10 | 1.21.11 | 26.1.2 | 26.2 | 26.3 | 26.4.1 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [BadOptimizations](https://modrinth.com/mod/badoptimizations) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Reduces repeated calculations during play. | [thosea](https://modrinth.com/user/thosea) |
| [Concurrent Chunk Management Engine (C2ME)](https://modrinth.com/mod/c2me-fabric) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Loads, generates and saves chunks in parallel. | [ishland](https://modrinth.com/user/ishland) |
| [Enhanced Block Entities Reloaded](https://modrinth.com/mod/ebe-reloaded) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Speeds up rendering for chests, signs and other block entities. Requires MatLib and replaces the original EBE. | [Mat0u5](https://modrinth.com/user/Mat0u5) |
| [Entity Culling](https://modrinth.com/mod/entityculling) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Skips drawing mobs and block entities hidden behind walls. | [tr7zw](https://modrinth.com/user/tr7zw) |
| [FerriteCore](https://modrinth.com/mod/ferrite-core) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Reduces the memory Minecraft uses to store block states and models. | [malte0811](https://modrinth.com/user/malte0811) |
| [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Batches drawing commands for the HUD, particles and other frequently drawn elements. | [RaphiMC](https://modrinth.com/user/RaphiMC) |
| [Krypton](https://modrinth.com/mod/krypton) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Reduces the work needed to send and receive network packets. | [astei](https://modrinth.com/user/astei) |
| [Lithium](https://modrinth.com/mod/lithium) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Speeds up game logic such as mob AI, collisions and block updates. | [jellysquid3](https://modrinth.com/user/jellysquid3) |
| [ModernFix-mVUS](https://modrinth.com/mod/modernfix-mvus) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Brings ModernFix's loading and memory improvements to newer Fabric versions. | [Coredex](https://modrinth.com/user/Coredex) |
| [More Culling](https://modrinth.com/mod/moreculling) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Skips drawing hidden block faces and other details outside your view. | [fxmorin](https://modrinth.com/user/fxmorin) |
| [Noisium Forked](https://modrinth.com/mod/noisiumforked) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | Speeds up world generation through 26.2. Use only one Noisium variant. | [Coredex](https://modrinth.com/user/Coredex) |
| [Fast Noise](https://modrinth.com/mod/zfastnoise) | ❌ | ❌ | ❌ | ❌ | ✅ | 🟡 | Speeds up terrain generation. Requires ZConfig and replaces Noisium Forked. | [ZenXArch](https://modrinth.com/user/ZenXArch) |
| [Noxesium](https://modrinth.com/mod/noxesium) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Fixes multiplayer bugs and lets compatible servers customize parts of the interface. | [Aeltumn](https://modrinth.com/user/Aeltumn) |
| [Nvidium](https://modrinth.com/mod/nvidium) | ✅ | 🟡 | ✅ | ✅ | 🟡 | 🟡 | Uses NVIDIA mesh shaders to render more chunks. Requires a supported GPU and disables itself with shader packs. | [cortex](https://modrinth.com/user/cortex) |
| [Sodium](https://modrinth.com/mod/sodium) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Replaces the world renderer to improve frame rates and reduce stutter. | [jellysquid3](https://modrinth.com/user/jellysquid3) |
| [ScalableLux](https://modrinth.com/mod/scalablelux) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Speeds up light updates when chunks load or blocks change. | [ishland](https://modrinth.com/user/ishland) |
| [ThreadTweak](https://modrinth.com/mod/threadtweak) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | Adjusts how Minecraft schedules work across CPU threads. | [getchoo](https://modrinth.com/user/getchoo) |

### OptiFine Features

These mods should emulate all if not most of OptiFine's features.

| Name | 1.21.10 | 1.21.11 | 26.1.2 | 26.2 | 26.3 | 26.4.1 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Animatica Refabricated](https://modrinth.com/mod/animaticarefabricated) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Plays OptiFine and MCPatcher texture animations. Replaces the original Animatica. | [Coredex](https://modrinth.com/user/Coredex) |
| [CIT Resewn Continuation](https://modrinth.com/mod/cit-resewn-continuation) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Loads OptiFine and MCPatcher custom item textures and models. Requires Fabric API. | [Thickstick](https://modrinth.com/user/Thickstick) |
| [Capes](https://modrinth.com/mod/capes) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Displays capes from OptiFine, LabyMod and other cape providers. | [caelthecolher](https://modrinth.com/user/caelthecolher) |
| [Continuity](https://modrinth.com/mod/continuity) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Connects textures across adjacent blocks and supports glowing block and item textures. | [peppercode1](https://modrinth.com/user/peppercode1) |
| [Entity Model Features (EMF)](https://modrinth.com/mod/entity-model-features) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Loads custom mob models and animations from OptiFine resource packs. Requires ETF. | [Traben](https://modrinth.com/user/Traben) |
| [Entity Sound Features (ESF)](https://modrinth.com/mod/esf) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Lets packs vary mob sounds using OptiFine-style rules. Requires EMF and ETF. | [Traben](https://modrinth.com/user/Traben) |
| [Entity Texture Features (ETF)](https://modrinth.com/mod/entitytexturefeatures) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds random, custom and glowing textures for mobs and other entities. | [Traben](https://modrinth.com/user/Traben) |
| [Fabrishot](https://modrinth.com/mod/fabrishot) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Captures screenshots at resolutions higher than your game window. | [ramidzkh](https://modrinth.com/user/ramidzkh) |
| [Nuit](https://modrinth.com/mod/nuit) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | Lets resource packs replace the sky with a custom skybox. | [FlashyReese](https://modrinth.com/user/FlashyReese) |
| [Nuit Interop](https://modrinth.com/mod/nuit-interop) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | Extends Nuit to read OptiFine and MCPatcher sky packs. | [FlashyReese](https://modrinth.com/user/FlashyReese) |
| [Skyboxify](https://modrinth.com/mod/skyboxify) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | Loads OptiFine sky packs on 1.21.10. Requires YACL and replaces the Nuit pair. | [lowercasebtw](https://modrinth.com/user/lowercasebtw) |
| [Iris Shaders](https://modrinth.com/mod/iris) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Runs shader packs alongside Sodium, including many packs made for OptiFine. | [coderbot](https://modrinth.com/user/coderbot) |
| [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Makes held torches, dropped items and glowing entities light up their surroundings. | [LambdAurora](https://modrinth.com/user/LambdAurora) |
| [Polytone](https://modrinth.com/mod/polytone) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Lets packs customize biome colors, lightmaps and block sounds. | [MehVahdJukaar](https://modrinth.com/user/MehVahdJukaar) |
| [Logical Zoom](https://modrinth.com/mod/logical-zoom) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Zooms in on distant objects while you hold a key. | [LogicalGeekBoy](https://modrinth.com/user/LogicalGeekBoy) |
| [OptiGUI](https://modrinth.com/mod/optigui) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Lets resource packs change container and menu textures using OptiFine rules. | [opekope2](https://modrinth.com/user/opekope2) |
| [Sodium Extra](https://modrinth.com/mod/sodium-extra) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds controls for animations, particles and other visual effects to Sodium. | [FlashyReese](https://modrinth.com/user/FlashyReese) |

### Utility

These are included to improve the existing features in Minecraft.

| Name | 1.21.10 | 1.21.11 | 26.1.2 | 26.2 | 26.3 | 26.4.1 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Advancements Reloaded](https://modrinth.com/mod/advancements-reloaded) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Expands the advancements screen and lets you search for goals and criteria. | [42atomys](https://modrinth.com/user/42atomys) |
| [Better Statistics Screen](https://modrinth.com/mod/better-stats) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds filters and search to the statistics screen. | [TheCSDev](https://modrinth.com/user/TheCSDev) |
| [Centered Crosshair](https://modrinth.com/mod/centered-crosshair) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Fixes [crosshair misalignment](https://bugs.mojang.com/browse/MC-157252) at the center of the screen. | [JustAlittleWolf](https://modrinth.com/user/JustAlittleWolf) |
| [Language Reload](https://modrinth.com/mod/language-reload) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Switches languages without reloading all resource packs and supports fallback languages. | [Jerozgen](https://modrinth.com/user/Jerozgen) |
| [MixinTrace Reloaded](https://modrinth.com/mod/mixintrace-reloaded) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | Adds mixin details to crash reports. Replaces the original MixinTrace. | [5opka_Slay_Pobeda](https://modrinth.com/user/5opka_Slay_Pobeda) |
| [MixinTrace Unofficial-TT-Port](https://modrinth.com/mod/mixintrace-unofficial-tt-port) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | Adds mixin details to crash reports on 26.x. Use only one MixinTrace build. | [PumpkinXD](https://modrinth.com/user/PumpkinXD) |
| [Mod Menu](https://modrinth.com/mod/modmenu) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Lists installed mods and opens their settings screens when available. | [Prospector](https://modrinth.com/user/Prospector) |
| [NeoToolTipFix](https://modrinth.com/mod/neotooltipfix) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Wraps long tooltips so they stay on screen. Replaces ToolTipFix. | [ngspace](https://modrinth.com/user/ngspace) |
| [No Telemetry](https://modrinth.com/mod/no-telemetry) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Disables Minecraft's built-in telemetry. | [kb1000](https://modrinth.com/user/kb1000) |
| [Not Enough Crashes](https://modrinth.com/mod/notenoughcrashes) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Identifies mods involved in a crash and can return you to the title screen. | [natanfudge](https://modrinth.com/user/natanfudge) |
| [Reese's Sodium Options](https://modrinth.com/mod/reeses-sodium-options) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Organizes Sodium's video settings into compact tabs and groups. | [FlashyReese](https://modrinth.com/user/FlashyReese) |
| [Remove Reloading Screen](https://modrinth.com/mod/rrls) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Reloads resource packs in the background so you can keep using the game. | [dima_dencep](https://modrinth.com/user/dima_dencep) |
| [Resource Packs Fusion (RPF)](https://modrinth.com/mod/rpf) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Combines vanilla item model definitions across packs. If models look wrong, try disabling RPF. | [Danrus110_](https://modrinth.com/user/Danrus110_) |
| [Server Pinger Fixer](https://modrinth.com/mod/serverpingerfixer) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Checks more servers at once when refreshing the multiplayer list. | [JustAlittleWolf](https://modrinth.com/user/JustAlittleWolf) |
| [Your Options Shall Be Respected (YOSBR)](https://modrinth.com/mod/yosbr) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Applies pack defaults without overwriting your existing settings. | [shedaniel](https://modrinth.com/user/shedaniel) |

### Extra Features

Doesn't add new content and/or change the core game mechanics. They just complement the current experience.

| Name | 1.21.10 | 1.21.11 | 26.1.2 | 26.2 | 26.3 | 26.4.1 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Controlling](https://modrinth.com/mod/controlling) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds keybind search and helps you find conflicting shortcuts. | [jaredlll08](https://modrinth.com/user/jaredlll08) |
| [Disable Custom Worlds Advice](https://modrinth.com/mod/dcwa) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | Hides the experimental settings warning when opening custom worlds. | [rdvdev2](https://modrinth.com/user/rdvdev2) |
| [More Chat History](https://modrinth.com/mod/morechathistory) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Keeps more messages available when you scroll back through chat. | [JackFred2](https://modrinth.com/user/JackFred2) |
| [No Chat Reports](https://modrinth.com/mod/no-chat-reports) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Removes chat signatures where the server permits unsigned messages. | [Aizistral](https://modrinth.com/user/Aizistral) |
| [Screencopy](https://modrinth.com/mod/screencopy) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Copies screenshots to the clipboard when you press F2. | [imurx](https://modrinth.com/user/imurx) |
| [ViaFabricPlus](https://modrinth.com/mod/viafabricplus) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Connects to servers running other Minecraft versions. | [FlorianMichael](https://modrinth.com/user/FlorianMichael) |
| [Technopig](https://modrinth.com/mod/technomodel) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Gives any pig named `Technoblade` a crown. | [thecolonel63](https://modrinth.com/user/thecolonel63) |

### Libraries

These are needed for some mods to work properly.

| Name | 1.21.10 | 1.21.11 | 26.1.2 | 26.2 | 26.3 | 26.4.1 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Architectury](https://modrinth.com/mod/architectury-api) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | Supports Better Statistics Screen and TCDCommons on 1.21.10. | [shedaniel](https://modrinth.com/user/shedaniel) |
| [Cloth Config API](https://modrinth.com/mod/cloth-config) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Builds settings screens for mods such as More Culling and Falling Leaves. | [shedaniel](https://modrinth.com/user/shedaniel) |
| [Fabric API](https://modrinth.com/mod/fabric-api) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Provides the Fabric features and events used by most mods in the pack. | [modmuss50](https://modrinth.com/user/modmuss50) |
| [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Runs mods written in Kotlin, including Capes and OptiGUI. | [modmuss50](https://modrinth.com/user/modmuss50) |
| [MatLib](https://modrinth.com/mod/matlib) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Provides the shared code used by Enhanced Block Entities Reloaded. | [Mat0u5](https://modrinth.com/user/Mat0u5) |
| [Forge Config API Port](https://modrinth.com/mod/forge-config-api-port) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Loads Forge-style configuration files for Remove Reloading Screen. | [Fuzs](https://modrinth.com/user/Fuzs) |
| [Searchables](https://modrinth.com/mod/searchables) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Provides the search and filtering tools used by Controlling. | [jaredlll08](https://modrinth.com/user/jaredlll08) |
| [TCDCommons API](https://modrinth.com/mod/tcdcommons) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Provides shared components for Better Statistics Screen. | [TheCSDev](https://modrinth.com/user/TheCSDev) |
| [Text Placeholder API](https://modrinth.com/mod/placeholder-api) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Enables [QuickText formatting](https://placeholders.pb4.eu/user/quicktext/) in Mod Menu descriptions. | [Patbox](https://modrinth.com/user/Patbox) |
| [YetAnotherConfigLib (YACL)](https://modrinth.com/mod/yacl) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | Provides the settings screen for Skyboxify on 1.21.10. | [isxander](https://modrinth.com/user/isxander) |
| [ZConfig](https://modrinth.com/mod/zconfig) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | Configures the optimizations used by Fast Noise. | [ZenXArch](https://modrinth.com/user/ZenXArch) |

### Optional

Fun mods that can be useful, and don't really belong in the core NANO package.

| Name | 1.21.10 | 1.21.11 | 26.1.2 | 26.2 | 26.3 | 26.4.1 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [AppleSkin](https://modrinth.com/mod/appleskin) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Shows food saturation and previews how much hunger a food item restores. | [squeek502](https://modrinth.com/user/squeek502) |
| [CraftPresence](https://modrinth.com/mod/craftpresence) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Customizes the Minecraft activity shown on your Discord profile. Requires UniLib. | [CDAGaming_](https://modrinth.com/user/CDAGaming) |
| [UniLib](https://modrinth.com/mod/unilib) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Provides the shared utilities that CraftPresence needs. | [CDAGaming](https://modrinth.com/user/CDAGaming) |
| [Dark Loading Screen](https://modrinth.com/mod/dark-loading-screen) | ✅ | ✅ | 🟡 | 🟡 | 🟡 | 🟡 | Gives the loading screen a darker background. | [A5b84](https://modrinth.com/user/A5b84) |
| [Falling Leaves](https://modrinth.com/mod/fallingleaves) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds falling leaf particles beneath trees. | [randommcsomethin](https://modrinth.com/user/randommcsomethin) |
| [MidnightControls](https://modrinth.com/mod/midnightcontrols) | ✅ | ✅ | ✅ | ✅ | 🟡 | 🟡 | Adds gamepad support and customizable controls. | [Motschen](https://modrinth.com/user/Motschen) |
| [Presence Footsteps](https://modrinth.com/mod/presence-footsteps) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Changes footstep sounds based on movement and the surface underfoot. | [Sollace](https://modrinth.com/user/Sollace) |
| [Sound Physics Remastered](https://modrinth.com/mod/sound-physics-remastered) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Simulates echoes, distance and sound passing through walls. | [henkelmax](https://modrinth.com/user/henkelmax) |
| [WorldEdit](https://modrinth.com/plugin/worldedit) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Edits large areas using selections, brushes, copy and paste. | [me4502](https://modrinth.com/user/me4502) |

## Proximity Chat & Replay Mods

- It is recommended to choose **either** Flashback **or** Replay Mod for the best experience.

- You can keep [Concurrent Chunk Management Engine (Fabric)](https://modrinth.com/mod/c2me-fabric)
  and [ViaFabricPlus](https://modrinth.com/mod/viafabricplus) with either recorder.

### Replays

| Name | 1.21.10 | 1.21.11 | 26.1.2 | 26.2 | 26.3 | 26.4.1 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Replay Mod](https://modrinth.com/mod/replaymod) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Records gameplay so you can replay it from different camera angles. | [Johni0702](https://modrinth.com/user/Johni0702) |
| [pv-addon-replaymod](https://modrinth.com/mod/pv-addon-replaymod) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Records Plasmo Voice audio in Replay Mod. Requires both mods. | [kpids](https://modrinth.com/user/kpids) |
| [Flashback](https://modrinth.com/mod/flashback) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Records and edits replays with camera keyframes. Includes Simple Voice Chat support. | [Moulberry](https://modrinth.com/user/Moulberry) |
| [pv-addon-flashback](https://modrinth.com/mod/pv-addon-flashback) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Records Plasmo Voice audio in Flashback. Requires both mods. | [Apehum](https://modrinth.com/user/Apehum) |

### Proximity Chat

| Name | 1.21.10 | 1.21.11 | 26.1.2 | 26.2 | 26.3 | 26.4.1 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Plasmo Voice](https://modrinth.com/plugin/plasmo-voice) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Positions nearby players' voices according to their location in the world. | [kpids](https://modrinth.com/user/kpids) |
| [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds proximity chat, push-to-talk and private voice groups. | [henkelmax](https://modrinth.com/user/henkelmax) |

## Experimental Mods

A folder containing alternative/experimental mods (in regard to the modpack) that may be of interest.

| Name | 1.21.10 | 1.21.11 | 26.1.2 | 26.2 | 26.3 | 26.4.1 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Distant Horizons](https://modrinth.com/mod/distanthorizons) | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | Draws distant terrain at lower detail so you can see beyond the normal render distance. <br/><br/>⚠️ [See shader compatibility here](https://gist.github.com/Steveplays28/52db568f297ded527da56dbe6deeec0e). | [jeseibel](https://modrinth.com/user/jeseibel) |
