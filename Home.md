Homebridge deCONZ exposes Zigbee and virtual devices connected to a deCONZ gateway.

The gateway exposes a device using one or more resources.
The "primary" resource determines the accessory type.

Homebridge deCONZ supports the following accessory types:

Accessory | H | Device
-- | -- | --
[_Gateway_](Gateway-Accessory) | | deCONZ gateway
[_Light_](Light-Accessory) | Y | Zigbee group, light, outlet, fan, smart plug, wired switch.
[_Motion_](Motion-Accessory) | Y | Zigbee or virtual motion sensor.
[_Sensor_](Sensor-Accessory) | | Zigbee or virtual sensor.
[_Temperature_](Temperature-Accessory) | Y | Zigbee or virtual temperature sensor, optionally with humidity and air pressure or air quality.
[_Thermostat_](Thermostat-Accessory) | Y | Zigbee or virtual thermostat.
[_Contact_](Contact-Accessory) | Y | Zigbee or virtual contact sensor.
[_Warning Device_](Warning-Device-Accessory) | | Zigbee warning device (siren).
[_Window Covering_](Window-Covering-Accessory) | | Zigbee window covering controller or device.
