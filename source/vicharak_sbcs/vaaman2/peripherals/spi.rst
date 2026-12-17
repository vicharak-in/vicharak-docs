#######
SPI
#######

.. _Vaaman 2 GPIO Header: https://docs.vicharak.in/vicharak_sbcs/vaaman2/vaaman2-gpio-description/#vaaman2-gpios-header

.. warning::

    We recommend to use Vicharak 6.1 kernel and latest `Ubuntu 24.04 Noble Numbat
    <https://downloads.vicharak.in/vicharak-vaaman2/ubuntu/24_noble/>`_ , in order to support below overlays. Flash Image
    using this `Documentation </vicharak_sbcs/vaaman2/vaaman2-linux/linux-usage-guide/rockchip-develop-guide>`_

    .. code::

        sudo apt update
        sudo apt reinstall linux-image-6.1.75-vaaman2 linux-headers-6.1.75-vaaman2

Introduction
----------------

SPI (Serial Peripheral Interface) is a widely used protocol for communication between microcontrollers and peripheral
devices like sensors, displays, and memory devices. Typically, SPI involves dedicated pins such as MOSI (Master Out
Slave In), MISO (Master In Slave Out), SCLK (Serial Clock), and SS (Slave Select).
In Vaaman 2, general-purpose I/O (GPIO) pins can be repurposed to function as SPI pins.

Vaaman 2 exposes **one** SPI bus, ``SPI4``, on the 40-pin GPIO Header:

- **MOSI** — Pin 19 (GPIO1_A1)
- **MISO** — Pin 21 (GPIO1_A0)
- **SCLK** — Pin 23 (GPIO1_A2)
- **CS** — Pin 25 (GPIO1_A3)

.. tip::
    To get more information on `Vaaman 2 GPIO Header`_.


Make Simple spidev4.0 Device
--------------------------------

**Steps to follow for Configuration**

1. Open a terminal window (``Ctrl+Alt+T``).

2. Run command ``sudo vicharak-config`` in it.

3. Select ``Overlays`` options in it by pressing ``enter`` key.

.. code-block:: console

    ┌───────────────────────────────────┤ VICHARAK_CONFIG ├────────────────────────-───────────┐
    │ Please select an option below:                                                           │
    │                                                                                          │
    │                                   System Maintanince                                     │
    │                                       Hardware                                           │
    │                                       Overlays                                           │
    │                                     Connectivity                                         │
    │                                   Advanced Options                                       │
    │                                     User Settings                                        │
    │                                     Localization                                         │
    │                                         About                                            │
    │                                                                                          │
    │                      <Ok>                               <Cancel>                         │
    │                                                                                          │
    └──────────────────────────────────────────────────────────────────────────────────────────┘


4. You will see Warning Page, click on ``yes`` and select ``Manage Overlays`` options.


.. code-block:: console


    ┌───────────────────────────────────┤ VICHARAK_CONFIG ├────────────────────────────────────┐
    │ Configure Device Tree Overlay                                                            │
    │                                                                                          │
    │                                Manage overlays                                           │
    │                                View overlay info                                         │
    │                                Install 3rd party overlay                                 │
    │                                Reset overlays                                            │
    │                                                                                          │
    │                                                                                          │
    │                      <Ok>                               <Cancel>                         │
    └──────────────────────────────────────────────────────────────────────────────────────────┘



5. Select ``Enable SPI4 on 40-Pin GPIO Header Vaaman 2 v0.1`` by pressing ``spacebar`` on the keyboard, then select ``Ok``.

.. code-block:: console

    ┌──────────────────────────────────┤ VICHARAK_CONFIG ├─────────────────────────────────────┐
    │ Please select overlays:                                                                  │
    │                                                                                          │
    │  [ ] Enable External Antenna for Bluetooth Vaaman 2 v0.1                                   │
    │  [ ] Enable CAN1 M1 Vaaman 2 v0.1                                                        │
    │  [ ] Enable IMX219 camera on CSI0 alpha (4-lane) Vaaman 2 v0.1                           │
    │  [ ] Enable IMX219 camera on CSI0 Vaaman 2 v0.1                                          │
    │  [ ] Enable IMX219 camera on CSI1 alpha (4-lane) Vaaman 2 v0.1                           │
    │  [ ] Enable IMX219 camera on CSI1 Vaaman 2 v0.1                                          │
    │  [ ] Enable I2C2 M1 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable I2C2 M4 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable I2C4 M3 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable I2C5 M0 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable I2C5 M3 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable I2C7 M3 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable OV5647 camera on CSI0 alpha Vaaman 2 v0.1                                    │
    │  [ ] Enable OV5647 camera on CSI0 beta Vaaman 2 v0.1                                     │
    │  [ ] Enable OV5647 camera on CSI1 alpha Vaaman 2 v0.1                                    │
    │  [ ] Enable OV5647 camera on CSI1 beta Vaaman 2 v0.1                                     │
    │  [ ] Enable PWM fan Vaaman 2 v0.1                                                        │
    │  [ ] Enable PWM0 M2 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable PWM1 M2 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable PWM8 M2 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable PWM13 M2 on 40-Pin GPIO Header Vaaman 2 v0.1                                 │
    │  [ ] Enable PWM14 M1 on 40-Pin GPIO Header Vaaman 2 v0.1                                 │
    │  [ ] Enable PWM15 M1 on 40-Pin GPIO Header Vaaman 2 v0.1                                 │
    │  [ ] Enable SATA0 on Combo PHY0 Vaaman 2 v0.1                                            │
    │  [ ] Enable SPI4 on 40-Pin GPIO Header Vaaman 2 v0.1                                     │
    │  [ ] Enable UART1 M1 on 40-Pin GPIO Header Vaaman 2 v0.1                                 │
    │  [ ] Enable UART6 M1 on 40-Pin GPIO Header Vaaman 2 v0.1                                 │
    │  [ ] Enable External Antenna for WiFi Vaaman 2 v0.1                                      │
    │                                                                                          │
    │                                                                                          │
    │                                                                                          │
    │                                                                                          │
    │                                                                                          │
    │                     <Ok>                         <Cancel>                                │
    │                                                                                          │
    └──────────────────────────────────────────────────────────────────────────────────────────┘

6. To return back to terminal, press the ``Esc`` key until you exit from it.

7. In order to enable your configuration, Restart your computer or Run command ``sudo reboot`` in terminal.

Check generated Device
--------------------------

1. Open terminal. ( ``Ctrl + Alt + t`` )
2. Run below command :

.. code::

        ls -l /dev/spidev*

You will find a ``/dev/spidev4.0`` device created in the ``/dev`` directory.


