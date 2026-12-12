.. _vaaman2-getting-started:

Getting Started
###################

For Vaaman 2, Vicharak has provided all the necessary accessories and
information to get started with the board. This section will guide you through
the initial setup process and provide you with the necessary information to get
started with Vaaman 2.

What's in the box?
======================

1. **Vaaman 2**
    - Single-board computer optimized for high-performance computing and AI.
    - Powered by Rockchip RK3588 SoC (octa-core CPU: quad-core Cortex-A76 and quad-core Cortex-A55).
    - 8GB/16GB/32GB LPDDR4x RAM, 32GB eMMC storage, 40-pin SoC GPIO header and 40-pin FPGA header.
    - Pre-installed with Ubuntu 22.04 (Jammy).

2. **PD Cable**
    - Supplies power to Vaaman 2.
    - Ensures stable and efficient power delivery via USB-C with Power Delivery technology.

What else do you need?
==========================

**1. 20V PD power adapter ( 60W )**

**2. Micro HDMI or Type-C DP cable to drive Display Monitor**
 
**3. USB2.0 Keyboard and Mouse**
 
**4. Monitor with HDMI/Type-C DP input**

**5. USB-C to USB-A Male cable (optional)**

**6. SD-card (optional)**

**7. Internet Connection (optional)**

**8. USB to TTL Serial Cable (optional)**

.. note::
    | The items listed above are not included in the box.
    | You can purchase them from the :ref:`vaaman2-accessories` page.

Vaaman 2 OS Images
======================

    :ref:`vaaman2-downloads`

Vaaman 2 OS Credentials
===========================

.. note::
    Username : vicharak
    Password : 12345

- To Go to into ``root`` user, Type ``su`` terminal and Default Password is ``root``.

Vaaman 2 Button Guide
=========================

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-reset-power-key.webp
    :width: 70%
    :alt: Vaaman 2 Reset and Power keys

1. RESET
    You can reboot Vaaman 2 by pressing the RESET key.

2. POWERON
    You can turn on Vaaman 2 with the POWERON key if it is currently off. When the CPU is powered off, the red LED
    stays on to let you know that the board has a proper power supply ( 20 V ). Press the POWERON key for 1-2 seconds;
    the white LED will turn on and the board will start booting up with the white LED blinking.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-recovery-test-mode-key.webp
    :width: 90%
    :alt: Vaaman 2 Test mode and Recovery keys

3. Recovery key
    The Recovery key is mainly for Android OS to help you boot in recovery mode by holding it down when you apply power
    to Vaaman 2. If you don’t have Android OS installed on your machine then it probably does nothing.
    It also works as the Volume Up key in both Android and Linux systems.

4. Maskrom key
    The Maskrom key is mainly used to get Vaaman 2 into Maskrom mode.

.. note::
    | *To get Vaaman 2 in Maskrom mode*, hold the Maskrom key and press the RESET key 2-3 times.
    | See :ref:`Maskrom Mode <vaaman2-maskrom-mode>` for the complete procedure and recovery instructions.

Getting Started with Vaaman 2
================================

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-top.webp
   :alt: Vaaman 2 Overview

Turning the Board On
--------------------

1. **Connect Power:**
    - Connect the PD cable to the Vaaman 2 board.
    - Plug the PD adapter into a power socket.

2. **Power Source:**
    - Ensure you use a 20V PD power adapter ( 60W ) with the PD cable.
    - **Do not use a 5V power input.**

    .. danger::
        | **20V PD Power Input only! Do not use a 5V power input.**
        | Using a 20V PD power input is crucial for the proper functioning of the Vaaman 2.
        | The board is designed to operate with a 20V PD power supply, and using a 5V power
        | input may lead to instability and potential damage.

    .. image:: ../../_static/images/rk3588-vaaman2/vaaman2-20v-dc-input.webp
        :width: 70%
        :alt: Vaaman 2 Type-C power input (20V DC)

3. **Automatic Power On:**
    - Once the power is connected, the board will automatically turn on.

4. **Boot Priority:**
    - **SD-card**: Highest precedence. If an SD-card is inserted, the board boots from it.
    - **eMMC**: Default. If no SD-card is present, the board boots from eMMC storage.

    .. warning::
       | **Remove SD-card if inserted**
       | This ensures the board boots from the eMMC storage.

Vaaman 2 is pre-installed with Ubuntu (``Jammy``) on its eMMC storage, so it will boot from the eMMC storage by default.

Verify the Power LED
--------------------

- **Red LED**: Indicates that Vaaman 2 is receiving power.
- Check the red LED for immediate visual confirmation of a successful power connection.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-power-led.webp
   :width: 60%
   :alt: Vaaman 2 power LED

Verify the Status LED
---------------------

- **White LED**: Blinks to indicate the completion of the booting process.
- Check the white LED to ensure Vaaman 2 has successfully booted and is ready for configuration.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-leds.webp
   :width: 60%
   :alt: Vaaman 2 status LED

.. warning::
   | Please ensure you wait for the system to complete its reboot.
   | The system requires configuration adjustments before you proceed to the next step.
   | Allowing the system to finish restarting ensures it is fully set up for subsequent tasks.

Available Boot Modes
========================



Booting from SD card
------------------------
To boot from SD card, please follow below document.

    :doc:`vaaman2-sdcard-boot`


How to access your Vaaman 2 board ?
=======================================
There are multiple ways to access your Vaaman 2. You can connect the Vaaman 2
SBC to a monitor using the **HDMI port**, or you can connect it to your
computer headless using **SSH** or **serial console**.

