# Welcome Card

Simple, animation-free welcome header for a Home Assistant dashboard: clock,
time-of-day greeting, today's weather, and an optional row of entity chips.

![Welcome card with clock, weather and sun arc, with demo data](screenshot.png)

## Installation

Add this repository to HACS as a custom **Dashboard** repository and install it.

```yaml
type: custom:welcome-card
weather: weather.forecast_home
entities:
  - sensor.phone_battery_level
  - entity: person.alex
    name: Alex
    icon: mdi:account
```

No canvas, no particle animation — just a static time-of-day gradient
background, a large digital clock, the weather, and a simple sun arc showing
today's sunrise/sunset and the sun's current position (from `sun`, default
`sun.sun`). `name` is optional; without it the greeting uses `hass.user.name`,
so each logged-in person sees their own name. `entities` renders as tappable
chips below the weather row (opens the entity's more-info dialog).

## License

MIT
