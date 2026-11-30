# Prince of Persia: The Sands of Time – PC fixes

Brings the PC (GOG) release of *Prince of Persia: The Sands of Time* closer to the
original Xbox version, without touching any game files.

The fixes are a single drop-in `dx.dll` that sits between the game and Direct3D 9.
Downloads are on the [Releases](https://github.com/frankyfife/popsot-fixes/releases) page.

## What's new

**1.1.1**
* **Display scaling:** if the game is already DPI aware, for example through the
  compatibility setting "Override high DPI scaling behavior", it is left as it is and
  `popfix.log` says so ("already DPI aware") instead of a line that read as if the fix had set it.

**1.1.0**
* **Settings program** `popfix_config.exe`: every option of `popfix.ini` in one window,
  with presets and a backup of the INI.
* **HDR correction:** with Windows' HDR mode on, the game's SDR picture gets the dark tones
  of a gamma 2.2 display and its own white level (`[video] hdr_white`, default 200 nits)
  instead of Windows' sRGB curve at the SDR content brightness, where light sources glared.
* **Invert the camera** left / right and up / down (`[controller] invert_x` / `invert_y`);
  the game's own option only has left / right.
* **Display scaling:** with Windows' display scaling above 100 % the game's window was
  enlarged past the screen edges, cutting off the HUD and moving the menus off centre. The
  game now ignores the scaling (`[ui] dpi_aware`).
* `popfix.log` is written new on every start (the previous one is `popfix.old.log`) and
  notes the window size, monitor and DPI.
* License: GNU GPL v3 or later.

**1.0.2**
* README: overview of the changes per version.

**1.0.1**
* Free camera in the main menu: the menus ignore the controller while it is on, so
  X / B only store the camera (B used to leave the menu as well); its keys only count
  in the game window.
* Cheats no longer write into freed memory while the main menu is shown.
* Alt+Tab / display reset no longer leaves references to freed textures (possible
  crash).
* Videos: a replacement picture is only copied into a texture large enough for it.
* README: table of all keys, corrected controller table, value ranges of the settings.

**1.0.0** – first release, with the latest additions:
* **Water waves at the Xbox's 30 Hz:** the wave simulation is stepped 30 times a
  second at any frame rate, as on the Xbox, so the surface keeps moving at 60 fps
  and above instead of going flat (`[water] step_rate`, Shift+F10 compares).
* **Optional Xbox layout** for shoulder buttons and triggers (`[controller]
  layout=xbox`).
* **Texture pack: only the HUD by default** (`[textures] only`).
* `build.bat` finds any Visual Studio 2022+ installation.

## What it does

### Water that looks like the Xbox version
The PC port renders water with the same wave simulation and the same shaders as the
Xbox version, but three things made it look flat, milky and blocky:

| Problem on PC | Cause | Fix |
|---|---|---|
| Blocky, pixelated view through the water (and blocky motion blur / glow) at modern resolutions | Post effects are built from fixed 512×512 render targets and scaled back to the screen with point sampling | Full-screen downsamples get a full-resolution copy that is used instead; processed effect buffers are upscaled with linear filtering |
| Barely visible light refraction | The port lowered the refraction depth scale (`ZOFFSET`/`ZMAX` = 1/3 instead of the Xbox's 3/10), making the distortion about 3× weaker | Xbox values are restored |
| Calm, almost flat surface that moves only where something touches it (on the Xbox it ripples on its own): small ripples behind the Prince die out at once | The wave simulation damps its waves by a fixed factor per step and takes pushes per step. The Xbox steps it 30 times a second (its game logic runs at a fixed 30 Hz), the PC once per rendered frame – at 60 fps the waves lose 84 % of their motion per second instead of 60 %, at 144 fps 99 % | The water is stepped 30 times a second at any frame rate, as on the Xbox; Shift+F10 switches back to the original for comparison |

Water colour and specular strength were already identical to the Xbox and are left alone.
The refraction strength can be raised further in `popfix.ini` (default 1.5 × Xbox).

### Soft focus without ghosting
The game lays a blurred copy of the frame over the picture (a soft-focus look), built
from 512×512 render targets. On PC it was pixelated, and – as on PS2 and Xbox at their
native resolution – it left a wide halo slightly up-left of every object plus a grey
ghost inside every glow. The targets are now enlarged up to 4×, the blur keeps the width
an upscaling emulator gives it, and the blurred copy includes the glow. Each part can be
switched in `popfix.ini`; `blur=0` removes the effect, Ctrl+F10 toggles it in game.

### Full controller support
Any XInput controller (Xbox One/Series/Elite, …) works everywhere – menus, gameplay,
skipping videos. It does not depend on the game's PC control settings or on GOG's
DirectInput wrapper.

| Button | Gameplay | Menus |
|---|---|---|
| A | action / jump | confirm, select list entry |
| B | cancel | back |
| X | attack | |
| Y | dagger | back |
| LB | rewind time | |
| RB | special action | |
| LT | alternate view | |
| RT | look | |
| Start | pause | |
| Back / View | free camera | free camera |
| Left stick | move | navigate |
| D-pad | | navigate |

Face buttons are laid out like the Xbox version; shoulder buttons and triggers follow
the PS2 version, because the original Xbox pad had no shoulder buttons.
`[controller] layout=xbox` swaps them like the Xbox version instead: LT rewind time, RT
special action, LB alternate view, RB look (the hints follow). Sticks are
analog with a round dead zone. The Back/View button is not passed to the game (the PC
port bound it to "quit game"); it toggles the free camera.

The PC menus are mouse menus. The controller drives them directly: the highlight moves
from element to element, lists (profiles, save games) scroll and are selected with A,
sliders are changed with left/right.

Tutorial and menu hints name the controller buttons while a controller is connected
("Use Move [LS] to control the Prince", "A : Select") instead of the keyboard keys.

### Free camera
Back (View) or F9 detaches the camera: left stick / WASD move, right stick / arrow keys
look, LT / RT or Q / E move down / up, LB / Ctrl slow down, RB / Shift speed up, Y / P
freezes the world, F6 / X and F7 / B store the main menu's camera (see below). While the
free camera is on, the game and its menus get no controller input and no gameplay keys
(Start still pauses); keys that a menu reads directly, such as the arrow keys, still
reach it.

### Vibration
The PC port removed force feedback completely, although the game still triggers it.
Vibration is back – hits, landings, earthquakes, machinery – with the same
strength and duration as on Xbox. It follows the in-game Vibration option and stops
when the game window loses focus.

### Main menu on wide screens
The main menu's 3D scene was built for 4:3; on wide screens its edges show. Like the
PS3 HD version, the menu camera is moved – forward and up here (adjustable in the main menu:
F6 / F7, with Shift down / up, with Ctrl left / right). When a new game starts, the camera
flies to the Prince without a jump.

The menu picture and the end of that flight can also be placed freely: in the main menu
(or anywhere else) turn on the free camera, fly to the spot and press **F6 / X** to use
it as the menu picture or **F7 / B** to use it as the flight's end; with the free camera
on, Ctrl+F6 / Ctrl+F7 return to the default. The controller buzzes once for the menu
picture, twice for the end and three times when cleared. The positions are stored in
`popfix.ini`; while a menu picture is set, the offsets and F6 / F7 have no effect. The flight then runs
from the menu picture to the end picture; the camera stays there while the Prince is on
the balcony and blends over to the game's camera when it moves on.

### Menus and texts on wide screens
Menus, texts and the HUD were laid out for 4:3 and stretched over the whole width. They
keep their 4:3 proportions now, centred on the screen, like on the consoles; full-screen
elements (fades, cutscene bars) still cover the whole screen. This works for any aspect
ratio (16:10, 16:9, 21:9 ...). `[ui] scale` makes them smaller or larger, `[ui] aspect=0`
restores the stretched layout.

With Windows' display scaling above 100 % (common on laptops and 4K monitors), Windows
would enlarge the game's window by that factor, so the picture reached past the screen
edges. The game is now told to ignore the scaling (`[ui] dpi_aware=1`).

### Videos
The videos are shown with their correct aspect ratio instead of stretched. Upscaled
versions can be added without converting them back to Bink: put `<name>.mp4` next to
`Video\<name>.int`, and the game shows its picture while the original file still
provides sound (all languages), timing and skipping. `tools\export_videos.ps1` exports
the originals as ProRes for upscaling. Any size up to 4096×4096 and any frame rate
work; H.264 always, H.265/AV1 with the Windows codec extensions.

Our own set was made with the ESRGAN model 4x NMKD Siax 200k, run with
[Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)'s `realesrgan-ncnn-vulkan` (4× on the
single frames), and encoded as H.264 with the original frame rate. Siax keeps the
cutscenes' depth-of-field blur; the general `realesrgan-x4plus` model turns it into
hard, painted-looking edges. Small burned-in text (copyright lines,
logo captions) comes out garbled from any AI upscaler, so it was set again in matching
fonts on the upscaled frames instead.

### Windows' HDR mode
With "Use HDR" on, Windows shows SDR games itself: it decodes the picture with the sRGB
curve and puts white at the "SDR content brightness" of the display settings. Against the
gamma 2.2 display the game was made for, dark tones come out lifted, and every light
source and glow shines at that white, often much brighter than on an SDR monitor. With
HDR on, the fix gives the picture a last pass before it is shown: the tones of a gamma
2.2 display, white at `[video] hdr_white` nits (default 200; at most Windows' SDR content
brightness, which an SDR picture cannot exceed). Without HDR nothing changes. Auto HDR
is not needed and best left off for this game. The pass costs a fraction of a
millisecond of GPU time and adds no latency.

### EAX and surround sound
The game's EAX 2 reverb and 3D sound need hardware DirectSound3D, which Windows no
longer has. With [DSOAL](https://github.com/kcat/dsoal) in the game folder (`dsound.dll`,
`dsoal-aldrv.dll`, optional `alsoft.ini`), the fix routes the game's sound through it:
EAX is emulated and output follows the Windows speaker setup (stereo, headphones,
5.1, 7.1). 3D audio and EAX are switched on automatically (`[sound] eax`). DSOAL is not
included in this project.

### Texture packs
The HD texture pack by [Evgeshajk](https://www.nexusmods.com/profile/Evgeshajk) (made with
*PoP Texture Studio*) works with the GOG version through this fix. The pack is written for
the retail `POP.EXE` and stays inactive in the GOG version on its own: `gpp.exe` never
loads a `d3d9.dll`, and the pack refuses to run under another executable name. The GOG
game data is identical to the retail data (every patched part of `prince.bf` matches), so
the fix loads the pack itself.

Installation:
1. Install this fix (see [Installation](#installation)).
2. Download the HD texture pack from Evgeshajk's Nexus Mods page and copy both files
   from its archive into the game folder, next to `dx.dll`: `Evgesha.JK` as it is, and
   `d3d9.dll` **renamed to `poptex_d3d9.dll`**. Named `d3d9.dll`, it is mistaken for
   Direct3D by the GOG Galaxy overlay, which then crashes the game.
3. Start the game. `popfix.log` reports "texture pack: poptex_d3d9.dll loaded"; the pack
   writes its own messages to `poptex_d3d9.log`.

Notes:
* By default only the pack's HUD is used: health bar, its frame, sand tanks and ring
  (25 textures of the game's `GameInterface` world, keys `0B007Bxx`, `0B008389`,
  `0B008C14`, `0B008C15`). The rest of the pack does not fit the game's look; it and
  the pack's changes to `prince.bf` stay off. `[textures] only=all` uses the whole pack.
* The pack's font replacement is only half the original resolution (256×64 instead of
  512×128) and blurs every text, so the fix leaves the original font in place
  (`[textures] skip`).
* The HD pack also removes the game's bloom (glow around bright light); the fix keeps
  it (`[textures] bloom`).
* The HD pack's textures are darker than the originals (about 80 % of the brightness
  on screen); the fix brightens them by 1.25 while they load (`[textures] brightness`,
  1 = as in the pack).
* 32 textures of the HD pack are empty (black or fully transparent), e.g. walls and
  floor of the treasure vault at the start, which then show black. The fix finds them
  when the pack loads and keeps the game's own textures there. If you also have the 4K
  pack, `tools/repair_hd_pack.py` fills 31 of them with its versions scaled down to the
  HD size (Python 3 with Pillow 11.2+ and numpy; writes `Evgesha.JK.bak` first):
  `python repair_hd_pack.py "<game folder>\Evgesha.JK" "<4K pack>.zip"`
* The 4K pack is not recommended: the game is a 32-bit program limited to 2 GB of
  memory, which the 4K textures may exceed.
* To play without the pack, remove the two files or set `[textures] pack=` (empty).

All credit for the textures goes to Evgeshajk; the pack is not part of this project.

### Level select
The main menu gets the developer's **Special Load** entry ("Spezielle Karte laden"),
which is hidden in the PC release: it lists every level of the game and loads it
directly. It sits in the menu column above Quit, like "Special" in the console menus,
and all entries of the main menu use its (smaller) text size.

### Cheats
The PC release hides four unused rows in the game options, left over from a cheat
mode. The August 2003 PS2 prototype still has that mode: health up and down, weapon
cycling, and a switch that stops enemy spawners, all in the game's scripts. On PC only
the spawners' check of the switch is left. The fix rebuilds the cheats on the PC
version's own data and shows them in those rows (**Options → Game Options**, also
from the pause menu):

