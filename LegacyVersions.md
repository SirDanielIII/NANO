# NANO for Minecraft 1.16.5 through 1.21.5

#### Modpack Revision: `5.0.0`

#### Fabric Loader: `0.20.1` for all 8 Minecraft versions

[Download NANO](https://github.com/SirDanielIII/NANO/releases/) · [Installation](README.md#how-to-install--use) · [Current mod list](README.md#mod-list) · [Mod downloads](Manifests/Downloads-r5.0.0.md#legacy) · [Revision 4.0.0](Revisions/Revision%204.0.0.md)

All eight legacy downloads end in `-legacy.zip`. If you're playing on 1.21.5, you'd grab `NANO-1.21.5-r5.0.0-legacy.zip`.

<a name="archive-notes"></a>

#### Quick Note

If you're updating from [r4.0.0](Revisions/Revision%204.0.0.md), move your old mods out of the `mods` folder first.
We've replaced a few mods, and the new ones don't always play nicely with the originals.

<details>
<summary>Which mods work together on my version of Minecraft?</summary>

- **1.17.1** — The file named `soundphysics` is actually [Sound Physics Remastered](https://www.curseforge.com/minecraft/mc-mods/sound-physics-remastered/files/3804238). Don't install the original Sound Physics alongside it.
- **1.19.4** — You don't need ZConfig for Fast Noise on this version. CIT Resewn also comes with its own defaults.
- **1.20.6 through 1.21.5** — NANO already includes Noisiumed, so leave out Noisium, Noisium Forked and Fast Noise.
- **1.20.6** — Keep the versions of Sodium, Indium, Iris and Sodium Extra that come with NANO. Polytone conflicts with Sodium, and Nvidium still needs an older version of Sodium.
- **1.21.1** — Sodium now does what Indium used to do, so you can leave Indium out. If you update Nuit, update Nuit Interop too. Nvidium is waiting for support for the bundled Sodium build.
- **1.21.4 and 1.21.5** — Stick with MixinTrace Reloaded. Fabric sees it and the original MixinTrace as the same mod.
- **1.21.5** — For OptiFine skies, you'll need both Nuit and Nuit Interop Continued. If you're using Enhanced Block Entities Reloaded, keep MatLib too.

</details>

<details>
<summary>Why are some mods missing?</summary>

- **1.16.5** — The available Searchables files aren't compatible. Controlling doesn't need it on this version.

- **1.18.2 and earlier** — Earlier NANO tests crashed with Not Enough Crashes, and with Memory Leak Fix on 1.17.1 and 1.18.2. Those mods are still left out.
- **1.17.1** — C2ME and Technopig are still left out after crashes in earlier NANO tests.
- **1.18.2** — Sound Physics could leave you with no sound at all.
- **1.19.4** — The copy of Polytone in r4.0.0 was for Forge on Minecraft 1.19.2.
- **1.20.6 and later** — [Starlight development ended after 1.20.4](https://gist.github.com/Spottedleaf/6cc1acdd03a9b7ac34699bf5e8f1b85c).
- **1.21.1** — Remove Reloading Screen is still left out after crashes in earlier NANO tests. The [published fix](https://github.com/dima-dencep/rrls/issues/232) addresses a different combination of mods.
- **1.21.4** — [ScalableLux](https://modrinth.com/mod/scalablelux) speeds up lighting. Scalable Cat's Force, which came with r4.0.0, is an unrelated Scala library.
- **1.21.4 and 1.21.5** — [CIT Resewn Continuation](https://modrinth.com/mod/cit-resewn-continuation) skips both versions. The [other fork](https://modrinth.com/mod/cit-resewn-fork) lists them, but the files require different versions of Minecraft. We're using CitFancy on 1.21.4. It relies on parts of Minecraft's item renderer that changed in 1.21.5.

</details>

<details>
<summary>Where can I find the exact files NANO uses?</summary>

The [download list](Manifests/Downloads-r5.0.0.md#legacy) has links for each Minecraft version, including the files for Capes and Audio Output.

On **1.20.6**, NANO still uses the same files for Memory Leak Fix and AdvancementInfo as r4.0.0, even though Modrinth only lists them up to 1.20.4.
[CIT Resewn for 1.20.6](Manifests/Downloads-r5.0.0.md#minecraft-1206) comes from the original NANO ZIP.

</details>

## Mod List

`✅ → Included` `🟡 → Awaiting Update` `❌ → Not Included`

You'll find the [Optional](#optional) and [Proximity Chat & Replay](#proximity-chat--replay-mods) mods in separate folders. On 1.21.1, 1.21.4 and 1.21.5, you'll also find Distant Horizons in [Experimental](#experimental-mods).

[Performance](#performance) · [OptiFine Features](#optifine-features) · [Utility](#utility) · [Extra Features](#extra-features) · [Libraries](#libraries) · [Optional](#optional) · [Replays](#replays) · [Proximity Chat](#proximity-chat) · [Experimental Mods](#experimental-mods)

### Performance

These mods aim towards making your FPS go brrrr.

| Name | 1.16.5 | 1.17.1 | 1.18.2 | 1.19.4 | 1.20.6 | 1.21.1 | 1.21.4 | 1.21.5 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [BadOptimizations](https://modrinth.com/mod/badoptimizations) | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | Reduces repeated calculations during play. | [thosea](https://modrinth.com/user/thosea) |
| [Concurrent Chunk Management Engine (C2ME)](https://modrinth.com/mod/c2me-fabric) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Loads, generates and saves chunks in parallel. | [ishland](https://modrinth.com/user/ishland) |
| [Enhanced Block Entities](https://modrinth.com/mod/ebe) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | Speeds up rendering for block entities such as chests and signs. | [FoundationGames](https://modrinth.com/user/FoundationGames) |
| [Enhanced Block Entities Reloaded](https://modrinth.com/mod/ebe-reloaded) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | Speeds up rendering for chests, signs and other block entities. Requires MatLib and replaces the original EBE. | [Mat0u5](https://modrinth.com/user/Mat0u5) |
| [Entity Culling](https://modrinth.com/mod/entityculling) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Skips drawing mobs and block entities hidden behind walls. | [tr7zw](https://modrinth.com/user/tr7zw) |
| [Hydrogen](https://modrinth.com/mod/hydrogen) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Reduces memory use in modded games. | [jellysquid3](https://modrinth.com/user/jellysquid3) |
| [FerriteCore](https://modrinth.com/mod/ferrite-core) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Reduces the memory Minecraft uses to store block states and models. | [malte0811](https://modrinth.com/user/malte0811) |
| [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Batches drawing commands for the HUD, particles and other frequently drawn elements. | [RaphiMC](https://modrinth.com/user/RaphiMC) |
| [ImmediatelyFast Backport](https://modrinth.com/mod/immediatelyfast-backport) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Batches rendering work for the HUD and other on-screen elements. | [assemblycsharp](https://modrinth.com/user/assemblycsharp) |
| [Indium](https://modrinth.com/mod/indium) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | Adds Fabric Rendering API support to older Sodium builds. Incompatible with Sodium 0.6 and later. | [comp500](https://modrinth.com/user/comp500) |
| [Krypton](https://modrinth.com/mod/krypton) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Reduces the work needed to send and receive network packets. | [astei](https://modrinth.com/user/astei) |
| [LazyDFU](https://modrinth.com/mod/lazydfu) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | Shortens startup by delaying the code that upgrades old world data. | [astei](https://modrinth.com/user/astei) |
| [Lithium](https://modrinth.com/mod/lithium) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Speeds up game logic such as mob AI, collisions and block updates. | [jellysquid3](https://modrinth.com/user/jellysquid3) |
| [Memory Leak Fix](https://modrinth.com/mod/memoryleakfix) | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | Fixes memory leaks that can build up during play. | [fxmorin](https://modrinth.com/user/fxmorin) |
| [ModernFix](https://modrinth.com/mod/modernfix) | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | Speeds up startup, reduces memory use and fixes bugs in modded Minecraft. | [embeddedt](https://modrinth.com/user/embeddedt) |
| [ModernFix-mVUS](https://modrinth.com/mod/modernfix-mvus) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | Brings ModernFix’s startup and memory improvements to 1.21.5. Use only one ModernFix build. | [Coredex](https://modrinth.com/user/Coredex) |
| [More Culling](https://modrinth.com/mod/moreculling) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Skips drawing hidden block faces and other details outside your view. | [fxmorin](https://modrinth.com/user/fxmorin) |
| [MoreCulling + Noisium Backport](https://modrinth.com/mod/moreculling-noisium-backport) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Skips drawing the sides of blocks you can't see and speeds up terrain generation. | [assemblycsharp](https://modrinth.com/user/assemblycsharp) |
| [Noisiumed](https://modrinth.com/mod/noisiumed) | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | Speeds up terrain generation in singleplayer. Replaces the original Noisium. | [imbavirus](https://modrinth.com/user/imbavirus) |
| [Fast Noise](https://modrinth.com/mod/zfastnoise) | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | Speeds up terrain generation on 1.19.4. Do not combine with Noisium. | [ZenXArch](https://modrinth.com/user/ZenXArch) |
| [Nvidium](https://modrinth.com/mod/nvidium) | ❌ | ❌ | ❌ | ✅ | ❌ | 🟡 | ❌ | ❌ | Uses NVIDIA mesh shaders to render more chunks. Requires a supported GPU and disables itself with shader packs. | [cortex](https://modrinth.com/user/cortex) |
| [Noxesium](https://modrinth.com/mod/noxesium) | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | Fixes multiplayer bugs and lets compatible servers customize parts of the interface. | [Aeltumn](https://modrinth.com/user/Aeltumn) |
| [Sodium](https://modrinth.com/mod/sodium) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Replaces the world renderer to improve frame rates and reduce stutter. | [jellysquid3](https://modrinth.com/user/jellysquid3) |
| [Phosphor](https://modrinth.com/mod/phosphor) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Speeds up Minecraft's lighting calculations on 1.16.5. | [jellysquid3](https://modrinth.com/user/jellysquid3) |
| [Starlight](https://modrinth.com/mod/starlight) | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | Replaces the lighting engine to speed up light updates and fix lighting errors. | [spottedleaf](https://modrinth.com/user/spottedleaf) |
| [ScalableLux](https://modrinth.com/mod/scalablelux) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | Speeds up light updates when chunks load or blocks change. | [ishland](https://modrinth.com/user/ishland) |
| [Smooth Boot (Fabric)](https://modrinth.com/mod/smoothboot-fabric) | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | Adjusts how Minecraft shares CPU time between tasks during startup. | [UltimateBoomer](https://modrinth.com/user/UltimateBoomer) |
| [ThreadTweak](https://modrinth.com/mod/threadtweak) | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | Adjusts how Minecraft schedules work across CPU threads. | [getchoo](https://modrinth.com/user/getchoo) |

**Using Nvidium on 1.19.4?** You'll need an NVIDIA graphics card that supports mesh shaders. Nvidium turns itself off when you use shaders. If Minecraft keeps crashing, try removing Nvidium.

### OptiFine Features

These mods should emulate all if not most of OptiFine's features.

| Name | 1.16.5 | 1.17.1 | 1.18.2 | 1.19.4 | 1.20.6 | 1.21.1 | 1.21.4 | 1.21.5 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Animatica](https://modrinth.com/mod/animatica) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Plays custom texture animations from OptiFine and MCPatcher packs. | [FoundationGames](https://modrinth.com/user/FoundationGames) |
| [Capes](https://modrinth.com/mod/capes) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Displays capes from OptiFine, LabyMod and other cape providers. | [caelthecolher](https://modrinth.com/user/caelthecolher) |
| [CIT Resewn](https://modrinth.com/mod/cit-resewn) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | Lets packs change item textures based on rules such as an item's name. | [shsupercm](https://modrinth.com/user/shsupercm) |
| [CitFancy](https://modrinth.com/mod/citfancy) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | Loads OptiFine custom item textures. Some advanced rules may be missing. Leave out CIT Resewn. | [TigreSoto1](https://modrinth.com/user/TigreSoto1) |
| [Continuity](https://modrinth.com/mod/continuity) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Connects textures across adjacent blocks and supports glowing block and item textures. | [peppercode1](https://modrinth.com/user/peppercode1) |
| [Entity Model Features (EMF)](https://modrinth.com/mod/entity-model-features) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Loads custom mob models and animations from OptiFine resource packs. | [Traben](https://modrinth.com/user/Traben) |
| [Entity Sound Features (ESF)](https://modrinth.com/mod/esf) | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | Lets packs vary mob sounds using OptiFine-style rules. | [Traben](https://modrinth.com/user/Traben) |
| [Entity Texture Features (ETF)](https://modrinth.com/mod/entitytexturefeatures) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds random, custom and glowing textures for mobs and other entities. | [Traben](https://modrinth.com/user/Traben) |
| [Fabrishot](https://modrinth.com/mod/fabrishot) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Captures screenshots at resolutions higher than your game window. | [ramidzkh](https://modrinth.com/user/ramidzkh) |
| [Nuit](https://modrinth.com/mod/nuit) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Lets resource packs replace the sky with a custom skybox. | [FlashyReese](https://modrinth.com/user/FlashyReese) |
| [Nuit Interop](https://modrinth.com/mod/nuit-interop) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | Extends Nuit to read OptiFine and MCPatcher sky packs. | [FlashyReese](https://modrinth.com/user/FlashyReese) |
| [Nuit Interop Continued](https://modrinth.com/mod/nuit-interop-continued) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | Loads OptiFine and MCPatcher skies in Nuit on 1.21.5. Replaces Nuit Interop. | [ar_tyyuu](https://modrinth.com/user/ar_tyyuu) |
| [Iris Shaders](https://modrinth.com/mod/iris) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Runs shader packs alongside Sodium, including many packs made for OptiFine. | [coderbot](https://modrinth.com/user/coderbot) |
| [RyoamicLights](https://modrinth.com/mod/ryoamiclights) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | Lights up nearby blocks when you hold a torch. Requires ObsidianUI. | [thinkingstudio](https://modrinth.com/organization/thinkingstudio) |
| [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | Makes held torches, dropped items and glowing entities light up their surroundings. | [LambdAurora](https://modrinth.com/user/LambdAurora) |
| [Colormatic](https://modrinth.com/mod/colormatic) | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Lets resource packs change block and biome colors. | [kvverti](https://modrinth.com/user/kvverti) |
| [Polytone](https://modrinth.com/mod/polytone) | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | Lets packs customize biome colors, lightmaps and block sounds. | [MehVahdJukaar](https://modrinth.com/user/MehVahdJukaar) |
| [Ok Zoomer](https://modrinth.com/mod/ok-zoomer) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Adds a zoom key with adjustable magnification and transitions. | [Ennui](https://modrinth.com/user/Ennui) |
| [Logical Zoom](https://modrinth.com/mod/logical-zoom) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Zooms in on distant objects while you hold a key. | [LogicalGeekBoy](https://modrinth.com/user/LogicalGeekBoy) |
| [OptiGUI](https://modrinth.com/mod/optigui) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Lets resource packs change container and menu textures using OptiFine rules. | [opekope2](https://modrinth.com/user/opekope2) |
| [Sodium Extra](https://modrinth.com/mod/sodium-extra) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds controls for animations, particles and other visual effects to Sodium. | [FlashyReese](https://modrinth.com/user/FlashyReese) |

### Utility

These are included to improve the existing features in Minecraft.

| Name | 1.16.5 | 1.17.1 | 1.18.2 | 1.19.4 | 1.20.6 | 1.21.1 | 1.21.4 | 1.21.5 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [AdvancementInfo](https://modrinth.com/mod/advancementinfo) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | Shows which requirements you still need to complete for an advancement. | [Giselbaer](https://modrinth.com/user/Giselbaer) |
| [Advancements Reloaded](https://modrinth.com/mod/advancements-reloaded) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | Expands the advancements screen and lets you search for goals and criteria. | [42atomys](https://modrinth.com/user/42atomys) |
| [Audio Output](https://www.curseforge.com/minecraft/mc-mods/audio-output) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Switches audio output devices without restarting Minecraft. | [maximumgame](https://www.curseforge.com/members/maximumgame) |
| [Better Statistics Screen](https://modrinth.com/mod/better-stats) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds filters and search to the statistics screen. | [TheCSDev](https://modrinth.com/user/TheCSDev) |
| [Centered Crosshair](https://modrinth.com/mod/centered-crosshair) | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | Fixes [crosshair misalignment](https://bugs.mojang.com/browse/MC-157252) at the center of the screen. | [JustAlittleWolf](https://modrinth.com/user/JustAlittleWolf) |
| [Language Reload](https://modrinth.com/mod/language-reload) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Switches languages without reloading all resource packs and supports fallback languages. | [Jerozgen](https://modrinth.com/user/Jerozgen) |
| [MixinTrace](https://modrinth.com/mod/mixintrace) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | Lists the mixins involved in a crash to help diagnose mod conflicts. | [comp500](https://modrinth.com/user/comp500) |
| [MixinTrace Reloaded](https://modrinth.com/mod/mixintrace-reloaded) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | Adds mixin details to crash reports. Replaces the original MixinTrace. | [5opka_Slay_Pobeda](https://modrinth.com/user/5opka_Slay_Pobeda) |
| [Mod Menu](https://modrinth.com/mod/modmenu) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Lists installed mods and opens their settings screens when available. | [Prospector](https://modrinth.com/user/Prospector) |
| [No Telemetry](https://modrinth.com/mod/no-telemetry) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Disables Minecraft's built-in telemetry. | [kb1000](https://modrinth.com/user/kb1000) |
| [Not Enough Crashes](https://modrinth.com/mod/notenoughcrashes) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ | Identifies mods involved in a crash and can return you to the title screen. | [natanfudge](https://modrinth.com/user/natanfudge) |
| [Reese's Sodium Options](https://modrinth.com/mod/reeses-sodium-options) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Organizes Sodium's video settings into compact tabs and groups. | [FlashyReese](https://modrinth.com/user/FlashyReese) |
| [Remove Reloading Screen](https://modrinth.com/mod/rrls) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | Reloads resource packs in the background so you can keep using the game. | [dima_dencep](https://modrinth.com/user/dima_dencep) |
| [Rp Vanilla CIT Fix](https://modrinth.com/mod/rp-vanilla-cit-fix) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | Fixes item model rules in vanilla resource packs. Requires YACL. | [danrus110](https://modrinth.com/user/danrus110) |
| [fast-ip-ping](https://modrinth.com/mod/fast-ip-ping) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Skips reverse DNS lookups when pinging servers by IP address. | [fallen-breath](https://modrinth.com/user/fallen-breath) |
| [Server Pinger Fixer](https://modrinth.com/mod/serverpingerfixer) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Checks more servers at once when refreshing the multiplayer list. | [JustAlittleWolf](https://modrinth.com/user/JustAlittleWolf) |
| [ToolTipFix](https://modrinth.com/mod/tooltipfix) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | Wraps long tooltips to keep them on screen. | [kyrptonaught](https://modrinth.com/user/kyrptonaught) |
| [Your Options Shall Be Respected (YOSBR)](https://modrinth.com/mod/yosbr) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Applies pack defaults without overwriting your existing settings. | [shedaniel](https://modrinth.com/user/shedaniel) |

### Extra Features

Doesn't add new content and/or change the core game mechanics. They just complement the current experience.

| Name | 1.16.5 | 1.17.1 | 1.18.2 | 1.19.4 | 1.20.6 | 1.21.1 | 1.21.4 | 1.21.5 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Controlling](https://modrinth.com/mod/controlling) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds keybind search and helps you find conflicting shortcuts. | [jaredlll08](https://modrinth.com/user/jaredlll08) |
| [Disable Custom Worlds Advice](https://modrinth.com/mod/dcwa) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Hides the experimental settings warning when opening custom worlds. | [rdvdev2](https://modrinth.com/user/rdvdev2) |
| [More Chat History](https://modrinth.com/mod/morechathistory) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Keeps more messages available when you scroll back through chat. | [JackFred2](https://modrinth.com/user/JackFred2) |
| [No Chat Reports](https://modrinth.com/mod/no-chat-reports) | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | Removes chat signatures where the server permits unsigned messages. | [Aizistral](https://modrinth.com/user/Aizistral) |
| [ObsidianUI](https://modrinth.com/mod/obsidianui) | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | Provides the interface components used by RyoamicLights. | [thinkingstudio](https://modrinth.com/organization/thinkingstudio) |
| [Screenshot to Clipboard](https://modrinth.com/mod/screenshot-to-clipboard) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Copies screenshots to the clipboard as you take them. | [comp500](https://modrinth.com/user/comp500) |
| [Screencopy](https://modrinth.com/mod/screencopy) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | Copies screenshots to the clipboard when you press F2. | [imurx](https://modrinth.com/user/imurx) |
| [ScreenshotToClipboard](https://modrinth.com/mod/screenshottoclipboard) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | Copies screenshots to the clipboard on 1.21.5. Use only one clipboard mod. | [MisoPy](https://modrinth.com/user/MisoPy) |
| [ViaFabricPlus](https://modrinth.com/mod/viafabricplus) | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | Connects to servers running other Minecraft versions. | [FlorianMichael](https://modrinth.com/user/FlorianMichael) |
| [Technopig](https://modrinth.com/mod/technomodel) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Gives any pig named `Technoblade` a crown. | [thecolonel63](https://modrinth.com/user/thecolonel63) |

On **1.21.5**, using [Screencopy with Fabrishot](https://github.com/ImUrX/screencopy/issues/16) can crash Minecraft on startup. The fix is only available for 1.21.6 and up, so we're using [ScreenshotToClipboard by MisoPy](https://modrinth.com/mod/screenshottoclipboard) on 1.21.5.

### Libraries

These are needed for some mods to work properly.

| Name | 1.16.5 | 1.17.1 | 1.18.2 | 1.19.4 | 1.20.6 | 1.21.1 | 1.21.4 | 1.21.5 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Cloth Config API](https://modrinth.com/mod/cloth-config) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Builds settings screens for mods such as More Culling and Falling Leaves. | [shedaniel](https://modrinth.com/user/shedaniel) |
| [Fabric API](https://modrinth.com/mod/fabric-api) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Provides the Fabric features and events used by most mods in the pack. | [modmuss50](https://modrinth.com/user/modmuss50) |
| [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Runs mods written in Kotlin, including Capes and OptiGUI. | [modmuss50](https://modrinth.com/user/modmuss50) |
| [MatLib](https://modrinth.com/mod/matlib) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | Provides the shared code used by Enhanced Block Entities Reloaded. | [Mat0u5](https://modrinth.com/user/Mat0u5) |
| [Forge Config API Port](https://modrinth.com/mod/forge-config-api-port) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | Loads Forge-style configuration files for Remove Reloading Screen. | [Fuzs](https://modrinth.com/user/Fuzs) |
| [Searchables](https://modrinth.com/mod/searchables) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Provides the search and filtering tools used by Controlling. | [jaredlll08](https://modrinth.com/user/jaredlll08) |
| [Sodium Options API](https://modrinth.com/mod/sodium-options-api) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | Lets add-ons put their own settings in Sodium's video options. | [Txni](https://modrinth.com/user/Txni) |
| [TCDCommons API](https://modrinth.com/mod/tcdcommons) | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | Provides shared components for Better Statistics Screen. | [TheCSDev](https://modrinth.com/user/TheCSDev) |
| [Text Placeholder API](https://modrinth.com/mod/placeholder-api) | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | Enables [QuickText formatting](https://placeholders.pb4.eu/user/quicktext/) in Mod Menu descriptions. | [Patbox](https://modrinth.com/user/Patbox) |
| [YetAnotherConfigLib (YACL)](https://modrinth.com/mod/yacl) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | Provides the settings screen for Rp Vanilla CIT Fix. | [isxander](https://modrinth.com/user/isxander) |

### Optional

Fun mods that can be useful, and don't really belong in the core NANO package.

| Name | 1.16.5 | 1.17.1 | 1.18.2 | 1.19.4 | 1.20.6 | 1.21.1 | 1.21.4 | 1.21.5 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [AppleSkin](https://modrinth.com/mod/appleskin) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Shows food saturation and previews how much hunger a food item restores. | [squeek502](https://modrinth.com/user/squeek502) |
| [CraftPresence](https://modrinth.com/mod/craftpresence) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Customizes the Minecraft activity shown on your Discord profile. Requires UniLib. | [CDAGaming_](https://modrinth.com/user/CDAGaming) |
| [UniLib](https://modrinth.com/mod/unilib) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Provides the shared utilities that CraftPresence needs. | [CDAGaming](https://modrinth.com/user/CDAGaming) |
| [Dark Loading Screen](https://modrinth.com/mod/dark-loading-screen) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Gives the loading screen a darker background. | [A5b84](https://modrinth.com/user/A5b84) |
| [Falling Leaves](https://modrinth.com/mod/fallingleaves) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds falling leaf particles beneath trees. | [randommcsomethin](https://modrinth.com/user/randommcsomethin) |
| [LambdaControls](https://modrinth.com/mod/lambdacontrols) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Adds gamepad controls to older versions of Minecraft. | [LambdAurora](https://modrinth.com/user/LambdAurora) |
| [MidnightControls](https://modrinth.com/mod/midnightcontrols) | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds gamepad support and customizable controls. | [Motschen](https://modrinth.com/user/Motschen) |
| [Presence Footsteps](https://modrinth.com/mod/presence-footsteps) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Changes footstep sounds based on movement and the surface underfoot. | [Sollace](https://modrinth.com/user/Sollace) |
| [Sound Physics Remastered](https://modrinth.com/mod/sound-physics-remastered) | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | Simulates echoes, distance and sound passing through walls. | [henkelmax](https://modrinth.com/user/henkelmax) |
| [WorldEdit](https://modrinth.com/plugin/worldedit) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Edits large areas using selections, brushes, copy and paste. | [me4502](https://modrinth.com/user/me4502) |

If you're using LambdaControls on **1.16.5 or 1.17.1**, it might not pick up your DualSense controller.

## Proximity Chat & Replay Mods

### Replays

I'd pick either **Replay Mod** or **Flashback**.

[C2ME](https://modrinth.com/mod/c2me-fabric) and [ViaFabricPlus](https://modrinth.com/mod/viafabricplus) work just fine together. You can keep both with either recorder.

On **1.21.1 and 1.21.5**, use the bundled Replay Mod build. Newer builds can crash when joining a world with ViaFabricPlus. A [similar upstream report](https://github.com/ReplayMod/ReplayMod/issues/1169) describes the same packet registry error.

You only need the `pv-addon` if you want to record **Plasmo Voice**. Grab it from the same folder as your replay mod.

- On **1.20.6**, you can still record gameplay, but there's no Plasmo Voice add-on for Replay Mod.
- On **1.21.5**, if you're using Replay Mod, stick with the copy of `pv-addon-replaymod` that comes with NANO.

| Name | 1.16.5 | 1.17.1 | 1.18.2 | 1.19.4 | 1.20.6 | 1.21.1 | 1.21.4 | 1.21.5 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Replay Mod](https://modrinth.com/mod/replaymod) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Records gameplay so you can replay it from different camera angles. | [Johni0702](https://modrinth.com/user/Johni0702) |
| [pv-addon-replaymod](https://modrinth.com/mod/pv-addon-replaymod) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | Records Plasmo Voice audio in Replay Mod. Requires both mods. | [kpids](https://modrinth.com/user/kpids) |
| [Flashback](https://modrinth.com/mod/flashback) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | Records and edits replays with camera keyframes. Includes Simple Voice Chat support. | [Moulberry](https://modrinth.com/user/Moulberry) |
| [pv-addon-flashback](https://modrinth.com/mod/pv-addon-flashback) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | Records Plasmo Voice audio in Flashback. Requires both mods. | [Apehum](https://modrinth.com/user/Apehum) |

### Proximity Chat

Pick the voice chat mod your server uses. On **1.21.4 and 1.21.5**, keep the bundled Simple Voice Chat build if you're using Sound Physics Remastered.

| Name | 1.16.5 | 1.17.1 | 1.18.2 | 1.19.4 | 1.20.6 | 1.21.1 | 1.21.4 | 1.21.5 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Plasmo Voice](https://modrinth.com/plugin/plasmo-voice) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Positions nearby players' voices according to their location in the world. | [kpids](https://modrinth.com/user/kpids) |
| [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Adds proximity chat, push-to-talk and private voice groups. | [henkelmax](https://modrinth.com/user/henkelmax) |

## Experimental Mods

A folder containing alternative/experimental mods (in regard to the modpack) that may be of interest.

On **1.20.6 and earlier**, Distant Horizons doesn't work with the versions of Iris that come with NANO.

| Name | 1.16.5 | 1.17.1 | 1.18.2 | 1.19.4 | 1.20.6 | 1.21.1 | 1.21.4 | 1.21.5 | Description | Author |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Distant Horizons](https://modrinth.com/mod/distanthorizons) | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | Draws distant terrain at lower detail so you can see beyond the normal render distance. <br/><br/>⚠️ [See shader compatibility here](https://gist.github.com/Steveplays28/52db568f297ded527da56dbe6deeec0e). | [jeseibel](https://modrinth.com/user/jeseibel) |
