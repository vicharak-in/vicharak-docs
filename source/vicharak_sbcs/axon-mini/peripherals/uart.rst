##############
UART
##############


.. variable

.. warning::

    We recommend to use Linux Kernel 7.1.0-rc4-axon-mini and the latest Debian 13
    (Trixie) image from :ref:`axon-mini-downloads`, in order to support below
    overlays. Flash the image using this
    :doc:`QDL Flash Tool Guide <../axon-mini-linux/linux-usage-guide/qdl-tool-guide>`

    .. code::

        sudo apt update
        sudo apt reinstall linux-image-7.1.0-rc4-axon-mini linux-headers-7.1.0-rc4-axon-mini

Introduction
------------

Many embedded boards provide the flexibility to configure GPIO pins to function as UART interfaces, enabling communication between the board and peripheral devices such as sensors, displays, and computers.

This guide explains how to configure GPIO pins as UART on the Axon Mini **40-pin GPIO Header** and **30-pin GPIO FPC Connector**. By converting GPIO pins into UART transmit (TX) and receive (RX) pins, the board can be used for serial communication, expanding the range of connected devices. This configuration is useful when there is no dedicated UART hardware interface available or when additional UART ports are needed.

Axon Mini provides a total of **8** UARTs, plus one dedicated ``DBG UART``
for debugging.

- **40-pin GPIO Header:** ``UART_9``, ``UART_10``, ``UART_11``, ``UART_12``, ``UART_14``, ``UART_15``
- **30-pin GPIO FPC Connector:** ``UART_6``, ``UART_8``

.. tip::
    For pinouts, see the :ref:`40-pin GPIO Header <40-pin-gpio-header>`
    and :ref:`30-pin GPIO FPC Connector <30-pin-gpio-fpc-connector>`.

How to use GPIO Pins as UART Protocol ?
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



5. Select overlays as per your requirement ``( UART6 / UART8 / UART9 / UART10 / UART11 / UART12 / UART14 / UART15 )`` by pressing ``spacebar`` on keyboard, then select ``Ok``.

.. code-block:: console

    ┌──────────────────────────────────┤ VICHARAK_CONFIG ├─────────────────────────────────────┐
    │ Please select overlays:                                                                  │
    │                                                                                          │
    │  [ ] Enable UART10 on 40 Pin GPIO Header Axon-mini                                       │
    │  [ ] Enable UART11 on 40 Pin GPIO Header Axon-mini                                       │
    │  [ ] Enable UART12 on 40 Pin GPIO Header Axon-mini                                       │
    │  [ ] Enable UART14 on 40 Pin GPIO Header Axon-mini                                       │
    │  [ ] Enable UART15 on 40 Pin GPIO Header Axon-mini                                       │
    │  [ ] Enable UART6 on 30 Pin GPIO FPC Connector Axon-mini                                 │
    │  [ ] Enable UART8 on 30 Pin GPIO FPC Connector Axon-mini                                 │
    │  [*] Enable UART9 on 40 Pin GPIO Header Axon-mini                                        │
    │                                                                                          │
    │                     <Ok>                         <Cancel>                                │
    │                                                                                          │
    └──────────────────────────────────────────────────────────────────────────────────────────┘

6. To return back to terminal, press the ``Esc`` key until you exit from it.

7. In order to enable your configuration, Restart your computer or Run command ``sudo reboot`` in terminal.

How to check tty serial device ?
--------------------------------

1. Open terminal. ( ``Ctrl + Alt + t`` )
2. Run below command :

.. code::

    ls -l /dev/ttyHS*

If you have turned on ``UART9`` then a serial device for that UART is generated.
Use the device node shown by ``ls -l /dev/ttyHS*`` for that overlay.


Example
-----------

**UART 9 Configuration**

.. list-table::
   :widths: 20 40 130
   :header-rows: 1
   :class: feature-table

   * - **Serial (USB To UART Module) FTDI Pin**
     - **Header GPIO Pin**
     - **Schematic Name**
   * - GND
     - Pin 9
     - GND
   * - TX
     - Pin 15 (GPIO39)
     - UART9_RX
   * - RX
     - Pin 13 (GPIO38)
     - UART9_TX

Running the Serial Console Program
----------------------------------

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

        .. image:: /_static/images/rk3588-axon/axon-gpio-uart-gtkterm.webp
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
            
            sudo minicom -b <BaudRate> -D /dev/ttyHS<UART_DEVICE_NUMBER>
        
        .. note::
            
            -b is for Baud Rate.

            -D is for UART tty device.
            
            To Close Minicom Type, ``Ctrl + A`` then ``z``, And Press ``q`` and Select ``Enter``.


    .. tab-item:: WINDOWS - PuTTY (GUI)
    
            1. Download and install the `PuTTY <https://www.putty.org/>`_ program.
    
            2. Open the PuTTY program and configure the serial parameters as shown in the image below.
    
            .. image:: /_static/images/qcs6490-axon-mini/axon-mini-Putty_step.webp
               :width: 50%
    
            3. Click on the **Open** button to open the serial console.
    
            4. You will now be able to access the serial console.
