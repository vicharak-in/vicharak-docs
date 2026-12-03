################
USB 3.1 Gen 1
################

The Vaaman 2 board includes two USB Type-C ports, each supporting USB 3.1 Gen 1 (5 Gbps) and DisplayPort output.
This guide explains how to use and inspect the Type-C USB 3.1 Gen 1 interfaces on a Linux system.

.. image:: /_static/images/rk3588-vaaman2/vaaman2-type-c.webp
   :width: 80%

Basic Utilities and Commands
================================

List Connected USB Devices
------------------------------

Use ``lsusb`` to display information about USB buses and the devices connected to them.

.. code-block:: bash

    vicharak@vicharak:~$ lsusb -t
    /:  Bus 007.Port 001: Dev 001, Class=root_hub, Driver=xhci-hcd/1p, 480M
    /:  Bus 008.Port 001: Dev 001, Class=root_hub, Driver=xhci-hcd/1p, 5000M
    |__ Port 001: Dev 002, If 0, Class=Mass Storage, Driver=uas, 5000M

What it shows:

- USB bus number (Bus 007, 008)

- Device number (Device 001)

- Port number, interface, class, and driver

- Negotiated speed (``480M`` for USB 2.0, ``5000M`` for USB 3.1 Gen 1)

The vendor and product IDs (for example ``0bda:8153``) are shown by running
``lsusb`` without the ``-t`` option.

To get verbose information:

.. code-block:: bash

   lsusb -v

To filter by a specific device ID:

.. code-block:: bash

   lsusb -d <vendor>:<product>

.. note::

    Also See: :ref:`vaaman2_usb_debug`.

Host/Device Mode Detection
==============================

- USB DRD (Dual-Role Device)

+--------------------------------------+-------------------------------+
| **USB controller's base address**    |      **Description**          |
+======================================+===============================+
|          ``fc000000.usb``            |          Type-C0              |
+--------------------------------------+-------------------------------+
|          ``fc400000.usb``            |          Type-C1              |
+--------------------------------------+-------------------------------+

Switch to the ``root`` user by running ``su``. The default root password is ``root``.

.. code-block:: bash

   cat /sys/kernel/debug/usb/fc000000.usb/mode

It shows which mode the USB port is currently operating in.

- If a pen drive is connected to the Type-C0 port, the port acts in ``host`` mode.
- If Vaaman 2 is connected to a host PC through the Type-C0 port, it acts in ``device`` mode.

USB Command Reference
=========================

This section lists common Linux commands used to interact with USB devices.

+-----------------+-------------------------------+
| **Command**     | **Description**               |
+=================+===============================+
| ``lsusb``       | List USB devices              |
+-----------------+-------------------------------+
| ``usb-devices`` | Detailed USB device info      |
+-----------------+-------------------------------+
| ``dmesg``       | Kernel logs and hotplug info  |
+-----------------+-------------------------------+
| ``mount``       | Mount USB storage device      |
+-----------------+-------------------------------+


.. note::

   Speed values:

   - ``1.5`` Mbps - USB 1.1 (Low Speed)
   - ``12`` Mbps - USB 1.1 (Full Speed)
   - ``480`` Mbps - USB 2.0 (High Speed)
   - ``5000`` Mbps - USB 3.0 / USB 3.1 Gen 1 (SuperSpeed)
