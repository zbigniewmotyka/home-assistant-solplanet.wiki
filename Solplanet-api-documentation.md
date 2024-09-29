# Getting device information
## Inverter information
Request:
```
GET http://IP:8484/getdev.cgi?device=2
```

Response:
```
{
  "inv": [
    {
      "isn": "AABBCCDDEEFFGGHH", // Device serial number
      "add": 3, // Modbus address
      "safety": 83, // TBD
      "rate": 10000, // TBD
      "msw": "11111", // Master software version
      "ssw": "V000-11111-22", // Slave software version
      "tsw": "N/A", // Security software version
      "pac": 1000, // AC power [W]
      "etd": 10, // Energy today (divide by 10 to get in kWh)
      "eto": 100000, // Energy total (divide by 10 get in kWh)
      "err": 0, // Error code
      "cmv": "V0.0.0", // TBD
      "mty": 13, // TBD
      "model": "ASW10KH-T1" // Inverter model
    }
  ],
  "num": 1 // Number of inverters
}
```