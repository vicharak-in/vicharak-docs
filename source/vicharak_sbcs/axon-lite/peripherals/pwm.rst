
##############
PWM
##############


.. _Axon Lite GPIO Header: https://docs.vicharak.in/vicharak_sbcs/axon-lite/axon-lite-gpio-description/#axon-lite-gpios-header

.. warning::

    We recommend to use Vicharak 6.1 kernel and latest `Debian 13 trixie
    <https://downloads.vicharak.in/vicharak-axon-lite/debian/13_trixie/>`_ , in order to support below overlays. Flash Image
    using this :doc:`Documentation </vicharak_sbcs/axon-lite/axon-lite-linux/linux-usage-guide/rockchip-develop-guide>`

    .. code::

        sudo apt update
        sudo apt reinstall linux-image-6.1.75-axon-lite linux-headers-6.1.75-axon-lite

Introduction
-----------

PWM stands for Pulse Width Modulation, a technique used to control the amount of power delivered to a device. PWM generates a digital signal that switches between high (on) and low (off) at a consistent frequency. The key characteristic of PWM is the "duty cycle," which represents the percentage of time the signal remains high in one cycle.

- Axon Lite has ``6`` PWMs on ``PWM2 Channels`` (Channels 2, 3, 4, 5, 6, 7 with muxing).

.. tip::
    To get more information on `Axon Lite GPIO Header`_. 

Understanding Duty Cycle in PWM
-----------

A 50% duty cycle means the signal is high for half the time and low for the other half.

A 100% duty cycle means the signal is always high.

A 0% duty cycle means the signal is always low.

Why Use PWM with GPIO?
---------------------

When a GPIO pin is configured for PWM, it allows you to generate a varying voltage or power level from a simple digital output. This configuration is useful for:

- Controlling motors: PWM signals control motor speed by adjusting the duty cycle, which in turn regulates the average power delivered to the motor.

- Dimming LEDs: Instead of using resistors or analog circuits, you can dim LEDs by controlling the duty cycle of the PWM signal.

- Generating analog signals: Though PWM is a digital signal, when combined with filtering, it can approximate an analog voltage for use in certain types of analog circuits.


How to use GPIO Pins as PWM Protocol ?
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



5. Select overlays as per your requirement (``PWM2_CH2_M3`` / ``PWM2_CH3_M3`` / ``PWM2_CH4_M2`` / ``PWM2_CH5_M2`` / ``PWM2_CH6_M3`` / ``PWM2_CH7_M3``) by pressing ``spacebar`` on keyboard, then select ``Ok``.

.. code-block:: console

    ┌──────────────────────────────────┤ VICHARAK_CONFIG ├─────────────────────────────────────┐
    │ Please select overlays:                                                                  │
    │                                                                          │
    │  [ ] Enable I2C0 on 40 Pin GPIO Header Axon Lite V1.2                                    │
    │  [ ] Enable I2C3 on 40 Pin GPIO Header Axon Lite V1.2                                    │
    │  [ ] Enable I2C4m2 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [ ] Enable I2C4m3 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [ ] Enable I2C7m1 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [ ] Enable I2C7m2 on 40 Pin GPIO Header Axon Lite V1.2                                  │
    │  [ ] Enable I2C8 on 40 Pin GPIO Header Axon Lite V1.2                                    │
    │  [ ] Enable IMX219 camera on R-Pi connector / DCPHY RX0 (Axon Lite V1.2)                 │
    │  [ ] Enable IMX415 camera on CSI1 connector (Axon Lite V1.2)                             │
    │  [ ] Enable IMX415 camera on CSI3 connector (Axon Lite V1.2)                             │
    │  [ ] Enable IMX415 camera on R-Pi connector / DCPHY RX0 (Axon Lite V1.2)                 │
    │  [ ] Enable MIPI DSI Waveshare Panel on Axon Lite V1.2                                   │
    │  [ ] Enable PWM2_CH2_M3 on 40 Pin GPIO Header Axon Lite V1.2                             │
    │  [ ] Enable PWM2_CH3_M3 on 40 Pin GPIO Header Axon Lite V1.2                             │
    │  [ ] Enable PWM2_CH4_M2 on 40 Pin GPIO Header Axon Lite V1.2                             │
    │  [*] Enable PWM2_CH5_M2 on 40 Pin GPIO Header Axon Lite V1.2                             │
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


Configuring and Controlling PWM's chip
--------------------------------------

Befor you dive into below steps, make sure you are in root user.

.. code-block::

    sudo su


Each PWM chip manages a PWM channel. For example, you want control ``pwmchip0``.

1. **Export a PWM channel:**

   - For export a PWM channel of pwmchip0:

   .. code-block::

      echo 0 > /sys/class/pwm/pwmchip0/export

2. **Enable a PWM channel and set duty_cycle and period:**

   - Set the period (in nanoseconds)

   - ``Period`` defines the total time for one cycle of the PWM signal.

   .. code-block::

      echo 2000000 > /sys/class/pwm/pwmchip0/pwm0/period

   - Set the duty cycle (in nanoseconds)
   - ``Duty_cycle`` cycle specifies how long the signal stays high during one period.

   .. code-block::

      echo 1500000 > /sys/class/pwm/pwmchip0/pwm0/duty_cycle

   - Enable the PWM signal
   - ``Enable`` starts the PWM output. 

   .. code-block::

      echo 1 > /sys/class/pwm/pwmchip0/pwm0/enable



3. **Disable a PWM channel:**

   - To stop the PWM output:

   .. code-block::

      echo 0 > /sys/class/pwm/pwmchip0/pwm0/enable

4. **Unexport the PWM channel:**

   - When you’re done using the PWM channel, it's a good practice to unexport it:

   .. code-block::

      echo 0 > /sys/class/pwm/pwmchip0/unexport

Example of using the PWM protocol
----------------------------------

This example demonstrates controlling a **3200 RPM DC motor** using the PWM (Pulse Width Modulation) protocol.

- **Setting a higher duty cycle** increases the motor's speed.
- **Setting a lower duty cycle** decreases the motor's speed.

The motor's rotation speed depends on the duty cycle — running faster with a higher value and slower with a lower value.

1. **Export a PWM Channel**: Prepares the PWM channel for motor control.

2. **Enable and Configure PWM**: Sets the period (cycle duration) and duty cycle (signal high time) to control motor speed, then starts the motor.

3. **Disable PWM**: Stops the motor by halting the output signal.

4. **Unexport PWM Channel**: Releases the PWM channel, resetting it for future use.
