CPU usage monitor.

Shares the system popover with [Memory](Widgets-Memory), [GPU](Widgets-GPU), and [Network Speed](Widgets-Network-Speed). When placed next to these widgets in a group, they automatically merge into a single button.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show icon |
| `show_percentage` | bool | `true` | Show percentage |
| `background_color` | string | | Custom background color (hex) |

## Styling

| Class | Description |
|-------|-------------|
| `.cpu` | Widget container |
| `.cpu-icon` | CPU icon |
| `.cpu-label` | Percentage label |
| `.cpu-high` | Added when usage ≥80% |
