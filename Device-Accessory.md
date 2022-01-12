Homebridge deCONZ exposes an accessory for each (to be) supported Zigbee or virtual device on a deCONZ gateway.

Currently, no device types are yet supported.
All accessories carry a _Stateless Programmable Switch_ service, so they can be monitored from Apple's Home app, and a custom _Device Settings_ service to configure the device at run-time.

Service | Description
-- | --
_Stateless Programmable Switch_ | Button with _Single Press_ and _Long Press_ actions.
_Device Settings_* | A service to configure the device.

*) Note that Apple's Home app does not support custom services.

## _Stateless Programmable Switch_ Service
The _Stateless Programmable Switch_ service carries the following HomeKit characteristic:

Characteristic | RW | Description
-- | -- | --
_Programmable Switch Event_ | w | Fires a _Single Press_ on receiving a web socket notification, a _Long Press_ when the gateway had been polled.

## _Device Settings_ Service
The custom _Device Settings_ service will gain additional characteristics to change how to expose the device, as devices will be supported.  A lights device could be exposed as _Lightbulb_, _Outlet_, _Valve_, or _Fan_.  Currently _Device Settings_ carries the following HomeKit characteristics:

Characteristic | RW | Description
-- | -- | --
_Expose_* | rw+ | Set to _Off_ to blacklist the device, delete the associated accessory, and add a _Device Settings_ service to the gateway accessory.
_Log Level_* | rw+ | Sets the log level for this device.
_Resource_* | r | The REST API resource(s) for the device.

*) Note that Apple's Home app does not support custom characteristics.<br>
+) Note that only the owner of the HomeKit home can write this characteristic.