* **Invulnerable** (On / Off): the prince's life stays at its maximum.
* **Infinite sand** (On / Off): the sand tanks stay full.
* **One-hit kills** (On / Off): every hit on an enemy uses the game's own instant kill.
* **Sword n/4** with a **Change** button (only while a level is loaded): gives the
  prince the next of the game's four swords, also ones not found yet, with the game's
  own sword change (fighting moves included).

In the game, Ctrl+F1 / Ctrl+F2 / Ctrl+F3 switch the first three as well (one buzz = on,
two = off), Ctrl+F4 changes the sword. The state is kept in `[cheats]` of `popfix.ini`.

Languages: the new captions are in German when Windows' display language is German,
and in English for every other language. The On / Off buttons are the game's own and
follow the game's language.

### Xbox menus *(experimental, off by default)*
The console front end (3D scene, fading text, controller hints) is still inside the PC
executable. `[menus] console=1` switches it back on. Saving and loading from those
pages is incomplete on PC, so the PC menus stay the default.

## Settings

All settings are optional. Copy `popfix.ini` next to `dx.dll`; every value in the sample
file is the default.

**`popfix_config.exe`** (in the release zip, next to `dx.dll` in the game folder) shows
them in a window: one page per topic, a description of the option under the mouse, and
the presets *Recommended* and *Close to the original*. Every change is saved at once
and applies at the next start of the game. Comments and unknown keys in the INI stay as
they are. Backups go to the folder `popfix_backups` next to the INI: before the first
change the INI as it was is saved there, with the date and time in its name. *Save as...*
keeps the current settings in a file of your own (in that folder by default), *Restore
backup...* puts any saved INI back (the settings before it are saved first). It needs
nothing but Windows.

