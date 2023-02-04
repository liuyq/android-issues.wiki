1. Linaro CI Build scripts
   1. [96boards-reference-uefi-staging.yaml](https://git.linaro.org/ci/job/configs.git/tree/96boards-reference-uefi-staging.yaml)
   1. [rpb-uefi/staging/builders.sh](https://git.linaro.org/ci/job/configs.git/tree/rpb-uefi/staging/builders.sh)
   1. 96boards-hikey-uefi-openplatformpkg.yaml
1. Repositories
   | Board | URL | Hikey  | Hikey960 | Description |
   | ----- | ----- | ----- | ----- | ----- |
   | arm-trusted-firmware | https://git.trustedfirmware.org/TF-A/trusted-firmware-a.git | origin/integration | origin/integration | Description |
   | edk2 | https://github.com/96boards-hikey/edk2.git | origin/testing/hikey960_v2.5 | origin/testing/hikey960_v2.5 | https://git.linaro.org/uefi/linaro-edk2.git |   
   | l-loader | https://github.com/96boards-hikey/l-loader.git | testing/hikey960_v1.2 | testing/hikey960_v1.2 | Description |
   | optee_os | https://github.com/OP-TEE/optee_os.git | 3.0.0 | 3.0.0 | Description |
   | OpenPlatformPkg | https://github.com/96boards-hikey/OpenPlatformPkg.git | testing/hikey960_v1.3.4 | testing/hikey960_v1.3.4 | https://git.linaro.org/uefi/OpenPlatformPkg.git |
   | uefi-tools | https://git.linaro.org/uefi/uefi-tools.git | master  | master | Description |
   
1. Clone Repositories
   ```
   $ git clone --depth 1 https://github.com/96boards-hikey/atf-fastboot.git
   $ git clone https://git.trustedfirmware.org/TF-A/trusted-firmware-a.git arm-trusted-firmware && \
             cd arm-trusted-firmware && git checkout -b stable-baseline origin/integration && cd -
   $ git clone https://github.com/96boards-hikey/edk2.git edk2 && \
             cd edk2 && git checkout -b stable-baseline origin/testing/hikey960_v2.5 && git submodule update --init --recursive && cd -
   $ git clone --depth 1 -b testing/hikey960_v1.2 https://github.com/96boards-hikey/l-loader.git l-loader
   $ git clone https://github.com/OP-TEE/optee_os.git optee_os && \
             cd optee_os && git checkout -b stable-baseline 3.0.0 && cd -
   $ git clone -b testing/hikey960_v1.3.4 https://github.com/96boards-hikey/OpenPlatformPkg.git OpenPlatformPkg && \
             cd edk2 && rm -rf OpenPlatformPkg && ln -s ../OpenPlatformPkg && cd -
   $ git clone -b master https://git.linaro.org/uefi/uefi-tools.git uefi-tools
   ```
1. Build
   ```
    $ export BUILD_PATH=${PWD}/
    $ export EDK2_DIR=${BUILD_PATH}/edk2
    $ export OPP_DIR=${BUILD_PATH}/OpenPlatformPkg
    $ export ATF_DIR=${BUILD_PATH}/arm-trusted-firmware
    $ export OPTEE_OS_DIR=${BUILD_PATH}/optee_os
    $ export UEFI_TOOLS_DIR=${BUILD_PATH}/uefi-tools
    $ export LOADER_DIR=${BUILD_PATH}/l-loader

    $ cd ${BUILD_PATH}//edk2 && ln -sf ../OpenPlatformPkg && cd -
    $ cd ${BUILD_PATH}/l-loader
    $ sed -i s/#GENERATE_PTABLE=1/GENERATE_PTABLE=1/g build_uefi.sh
    $ sed -i s/BUILD_OPTION=DEBUG/BUILD_OPTION=RELEASE/g build_uefi.sh
    $ ./build_uefi.sh hikey
   ```
