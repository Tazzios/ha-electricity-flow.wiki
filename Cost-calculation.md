# Cost calculation

## Setting prices

Every price is set on the device that is the **source** of the flow, with
**Add device** or the menu of the device on the integration page:

| Device | Prices |
|---|---|
| **Grid** | grid → home, grid → battery |
| **Solar set** | solar → home, solar → grid, solar → battery |
| **Battery** | battery → home, battery → grid |

The House device and the consumers have no prices: the cost of the house is the sum of
solar, grid and battery to home, and a consumer pays its share of those flows.
With more than one solar set or battery, each one has its own prices.

Per flow you can set **either** a price entity (for example a dynamic energy price
sensor) **or** a template that returns the price in currency per kWh, for example:

```jinja
{{ states('sensor.price') | float + 0.02 }}
```

A template is re-rendered whenever the entities it uses change.

Supported units of a price entity: `EUR/kWh`, `EUR/MWh`, `EUR/Wh` and cents
(`ct/kWh`). Only entities with such a unit can be
picked; for a price without a unit, use a template.

Leave a field empty for no cost sensors; existing ones are then removed. Prices of
version 0.9 and older are not carried over: set them again on the devices.
See [[Home]] for which price fits which flow.

## How it is calculated

- At the end of every quarter: cost = kWh of that quarter × **time weighted average
  price during the quarter**. Price updates that arrive a few seconds late or early at
  the quarter boundary therefore hardly matter.
- Time with an unavailable price is left out of the average. If the price was
  unavailable for the whole quarter, the last valid price is used (with a warning in
  the log). Without any valid price nothing is booked.
- The quarter 23:45-00:00 counts for the day (and month) it started in; after that the
  totals restart at 0.
- With more than one solar set or battery, each one's share of a flow is booked at its
  own price. House = the sum of these costs.
- A consumer pays for its share of every flow to home at the price of the solar set,
  battery or grid it came from; the rest of the house pays for the remainder. The
  consumers and the rest together cost exactly as much as the house.
- The charging of a battery is priced at the price of where the energy came from
  (solar set or grid). That cost only appears in the total of the battery.
- Negative prices give negative costs. For export flows (`solar_grid`,
  `battery_grid`) pick a feed-in price; the sensor then shows the revenue.
- The totals are restored after a restart. The running price average of the current
  quarter is stored too. A quarter that ends while Home Assistant is down is not booked.
- Attributes show the price entity (or template) and the kWh, price and cost of the
  last quarter.

The resulting sensors are listed on [[Sensors]].
