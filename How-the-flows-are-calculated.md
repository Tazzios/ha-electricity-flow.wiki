# How the flows are calculated

## Input

The integration reads cumulative energy sensors (kWh) and keeps track of how much
energy each of them measured in every **minute** of the current quarter of an hour:

- solar production (the meters of all solar sets added up)
- battery charge and battery discharge (of all batteries added up)
- grid import and grid export

The flows are calculated **per minute** and added up per quarter. Grid import and
export are only netted within one minute: if you boil water on grid power for 5
minutes and then send solar power to the grid for 5 minutes, you see both grid → home
and solar → grid, just like your meter and your energy supplier count them. (Up to
version 0.10 this was netted per quarter.)

The flows are recalculated on every change of a source sensor. Sensors in Wh or MWh
are converted to kWh.

- **Meters that update at different rates**: the energy of a reading is spread evenly
  over the time since the previous reading of that meter, but over **at most 5
  minutes**. An inverter that reports every 3 minutes therefore lines up with a P1
  meter that reports every second. Home Assistant only writes a new value when it
  changes, so after a long standstill (solar at night) the first new reading only
  counts for the last 5 minutes. A reading that arrives just after the start of a
  quarter is counted in the first minutes of the new quarter.

- **Meter resets**: a reset (for example a daily solar counter at midnight) is detected
  when the value drops below half of the previous value. Smaller drops are ignored as
  noise.
- **Restarts**: after a restart within the same quarter the counters continue where
  they were. Energy measured while Home Assistant was down in another quarter is not
  assigned.

> The result is still not 100% exact. Within one minute the integration cannot see,
> for example, that the battery was charged from solar first and later discharged to
> the house. Meters that update less often than every 5 minutes are spread over 5
> minutes only. Costs are still booked per quarter, which matches the 15 minute
> intervals of dynamic energy prices.

## House consumption

House consumption is not measured directly but derived from the other values:

```
house = solar + battery discharge + grid import − battery charge − grid export
```

(never below 0)

## Distribution priority

The meters only tell how much energy came in and went out, not where it went. The
integration therefore assumes a fixed priority.

### 1. Solar

1. **Solar → home**: solar energy covers household consumption first.
2. **Solar → battery**: the remaining solar surplus charges the battery.
3. **Solar → grid**: whatever is left after charging the battery is exported.

### 2. Battery

1. **Battery → grid**: battery discharge that matches the grid export.
2. **Battery → home**: the remaining discharge goes to the house, up to the house
   consumption that solar did not cover.

### 3. Grid

1. **Grid → battery**: battery charging that solar did not cover.
2. **Grid → home**: household consumption not covered by solar or battery.


## More than one solar set or battery

The calculation above is done for the installation as a whole. The result is then
divided over the devices per minute:

- the solar flows by each solar set's share of the solar production,
- battery → home and battery → grid by each battery's share of the discharge,
- solar → battery and grid → battery by each battery's share of the charge,
- the grid flows all belong to the grid.

The totals therefore stay exactly the same. Within one minute the integration cannot
see that one battery charged while another discharged; that is only netted per minute.

## Consumers in the house

A consumer (a **Device** or **Heat pump** in the integration) has its own energy
meter, for example a car charger or a dishwasher. Its meter is not part of the calculation above: every minute
it gets its **share of the house consumption**, with the same mix of sources as the
house in that minute.

Example of one minute: the house uses 2.0 kWh, 1.5 from solar and 0.5 from the grid.
The car charger measured 1.0 kWh, half of the house, so it gets 0.75 solar → home and
0.25 grid → home. The **rest of house** gets the other half.

- The consumers and the rest of the house together are always exactly the house.
- Meters do not report at the same moment, so in one minute the consumers can measure
  more than the house used and less in the next. What does not fit in its own minute is
  moved to minutes of the same quarter that have room left. Only what the consumers
  measured more than the house over the whole quarter is left out, and the rest of the
  house is never negative. If a consumer
  measures more than 5% too much over a whole day, a repair issue tells you so.
- A consumer meter is spread like the other meters, over at most 5 minutes. For a
  meter that updates slowly, set **Maximum spread** on the consumer (1 to 60 minutes)
  to about the time between two updates. Up to 15 minutes works best: energy of a
  reading from before the current quarter is counted in its first minutes, and in a
  quarter where it does not fit in the house it is scaled down.
- There is no priority (for example "the car gets the solar first"): every consumer
  gets the same mix as the house.

A consumer can divide its energy over modes, see [[Devices and modes]].

## Try it in the template editor

You can play with the calculation in Home Assistant under
**Developer tools → Template**. Paste the code below and change the five values at
the top (kWh measured in one minute; the integration does this for every minute and
adds the results up per quarter).

```jinja
{% set solar_production = 0.500 | float(0) %}
{% set grid_import_measured = 0.000 | float(0) %}
{% set grid_export_measured = 0.000 | float(0) %}
{% set battery_charge = 0.00 | float(0) %}
{% set battery_discharge = 0.200 | float(0) %}

{# --- Net grid import/export per minute --- #}
{% set grid_net = grid_import_measured - grid_export_measured %}
{% set grid_import = max(grid_net, 0) %}
{% set grid_export = max(-grid_net, 0) %}

{# --- Derive house consumption --- #}
{% set house_consumption = max(
  solar_production + battery_discharge
  + grid_import - battery_charge - grid_export, 0
) %}

{# --- Solar to home first --- #}
{% set solar_to_home = min(solar_production, house_consumption) %}

{# --- Remaining solar energy --- #}
{% set solar_surplus = max(solar_production - solar_to_home, 0) %}

{# --- Solar to battery --- #}
{% set solar_to_battery = min(battery_charge, solar_surplus) %}

{# --- Solar to grid --- #}
{% set solar_to_grid = max(solar_surplus - solar_to_battery, 0) %}

{# --- Battery to grid --- #}
{% set battery_to_grid = min(battery_discharge, grid_export) %}

{# --- Battery to home --- #}
{% set battery_to_home = min(
  max(battery_discharge - battery_to_grid, 0),
  max(house_consumption - solar_to_home, 0)
) %}

{# --- Grid to battery --- #}
{% set grid_to_battery = max(battery_charge - solar_to_battery, 0) %}

{# --- Grid to home --- #}
{% set grid_to_home = max(
  house_consumption - solar_to_home - battery_to_home, 0
) %}

{# --- RESULTS --- #}
Grid net: {{ grid_net | round(3) }}
House: {{ house_consumption | round(3) }}
Solar → home: {{ solar_to_home | round(3) }}
Solar → battery: {{ solar_to_battery | round(3) }}
Solar → grid: {{ solar_to_grid | round(3) }}
Grid → home: {{ grid_to_home | round(3) }}
Grid → battery: {{ grid_to_battery | round(3) }}
Battery → home: {{ battery_to_home | round(3) }}
Battery → grid: {{ battery_to_grid | round(3) }}
```

## Examples

**Sunny afternoon**: solar 1.0 kWh, battery charge 0.3 kWh, grid export 0.2 kWh.

| | kWh |
|---|---|
| House | 1.0 − 0.3 − 0.2 = 0.5 |
| Solar → home | 0.5 |
| Solar → battery | 0.3 |
| Solar → grid | 0.2 |

**Evening**: battery discharge 0.4 kWh, grid import 0.1 kWh.

| | kWh |
|---|---|
| House | 0.4 + 0.1 = 0.5 |
| Battery → home | 0.4 |
| Grid → home | 0.1 |
