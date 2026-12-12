.. _vaaman2-mipi-dphy:

#######################
MIPI D-PHY (FPGA)
#######################

The Efinix Titanium Ti180 FPGA on Vaaman 2 provides four MIPI D-PHY interfaces:

- 2 × MIPI D-PHY RX (4 lanes each)
- 2 × MIPI D-PHY TX (4 lanes each)

These interfaces are routed to dedicated 30-pin FPC connectors and are intended
for FPGA-based camera and display designs. They are independent of the RK3588
MIPI CSI and DSI controllers.

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - **Interface**
     - **Direction**
     - **Connector label**
   * - MIPI D-PHY 2
     - RX
     - ``MIPI_DPHY2_RX``
   * - MIPI D-PHY 2
     - TX
     - ``MIPI_DPHY2_TX``
   * - MIPI D-PHY 3
     - RX
     - ``MIPI_DPHY3_RX``
   * - MIPI D-PHY 3
     - TX
     - ``MIPI_DPHY3_TX``

MIPI D-PHY 2
============

.. image:: /_static/images/rk3588-vaaman2/vaaman2-mipi-dphy2-rx.webp
   :width: 90%
   :alt: Vaaman 2 MIPI D-PHY 2 RX connector pinout

.. image:: /_static/images/rk3588-vaaman2/vaaman2-mipi-dphy2-tx.webp
   :width: 90%
   :alt: Vaaman 2 MIPI D-PHY 2 TX connector pinout

MIPI D-PHY 3
============

.. image:: /_static/images/rk3588-vaaman2/vaaman2-mipi-dphy3-rx.webp
   :width: 90%
   :alt: Vaaman 2 MIPI D-PHY 3 RX connector pinout

.. image:: /_static/images/rk3588-vaaman2/vaaman2-mipi-dphy3-tx.webp
   :width: 90%
   :alt: Vaaman 2 MIPI D-PHY 3 TX connector pinout

Connector Details
=================

- 30-pin FPC connector, 0.4 mm pitch
- Maximum current rating: 300 mA per pin
- Mating connector: 30-pin, 0.4 mm pitch FPC
- Each interface carries four MIPI data lanes, one clock lane, I2C control
  signals, and camera reset/clock/power-down signals where applicable

Using the FPGA MIPI Interfaces
==============================

1. Select the MIPI D-PHY interface and direction required by your design.
2. Assign the MIPI lanes and control signals in the FPGA pin constraints.
3. Connect the camera or display using a compatible 30-pin FPC cable. Power the
   board off before connecting or removing the cable.
4. Program the FPGA bitstream and verify the link in your FPGA design.

.. note::

   MIPI D-PHY 2 and 3 are also used for the high-speed CPU-to-FPGA link. Verify
   that the selected interface is not required by the link before using it for
   an external camera or display.

.. warning::

   MIPI D-PHY signals are high-speed differential signals. Use short, shielded
   FPC cables, verify the pin-1 orientation, and power off the board before
   changing any connection.
