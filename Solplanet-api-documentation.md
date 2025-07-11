# Modbus

Registry list: 
[MB001_ASW.GEN-Modbus-en_V2.1.4-5.pdf](https://github.com/user-attachments/files/21190909/MB001_ASW.GEN-Modbus-en_V2.1.4-5.pdf)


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
      "safety": 83,
      "rate": 10000,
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
  "flg": 0,
  "tim": "20240929140144", // Current timestamp
  "tmp": 240, // Inverter temperature (divide by 10 to get in Celsius degree)
  "fac": 5002, // AC Frequency (divide by 100 to get in Hz)
  "pac": 0, // AC Power [W]
  "sac": 53, // AC Apparent Power [VA]
  "qac": 57, // AC Reactive/Complex Power [var]
  "eto": 100000, // Energy total (divide by 10 to get in kWh)
  "etd": 10, // Energy today (divide by 10 to get in kWh)
  "hto": 6, // Total working hours [h]
  "pf": 100, // Power factor (divide by 100)
  "wan": 0,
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
  "str": []
}
```

## Battery information

Request:
```
GET http://IP:8484/getdev.cgi?device=4
```

Response:
```
{
  "isn": "AABBCCDDEEFFGGHH", // Inverter serial number
  "stu_r": 2,
  "type": 0,
  "mod_r": 0,
  "muf": 0,
  "mod": 0,
  "num": 0,
  "fir_r": 0,
  "charging": 1,
  "charge_max": 100,
  "discharge_max": 10,
  "battery": {
    "bid": 0,
    "devtype": "",
    "manufactoty": "",
    "partno": "",
    "model1sn": "",
    "model2sn": "",
    "model3sn": "",
    "model4sn": "",
    "model5sn": "",
    "model6sn": "",
    "model7sn": "",
    "model8sn": "",
    "modeltotal": 0,
    "monomertotoal": 0,
    "monomerinmodel": 0,
    "ratedvoltage": 0,
    "capacity": 0,
    "hardwarever": "V0.0",
    "softwarever": "V0.0"
  }
}
```

## Battery data

Request:

```
GET http://IP:8484/getdevdata.cgi?device=4&sn=AABBCCDDEEFFGGHH
```

Response:

```
{
  "flg": 1,
  "tim": "20240929140144", // Current timestamp
  "ppv": 0, // PV Power [W]
  "etdpv": 10, // PV Energy today (divide by 10 to get in kWh)
  "etopv": 100000, // PV Energy total (divide by 10 to get in kWh)
  "cst": 5, // Communication status (10 = normal, 11 = virtual battery, other codes mean failure)
  "bst": 1, // Battery status (1 = idle, 2 = charging, 3 = discharging, 4 = failure, other codes mean "battery not available")
  "eb1": 65535, // Battery error code (65535 mean no error)
  "wb1": 65535, // Battery warning code (65535 mean no warning)
  "vb": 0, // Battery voltage (divide by 100 to get in V)
  "cb": 0, // Battery current (divide by 10 to get in A)
  "pb": 0, // Battery power [W]
  "tb": 0, // Battery temperature (divide by 10 to get in Celsius)
  "soc": 0, // State of charge [%]
  "soh": 0, // State of health [%]
  "cli": 0, // Current limit for charging (divide by 10 to get in A)
  "clo": 0, // Current limit for discharging (divide by 10 to get in A)
  "ebi": 0, // Battery energy for charging (divide by 10 to get in kWh)
  "ebo": 0, // Battery energy for discharging (divide by 10 to get in kWh)
  "eaci": 0, // --- TO CONFIRM ---: AC energy for charging (divide by 10 to get in kWh)
  "eaco": 0, // --- TO CONFIRM ---: AC energy for discharging (divide by 10 to get in kWh)
  "vesp": 2408, // EPS/UPS voltage (divide by 10 to get in V)
  "cesp": 0, // EPS/UPS current (divide by 10 to get in A)
  "fesp": 0, // EPS/UPS Frequency (divide by 100 to get in Hz)
  "pesp": 0, // EPS/UPS Power [W]
  "rpesp": 0, // EPS/UPS Reactive power [VAR]
  "etdesp": 0, // --- TO CONFIRM ---: EPS/UPS Energy today (divide by 10 to get in kWh)
  "etoesp": 0, // --- TO CONFIRM ---: EPS/UPS Energy total (divide by 10 to get in kWh)
  "charge_ac_td": 0, // --- TO CONFIRM ---: AC energy today (divide by 10 to get in kWh)
  "charge_ac_to": 0 // --- TO CONFIRM ---: AC energy total (divide by 10 to get in kWh)
}
````