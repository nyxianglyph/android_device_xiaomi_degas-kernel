# Kernel prebuilts for the Xiaomi 14T (`degas`)

| File | Source |
|---|---|
| `Image` | [android_kernel_xiaomi_degas](https://github.com/nyxianglyph/android_kernel_xiaomi_degas) `android-6.1.157` @ `def890ad2c20`, `degas/build.sh` (`gki_defconfig`) |
| `modules/system_dlkm/` | GKI modules of the same build (signed with its key; keep them with this `Image`) |
| `modules/vendor_boot/`, `modules/vendor_dlkm/` | Stock HyperOS `OS3.0.305.0.WNEIDXM` vendor modules, unchanged |
| `dtb/mt6897.dtb` | Stock `vendor_boot` DTB (DT table image, as the bootloader expects) |
| `dtbo.img` | Stock `dtbo` |

KMI check of this build against all stock vendor modules: 2709 CRCs match, 0 mismatches.

Update all of `Image` and `modules/system_dlkm/` together.
