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
  "consumption": {
    "power": {
      "battery": {
        "input": [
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
    }
  }
}
```