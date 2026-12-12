# Linux Upgrade Tool (upgrade_tool)

## What is Linux Upgrade Tool

Rockchip's **Linux Upgrade tool** is a proprietary solution developed by
Rockchip for flashing images onto various storage devices such as `SPI`,
`eMMC`, `SD-card`, and more. Unlike open-source
[rkdeveloptool](https://github.com/rockchip-linux/rkdeveloptool) software,
this tool does not provide access to its source code.

Instead, it is distributed solely in **binary executable** form,
allowing users to utilize the provided executable files for the purpose of
flashing images onto their desired storage devices.

## How to use Linux Upgrade Tool

(vaaman2-install-upgrade-tool)=
### Installing required system dependencies

Linux Upgrade Tool requires the following dependencies to be installed on your Debian or Ubuntu system.

```bash
sudo apt-get install libudev-dev libusb-1.0-0-dev
`````````````````````````````````````````````````

---

For other Linux distributions, please refer to the following table for the equivalent package names.

|  Debian/Ubuntu   |    Fedora    | Arch Linux |
| :--------------: | :----------: | :--------: |
|   libudev-dev    |              |            |
| libusb-1.0-0-dev | libusb-devel |   libusb   |


### Download Linux Upgrade Tool

**Download from [Vicharak GitHub](https://github.com/vicharak-in/Linux_Upgrade_Tool)**

```bash
git clone https://github.com/vicharak-in/Linux_Upgrade_Tool
```````````````````````````````````````````````````````````

(vaaman2-boot-into-maskrom-mode)=

---

### Flash eMMC image in Vaaman 2 

:::{tip}
**MaskROM mode** is a special mode that allows the board to be flashed with new firmware.
:::

To get the board into MaskROM mode, follow the steps below:

1. Connect the board to your computer using a **USB-C** cable.

2. To get Vaaman 2 in MaskRom Mode, Need to press reset button 2-3 times while holding boot button.
 
 [Watch Video tutorial to get Board in MaskRom
    Mode](https://youtu.be/rW-R1MJhBGA?si=25YRNOFCT8KS9C31)

3. Confirm that the board is in MaskROM mode by running the following command:

:::{card} sudo ./upgrade_tool ld

```bash
List of rockusb connected(1)
DevNo=1	Vid=0x2207,Pid=0x350b,LocationID=12	Mode=Maskrom	SerialNo=
``````````````````````````````````````````````````````````````````
:::

4. Using `uf` command, you can flash firmware in eMMC.

```bash
sudo ./upgrade_tool uf <Firmware_Image>.img
```````````````````````````````````````````

Example:

```bash
sudo ./upgrade_tool uf V1.0_vicharak_vaaman2-6.1-04032025-ubuntu-noble-emmc.img
```````````````````````````````````````````````````````````````````````````````

You will see this type of process: 

```bash
[sudo] password for vicharak:
Loading firmware...
Support Type:330C FW Ver:8.1.00 FW Time:2023-07-07 14:11:41
Loader ver:1.1e Loader Time:2023-07-07 14:11:08
Start to upgrade firmware...
Download Boot Start
Download Boot Success
Wait For Maskrom Start
Wait For Maskrom Success
Test Device Start
Test Device Success
Check Chip Start
Check Chip Success
Get FlashInfo Start
Get FlashInfo Success
Prepare IDB Start
Prepare IDB Success
Download IDB Start
Download IDB Success
Download Firmware Start
Download Image... (12%)
```````````````````````
:::{tip}
For more guidance, Watch Tutorial video on [How To Flash Image in eMMC ?](https://www.youtube.com/watch?v=O40fGwKvf_c&ab_channel=Vicharak)
:::


### Flash RAW image in Vaaman 2

1. Check whether device is in MaskRom Mode or not.

```bash
sudo ./upgrade_tool ld
``````````````````````
Below, output will be shown.

```bash
List of rockusb connected(1)
DevNo=1	Vid=0x2207,Pid=0x350b,LocationID=12	Mode=Maskrom	SerialNo=
``````````````````````````````````````````````````````````````````

2. [Download RK3588 SPL Loader](https://downloads.vicharak.in/vicharak-vaaman2/rk3588_spl_loader_v1.14.113.bin)

3. Flash SPL Loader using **db**.

```bash
sudo ./upgrade_tool db rk3588_spl_loader_v1.14.113.bin
``````````````````````````````````````````````````````

4. Flash image using **wl** command.

```bash
sudo ./upgrade_tool wl 0 <Version_vicharak-vaaman2-Kernel_Version_Date-ubuntu_version-raw.img>
``````````````````````````````````````````````````````````````````````````````````````````````

:::{note}
You can download Vaaman 2 raw and eMMC images from here : https://downloads.vicharak.in/vicharak-vaaman2/
:::

You will see this type of process:

```bash
[sudo] password for vicharak:
Loading firmware...
Support Type:330C FW Ver:8.1.00 FW Time:2023-07-07 14:11:41
Loader ver:1.1e Loader Time:2023-07-07 14:11:08
Start to upgrade firmware...
Download Boot Start
Download Boot Success
Wait For Maskrom Start
Wait For Maskrom Success
Test Device Start
Test Device Success
Check Chip Start
Check Chip Success
Get FlashInfo Start
Get FlashInfo Success
Prepare IDB Start
Prepare IDB Success
Download IDB Start
Download IDB Success
Download Firmware Start
Download Image... (12%)
```````````````````````

5. Reset Device using reset buttton on board or you can run below command.

```bash
sudo ./upgrade_tool rd
``````````````````````

:::{note}
Upon completion of the flashing process, the board will automatically reboot twice to install essential packages and apply necessary changes.
Please allow a few minutes for the process to finalize.
:::

### To Erase the flash

```bash
sudo ./upgrade_tool ef <Firmware_Image>
```````````````````````````````````````

Example:

```bash
sudo ./upgrade_tool ef V1.0_vicharak_vaaman2-6.1-04032025-ubuntu-noble-emmc.img
```````````````````````````````````````````````````````````````````````````````

:::{warning}
Firmware Image should be the same image which you have flashed in Vaaman 2 eMMC. 
:::

### Data Recovery

To recover data from your eMMC, you can use the `upgrade_tool rl <offset> <size> output.img` command. This command allows you to read a specific range of sectors from the eMMC and save it as an image file.

1. **Calculate Offset and Size**:
   Determine the offset and size of the partition you want to recover. The offset is where the partition starts, and the size is the number of sectors in the partition. This is the standard for Vaaman 2:

   ```bash
    Device           Start      End  Sectors  Size Type
    /dev/mmcblk0p1   16384    24575     8192    4M Linux filesystem
    /dev/mmcblk0p2   24576    32767     8192    4M Linux filesystem
    /dev/mmcblk0p3   32768  1081343  1048576  512M Linux filesystem
    /dev/mmcblk0p4 1081344  1671167   589824  288M Linux filesystem
    /dev/mmcblk0p5 1671168  2195455   524288  256M Linux filesystem
    /dev/mmcblk0p6 2195456 61071326 58875871 28.1G Linux filesystem
   ```

   The partition starts at sector `2195456` and has a size of `58875871`.

3. **Run the Data Recovery Command**:
   Use the `upgrade_tool rl <offset> <size> rootfs.img` command to read the partition data and save it as an image file. Replace `<offset>` and `<size>` with the actual values from your `fdisk` output.

   ```bash
    sudo ./upgrade_tool rl 0x218000 0x3826c9f rootfs.img
   ```

   This command will read the first partition (starting at sector `0x218000`) with a size of `0x3826c9f` and save it as `rootfs.img`.

4. **Extract Data from the Image File (Optional)**:
   You should now be able to mount this file and read the data.

   ```bash
   mkdir /mnt/recovery
   sudo mount -o loop rootfs.img /mnt/recovery
   ls /mnt/recovery
   ```

By following these steps, you should be able to recover data from your eMMC using `upgrade_tool`.

::::

<!-- Commented out:
:::{seealso}
[vaaman2 Linux starting guide](linux-start-guide.md)
[Frequently Asked Questions](../../faq.rst)
:::
-->