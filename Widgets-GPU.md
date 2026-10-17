GPU usage/temp monitor with AMD and NVIDIA support.

By default, the widget auto-detects one preferred GPU. Use `devices` to monitor all GPUs, one index or a list of indexes.

Shares the system popover with [CPU](Widgets-CPU), [Memory](Widgets-Memory), [Disk](Widgets-Disk), and [Network Speed](Widgets-Network-Speed). When placed next to these widgets in a group they automatically merge into a single button.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show GPU icon |
| `format` | string | `"usage"` | `"usage"`, `"temperature"` / `"temp"`, or `"both"` |
| `devices` | string, integer, or array | `"auto"` | `"auto"`, `"all"`, one zero-based index, or an ordered list of indices |
| `stable_width` | bool | `true` | Reserve label width for common values to reduce visual jitter |
| `background_color` | string | | Custom background color (hex) |

Format examples: `"usage"` -> `76%`, `"temperature"` -> `72°C`, `"both"` -> `76% 72°C`

## Styling

### Bar Widget

| Class | Description |
|-------|-------------|
| `.gpu` | Widget container |
| `.gpu-icon` | GPU icon |
| `.gpu-label` | Usage/temperature label |
| `.gpu-high` | Added when any selected GPU has usage ≥90% |
| `.gpu-suspended` | Added when all selected GPUs are runtime-suspended |

### System Popover

The widget opens the shared system popover and shows a usage history graph, VRAM, clock speed, power draw and temperature for every selected GPU.

| Class | Description |
|-------|-------------|
| `.system-gpu-card` | GPU card |
| `.system-gpu-title` | Title row (icon + GPU label + metrics) |

## NVIDIA Troubleshooting

VibePanel normally discovers NVML automatically. For nonstandard driver layouts, set `VIBEPANEL_NVML_PATH` to the full library path:

```sh
VIBEPANEL_NVML_PATH=/custom/path/libnvidia-ml.so.1 vibepanel
```
