Homebridge deCONZ exposes Zigbee and virtual devices connected to a deCONZ gateway.

The gateway exposes a device using one or more resources.
The "primary" resource determines the accessory type.

Homebridge deCONZ supports the following accessory types:

Accessory | H | Device
-- | -- | --
[_Air Purifier_](Air-Purifier-Accessory) | | Air Purifier.
[_Gateway_](Gateway-Accessory) | | deCONZ gateway
[_Light_](Light-Accessory) | Y | Zigbee group, light, outlet, fan, smart plug, wired switch.
[_Sensor_](Sensor-Accessory) | Y | Zigbee or virtual sensor.
[_Thermostat_](Thermostat-Accessory) | Y | Zigbee or virtual thermostat.
[_Warning Device_](Warning-Device-Accessory) | | Zigbee warning device (siren).
[_Window Covering_](Window-Covering-Accessory) | | Zigbee window covering controller or device.
