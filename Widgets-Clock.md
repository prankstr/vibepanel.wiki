# Clock

Date and time display with calendar popover.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `format` | string | `"%a %d %H:%M"` | strftime format |
| `format_vertical` | string | | Optional strftime format used only for left/right side bars |
| `show_week_numbers` | bool | `true` | Show week numbers in calendar |
| `show_weather` | bool | `false` | Embed weather content in the calendar popover |
| `calendar_events` | bool | `true` | Show events from an automatically discovered DankCalendar instance |
| `background_color` | string | | Custom background color (hex) |

Format examples: `"%H:%M"` → `14:30`, `"%I:%M %p"` → `02:30 PM`. See [strftime.org](https://strftime.org).

For side bars, `format_vertical` defaults to a compact two-line clock format when omitted.

Weather in the calendar popover uses the shared `[weather]` settings:

```toml
[widgets.clock]
show_weather = true
```

When clock and weather are in the same widget group, they merge into one calendar/weather button. Explicitly set `show_weather = false` to keep them separate.

## DankCalendar Events

VibePanel integrates with [DankCalendar](https://github.com/AvengeMedia/dankcalendar) to show events in the popover. Dates with events get colored dots and selecting a date shows its events next to the calendar. Currently read-only.

The connection happens automatically, disable with:

```toml
[widgets.clock]
calendar_events = false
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
| `.calendar-events-layout` | Calendar and event card layout |
| `.calendar-events-enabled` | Added to the calendar when events are enabled  |
| `.calendar-events-card` | Selected-day event card |
| `.calendar-events-list` | Event list |
| `.calendar-events-state` | Empty or unavailable state |
| `.calendar-event-row` | Event row |
| `.calendar-event-marker` | Event color marker |
| `.calendar-event-title` | Event title |
| `.calendar-event-detail` | Event time, calendar, or location detail |
