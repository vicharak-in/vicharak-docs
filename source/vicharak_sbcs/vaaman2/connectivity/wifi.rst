#########
Wi-Fi
#########

.. image:: /_static/images/rk3588-vaaman2/vaaman2-wifi-bt.webp
   :width: 80%

Vicharak Vaaman 2 uses the **AMPAK AP6276S** Wi-Fi 6E and Bluetooth 5.4 module,
based on the **Synaptics SYN43756** chipset. It supports tri-band Wi-Fi 6E on
2.4 GHz, 5 GHz, and 6 GHz with 2×2 MIMO and up to 1200 Mbps dual-stream data
rates. Wi-Fi connects to the SoC over SDIO 3.0, while Bluetooth uses UART/PCM.
An external antenna is connected to the board via a U.FL connector.

Hardware Details
=================

- **Module**: AP6276S (AMPAK Technology)
- **Chipset**: SYN43756 (Synaptics)
- **Wi-Fi Standard**: Wi-Fi 6E (802.11ax), 2.4 / 5 / 6 GHz
- **MIMO**: 2×2
- **Host Interface**: SDIO 3.0
- **Max Data Rate**: Up to 1200 Mbps (dual-stream)
- **Antenna Connector**: U.FL

.. image:: /_static/images/rk3588-axon/accessory-wifi-antenna.webp
   :width: 30%

.. danger:: 
    If you are using an external antenna, attach it to the Wi-Fi U.FL connector as shown in the picture above.

Antenna Configuration
=====================

.. note::

   The onboard virtual antenna is enabled by default, so an external antenna is
   not required for normal Wi-Fi operation.

To use an external antenna through the U.FL connector:

1. Open a terminal.

2. Run ``sudo vicharak-config``.

3. Select ``Overlays``, then select ``Manage Overlays``.

4. Select ``Enable External Antenna for WiFi Vaaman2 V0.1`` using the
   ``Spacebar``, then select ``Ok``.

5. Press ``Esc`` until you exit ``vicharak-config``.

6. Power off the board:

   .. code-block:: bash

      sudo poweroff

7. Connect the external antenna to the Wi-Fi U.FL connector.

8. Power the board back on.

.. note::

   The Wi-Fi and Bluetooth antenna paths are switched independently. If you
   also want to use an external antenna for Bluetooth, enable its overlay as
   described on the :doc:`Bluetooth <bluetooth>` page.

This document explains how to connect the Vaaman 2 to a Wi-Fi network on a
Linux system using the following tools:

- ``nmcli`` (NetworkManager CLI)
- ``nmtui`` (NetworkManager Text User Interface)

Prerequisites
=================

- A functional Wi-Fi interface (e.g., ``wlan0`` or ``wlp2s0``)
- Required tools installed:

  .. code-block::

    sudo apt update
    sudo apt-get install network-manager

  
  - For Method A & B: NetworkManager with ``nmcli`` and ``nmtui``

Method A: Using nmcli (NetworkManager)
==========================================

1. Check Wi-Fi Device Status
--------------------------------

.. code-block:: bash

   nmcli device status

Ensure that the wireless interface is listed and not marked as ``unavailable``.

2. Enable Wi-Fi
-------------------

.. code-block:: bash

   nmcli radio wifi on

3. Scan for Available Networks
----------------------------------

.. code-block:: bash

   nmcli device wifi list

4. Connect to the Wi-Fi Network
-----------------------------------

.. code-block:: bash

   sudo nmcli device wifi connect "<SSID>" password "<WiFi-Password>"

Replace ``<SSID>`` with the name of the network and ``<WiFi-Password>`` with the password.

5. Check Connection
-----------------------

.. code-block:: bash

   nmcli connection show --active

Method B: Using nmtui (Text User Interface)
===============================================

``nmtui`` provides a text-based user interface to configure network settings.

1. Start nmtui
------------------

.. code-block:: bash

   sudo nmtui

2. Select "Activate a connection"
-------------------------------------

Use arrow keys to navigate and select the Wi-Fi network from the list.

3. Enter Password and Connect
---------------------------------

Once selected, input the Wi-Fi password if prompted and press Enter.

4. Verify the Connection
----------------------------

.. code-block:: bash

   nmcli connection show --active

.. code-block:: bash

   ping -c 5 google.com


Use WiFi As Hotspot
=======================

 Use `Hotspot Setup </vicharak_sbcs/vaaman2/vaaman2-os-configuration/wifi-hotspot>`_


Troubleshooting
===================

- Use ``dmesg | grep wlan`` or ``journalctl -xe`` to inspect Wi-Fi-related logs.
- Ensure your Wi-Fi driver/module is loaded.

Recommendations
===================

- Use ``nmcli`` or ``nmtui`` for user-friendly configuration on most systems.
