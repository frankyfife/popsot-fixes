# Technical notes

Reverse-engineering notes behind the fixes. Addresses refer to the GOG executable
(`gpp.exe`, identical code to `POP.EXE` v181, image base `0x400000`, no ASLR) and to
the Xbox `default.xbe` (USA). The Xbox side was analysed with Ghidra +
[ghidra-xbe](https://github.com/XboxDev/ghidra-xbe) and an xemu RenderDoc capture.

## Water: what is the same on both platforms

The Jade engine water is a CPU heightfield simulation. The PC executable contains
all of it; the code is line-for-line equivalent to the Xbox build (PC x87, Xbox SSE),
including every constant. Compared instruction by instruction:

| Part | PC | Xbox |
|---|---|---|
| Per-patch simulation step | `0x6cf280` | `0x51c00` |
| Impulses into the patches (clamped to ±1, ×1.0 / ×1.5) | `0x6cee60` | `0x51800` |
| Normals from heights (scale 4.0) | `0x6cf100` | `0x51a70` |
| Heights → vertex buffer (no height scale) | `0x6d0970` | `0x53190` |
| Driver: frame time, culling, steps, edge exchange | `0x6cfcb0` | `0x525a0` |
| Water modifier apply: patches, grid 300/100 per unit + 2, at least 4 | `0x6d12b0` | `0x53550` |
| Water modifier loader | `0x6d17d0` | `0x53a90` |
| Perturber (impulses from moving objects) apply / loader | `0x6dd1a0` / `0x6dd920` | `0x61f20` / `0x624f0` |
| Done flags cleared once per world render | `0x6cee30` (from `0x6d7b50`) | inline at `0x30548` |

The loaders overwrite the data on both platforms with the same values: velocity
damping 0.97 (`+0xc`), wave speed 3.5 (`+0x10`), rain drop −0.2 (`+0x1c`), 8 drops
per tick (`+0x20`, if any), impulse factor 1.5 / 1.0 (`+0x18`), resolution 300
(`+0x40`); the perturber's strength factor is 1.8. The rest of the step's
constants (thresholds 1e-5 / 0.0005 / 0.001, fade 2000 / 10000, random scale
1/32767, rain tick 0.16666 s, frame time ×1e-6 capped at 0.033334 s, perturber
factors 5 / 50) are equal too.

Rendering is a screen-space refraction:

1. The scene is copied to a texture.
2. A water mask is rendered into that texture's alpha channel.
3. The water patches are drawn with a vertex shader that offsets the screen-space
   texture coordinates along the refracted view vector, and a pixel shader that
   blends the refracted image, a water colour and a specular term.

The **vertex shader** is the same program on both platforms (the Xbox builds it at
runtime from source text in the XBE; the PC version assembles an equivalent `vs_1_1`).
None of the 243 precompiled Xbox vertex shaders in `shaders.bin` displaces vertices –
the waves are purely CPU-side.

The **pixel shader** is the same too: the xemu capture shows the Xbox register-combiner
setup is exactly the PC `ps_1_1` (`lrp` chain with water colour 0.086 and specular
0.102 on Xbox vs. 0.085 / 0.1 on PC).

## Water: what differs

### 1. Refraction source resolution and filtering
On the Xbox, texture stages 1–3 of the water draw sample a full 640×480 copy of the
frame with linear filtering.

On the PC, the chain is:

1. The back buffer is `StretchRect`'d into a **512×512** texture.
2. That texture is drawn back to a full-screen render target with **point** filtering
   (scene RGB) and the water mask is added in alpha.
3. That target is `StretchRect`'d into another 512×512 texture (`0xae16f0`).
4. The water shader samples it with **point** filtering (sampler states set in `0x663ff0`).

At 4K this turns the view through the water into large blocks. The same 512×512
buffers (plus a 256…8 mip-like chain and several 256×256 R5G6B5 targets) feed motion
blur and glow, which are blocky for the same reason.

**Fix (`proxy.cpp`):** every `StretchRect` that downsamples a full-screen render target
into a texture gets a full-resolution "shadow" copy. When a small texture that still
holds exactly that copy (the game has not rendered into it since) is sampled while
drawing to a larger target, the shadow is bound instead. Any other upscaled
render-target texture is switched from point to linear filtering. Original texture
and sampler state are restored after each draw.

### 2. Refraction strength
The water vertex shader constants are uploaded from static data at `0x7f8a8c`:

```
c12 = REFRACT  (ratio, ratio², x scale, y scale)
c13 = (0.5, 0, ZOFFSET, ZMAX)
```

The screen-space offset is multiplied by `min(eye_z, ZMAX) + ZOFFSET`.

| | REFRACT | ZOFFSET | ZMAX | max. factor |
|---|---|---|---|---|
| Xbox (`c[-66]`, `c[-65]`) | 0.6, 0.36, 28 px, 4.5 px | 3 | 10 | 13 |
| PC | 0.6, 0.36, 28/640, 4.5/480 | 1 | 3 | 4 |

`REFRACT` was correctly converted from Xbox pixel units to normalised coordinates, but
the depth scale was lowered, making the refraction about 3.25× weaker. The proxy
restores 3 / 10 when the game uploads these constants.

### 3. Wave simulation rate
The driver (`0x6cfcb0` / Xbox `0x525a0`) runs once per frame for every water object
(done flag `+0x8c` / Xbox `+0xa0`). It turns the frame time (µs, game speed applied:
PC qword `0x80cc48` from the frame clock `0x41aa80`, Xbox `0x7654e0`) into dt
(`0xb0b750` / `0x4640e0`) and steps each patch:

```
v += k·dt·(laplacian + impulses)     k = 3.5
h += k·dt·v
v *= 0.97                            (or the distance fade, once per step)
```

Damping and the distance fade are applied per call, not per second, and every
impulse is a force times dt. The perturber's strength is the distance its object
moved since the last frame (×1.8, plus 5× the vertical part), so it shrinks with
the frame time as well.

On the Xbox the game logic runs at a fixed 30 Hz: the frame clock `0xdb740` steps
1,000,000 / (refresh / 2) µs, 33,333 µs at NTSC 60 Hz (found in rePOP_ff, a static
recompilation of the Xbox retail build: its `docs/TRANSFER.md` "Game logic at 60 Hz"
and `docs/VALIDATION.md` 2026-10-22, where the same fix is applied to the recompiled
Xbox build). So the console steps its water 30 times a second with dt = 1/30 s. The
PC version steps once per rendered frame:

| Frame rate | Wave motion left after 1 s (0.97ⁿ) | Push per second from a walking Prince |
|---|---|---|
| 30 (Xbox) | 40 % | 1 |
| 60 | 16 % | 1/2 |
| 144 | 1 % | 1/5 |

The surface stays nearly flat, and since the water shader takes the Fresnel term and
the refraction offset from the normals, the refraction fades with it. At exactly
30 fps the PC version computes the same as the Xbox.

**Fix (`water.cpp`):** the driver is detoured. Each water object adds up its frame
times and is stepped once for every 1/30 s of game time (at most 4 steps per frame),
with `0x80cc48` set to 33,333 µs for that call and restored after it. On frames
without a step only the done flag is set, as the driver would. Impulses arriving in
between stay in the patch's list (up to 20 entries, `+0x124`) until the next step.
`[water] step_rate` sets the rate (0 = the original once per frame); Shift+F10
switches between the two in game. The surface moves at 30 Hz, as on the Xbox.

### 4. Motion without contact (drops)
On the Xbox the water moves on its own; on the PC it seemed to move only where
something touched it. That motion is the drop tick in the step (PS2 prototype
names: `WATER3D_Modifier_ComputePatch`, called by `WATER3D_Modifier_ComputePatches`
= the driver): every 1/6 s of dt (`+0x12c`) `+0x20` drops of height `+0x1c` with
alternating sign land on random points of each patch. The loader turns any
non-zero drop count into 8 and the height into −0.2.

* Code: PC `0x6cf63b`–`0x6cf854` and Xbox `0x51f9e`–`0x52175` are the same.
* Data: the water records in both `prince.bf` (LZO1X-compressed `.bin` worlds;
  record = type `0x15`, flags, version 4, 0x44-byte matrix, then the fields of
  the loader) are identical: 21 on Xbox, 27 on PC (6 more in `0103_Hourglass` /
  `0201_CouloirAller`), drops 50 (66, 55, 9) in every level.
* Measured in game (pool in the hall after the first fight, standing still,
  59 fps, `[debug] verbose=1`): the drops run on PC too, no patch is culled. The
  peak amplitude of the 4 patches is 0.13–0.20 with the 30 Hz step and 0.04–0.06
  once per frame. Each drop goes in as a force × dt and is damped per step, so
  at 59 fps it fades to a quarter before it can be seen; the user confirms that
  with the 30 Hz step the water behaves as on the Xbox.

With `[debug] verbose=1` `water.cpp` writes every 5 s per water object the patch
states, peak amplitude, impulses waiting and steps per calls to `popfix.log`.

### Water option gate
The water pass only runs when the video option *Water* is on (config struct
`*(0x80c0c4) + 0xd0`) and the device reports vertex/pixel shader ≥ 1.1
(`+0xf0` bits 0/1, filled from `D3DCAPS9` in `0x662e60`). Otherwise a flat fallback
mesh is drawn.

## Soft focus and glow

**Soft focus** (render method `0x670710`, effect vtable `0x7b18e4`): the frame copy
(texture `*(effect +4) +0x78`, a 512×512 `A8R8G8B8` render target) is drawn into
target A, downsampled 2:1 into B, blurred into a quarter of A and back into half of B
with the blur pass `0x66b540`, and laid over the finished frame with alpha 0x68 (41 %).
The blur pass (thiscall `dst, dstW, dstH, src, srcW, srcH, kernel, taps, ?, uExtent,
vExtent`) draws a quad of `dstW × dstH` pixels through the quad helper `0x66b300`
(`x0, y0, x1, y1` in target pixels, texture coordinates in four sets); `uExtent` /
`vExtent` are the texture-space fractions it samples, the kernel `0x7b18fc` has three
taps (−1,−1), (+1,0), (0,+1) with weight 1/3, and the tap step is `extent / srcSize`.

**Glow** (`0x670d70`): a `StretchRect` copy of the frame is downsampled to 256, 128,
64, 32, 16 and 8 (each level blurred twice) and the levels are added over the frame in
pairs.

Measured with dumps of every target (F8 capture with `[debug] verbose=1`): the chains
themselves stay aligned within half a texel, but the soft-focus overlay is a wide
blur (about 16 px at 4K, slightly up-left) and its copy is made before the glow is
added – on glowing surfaces it lays the dark, unlit picture over the glow. Together
this reads as a ghost around characters and inside lights. An upscaling emulator
steps the kernel in texels of its enlarged targets, so the halo shrinks with the
resolution.

**Fix (`proxy.cpp`):**
* The 512×512 render targets are created at up to 4× their size (`[post]
  blur_resolution`, limited by the back-buffer height). Pixel sizes that refer to an
  enlarged target are scaled to match – `StretchRect` rectangles, the quad helper's
  coordinates and the blur pass's destination size – while the texture-space extents
  stay unchanged.
* `[post] blur_radius`: the blur pass's source size is divided by the radius, so the
  tap step becomes one texel of the enlarged target (auto) or any fraction of the
  original.
* `[post] blur_after_glow`: `0x670710` is detoured together with the enlarged targets (so
  only while they are in use); before it runs, the current back buffer (glow included)
  is copied into its frame texture.
* Render targets sampled while drawing into a smaller target are filtered linearly, so
  2:1 steps do not pick one side of a texel border.
* `[post] blur=0` turns the render method into a `ret`; Ctrl+F10 skips it at run time.

## Menus and input

Gameplay input is `InputManagerPC` (`0x41f620`): DirectInput 8 keyboard, mouse and game
controllers, with known pads listed in `gamepads.dat`.

The front-end menus (`PCMenuManager`, `MNU_*` pages loaded from `*.MGM` packages) do not
read DirectInput controllers at all. They get:

* **mouse** events from the DirectInput mouse poll (`0x4225a0`), forwarded to the UI
  manager at `*(0x80bbd8) + 0xc` in a virtual 640×480 space:
  `0x7125f0` move, `0x712500` button down, `0x712530` button up, `0x712560` double click
  (thiscall, argument `{button, x | y << 16}`);
* **keyboard** characters from `WM_KEYUP` (`0x421d20`), only used for text entry
  (profile names) and a few Escape actions.

UI manager: page stack at `+4` (8-byte entries), page count at `+0x10`.
Page: element vector at `+0x28/+0x2c`, focused element `+0x40`.
Element: widget at `+0x2c` (vtable `+0x10` = get rect `{x0, x1, y0, y1}`), interactive
flag bit 3 of the byte at `+100`, visibility check `0x711e40`.

`MNU_List` widgets (e.g. the main menu entries) hold their items as rows: rows rect
`+0x6c`, visible row count `+0x7c`, first visible item `+0x80`, current item `+0x30`,
scroll arrows at `+0x64` / `+0x74` (present if `+0x14` / `+0x20` are set). Row hit test
`0x714e70`; a list is recognised by its mouse-up handler `0x7150c0` in vtable slot `0x24`.

The UI manager also has key entry points, `0x7124c0` key down and `0x7124e0` key up
(thiscall, argument `{vk, char}`), which the keyboard path above uses. Pages route keys
to the focused element's widget (vtable `+0x18` down, `+0x1c` up); lists (vtable
`0x7b7ce0`) move their current row with the arrow keys, sliders (`0x7b7d90`) change
their value. After every key event the page gives focus to the element with focus flag
bit 3 (`0x716c50`), and the hover highlight follows the UI cursor (manager `+0x1a`).
Element: shown byte `+0x24`, enabled flag bit 1 of `+100`, focus / unfocus in vtable
slots 3 / 4, neighbour links from `+0x54` (all empty in the PC page data).

