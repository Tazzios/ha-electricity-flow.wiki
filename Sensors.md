# Sensors

## Energy flows

State class `total`, `last_reset` = start of the current quarter.

| Entity id | Meaning |
|---|---|
| `sensor.ef_output_house_kwh` | House consumption |
| `sensor.ef_output_solar_home_kwh` | Solar → home |
| `sensor.ef_output_solar_battery_kwh` | Solar → battery |
| `sensor.ef_output_solar_grid_kwh` | Solar → grid |
| `sensor.ef_output_grid_home_kwh` | Grid → home |
| `sensor.ef_output_grid_battery_kwh` | Grid → battery |
| `sensor.ef_output_battery_home_kwh` | Battery → home |
| `sensor.ef_output_battery_grid_kwh` | Battery → grid |

## Diagnostic sensors

The measured energy in the current quarter:

| Entity id | Meaning |
|---|---|
| `sensor.ef_input_solar_kwh_quarter` | Solar production |
| `sensor.ef_input_battery_charge_kwh_quarter` | Battery charge |
| `sensor.ef_input_battery_discharge_kwh_quarter` | Battery discharge |
| `sensor.ef_input_grid_import_kwh_quarter` | Grid import |
| `sensor.ef_input_grid_export_kwh_quarter` | Grid export |
| `sensor.ef_grid_kwh_quarter` | Grid import − export |

## Cost sensors

Only for flows with a price (see [[Cost calculation]]). Device class `monetary`,
state class `total`, currency of Home Assistant.

| Entity id | Meaning |
|---|---|
| `sensor.ef_price_<flow>_day` | Cost today, `last_reset` = local midnight |
| `sensor.ef_price_<flow>_month` | Cost this month, `last_reset` = first day of the month |

`<flow>` is `house`, `solar_home`, `solar_battery`, `solar_grid`, `grid_home`,
`grid_battery`, `battery_home` or `battery_grid`.

The name starts with the sign of the Home Assistant currency, for example
"€ day – Grid to home". Before 0.6.0 the entity ids were `sensor.ef_cost_*`; they are
renamed automatically (history and statistics move along), unless you changed the
entity id yourself.
