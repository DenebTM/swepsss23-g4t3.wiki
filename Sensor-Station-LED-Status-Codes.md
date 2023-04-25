The sensor station is in possession of an LED that is used to show a visual status for the following:

- the current Bluetooth connection state - and, if there are no issues there
- warnings about sensors being out of range

The LED codes are explained below.

## Bluetooth connectivity

These take priority over sensor warnings. If there is both an active sensor warning and the Bluetooth status is not "OK", only the Bluetooth status code will be shown. (**TODO** Issue #121)

* **Solid Green**: OK\
  The sensor station is currently paired with and connected to an access point.\
  It is not visible on Bluetooth and does not accept connection requests.\
  There are no active sensor warnings.
* **Blinking Red/Off, 2-second period**: Disconnected\
  The sensor station is paired with an access point but has become disconnected, and is currently trying to reconnect.\
  It is visible on Bluetooth and will only accept a connection request from its paired access point.
* **Solid Red**: Unpaired\
  Sensor station has either\
  a) Just started up and not yet been put into pairing mode\
  b) Been put into pairing mode and timed out
* **Blinking Blue/Off, 0.5-second period**: Pairing\
  Sensor station is currently in pairing mode.\
  It is visible on Bluetooth and will pair with the first connecting device.

## Sensor warnings

**TODO** WIP

**TODO** Not implemented

When there are multiple active sensor warnings, the LED will cycle between them. After each status code, there is a 2-second pause where the LED is off.

* **Blinking Yellow, 3x slow**\
  Air pressure reading out of range
* **Blinking Yellow, 3x fast + 2x slow**\
  Temperature reading out of range
* **Blinking Purple, 3x fast + 2x slow**\
  Light intensity reading out of range
* **Blinking Purple, 3x slow**\
  Air quality reading out of range
* **Blinking Cyan, 3x slow**\
  Humidity reading out of range
* **Blinking Cyan, 3x fast + 2x slow**\
  Soil moisture reading out of range