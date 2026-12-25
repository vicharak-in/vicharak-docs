#############################
Linux Development Guide
#############################

Welcome to the Axon Mini Linux Development Guide. This guide covers the
bootloader and the Linux kernel for Axon Mini (QCS6490).

U-Boot (Universal Bootloader)
-----------------------------
U-Boot initializes the hardware and loads the Linux kernel. On Axon Mini it
is stored as `u-boot.mbn` on the `uefi_a` partition.

Linux Kernel
------------
The Linux kernel is the core of the operating system. Here you can build,
customize, and install a kernel tailored for Axon Mini.

.. toctree::
   :caption: Development Guide
   :maxdepth: 3
   :titlesonly:

   u-boot/index
   Linux Kernel <linux-kernel>
