Homebridge deCONZ exposes a HomeKit accessory for each deCONZ gateway.
This gateway accessory is needed by Homebridge deCONZ, and cannot be un-exposed.
It persists the gateway details, including the API key, across Homebridge restarts.
It supports run-time configuration of which devices to expose to HomeKit.

The gateway accessory carries the following HomeKit services:

Service | Description
-- | --
_Gateway_* | Primary service for the gateway settings.
_Stateless Programmable Switch_ | Button with _Single Press_, _Double Press_ and _Long Press_ actions.<br>This service is added, because Apple's Home app doesn't show the _Favourite_ setting on _Not Supported_ accessories.

*) Note that Apple's Home app does not support custom services.

## _Gateway_ Service
The custom _Gateway_ service carries the following HomeKit characteristics:

Characteristic | RW | Description
-- | -- | --
_Last Updated_* | r | Shows the last time Homebridge deCONZ polled the gateway.
_Log Level_* | rw+ | Sets the log level for this gateway.
_Restart_* | rw+ | Set to _On_ to restart the gateway.<br>Resets to _Off_ automatically, after the gateway has restarted.
_Search_* | rw+ | Set to _On_ to have the gateway search for new Zigbee devices.<br>Resets to _Off_ automatically, after 120s.
_Status Active_ | w | Shows whether Homebridge deCONZ is currently connected to the gateway.
_Transition Time_* | rw | Sets the `transitiontime` for the next light state updates.<br>Resets to 0.4s automatically, 500ms after the first update.
_Unlock_* | rw+ | Set to _On_ to unlock the gateway, so new API clients can obtain an API key.<br>Resets to _Off_ automatically, after 60s.

*) Note that Apple's Home app does not support custom characteristics.<br>
+) Note that, except for _Transition Time_, only the owner of the HomeKit home can write these characteristics.

## _Stateless Programmable Switch_ Service
The _Stateless Programmable Switch_ service carries the following HomeKit characteristic:

Characteristic | RW | Description
-- | -- | --
_Programmable Switch Event_ | | Fires a _Single Press_ once a minute, a _Double Press_ once an hour, and a _Long Press_ once a day.
