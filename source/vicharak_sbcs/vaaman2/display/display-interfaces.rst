--------------
HDMI TX &  RX
--------------

HDMI 2.1 TX & RX Port on Vaaman 2 Vicharak Board
==================================================

.. image:: /_static/images/rk3588-vaaman2/vaaman2-hdmi.webp
   :width: 74%

The Vaaman 2 board provides HDMI 2.1 TX ports for connecting external displays such as monitors, TVs, or projectors. And also provides HDMI 2.1 RX port for receiving HDMI signals from other vaaman2's or other devices.

Hardware Connection
-----------------------

- The Vaaman 2 board provides:

  - 2 × HDMI TX ports (HDMI TX0 and HDMI TX1), supporting up to 8K@60fps
  - 1 × HDMI RX port, supporting up to 4K@60fps with HDCP 2.3

- To connect a display:

  1. Locate the HDMI TX port on the board (labeled **HDMI TX0** or **HDMI TX1**).
  2. Connect an **Ultra High Speed HDMI cable** (certified for HDMI 2.1) from the board to the display.
  3. Power on both the board and the display.
  4. Set the display input source to the corresponding HDMI port.

Display Configuration Using Terminal
----------------------------------------

.. note::

   The ``xrandr`` commands below require an X11 session. On Wayland-based
   desktops, use the desktop's display settings instead.

Detect Connected Displays
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Run the following command to detect connected HDMI displays:

.. code-block:: bash

   xrandr -q

Look for entries marked as ``connected``, for example:

.. code-block:: text

   HDMI-1 connected 1920x1080+0+0

The name (e.g., ``HDMI-1``) will be used in subsequent commands.

List Supported Display Modes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To view all supported resolutions and refresh rates:

.. code-block:: bash

   xrandr

This command displays available modes such as:

.. code-block:: text

   3840x2160 60.00*
   1920x1080 60.00
   1280x720  60.00

Set Resolution and Refresh Rate
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. note::

   Replace ``HDMI-1`` and the resolution values (for example ``3840x2160``) with those supported by your display.

Set 4K resolution at 60 Hz:

.. code-block:: bash

   xrandr --output HDMI-1 --mode 3840x2160 --rate 60

Set 1080p resolution at 60 Hz:

.. code-block:: bash

   xrandr --output HDMI-1 --mode 1920x1080 --rate 60

Auto-detect Recommended Resolution
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To automatically configure the optimal resolution:

.. code-block:: bash

   xrandr --output HDMI-1 --auto

Identify Correct HDMI Output Name
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If unsure about the HDMI output name, run:

.. code-block:: bash

   xrandr -q

Use the output name marked as ``connected``.


Troubleshooting: HDMI Not Detected or No Display
----------------------------------------------------

Check Physical Connections
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

- Ensure the HDMI cable is securely connected to both the board and the display.
- Verify the display is powered on.
- Confirm the correct HDMI input source is selected on the display.
- Try a different HDMI cable or display if necessary.

Check Kernel and Driver Messages
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Verify EDID detection:

.. code-block:: bash

   dmesg | grep -i edid

Ensure no HDMI or video subsystem errors are reported.

Rescan Displays
^^^^^^^^^^^^^^^^^^^

Trigger automatic display detection:

.. code-block:: bash

   xrandr --auto

