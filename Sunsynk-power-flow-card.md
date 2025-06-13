# Sunsynk Power Flow Card Configuration

![obraz](https://github.com/user-attachments/assets/b603323d-207f-4859-b3e6-21ab2cf5242c)

## Prerequisites

Before configuring the card, ensure you have:
- [Sunsynk Power Flow Card](https://github.com/slipx06/sunsynk-power-flow-card) installed via HACS
- Working Solplanet integration in Home Assistant

## Installing the Card

1. Open HACS in Home Assistant
2. Go to **Frontend**
3. Search for **"Sunsynk Power Flow Card"**
4. Install the card
5. Restart Home Assistant

## Configuration

### Step 1: Prepare Configuration

Copy the configuration template below and customize it for your device.

### Step 2: Replace Serial Number

**IMPORTANT:** To make the card work properly, you must replace `sn1234567890` with the actual serial number of your Solplanet device.

You can find your serial number in Home Assistant entities (check the name of any entity from the integration)

Use find and replace to change all instances of `sn1234567890` to your actual device serial number. For example, if your serial number is `ABC123XYZ456`, replace:
- `solplanet_battery_sn1234567890_` → `solplanet_battery_ABC123XYZ456_`
- `solplanet_sn1234567890_` → `solplanet_ABC123XYZ456_`
- `solplanet_meter_sn1234567890_` → `solplanet_meter_ABC123XYZ456_`

### Step 3: Add Card to Dashboard

1. Go to your Home Assistant dashboard
2. Click **"Edit Dashboard"**
3. Click **"Add Card"**
4. Select **"Manual"**
5. Paste your customized YAML configuration
6. Click **"Save"**

## Configuration Template

```yaml
type: custom:sunsynk-power-flow-card
cardstyle: full
inverter:
  three_phase: true
  auto_scale: true
battery:
  shutdown_soc: number.solplanet_battery_sn1234567890_soc_min
  show_daily: true
solar:
  show_daily: true
  mppts: 2
  auto_scale: true
grid:
  show_daily_buy: true
  show_daily_sell: true
  show_nonessential: true
  auto_scale: true
entities:
  day_pv_energy_108: sensor.solplanet_battery_sn1234567890_pv_energy_today
  pv1_power_186: sensor.solplanet_sn1234567890_mppt_1_power
  pv2_power_187: sensor.solplanet_sn1234567890_mppt_2_power
  pv_total: sensor.solplanet_battery_sn1234567890_pv_power
  pv1_voltage_109: sensor.solplanet_sn1234567890_mppt_1_voltage
  pv1_current_110: sensor.solplanet_sn1234567890_mppt_1_current
  pv2_voltage_111: sensor.solplanet_sn1234567890_mppt_2_voltage
  pv2_current_112: sensor.solplanet_sn1234567890_mppt_2_current
  total_pv_generation: sensor.solplanet_battery_sn1234567890_pv_energy_total
  day_battery_discharge_71: sensor.solplanet_battery_sn1234567890_battery_energy_for_discharging
  day_battery_charge_70: sensor.solplanet_battery_sn1234567890_battery_energy_for_charging
  battery_power_190: sensor.solplanet_battery_sn1234567890_battery_power
  battery_current_191: sensor.solplanet_battery_sn1234567890_battery_current
  battery_temp_182: sensor.solplanet_battery_sn1234567890_battery_temperature
  battery_voltage_183: sensor.solplanet_battery_sn1234567890_battery_voltage
  battery_soc_184: sensor.solplanet_battery_sn1234567890_battery_state_of_charge
  battery_soh: sensor.solplanet_battery_sn1234567890_battery_state_of_health
  inverter_voltage_154: sensor.solplanet_sn1234567890_ac_phase_1_voltage
  inverter_voltage_L2: sensor.solplanet_sn1234567890_ac_phase_2_voltage
  inverter_voltage_L3: sensor.solplanet_sn1234567890_ac_phase_3_voltage
  inverter_current_164: sensor.solplanet_sn1234567890_ac_phase_1_current
  inverter_current_L2: sensor.solplanet_sn1234567890_ac_phase_2_current
  inverter_current_L3: sensor.solplanet_sn1234567890_ac_phase_3_current
  inverter_power_175: sensor.solplanet_sn1234567890_power
  grid_power_169: sensor.solplanet_meter_sn1234567890_grid_power
  radiator_temp_91: sensor.solplanet_sn1234567890_temperature
  day_grid_import_76: sensor.solplanet_meter_sn1234567890_grid_energy_in_today
  day_grid_export_77: sensor.solplanet_meter_sn1234567890_grid_energy_out_today
  grid_ct_power_total: sensor.solplanet_meter_sn1234567890_grid_power
```

## Features

The configured card displays:
- Real-time power flow between solar, battery, grid, and loads
- Daily energy statistics
- Battery state of charge and health
- Individual MPPT tracker data (2 trackers)
- Three-phase AC measurements
- Grid import/export data
- Temperature monitoring

## Troubleshooting

### Card Not Displaying Data
- Verify that all entity names match your actual Home Assistant entities
- Check that the serial number has been correctly replaced in all entity names
- Ensure the Solplanet integration is working and entities are available

### Missing Entities
Some entities may not be available depending on your specific Solplanet device model. You can:
- Remove unavailable entities from the configuration
- Check the Solplanet integration for available entities in your setup

### Entity Name Verification
To verify correct entity names:
1. Go to **Developer Tools** → **States** in Home Assistant
2. Search for `solplanet` to see all available entities
3. Use the exact entity names in your configuration