**2D layer (`ui.cpp`):** menus, texts and the HUD are drawn as pre-transformed quads
(FVF `0x144`, XYZRHW + diffuse + 1 texture set, stride 28) in back buffer pixels,
converted from the virtual 640×480 space with the screen size at `0xae1614` /
`0xae1618`. The vertex shader constants of that pass (an unused projection) do not
affect them. All menu and text quads go through two cdecl helpers:
`0x661970` textured quad (x0, y0, x1, y1, u0, v0, u1, v1, 4 colours, angle, flags;
callers include the widgets at `0x71076e`, `0x711a1d`, `0x711a76` and the save point
images) and `0x661790` coloured quad (x, y, width and height as fractions of the
screen, colour, flags). Both are detoured; x is moved towards the screen centre by
4:3 / aspect × `[ui] scale`, y by `[ui] scale`. Quads covering the whole width
(fades, letterbox bars, full-screen images) are left alone. The mouse needs no
change: it moves the UI cursor by relative DirectInput deltas in the virtual space,
and the cursor is drawn through the same helpers. Other pre-transformed draws (quad
helper `0x66b300` of the post effects, video quad `0x674d30`, the screen distortion
`0x6714b0`) are not affected.

**Menu pad (`menupad.cpp`):** reads XInput and feeds the page through the key entry
points: D-pad / left stick = arrow keys (with key repeat), A = Enter, B / Y = Escape.
Because the PC pages have no neighbour links, arrow keys that the focused widget does
not use (it changed neither focus nor row) are resolved spatially: the nearest shown,
enabled, interactive element in that direction (by widget rect) gets the focus. The UI
cursor is then moved onto a point of that element that the page's own hit test
(`0x716d90`) confirms, so the normal hover highlight follows. On a list, A double-clicks
the current row (found with the row hit test `0x714e70`, scrolling via `+0x80` if
needed), because the profile and save lists select on double click.

