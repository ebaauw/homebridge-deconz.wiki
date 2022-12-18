Homebridge deCONZ exposes a HomeKit accessory for each deCONZ gateway.
This gateway accessory is needed by Homebridge deCONZ, and cannot be un-exposed.
It persists the gateway details, including the API key, across Homebridge restarts.
It supports run-time configuration of which devices to expose to HomeKit.

The gateway accessory carries the following HomeKit services:

Service | Description
-- | --
_Gateway_* | Primary service for the gateway.
_Stateless Programmable Switch_ | Button with _Single Press_, _Double Press_ and _Long Press_ actions.<br>This service is added, because Apple's Home app doesn't show the _Favourite_ setting on _Not Supported_ accessories.

*) Note that Apple's Home app does not support custom services.

## _Gateway_ Service
The custom _Gateway_ service carries the following HomeKit characteristics:

Characteristic | RW | Description
-- | -- | --
_Last Updated_* | r | Shows the last time Homebridge deCONZ polled the gateway.
_Status Active_ | w | Shows whether Homebridge deCONZ is currently connected to the gateway.
_Transition Time_* | rw | Sets the `transitiontime` for the next light state updates.<br>Resets to 0.4s automatically, 500ms after the first update.

*) Note that Apple's Home app does not support custom characteristics.<br>
+) Note that, except for _Transition Time_, only the owner of the HomeKit home can write these characteristics.

## _Stateless Programmable Switch_ Service
The _Stateless Programmable Switch_ service carries the following HomeKit characteristic:

Characteristic | RW | Description
-- | -- | --
_Programmable Switch Event_ | | Fires a _Single Press_ once a minute, a _Double Press_ once an hour, and a _Long Press_ once a day.

## Dynamic Settings

Key | Type | Default | Description
-- | -- | -- | --
`autoExpose` | object | | Auto-expose new (virtual) devices, exposed by the deCONZ REST API.
`autoExpose.groups` | boolean | `false` | Auto-expose new Zigbee groups, exposed through a `/groups` resource.
`autoExpose.lights` | boolean | `true` | Auto-expose new Zigbee devices exposed through a `/lights` resources (and, optionally, additional `/lights` and `/sensors` resources).
`autoExpose.schdules | boolean | `false` | Auto-expose new schudules, exposed through a `/schedules` resource.
`autoExpose.sensors` | boolean | `true` | Auto-expose new Zigbee or virtual devices, exposed through a `/sensors` resource (and, optionally additional `/sensors` resources).
