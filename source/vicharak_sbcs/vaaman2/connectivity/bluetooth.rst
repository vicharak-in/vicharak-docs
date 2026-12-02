
#############
Bluetooth
#############

.. image:: /_static/images/rk3588-vaaman2/vaaman2-wifi-bt.webp
   :width: 80%

The Vaaman 2 SBC includes Bluetooth 5.4 provided by the **AMPAK AP6276S**
module, based on the **Synaptics SYN43756** chipset. Bluetooth is used for
connecting wireless peripherals such as keyboards, mice, audio devices, and
sensors.

.. image:: /_static/images/rk3588-axon/accessory-wifi-antenna.webp
   :width: 30%

.. danger:: 
    If you are using an external antenna, attach it to the Bluetooth U.FL connector as shown in the picture above.


Hardware Details
--------------------

- **Module**: AP6276S (AMPAK Technology)
- **Chipset**: SYN43756 (Synaptics)
- **Bluetooth Version**: Bluetooth 5.4 / BLE
- **Host Interface**: UART / PCM
- **Antenna Connector**: U.FL

Antenna Configuration
---------------------

.. note::

   The onboard virtual antenna is enabled by default, so an external antenna is
   not required for normal Bluetooth operation.

To use an external antenna through the U.FL connector:

1. Open a terminal.

2. Run ``sudo vicharak-config``.

3. Select ``Overlays``, then select ``Manage Overlays``.

4. Select ``Enable External Antenna for Bluetooth Vaaman2 V0.1`` using the
   ``Spacebar``, then select ``Ok``.

5. Press ``Esc`` until you exit ``vicharak-config``.

6. Power off the board:

   .. code-block:: bash

      sudo poweroff

7. Connect the external antenna to the Bluetooth U.FL connector.

8. Power the board back on.

.. note::

   The Bluetooth and Wi-Fi antenna paths are switched independently. If you
   also want to use an external antenna for Wi-Fi, enable its overlay as
   described on the :doc:`Wi-Fi <wifi>` page.

Linux Support
-----------------

Bluetooth is supported using the Linux **BlueZ** stack.
Firmware must be available under the Linux firmware directory, typically
``/lib/firmware/``.

The Bluetooth controller is typically exposed as ``hci0``.

Using Blueman (GUI Method)
------------------------------

1. Launch Blueman Manager:

   .. code-block:: bash

      blueman-manager

2. Ensure Bluetooth is **ON** (top toolbar).

3. Click **Search** to scan for nearby Bluetooth devices.

4. Select the target device from the list and click **Pair**.

5. Confirm the pairing request on both devices if prompted.

6. After pairing, right-click the device and select **Connect**.

Blueman provides an easy graphical interface for managing Bluetooth devices.

Using bluetoothctl (CLI Method)
-----------------------------------

Start Bluetooth control utility:

.. code-block:: bash

   bluetoothctl

Inside the prompt, run:

.. code-block:: bash 

   power on

.. code-block:: bash

   scan on

Once the device appears (example MAC address):

Pair device using MAC addresse:

.. code-block:: bash 

   pair AA:BB:CC:DD:EE:FF

Trust device using MAC addresse:

.. code-block:: bash

   trust AA:BB:CC:DD:EE:FF

Connect device using MAC addresse:

.. code-block:: bash

   connect AA:BB:CC:DD:EE:FF

Stop scanning and exit:

.. code-block:: bash

   scan off

.. code-block:: bash

   quit

Troubleshooting
-------------------

- Check hci device using below command :

.. code-block::
    
      hciconfig -a

**Expected Device**

.. code-block::
      
      hci0:	Type: Primary  Bus: UART
      	BD Address: XX:XX:XX:XX:XX:XX  ACL MTU: 1021:5  SCO MTU: 255:11
      	UP RUNNING
      	RX bytes:2823 acl:0 sco:0 events:79 errors:0
      	TX bytes:7087 acl:0 sco:0 commands:98 errors:0
      	Features: 0xff 0xff 0xff 0xfa 0xdb 0xbf 0x7b 0x87
      	Packet type: DM1 DM3 DM5 DH1 DH3 DH5 HV1 HV2 HV3
      	Link policy: RSWITCH HOLD SNIFF PARK
      	Link mode: PERIPHERAL ACCEPT
      	Class: 0x7c0000
      	Service Classes: Rendering, Capturing, Object Transfer, Audio, Telephony
      	Device Class: Miscellaneous,
      	HCI Version: 5.4 (0xd)  Revision: 0x0000
      	LMP Version: 5.4 (0xd)  Subversion: 0x0000
      	Manufacturer: Synaptics

- Check kernel logs if Bluetooth does not appear:

  .. code-block:: bash

     dmesg | grep -i bluetooth

- Verify the firmware files are present:

  .. code-block:: bash

     ls /lib/firmware/

- You can reinstall firmware by using below command :

.. code-block::
      
      sudo apt update
      sudo apt install vicharak-firmware

- Reboot after installing firmware or drivers.

Notes
---------

- BLE support depends on kernel and BlueZ version.