**Level select:** the PC main menu still contains the developer page `P_SpecialLoad`
(page 15, a list of every level), but the button is created hidden (`push 0` at
`0x4094fb`) and the click handler (`0x409180`) has no case for it. The patch shows the
button and opens the page through the PC page opener `0x409870`.

The button sits at the top left of the page data, like a title. A button's position
is the pair of shorts at `+8` of the object its widget points to at `+4` (virtual
640×480, see the button rect `0x7250d0`); the page animation sets it every frame from
keyframes through `0x713800` / `0x713820` (thiscall: copy x / y from a pair of shorts
or from another position object). Both are replaced by copies that then apply our
position to the SpecialLoad and Quit buttons: SpecialLoad goes into the column after
Credits and Quit one row further down, with the column's spacing. The override is
dropped when the main menu is not the top page.

The buttons use different templates for their caption (widget `+0xc`: text style and
layout; `B_Smaller_MenuItem` and others, despite the name larger than SpecialLoad's
`B_MenuItem`). All buttons of the main menu get SpecialLoad's template, so the menu
has one, smaller text size.

## Console (Xbox) menus

The PC build still contains the complete console front end: Jade AI scripts, compiled
to C, build pages of fading text, button hints and 3D objects, driven by the engine's
menu manager (PC `*(0xaf2414)`, Xbox `*(0x7584f0)`, same layout on both). Comparing
the two executables function by function shows the page class (PC vtables `0x7b1fdc` /
`0x7b1ff4`, Xbox `0x41f4f8`) and all its logic are unchanged. The port disabled the
console menus in four places (restored only with `[menus] console=1`; saving and loading
from the console pages is still incomplete):

