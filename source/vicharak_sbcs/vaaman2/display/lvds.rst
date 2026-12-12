.. _vaaman2-lvds:

#########
LVDS
#########

The Efinix Titanium Ti180 FPGA on Vaaman 2 exposes LVDS interfaces through the
on-board ``LVDS0`` and ``LVDS1`` FPC connectors. These interfaces are routed
directly to the FPGA, not to the RK3588 SoC, so the LVDS signals are configured
inside the FPGA design.

.. image:: /_static/images/rk3588-vaaman2/vaaman2-lvds-0.webp
   :width: 100%
   :alt: Vaaman 2 LVDS connector pinout

Features
========

- 5P LVDS TX/RX connectivity through the Ti180 FPGA
- 30 + 29 differential pairs across the LVDS connectors
- Every pair can be used as either TX or RX, depending on the FPGA design
- Differential pairs are referenced to the FPGA ``GPIOB`` bank
- Dedicated LVDS clock pairs are available for source-synchronous operation
- Separate ground pins between pairs help preserve signal integrity

Connector
=========

- 60-pin FPC connector per LVDS port
- Board labels: ``LVDS0`` and ``LVDS1``
- Signal names follow the FPGA ``GPIOB`` bank naming (for example
  ``GPIOB_18_CLK5_P`` and ``GPIOB_18_CLK5_N``)

.. note::

   The exact pinout depends on the board revision. Always verify the connector
   marking and the pin-1 location before connecting a display or an adapter
   board.

Signal Groups
=============

The LVDS connector exposes several clock and data pairs. Typical groups are
listed below; refer to the pinout image above for the exact pin numbers.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - **Group**
     - **Signals**
   * - LVDS clocks
     - ``GPIOB_13_CLK0``, ``GPIOB_15_CLK2``, ``GPIOB_16_CLK3``,
       ``GPIOB_17_CLK4``, ``GPIOB_18_CLK5``, ``GPIOB_23_PLLCLK``
   * - LVDS data
     - ``GPIOB_22``, ``GPIOB_24``, ``GPIOB_25``, ``GPIOB_26``, ``GPIOB_27``,
       ``GPIOB_28``, ``GPIOB_29``, ``GPIOB_30``, ``GPIOB_31``, ``GPIOB_32``
   * - Ground
     - ``GND`` pins between the differential pairs

Using LVDS
==========

1. Select the LVDS connector (``LVDS0`` or ``LVDS1``) and the pairs you want to
   use in your FPGA design.
2. Assign the selected ``GPIOB`` pins as LVDS TX or RX in the FPGA pin
   constraints.
3. Connect the LVDS panel or adapter using a compatible FPC cable. Power the
   board off before connecting or removing the cable.
4. Program the FPGA bitstream and verify the link.

.. warning::

   LVDS signals are high-speed differential signals. Keep the FPC cable as short
   as possible, avoid sharp bends, and make sure the ground pins are connected
   correctly on the adapter board.

.. note::

   For the MIPI D-PHY interfaces exposed by the same FPGA, see
   :ref:`vaaman2-mipi-dphy`.
