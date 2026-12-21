.. _axon-hotspot-manager:

Hotspot Manager
===============

**Hotspot Manager** is a feature in ``vicharak-config`` that lets you create and
enable a Wi-Fi hotspot directly on the Vicharak Axon. You can also use it to access
the board without a monitor, keyboard, UART cable, or Type-C cable: connect a
laptop or phone to the hotspot created by the board and SSH into it.

Default hotspot settings:

- **SSID:** ``VicharakHotspot``
- **Password:** ``Vicharak123`` (minimum 8 characters)
- **IP address:** ``10.42.0.1/24``
- **SSH:** ``ssh vicharak@10.42.0.1``

Getting latest vicharak-config
------------------------------

Hotspot Manager is available in the latest version of ``vicharak-config``. To
update or install it, run:

.. code-block:: console

    sudo apt update
    sudo apt install vicharak-config

Disable Wi-Fi before enabling the hotspot
-----------------------------------------

.. warning::

    Before creating or enabling the hotspot, disable your existing Wi-Fi
    connection. Open ``Connectivity`` → ``Network`` in ``vicharak-config`` (or
    use ``nmtui``) and deactivate the current Wi-Fi connection. The onboard
    Wi-Fi interface cannot be used for a normal Wi-Fi connection and a hotspot
    at the same time.

Creating a hotspot
------------------

1. Open a terminal (``Ctrl+Alt+T``).

2. Run ``sudo vicharak-config``.

3. Select ``Connectivity`` and press ``Enter``.

4. Select ``Hotspot Manager`` from the ``Manage Connectivity`` menu.

.. code-block:: console

    ┌───────────────────────────────────┤ VICHARAK_CONFIG ├────────────────────────────────────┐
    │ Manage Connectivity                                                                      │
    │                                                                                          │
    │                                        Network                                           │
    │                                     Hotspot Manager                                      │
    │                                                                                          │
    │                      <Ok>                               <Cancel>                         │
    └──────────────────────────────────────────────────────────────────────────────────────────┘

5. The ``Advanced Hotspot Manager`` menu shows the currently saved hotspot
   details and the available modes. Use ``Space`` to select one mode and
   ``Enter`` to apply it.

.. code-block:: console

    ┌───────────────────────────────────┤ Advanced Hotspot Manager ├───────────────────────────┐
    │ Saved Hotspot -> SSID: VicharakHotspot | Password: Vicharak123 | IP: 10.42.0.1/24        │
    │                                                                                          │
    │ Space = select one mode, Enter = apply.                                                  │
    │                                                                                          │
    │  ( ) Immediate Activation                                                                │
    │  ( ) On Boot-Time                                                                        │
    │  ( ) Hardware Triggered (using recovery button)                                          │
    │  (*) Disable All Hotspot Modes                                                           │
    │  ( ) Create / Recreate Hotspot (SSID, Password & IP)                                     │
    │                                                                                          │
    │                      <Ok>                               <Cancel>                         │
    └──────────────────────────────────────────────────────────────────────────────────────────┘

6. Select ``Create / Recreate Hotspot (SSID, Password & IP)`` and press
   ``Enter``. You will be prompted for the following details one by one.

   **Hotspot name (SSID):**

   .. code-block:: console

       Enter your desired Hotspot Name (SSID):
       VicharakHotspot

   **Wi-Fi password (minimum 8 characters):**

   .. code-block:: console

       Enter a Wi-Fi Password (minimum 8 characters):
       Vicharak123

   **Hotspot IP address with subnet:**

   .. code-block:: console

       Enter Hotspot IP with Subnet (e.g. 10.42.0.1/24):
       10.42.0.1/24

   You can change the SSID, password, and IP address to your own values. If
   the subnet is omitted, ``/24`` is added automatically.

7. After a successful creation, ``vicharak-config`` displays:

   .. code-block:: console

       Success! Hotspot '<SSID>' created with IP '<IP>'.

   The hotspot profile is saved but kept inactive until you select an
   activation mode.

Activation modes
----------------

Open ``Connectivity`` → ``Hotspot Manager`` again, select one of the following
modes, and press ``Enter``:

``Immediate Activation``
    Starts the hotspot immediately. Use this mode when the board is already
    running and you want to connect to it now.

``On Boot-Time``
    Enables the hotspot to start automatically whenever the Axon boots. This
    is useful for headless access after every power cycle.

``Hardware Triggered (using recovery button)``
    Enables the hotspot to be toggled with the board's recovery button. Press
    the recovery button; once the white status LED starts blinking, the hotspot
    is active. Press the recovery button again to turn the hotspot off.

``Disable All Hotspot Modes``
    Stops the hotspot and disables all automatic activation modes.

.. note::

    If you select ``Immediate Activation``, ``On Boot-Time``, or
    ``Hardware Triggered`` before creating a hotspot, ``vicharak-config``
    reports that no hotspot exists. Create the hotspot first using
    ``Create / Recreate Hotspot (SSID, Password & IP)``.

Connecting and logging in over SSH using Hotspot
-------------------------------------------------

1. Power on the Axon and activate the hotspot using your preferred mode.

2. On your laptop, phone, or another device, scan for Wi-Fi networks and
   connect to the hotspot SSID (``VicharakHotspot`` by default). Enter the
   hotspot password (``Vicharak123`` by default).

3. Open a terminal on the client device and SSH into the Axon:

   .. code-block:: console

       ssh vicharak@10.42.0.1

4. When prompted, enter the password for the ``vicharak`` user on the Axon.
   The SSH password is the board's user password, not the hotspot Wi-Fi
   password.

If you changed the hotspot IP while creating it, use that IP address instead of
``10.42.0.1`` in the ``ssh`` command.
