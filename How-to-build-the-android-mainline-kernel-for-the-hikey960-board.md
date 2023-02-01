# repo sync the android-mainline source
based on [the Android Building Kernels instructions](https://source.android.com/docs/setup/build/building-kernels)
```
$ mkdir android-kernel && cd android-kernel
# Mirror could be used, like
# repo init -u https://mirrors.tuna.tsinghua.edu.cn/git/AOSP/kernel/manifest -b common-android-mainline
$ repo init -u https://android.googlesource.com/kernel/manifest -b common-android-mainline
$ repo sync ${nproc}
```
# git clone the hikey960 external modules repository
```
$ git clone -b android-mainline-linaro https://android-git.linaro.org/git/kernel/hikey-modules hikey-modules-linaro/hikey960/android-mainline
```
# building the kernel
```
$ BUILD_CONFIG=hikey-modules-linaro/hikey960/android-mainline/build.config.hikey960 build/build.sh
# the out directory could be specified via the environment variable of OUT_DIR, like
# OUT_DIR=out/hikey960-mainline BUILD_CONFIG=hikey-modules-linaro/hikey960/android-mainline/build.config.hikey960 build/build.sh
```
# artifacts path
you could find the kernel/dtb/ko files under the following directory
```
$ ll out/android-mainline/dist/Image.gz out/android-mainline/dist/hi3660-hikey960.dtb 
-rw-rw-r-- 1 liuyq liuyq 16737946 Feb  1 11:10 out/android-mainline/dist/Image.gz
-rw-rw-r-- 1 liuyq liuyq    46744 Feb  1 11:07 out/android-mainline/dist/hi3660-hikey960.dtb
$ 
```