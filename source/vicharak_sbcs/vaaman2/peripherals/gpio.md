## GPIO

GPIO stands for General Purpose Input/Output. It refers to configurable digital pins on microcontrollers or embedded systems that can act as either inputs or outputs, allowing them to read signals (like button presses) or control devices (like LEDs). They serve as the basic interface for interacting with external hardware.

Vaaman 2 exposes two 40-pin GPIO headers:

- **RK3588 SoC GPIO header** — 40-pin, 2.54 mm pitch, with processor GPIOs, UART, I2C, SPI, PWM, and SARADC pins.
- **FPGA GPIO header** — 40-pin, 2.54 mm pitch, with Efinix Titanium Ti180 FPGA I/Os, PMOD-compatible pins, and JTAG signals.

```{image} /_static/images/rk3588-vaaman2/vaaman2-soc-gpio-header.webp
:alt: Vaaman 2 RK3588 40-pin GPIO header
:width: 90%
```

```{image} /_static/images/rk3588-vaaman2/vaaman2-fpga-header.webp
:alt: Vaaman 2 40-pin FPGA GPIO header
:width: 90%
```

:::{note}
You can find the complete pin mapping and [GPIO Number Translation](../vaaman2-gpio-description.md#vaaman2-gpio-transaction) in the [Vaaman 2 GPIO Description](../vaaman2-gpio-description.md).
:::

Before configuring GPIOs, you need to know some basics:

Let's take one ``GPIO2_B6`` Pin,

|  Pin   |  GPIO    |  GPIO Number  |
| :----: | :------: | :-----------: |
|  8     | GPIO2_B6 |     78        |

- What is GPIO Pin ?
  It is a pin located on the SoC GPIO header of Vaaman 2. Vaaman 2 has 40 pins on the SoC GPIO header.

- What is GPIO Number ?
  You can get GPIO Number from Vaaman 2 GPIOs Header Table.

- What is GPIO Chip Num ?
  In ``GPIO2_B6``, 2 means GPIO Chip Number.

- What is GPIO Base Number ?
  It depends on GPIO Chip Number, For example, GPIOCHIP2 has base number = 64

- What is GPIO Line ?
  You can get GPIO Line number by substracting GPIO Base Number from GPIO Number. 


### How GPIO Pins can be configured ?

GPIO Pins can be configured in many ways. For example, you can ``write program`` to function pins according to your
requirement or you can simply run command using ``gpiod`` Command line and you can also use GPIO Pins as UART or I2C
Functionality.

:::{warning}
As mention in table, you can use only one function at a time of GPIO Pin.

Let's take one ``GPIO1_D1`` Pin, You have 3 Function to use this GPIO Pin. Like, UART, I2C, SPI
You can only use any of the above one at a time.
:::


Now, Using ``sudo gpioinfo``, you can figure out which pin is located on which gpiochip and gpio_line.

:::{note}
For GPIO2_B6,

GPIO Pin  = 8

GPIO Line = 14 ( GPIO_NUM - GPIO_BASE_NUMBER for CHIP2 ) ( 78 - 64 ) 

GPIO Chip = 2
:::

:::{code}
    vicharak@vicharak:~$ sudo gpioinfo

    gpiochip2 - 32 lines:
            line   0:      unnamed       unused   input  active-high
            line   1:      unnamed       unused   input  active-high
            line   2:      unnamed       unused   input  active-high
            line   3:      unnamed       unused   input  active-high
            line   4:      unnamed       unused   input  active-high
            line   5:      unnamed       unused   input  active-high
            line   6:      unnamed       unused   input  active-high
            line   7:      unnamed       unused   input  active-high
            line   8:      unnamed       unused   input  active-high
            line   9:      unnamed       unused   input  active-high
            line  10:      unnamed       unused   input  active-high
            line  11:      unnamed       unused   input  active-high
            line  12:      unnamed       unused   input  active-high
            line  13:      unnamed       unused   input  active-high
            line  14:      "PIN_8"       unused   input  active-high
            line  15:     "PIN_10"       unused   input  active-high
            line  16:     "PIN_16"       unused   input  active-high
            line  17:     "PIN_14"       unused   input  active-high
            line  18:      unnamed       unused   input  active-high
            line  19:      unnamed       unused   input  active-high
            line  20:      unnamed       unused   input  active-high
            line  21:      unnamed       unused   input  active-high
            line  22:      unnamed       unused   input  active-high
            line  23:      unnamed       unused   input  active-high
            line  24:      unnamed       unused   input  active-high
            line  25:      unnamed       unused   input  active-high
            line  26:      unnamed       unused   input  active-high
            line  27:      unnamed       unused   input  active-high
            line  28:      unnamed       unused   input  active-high
            line  29:      unnamed       unused   input  active-high
            line  30:      unnamed       unused   input  active-high
            line  31:      unnamed       unused   input  active-high
:::

:::{note}
If It shows `gpioinfo` not found, you need to install `gpiod`.

sudo apt update

sudo apt gpiod
:::

### Using C Language

Below Program will configure GPIO Header Pin 8 (GPIO_NUM 78) using gpiod library.

Make sure, you have installed ``libgpiod-dev`` in Vaaman 2.

:::{code}

    sudo apt update
    sudo apt-get install -y libgpiod-dev
:::


This code will set GPIO Pin 8 high for 5 seconds and then pull it low.

:::{code}

#include <stdio.h>
#include <gpiod.h>
#include <unistd.h>

#define GPIO_CHIP "/dev/gpiochip2"  // Specify the correct GPIO chip device
#define GPIO_NUMBER 78             // Global GPIO number
#define GPIO_CHIP_BASE 64          // The base GPIO number for gpiochip2 

int main()
{
    struct gpiod_chip *chip;
    struct gpiod_line *line;
    int ret;
    int gpio_line = GPIO_NUMBER - GPIO_CHIP_BASE;  // Local GPIO line number

    // Open the GPIO chip
    chip = gpiod_chip_open(GPIO_CHIP);
    if (!chip)
    {
        perror("Failed to open GPIO chip");
        return EXIT_FAILURE;
    }

    // Get the GPIO line (based on the offset calculated)
    line = gpiod_chip_get_line(chip, gpio_line);
    if (!line)
    {
        perror("Failed to get GPIO line");
        gpiod_chip_close(chip);
        return EXIT_FAILURE;
    }

    // Request the GPIO line as an output and set the initial value to low (0)
    ret = gpiod_line_request_output(line, "gpioset", 0);
    if (ret < 0)
    {
        perror("Failed to request GPIO line as output");
        gpiod_line_release(line);  // Ensure the line is released in case of error
        gpiod_chip_close(chip);
        return EXIT_FAILURE;
    }

    // Set the GPIO line to high (enable)
    printf("Setting GPIO %d to high (enabled)\n", GPIO_NUMBER);
    ret = gpiod_line_set_value(line, 1);  // Set value to 1 (high)
    if (ret < 0)
    {
        perror("Failed to set GPIO value");
        gpiod_line_release(line);
        gpiod_chip_close(chip);
        return EXIT_FAILURE;
    }

    // Sleep for a while to keep the pin enabled (you can modify the delay as needed)
    sleep(5);  // Keep the GPIO high for 5 seconds

    // Optionally: Set GPIO line to low (disable) after sleep
    printf("Disabling GPIO %d (set to low)\n", GPIO_NUMBER);
    gpiod_line_set_value(line, 0);  // Set value to 0 (low)

    // Release the GPIO line and close the GPIO chip
    gpiod_line_release(line);
    gpiod_chip_close(chip);

    return 0;
}
:::

1. Compile above code using ``gcc <Code_File_Name.c> -o <Executable_File_Name> -lgpiod``
2. Run executable file using `sudo` as it requires privileges, ``sudo ./<Executable_File_Name>``


### Using gpiod Command Line Tool in Linux

- Install ``gpiod`` Command Line Tool

:::{code}

    sudo apt update
    sudo apt install gpiod
:::

- ``gpiodetect`` - List all GPIO chips present on the system, their names, labels and number of GPIO lines.

- ``gpioinfo`` - List all lines of specified GPIO chips, their names, consumers, direction, active state and additional flags.

- ``gpioget`` - Read values of specified GPIO lines.

- ``gpioset`` - Set values of specified GPIO lines, and potentially keep the lines exported and wait until timeout, user input or signal.

:::{note}
For ``GPIO2_B6``, To set GPIO as High X=1 and Low X=0,

``sudo gpioset gpiochip2 14=<X>``

where, 14 is GPIO Line ( 78 - 64 )
:::

- ``gpiofind`` - Find the GPIO chip name and line offset given the line name.

- ``gpiomon`` - Wait for events on GPIO lines, specifying which events to watch, how many events to process before exiting or if the events should be reported to the console.

### How to change Functionality of GPIO Pin Like, UART, I2C etc  ?

For this refer [UART](https://docs.vicharak.in/vicharak_sbcs/vaaman2/peripherals/uart/) and [I2C](https://docs.vicharak.in/vicharak_sbcs/vaaman2/peripherals/i2c/) section which have `overlay`, on `vicharak-config`.


:::{seealso}
https://en.wikipedia.org/wiki/General-purpose_input/output
:::