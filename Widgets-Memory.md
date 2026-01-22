# Memory

Memory usage monitor.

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