| # | PC change | Xbox original | Fix (`consolemenu.cpp`) |
|---|---|---|---|
| 1 | "Open menu" (`0x467b70`) activates the console page, then always calls a PC hook (`0x402760`) that pushes a mouse page on top | no hook (`0xe53f0`) | hook becomes `ret` |
| 2 | Menu manager tick (`0x672310`) only ticks the top page and animations | tick (`0x17d10`) also lets every menu control (input action, manager `+0x14..+0x18`) poll its input and closes pages that finished fading out | Xbox tick rebuilt from functions still present on PC (`0x6979f0`, `0x697cc0`, `0x6d26c0`) |
| 3 | Pad state builder (`0x41fa10`) clears all pad bits while a PC front-end flag (`*(0x80bc44)+0x1a`) is set | – | branch at `0x41fcdb` made unconditional |
| 4 | Element show/hide (`0x69a840`) never reads its argument: it returns unless the element is visible, then hides it | `0x38e20` stores and applies the new state | function replaced with the Xbox behaviour, calling the unchanged body logic |

Menu manager: open page count `+0xf0`, page stack `+0x6c + i*4` (1-based), page
state `+0x84` (observed: 0 inactive, 1 fading in, 2 active; 4 = fade-out finished,
which the tick turns into 5 via `0x697cc0`; 6 while another page opens on top).

## Controller

The engine is an Xbox engine: every input action is an Xbox pad control, and the
Xbox build maps its pad in `0xdc160`:

| Action / pad bit | Xbox control | Action / pad bit | Xbox control |
|---|---|---|---|
| 0 | A | 8 | Back |
| 1 | B | 9 | Start |
| 2 | X | 10 | right thumb |
| 3 | Y | 11 | left thumb |
| 4 | Black | 12 | D-pad up |
| 5 | White | 13 | D-pad right |
| 6 | L trigger | 14 | D-pad down |
| 7 | R trigger | 15 | D-pad left |

On PC, `InputManagerPC::GetActionValue` (`0x41d7b0`, thiscall `float(action)`) returns
the highest value of up to three bindings per action; the digital pad bits
(`0x80d074`, previous frame `0x80d070`) are built from actions 0–15 every frame. The
PC key bindings leave the D-pad actions 12–15 unbound, which is why the console menus
cannot be navigated with arrow keys. Sticks come from `0x41fd20` (cdecl
`void(int pad, float* out, int stick)`): movement from actions `0x25`–`0x28`, camera
from the mouse plus actions `0x29`–`0x2c`, gated by the mask at `0x7f1578`.

**Fix (`gamepad.cpp`):** `GetActionValue` returns the maximum of the original value and
an XInput pad mapped as above for the face buttons, D-pad, Start and stick clicks. Shoulders
and triggers follow the PS2 layout of the game, since the original Xbox pad had no shoulder
buttons: LB = L trigger (rewind), RB = R trigger (special action), LT = Black (alternate
view, text code `\p5\l`), RT = White (look, `\p5\r`). `[controller] layout=xbox` swaps
the two pairs back to the Xbox's places (LT/RT = L/R trigger, LB/RB = Black/White); the
button prompts follow. Back is left unmapped because the
PC port bound action 8 to "quit game". The stick query is filled straight from the pad
with a round dead zone. `[controller] invert_x` / `invert_y` negate the camera stick's
result (mouse, keys and pad together) after that; the game's own "invert" option only
covers the horizontal axis.

### Display scaling

`gpp.exe` declares no DPI awareness, so with Windows' display scaling above 100 % its
window is scaled by the DWM: a window of the game's resolution is shown that much larger,
reaching past the screen edges (the HUD at the edges is cut off, the menus move right and
down). `dx.dll` declares the process per-monitor DPI aware (v2, else system aware) in its
`DllMain`, before the game creates its window (`[ui] dpi_aware`). If the process is already
DPI aware (the compatibility setting "Override high DPI scaling", `HIGHDPIAWARE`), it is
left as it is and the log says so. `popfix.log` notes the
window's client size, the monitor size and its DPI when the device is created.

### Vibration

The PC build has no force feedback. On Xbox, `0xdc700` (pad in EAX, strength 0–255 in
EDX, large motor) and `0xdc6a0` (pad in ESI, on/off in ECX, small motor) drive the
motors for a number of frames, and `0xdbac0` is the "Vibration on/off" option.

The AI script functions that start the motors are still present on PC and are found
through the AI function table, whose ids match between the builds:

| Id | Xbox | PC | Arguments |
|---|---|---|---|
| `0x1b63` | `0x2dff20` | `0x498800` | pad, frames (small motor) |
| `0x1b64` | `0x2dff70` | `0x498890` | pad, strength, frames (large motor) |
| `0x1b68` | `0x2e0070` | `0x4989c0` | enabled (option; PC stores it at `0x7f157c`) |

On PC these functions and the engine code that drives rumble pop their arguments
and then call `0x563530`, a bare `ret` that the compiler shares between ~1000 stripped
call sites. **Fix (`gamepad.cpp`):** only the motor calls are redirected, after checking
that each one still calls the empty function:

| PC function | Xbox | Rumble | Small motor call | Large motor call |
|---|---|---|---|---|
| `0x558f10` | `0x18e510` | the Prince (hits, landings, …) | `0x558f84` | `0x558fd3` |
| `0x5e7fb0` | `0x20c730` | rumble generators (quakes, machinery) | – | `0x5e8193` |
| `0x578420` | `0x12e000` | generator start / stop | `0x578489` | `0x578473` |
| `0x5789a0` | `0x12e5d0` | generator start / stop | `0x578a6a` | `0x578a14` |
| `0x498800` / `0x498890` | `0x2dff20` / `0x2dff70` | script functions | `0x498867`, `0x49887f` | `0x49892e` |

The replacements run the XInput motors for the given number of game frames (converted
to time at 30 Hz, as the Xbox counts them down per game frame), with strength
`s/255 × 65535` like the Xbox, honouring the Vibration option and only while the game
window is in the foreground. Stop calls (0 frames, e.g. when a cutscene starts) are not
needed because every rumble ends by itself.

## Button prompts