| Setting | Default | Meaning |
|---|---|---|
| `[water] refraction` | `1.5` | refraction strength, 1.0 = Xbox (up to 10) |
| `[water] step_rate` | `30` | wave simulation steps per second (10–240), 30 = Xbox, 0 = once per frame (original PC) |
| `[post] blur_resolution` | `4` | size of the blur targets, 1 = original 512×512, up to 4× |
| `[post] blur` | `1` | 0 disables the soft-focus blur |
| `[post] blur_radius` | `auto` | blur width, 1 = original, auto = like an upscaling emulator |
| `[post] blur_after_glow` | `1` | the blur overlay includes the glow (no grey ghost); needs enlarged blur targets (`blur_resolution` ≥ 2, screen height ≥ 1024) |
| `[menus] console` | `0` | 1 = Xbox console menus (experimental) |
| `[textures] pack` | `poptex_d3d9.dll` | PoP Texture Studio pack to load (with `Evgesha.JK`), empty = none |
| `[textures] bloom` | `1` | keep the game's bloom (the HD pack would remove it) |
| `[textures] brightness` | `1.25` | brightness of the pack's textures, 1 = unchanged |
| `[textures] only` | `hud` | pack textures to use: `hud` (the HUD only), `all`, or hex keys / ranges (`0B007B00-0B007BFF`) |
| `[textures] skip` | `0B0041BB` | pack textures to leave to the game (hex keys from `poptex_d3d9.log`; default: the font) |
| `[ui] aspect` | `1` | menus, texts and HUD in 4:3 proportions, 0 = stretched like the original |
| `[ui] scale` | `1` | size of menus, texts and HUD (0.25–2, e.g. 0.85 = smaller) |
| `[ui] dpi_aware` | `1` | ignore Windows' display scaling (above 100 % the picture would reach past the screen edges) |
| `[menus] camera_forward` / `camera_up` / `camera_side` | `3.5` / `6.25` / `0` | main-menu camera offset, 0 = original |
| `[menus] camera_start` / `camera_end` | empty | menu picture / end of the new-game flight (`x y z yaw pitch`), stored with the free camera |
| `[controller] layout` | `ps2` | shoulder buttons and triggers: `ps2` (LB/RB rewind / special action) or `xbox` (LT/RT) |
| `[controller] prompts` | `auto` | button names in hints: `auto`, `controller` or `keyboard` |
| `[controller] invert_x` / `invert_y` | `0` / `0` | 1 = invert the camera and look direction left / right or up / down |
| `[video] keep_aspect` | `1` | 0 stretches the videos like the original |
| `[video] hdr` | `1` | with Windows' HDR mode: gamma 2.2 tones and own white level, 0 = as Windows shows it |
| `[video] hdr_white` | `200` | brightness of white in Windows' HDR mode, in nits (at most Windows' SDR content brightness) |
| `[sound] eax` | `1` | switch 3D audio and EAX on when DSOAL is installed |
| `[debug] verbose` | `0` | 1 = detailed diagnostics in `popfix.log` |
| `[cheats] invulnerable` | `0` | the prince's life stays at its maximum |
| `[cheats] infinite_sand` | `0` | the sand tanks stay full |
| `[cheats] one_hit_kills` | `0` | every hit on an enemy kills it |

