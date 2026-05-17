# Energy Flow Card (No Car)

A custom [Home Assistant](https://www.home-assistant.io/) Lovelace card that shows an energy flow diagram where **Home consumption is calculated by subtracting EV charging from total consumption**:

```
Home = grid_import + solar + battery_discharge − grid_export − battery_charge − car
```

The card responds to the `energy-date-selection` card so it automatically updates when you change the date range in your Energy dashboard.

![Energy Flow Card No Car](https://raw.githubusercontent.com/StanAnsems/energy-flow-card-no-car/main/screenshot.png)

## Features

- Five nodes: Solar, Grid, Battery, Home, Car
- Syncs with `energy-date-selection` for historical period navigation
- Proportional source arcs on the Home circle (solar / grid / battery contributions)
- Configurable toggles for battery-specific setups
- Switches from kWh to MWh automatically above 1000 kWh
- Uses HA energy CSS variables for colors

## Requirements

- Home Assistant
- A solar panel sensor (cumulative energy, kWh or Wh)
- A smart grid meter (import + export sensors)
- A home battery (charge + discharge sensors)
- An EV charger (session energy sensor)

## Installation

### Manual

1. Download `energy-flow-no-car-card.js` and copy it to `/config/www/energy-flow-no-car-card.js`
2. Add it as a resource in Home Assistant:
   - Go to **Settings → Dashboards → Resources**
   - Click **Add resource**
   - URL: `/local/energy-flow-no-car-card.js`
   - Type: **JavaScript module**
3. Reload your browser (hard refresh: Ctrl+Shift+R)

### HACS

Not yet available via HACS. Use manual installation for now.

## Usage

Add the card to any dashboard view. It works best alongside an `energy-date-selection` card so you can navigate between periods.

```yaml
type: energy-date-selection

type: custom:energy-flow-no-car-card
title: Energy flow (excl. car)
battery_for_home: true
battery_no_grid_return: true
entities:
  grid:
    entity:
      production: sensor.electricity_meter_energieproductie_sum
      consumption: sensor.electricity_meter_energieverbruik_sum
  solar:
    entity: sensor.envoy_122317102934_lifetime_energy_production
  battery:
    entity:
      production: sensor.batterij_laden_energy
      consumption: sensor.battery_ontladen_energy
  car:
    entity: sensor.wallbox_portal_added_energy
    name: Auto (Kona)
```

## Configuration

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `title` | string | `Energiestroom` | Card title |
| `battery_for_home` | boolean | `false` | When `true`, battery discharge is attributed entirely to home in the arc calculation (`batteryDischarge / home`). Recommended when your battery never charges the car. |
| `battery_no_grid_return` | boolean | `false` | When `true`, hides the battery → grid line. Use this for "0 op de meter" setups where the battery is configured never to export to the grid. Also shows a solar → battery line to indicate solar is the sole charging source. |

### `entities`

| Key | Required | Description |
|-----|----------|-------------|
| `entities.grid.entity.consumption` | Yes | Cumulative grid import sensor (kWh) |
| `entities.grid.entity.production` | Yes | Cumulative grid export / feed-in sensor (kWh) |
| `entities.solar.entity` | Yes | Cumulative solar production sensor (kWh or Wh — auto-detected) |
| `entities.battery.entity.production` | Yes | Cumulative battery charge energy sensor (kWh) |
| `entities.battery.entity.consumption` | Yes | Cumulative battery discharge energy sensor (kWh) |
| `entities.car.entity` | Yes | Cumulative EV session energy sensor (kWh) |
| `entities.car.name` | No | Label shown below the car circle |

## How it works

The card subscribes to the same energy collection that HA's built-in energy cards use (stored on `hass.connection`). When the date range changes via `energy-date-selection`, the card fetches statistics for all configured sensors using the `recorder/statistics_during_period` WebSocket API and sums the daily `change` values across the selected period.

The Home value is:

```
Home = grid_import + solar + battery_discharge − grid_export − battery_charge − car
```

The proportional arcs on the Home circle show how much of home's consumption came from each source.

## Tested with

- Home Assistant 2026.5.x
- Enphase Envoy (solar)
- Zendure SolarFlow 2400 AC (battery)
- Wallbox Pulsar Plus (EV charger)
- DSMR / P1 smart meter (grid)

## License

MIT
