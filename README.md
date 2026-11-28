# LineageOS 14.1 for Samsung Galaxy Grand Prime VE LTE (`grandprimevelte` / SM-G531F)

Local manifest and AOSP tree patches required on top of `LineageOS/android` (`cm-14.1`) to build LineageOS 14.1 for `grandprimevelte` (PXA1908 / Vivante GC7000UL).

## Source Repositories
- Kernel (GPLv2): https://github.com/windowskey02/android_kernel_samsung_grandprimevelte
- Device tree: https://github.com/windowskey02/android_device_samsung_grandprimevelte
- Common tree: https://github.com/windowskey02/android_device_samsung_pxa1908-common
- Marvell SELinux: https://github.com/windowskey02/android_device_marvell_sepolicy
- Wireless Daemon: https://github.com/windowskey02/android_hardware_marvell_MarvellWirelessDaemon
- Audio HAL: https://github.com/windowskey02/android_hardware_marvell_audio

## Patches Included (`patches/`)
- `frameworks_native.patch` — Nemirtingas `GraphicBuffer` constructor shim + `ro.sf.disable_hwc` support in `SurfaceFlinger_hwc1.cpp`
- `frameworks_base.patch` — Nemirtingas `Zygote` patch
- `system_core.patch` — `mkbootimg` PXA1908 `--dt` / `--unknown` build fix
- `system_extras.patch` — guard `mkimage` when `BOARD_PROVIDES_MKIMAGE=true`
- `external_busybox.patch` — fix `CROSS_COMPILE :=` override
- `packages_apps_FMRadio.patch` — FMRadio JNI build fix

## How to Sync & Apply
```bash
repo init -u https://github.com/LineageOS/android.git -b cm-14.1
mkdir -p .repo/local_manifests
cp local_manifests/grandprimevelte.xml .repo/local_manifests/
repo sync -j4

git -C frameworks/native apply /path/to/patches/frameworks_native.patch
git -C frameworks/base apply /path/to/patches/frameworks_base.patch
git -C system/core apply /path/to/patches/system_core.patch
git -C system/extras apply /path/to/patches/system_extras.patch
git -C external/busybox apply /path/to/patches/external_busybox.patch
git -C packages/apps/FMRadio apply /path/to/patches/packages_apps_FMRadio.patch

. build/envsetup.sh
lunch lineage_grandprimevelte-userdebug
make -j4 bacon
```

## Credits
- **Nemirtingas** — original `grandprimevelte` / `pxa1908-common` LineageOS 14.1 bring-up, kernel, Marvell HALs, and vendor blobs
- **LineageOS Team** — LineageOS 14.1 (`cm-14.1`)
- **Samsung Open Source Release Center (OSRC)** — stock SM-G531F kernel source
- **OmniROM / TWRP** — TWRP recovery & busybox
