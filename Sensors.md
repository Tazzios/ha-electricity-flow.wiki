# Sensors

The sensors belong to the devices of the integration: **House** (created
automatically), the **grid**, every **solar set** and every **battery**. The entity id
contains the name of the device, for example `sensor.ef_zon_balkon_price_total_day`
for the solar set "Zon balkon". The House sensors have no device name in their id.
Removing a device also removes its sensors.

## Cost sensors

Only for flows with a price (see [[Cost calculation]]). Device class `monetary`,
state class `total`, currency of Home Assistant.

| Entity id | Meaning |
|---|---|
| `sensor.ef_[<device>_]price_<flow>_day` | Cost of a flow today, `last_reset` = local midnight |
| `sensor.ef_[<device>_]price_<flow>_month` | Cost of a flow this month, `last_reset` = first day of the month |
| `sensor.ef_<device>_price_total_day` | Total of the device today |
| `sensor.ef_<device>_price_total_month` | Total of the device this month |

Which sensors each device gets:

| Device | Flows (`<flow>`) | Total |
|---|---|---|
| House | `house`: solar + grid + battery to home | none |
| Grid | `grid_home`, `grid_battery` | delivered (grid to home and battery) minus fed back (solar and battery to grid, at their own price). Can go down. |
| Solar set | `solar_home`, `solar_grid`, `solar_battery` | everything it delivered |
| Battery | `battery_home`, `battery_grid` | delivered (to home and grid) minus the charging cost at the price of the source (solar set or grid). Can go down. |

A total is only made when at least one of its flows (for a battery: or the energy it
charges) has a price. The name starts with
the period and the currency sign of Home Assistant, for example
"Day € – Grid to home" or "Day € – Total" (in Dutch "Dag € – Net naar huis").

## Diagnostic sensors

Only when **Diagnostic sensors** is switched on (at setup or via **Configure**). They
show the energy (kWh) of every flow in the current quarter, to check the calculation.
Entity category `diagnostic`, no state class, so they are not kept in the long term
statistics.

| Entity id | Device |
|---|---|
| `sensor.ef_output_<flow>_kwh` | House: all flows and `house` (house consumption) |
| `sensor.ef_<device>_output_<flow>_kwh` | The share of the flows of that device |

Per device: the grid has `grid_home` and `grid_battery`, a solar set its three solar
flows, a battery `battery_home`, `battery_grid`, `solar_battery` and `grid_battery`.

`<flow>` is one of `house`, `solar_home`, `solar_battery`, `solar_grid`, `grid_home`,
`grid_battery`, `battery_home` or `battery_grid`.
