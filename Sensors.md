# Sensors

The sensors belong to the devices of the integration: **House** (created
automatically), the **grid**, every **solar set**, every **battery**, every
**device** and every **heat pump** in the house. Below, "consumer" means a device or
heat pump. The entity id
contains the name of the device, for example `sensor.ef_zon_balkon_price_solar_grid_day`
for the solar set "Zon balkon". The House sensors have no device name in their id.
Removing a device also removes its sensors.

## Cost sensors

Only for flows with a price (see [[Cost calculation]]). Device class `monetary`,
state class `total`, currency of Home Assistant.

| Entity id | Meaning |
|---|---|
| `sensor.ef_[<device>_]price_<flow>_day` | Cost of a flow today, `last_reset` = local midnight |
| `sensor.ef_[<device>_]price_<flow>_month` | Cost of a flow this month, `last_reset` = first day of the month |
| `sensor.ef_price_<device>_day` | Total of the device today, named "Day € – <device>" |
| `sensor.ef_price_<device>_month` | Total of the device this month, named "Month € – <device>" |

Which sensors each device gets:

| Device | Flows (`<flow>`) | Total |
|---|---|---|
| House | `house`: solar + grid + battery to home; `rest`: the part of the house no consumer measures (only with consumers) | none |
| Grid | `grid_home`, `grid_battery` | delivered (grid to home and battery) minus fed back (solar and battery to grid, at their own price). Can go down. |
| Solar set | `solar_home`, `solar_grid`, `solar_battery` | everything it delivered |
| Battery | `battery_home`, `battery_grid` | delivered (to home and grid) minus the charging cost at the price of the source (solar set or grid). Can go down. |
| Consumer | none | what it used, at the prices of the solar sets, batteries and grid it came from |

A total is only made when at least one of its flows (for a battery: or the energy it
charges) has a price. The name starts with
the period and the currency sign of Home Assistant, for example
"Day € – Grid to home" (in Dutch "Dag € – Net naar huis"); a total has the name of its
device, for example "Day € – Zon balkon". A device whose name would give the id of a
House sensor (for example "Rest") gets `_2` in its ids. The
rest of the house is "Day € – Rest of house" ("Dag € – Overig huis").

## kWh per day and month

With **kWh sensors per day and month** switched on for a device:
`sensor.ef_kwh_<device>_<flow>_day` / `_month`. For a consumer
`sensor.ef_kwh_<device>_day` (what it used) and `sensor.ef_kwh_<device>_solar_day`
(also `battery` and `grid`). Modes have their own sensors, see [[Devices and modes]].

## Diagnostic sensors

Only when **Diagnostic sensors** is switched on (at setup or via **Configure**). They
show the energy (kWh) of every flow in the current quarter (the minutes so far added
up), to check the calculation.
Entity category `diagnostic`, no state class, so they are not kept in the long term
statistics.

| Entity id | Device |
|---|---|
| `sensor.ef_output_<flow>_kwh` | House: all flows, `house` (house consumption) and, with consumers, `rest` (rest of house) |
| `sensor.ef_<device>_output_<flow>_kwh` | The share of the flows of that device |

Per device: the grid has `grid_home` and `grid_battery`, a solar set its three solar
flows, a battery `battery_home`, `battery_grid`, `solar_battery` and `grid_battery`.

`<flow>` is one of `house`, `rest`, `solar_home`, `solar_battery`, `solar_grid`,
`grid_home`, `grid_battery`, `battery_home` or `battery_grid`.

The kWh sensors of a consumer are named after it:

| Entity id | Name |
|---|---|
| `sensor.ef_output_<consumer>_kwh` | kWh quarter – <consumer> (what it used) |
| `sensor.ef_output_solar_<consumer>_kwh` | kWh quarter – Solar to <consumer> |
| `sensor.ef_output_battery_<consumer>_kwh` | kWh quarter – Battery to <consumer> |
| `sensor.ef_output_grid_<consumer>_kwh` | kWh quarter – Grid to <consumer> |
