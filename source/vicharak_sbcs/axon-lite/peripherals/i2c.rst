##############
I2C
##############

.. variable

.. _Axon Lite GPIO Header: https://docs.vicharak.in/vicharak_sbcs/axon-lite/axon-lite-gpio-description/#axon-lite-gpios-header

.. warning::

    We recommend to use Vicharak 6.1 kernel and latest `Debian 13 trixie
    <https://downloads.vicharak.in/vicharak-axon-lite/debian/13_trixie/>`_ , in order to support below overlays. Flash Image
    using this :doc:`Documentation </vicharak_sbcs/axon-lite/axon-lite-linux/linux-usage-guide/rockchip-develop-guide>`

    .. code::

        sudo apt update
        sudo apt reinstall linux-image-6.1.75-axon-lite linux-headers-6.1.75-axon-lite

Introduction
------------

I2C is a multi-master, multi-slave, packet-switched, single-ended serial communication bus. It's widely used for communication between microcontrollers and low-speed peripherals like sensors, EEPROMs, and real-time clocks. I2C operates with two lines:

    - SCL (Serial Clock Line): Provides the clock for the communication.
    
    - SDA (Serial Data Line): Transfers the data.

- Axon Lite has **6** I2C protocols on the 40-Pin GPIO Header: ``I2C0``, ``I2C3``, ``I2C4``, ``I2C7``, ``I2C8``, and ``I2C9``.

.. note::

   Using these I2C pins on the header involves a trade-off, as these pins are multiplexed with other functionalities on the board (e.g., SPI, UART, PWM).

.. tip::
    To get more information on `Axon Lite GPIO Header`_. 


Key features of I2C include:
---------------------------

- Addressable Devices: Each device connected to the I2C bus has a unique 7- or 10-bit address.

- Simplicity: Requires only two wires, which simplifies the layout.

- Data Speeds: Operates at standard modes (100 kbps), fast modes (400 kbps), and high-speed modes (up to 3.4 Mbps).

- Multi-master: Allows multiple masters to control the bus.


How to use GPIO Pins as I2C Protocol ?
----------------------------------------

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


5. Select overlays as per your requirement ( ``I2C0`` / ``I2C3`` / ``I2C4`` / ``I2C7`` / ``I2C8`` / ``I2C9``) by pressing ``spacebar`` on keyboard, then select ``Ok``.

