---
orphan: true
---

(vaaman2-gpio-description)=

# Vaaman 2 GPIO Description

The Vicharak Vaaman 2 board features two 40-pin GPIO (General-Purpose
Input/Output) headers:

- A **40-pin RK3588 SoC GPIO header**
- A **40-pin FPGA GPIO header** for the onboard Efinix Titanium Ti180 FPGA

Both headers use 2.54 mm pitch female connectors and provide flexible options
for connecting and controlling external devices. Through software settings,
pins can be configured as either input or output, making them adaptable for
various applications.

The SoC header exposes RK3588 GPIOs along with UART, I2C, SPI, PWM, and SARADC
functions. The FPGA header exposes additional FPGA I/Os, PMOD-compatible pins,
and JTAG signals.

:::{tip}
**Want more GPIOs?**

The dedicated 40-pin FPGA header provides additional I/O pins from the onboard
Efinix Titanium Ti180 FPGA. These pins can be configured inside your FPGA
design and used in your project and applications.
:::

## GPIO Voltage Level

RK3588 SoC GPIOs use multiple voltage levels. The table below shows the voltage
levels of the Vaaman 2 GPIOs.

:::{list-table}
:widths: 40 40
:header-rows: 1

-
  - GPIO
  - Voltage Level

-
  - UART2 debug (Pins 2 and 4)
  - 3.3V

-
  - SARADC (Pins 36, 37, 38 and 39)
  - 1.8V

-
  - Other GPIOs
  - 3.3V

:::

## Available GPIOs on Vaaman 2

The Vaaman 2 board provides two 40-pin headers, giving access to
**40 processor GPIO header pins** and **40 FPGA header pins**. The tables below
show the pinout of both headers.

:::{warning}
Not all functions can be used at the same time. Only one function can be used
or assigned to a GPIO at a time.
:::

(vaaman2-gpios-header)=

### Vaaman 2 GPIOs Header

#### RK3588 SoC GPIO Header

```{image} /_static/images/rk3588-vaaman2/vaaman2-soc-gpio-header.webp
:alt: Vaaman 2 RK3588 40-pin GPIO header
:width: 90%
```

<div style="font-size: 11px; overflow-x: auto;">

