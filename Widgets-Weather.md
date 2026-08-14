# Weather

Current weather widget with a forecast popover. The widget uses the shared top-level `[weather]` data settings and `[widgets.weather]` for bar presentation.

## Data Settings

Configure location and units under `[weather]`:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `auto_locate` | bool | `false` | Resolve location automatically when no explicit location is configured |
| `location` | string | | City or place name to geocode |
| `latitude` | float | | Explicit latitude |
| `longitude` | float | | Explicit longitude |
| `units` | string | `"metric"` | `"metric"` or `"imperial"` |
| `wind_units` | string | | `"km/h"`, `"mph"`, or `"m/s"`. Default: `m/s` for metric, `mph` for imperial |
| `refresh_interval` | integer | `900` | Refresh interval in seconds. Minimum: `600` |

Use either `location`, or both `latitude` and `longitude`:

```toml
[weather]
location = "Berlin"
units = "metric"
refresh_interval = 900
```

```toml
[weather]
latitude = 52.5200
longitude = 13.4050
wind_units = "m/s"
```

## Widget Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show weather condition icon |
| `format` | string | `"{temperature}"` | Bar label format in horizontal mode |
| `background_color` | string | | Custom background color (hex) |

Format tokens: `{temperature}`, `{condition}`, `{feels_like}`, `{humidity}`, `{wind}`.

```toml
[widgets]
right = ["weather", "clock"]

[widgets.weather]
format = "{temperature} {condition}"
```

In vertical bar mode, the weather widget always renders compact temperature-only text to avoid wide labels.

## Clock Popover

Weather can also be embedded in the clock/calendar popover:

```toml
[widgets.clock]
show_weather = true
```

Clock and weather widgets in the same widget group merge into one calendar/weather button automatically. Explicitly set `show_weather = false` to keep them separate.

## Styling

### Bar Widget

| Class | Description |
|-------|-------------|
| `.weather` | Widget container |
| `.weather-icon` | Weather condition icon |
| `.weather-label` | Weather label |
| `.weather-error` | Added when the latest weather refresh has an error |
| `.weather-loading` | Added while refreshing |
| `.weather-stale` | Added when cached data may be stale |

### Popover

| Class | Description |
|-------|-------------|
| `.weather-popover-hero` | Current-weather hero card |
| `.weather-popover-hero-icon` | Hero condition icon |
| `.weather-popover-temp` | Hero temperature |
| `.weather-popover-condition` | Current condition label |
| `.weather-popover-detail` | Location / feels-like detail |
| `.weather-popover-metrics` | Current metrics grid |
| `.weather-popover-metric` | Single current metric |
| `.weather-popover-forecast` | Forecast strip |
| `.weather-popover-day` | Single forecast day card |
| `.weather-popover-banner` | Error/status banner |
| `.weather-popover-empty` | Empty/unavailable state |