.. code-block:: console

    ┌──────────────────────────────────┤ VICHARAK_CONFIG ├─────────────────────────────────────┐
    │ Please select overlays:                                                                  │
    │                                                                                          │
    │  [ ] Enable I2C0 on 40 Pin GPIO Header Axon Lite V1.2                                    │
    │  [ ] Enable I2C3 on 40 Pin GPIO Header Axon Lite V1.2                                    │
    │  [ ] Enable I2C4m2 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [ ] Enable I2C4m3 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [ ] Enable I2C7m1 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [*] Enable I2C7m2 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [ ] Enable I2C8 on 40 Pin GPIO Header Axon Lite V1.2                                    │
    │  [ ] Enable IMX219 camera on R-Pi connector / DCPHY RX0 (Axon Lite V1.2)                 │
    │  [ ] Enable IMX415 camera on CSI1 connector (Axon Lite V1.2)                             │
    │  [ ] Enable IMX415 camera on CSI3 connector (Axon Lite V1.2)                             │
    │  [ ] Enable IMX415 camera on R-Pi connector / DCPHY RX0 (Axon Lite V1.2)                 │
    │  [ ] Enable MIPI DSI Waveshare Panel on Axon Lite V1.2                                   │
    │  [ ] Enable PWM2_CH2_M3 on 40 Pin GPIO Header Axon Lite V1.2                             │
    │  [ ] Enable PWM2_CH3_M3 on 40 Pin GPIO Header Axon Lite V1.2                             │
    │  [ ] Enable PWM2_CH4_M2 on 40 Pin GPIO Header Axon Lite V1.2                             │
    │  [ ] Enable PWM2_CH5_M2 on 40 Pin GPIO Header Axon Lite V1.2                             │
    │  [ ] Enable PWM2_CH6_M3 on 40 Pin GPIO Header Axon Lite V1.2                             │
    │  [ ] Enable PWM2_CH7_M3 on 40 Pin GPIO Header Axon Lite V1.2                             │
    │  [ ] Enable RasPi Camera V1.3 (OV5647) on CSI1 connector (Axon Lite V1.2)                │
    │  [ ] Enable RasPi Camera V1.3 (OV5647) on CSI3 connector (Axon Lite V1.2)                │
    │  [ ] Enable RasPi Camera V2.0 (IMX219) on CSI1 connector (Axon Lite V1.2)                │
    │  [ ] Enable RasPi Camera V2.0 (IMX219) on CSI3 connector (Axon Lite V1.2)                │
    │  [ ] Enable Sata0 support on Combo PHY 0 on Axon Lite V1.2                               │
    │  [ ] Enable Sata1 support on Combo PHY 1 on Axon Lite V1.2                               │
    │  [ ] Enable U-FL antenna (Axon Lite V1.2)                                                │
    │  [ ] Enable UART2m2 on 40 Pin GPIO Header Axon Lite V1.2                                 │
    │  [ ] Enable UART3m0 on 40 Pin GPIO Header Axon Lite V1.2                                 │
    │  [ ] Enable UART3m1 on 40 Pin GPIO Header Axon Lite V1.2                                 │
    │  [ ] Enable UART5m0 on 40 Pin GPIO Header Axon Lite V1.2                                 │
    │  [ ] Enable USB3.0 support on Combo PHY 1 on Axon Lite V1.2                              │
    │  [ ] Enable can1m3 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [ ] Enable i2c9 on 40 Pin GPIO Header Axon Lite V1.2                                    │
    │  [ ] Enable i3cm0 on 40 Pin GPIO Header Axon Lite V1.2                                   │
    │  [ ] Enable sai0 on 40 Pin GPIO Header Axon Lite V1.2                                    │
    │  [ ] Enable sai1m1 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [ ] Enable sai3m2 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │                                                                                          │
    │                                                                                          │
    │                     <Ok>                         <Cancel>                                │
    │                                                                                          │
    └──────────────────────────────────────────────────────────────────────────────────────────┘


6. To return back to terminal, press the ``Esc`` key until you exit from it.

7. In order to enable your configuration, Restart your computer or Run command ``sudo reboot`` in terminal.


How to interact with the generated I2C's ?
-------------------------------------------

Now, you can see ``I2C`` devices, which are accessible through device nodes such as:

.. code-block::

   ls -l /dev/i2c-*


If you have turned on ``I2C7m2`` then you can get device like this ``/dev/i2c-7``.

These ``i2c-*`` device nodes allow users to communicate with I2C peripherals such as sensors, EEPROMs, and other slave devices connected to the I2C bus.

Simple set/get I2C values
-------------------------

To use the i2cset, i2cget, and i2cdetect commands, you need to install the i2c-tools package. These tools are part of the i2c-utils package, which provides user-space tools for interacting with I2C devices via the Linux I2C subsystem.

.. code-block::

    sudo apt install i2c-tools

1. **Identify I2C Buses and Devices:**

   - You can list available I2C buses using:

   .. code-block::

        i2cdetect -l

   -  In ``i2c-*``, where * represents an ``I2C`` bus number. For example, ``i2c-7`` can communicate with multiple devices, each identified by a unique 7-bit or 10-bit address.

2. **Detect I2C Devices on a Bus:**

   - To scan a particular bus for connected I2C devices, use:

   .. code-block::

        sudo i2cdetect -y <bus_number>

   - ``<bus_number>``: The I2C bus number (like 7 from the previous command).

   - For example, to scan bus ``7``:

   .. code-block::

        sudo i2cdetect -y 7

   - The output shows a grid with device addresses. Devices are listed by their 7-bit addresses.
