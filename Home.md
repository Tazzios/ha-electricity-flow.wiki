# Electricity Flow

Electricity Flow is a Home Assistant integration that calculates how energy flows
between **solar**, **battery**, **grid** and **home**. Every minute it determines
how much energy went from each source to each destination (added up per quarter), for example how much solar
energy was used in the house, or how much of the battery charge came from the grid.

Installation and configuration are described in the
[README](https://github.com/Tazzios/ha-electricity-flow#readme).

## Why

The main use case is calculating what solar panels and a home battery actually save
or earn. Each flow can get its own price, set on the device the energy comes from
(grid, solar set or battery), for example:

| Flow | Price that makes sense |
|---|---|
| Solar → home | Grid import price (energy you did not have to buy) |
| Solar → battery | Grid export price (feed-in you gave up to store it) |
| Solar → grid | Grid export price (feed-in revenue) |
| Battery → home | Grid import price (energy you did not have to buy) |
| Battery → grid | Grid export price (feed-in revenue) |
| Grid → battery | Grid import price (what charging from the grid cost) |
| Grid → home | Grid import price |

## Pages

- [[How the flows are calculated]]
- [[Devices and modes]]
- [[Sensors]]
- [[Cost calculation]]
