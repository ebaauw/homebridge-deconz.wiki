Homebridge deCONZ exposes an accessory for each supported Zigbee or virtual device on a deCONZ gateway.

The gateway exposes a device using one or more resources.
Each resource exposes a function of the device, typically corresponding to a Zigbee endpoint and cluster.
Typically, the accessory will contain a service per resource, but there are some exceptions.
Additionally, each device accessory has a _Device Settings_ service.

## _Device Settings_ Service
The custom _Device Settings_ service will gain additional characteristics to change how to expose the device, as devices will be supported.  A lights device could be exposed as _Lightbulb_, _Outlet_, _Valve_, or _Fan_.  Currently _Device Settings_ carries the following HomeKit characteristics:

Characteristic | RW | Description
-- | -- | --
_Expose_* | rw+ | Set to _Off_ to blacklist the device, delete the associated accessory, and add a _Device Settings_ service to the gateway accessory.
_Log Level_* | rw+ | Sets the log level for this device.
_Resource_* | r | The REST API resource(s) for the device.

*) Note that Apple's Home app does not support custom characteristics.<br>
+) Note that only the owner of the HomeKit home can write this characteristic.

