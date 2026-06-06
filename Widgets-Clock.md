# Clock

Date and time display with calendar popover.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `format` | string | `"%a %d %H:%M"` | strftime format |
| `format_vertical` | string | | Optional strftime format used only for left/right side bars |
| `show_week_numbers` | bool | `false` | Show week numbers in calendar |
| `show_weather` | bool | `false` | Embed weather content in the calendar popover |
| `background_color` | string | | Custom background color (hex) |

Format examples: `"%H:%M"` → `14:30`, `"%I:%M %p"` → `02:30 PM`. See [strftime.org](https://strftime.org).

For side bars, `format_vertical` defaults to a compact two-line clock format when omitted.

Weather in the calendar popover uses the shared `[weather]` settings:

```toml
[widgets.clock]
show_weather = true
```

## Styling

### Bar Widget

| Class | Description |
|-------|-------------|
| `.clock` | Widget container |
| `.clock-label` | Time label |

### Popover

| Class | Description |
|-------|-------------|
| `.clock-popover` | Calendar popover container |
| `.show-today` | Added when viewing the current month (highlights today) |
| `.week-number-header` | Week number column header label |
