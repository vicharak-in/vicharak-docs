.. _vaaman2_wifi_hotspot:

####################
Set WiFi hotspot
####################

This documenatation will guide, how to set hotspot manully with configuration user provide.


Using Command
=================

Set SSID and Password
-------------------------

.. code::

    sudo nmcli device wifi hotspot ifname wlan0 con-name Vaaman 2Host ssid Vaaman 2Host password 12345678

Sets the Wi-Fi security method to use WPA-PSK (Wi-Fi Protected Access Pre-Shared Key )
------------------------------------------------------------------------------------------

.. code::

    sudo nmcli connection modify Vaaman 2Host 802-11-wireless-security.key-mgmt wpa-psk

Set a static IPv4 address
-----------------------------

.. code::
    
    sudo nmcli connection modify Vaaman 2Host ipv4.addresses 10.9.8.7/24

Brings up the network connection
------------------------------------

.. code::

    sudo nmcli connection up Vaaman 2Host
