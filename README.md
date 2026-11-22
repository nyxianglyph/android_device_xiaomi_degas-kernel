# Kernel prebuilts for the Xiaomi 14T (`degas`)

| File | Source |
|---|---|
| `Image` | [android_kernel_xiaomi_degas](https://github.com/nyxianglyph/android_kernel_xiaomi_degas) `android-6.1.157` @ `376b37163971`, `degas/build.sh` (`gki_defconfig`), KernelSU v3.3.1 built in |
| `modules/system_dlkm/` | GKI modules of the same build (signed with its key; keep them with this `Image`) |
| `modules/vendor_boot/`, `modules/vendor_dlkm/` | Stock HyperOS Global `OS3.0.305.0.WNEMIXM` vendor modules (built for GKI 6.1.138, KMI-compatible), unchanged |
| `dtb/mt6897.dtb` | Stock `vendor_boot` DTB (DT table image, as the bootloader expects) |
| `dtbo.img` | Stock `dtbo` |

KMI check of this build against the stock Indonesia and Global vendor modules: 2709 CRCs match, 0 mismatches;
struct layouts (task_struct, cred, file, inode, super_block, mm_struct) are the same as without KernelSU.

Root: KernelSU v3.3.1 (`CONFIG_KSU=y`), use the official manager `me.weishu.kernelsu`.

Update all of `Image` and `modules/system_dlkm/` together.