Texts reference buttons with escape codes: `\p5\<c>` (font 5 on the consoles, where
`<c>` is a button glyph) and `\dN\` (one of 8 script-set strings, table `0x9ec528`,
32 bytes each). The escape parser `0x43dc80` turns `\p5\<c>` into type 8 and `\d2\`
into `\p5\M`. The PC text layout (`0x43df90`, width `0x43dea0`) replaces type 8 with
the string from `0x41a510` (cdecl `char*(char code)`): the name of the key bound to
the action behind the code (A 0 jump, B 1 cancel, C 2 attack, D 3 dagger, L 6 rewind,
R 7 special action, l 4 alternate view, r 5 look, M movement), read from the
`[Keys]`/`[KeysLong]` sections of `pop4pclocal.dat` in `POPData.BF`.

**Fix (`gamepad.cpp`):** while a controller is connected (`[controller] prompts`),
`0x41a510` returns the controller's button names for our mapping, and the `\dN\`
getters `0x426f20` / `0x426f00` return `START` for 0 and `RS` for 3 (camera control);
the other `\dN\` strings are verbs ("Hold", "Press") and stay.

## Cameras

The view matrix is built from the camera matrix by `0x437f70` (cdecl, camera struct),
several times per frame (main view `0x425db0`, visibility `0x47b3b0`). Camera struct:
world matrix at `+0x88` – rows I `+0x88`, J `+0x98`, K `+0xa8` (the viewing
direction) – and position `+0xb8`; the inverse (view) matrix follows at `+0xcc`. The main
view's camera is the display `*(0x9ec518)` + `0xcc`.

GOG's widescreen option (`gog_pop1.dll`) patches `gpp.exe` so that the tangent of the
field of view is taken with the factor at `0xb2ff00` instead of the constant 0.5
(`0x4381f3`, `0x45d870`, `0x45d978`, `0x45d995`) and the divisor 2.0 at `0x438688`,
`0x4386be`, `0x4386ff`, `0x660818`; it keeps the vertical field of view.

**Main menu (`menucam.cpp`):** the front-end scene is world `menu3D`. Loaded worlds
are merged into a "SuperWorld", so the world is recognised when its `.wow` file is
parsed: the parser `0x68bc80` (passed as a callback at `0x6780ca` and `0x68c1c2`) is
wrapped and returns the world, whose name is at `+0x1d8`. While `menu3D` is loaded
and the camera is at its menu position, `0x437f70` is detoured to move the camera
forward along K, sideways and up along the world Z axis. When a new game starts,
the game flies the camera forward and up to (−92.80, −0.97, 3.93) in about eight
seconds. The moved camera follows that flight's progress (its position projected
onto the line menu → end) on a straight line from our start to the same end, and
turns so the Prince (≈ −103.2, −5.05, 1.0) stays where the game's flight shows him.
Passes of the main display from other positions (e.g. the origin) are ignored; the
offset stops when the flight arrives and returns with the menu.

`camera_start` / `camera_end` (`x y z yaw pitch`, stored from the free camera) replace
the offset start and the game's end. The rows are then rebuilt from yaw/pitch without
roll, keeping the engine's I/J signs. Position and view are interpolated by the same
progress (the view with smoothstep; without an end pose it turns towards the game's
view corrected for the Prince, in the first 15 % of the flight). The game's balcony
camera stays at the flight's end while the Prince is on the balcony, so the end pose is
held while it does. When it leaves, a camera within 3 units is blended over to in
0.75 s; a farther one is a cut and is shown at once.

**Free camera:** the same detour writes a free-flying camera (yaw/pitch, position)
into the main view's camera struct; the signs of the I/J rows are taken from the
camera when it starts. Game input is withheld by the `GetActionValue` and stick hooks,
and the menu pad (`menupad.cpp`) ignores the controller meanwhile.
Y / P sets the main loop's pause flag `0xaf4498` (`0x67ad90` then only renders), which
freezes the world while the camera keeps moving.

## Texture packs

PoP Texture Studio packs (`d3d9.dll` proxy + `Evgesha.JK`) replace textures when
they are uploaded (keyed by content, patched into the system `IDirect3D9` /
`IDirect3DDevice9` vtables) and overlay 158 exact byte ranges of `prince.bf`
(through `CreateFileA`/`CreateFileW`/`ReadFile`/`CloseHandle` patched in the
executable's import table). The GOG `prince.bf` matches (size 410720256 and the
SHA-256 of every overlaid range). Two things keep them inactive in the GOG
version: `gpp.exe` imports `dx.dll`, and GOG's wrapper loads the system
`d3d9.dll` by its full path, so the proxy is never loaded; and its `DllMain`
compares the executable's name with `POP.EXE`.

**Fix (`texpack.cpp`):** `dx.dll` loads the pack from its own `DllMain` (before
the game opens `prince.bf`). While the pack's `DllMain` runs, the executable's
name in the main module's loader entry and in the process parameters reads
`POP.EXE` (same length as `gpp.exe`, changed in place and restored right after).
Before our own system vtable hooks, the pack's `Direct3DCreate9` is called once
so that it hooks `CreateDevice`; the chain is our hooks -> pack -> system d3d9,
underneath GOG's wrapper. The DLL must not keep the name `d3d9.dll`: modules
that look Direct3D up by name get the pack instead, and the GOG Galaxy overlay
(`proxydx9_Win32_Release.dll`) then reads past the end of its image and crashes;
the default name is `poptex_d3d9.dll`.

Pack options are baked into the DLL's `.popcfg` section (`PTEX`, 1, flags,
`PCFG`). Flag bit 0 makes its `CreatePixelShader` hook replace the bloom shader
`ABB07F2E` with one without bloom (set in the HD pack, clear in the 4K pack);
the hook reads the flag on every call, so `[textures] bloom=1` clears it in
memory after loading.

`[textures] skip` leaves single textures to the game. `Evgesha.JK` starts with a
0x90-byte header (`EVGJK1`, texture count at `+0x18`, overlay count at `+0x1c`,
overlay index offset at `+0x38`) followed by 0x68-byte texture records (key at
`+0`, original size at `+4`, replacement size at `+0xa`, payload offset and size
at `+0x18`, two SHA-256 hashes at `+0x28`). The pack copies the records into a
heap table (larger records, same key first); the fix finds it through a pointer
in the pack's writable sections whose first two keys match the file, and
inverts the two hashes of skipped keys, so uploads never match them. The HD
pack's font atlas `0B0041BB` (512×128) is replaced by a 256×64 image and is
skipped by default.

`[textures] only` (default `hud`) works the same way the other way round: every
record whose key is not listed is skipped. The HUD is the game's `GameInterface`
world (`prince.bf` key `FF0E027E`, a LZO1X-compressed `.bin`): it references 26
of the pack's textures, the group `0B007B58`–`0B007B73` plus `0B008389`,
`0B008C14`, `0B008C15`, and the font `0B0041BB` (also in `MenuBoot`,
`MenuCredits`, `MenuInGame` and `menu3D`). The only other `0B` texture of the pack,
`0B0044F9` (1024×256), belongs to `menu3D`. The rePOP_ff Xbox port takes the same
group `0B007Bxx` from this pack for its HD HUD (`tools/hd-ui.py`). With a list
set, the fix also turns off the BF overlays: it saves the executable's import
table before loading the pack and sets back every entry that then points into the
pack (`CreateFileA`/`CreateFileW`/`ReadFile`/`CloseHandle`), after the pack's
`DllMain` and again after its `Direct3DCreate9`. The overlaid ranges lie in
`menu3D` (8 blocks of 256 KB), `1102_MgcFntRm`, `2501_TowerInsideB`,
`3501_HaremA`, `7301_EastLink`, `6101_SalleC`, `ACT_SandMan_02` and
`FX_TrapEffects` (offsets from `poptex_d3d9.log`, mapped to the BF's file table).

The payloads are stored uncompressed (all mip levels, format byte at record
`+0xf`: 1 DXT1, 2 DXT5, 3 A8R8G8B8; replacement size at `+0xa`). 32 of the HD
pack's replacements are empty: every block black (`3100668A`, `310423D3`…,
`4B002584`, `4B0035E2`, …) or fully transparent (`4B0025A7`, `4C000284`); in the
treasure vault at the start, walls and floor then show black. When the pack is
loaded, the fix reads the first 4 KB of every payload (the whole top level only
if those are empty, about 0.2 s for all 1945 textures), decodes the DXT blocks
and skips every texture with fewer than 1 % visible pixels (brightest channel
and alpha above 8) in the same way as `[textures] skip`.

The 4K pack has 31 of these textures intact (`4B0025A7` is transparent there
too). `tools/repair_hd_pack.py` scales them down to the HD records' size, format
and mip levels (a side is halved per level only while it is 9 or more, as the
pack lays out every payload), writes them over the empty payloads and updates
the payload SHA-256 (record `+0x48`) and the header's index hash (`+0x70`,
SHA-256 of the texture index followed by the overlay index), which the pack
checks when it starts ("Evgesha.JK index hash changed" otherwise). The hash of
the original texture (`+0x28`) stays as it is.

`[textures] brightness` (default 1.25) makes up for the HD pack's darker
textures (compared in the same scene: about 0.8 of the original brightness in
every brightness range). The pack creates each replacement (managed pool) with
the `CreateTexture` it found in the device vtable and fills every level with
`LockRect`/`UnlockRect` of the texture vtable, all called through the pointers
it saved when it hooked these slots. The fix patches them first, so it sits
underneath the pack: slot 16 of the system `IDirect3D9` class before the
pack's `Direct3DCreate9`; in that `CreateDevice`, the device's `CreateTexture`
(slot 23) and, through a probe texture, the texture class's `LockRect`/
`UnlockRect` (slots 19/20). A texture counts as a replacement if the return
address of its `CreateTexture` lies in the pack, but not within 0x200 bytes of
the pack's own `CreateTexture` hook (read from the device vtable before our
device hooks), through which the game's textures pass. On `UnlockRect` of such
a texture the locked level is scaled: A8R8G8B8 per pixel, DXT5 the two colour
endpoints, DXT1 the endpoints with the block mode kept (`c0 > c1` = four
colours; if scaling changes the order, the endpoints are swapped and the
indices remapped).

## Videos

Videos are Bink 1 (`Video\*.int`, 640×448, cutscenes 640×346, one audio track per
language selected with `BinkSetSoundTrack`). `0x675140` opens a video (`BinkOpen`
flags `0x8204000`; a first open with `0x4000` only picks the track, and `0x4137b0`
opens files without closing them), creates a texture of the video size rounded up
to a power of two (`CreateTexture`, UV scale in `0xaf44c0` / `0xaf44bc`) and builds a
pre-transformed quad over the whole back buffer (`0x674d30`, called from `0x675485`
and `0x674eeb`). `0x674c50` copies each frame (`BinkDoFrame`, `BinkCopyToBuffer`,
`BinkNextFrame`).

**Fix (`video.cpp`):**
* `keep_aspect`: the two calls of `0x674d30` are wrapped; the quad is rebuilt at the
  largest size with the picture's aspect ratio.
* Replacements: the game's Bink imports (`BinkOpen`, `BinkCopyToBuffer`, `BinkClose`)
  are hooked. If `<name>.mp4` (or `.mov`, `.mkv`) exists, Bink still plays the
  original, but the texture is created at the replacement's size (the UV scale is
  corrected right after), and `BinkCopyToBuffer` copies the replacement frame at the
  Bink frame's time, decoded with Media Foundation (`IMFSourceReader`). A thread
  per video decodes ahead into a queue of four pictures (the decoder's NV12
  output, converted to BGRA with BT.601 unless the file is tagged BT.709; RGB32
  from Media Foundation's converter as a fallback); the game thread only copies
  the picture. Decoding a 2560×1792 frame on the game thread took ~37 ms, more
  than a frame at 29.97 fps, and Bink's sound stuttered every few seconds.
* Loading screens (`poplogo`, `pop_out`) are opened ahead by `0x4137b0` (flags
  `0x4000` / `0x6000`, handles kept in the loading screen object) and made the current
  video later by `0x674d20` (cdecl, stores the handle at `0xaf44c8`), so `0x675140`
  skips `BinkOpen`. Handles opened ahead are remembered with their file name, and
  `0x674d20` is replaced by a function that also starts their replacement. When Bink
  loops (frame number going back), the decoding thread starts over.

## Windows' HDR mode

The game presents an 8-bit SDR back buffer (D3D9, no colour space of its own). With
"Use HDR" on, the DWM composes it into the HDR output: decoded with the piecewise sRGB
curve and scaled to the display's SDR white level ("SDR content brightness"). The game
was made for gamma 2.2 displays, so its dark tones are lifted, and its whites (light
sources, glows, sky) are shown at that white level, typically 200 to 480 nits.

**Fix (`hdr.cpp`):** the HDR state (`advancedColorEnabled` without
`wideColorEnforced`) and the SDR white level (`SDRWhiteLevel`, 1000 = 80 nits) of the
game window's display come from `DisplayConfigGetDeviceInfo`, checked again every 3 s.
In HDR mode, before each `Present` the back buffer is copied (`StretchRect`) into a
render target texture and drawn back with a ps_2_0 shader (25 instructions, compiled at
run time with Windows' `d3dcompiler_47.dll`): `v' = sRGB_encode(v^2.2 * k)` with
`k = hdr_white / SDR white` (at most 1). Windows' sRGB decoding then gives gamma 2.2
tones with white at `hdr_white` nits. Device state is kept in a state block, render
target and depth buffer by hand; the device functions are called behind our own hooks
so their bookkeeping is not touched. The copy texture and state block are released on
`Reset` and, with the shader, before a new device is created (our references would keep
the old device and its full screen mode alive).

