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
      "cmv": "V0.0.0", // Protocol version
      "mty": 13, // Field describing inverter functionality. Map needed to understand.
      "model": "ASW10KH-T1" // Inverter model
    }
  ],
  "num": 1 // Number of inverters
}
```

## Inverter data

Request:

```
GET http://IP:8484/getdevdata.cgi?device=2&sn=AABBCCDDEEFFGGHH
```

Response:

```
{
  "flg": 0, // TBD
  "tim": "20240929140144", // Current timestamp
  "tmp": 240, // Inverter temperature (divide by 10 to get in Celsius degree)
  "fac": 5002, // AC Frequency (divide by 100 to get in Hz)
  "pac": 0, // AC Power
  "sac": 53, // AC Apparent Power
  "qac": 57, // AC Reactive/Complex Power
  "eto": 100000, // Energy total (divide by 10 to get in kWh)
  "etd": 10, // Energy today (divide by 10 to get in kWh)
  "hto": 6, // Total working hours
  "pf": 100, // Power factor (divide by 100)
  "wan": 0, // TBD
  "err": 0, // Error code
  "vac": [ // AC voltage for phases (divide by 10 to get in V)
    2301,
    2312,
    2303
  ],
  "iac": [ // AC current for phases (divide by 10 to get in A)
    0,
    0,
    0
  ],
  "vpv": [ // MPPT voltage (divide by 10 to get in V)
    534,
    587
  ],
  "ipv": [ // MPPT current (divide by 100 to get in A)
    0,
    0
  ],
  "str": [] // TBD
}
```