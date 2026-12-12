########
SATA
########

.. note::

   The Vicharak Vaaman 2 board includes a native SATA 3.0 interface designed
   to connect SATA drives. This page documents how to use the SATA interface
   on the board.

Overview
------------

- The SATA interface on the Vicharak Vaaman 2 board is exposed to the host
  operating system as a standard storage device (e.g., ``/dev/sda`` or
  ``/dev/sdX``).
- The board provides:

  - 1× SATA 3.0 (1 lane) on a 22-pin standard SATA connector.
  - 1× SATA 3.0 multiplexed with PCIe 2.0 on a 30-pin FPC connector.

- The interface is designed for straightforward data transfer, drive
  management, and typical OS-level tooling (partitioning, formatting,
  mounting, SMART monitoring).

.. image:: /_static/images/rk3588-vaaman2/vaaman2-30-pin-fpc-connector.webp
   :width: 70%
   :alt: Vaaman 2 SATA 3.0/PCIe 2.0 30-pin FPC connector pinout

SATA connector and power
----------------------------

The 30-pin FPC connector carries the SATA 3.0 (or PCIe 2.0) data signals along
with the 12V, 5V, and 3.3V power rails required by a SATA drive.

**30-Pin SATA 3.0/PCIe 2.0 FPC Connector Pinout:**

.. table::

   ======  =====================================
   Pin     Signal
   ======  =====================================
   01      GND
   02      PCIE20_0_CLK_P
   03      PCIE20_0_CLK_N
   04      GND
   05      PCIE20_0_TX/SATA30_0_TX_P
   06      PCIE20_0_TX/SATA30_0_TX_N
   07      GND
   08      PCIE20_0_RX/SATA30_0_RX_N
   09      PCIE20_0_RX/SATA30_0_RX_P
   10      GND
   11      PCIEX1_0_WAKEn_M1_H
   12      PCIEX1_0_PERSTn_M1_H
   13      PCIEX1_0_CLKREQn_M1_L
   14      GND
   15      GND
   16      12V
   17      12V
   18      12V
   19      GND
   20      GND
   21      5V
   22      5V
   23      5V
   24      GND
   25      GND
   26      3.3V
   27      3.3V
   28      3.3V
   29      3.3V
   30      3.3V
   ======  =====================================

.. note::

   SATA0 is routed through Combo PHY0, which is configured for SATA by default.
   If SATA is not detected, enable **Enable SATA0 on Combo PHY0 Vaaman 2 v0.1**
   in ``vicharak-config`` and reboot the board.

Getting started
-------------------

.. figure:: /_static/images/rk3588-axon/axon-hat-sata.webp
   :width: 50%
   :alt: Vicharak SATA Adapter Board

   Vicharak SATA Adapter Board for Vaaman 2

.. note::

    The SATA adapter board is not hot-pluggable. Connect it while Vaaman 2 is
    powered off; SATA devices are enumerated only during boot.

.. note::

    In the following commands, the SATA storage device is represented as
    /dev/sdX. Use the lsblk command to determine the correct device name
    assigned by the Linux system, and replace /dev/sdX accordingly before
    executing the commands.


- Steps:

  1) Connect the SATA drive to the Vicharak SATA adapter board, then connect
     the adapter to the Vaaman 2 board using the FPC cable as shown in the
     image above.
  2) Power on the board and boot into the operating system.
  3) Confirm the OS detects the drive:

     .. code-block:: bash

        lsblk
        sudo dmesg | grep -i sata

     to verify /dev/sdX (e.g., /dev/sda or /dev/sdb) appears.
  4) Partition and format the drive as needed:

     - Create a partition table and partitions.
     - Create filesystems (e.g., ext4, xfs).
  5) Mount the filesystem:
     - Create a mount point and mount the new partition:

     .. code-block:: bash

        sudo mkdir -p /mnt/data
        sudo mount /dev/sdX1 /mnt/data

Using Linux with the SATA interface
---------------------------------------

- Detecting drives:


  .. code-block:: bash

    lsblk -f
    sudo fdisk -l
- Creating partitions and filesystems:

  .. code-block:: bash

    sudo parted /dev/sdX mklabel gpt
    sudo parted -a optimal /dev/sdX mkpart primary ext4 0% 100%
    sudo mkfs.ext4 /dev/sdX1
- Mounting and fstab:

  .. code-block:: bash

    sudo mkdir -p /mnt/data
    sudo mount /dev/sdX1 /mnt/data
- Basic health and monitoring:

  .. code-block:: bash

    sudo smartctl -a /dev/sdX
    sudo lsblk -f
    sudo blkid

Troubleshooting
-------------------

- Drive not detected:

  - Verify power is connected to the drive.
  - Re-seat the FPC cable and check that it is fully inserted in the correct
    orientation.
  - Confirm the SATA0 overlay is enabled in ``vicharak-config`` and reboot.
  - Try a different SATA drive or cable.

- Drive detected but inaccessible:

  - Verify partition table and filesystem:

    .. code-block:: bash

      sudo fdisk -l /dev/sdX
      sudo file -s /dev/sdX1

  - Check dmesg for errors related to the SATA controller or drive:

    .. code-block:: bash

      dmesg | grep -i sata
- Data access issues:

  - Check filesystem integrity:

    .. code-block:: bash

      sudo fsck /dev/sdX1

  - Ensure proper mounting options and permissions.
