Memory usage monitor.

Shares the system popover with [CPU](Widgets-CPU), [GPU](Widgets-GPU), and [Network Speed](Widgets-Network-Speed). When placed next to these widgets in a group, they automatically merge into a single button.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show icon |
| `format` | string | `"percentage"` | `"percentage"`, `"absolute"`, or `"both"` |
| `background_color` | string | | Custom background color (hex) |

Format examples: `percentage` → `76%`, `absolute` → `8.2G`, `both` → `8.2/16G`

## Styling

| Class | Description |
|-------|-------------|
| `.memory` | Widget container |
| `.memory-icon` | Memory icon |
| `.memory-label` | Usage label |
| `.memory-high` | Added when usage ≥80% |
