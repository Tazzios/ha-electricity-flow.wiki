# Devices and modes

Next to the grid, solar sets and batteries you can add things in the house that have
their own energy meter:

- **Device** (called "consumer" in older versions), for example a car charger, boiler
  or dishwasher.
- **Heat pump or airco**, which finds its modes by itself.

The energy meter is required. Each gets its share of the house consumption (see
[[How the flows are calculated]]). Modes divide that share further, so you can see what
each mode used and cost. The modes together are always the total of the device.

## Device

The first page has the name, energy meter, maximum spread and **kWh sensors per day and
month**. The second page is optional:

| Filled in | Result |
|---|---|
| Nothing | Only the totals of the device |
| Stand-by power only | Totals, plus the modes *stand-by* and *other* |
| Mode sensor (stand-by power optional) | Totals, plus one mode per state of the sensor, *other* and, when it applies, *stand-by* |

**Mode sensor**: an entity whose state is the mode (sensor, select, input select, binary
sensor, input boolean or climate).

- Every state is its own mode, named after the state. Capitals and surrounding spaces do
  not matter. There is nothing to map and no maximum, so do not choose an entity with
  numbers or free text. To rename or combine states, make a template sensor.
- The states `other`/`overig` count as *other*, `standby`/`stand-by` as *stand-by*.
- For a climate entity the `hvac_action` counts (unless it is `idle`), otherwise the
  hvac mode.
- The sensors of a mode are made the first time the state is seen and stay after a restart.
- While the entity is unavailable the last mode counts for 5 minutes, then *other*.

**Stand-by power** (W, 0 = off): a minute with an average power below it is stand-by,
whatever the mode sensor says.

## Removing modes

The integration cannot know that a state will never come back, so the sensors of an old
mode stay (they just stop counting). To remove them, change the device and keep the same
mode sensor: a third page, **Remove modes**, lists the modes seen so far. A removed mode
that comes back is made again. Home Assistant itself does not let you delete a sensor
that the integration still provides.

Emptying the mode sensor, or choosing another one, **removes the sensors of the old modes
immediately** on save, without confirmation. The totals of the device stay.

## Heat pump or airco

Fixed modes: *cooling*, *heating*, *other* and *stand-by*. The second page has:

- **Climate devices** (optional, for example every indoor unit): cooling wins over
  heating, heating over other; stand-by only when all are off.
- **Mode sensor** (optional): a sensor or select with the mode (cool, heat, off,
  Koelen, Verwarmen, Standby). When set it wins over the climate devices.
- **Stand-by power** (optional).

## Sensors of the modes

`<mode>` is the state in entity id form (`Eco 50` gives `eco_50`), or `cooling`,
`heating`, `other`, `standby`.

| Entity id | Meaning | When |
|---|---|---|
| `sensor.ef_<device>_mode` | The current mode | Heat pump, or device with a mode sensor |
| `sensor.ef_price_<device>_<mode>_day` / `_month` | Cost of the mode | When the house has costs |
| `sensor.ef_kwh_<device>_<mode>_day` / `_month` | kWh of the mode | kWh sensors per day and month |
| `sensor.ef_output_<device>_<mode>_kwh` | kWh of the mode this quarter | Diagnostic sensors |

A state with a name that would clash with another sensor of the device (for example
`solar`, `grid` or `total`) gets `_2`. The total `sensor.ef_price_<device>_day` does
not change when you add modes. The mode sensors start at 0.
