
| Kernel | AOSP | BootToHomescreen | BootAnimation | LCD | HDMI | Date |
|  ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| [kernel-pinned-manifest.xml.zip](https://github.com/liuyq/android-issues/files/11403333/kernel-pinned-manifest.xml.zip) | [pinned-manifest.xml.zip](https://github.com/liuyq/android-issues/files/11403332/pinned-manifest.xml.zip) | Yes | NO | Yes | Yes | Mar 20, 2023, 8:24 AM |
| [kernel-pinned-manifest.xml.gz](https://github.com/liuyq/android-issues/files/11403340/kernel-pinned-manifest.xml.gz) | [pinned-manifest.xml.gz](https://github.com/liuyq/android-issues/files/11403339/pinned-manifest.xml.gz) | NO | Yes | Yes | Yes | Mar 27, 2023, 1:16 AM  |
| [kernel-pinned-manifest.xml.zip](https://github.com/liuyq/android-issues/files/11426691/kernel-pinned-manifest.xml.zip) | [pinned-manifest.xml.zip](https://github.com/liuyq/android-issues/files/11426689/pinned-manifest.xml.zip) | Yes | No[1] | Yes | Yes | May 8, 2023, 6:14 AM |
| [kernel-pinned-manifest.xml.zip](https://github.com/liuyq/android-issues/files/11426691/kernel-pinned-manifest.xml.zip) | [pinned-manifest.xml.zip](https://github.com/liuyq/android-issues/files/11426689/pinned-manifest.xml.zip) | Yes | No[1] | Yes | Yes | May 8, 2023, 6:14 AM |
| [kernel-pinned-manifest.xml.zip](https://github.com/liuyq/android-issues/files/11780191/kernel-pinned-manifest.xml.zip) | [pinned-manifest.xml.zip](https://github.com/liuyq/android-issues/files/11780190/pinned-manifest.xml.zip) | Yes | No[1] | Yes | Yes | Jun 17, 2023, 12:19 AM 




[1]: BootAnimation is enabled with the commit [Request correct rendering type for EGL config](https://android.googlesource.com/platform/frameworks/base/+/d93f7b274b1ecc6e62e69d2be08cf48a34e5a65f), but there seems to be a problem with the EGL implementation of X15 or a problem with the packages/services/Car/car_product/bootanimations/bootanimation-832.zip file, it causes OOM problem for the x15 auto build, currently it's reverted for now.
