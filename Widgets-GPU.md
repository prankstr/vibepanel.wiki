GPU usage/temp monitor with AMD and NVIDIA support.

By default, the widget auto-detects and prefers discrete GPUs over integrated ones. Use `device` to select a specific GPU by index.

Shares the system popover with [CPU](Widgets-CPU), [Memory](Widgets-Memory), and [Network Speed](Widgets-Network-Speed). When placed next to these widgets in a group they automatically merge into a single button.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show GPU icon |
| `format` | string | `"usage"` | `"usage"`, `"temperature"` / `"temp"`, or `"both"` |
| `device` | integer | | Select GPU by index (default: auto-detect, prefers discrete) |
| `background_color` | string | | Custom background color (hex) |

Format examples: `"usage"` -> `76%`, `"temperature"` -> `72°C`, `"both"` -> `76% 72°C`

## Styling

### Bar Widget

| Class | Description |
|-------|-------------|
| `.gpu` | Widget container |
| `.gpu-icon` | GPU icon |
| `.gpu-label` | Usage/temperature label |
| `.gpu-high` | Added when GPU usage ≥90% |
| `.gpu-suspended` | Added when GPU is in power-saving suspend |

### System Popover

The GPU section in the shared system popover shows usage and VRAM progress bars, clock speed, power draw, and temperature.

| Class | Description |
|-------|-------------|
| `.system-gpu-card` | GPU card |
| `.system-gpu-title` | Title row (icon + GPU label + metrics) |
| `.system-gpu-metrics` | Secondary metrics label (clock, power, temperature) |
