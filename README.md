# Quake3e-Chuck (Custom Client & Server Build)

# Fun*T|Chuck in game

A customized fork of [rorgoroth/Quake3e-UrbanTerror](https://github.com/rorgoroth/Quake3e-UrbanTerror) tailored for **Urban Terror 4.3.4**. This build enhances visual clarity, texture relief, shadow smoothness, brightness consistency, and client/server gameplay features across Linux and Windows without requiring external shaders or modifying the QVM.

---

## Key Client & Visual Modifications

### 1. 4x Bicubic Lightmap Upscaling (`tr_bsp.c` & `tr_shader.c`)
* Implemented **`R_UpscaleLightmap4x`** using Catmull-Rom / Cubic Hermite interpolation (`CubicHermite`) to upscale map lightmaps by 4x at load time (supported in both OpenGL and Vulkan renderers).
* Eliminates blocky/pixelated shadow edges on walls and floors while disabling lightmap merging (`r_mergeLightmaps`) and vertex-lighting overrides (`r_vertexLight`) so every surface benefits from smooth gradients.

### 2. CPU-Side Bump Relief, Texture Sharpening & Decal Protection (`tr_image.c`)
* Added **`R_ApplyBumpAndSharpen`** during texture upload (`Upload32`), combining a subtle 3D diagonal luminance bevel (bump relief) with a highlight/shadow-safe sharpening pass.
* Implemented **`R_IsDecalTexture`** to automatically detect alpha-blended textures and neutral-corner decals (`128` / `255` / `0`), preventing square artifacts or unintended brightness shifts on decals.
* Disabled `r_picmip` downscaling so world and model textures always load at full crisp resolution.

### 3. Window-Manager-Safe Brightness & Unlocked `r_intensity` (`tr_image.c`, `tr_init.c` & `cvar.c`)
* Adjusted default texture intensity scaling (`r_intensity "1.1"`, unlocked from `CVAR_ROM` / `CVAR_CHEAT` and protected against QVM resets below `1.0`) while disabling X11/SDL hardware gamma ramp overrides (`tr.overbrightBits = 0`, `applyGamma = qfalse`).
* Prevents screen darkening when switching virtual workspaces or using `Alt+Tab` in tiling window managers such as **i3wm**.

### 4. First-Person Weapon Viewmodel & Independent FOV (`tr_scene.c`, `tr_backend.c` & `tr_init.c`)
* Added real-time position, scale, and independent FOV controls for the first-person weapon viewmodel (OpenGL & Vulkan):
  - `r_gunOffsetX` (default `"0"`): Forward/backward offset.
  - `r_gunOffsetY` (default `"0"`): Left/right offset.
  - `r_gunOffsetZ` (default `"-3"`): Up/down offset.
  - `r_gunScale` (default `"1"`): Weapon viewmodel scale.
  - `r_gunFov` (default `"110"`): Independent weapon FOV unaffected by player's FOV.

### 5. Green Tactical Laser Sight (`tr_scene.c` & `tr_init.c`)
* Added **`r_greenLaser`** (default `"1"`, archived) to replace the default red tactical laser beam, fast-movement trail, and laser dot (`laserShader` / `gfx/laser/red`) with a cleaner, high-visibility green laser (`RGB 0, 255, 0`) with balanced transparency.

### 6. Network & Client Cvar Unlocks (`cl_cgame.c` & `cvar.c`)
* Unlocked **`snaps`** from `CVAR_CHEAT` and set its default to **`"40"`**, preventing the cgame QVM from locking or resetting it.
* Blocked forced QVM attempts to cap **`rate`** down to `32000`.
* Added client-side prediction support for **`sv_teamNoBlock`** so teammate collisions match smoothly on the client without rubberbanding.

---

## Key Server Modifications

### 1. Teammate Anti-Block (`sv_world.c`, `sv_init.c` & `cl_cgame.c`)
* Added **`sv_teamNoBlock`** (default `"0"`, `CVAR_SERVERINFO | CVAR_SYSTEMINFO`) to disable physical player-to-player collision (`MASK_PLAYERSOLID`) between teammates while still allowing bullets, knife hits, medkits, and player name traces to register normally.

### 2. Colored Player Names (`sv_init.c`)
* Added **`sv_colourNames`** (default `"1"`, archived) to preserve Quake color codes (`^1`–`^7`) in player names (`CS_PLAYERS`) when the Urban Terror QVM updates client userinfo (MinMod-style).

### 3. Global Broadcast Sound Command (`sv_ccmds.c`)
* Added the **`globalsound <sound_path> [event_id]`** server/RCON command (gated by `sv_globalSound`), dynamically registering the sound in `CS_SOUNDS` and broadcasting it to all active players (`EV_GLOBAL_SOUND` / `60` by default).

### 4. Unlocked 40Hz Server Tickrate (`sv_game.c` & `sv_init.c`)
* Set default **`sv_fps`** to **`"40"`** and prevented the server QVM from locking or resetting it back to `20`.

---

## Installation & Usage

### Linux (`x86_64`)
1. Download `quake3e.x64` from the [Releases](../../releases) page (or build it from source).
2. Copy the binary into your Urban Terror installation directory (next to `q3ut4/`).
3. Make it executable and launch:
   ```bash
   chmod +x quake3e.x64
   ./quake3e.x64
   ```

### Windows (`x86_64`)
1. Download `quake3e.x64.exe` from the [Releases](../../releases) page.
2. Place `quake3e.x64.exe` inside your Urban Terror folder (next to `Quake3-UrT.exe` and `q3ut4/`).
3. Run `quake3e.x64.exe` directly — all required libraries (including static `libcurl` and built-in `psl_stub.c` for fast HTTP map downloads) are compiled into the standalone executable.

---

## Recommended `autoexec.cfg` Settings

To get the sharpest textures, smooth trilinear filtering, and best visual fidelity from the custom bump/sharpen, green laser, and lightmap upscaling passes, add these lines to your `q3ut4/autoexec.cfg`:

```cfg
seta r_picmip "0"
seta r_texturemode "GL_LINEAR_MIPMAP_LINEAR"
seta r_detailtextures "1"
seta r_neatsky "1"
seta r_intensity "1.1"
seta r_greenLaser "1"
```

---

## Building from Source (Arch Linux)

### Dependencies
```bash
sudo pacman -S --needed base-devel git sdl2 curl openal mesa libx11 libxext libxrandr libxxf86vm
```

### Build server for Linux
```bash
make BUILD_CLIENT=0 BUILD_SERVER=1 -j$(nproc)
```
Output binary: `build/release-linux-x86_64/quake3e.ded.x64`

### Build client for Linux
```bash
make BUILD_CLIENT=1 BUILD_SERVER=0 USE_SDL=1 USE_CURL=1 -j$(nproc)
```
Output binary: `build/release-linux-x86_64/quake3e.x64`

### Cross-Compile to make a Windows client 64-bit binary (`MinGW-w64`)
Install the cross-compiler:
```bash
sudo pacman -S --needed mingw-w64-gcc
```
Build the standalone Windows executable:
```bash
make PLATFORM=mingw64 ARCH=x86_64 CROSS_PREFIX=release-mingw64-x86_64 BUILD_CLIENT=1 BUILD_SERVER=0 -j$(nproc)
```
Output binary: `build/release-mingw64-x86_64/quake3e.x64.exe`

---

## Screenshots

| Night (`ut4_austria`) | Casa mkt (`ut4_casa`) |
| :---: | :---: |
| ![ut4_abbey](screenshots/austria.png) | ![ut4_casa](screenshots/casa.png) |
| :---: | :---: |
| Casa Fount  (`ut4_casa`) | Derelict (`ut4_casa`) | 
| ![ut4_casa](screenshots/casa_2.png) | ![ut4_derelict_b5](screenshots/derelict.png) |
| :---: | :---: |
| Tohunga (`ut4_tohunga_b8`) | Prague (`ut4_prague`) |
| ![ut4_tohunga_b8](screenshots/tohunga_b8.png) | ![ut4_prague](screenshots/prague.png) |
| :---: | :---: |
| Chuck_b6  (`ut4_chuck_b6`) | Chuck_b6  (`ut4_chuck_b6`)
| ![ut4_chuck_b6](screenshots/ut4_chuck_b6.png) | ![ut4_chuck_b6](screenshots/ut4_chuck_b62.png) |

## Credits & License
* Upstream Urban Terror fork: [rorgoroth/Quake3e-UrbanTerror](https://github.com/rorgoroth/Quake3e-UrbanTerror)
* Base engine: [ec-/Quake3e](https://github.com/ec-/quake3e)
* Licensed under the **GNU General Public License v2.0 (GPLv2)** — see `COPYING.txt` for details.