## Sound

The game creates DirectSound through Creative's `EAX.DLL` (`EAXDirectSoundCreate8`),
which uses `CoCreateInstance(CLSID_DirectSound8)` – always the system `dsound.dll`,
without hardware 3D or EAX since Windows Vista. The audio options (`0x401c30`,
`0x401fc0`) only enable EAX when the device reports it (`0x6f4a00`, `+0x168`) and 3D
audio is on (`0x414070`, `0x414020`).

**Fix (`sound.cpp`):** if `dsound.dll` from DSOAL is in the game folder, `EAX.DLL`'s
import of `CoCreateInstance` is patched to create DirectSound objects through DSOAL's
class factory (`DllGetClassObject`), uninitialized like the COM path. DSOAL emulates
EAX on OpenAL Soft and outputs to the Windows speaker setup. With `[sound] eax=1` the
setters `0x414020` (3D audio) and `0x414070` (EAX) are called on the configuration
once `0x413ff0` reports EAX as available.

## Cheats

**Where they come from.** The PS2 prototype of 19 August 2003 (`SLUS_207.43`) ships a
linker map (`MAPFILE.MAP`) with every symbol, among them the game's Jade AI scripts
compiled to C (`Mdl<model>_fn_<name>`). Its cheat mode is part of those scripts:
`Mdl0000186A_fn_Cheat_Set` / `Cheat_Test` set and test bits in a variable of the global
script object, `Global_Bhv_MainLoop` switches them with a pad combination, the spawner
`Spawn_WP__MSG` ignores spawn requests while they are set, and the prince's
`Mdl000092EB_fn_iCheats` (called every frame from `Prince_Bhv_BeforeMainTrack`) gives
life up / down and weapon cycling on pad buttons. The PC release keeps only the test
(`0x5b11b0`, global object `0x4e000254`, bits at variable `+0x210`, used by two
spawners with masks 3 and 8); nothing sets the bits, and the game options page hides
the rows that once switched them (see below). Script references (such as `0xcc00008e`)
are the same in both builds, which is how the PC counterparts of the prototype's
functions were found.