For the initial setup process, we recommend connecting the Vaaman 2 to a
monitor using the **HDMI port**. Once the initial setup is complete, you can
connect the Vaaman 2 to your computer using the USB-C port.

.. note::
    If you want to access the **serial console**,
    Skip to the :ref:`Serial Console <vaaman2-serial-console>` section.

    If you want to access the **Vaaman 2 using SSH**,
    Skip to the :ref:`SSH <vaaman2-ssh>` section.


1. Using HDMI port
----------------------------

Vaaman 2 is equipped with two **HDMI 2.1 ports**, which allows for easy
connection to a display. By using an HDMI cable, users can connect Vaaman 2 to
a monitor or TV with an HDMI input.

This enables direct visual access to the graphical user interface (GUI) or
command-line interface (CLI) on the connected display.

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-hdmi-cable-connection.webp
    :width: 70%
    :alt: Connecting an HDMI cable to Vaaman 2

Connect the HDMI cable to the Vaaman 2 and the monitor.
Once the cable is connected, the Vaaman 2 will automatically detect the
monitor and display the output.

.. admonition:: Check out Linux Start Guide
   :class: tip

   Once the Vaaman 2 is connected to the monitor, you can follow the
   :ref:`Linux Start Guide <vaaman2-linux-start-guide>` to complete the initial setup.

.. _vaaman2-serial-console:

2. Using Serial Console
---------------------------

Vaaman 2 also provides a serial interface, typically in the form of UART
(Universal Asynchronous Receiver-Transmitter) pins.

Users can access the system's console or terminal interface by connecting to
these serial pins using a serial cable or adapter. This method is often used
for debugging, troubleshooting, or accessing the system when other interfaces
are not available.

Preparation
```````````

To access Vaaman 2 through the serial interface, you will need the following:

- A computer with a serial terminal application installed
  (such as PuTTY or minicom).
- A USB to UART serial cable or adapter (such as FTDI or PL2303).
- Micro USB or USB-C cable.
- 3 Pin Jumper Wire ( Tx, Rx and GND )

.. warning::

    When UART (FTDI/PL2303) is connected to Vaaman 2, and Vaaman 2 is poweroff. It requires to disconnect it from Vaaman 2, in order to turn on Vaaman 2 Again.

Hardware Setup
``````````````

1. Connect the USB to UART serial cable or adapter to your computer.

2. Connect the serial cable or adapter to Vaaman 2.

.. list-table::
   :widths: 20 40 130
   :header-rows: 1
   :class: feature-table

   * - **Serial FTDI Pin**
     - **Header GPIO Pin**
     - **Schematic Name**
   * - GND
     - Pin 6
     - GND
   * - RX
     - Pin 4 (GPIO0_B5)
     - UART2_TX_M0_DEBUG
   * - TX
     - Pin 2 (GPIO0_B6)
     - UART2_RX_M0_DEBUG

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-uart-usb-serial-module.webp
   :width: 70%
   :alt: Vaaman 2 USB-to-UART module connected to the UART2 debug pins

.. note::
    When accessing Vaaman 2 through the serial interface, it is important to
    configure the serial parameters correctly. For RK3588-based systems,
    the following parameters are typically used:

    | Baud rate: `1500000`
    | Data bit: `8`
    | Stop bit: `1`
    | Parity check: `none`
    | Flow control: `none`

.. warning::
   |
   | During the first boot you will see a warning on your serial console.
   | So, please ensure that you wait for the system to complete its reboot.
   | This is necessary because the system requires configuration adjustments
   | before you proceed to the next step. Taking the time to allow the system to
   | finish restarting ensures that it is fully set up for the subsequent tasks.

Running the Serial Console Program
``````````````````````````````````

.. include:: ../common/common-serial-console-program.rst

.. _vaaman2-ssh:

3. Using SSH
----------------

.. include:: ../common/common-ssh.rst

..
    4. Set up automatic Wi-Fi connection on boot
    ----------------------------------------------------

    In the following example, we will set up automatic Wi-Fi connection on boot
    for the **wlan0** interface. This will be useful if you are using a
    headless system. That means you will not need to connect a monitor, keyboard,
    or mouse to your system to connect to WiFi.
    
    **1. Edit the ** ``/usr/lib/vicharak-config/conf.d/before.txt`` ** file and add
    the following lines:**
    
    ::
    
        connect-wi-fi <network name> <password>
    
    Example:
    
    ::
    
        connect-wi-fi vicharak_5g vcaa_g123
    
    **2. Reboot the system.**

Vaaman 2 Boot modes
=======================
.. list-table::
   :widths: 20 40
   :header-rows: 1

   * - **Boot Mode**
     - **Description**
   * - Normal Mode
     - Normal boot mode is the default boot mode. In this mode, the board boots
       from the `eMMC` or `SD-card`. Each partition loads in order and enters
       the system normally.
   * - Loader Mode
     - Loader mode is used to upgrade the `bootloader`. In this mode, the
       bootloader will wait for the host command for `firmware upgrade`.
       On success, the board boots from the `eMMC` or `SD-card`,
       and the board enters the system normally.
   * - Maskrom Mode
     - | Maskrom mode is used to `repair` the board. In a situation where the
         bootloader is damaged, the board can enter the maskrom mode.
         In general, there is no need to enter `Maskrom` mode.
         In this mode, the bootrom code waits for the host to transmit the
         bootloader code through the USB-C port, load and run it.

.. seealso::

    :ref:`Maskrom Mode <vaaman2-maskrom-mode>`

    :ref:`vaaman2-downloads`
