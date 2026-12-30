# Illumina ReLIT

![Illumina ReLIT](pictures/header.png)

*A fan-made remaster of Sudeki (2004)*

Illumina ReLIT brings Sudeki to modern PCs. It draws the game with a new renderer, fixes bugs players have been running into for years, and opens the game up for modding. The story, fights, prices and rewards are the original's.

**[Download the installer](../../releases/latest)** | **[Trailer](https://youtu.be/qswppqBlvvI)**

This page is for downloads. It does not contain the source code.

| Original | Illumina ReLIT |
|---|---|
| ![Harbour, original](pictures/harbour_before.jpg) | ![Harbour, Illumina ReLIT](pictures/harbour_after.jpg) |
| ![Waterfall, original](pictures/waterfall_before.jpg) | ![Waterfall, Illumina ReLIT](pictures/waterfall_after.jpg) |

## What you get

### Graphics

- A new Direct3D 11 renderer with four presets, from Original to Extreme. The launcher suggests the one that suits your PC.
- Optional ray tracing: sun shadows, ambient occlusion, global illumination, sun shafts, and light from lamps, torches and fires.
- Skies with drifting clouds, storms and shooting stars. A sea with waves, and new rivers and waterfalls.
- Surface relief, metal reflections, HDR rendering, anti-aliasing up to 8x and render resolution up to 200 %.
- Plants that sway in the wind, falling cherry petals, fireflies, and footprints in the snow.

### Playing

- Widescreen without a stretched picture, and an unlimited frame rate or a limit of your choice.
- A steadier camera with zoom and tilt, and a first-person view for walking, talking and fighting.
- Doors load in about a third of a second instead of two to four.
- Sound for stereo, 5.1 and 7.1: walls muffle, caves echo, and a headphone mode gives 3D sound.
- A new HUD and options menu. Many changes, including the HUD, the camera and the fast loading, can be set back to the original.
- 125 places to sit down, with their own animations for Tal, Ailish, Buki and Elco.
- A photo mode with a free camera, depth of field, filters and a scene editor with more than 200 characters and monsters.

### Fixes

- Buki no longer falls through the climbing wall in the Temple of Mo.
- Tilly no longer stands still on the way to New Brightwater.
- Saves no longer turn into a "Damaged Game" on some disks.
- Ladders, the camera and gamepad aiming work properly at high frame rates.
- Many more are in the release notes, which come with the mod.

### Modding

- Mods are folders or .zip files. Turn them on and sort them in the launcher.
- The Modding Suite shows every asset of the game and turns your changes into a mod: textures, models, animations, sounds, texts, balancing, quests, characters and whole levels.
- TexMod is no longer needed: the launcher converts .tpf packages into ordinary mods.
- It comes with a Blender add-on, eight templates, six example mods and a guide in six languages.

## Requirements

- Sudeki for PC, from Steam or GOG. The game is not included.
- Windows 10 or 11, 64-bit
- A graphics card with Direct3D 11. Ray tracing also needs a card that supports it (DirectX Raytracing).
- About 300 MB of disk space, more with the example mods

## Installation

1. Download `Illumina_ReLIT_Setup_<version>.exe` from [Releases](../../releases/latest) and run it. It finds Sudeki by itself, or you choose the folder.
2. Tick the example mods if you want to try them.
3. Start the game with the shortcut **Sudeki - Illumina ReLIT**, or from the launcher.

The installer has no code signature, so Windows may warn about an unknown publisher. The SHA-256 of each version is in its release text, if you want to check your download.

**Updating:** run the new installer over the old version. Your settings and mods stay.

**Uninstalling:** use "Uninstall Illumina ReLIT" in the start menu. It asks what to do with your mods and settings.

I recommend a copy of your saves before you start. They are in `%APPDATA%\Sudeki\Save`.

## Languages

English, French, German, Spanish, Italian and Russian. For the game's own texts and voices in Russian you need a Russian language mod.

## Known issues

Two reported bugs late in the story have not been looked into yet: the Wyrm generals missing in the second assault, and faults in the final battle.

**Found a bug?** Please open an issue and write what happened and where, your graphics card, and attach `Illumina ReLIT\out\logs\illumina_relit_mod.log` from your Sudeki folder.

## Use of AI

AI (Claude by Anthropic) wrote most of the code and helped create things like the example mods, comparison shots, trailers and this page. Everything was made at my precise direction, over several months of work. The spoken lines in the example mod Arena of Sol are text to speech (Kokoro).

## Licence and credits

Made by SupremeVoid. Free of charge, not to be sold or uploaded elsewhere: see [LICENSE.txt](LICENSE.txt). The works of others keep their own licences, which are installed with the mod in the folder `licenses`:

Dear ImGui, imgui-node-editor, Zstandard, miniaudio, stb_vorbis, Inter, JetBrains Mono, Proggy fonts, [Cloud Lab](https://github.com/lovisdotio/cloud-lab) by Lovis Odin, AMD FidelityFX CAS, NVIDIA FXAA, and the KEMAR HRTF measurements by Bill Gardner and Keith Martin (MIT Media Laboratory). The music in the example mod Snowfall 2026 is ["Cheerful Christmas Time"](https://opengameart.org/content/cheerful-christmas-time) by Tarush Singhal (CC0).

*Illumina ReLIT is an unofficial, fan-made modification. It is not affiliated with, sponsored by or endorsed by Climax, Microsoft or any other developer, publisher or rights holder of Sudeki, nor by Valve or GOG. Sudeki, its characters, names, pictures and sounds belong to their owners.*
