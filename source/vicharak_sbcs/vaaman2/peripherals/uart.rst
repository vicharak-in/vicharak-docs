########
UART
########


.. variable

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

Many embedded boards provide the flexibility to configure GPIO pins to function as UART interfaces, enabling communication between the board and peripheral devices such as sensors, displays, and computers.

This guide explains how to configure GPIO pins as UART on the Vaaman 2 40-pin SoC GPIO header. By converting GPIO pins into UART transmit (TX) and receive (RX) pins, the board can be used for serial communication, expanding the range of connected devices. This configuration is useful when there is no dedicated UART hardware interface available or when additional UART ports are needed.

Vaaman 2 provides three UARTs on the 40-pin SoC GPIO header: ``UART2`` (pins 2 and 4) is enabled by default as the serial debug console, while ``UART1`` and ``UART6`` can be enabled through device-tree overlays. ``UART4`` is not available because all of its muxes are used by other functions.

.. tip::
    To get more information on `Vaaman 2 GPIO Header`_. 

How to use GPIO Pins as UART Protocol ?
-------------------------------------------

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



5. Select the overlays for ``UART1`` or ``UART6`` by pressing ``spacebar`` on the keyboard, then select ``Ok``. ``UART4`` is not routed on Vaaman 2, so selecting it will not create a usable header UART.

.. code-block:: console

    ┌──────────────────────────────────┤ VICHARAK_CONFIG ├─────────────────────────────────────┐
    │ Please select overlays:                                                                  │
    │                                                                                          │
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
    │  [*] Enable UART1 M1 on 40-Pin GPIO Header Vaaman 2 v0.1                                 │
    │  [ ] Enable UART6 M1 on 40-Pin GPIO Header Vaaman 2 v0.1                                 │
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

How to check tty serial device ?
------------------------------------

1. Open terminal. ( ``Ctrl + Alt + t`` )
2. Run below command :

.. code::

    ls -l /dev/ttyS*

If you have enabled ``UART1``, the device ``/dev/ttyS1`` will be generated.

.. note::
    The ``/dev/ttyS9`` device is reserved for Bluetooth. Other UART devices will
    also appear here.


Example
-----------

The TX and RX pins are crossed: connect the module's TX pin to the board's RX
pin, and the module's RX pin to the board's TX pin.

**UART2 Debug Console (Default)**

``UART2`` is enabled by default and is available on pins 2 and 4 of the 40-pin
SoC GPIO header. The default debug console baud rate is **1500000 bps**.

.. list-table::
   :widths: 20 40 130
   :header-rows: 1
   :class: feature-table

   * - **USB-to-UART Module Pin**
     - **Header GPIO Pin**
     - **Schematic Name**
   * - GND
     - Pin 6
     - GND
   * - TX
     - Pin 2 (GPIO0_B6)
     - UART2_RX_M0_DEBUG
   * - RX
     - Pin 4 (GPIO0_B5)
     - UART2_TX_M0_DEBUG

.. image:: /_static/images/rk3588-vaaman2/vaaman2-uart-usb-serial-module.webp
    :width: 70%
    :alt: Vaaman 2 USB-to-UART module connected to the UART2 debug pins

**UART1 Configuration**

Enable ``UART1`` from ``vicharak-config`` as described above before using this
configuration. The UART1 overlay uses the UART1_M1 function on ``GPIO1_B6`` and
``GPIO1_B7``.

.. list-table::
   :widths: 20 40 130
   :header-rows: 1
   :class: feature-table

   * - **USB-to-UART Module Pin**
     - **Header GPIO Pin**
     - **Schematic Name**
   * - GND
     - Pin 6 or Pin 12
     - GND
   * - TX
     - Pin 20 (GPIO1_B7)
     - UART1_RX_M1
   * - RX
     - Pin 18 (GPIO1_B6)
     - UART1_TX_M1

**UART6 Configuration**

Enable ``UART6`` from ``vicharak-config`` as described above before using this
configuration. The UART6 overlay uses the UART6_M1 function on ``GPIO1_A0`` and
``GPIO1_A1``.

.. list-table::
   :widths: 20 40 130
   :header-rows: 1
   :class: feature-table

   * - **USB-to-UART Module Pin**
     - **Header GPIO Pin**
     - **Schematic Name**
   * - GND
     - Pin 6 or Pin 12
     - GND
   * - TX
     - Pin 21 (GPIO1_A0)
     - UART6_RX_M1
   * - RX
     - Pin 19 (GPIO1_A1)
     - UART6_TX_M1


Running the Serial Console Program
--------------------------------------

.. tab-set::

    .. tab-item:: Linux GTK-TERM (GUI)

        1. Install GTK-Term 

        .. code-block::
            
            sudo apt update
            sudo apt install gtkterm

        2. Open the GTK-Term program and configure the serial parameters.

        .. code-block::
            
            sudo gtkterm

        - On the **Configuration** menu, click on **Port**.
        - Select the serial port number and configure the serial parameters as
          shown in the image below.

        .. note::

           Use the baud-rate 1500000 for Vaaman2 board

        .. image:: /_static/images/rk3588-vaaman2/vaaman2-uart-gtkterm.webp
            :width: 50%

        3. Click on the **OK** button to open the serial console.

        4. You will now be able to access the serial console.

        .. note::
            Set Port and Baudrate according to peripheral requirement. 

    .. tab-item:: Minicom ( CLI )

        1. Install Minicom 

        .. code-block::
            
            sudo apt update
            sudo apt install minicom

        2. Open Minicom

        .. code-block::
            
            sudo minicom -b <BaudRate> -D /dev/ttyS<UART_DEVICE_NUMBER>
        
        .. note::
            
            -b is for Baud Rate.

            -D is for UART tty device.
            
            To Close Minicom Type, ``Ctrl + A`` then ``z``, And Press ``q`` and Select ``Enter``.


    .. tab-item:: WINDOWS - PuTTY (GUI)
    
            1. Download and install the `PuTTY <https://www.putty.org/>`_ program.
             
            2. Open the PuTTY program and configure the serial parameters as shown in the image below.
            .. image:: /_static/images/Putty_step.webp
               :width: 50%
    
            3. Click on the **Open** button to open the serial console.
    
            4. You will now be able to access the serial console.
