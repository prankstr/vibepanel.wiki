# Battery

Battery status indicator with power profile popover.

The widget automatically hides when no battery device is detected.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_percentage` | bool | `true` | Show "85%" text |
| `show_icon` | bool | `true` | Show battery icon |
| `alerts` | bool | `true` | Show low/critical battery desktop notifications while the widget is active |
| `low_threshold` | integer | `20` | Battery percentage that triggers the low alert and the `.battery-low` style |
| `critical_threshold` | integer | `5` | Battery percentage that triggers the critical alert |
| `background_color` | string | | Custom background color (hex) |

> [!NOTE]
> Battery alerts are tied to the battery widget. If the widget is removed from placement or disabled, alerts are disabled too

```toml
[widgets.battery]
alerts = true
low_threshold = 20
critical_threshold = 5
```

`low_threshold` must be between 1 and 100. `critical_threshold` must be between 1 and `low_threshold`.

## Styling

### Bar Widget

| Class | Description |
|-------|-------------|
| `.battery` | Widget container |
| `.battery-icon` | Battery icon |
| `.battery-percentage` | Percentage label |
| `.battery-charging` | Added when charging |
| `.battery-low` | Added when battery is at or below `low_threshold` and not charging |

### Popover

| Class | Description |
|-------|-------------|
| `.battery-popover` | Popover container |
| `.battery-popover-percent` | Percentage display |
| `.battery-popover-state` | Charging state label |
| `.battery-popover-time` | Time remaining label |
| `.battery-popover-power` | Power draw label |
| `.battery-popover-profile-button` | Power profile button |
