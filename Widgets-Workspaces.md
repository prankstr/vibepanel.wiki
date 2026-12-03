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
| `show_windows` | bool | `false` | Show app icons for the windows on each workspace |
| `max_windows` | integer | `3` | Maximum icons per workspace (0 = unlimited). The rest show as "+N" |
| `group_by_app` | bool | `false` | Windows of the same app share one icon. Clicking it cycles through them |
| `icon_size` | integer | | Window icon size in pixels. Default: fits the label |
| `background_color` | string | | Custom background color (hex) |

Label types:

- `icons` - Symbols: `◆` (active), `●` (occupied), `○` (empty)
- `name` - Workspace names.
- `index` - Numeric position (1, 2, 3…). Falls back to name if unavailable
- `none` - Minimal dots

## Window Icons

With `show_windows = true` each workspace shows the app icons of its windows. Clicking an icon focuses that window, clicking anywhere else switches workspace.

```toml
[widgets.workspaces]
label_type = "index"
show_windows = true
max_windows = 3
group_by_app = true
```

Window icons always show a label, so `none` and `icons` fall back to `index`. Needs Hyprland, Niri, Sway or MangoWC, on other compositors the option is ignored. For window icons without workspaces, use the [Taskbar](Widgets-Taskbar).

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
| `.workspace-indicator-windows` | Indicator when `show_windows` is enabled |
| `.workspace-indicator-windows.has-windows` | Indicator with at least one window icon |
| `.workspace-label` | Workspace label inside an indicator with window icons |
| `.workspace-windows` | Container for the window icons |
| `.workspace-window` | Individual window icon button |
| `.workspace-window-icon` | Window app icon |
| `.workspace-window-count` | Window count on a grouped icon (`group_by_app`) |
| `.workspace-windows-overflow` | "+N" label for windows past `max_windows` |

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
