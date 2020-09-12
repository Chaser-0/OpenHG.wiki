Implements [Shelly 1](https://shelly.cloud/products/shelly-1-smart-home-automation-relay/).

Configuration sample:
``` json
{
  "Devices": {
    "devId": {
      "Name": "Device's Name",
      "Class": "Shelly1",
      "Room": "roomId",
      "extraParams": {
        "shellyDevId": "0123456789AB"
      }
    },
  }
}
```

You'll find your shellyDevId in your devices MQTT topic.