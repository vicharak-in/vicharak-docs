-------------------
HDMI TX
-------------------

HDMI 2.1 TX Port on Axon Lite Vicharak Board
=======================================

.. image:: /_static/images/rk3576-axon-lite/axon-lite-hdmi.webp
   :width: 74%

The Axon Lite board provides HDMI 2.1 TX ports for connecting external displays such as monitors, TVs, or projectors.

Hardware Connection
-------------------

- The Axon Lite board provides:

  - 1 × micro HDMI 2.1 TX port

- To connect a display:

  1. Locate the micro HDMI TX port on the board.
  2. Connect a **High Speed HDMI 2.1 cable** from the board to the display.
  3. Power on both the board and the display.
  4. Set the display input source to the corresponding HDMI port.

Display Configuration Using Terminal
------------------------------------

Detect Connected Displays
^^^^^^^^^^^^^^^^^^^^^^^^^

Run the following command to detect connected HDMI displays:

.. code-block:: bash

   xrandr -q

Look for entries marked as ``connected``, for example:

.. code-block:: text

   HDMI-1 connected 1920x1080+0+0

The name (e.g., ``HDMI-1``) will be used in subsequent commands.

List Supported Display Modes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To view all supported resolutions and refresh rates:

.. code-block:: bash

   xrandr

This command displays available modes such as:

.. code-block:: text

   3840x2160 60.00*
   1920x1080 60.00
   1280x720  60.00

Set Resolution and Refresh Rate
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. note::

   Replace ``HDMI-1`` and resolution values (3840 X 2160) with those supported by your display.

Set 4K resolution at 60 Hz:

.. code-block:: bash

   xrandr --output HDMI-1 --mode 3840x2160 --rate 60

Set 1080p resolution at 60 Hz:

.. code-block:: bash

   xrandr --output HDMI-1 --mode 1920x1080 --rate 60

Auto-detect Recommended Resolution
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To automatically configure the optimal resolution:

.. code-block:: bash

   xrandr --output HDMI-1 --auto

Identify Correct HDMI Output Name
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If unsure about the HDMI output name, run:

.. code-block:: bash

   xrandr -q

Use the output name marked as ``connected``.

HDMI-CEC (Consumer Electronics Control)
---------------------------------------

HDMI-CEC allows the Axon Lite to communicate with and control a connected TV or monitor over the HDMI cable (for example, putting the TV into standby or waking it up).

.. note::

   Before testing, make sure **HDMI-CEC** is enabled in your TV or monitor settings. Different manufacturers often use different names for this setting (such as **SIMPLINK** on LG, **Anynet+** on Samsung, **BRAVIA Sync** on Sony, **EasyLink** on Philips, or **CEC** / **HDMI Control** on other models).

Configure the CEC Device
^^^^^^^^^^^^^^^^^^^^^^^^

Register the board's CEC adapter (``/dev/cec0``) as a playback device:

.. code-block:: bash

   sudo cec-ctl -d /dev/cec0 --playback

Expected output:

.. code-block:: text

   Driver Info:
           Driver Name                : dwhdmi-rockchip
           Adapter Name               : dw_hdmi_qp
           Capabilities               : 0x0000000e
                   Logical Addresses
                   Transmit
                   Passthrough
           Driver version             : 6.1.75
           Available Logical Addresses: 4
           Connector Info             : None
           Physical Address           : 1.0.0.0
           Logical Address Mask       : 0x0010
           CEC Version                : 2.0
           Vendor ID                  : 0x000c03 (HDMI)
           OSD Name                   : 'Playback'
           Logical Addresses          : 1 (Allow RC Passthrough)

             Logical Address          : 4 (Playback Device 1)
               Primary Device Type    : Playback
               Logical Address Type   : Playback
               All Device Types       : Playback
               RC TV Profile          : None
               Device Features        :
                   None

Check the CEC Topology
^^^^^^^^^^^^^^^^^^^^^^

Scan the HDMI-CEC bus to verify that the connected TV/monitor is detected:

.. code-block:: bash

   cec-ctl -d /dev/cec0 -S

If the connection is correct and CEC is enabled on the display, the TV should appear in the ``Topology`` section (at address ``0.0.0.0``):

.. code-block:: text

   System Information for device 0 (TV) from device 4 (Playback Device 1):
           CEC Version                : 1.4
           Physical Address           : 0.0.0.0
           Primary Device Type        : TV
           Vendor ID                  : 0x00e091 (LG)
           OSD Name                   : '8WS86'
           Menu Language              : eng
           Power Status               : On

   Topology:

       0.0.0.0: TV
           1.0.0.0: Playback Device 1

Send Standby and Wake Commands
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Put the connected TV (logical address ``0``) into standby mode:

.. code-block:: bash

   cec-ctl -d /dev/cec0 --to 0 --standby

Expected transmission log:

.. code-block:: text

   Transmit from Playback Device 1 to TV (4 to 0):
   STANDBY (0x36)
           Sequence: 33 Tx Timestamp: 564.698s

Wake the TV up and switch it to the Axon input:

.. code-block:: bash

   cec-ctl -d /dev/cec0 --to 0 --image-view-on

Expected transmission log:

.. code-block:: text

   Transmit from Playback Device 1 to TV (4 to 0):
   IMAGE_VIEW_ON (0x04)
           Sequence: 34 Tx Timestamp: 575.821s

.. note::

   If the display does not wake up after running ``--image-view-on``, toggle the HDMI output off and back on using ``xrandr`` (see the Troubleshooting section below).


Troubleshooting: HDMI Not Detected or No Display
------------------------------------------------

Check Physical Connections
^^^^^^^^^^^^^^^^^^^^^^^^^^

- Ensure the HDMI cable is securely connected to both the board and the display.
- Verify the display is powered on.
- Confirm the correct HDMI input source is selected on the display.
- Try a different HDMI cable or display if necessary.

Check Kernel and Driver Messages
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Verify EDID detection:

.. code-block:: bash

   dmesg | grep -i edid

Ensure no HDMI or video subsystem errors are reported.

Rescan Displays
^^^^^^^^^^^^^^^

Trigger automatic display detection:

.. code-block:: bash

   xrandr --auto

Display Does Not Wake Up with HDMI-CEC (``--image-view-on``)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If the TV or monitor fails to wake up after sending the ``cec-ctl -d /dev/cec0 --to 0 --image-view-on`` command, reset the HDMI output signal using ``xrandr``:

.. code-block:: bash

   DISPLAY=:0 xrandr --output HDMI-1 --off
   sleep 2
   DISPLAY=:0 xrandr --output HDMI-1 --mode 3840x2160 --rate 30