| GPIO number | Function4 | Function3 | Function2 | Function1 | PWR/GND | GPIO | Pin# | Pin# | GPIO | PWR/GND | Function1 | Function2 | Function3 | Function4 | GPIO number |
| :---------: | :-------: | :-------: | :-------: | :-------: | :-----: | :--------: | :--------------------------: | :--------------------------: | :--------: | :-----: | :----------------------------------------: | :----------: | :--------: | :--------: | :---------: |
|  |  |  |  |  | <div class='red'>20V</div> |  | <div class='red'>1</div> | <div class='orange'>2</div> | <div class='cyan'>GPIO0_B6</div> |  | <div class='green'>UART2_RX_M0 (DBG)</div> |  |  |  | 14 |
|  |  |  |  |  | <div class='red'>20V</div> |  | <div class='red'>3</div> | <div class='orange'>4</div> | <div class='cyan'>GPIO0_B5</div> |  | <div class='green'>UART2_TX_M0 (DBG)</div> |  |  |  | 13 |
|  |  |  |  |  | <div class='black'>GND</div> |  | <div class='black'>5</div> | <div class='black'>6</div> |  | <div class='black'>GND</div> |  |  |  |  |  |
| 139 | <div class='yellow'>CAN1_TX_M1</div> | <div class='purple'>PWM15_IR_M1</div> |  | <div class='orange'>I2C7_SDA_M3</div> |  | <div class='cyan'>GPIO4_B3</div> | <div class='green'>7</div> | <div class='green'>8</div> | <div class='cyan'>GPIO3_C7</div> |  |  | <div class='orange'>I2C5_SCL_M0</div> |  |  | 119 |
| 138 | <div class='yellow'>CAN1_RX_M1</div> | <div class='purple'>PWM14_M1</div> |  | <div class='orange'>I2C7_SCL_M3</div> |  | <div class='cyan'>GPIO4_B2</div> | <div class='green'>9</div> | <div class='green'>10</div> | <div class='cyan'>GPIO3_D0</div> |  |  | <div class='orange'>I2C5_SDA_M0</div> |  | <div class='purple'>PWM8_M2</div> | 120 |
|  |  |  |  |  | <div class='black'>GND</div> |  | <div class='black'>11</div> | <div class='black'>12</div> |  | <div class='black'>GND</div> |  |  |  |  |  |
|  |  |  |  |  | <div class='red'>5V</div> |  | <div class='red'>13</div> | <div class='green'>14</div> | <div class='cyan'>GPIO2_C1</div> |  |  | <div class='orange'>I2C2_SCL_M1</div> |  |  | 81 |
|  |  |  |  |  | <div class='red'>5V</div> |  | <div class='red'>15</div> | <div class='green'>16</div> | <div class='cyan'>GPIO2_C0</div> |  |  | <div class='orange'>I2C2_SDA_M1</div> |  |  | 80 |
|  |  |  |  |  | <div class='black'>GND</div> |  | <div class='black'>17</div> | <div class='green'>18</div> | <div class='cyan'>GPIO1_B6</div> |  | <div class='green'>UART1_TX_M1</div> | <div class='orange'>I2C5_SCL_M3</div> |  |  | 46 |
| 33 |  | <div class='teal'>SPI4_MOSI_M2</div> | <div class='orange'>I2C2_SCL_M4</div> | <div class='green'>UART6_TX_M1</div> |  | <div class='cyan'>GPIO1_A1</div> | <div class='green'>19</div> | <div class='green'>20</div> | <div class='cyan'>GPIO1_B7</div> |  | <div class='green'>UART1_RX_M1</div> | <div class='orange'>I2C5_SDA_M3</div> |  | <div class='purple'>PWM13_M2</div> | 47 |
| 32 |  |  |  |  |  | <div class='cyan'>GPIO1_A0</div> | <div class='green'>21</div> | <div class='black'>22</div> |  | <div class='black'>GND</div> |  |  |  |  |  |
| 34 | <div class='purple'>PWM0_M2</div> | <div class='teal'>SPI4_CLK_M2</div> | <div class='orange'>I2C4_SDA_M3</div> | <div class='green'>UART6_RTSN_M1</div> |  | <div class='cyan'>GPIO1_A2</div> | <div class='green'>23</div> | <div class='red'>24</div> |  | <div class='red'>1.8V</div> |  |  |  |  |  |
| 35 | <div class='purple'>PWM1_M2</div> | <div class='teal'>SPI4_CS0_M2</div> | <div class='orange'>I2C4_SCL_M3</div> | <div class='green'>UART6_CTSN_M1</div> |  | <div class='cyan'>GPIO1_A3</div> | <div class='green'>25</div> | <div class='red'>26</div> |  | <div class='red'>1.8V</div> |  |  |  |  |  |
|  |  |  |  |  | <div class='red'>3.3V</div> |  | <div class='red'>27</div> | <div class='orange'>28</div> | <div class='pink'>GPIO_I/O5</div> |  |  |  |  |  | - |
|  |  |  |  |  | <div class='red'>3.3V</div> |  | <div class='red'>29</div> | <div class='orange'>30</div> | <div class='pink'>GPIO_I/O7</div> |  |  |  |  |  | - |
|  |  |  |  |  | <div class='black'>GND</div> |  | <div class='black'>31</div> | <div class='orange'>32</div> | <div class='pink'>GPIO_I/O6</div> |  |  |  |  |  | - |
| 20 |  |  |  |  |  | <div class='cyan'>GPIO0_C4</div> | <div class='green'>33</div> | <div class='black'>34</div> |  | <div class='black'>GND</div> |  |  |  |  |  |
| 21 |  |  |  |  |  | <div class='cyan'>GPIO0_C5</div> | <div class='green'>35</div> | <div class='orange'>36</div> | <div class='cyan'>SARADC_3</div> |  |  |  |  |  | - |
| - |  |  |  |  |  | <div class='cyan'>SARADC_1</div> | <div class='orange'>37</div> | <div class='orange'>38</div> | <div class='cyan'>SARADC_4</div> |  |  |  |  |  | - |
| - |  |  |  |  |  | <div class='cyan'>SARADC_2</div> | <div class='orange'>39</div> | <div class='black'>40</div> |  | <div class='black'>GND</div> |  |  |  |  |  |

</div>

:::{note}

- Only one alternate function can be active on a pin at a time. The table above
  lists every function multiplexed on each pin of the RK3588 SoC header.
- **Colour coding:** pin numbers are highlighted as
  <span class="red">power</span>, <span class="black">ground</span>,
  <span class="green">GPIO</span>, and <span class="orange">special</span>
  (UART2 debug, I/O expander, and SARADC). Function cells are grouped by
  interface: <span class="green">UART</span>, <span class="orange">I2C</span>,
  <span class="teal">SPI</span>, <span class="purple">PWM</span>,
  <span class="yellow">CAN</span>, <span class="cyan">GPIO/SARADC</span>, and
  <span class="pink">I/O expander GPIO</span>.
