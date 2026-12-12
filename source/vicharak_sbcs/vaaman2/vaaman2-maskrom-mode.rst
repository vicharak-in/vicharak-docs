.. _vaaman2-maskrom-mode:

#####################
Maskrom Mode
#####################

Maskrom mode is a recovery mode provided by the RK3588 boot ROM. It is used to
recover a board whose bootloader has been erased or corrupted, or to flash a
complete image over USB. In this mode the boot ROM waits for a loader to be sent
from the host over the USB-C port.

The board normally boots from the eMMC or SD card, so Maskrom mode is only
needed for recovery or a full re-flash.

Buttons and Keys
================

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-reset-power-key.webp
   :width: 70%
   :alt: Vaaman 2 RESET and POWERON keys

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - **Key**
     - **Function**
   * - ``RESET_KEY``
     - Reboots the board.
   * - ``POWER_KEY``
     - Powers the board on after a shutdown.
   * - ``RECOVERY_KEY``
     - Boots Android into recovery mode. Also works as the volume-up key.
   * - ``MASKROM_KEY``
     - Used together with ``RESET_KEY`` to enter Maskrom mode.
   * - ``TEST_MODE``
     - Factory test mode. Not required for normal use.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-recovery-test-mode-key.webp
   :width: 90%
   :alt: Location of the TEST_MODE and RECOVERY keys on Vaaman 2

Entering Maskrom Mode
=====================

1. Make sure the USB-C cable is connected between Vaaman 2 and the host PC.
2. Power off the board, or keep it powered off.
3. Press and hold the ``MASKROM_KEY``.
4. Press and release the ``RESET_KEY`` two or three times while continuing to
   hold ``MASKROM_KEY``.
5. Release the ``MASKROM_KEY``.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-maskrom-mode-step.webp
   :width: 80%
   :alt: Connecting the USB-C cable and entering Maskrom mode

The board now stays in Maskrom mode and waits for the host tool.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-maskrom-key.webp
   :width: 60%
   :alt: Location of the MASKROM key on Vaaman 2

Verify Maskrom Mode
-------------------

On Linux, use the Rockchip upgrade tool:

.. code-block:: bash

   sudo ./upgrade_tool ld

On Windows, open RKDevTool. The bottom-left corner should show:

.. code-block:: text

   Found One MASKROM Device

If the tool reports ``No Devices Found``, repeat the key sequence. Ensure that
the USB-C cable supports data and is connected to the correct host port.

Flashing and Recovery
=====================

- Linux: see :doc:`Vaaman 2 Linux Upgrade Tool <vaaman2-linux/linux-usage-guide/linux-vaaman2-upgrade-tool>`.
- Windows: see :doc:`Windows RKDevTool <vaaman2-linux/linux-usage-guide/windows-rkdevtool>`.
- SD card and eMMC image flashing: see :doc:`Linux Start Guide <vaaman2-linux/linux-usage-guide/vaaman2-linux-start-guide>` and :doc:`Rockchip Raw Image <vaaman2-linux/linux-usage-guide/rockchip-raw-image>`.

Exiting Maskrom Mode
--------------------

Disconnect and reconnect power, or press ``RESET_KEY``, to leave Maskrom mode.
The board will boot normally if a valid bootloader is present.
