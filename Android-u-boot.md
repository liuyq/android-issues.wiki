https://ci.android.com/builds/branches/aosp_u-boot-mainline/grid?selected-targets=u-boot_crosvm_aarch64&selected-targets=u-boot_pvmfw&selected-targets=u-boot_qemu_aarch64

https://ci.android.com/builds/submitted/9478496/u-boot_crosvm_aarch64/latest/logs/build.log

https://ci.android.com/builds/submitted/9478496/u-boot_pvmfw/latest/logs/build.log

https://ci.android.com/builds/submitted/9478496/u-boot_qemu_aarch64/latest/logs/build.log

https://android.googlesource.com/kernel/manifest/+/refs/heads/u-boot-mainline/default.xml

```bash
eval KCONFIG_CONFIG=/buildbot/src/android/u-boot-mainline/u-boot/configs/cf-arm64_defconfig 
/buildbot/src/android/u-boot-mainline/u-boot/scripts/kconfig/merge_config.sh -m -r \
    /buildbot/src/android/u-boot-mainline/u-boot/configs/qemu_arm64_defconfig /buildbot/src/android/u-boot-mainline/u-boot/qemu-minimal.fragment /buildbot/src/android/u-boot-mainline/u-boot/arm.fragment \
    /buildbot/src/android/u-boot-mainline/u-boot/cuttlefish.fragment \
    /buildbot/src/android/u-boot-mainline/u-boot/crosvm.fragment \
    /buildbot/src/android/u-boot-mainline/u-boot/crosvm-aarch64.fragment \
    /buildbot/src/android/u-boot-mainline/u-boot/avb_unlocked.fragment


eval KCONFIG_CONFIG=/buildbot/src/android/u-boot-mainline/u-boot/configs/pvmfw-arm64_defconfig 
/buildbot/src/android/u-boot-mainline/u-boot/scripts/kconfig/merge_config.sh -m -r \
    /buildbot/src/android/u-boot-mainline/u-boot/configs/qemu_arm64_defconfig /buildbot/src/android/u-boot-mainline/u-boot/qemu-minimal.fragment /buildbot/src/android/u-boot-mainline/u-boot/arm.fragment \
    /buildbot/src/android/u-boot-mainline/u-boot/crosvm.fragment \
    /buildbot/src/android/u-boot-mainline/u-boot/crosvm-aarch64.fragment \
    /buildbot/src/android/u-boot-mainline/u-boot/pvmfw.fragment

eval KCONFIG_CONFIG=/buildbot/src/android/u-boot-mainline/u-boot/configs/cf-arm64_defconfig
/buildbot/src/android/u-boot-mainline/u-boot/scripts/kconfig/merge_config.sh -m -r \
    /buildbot/src/android/u-boot-mainline/u-boot/configs/qemu_arm64_defconfig /buildbot/src/android/u-boot-mainline/u-boot/qemu-minimal.fragment /buildbot/src/android/u-boot-mainline/u-boot/arm.fragment \
    /buildbot/src/android/u-boot-mainline/u-boot/cuttlefish.fragment \
    /buildbot/src/android/u-boot-mainline/u-boot/avb_unlocked.fragment
```