- Pins 2 and 4 are used by `UART2` for the serial debug console by default.
  They can be used as GPIOs (`GPIO0_B6` and `GPIO0_B5`) if UART2 is not needed.
- Pins 28, 30, and 32 are connected to an I/O expander and can only be used as
  GPIOs. They do not have RK3588 GPIO numbers.
- Pins 36, 37, 38, and 39 are SARADC inputs and cannot be used as digital GPIOs.
- All pins, except the power, ground, I/O expander, and SARADC pins, are
  directly connected to the System-on-Chip (SoC).
- `UART2` has a default baudrate of **1500000 bps**. Refer to the
  [UART](../peripherals/uart) section to use UART2 or configure another UART on
  the GPIO header.
:::

#### FPGA GPIO Header

```{image} /_static/images/rk3588-vaaman2/vaaman2-fpga-header.webp
:alt: Vaaman 2 40-pin FPGA GPIO header
:width: 90%
```

<div style="font-size: 11px; overflow-x: auto;">

| Signal | PWR/GND | Pin# | Pin# | PWR/GND | Signal |
| :----------------------------------------: | :-----: | :--------------------------: | :--------------------------: | :-----: | :----------------------------------------: |
| <div class='cyan'>TCK</div> |  | <div class='orange'>1</div> | <div class='red'>2</div> | <div class='red'>5V</div> |  |
| <div class='cyan'>TDI</div> |  | <div class='orange'>3</div> | <div class='red'>4</div> | <div class='red'>5V</div> |  |
| <div class='cyan'>TDO</div> |  | <div class='orange'>5</div> | <div class='black'>6</div> | <div class='black'>GND</div> |  |
| <div class='cyan'>TMS</div> |  | <div class='orange'>7</div> | <div class='red'>8</div> | <div class='red'>5V</div> |  |
|  | <div class='black'>GND</div> | <div class='black'>9</div> | <div class='black'>10</div> | <div class='black'>GND</div> |  |
|  | <div class='black'>GND</div> | <div class='black'>11</div> | <div class='black'>12</div> | <div class='black'>GND</div> |  |
|  | <div class='red'>3.3V</div> | <div class='red'>13</div> | <div class='red'>14</div> | <div class='red'>1.8V</div> |  |
|  | <div class='black'>GND</div> | <div class='black'>15</div> | <div class='red'>16</div> | <div class='red'>1.8V</div> |  |
|  | <div class='red'>1.8V</div> | <div class='red'>17</div> | <div class='black'>18</div> | <div class='black'>GND</div> |  |
| <div class='cyan'>GPIOT_12_CDO2_EXTFB_P</div> |  | <div class='green'>19</div> | <div class='green'>20</div> |  | <div class='cyan'>GPIOB_P_12_EXTFB</div> |
| <div class='cyan'>GPIOT_12_CDO3_N</div> |  | <div class='green'>21</div> | <div class='black'>22</div> | <div class='black'>GND</div> |  |
| <div class='cyan'>GPIOT_16_CLK19_N</div> |  | <div class='green'>23</div> | <div class='green'>24</div> |  | <div class='cyan'>GPIOR_45_N</div> |
| <div class='cyan'>GPIOT_16_CLK19_P</div> |  | <div class='green'>25</div> | <div class='black'>26</div> | <div class='black'>GND</div> |  |
| <div class='cyan'>GPIOB_N_11</div> |  | <div class='green'>27</div> | <div class='green'>28</div> |  | <div class='cyan'>GPIOT_11_N</div> |
|  | <div class='red'>3.3V</div> | <div class='red'>29</div> | <div class='red'>30</div> | <div class='red'>3.3V</div> |  |
|  | <div class='black'>GND</div> | <div class='black'>31</div> | <div class='black'>32</div> | <div class='black'>GND</div> |  |
| <div class='cyan'>PMOD_GPIO4</div> |  | <div class='green'>33</div> | <div class='green'>34</div> |  | <div class='cyan'>PMOD_GPIO8</div> |
| <div class='cyan'>PMOD_GPIO3</div> |  | <div class='green'>35</div> | <div class='green'>36</div> |  | <div class='cyan'>PMOD_GPIO7</div> |
| <div class='cyan'>PMOD_GPIO2_PWM</div> |  | <div class='green'>37</div> | <div class='green'>38</div> |  | <div class='cyan'>PMOD_GPIO6_PWM</div> |
| <div class='cyan'>PMOD_GPIO1</div> |  | <div class='green'>39</div> | <div class='green'>40</div> |  | <div class='cyan'>PMOD_GPIO5</div> |

