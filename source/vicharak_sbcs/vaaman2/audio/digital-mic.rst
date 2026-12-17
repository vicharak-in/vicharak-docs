.. _vaaman2-digital-mic:

#############
Digital MIC
#############

.. image:: /_static/images/rk3588-vaaman2/vaaman2-digital-mic.webp
   :width: 90%
   :alt: Vaaman 2 digital microphone connectors

Vaaman 2 provides two digital microphone inputs, labeled ``L_MIC`` (left) and
``R_MIC`` (right). The inputs support digital microphone formats such as I2S
and PDM and are intended for compact MEMS microphone modules.

Hardware Interface
==================

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - **Property**
     - **Details**
   * - Connectors
     - ``L_MIC`` and ``R_MIC``
   * - Connector type
     - Wire-to-board JST
   * - Pins per connector
     - 2
   * - Pitch
     - 1.25 mm
   * - Signal format
     - I2S / PDM digital microphone

.. note::

   The digital microphone connectors are separate from the analog microphone
   input and the 3.5 mm audio jack. Use the correct connector for your
   microphone type.

Connecting a Digital Microphone
===============================

1. Power off Vaaman 2 before connecting or removing a microphone.
2. Connect the microphone clock, data, power, and ground lines as required by
   the microphone module. Refer to the connector labeling on the board and your
   microphone datasheet.
3. Power on the board and boot into Linux.
4. Confirm that the microphone is detected:

   .. code-block:: bash

      arecord -l

5. Record a short sample:

   .. code-block:: bash

      arecord -D plughw:<card>,<device> -f S16_LE -r 16000 -c 2 digital_mic.wav

   Replace ``<card>`` and ``<device>`` with the values reported by
   ``arecord -l``.

6. Play the recording back:

   .. code-block:: bash

      aplay digital_mic.wav

Recording Tips
==============

- Use ``plughw`` instead of ``hw`` so ALSA can convert unsupported formats.
- Select the correct card and device with ``alsamixer`` (press ``F6`` to choose
  the sound card).
- Keep the microphone wires short and away from high-speed signals and power
  rails.
- If no device is listed, verify the microphone power, clock, and data
  connections, and check the kernel log:

  .. code-block:: bash

     sudo dmesg | grep -i -E 'mic|pdm|i2s'

Troubleshooting
===============

No microphone detected
----------------------

- Verify the connector orientation and that the microphone is powered.
- Check that the correct device tree overlay is enabled.
- Confirm the microphone appears in ``arecord -l``.

Low volume or noise
-------------------

- Increase the capture gain in ``alsamixer`` (press ``F4`` for capture
  controls).
- Use a microphone module with a built-in amplifier if the signal is weak.
- Improve grounding and keep the microphone away from power and high-speed
  signal traces.
