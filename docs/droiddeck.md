# DroidDeck

Build, install and verify this driver as the **DroidDeck** display/compositor driver on the Retroid Pocket
Duo (Droid-Deck guest environment, Android 16). Verified end to end on 2026-12-18 with build
`710_720_722_v7.1`.

## Why DroidDeck only needs the Android (bionic) build

DroidDeck's display compositor runs in the host Android (bionic) process and loads the imported package's
`libvulkan_freedreno.so` as its Vulkan ICD. The `BUILD_TARGET=android` build is exactly the package
DroidDeck consumes — no glibc/Linux build is needed. The package is the standard Adrenotools format:
`meta.json` + `libvulkan_freedreno.so` at the zip root (the same layout the in-app "Import an AdrenoTools
zip" picker expects).

## Build

```sh
MESA_REF=74920caaa0bed55313e7af00036c61515621913b \
  BUILD_TARGET=android BUILD_VERSION=7.1 bash turnip_builder.sh
```

`turnip_builder.sh` fetches Mesa at `MESA_REF` from `gitlab.freedesktop.org/mesa/mesa`, applies the active
`patches/` set and writes the zip to `out/Turnip-710-720-722-v<version>.zip` plus provenance files
(`out/build-info.env` with the Mesa commit and NDK, `out/patches-base.txt` with every applied patch).
Requirements (meson, flex, bison, glslangValidator, Android NDK) are documented in the builder header; the
verified build used NDK r29 (API 35 toolchain).

## Install on the Duo

1. Copy the zip to the device, e.g. `adb push out/Turnip-710-720-722-v7.1.zip /sdcard/Download/`.
2. In DroidDeck open the driver settings and use **"Import an AdrenoTools zip"** to pick the zip.
3. Check the install log at
   `/sdcard/Android/data/com.droiddeck.launcher/files/driver-setup.txt`; a successful import records
   `install.begin`, then `install.ready driver=<package name> library=libvulkan_freedreno.so`, then
   `compositor.start`.

Switching drivers — including reverting to the stock DroidDeck turnip — is the same picker: import the
other package.

## Runtime environment

DroidDeck injects `TU_DEBUG`, `VK_DRIVER_FILES`, `VK_ICD_FILENAMES` and a shader-cache path into the
session, so turnip logging (`TU_DEBUG=...`) and driver selection are reachable from the session without any
extra setup on the device.

## Verified on hardware (2026-12-18)

Driver A/B under DroidDeck on the Duo; workload: Sifu (Steam/Proton). The Sifu main-menu art at the pixel
checked renders RGB(96,25,20) on native Android:

| Display driver | Result |
|---|---|
| Stock DroidDeck turnip 25.1.0 | Sifu does not boot at all |
| Turnip-Duo v5.1 | Boots to the menu, but blueshifted: the pixel rendered RGB(10,14,92) |
| **710 720 & 722 v7.1** | **Menu renders with correct colors (pixel = RGB(96,25,20))** |

A later Sifu crash on menu input was guest-side, not driver-side: only the Proton game process died
(lowmemorykiller OOM/SIGKILL on the menu-to-level asset-load spike; no kgsl hang or reset, no ICD fault, and
the DroidDeck host plus guest env, gamescope and Steam all survived). v7.1 is the driver to keep on the Duo.

### v5.1 blueshift root cause (fixed in v7.1)

Mesa `74920caaa0be`'s SUBPASS_FENCE series gated the subpass-barrier `FD_CACHE_INVALIDATE + WFI` inside
`CP_COND_REG_EXEC(RENDER_MODE == SYSMEM)`, but `tu_subpass_barrier(..., true)` is emitted *before*
`tu6_sysmem_render_begin` sets `RM6_DIRECT_RENDER`. The conditional skips the invalidate, so offscreen
sysmem RTT textures keep stale UCHE lines — the blue cast, plus a hang on the present path.
`patches/25-tu-fix-subpass-fence-sysmem.py` restores the unconditional `FD_CACHE_INVALIDATE + WFI`. This is
a general Mesa main regression, not Duo-specific, and is worth reporting to Mesa upstream.

## Provenance of the verified build

- Source: this repository, `main`, commit `766b5ef` (Turnip Duo v7.1) — exactly the upstream source, no
  local modifications.
- Mesa: 27.0.0-devel @ `74920caaa0bed55313e7af00036c61515621913b` (2026-10-21).
- Build: `BUILD_TARGET=android BUILD_VERSION=7.1` via `turnip_builder.sh`; reports "Mesa 27.0.0 Vulkan
  1.4.363".
- GMEM config: the upstream FD722 defaults from `patches/57-fd722-duo.py` (num_ccu = 1, tile_align_h = 16,
  highest_bank_bit = 15, cs_shared_mem_size = 32 KiB).
- Package: `out/Turnip-710-720-722-v7.1.zip` — `meta.json` (minApi 28, bionic) +
  `libvulkan_freedreno.so` (13,494,792 bytes), zip sha256
  `6b050c13fbbef72b85575e4782969bc0a060f800060381031a0b4ffd3abc17c1`.
