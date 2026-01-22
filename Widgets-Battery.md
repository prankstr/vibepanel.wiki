# Battery

Battery status indicator with power profile popover.

The widget automatically hides when no battery device is detected.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_percentage` | bool | `true` | Show "85%" text |
| `show_icon` | bool | `true` | Show battery icon |
| `background_color` | string | | Custom background color (hex) |

## Styling

| Class | Description |
|-------|-------------|
| `.battery` | Widget container |
| `.battery-icon` | Battery icon |
| `.battery-percentage` | Percentage label |
| `.battery-charging` | Added when charging |
| `.battery-low` | Added when battery ≤20% |
