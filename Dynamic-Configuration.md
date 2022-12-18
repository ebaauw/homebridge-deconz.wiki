Homebridge deCONZ can be configured at run-time.
For this, Homebridge deCONZ provides configuration API.
This is a REST API, that, for security reasons, is accessible only from the server running Homebridge.
Eventually, Homebridge deCONZ will use the [Homebridge Plugin Custom UI Utils](https://github.com/homebridge/plugin-ui-utils) to provide a configuration user interface.
For now, you can use any REST client, like _Postman_, or even `curl` to configure Homebridge deCONZ.

## Configuration API
The configuration API of Homebridge deCONZ listens to `http://127.0.0.1:`_uiPort_`/`.
On startup, Homebridge deCONZ issues a log message with this port:
```
[deCONZ] ui server: listening on http://127.0.0.1:52523/
```
The API provides the following end points:

End Point | Method | Path
-- | -- | --
[Ping](#ping) | `GET` | `/ping`
[List Gateways](#list-gateways) | `GET` | `/gateways`
[Get Gateway Info](#get-gateway-info) | `GET` | `/gateways/`_GatewayID_
[Update Gateway Settings](#update-gateway-settings) | `PUT` | `/gateways/`_GatewayID_`/settings`
[List Devices](#list-devices) | `GET` | `/gateways/`_GatewayID_`/devices`
[Get Device Info](#get-device-info) | `GET` | `/gateways/`_GatewayID_`/devices/`_DeviceID_
[Update Device Settings](#update-device-settings) | `PUT` | `/gateways/`_GatewayID_`/devices/`_DeviceID_`/settings`
[List Accessories](#list-accessories) | `GET` | `/gateways/`_GatewayID_`/accessories`
[Get Accessory Info](#get-accessory-info) | `GET` | `/gateways/`_GatewayID_`/accessories/`_AccessoryID_
[Update Accessory Settings](#update-accessory-settings) | `PUT` | `/gateways/`_GatewayID_`/accessories/`_AccessoryID_ `/settings`


## Ping
Check whether the configuration API can be reached.

If it can be reached, the API responds with `"pong"`.

### Example
```
$ curl http://127.0.0.1:52523/ping
"pong"
```

## List Gateways
List the deCONZ gateways known to Homebridge deCONZ.

### Example
```
$ curl http://127.0.0.1:52523/gateways | json
{
  "pi5": {
    "config": {
      "apiversion": "1.16.0",
      "bridgeid": "00212EFFFF03D4A7",
      "datastoreversion": "93",
      "devicename": "ConBee II",
      "factorynew": false,
      "mac": "dc:a6:32:6f:81:2c",
      "modelid": "deCONZ",
      "name": "pi5",
      "replacesbridgeid": null,
      "starterkitid": "",
      "swversion": "2.19.3"
    },
    "host": "pi5",
    "id": "00212EFFFF03D4A7"
  }
}
```

## Get Gateway Info

## Update Gateway Settings

## List Devices

## Get Device Info

## Update Device Settings

## List Accessories

## Get Accessory Info

## Update Accessory Settings