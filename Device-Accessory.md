Homebridge deCONZ exposes an accessory for each Zigbee or virtual device on a deCONZ gateway.

In addition to the device-specific services, each device accessory carries a _Device Settings_ service to configure the device at run-time.

Service | Description
-- | --
_Device Settings_* | A service per blacklisted device to re-expose the device.

*) Note that Apple's Home app does not support custom services.

## _Device Settings_ Service
The custom _Device Settings_ service carries the following HomeKit characteristics:

Characteristic | RW | Description
-- | -- | --
_Expose_* | rw+ | Set to _Off_ to blacklist the device, delete the associated accessory, and add a _Device Settings_ service to the gateway accessory.
_Log Level_* | rw+ | Sets the log level for this device.
_Resource_* | r | The resources for the device.

*) Note that Apple's Home app does not support custom characteristics.<br>
+) Note that only the owner of the HomeKit home can write this characteristic.