**Script objects.** Object `+0x18` → extended data, `+4` → AI instance, `+0x44` → the
instance's variables. The main actors (script references 1 and 2) are at `0xa99474`
(the prince) and `0xa99478`.

| Cheat | PC data (prince / enemy variables) | Found in |
|---|---|---|
| Invulnerable | life `+0x19c`, maximum `+0x11f8` (ints; prototype `+0x17c` / `+0xb48`) | PC `fn_RegenerateLife` (`0x4e8772`) |
| Infinite sand | filled tanks `+0x7ac`, tanks `+0xd24` (up to 10), current tank `+0xca8`, full tank `+0x122c` | sand cloud pickup (`0x5f24ff`), memory dumps while rewinding |
| One-hit kills | combat model `0x2077`: hurt state `+0x398`, damage (float) `+0x208`, life `+0x554` | PC `fn_Combat_ProcessCurrentHurt` (`0x5ff670`) |
| Next sword | weapon list: count `+0x8b4`, objects from `+0x8b8` (four swords, two daggers); sword index `+0x73c`, current sword `+0x11b8` | PC `fn_SetWeapon` (`0x4f2df0`), memory reads of the weapon list |

Invulnerability and sand are kept at their maximum once per frame. For one-hit kills,
`0x5ff670` (cdecl, the object) is hooked: in hurt state 4 it subtracts the damage from
the life, and a damage of exactly 1000.0 is the game's own instant kill, which the
hook sets for every hit on an object that is not a main actor (so Farah is never
killed by a hit). A few sand creatures (model `0x7493`) take melee hits in `0x602a60`
instead (cdecl: object, message); their life is a hit counter at `+0x7c`, and a hit
sent by the prince (message `+0`) clears it first.

The sword change calls the PC version of `Mdl000092EB_fn_SetWeapon` (`0x4f2df0`, cdecl:
prince, sword, index 0..3) with the next of the four swords, as the prototype's cheat
did step by step: it deactivates and hides the old sword (`0x6387b0`, `0x476d30` /
`0x476e30`), stores the new one (`+0x11b8`, `+0xc88`, `+0x1204`) and its index, shows it,
attaches it (`fn_SnapSword`, `0x4f2580`) and selects the matching fighting actions
(`0x47f180`). It is only offered while a level is loaded: in the front end (world
`menu3D`, seen by `menucam.cpp` when worlds are parsed) the main actor pointer is left
over from the last game.

**Menu.** The game options page (`P_GameOptions`) still has four rows with On / Off
buttons: labels `SetupMenu`, `Cheats`, `Interface`, `WorkInProgress`, buttons
`<name>On` / `<name>Off`. When the page is shown (`0x4048b0`) the labels get the caption
`" "` and the buttons are hidden; then `0x404510` refreshes the page (frequency slider,
tutorials On / Off). After that refresh the fix captions the first three labels and
shows and marks their buttons with the page's own helpers (cdecl, by element name,
looked up on the current page via `0x712440` / `0x712240`): `0x403850` caption (a wide
string), `0x4032e0` visible (element `+0x24`), `0x403280` selected (element vtable
`+0x1c`). Clicks go to `0x404690` (argument: the element, name at `+4`); ours are
handled there with the page's click sound (`0x402ab0`). The fourth row shows "Sword n/4"; its On button
gets the caption "Change" and its Off button stays hidden. A button's caption is a wide
string at `+0x34` of its text object (a label's is at `+0xc`, where `0x403850` writes),
assigned with the same string method (`0x403750`, thiscall: text, length). The captions
are German when Windows' display language is German and English otherwise; On / Off
are the game's own strings. The dark panel behind the rows
(`BlackRectangle`, lines 130 to 286 of the virtual 640×480 layout) is set again from the
layout every frame before drawing, so `ui.cpp` moves the drawn quad itself to lines 109
to 419 (106 to 442 with the sword row, which ends at line 398) while the page is shown (its texture has frayed, transparent margins: about
13.5 % of the height at the top and 8.5 % at the bottom).

## Debugging

* `[debug] verbose=1` writes detailed diagnostics to `popfix.log` (menu tracing,
  per-frame statistics every 300 frames).
* F8 logs the draw calls and device state of one frame (`cap:` lines); with
  `verbose=1` it also writes the enlarged blur targets after each draw into them as raw
  BGRA files (`popfix_rt_<n>_<w>x<h>.raw`, at most 40).
* Ctrl+F5 writes the prince's variables to `popfix_dump_<n>.bin`, for finding further
  values by comparing dumps.
