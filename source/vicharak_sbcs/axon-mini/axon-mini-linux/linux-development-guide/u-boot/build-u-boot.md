(build-axon-mini-u-boot)=

# U-Boot (Universal Boot Loader)

## What actually is u-boot?

U-Boot `Das U-Boot` is an open-source bootloader that can be used on various
platforms such as ARM, X86, MIPS, RISC-V and many more.
It is the Universal Boot Loader project and is actually used to boot the
Linux kernel in your Vicharak board.

:::{note}
More information on u-boot can be found on [U-Boot Wikipedia](https://en.wikipedia.org/wiki/Das_U-Boot).
:::

:::{important}
On Axon Mini (QCS6490), U-Boot replaces the Qualcomm UEFI bootloader. The
build produces `u-boot.mbn`, which the Debian image writes to the `uefi_a`
partition.
:::

## Build Vicharak Axon Mini u-boot from source

:::{warning}
It is recommended to use **Ubuntu 20.04** and Higher or **Debian 11**
and Higher environment for building.
:::

### Installing the system dependencies

```bash
sudo apt update -y

sudo apt-get install -y build-essential bc bison flex libssl-dev \
    libncurses-dev git device-tree-compiler gcc-aarch64-linux-gnu \
    python3 python3-dev python3-pyelftools python3-setuptools swig \
    python3-cryptography
```

`python3-cryptography` is required by `mkmbn`, which wraps the U-Boot binary
in the Qualcomm MBN format.

### Getting the source

The U-Boot source for Axon Mini is on the `qcm` branch of
[Vicharak's GitHub](https://github.com/vicharak-in/vicharak-linux-u-boot).

```bash
git clone -b qcm https://github.com/vicharak-in/vicharak-linux-u-boot.git
cd ~/vicharak-linux-u-boot
```

### Compiling Axon Mini u-boot

`qcm6490_defconfig` is the QCM6490 defconfig. Its default device tree is
RB3 Gen 2, so Axon Mini must set the device tree before building.

```bash
make qcm6490_defconfig
./scripts/config --set-str CONFIG_DEFAULT_DEVICE_TREE "qcom/qcs6490-vicharak-axon-mini"
./scripts/config --set-str CONFIG_OF_LIST "qcom/qcs6490-vicharak-axon-mini"
make olddefconfig
```

Check the result:

```bash
grep -E 'CONFIG_DEFAULT_DEVICE_TREE|CONFIG_OF_LIST' .config
```

The output must be:

```text
CONFIG_DEFAULT_DEVICE_TREE="qcom/qcs6490-vicharak-axon-mini"
CONFIG_OF_LIST="qcom/qcs6490-vicharak-axon-mini"
```

Then build:

```bash
cd ~/vicharak-linux-u-boot
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm
make -j"$(nproc)"
```

A successful build produces `u-boot.mbn` in the U-Boot directory.

```bash
ls -l u-boot.mbn
```

(flash-axon-mini-u-boot)=

## How to flash or upgrade u-boot

Download the Debian image from
[Axon Mini Downloads](../../../axon-mini-downloads.rst). Extract it and enter
the extracted directory. That directory contains `prog_firehose_ddr.elf`,
`rawprogram*.xml`, `patch*.xml`, and the partition files named by the XML.

Copy the newly built `u-boot.mbn` into that directory.

Put the board in EDL mode. See
[Entering EDL Mode](../../linux-usage-guide/linux-qdl-tool.rst).

```bash
# 1. Board in EDL: back up
sudo ~/QDL_2.7.1_Linux_x64/qdl --storage emmc prog_firehose_ddr.elf read uefi_a uefi_a_backup.mbn

# 2. Check the size
ls -l uefi_a_backup.mbn u-boot.mbn

# 3. Enter EDL again (if it is not), then write
sudo ~/QDL_2.7.1_Linux_x64/qdl --storage emmc prog_firehose_ddr.elf write uefi_a u-boot.mbn
```

If the board uses UFS, replace `--storage emmc` with `--storage ufs`.

If the board does not boot after the write, enter EDL mode again and restore
the backup:

```bash
sudo ~/QDL_2.7.1_Linux_x64/qdl --storage emmc prog_firehose_ddr.elf write uefi_a uefi_a_backup.mbn
```

## Verify U-Boot

Connect the serial console as described in
[Axon Mini serial console](../../../axon-mini-getting-started.rst). The baud
rate is `115200`.

Power on the board and watch the serial log. U-Boot prints a version string
during boot, for example:

```text
U-Boot 2026.10 (Mon DD YYYY - HH:MM:SS +0000)
```

:::{seealso}
[How to build the Linux kernel](#build-axon-mini-linux-kernel)

[QDL Flash Tool Guide](../../linux-usage-guide/qdl-tool-guide.rst)
:::
