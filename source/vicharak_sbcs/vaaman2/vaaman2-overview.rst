Overview
============

Block Diagram
-----------------

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-board-features.webp
   :width: 100%

Vaaman2 takes the original Vaaman philosophy to the next level by combining a powerful application processor with native FPGA capabilities.

Powered by the Rockchip RK3588, it features an octa-core CPU (4× Cortex-A76 + 4× Cortex-A55), up to 32GB LPDDR4/4X memory, a Mali-G610 GPU, and a 6 TOPS NPU. Paired with the Efinix Titanium Ti180 FPGA, Vaaman2 brings together high-performance computing and programmable hardware on a single platform.

Designed for applications that need more than a conventional SBC but don't necessarily require an expensive high-end FPGA, Vaaman2 offers the best of both worlds: a powerful Linux computing platform with the flexibility of FPGA-based hardware acceleration.

Board Layout
------------

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-top.webp
   :width: 75%
   :alt: Vaaman 2 top view

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-bottom.webp
   :width: 75%
   :alt: Vaaman 2 bottom view

Features
------------

The Vaaman 2 Single Board Computer (SBC) offers a range of hardware features, including:

.. list-table::
   :widths: 10 50
   :header-rows: 1
   :class: feature-table

   * - **Type**
     - **Feature**
   * - Display
     - | 2 X HDMI2.1 (maximum support upto `8K@60fps`)
       | 2 X DP1.4a (maximum support upto `8K@30fps`) multiplexed over Type C Alt Mode DisplyPort
       | 2 X MIPI-DPHY TX (maximum support upto `4K@60fps`) 
       | 1 X HDMI-IN (maximum support upto `4K@60fps`), supports HDCP 2.3
   * - FPGA
     - | Efinix Titanium Ti180 FPGA
       | Hardcored MIPI: 2 X MIPI 4-lane RX, 2 X MIPI 4-lane TX
       | 1 X SPI NOR Flash (256 MBits)
       | LPDDR4/LPDDR4x 4266Mbps
       | LVDS TX/RX (30 + 29 pairs), all pairs can be used as RX as well as TX
       | On-board oscillators: PLL 33.333MHz, PLL 50MHz, PLL 74.25MHz, MIPI dedicated 25MHz oscillator
       | 1 X JTAG header, 1 X Test Mode key
       | LEDs: 1 X CDONE, 1 X STATUS, 3 X User LED
       | CPU ↔ FPGA link: 2 X MIPI D-PHY RX (4 lanes), 2 X MIPI D-PHY TX (4 lanes), GPIOs, SPI, JTAG
   * - Memory
     - | 2 X LPDDR4/LPDDR4x channels (Channel 0 & 1), 4266Mbps, 32-bit each
   * - Storage
     - | 1 X eMMC 5.1
       | 1 X Micro SD Card (SDMMC)
   * - Audio
     - | Audio Codec ES8388
       | 2 X Analog speaker output (via power amplifiers)
       | 1 X Headphone stereo output
       | 2 X HDMI audio output
       | 2 X DP audio output
       | 1 X Headphone MIC input
       | 2 X Digital MIC input (I2S/PDM)
   * - Wireless 
     - 6252B-SR Integrated RTL8852BS  WiFi6 2.4GHz/5GHz dual-band and Bluetooth 5.2
   * - Ethernet
     - 1 X RJ45, 10/100/1000Mbps(Realtek RTL8211F)
   * - Camera 
     - | 4 X MIPI CSI [2 lanes] / 2 X MIPI CSI [4 lanes]  (2.5 Gbps)
       | 2 X MIPI DPHY RX [4 lane] (4.5 Gbps)
   * - Buttons and LEDs
     - | 1 X RESET button
       | 1 X POWERON button
       | 1 X Recovery key
       | 1 X Maskrom key
       | 1 X STATUS LED
   * - PCIE     
     - | 1 X PCIE Gen 3 [4 lane] with NVMe M.2 M-key (8Gbps)
       | 2 X PCIE Gen 2 [1 lane] with FPC (5Gbps)
   * - SATA
     - | 1 X SATA3.0 [1 lane] with 22 pin standard connector
       | 1 X SATA3.0 multiplexed with PCIe Gen2 FPC connector
   * - USB 
     - | 2 X USB2.0,
       | 2 X TYPE-C Alt DisplayPort   
   * - Real time clock 
     - RTC support via built-in battery interface (HYM8563)
   * - Power
     - | Type-C PD connector, 20V 5A input
       | 3 X 20V to 5V Buck (NB679GD)
       | 2 X Buck RK860 and PMIC RK806 (on-board peripherals)
       | PMIC MP5479 (5V)

Physical Information
------------------------

.. list-table::
   :header-rows: 1

   * - **Property**
     - **Details**
   * - Weight
     - 69 g
   * - Length
     - 140 mm
   * - Width
     - 90 mm
   * - Height
     - 10.2 mm

.. image:: ../../_static/images/rk3588-vaaman2/vaaman2-dimension.webp
   :width: 75%

.. tip::

    For more information on the Vaaman 2 GPIOs, see :ref:`vaaman2-gpio-description`

|

Purpose of Vaaman2 :


Vaaman 2 is designed to cater to a diverse audience, including but not limited to:

**Software Developers:**
    - **Leverage**: Octa-core CPU ( 4x, Arm Cortex A76 ( 2.4 Ghz ) & 4x, Arm Cortex A55 ), multi-OS support
    - **Ideal For**: Application development, performance optimization, AI-driven software
    - **Cache**: 64KB L1 data & instruction cache ( seperate ), 512KB L2 Cache for Cortex A76 also 32KB L1 data & instruction cache ( seperate ) , 128KB L2 cache for A55

**Researchers:**
    - **Leverage**: RK3588 SoC, robust NPU, extensive connectivity
    - **Ideal For**: Custom algorithms, experiments, AI and machine learning prototyping

**Hardware Designers:**
    - **Leverage**: 40-pin SoC GPIO header and 40-pin FPGA header, multiple interfaces
    - **Ideal For**: Developing, testing, and rapid prototyping of hardware designs

**Hobbyist Users:**
    - **Leverage**: Versatile interfaces, compact design
    - **Ideal For**: Robotics, home automation, multimedia centers, DIY electronics

**AI and Machine Learning Enthusiasts:**
    - **Leverage**: 6 TOPS NPU, major deep learning frameworks support
    - **Ideal For**: Machine learning applications, computer vision tasks

**Multimedia Professionals:**
    - **Leverage**: High-definition video, dual HDMI, USB-C for 8K output
    - **Ideal For**: Video editing, streaming, digital signage

**Educators and Students:**
    - **Leverage**: Hands-on learning tool
    - **Ideal For**: Teaching computing technologies, programming, hardware-software integration

**IoT Implementers:**
    - **Leverage**: WiFi 6, Bluetooth 5.2, peripheral interfaces
    - **Ideal For**: IoT projects, sensor integration, smart home solutions

**Gaming and Entertainment:**
    - **Leverage**: ARM Mali-G610 MC4 GPU
    - **Ideal For**: Superior gaming experience, multimedia playback
    - **Drivers**: OpenGL ES 1.1, 2.0 and 3.2, OpenCL 2.2, Vulkan1.2 etc.

.. seealso::

    :ref:`Getting Started  with Vicharak Vaaman 2 <vaaman2-getting-started>`

    :ref:`Downloads section <vaaman2-downloads>`
