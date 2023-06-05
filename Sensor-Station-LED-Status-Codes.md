The sensor station is in possession of an LED that is used to show a visual status for the following:

- the current Bluetooth connection state - and, if there are no issues there
- warnings about sensors being out of range

The LED codes are explained below.

## Initialization errors

These are shown immediately after the sensor station has finished booting. Execution is effectively halted when either of these are shown.

* **Blinking Red/Off, 0.4-second period**: Bluetooth LE Initialization failed

* **Blinking Red/Cyan/Off, 0.6-second period**: Gas sensor (BME688) initialization failed

## Bluetooth connectivity

These take priority over sensor warnings. If there is both an active sensor warning and the Bluetooth status is not "OK", only the Bluetooth status code will be shown. (**TODO** Issue #121)

* **Solid Green**: OK\
  The sensor station is currently paired with and connected to an access point.\
  It is not visible on Bluetooth and does not accept connection requests.\
  There are no active sensor warnings.\
  In order to save power, the LED is automatically turned off after 10 seconds while in this state. Press button 2 (innermost) in order to turn it back on.

* **Blinking Red/Off, 2-second period**: Disconnected\
  The sensor station is paired with an access point but has become disconnected, and is currently trying to reconnect.\
  It is visible on Bluetooth and will only accept a connection request from its paired access point.

* **Solid Red**: Unpaired\
  Sensor station has either\
  a) Just started up and not yet been put into pairing mode\
  b) Been put into pairing mode and timed out

* **Blinking Blue/Off, 0.4-second period**: Pairing\
  Sensor station is currently in pairing mode.\
  It is visible on Bluetooth and will pair with the first connecting device.

## Sensor warnings

When there are multiple active sensor warnings, the LED will cycle between them. After each status code, there is a 2-second pause where the LED is off.

* **Blinking Yellow, 4x slow**\
  Air pressure reading out of range
* **Blinking Yellow, 3x fast + 3x slow**\
  Temperature reading out of range
* **Blinking Purple, 4x slow**\
  Light intensity reading out of range
* **Blinking Purple, 3x fast + 3x slow**\
  Air quality reading out of range
* **Blinking Cyan, 4x slow**\
  Humidity reading out of range
* **Blinking Cyan, 3x fast + 3x slow**\
  Soil moisture reading out of range

## Other

* **Blinking Yellow/Red/Off, 2-second period**: Station ID changed while paired\
  Will be cleared as soon as either the ID is changed back to the expected value, or the sensor station is re-paired.