</div>

:::{note}

- Pins 1, 3, 5, and 7 are the FPGA JTAG signals (`TCK`, `TDI`, `TDO`, and
  `TMS`).
- Pins 33 to 40 follow the PMOD pinout. Pins 37 and 38 additionally support PWM.
- The I/O pins on this header are connected to the FPGA, not to the RK3588 SoC.
- `_N` marks a signal as active-low.
- **Colour coding:** pin numbers are highlighted as
  <span class="red">power</span>, <span class="black">ground</span>,
  <span class="green">FPGA GPIO/PMOD</span>, and <span class="orange">JTAG</span>.
  Signal cells are highlighted in <span class="cyan">cyan</span>.
:::

(vaaman2-gpio-transaction)=

## GPIO Numbers Translation

|            GPIO0             | Number |     |            GPIO1            | Number |     |           GPIO2            | Number |     |           GPIO3           | Number |     |            GPIO4             | Number |
| :--------------------------: | :----: | :-: | :-------------------------: | :----: | :-: | :------------------------: | :----: | :-: | :-----------------------: | :----: | :-: | :--------------------------: | :----: |
| <div class="yellow">A0</div> |   0    |     | <div class="green">A0</div> |   32   |     | <div class="blue">A0</div> |   64   |     | <div class="red">A0</div> |   96   |     | <div class="orange">A0</div> |  128   |
| <div class="yellow">A1</div> |   1    |     | <div class="green">A1</div> |   33   |     | <div class="blue">A1</div> |   65   |     | <div class="red">A1</div> |   97   |     | <div class="orange">A1</div> |  129   |
| <div class="yellow">A2</div> |   2    |     | <div class="green">A2</div> |   34   |     | <div class="blue">A2</div> |   66   |     | <div class="red">A2</div> |   98   |     | <div class="orange">A2</div> |  130   |
| <div class="yellow">A3</div> |   3    |     | <div class="green">A3</div> |   35   |     | <div class="blue">A3</div> |   67   |     | <div class="red">A3</div> |   99   |     | <div class="orange">A3</div> |  131   |
| <div class="yellow">A4</div> |   4    |     | <div class="green">A4</div> |   36   |     | <div class="blue">A4</div> |   68   |     | <div class="red">A4</div> |  100   |     | <div class="orange">A4</div> |  132   |
| <div class="yellow">A5</div> |   5    |     | <div class="green">A5</div> |   37   |     | <div class="blue">A5</div> |   69   |     | <div class="red">A5</div> |  101   |     | <div class="orange">A5</div> |  133   |
| <div class="yellow">A6</div> |   6    |     | <div class="green">A6</div> |   38   |     | <div class="blue">A6</div> |   70   |     | <div class="red">A6</div> |  102   |     | <div class="orange">A6</div> |  134   |
| <div class="yellow">A7</div> |   7    |     | <div class="green">A7</div> |   39   |     | <div class="blue">A7</div> |   71   |     | <div class="red">A7</div> |  103   |     | <div class="orange">A7</div> |  135   |
| <div class="yellow">B0</div> |   8    |     | <div class="green">B0</div> |   40   |     | <div class="blue">B0</div> |   72   |     | <div class="red">B0</div> |  104   |     | <div class="orange">B0</div> |  136   |
| <div class="yellow">B1</div> |   9    |     | <div class="green">B1</div> |   41   |     | <div class="blue">B1</div> |   73   |     | <div class="red">B1</div> |  105   |     | <div class="orange">B1</div> |  137   |
| <div class="yellow">B2</div> |   10   |     | <div class="green">B2</div> |   42   |     | <div class="blue">B2</div> |   74   |     | <div class="red">B2</div> |  106   |     | <div class="orange">B2</div> |  138   |
| <div class="yellow">B3</div> |   11   |     | <div class="green">B3</div> |   43   |     | <div class="blue">B3</div> |   75   |     | <div class="red">B3</div> |  107   |     | <div class="orange">B3</div> |  139   |
| <div class="yellow">B4</div> |   12   |     | <div class="green">B4</div> |   44   |     | <div class="blue">B4</div> |   76   |     | <div class="red">B4</div> |  108   |     | <div class="orange">B4</div> |  140   |
| <div class="yellow">B5</div> |   13   |     | <div class="green">B5</div> |   45   |     | <div class="blue">B5</div> |   77   |     | <div class="red">B5</div> |  109   |     | <div class="orange">B5</div> |  141   |
| <div class="yellow">B6</div> |   14   |     | <div class="green">B6</div> |   46   |     | <div class="blue">B6</div> |   78   |     | <div class="red">B6</div> |  110   |     | <div class="orange">B6</div> |  142   |
| <div class="yellow">B7</div> |   15   |     | <div class="green">B7</div> |   47   |     | <div class="blue">B7</div> |   79   |     | <div class="red">B7</div> |  111   |     | <div class="orange">B7</div> |  143   |
| <div class="yellow">C0</div> |   16   |     | <div class="green">C0</div> |   48   |     | <div class="blue">C0</div> |   80   |     | <div class="red">C0</div> |  112   |     | <div class="orange">C0</div> |  144   |
| <div class="yellow">C1</div> |   17   |     | <div class="green">C1</div> |   49   |     | <div class="blue">C1</div> |   81   |     | <div class="red">C1</div> |  113   |     | <div class="orange">C1</div> |  145   |
| <div class="yellow">C2</div> |   18   |     | <div class="green">C2</div> |   50   |     | <div class="blue">C2</div> |   82   |     | <div class="red">C2</div> |  114   |     | <div class="orange">C2</div> |  146   |
| <div class="yellow">C3</div> |   19   |     | <div class="green">C3</div> |   51   |     | <div class="blue">C3</div> |   83   |     | <div class="red">C3</div> |  115   |     | <div class="orange">C3</div> |  147   |
| <div class="yellow">C4</div> |   20   |     | <div class="green">C4</div> |   52   |     | <div class="blue">C4</div> |   84   |     | <div class="red">C4</div> |  116   |     | <div class="orange">C4</div> |  148   |
| <div class="yellow">C5</div> |   21   |     | <div class="green">C5</div> |   53   |     | <div class="blue">C5</div> |   85   |     | <div class="red">C5</div> |  117   |     | <div class="orange">C5</div> |  149   |
| <div class="yellow">C6</div> |   22   |     | <div class="green">C6</div> |   54   |     | <div class="blue">C6</div> |   86   |     | <div class="red">C6</div> |  118   |     | <div class="orange">C6</div> |  150   |
| <div class="yellow">C7</div> |   23   |     | <div class="green">C7</div> |   55   |     | <div class="blue">C7</div> |   87   |     | <div class="red">C7</div> |  119   |     | <div class="orange">C7</div> |  151   |
| <div class="yellow">D0</div> |   24   |     | <div class="green">D0</div> |   56   |     | <div class="blue">D0</div> |   88   |     | <div class="red">D0</div> |  120   |     | <div class="orange">D0</div> |  152   |
| <div class="yellow">D1</div> |   25   |     | <div class="green">D1</div> |   57   |     | <div class="blue">D1</div> |   89   |     | <div class="red">D1</div> |  121   |     | <div class="orange">D1</div> |  153   |
| <div class="yellow">D2</div> |   26   |     | <div class="green">D2</div> |   58   |     | <div class="blue">D2</div> |   90   |     | <div class="red">D2</div> |  122   |     | <div class="orange">D2</div> |  154   |
| <div class="yellow">D3</div> |   27   |     | <div class="green">D3</div> |   59   |     | <div class="blue">D3</div> |   91   |     | <div class="red">D3</div> |  123   |     | <div class="orange">D3</div> |  155   |
| <div class="yellow">D4</div> |   28   |     | <div class="green">D4</div> |   60   |     | <div class="blue">D4</div> |   92   |     | <div class="red">D4</div> |  124   |     | <div class="orange">D4</div> |  156   |
| <div class="yellow">D5</div> |   29   |     | <div class="green">D5</div> |   61   |     | <div class="blue">D5</div> |   93   |     | <div class="red">D5</div> |  125   |     | <div class="orange">D5</div> |  157   |
| <div class="yellow">D6</div> |   30   |     | <div class="green">D6</div> |   62   |     | <div class="blue">D6</div> |   94   |     | <div class="red">D6</div> |  126   |     | <div class="orange">D6</div> |  158   |
| <div class="yellow">D7</div> |   31   |     | <div class="green">D7</div> |   63   |     | <div class="blue">D7</div> |   95   |     | <div class="red">D7</div> |  127   |     | <div class="orange">D7</div> |  159   |

:::{seealso}
[Configure 40-Pin header using vicharak-config utility](https://docs.vicharak.in/vicharak_sbcs/vaaman2/vaaman2-linux/linux-configuration-guide/vicharak-config-tool/)
:::
