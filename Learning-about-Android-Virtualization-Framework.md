1. Enabling KVM kernel configs
    ```
    CONFIG_HAVE_KVM=y
    CONFIG_HAVE_KVM_IRQCHIP=y
    CONFIG_HAVE_KVM_IRQFD=y
    CONFIG_HAVE_KVM_IRQ_ROUTING=y
    CONFIG_HAVE_KVM_EVENTFD=y
    CONFIG_KVM_MMIO=y
    CONFIG_HAVE_KVM_MSI=y
    CONFIG_HAVE_KVM_CPU_RELAX_INTERCEPT=y
    CONFIG_KVM_VFIO=y
    CONFIG_HAVE_KVM_ARCH_TLB_FLUSH_ALL=y
    CONFIG_KVM_GENERIC_DIRTYLOG_READ_PROTECT=y
    CONFIG_HAVE_KVM_IRQ_BYPASS=y
    CONFIG_HAVE_KVM_VCPU_RUN_PID_CHANGE=y
    CONFIG_KVM_XFER_TO_GUEST_WORK=y
    CONFIG_KVM=y
    CONFIG_PTP_1588_CLOCK_KVM=y
    ```
    but only these configs enabled do not mean that the kvm mode is available when the board booted up.
    hardware features and bootloader should support it as well
    ```
    I kvm [1] : HYP mode not available
    ``` 
    which is checked in arch/arm64/kvm/arm.c kvm_arch_init
    ```
    if (!is_hyp_mode_available()) {
        kvm_info("HYP mode not available\n");
        return -ENODEV;
    }
    ```
    while booted up successfully device with the /dev/kvm 
    ```
    I kvm [1] : IPA Size Limit: 40 bits
    I kvm [1] : vgic interrupt IRQ9
    I kvm [1] : Hyp mode initialized successfully
    ```

1. Crosvm KvmKernelIrqChip source

   [external/crosvm/devices/src/irqchip/kvm/aarch64.rs](https://cs.android.com/android/platform/superproject/+/master:external/crosvm/devices/src/irqchip/kvm/aarch64.rs;l=62;bpv=1;bpt=0) if you want to understand the KvmKernelIrqChip related problems
   ```
   # drop kvm-arm.mode=protected would help for this problem
   E crosvm  : exiting with error 1: failed to create IRQ chip
   E kvm [1] : GICv2 not supported in protected mode
   ```

2. how the command line for crosvm is generated:

   [packages/modules/Virtualization/virtualizationservice/src/crosvm.rs](https://cs.android.com/android/platform/superproject/+/master:packages/modules/Virtualization/virtualizationservice/src/crosvm.rs;l=721?q=crashkernel%3D17M&ss=android%2Fplatform%2Fsuperproject:packages%2Fmodules%2FVirtualization%2F), help understand the meaning of the options, like the --no-balloon options and the serials.
   ```
   ["--extended-status", 
        "--log-level", "info,disk=off", 
        "run", 
        "--disable-sandbox", 
        "--cid", "2051", 
        "--no-balloon", 
        "--cpus", "1",
        # /dev/ttyS0 uart device: used as the output device by bootloaders and as early console by linux 
        "--serial=type=file,path=/proc/self/fd/17 (/data/local/tmp/qemu/console.log),hardware=serial,num=1",
        # /dev/ttyS1 uart device: used to report the reason for the VM failing.
        "--serial=type=file,path=/proc/self/fd/8,hardware=serial,num=2",
        # /dev/hvc0 virtio-console device: used as the console device where kmsg is redirected to
        "--serial=type=file,path=/proc/self/fd/17 (/data/local/tmp/qemu/console.log),hardware=virtio-console,num=1",
        # /dev/hvc1 virtio-console device: used as the ramdump output
        "--serial=type=file,path=/proc/self/fd/21 (/data/misc/virtualizationservice/2051/ramdump),hardware=virtio-console,num=2",
        # /dev/hvc2 virtio-console device: used as the logcat output
        "--serial=type=file,path=/proc/self/fd/18 (/data/local/tmp/qemu/vm.log),hardware=virtio-console,num=3",
        "--initrd", "/proc/self/fd/23 (/data/local/tmp/qemu/rootfs.ext4)", 
        "--params", "root=/dev/vda", 
        "/proc/self/fd/22 (/data/local/tmp/qemu/Image)", 
        "--socket", 
        "/proc/self/fd/9", 
        "--params", 
        "crashkernel=17M"]
   ```

3. how the composite image will be created by AVF:

   [packages/modules/Virtualization/virtualizationservice/src/aidl.rs](https://cs.android.com/android/platform/superproject/+/master:packages/modules/Virtualization/virtualizationservice/src/aidl.rs;l=860?q=%22composite%22&ss=android%2Fplatform%2Fsuperproject:packages%2Fmodules%2FVirtualization%2F), when different partitions are specified with different image files. 

4. [help output of the crosvm command](https://pastebin.linaro.org/view/raw/1ed5f798)

   [external/crosvm/src/crosvm/cmdline.rs](https://cs.android.com/android/platform/superproject/+/master:external/crosvm/src/crosvm/cmdline.rs;l=1714), like descriptions for for the SerialParameters 

5. [VmConfig](https://cs.android.com/android/platform/superproject/+/master:packages/modules/Virtualization/libs/vmconfig/src/lib.rs;drc=79783873d85a62c8193ccc1c5ec0fc18221c751c;l=35) defined in packages/modules/Virtualization/libs/vmconfig/src/lib.rs

   where you could check all the possible configurations and the configs validation

6. some other links:
   
   [crosVM分析](https://www.i4k.xyz/article/stray2b/124314261), [crosVM分析 Link CSDN](https://blog.csdn.net/stray2b/article/details/124314261)
   
   [virtio iommu](https://www.i4k.xyz/article/flyaaa123/125187370), [virtio iommu CSDN](https://blog.csdn.net/flyaaa123/article/details/125187370) 

   [KVM(Kernel-based Virtual Machine)源码分析](https://www.owalle.com/2019/02/20/kvm-src-analysis/)
   [KVM 虚拟化原理2— QEMU启动过程](https://www.owalle.com/2018/12/10/kvm-boot/)