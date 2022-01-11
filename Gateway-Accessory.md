Homebridge deCONZ exposes a HomeKit accessory for each deCONZ gateway.
This gateway accessory is needed by Homebridge deCONZ, and cannot be un-exposed.
It persists the gateway details, including the API key, across Homebridge restarts.
It supports run-time configuration of which devices to expose to HomeKit.

The gateway accessory carries the following HomeKit services:

Service | Description
-- | --
_Gateway Settings_* | Primary service for the gateway settings.
_Stateless Programmable Switch_ | Button with _Single Press_ action.<br>This service is added, because Apple's Home app doesn't show the _Favourite_ setting on _Not Supported_ accessories.
_Device Settings_* | A service per device type, _Groups_, _Lights_, _Sensors_, _Schedules_, to expose devices of the type.<br>A service per blacklisted device to re-expose the device.

*) Note that Apple's Home app does not support custom services.

## _Gateway Settings_ Service
The custom _Gateway Settings_ service carries the following HomeKit characteristics:

Characteristic | RW | Description
-- | -- | --
_Expose_* | rw+ | Expose gateway devices to HomeKit.<br>Set to _On_ to obtain an API key and add an accessory for each Zigbee or virtual device on the gateway.  Note that you need to unlock the gateway, unless Homebridge deCONZ is running on the same host as deCONZ.<br>Set to _Off_ to delete the API key from the gateway and to delete the accessories for devices on the gateway.<br>Resets to _Off_ automatically when the API key has been removed from the gateway.
_Expose Groups_* | rw+ | Expose groups on the gateway to HomeKit.
_Expose Lights_* | rw+ | Expose lights devices on the gateway to HomeKit.
_Expose Schedules_* | rw+ | Expose schedules on the gateway to HomeKit.
_Expose Sensors_* | rw+ | Expose sensors devices on the gateway to HomeKit.
_Heartrate_* | rw+ | Sets the interval by which Homebridge deCONZ polls the gateway.<br>Note that polling is enabled only, when Homebridge deCONZ has a valid API key.
_Last Updated_* | r | Shows the last time Homebridge deCONZ polled the gateway.
_Log Level_* | rw+ | Sets the log level for this gateway.
_Restart_* | rw+ | Set to _On_ to restart the gateway.<br>Resets to _Off_ automatically, after the gateway has restarted.
_Search_* | rw+ | Set to _On_ to have the gateway search for new Zigbee devices.<br>Resets to _Off_ automatically, after 120s.
_Status Active_ | w | Mirrors _Expose_, so Eve shows a warning icon when _Expose_ is off.
_Transition Time_* | rw | Sets the `transitiontime` for the next light state updates.<br>Resets to 0.4s automatically, 500ms after the first update.
_Unlock_* | rw+ | Set to _On_ to unlock the gateway, so new API clients can obtain an API key.<br>Resets to _Off_ automatically, after 60s.

*) Note that Apple's Home app does not support custom characteristics.<br>
+) Note that, except for _Transition Time_, only the owner of the HomeKit home can write these characteristics.

## _Stateless Programmable Switch_ Service
The _Stateless Programmable Switch_ service carries the following HomeKit characteristic:

Characteristic | RW | Description
-- | -- | --
_Programmable Switch Event_ | w | Fires a _Single Press_ once a minute, a _Double Press_ once an hour, and a _Long Press_ once a day.

## _Device Settings_ Service
The custom _Device Settings_ service carries the following HomeKit characteristics:

Characteristic | RW | Description
-- | -- | --
_Expose_* | rw+ | Set to _On_ to un-blacklist the device, delete the _Device Settings_ service from the gateway accessory, and re-expose the associated accessory (with its own _Device Settings_ service).<br>Set to _Off_ to blacklist the device, delete the associated accessory, and add a _Device Settings_ service to the gateway accessory.
_Resource_* | r | The resources for the device.

*) Note that Apple's Home app does not support custom characteristics.<br>
+) Note that only the owner of the HomeKit home can write this characteristic.
