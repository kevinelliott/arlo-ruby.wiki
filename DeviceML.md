# DeviceML - Device Markup Language

Information architecture for defining devices, generically.

## Examples

### Netgear Arlo Pro Camera
```json
{
  "company": {
    "name": "Netgear, Inc",
    "short_name": "Netgear",
    "country": "United States"
  },
  "brand": "Arlo",
  "family": "Arlo Pro",
  "model": "VMC4030",
  "model_name": "Arlo Pro Camera",
  "part_number": "",
  "capabilities": {

  },
  "power": {
    "consumption": {
      "sources": [
        {
          "type": "battery",
          "inputs": [
            {
              "voltage": "5v",
              "amperage": "1.8a"
            },
            {
              "voltage": "9v",
              "amperage": "1.1a"
            }
          ]
        }
      ]
    }
  }
}
```

### Netgear Arlo Pro Camera Battery
```json
{
  "company": {
    "name": "Netgear, Inc",
    "short_name": "Netgear",
    "country": "United States"
  },
  "brand": "Arlo",
  "family": "Arlo Pro",
  "model": "A-1",
  "model_name": "Arlo Pro Camera Battery",
  "part_number": "308-10029-01",
  "capabilities": {
  },
  "power": {
    "charging": {
      "sources": [
        {
          "type": "battery",
          "inputs": [
            {
              "voltage": "5v",
              "amperage": "1.8a"
            },
            {
              "voltage": "9v",
              "amperage": "1.1a"
            }
          ]
        }
      ]
    }
  }
}
```