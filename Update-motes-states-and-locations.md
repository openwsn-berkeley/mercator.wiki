# Prerequisite

* Make sure the IoTLab CLI tools are installed: [CLI Tools Installation guide](https://github.com/iot-lab/iot-lab/wiki/CLI-Tools-Installation)
* Make sure the **iotlabcli** python module is in its latest version: ```pip install -U iotlabcli```

# Update the motes locations
Go to the ``locations/`` directory and run:
```
python update_locations.py
```
It will generate a JSON file like (locations.json) with the following format:
```json
[
  {
    "location": "paris",
    "nodes": [
      {
        "network_address": "m3-1.paris.iotlab.info",
        "x": 111111,
        "y": 222222,
        "z": 333333
      }
    ]
  },
  {
    "location": "grenoble",
    "nodes": [
      {
        "network_address": "m3-1.grenoble.iotlab.info",
        "x": 111111,
        "y": 222222,
        "z": 333333
      }
    ]
  }
]
```