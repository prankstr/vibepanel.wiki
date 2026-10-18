# Workspaces

Workspace indicators with click-to-switch support. Scrolling over the widget switches to the next or previous workspace.

Needs compositor IPC, see [Compositors](Compositors).

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `label_type` | string | `"none"` | `"icons"`, `"name"`, `"index"`, or `"none"` |
| `separator` | string | `""` | Separator between indicators. Only shown on horizontal bars with animations off |
| `animate` | bool | | Animate indicators when switching, adding, or removing workspaces. Default: inherits `theme.animations` |
| `filter_by_output` | bool | `true` | Show only workspaces on this bar's output |
| `show_unoccupied` | bool | `false` | Show empty workspaces (no windows) |
| `background_color` | string | | Custom background color (hex) |

Label types:

- `icons` - Symbols: `◆` (active), `●` (occupied), `○` (empty)
- `name` - Workspace names.
- `index` - Numeric position (1, 2, 3…). Falls back to name if unavailable
- `none` - Minimal dots

## Styling

| Class | Description |
|-------|-------------|
| `.workspaces` | Widget container |
| `.workspace-indicator` | Individual workspace dot/button |
| `.workspace-indicator.active` | Currently focused workspace |
| `.workspace-indicator.occupied` | Has windows |
| `.workspace-indicator.urgent` | Needs attention |
| `.workspace-separator` | Separator element |
| `.workspace-indicator-minimal` | Minimal mode indicator (`label_type = "none"`) |
| `.workspace-indicator-long` | Indicator with label longer than 2 characters |

Indicator sizes come from `min-width` (`min-height` on vertical bars) and VibePanel animates between them, so don't add size transitions in CSS. The spacing between indicators is a margin on every indicator, rules using `.workspace-indicator:not(:last-child)` should target `.workspace-indicator` instead.

Example - pill-shaped indicators:

```css
.workspace-indicator {
  border-radius: 4px;
  min-width: 16px;
}
.workspace-indicator.active {
  min-width: 24px;
}
```
