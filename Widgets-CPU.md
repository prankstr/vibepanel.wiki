CPU usage monitor.

Shares the system popover with [Memory](Widgets-Memory), [Disk](Widgets-Disk), [GPU](Widgets-GPU), and [Network Speed](Widgets-Network-Speed). For CPU, it shows total usage along with an expandable menu with per-core usage. When placed next to these widgets in a group, they automatically merge into a single button.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show icon |
| `show_percentage` | bool | `true` | Show value label. Legacy name; it also gates temperature output |
| `format` | string | `"usage"` | `"usage"`, `"temperature"` / `"temp"`, or `"both"` |
| `stable_width` | bool | `true` | Reserve label width for common values to reduce visual jitter |
| `background_color` | string | | Custom background color (hex) |

Format examples: `"usage"` -> `76%`, `"temperature"` -> `72°C`, `"both"` -> `76% 72°C`.

In vertical bar mode, `"both"` is compacted to fit the side bar.

## Styling

| Class | Description |
|-------|-------------|
| `.cpu` | Widget container |
| `.cpu-icon` | CPU icon |
| `.cpu-label` | Percentage label |
| `.cpu-high` | Added when usage ≥80% |
