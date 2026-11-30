# Quake3e-Chuck (Custom Visual Build) 

# Fun*T|Chuck in game

A customized fork of [rorgoroth/Quake3e-UrbanTerror](https://github.com/rorgoroth/Quake3e-UrbanTerror) tailored for **Urban Terror 4.3.4**. This build enhances visual clarity, texture relief, shadow smoothness, and brightness consistency across Linux and Windows without altering game rules or requiring external shaders.

## Key Modifications

### 1. 4x Bicubic Lightmap Upscaling (`tr_bsp.c`)
* Implemented **`R_UpscaleLightmap4x`** using Catmull-Rom / Cubic Hermite interpolation (`CubicHermite`) to upscale map lightmaps by 4x at load time.
* Eliminates blocky/pixelated shadow edges on walls and floors while disabling lightmap merging (`r_mergeLightmaps`) so every lightmap benefits from smooth gradients.

### 2. CPU-Side Bump Relief & Texture Sharpening (`tr_image.c`)
* Added **`R_ApplyBumpAndSharpen`** during texture upload (`Upload32`), combining a subtle 3D diagonal luminance bevel (bump relief) with a crisp sharpening pass.
* Enhances surface readability and depth perception on older hardware (including OpenGL-only GPUs without Vulkan).

### 3. Window-Manager-Safe Brightness & Overbright (`tr_image.c`)
- Adjusted lighting and texture intensity scaling (`1.2x`) while disabling X11/SDL gamma ramp overrides to prevent screen darkening when switching virtual workspaces or using `Alt+Tab` in tiling window managers such as **i3wm**.

### 4. First-Person Weapon Viewmodel & Independent FOV (`tr_scene.c` & `tr_backend.c`)
- Added real-time position, scale, and independent FOV controls for the first-person weapon viewmodel:
  - `r_gunOffsetX` (default `"0"`): Forward/backward offset.
  - `r_gunOffsetY` (default `"0"`): Left/right offset.
  - `r_gunOffsetZ` (default `"-7"`): Up/down offset.
  - `r_gunScale` (default `"1"`): Weapon viewmodel scale.
  - `r_gunFov` (default `"110"`): Independent weapon FOV unaffected by player's FOV.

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
3. Run `quake3e.x64.exe` directly — all required libraries (including static `libcurl` for fast HTTP map downloads) are built into the standalone executable.

---

## Recommended `autoexec.cfg` Settings

To get the sharpest textures, smooth trilinear filtering, and best visual fidelity from the custom bump/sharpen and lightmap upscaling passes, add these lines to your `q3ut4/autoexec.cfg`:

```cfg
seta r_picmip "0"
seta r_texturemode "GL_LINEAR_MIPMAP_LINEAR"
seta r_detailtextures "1"
seta r_neatsky "1"
```

---

## Building from Source (Arch Linux)

### Dependencies
```bash
sudo pacman -S --needed base-devel git sdl2 curl openal mesa libx11 libxext libxrandr libxxf86vm
```

### Build for Linux
```bash
make USE_SDL=1 -j$(nproc)
```
Output binary: `build/release-linux-x86_64/quake3e.x64`

### Cross-Compile to make a Windows 64-bit binary (`MinGW-w64`)
Install the cross-compiler:
```bash
sudo pacman -S --needed mingw-w64-gcc
```
Build the standalone Windows executable:
```bash
make PLATFORM=mingw32 ARCH=x86_64 USE_CURL=1 -j$(nproc)
```
Output binary: `build/release-mingw32-x86_64/quake3e.x64.exe`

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
* Upstream Urban Terror fork: [rorgoroth/Quake3e-UrbanTerror](https://github.com)
* Base engine: [ec-/Quake3e](https://github.com)
* Licensed under the **GNU General Public License v2.0 (GPLv2)** — see `COPYING.txt` for details.