## Requirements

* GOG release of *Prince of Persia: The Sands of Time* (runs `gpp.exe`, engine v181)
* Windows 10/11
* An XInput controller (Xbox controllers work natively); keyboard still works

Other releases (retail/Ubisoft) are not supported yet. Every patch checks the game
code it touches before changing it and switches itself off on an unknown build.

## Installation

1. In the game folder, rename GOG's `dx.dll` to `dx_gog.dll`.
2. Download the zip from [Releases](https://github.com/frankyfife/popsot-fixes/releases)
   (or build it, see below) and copy its `dx.dll` into the game folder.
3. Optional: copy `popfix.ini` and `popfix_config.exe` next to it to change the settings.

GOG's own compatibility layer keeps working; this DLL forwards everything to it.

**Uninstall:** delete `dx.dll` and rename `dx_gog.dll` back to `dx.dll`.

Keys in the game (the game window must be in the foreground):

| Key | Function |
|---|---|
| F9 / Back | free camera on / off |
| F10 | post-effect filtering and refraction fixes on / off, for comparison |
| Shift+F10 | wave simulation at 30 Hz / once per frame (one buzz = 30 Hz, two = original) |
| Ctrl+F10 | soft-focus blur on / off |
| F6 / F7 (main menu) | menu camera closer / further, with Shift down / up, with Ctrl left / right |
| Ctrl+F1 / F2 / F3 | cheats invulnerable / infinite sand / one-hit kills |
| Ctrl+F4 | next sword |

Diagnostics (and a crash report, if the game crashes) are written to `popfix.log` in the
game folder, new on every start; the previous one is kept as `popfix.old.log`. Keys for debugging are described in
[docs/TECHNICAL.md](docs/TECHNICAL.md#debugging).

## Building

Requires Visual Studio 2022 or newer – the Build Tools or any edition – with the C++
x86/x64 tools. Run `build.bat` (it finds the installation with `vswhere`); the results are
`build\dx.dll` and `build\popfix_config.exe`.

## How it works

See [docs/TECHNICAL.md](docs/TECHNICAL.md) for the reverse-engineering notes:
how the water and post effects are rendered on Xbox and PC, where the differences are,
how the menu system handles input, where the vibration went, how the button hints,
cameras, videos and sound are hooked, and how the cheats were traced back from the PS2
prototype.

## Credits

* [xemu](https://xemu.app) – the RenderDoc capture of the Xbox version attached to
  [xemu issue #1864](https://github.com/xemu-project/xemu/issues/1864) made it possible
  to compare the Xbox water shaders and constants directly
* [ghidra-xbe](https://github.com/XboxDev/ghidra-xbe) – XBE loader for Ghidra
* [WineHooks](https://github.com/Daniel-Lobo/WineHooks) (formerly Peixoto's patch) –
  notes on the game's fog and post-effect behaviour

Prince of Persia is a trademark of Ubisoft Entertainment. This project is not affiliated
with Ubisoft or GOG and contains no game code or assets.

## License

Copyright (C) 2026 frankyfife and contributors.

This program is free software: you can redistribute it and/or modify it under the terms
of the GNU General Public License as published by the Free Software Foundation, either
version 3 of the License, or (at your option) any later version. It is distributed in the
hope that it will be useful, but WITHOUT ANY WARRANTY; see [LICENSE](LICENSE) for details.

Versions up to 1.0.2 were released under the MIT License.
