.. _vaaman2-power:

#####################
Power
#####################

The Vaaman 2 board is powered from a **20 V USB-C Power Delivery (PD)** supply.
The board does not support 5 V input, so always use a 20 V PD adapter that can
deliver enough current for the board and its peripherals.

Power Input
===========

USB-C PD Input
--------------

The primary power input is the USB-C PD connector on the board. Vicharak
recommends a **20 V / 5 A (100 W)** PD adapter.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-20v-dc-input.webp
   :width: 70%
   :alt: Vaaman 2 USB-C PD 20 V power input

.. danger::

   **20 V PD power input only. Do not use a 5 V power input.**

   The board is designed to operate from a 20 V PD supply. Using a 5 V input
   may cause instability and can damage the board.

Alternative 20 V Input Header
-----------------------------

For bench testing or custom power setups, the board also exposes a dedicated
``20V_IN`` header. Connect **20 V** and **GND** to the header with the correct
polarity.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-20v-alt-input.webp
   :width: 80%
   :alt: Vaaman 2 alternative 20V_IN power header

.. warning::

   The ``20V_IN`` header is not a 5 V input. Verify the polarity before
   connecting power. Do not connect a USB-C PD supply and the ``20V_IN`` header
   at the same time.

Power Outputs
=============

The board provides two regulated output connectors for accessories:

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-12v-5v-out.webp
   :width: 80%
   :alt: Vaaman 2 12V_OUT and 5V_OUT connectors

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - **Connector**
     - **Voltage**
     - **Notes**
   * - ``12V_OUT``
     - 12 V
     - 2-pin JST, 1 mm pitch, maximum 1 A
   * - ``5V_OUT``
     - 5 V
     - 2-pin JST, 1 mm pitch, maximum 1 A

These outputs are intended for low-power accessories such as fans and small
expansion boards. Do not exceed the current rating of the connectors.

Power LEDs
==========

- The **red PWR LED** turns on when the board is receiving 20 V power.
- The **white STATUS LED** blinks while the board is booting and when the
  system is running.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-power-led-detail.webp
   :width: 45%
   :alt: Vaaman 2 power LED detail

For the complete boot and LED sequence, see :ref:`vaaman2-getting-started`.

.. note::

   The board starts automatically when power is applied. Use the ``POWER_KEY``
   to turn the board on after a controlled shutdown, and the ``RESET_KEY`` to
   reboot it. See :ref:`vaaman2-maskrom-mode` for the button and boot-mode
   details.
