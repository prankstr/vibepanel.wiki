# Workspaces

Workspace indicators with click-to-switch support.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `label_type` | string | `"none"` | `"icons"`, `"numbers"`, or `"none"` |
| `separator` | string | `""` | Separator between indicators |
| `background_color` | string | | Custom background color (hex) |

Label types:

- `icons` - Symbols: `●` (active), `○` (occupied), `◆` (urgent)
- `numbers` - Workspace names/numbers
- `none` - Minimal dots (CSS-styled)

## Styling

| Class | Description |
|-------|-------------|
| `.workspaces` | Widget container |
| `.workspaces-indicator` | Individual workspace dot/button |
| `.workspaces-indicator.active` | Currently focused workspace |
| `.workspaces-indicator.occupied` | Has windows |
| `.workspaces-indicator.urgent` | Needs attention |
| `.workspaces-separator` | Separator element |

Example - pill-shaped indicators:

```css
.workspaces-indicator {
  border-radius: 4px;
  min-width: 16px;
}
.workspaces-indicator.active {
  min-width: 24px;
}
```
