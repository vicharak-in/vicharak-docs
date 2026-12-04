#######
I2C
#######

.. variable

.. _Vaaman 2 GPIO Header: https://docs.vicharak.in/vicharak_sbcs/vaaman2/vaaman2-gpio-description/#vaaman2-gpios-header

.. warning::

    We recommend to use Vicharak 6.1 kernel and latest `Ubuntu 24.04 Noble Numbat
    <https://downloads.vicharak.in/vicharak-vaaman2/ubuntu/24_noble/>`_ , in order to support below overlays. If you are using some other kernel or os verison, flash Image
    using this `Documentation </vicharak_sbcs/vaaman2/vaaman2-linux/linux-usage-guide/rockchip-develop-guide>`_

    .. code::

        sudo apt update
        sudo apt reinstall linux-image-6.1.75-vaaman2 linux-headers-6.1.75-vaaman2

Introduction
----------------

I2C is a multi-master, multi-slave, packet-switched, single-ended serial communication bus. It's widely used for communication between microcontrollers and low-speed peripherals like sensors, EEPROMs, and real-time clocks. I2C operates with two lines:

    - SCL (Serial Clock Line): Provides the clock for the communication.
    
    - SDA (Serial Data Line): Transfers the data.

- Vaaman 2 exposes **4** I2C protocols on the 40-pin GPIO Header: ``I2C2``, ``I2C4``, ``I2C5`` and ``I2C7``.

.. tip::
    To get more information on `Vaaman 2 GPIO Header`_. 


Key features of I2C include:
--------------------------------

- Addressable Devices: Each device connected to the I2C bus has a unique 7- or 10-bit address.

- Simplicity: Requires only two wires, which simplifies the layout.

- Data Speeds: Operates at standard modes (100 kbps), fast modes (400 kbps), and high-speed modes (up to 3.4 Mbps).

- Multi-master: Allows multiple masters to control the bus.


How to use GPIO Pins as I2C Protocol ?
------------------------------------------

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


5. Select overlays as per your requirement ``( I2C2 / I2C4 / I2C5 / I2C7 )`` by pressing ``spacebar`` on keyboard, then select ``Ok``.

.. code-block:: console

    ┌──────────────────────────────────┤ VICHARAK_CONFIG ├─────────────────────────────────────┐
    │ Please select overlays:                                                                  │
    │                                                                                          │
    │  [*] Enable I2C2 on 40-Pin GPIO Header Vaaman 2 V0.3                                         │
    │  [ ] Enable I2C4 M3 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable I2C5 M0 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable I2C5 M3 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable I2C7 M3 on 40-Pin GPIO Header Vaaman 2 v0.1                                  │
    │  [ ] Enable External Antenna for Bluetooth Vaaman 2 v0.1                                   │
    │  [ ] Enable CAN1 M1 Vaaman 2 v0.1                                                        │
    │  [ ] Enable IMX219 camera on CSI0 alpha (4-lane) Vaaman 2 v0.1                           │
    │  [ ] Enable IMX219 camera on CSI0 Vaaman 2 v0.1                                          │
    │  [ ] Enable IMX219 camera on CSI1 alpha (4-lane) Vaaman 2 v0.1                           │
    │  [ ] Enable IMX219 camera on CSI1 Vaaman 2 v0.1                                          │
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
    │                     <Ok>                         <Cancel>                                │
    │                                                                                          │
    └──────────────────────────────────────────────────────────────────────────────────────────┘


6. To return back to terminal, press the ``Esc`` key until you exit from it.

7. In order to enable your configuration, Restart your computer or Run command ``sudo reboot`` in terminal.


How to interact with the generated I2C's ?
----------------------------------------------

Now, you can see ``I2C`` devices, which are accessible through device nodes such as:

.. code-block::
      
   ls -l /dev/i2c-*


If you have turned on ``I2C2`` then you can get device like this ``/dev/i2c-2``.

These ``i2c-*`` device nodes allow users to communicate with I2C peripherals such as sensors, EEPROMs, and other slave devices connected to the I2C bus.

Simple set/get I2C values
-----------------------------

To use the i2cset, i2cget, and i2cdetect commands, you need to install the i2c-tools package. These tools are part of the i2c-utils package, which provides user-space tools for interacting with I2C devices via the Linux I2C subsystem.

.. code-block::

    sudo apt install i2c-tools

1. **Identify I2C Buses and Devices:**

   - You can list available I2C buses using:

   .. code-block::
    
        i2cdetect -l

   -  In ``i2c-*``, where * represents an ``I2C`` bus number. For example, ``i2c-1`` can communicate with multiple devices, each identified by a unique 7-bit or 10-bit address.

2. **Detect I2C Devices on a Bus:**

   - To scan a particular bus for connected I2C devices, use:

   .. code-block::

        sudo i2cdetect -y <bus_number>

   - ``<bus_number>``: The I2C bus number (like 1 from the previous command).

   - For example, to scan bus ``1``:

   .. code-block::

        sudo i2cdetect -y 1
   
   - The output shows a grid with device addresses. Devices are listed by their 7-bit addresses.
