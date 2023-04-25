⚠️⚠️⚠️ **WIP**, subject to change (mostly done though)

This document details, among other things, the Bluetooth LE services and
characteristics used to transmit information between sensor stations and
access points.

External documents are referenced, please find them in the
[External references](#external-references) section at the end of this document.


## General information

Bluetooth Low Energy sends information as a collection of bytes. Multi-byte
values are sent in little-endian order, meaning the least significant byte comes
first.

### UUID format

For brevity's sake, short-form 16-bit UUIDs are used. These map to the following, long-form UUID format:

  `0000xxxx-0000-1000-8000-00805f9b34fb`

Where `xxxx` is substituted for the UUID specified in this document.

### Abbreviations used

- uint&lt;N&gt;: unsigned integer with a length of N bits

- sint&lt;N&gt;: signed integer with a length of N bits

- R/W/N: Interaction modes with a characteristic

  - R: Read; sent by the sensor station
  - W: Write; sent by the access point
  - N: Notify; can be subscribed to by the access point to receive
    updates automatically


## Device appearance

- **Device name**: PH SensorStation
- **Manufacturer name**: UIBK SE G4T3
- **Appearance value (see [1])**: `0x3621`
  - This appearance value is not defined by the Bluetooth spec, so it is (at
    least in theory) unique to our devices. Recommend looking for this
    appearance value instead of the device name when searching for sensor
    stations.


## Services

### Device Information Service

**UUID**: `180a`

This service is part of the official Bluetooth specification, but has been
extended by the "Station ID" characteristic for our purposes.

| Characteristic           | UUID | data type | R/W/N | Notes                                                                 |
| ------------------------ | ---- | --------- | ----- | --------------------------------------------------------------------- |
| Manufacturer Name String | 2a29 | string    | R     | Is always "UIBK SE G4T3"                                              |
| Station ID               | f001 | uint8     | R/N   | Set by DIP switch on the sensor station; also available via service data for UUID `180a` before a connection is established |

### Environmental Sensing Service (ESS)

**UUID**: `181a`

This service is part of the official Bluetooth LE specification, but has been
extended for our purposes; in particular, air quality index and soil moisture
are not part of the official spec, so those attributes have been added.

| Characteristic    | UUID | data type | R/W/N | Notes                                                                   |
| ----------------- | ---- | --------- | ----- | ----------------------------------------------------------------------- |
| Air pressure      | 2a6d | uint32    | R/N   | See [2] (3.175)                                                         |
| Temperature       | 2a6e | sint16    | R/N   | See [2] (3.211)                                                         |
| Humidity          | 2a6f | uint16    | R/N   | See [2] (3.121)                                                         |
| Illuminance       | 2afb | uint24    | R/N   | See [2] (3.123)                                                           |
| Air quality index | f105 | uint16    | R/N   | Index value between 0 and 500; see [3]                                                                 |
| Soil moisture     | f106 | uint8     | R/N   | Percentage value between 0 and 100; 0xff (255) indicates sensor failure |

### Sensor Warning Service

**UUID**: `ff00`

| Characteristic    | UUID | data type | R/W/N | Notes |
| ---------------   | ---- | --------- | ----- | ----- |
| Air pressure      | ff01 | uint8     | W     | *     |
| Temperature       | ff02 | uint8     | W     | *     |
| Humidity          | ff03 | uint8     | W     | *     |
| Illuminance       | ff04 | uint8     | W     | *     |
| Air quality index | ff05 | uint8     | W     | *     |
| Soil moisture     | ff06 | uint8     | W     | *     |
| ---------------   | ---- | --------- | ----- | ----- |
| Warning active    | ff80 | uint8     | R/N   | *     |

\* Writing a value `!= 0` to any of the characteristics UUID=`ff01..ff06` clears the warning for the corresponding sensor. Writing any other value sets the warning as active.

### Clearing a warning

Relevant characteristic: UUID=`ff80`

Warnings are cleared upon a press to button 1 (physically: the second button from the right).

When a warning is set active, `1` is written to the characteristic. This value is kept until cleared.

When the button is pressed, `0` is written to the characteristic and the internal warning state is cleared.


## External references

[1]: [Bluetooth Assigned Numbers](https://btprodspecificationrefs.blob.core.windows.net/assigned-numbers/Assigned%20Number%20Types/Assigned_Numbers.pdf)

[2]: [Bluetooth GATT Specification Supplement, Version 8](https://www.bluetooth.org/docman/handlers/DownloadDoc.ashx?doc_id=555004)

[3]: [Bosch BME688 datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme688-ds000.pdf)