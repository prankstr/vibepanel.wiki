## Available Widgets

| Widget | Description |
|--------|-------------|
| [battery](Widgets-Battery) | Battery status with power profile popover |
| [clock](Widgets-Clock) | Date and time with calendar popover |
| [cpu](Widgets-CPU) | CPU usage |
| [media](Widgets-Media) | MPRIS media player controls |
| [memory](Widgets-Memory) | Memory usage |
| [notifications](Widgets-Notifications) | Notification center with Do Not Disturb |
| [quick_settings](Widgets-Quick-Settings) | Quick settings panel |
| [spacer](Widgets-Spacer) | Layout spacer (flexible or fixed width) |
| [tray](Widgets-Tray) | System tray icons |
| [updates](Widgets-Updates) | System updates indicator |
| [window_title](Widgets-Window-Title) | Active window title with icon |
| [workspaces](Widgets-Workspaces) | Workspace indicators (click to switch) |

## Placement

```toml
[widgets]
left = ["workspaces", "window_title"]
center = ["media"]
right = ["tray", "quick_settings", "battery", "clock", "notifications"]
```

Group widgets to share a background:

```toml
right = [
  "tray",
  { group = ["cpu", "memory"] },
  "notifications",
]
```

When using groups with custom colors, the first widget's `background_color` in the group applies to the entire shared background.

## Per-Widget Options

Configure widgets with `[widgets.<name>]` sections.

To hide a widget, either omit it from your placement arrays above, or use `disabled = true` to keep the default placement while hiding specific widgets. You can also set a custom `background_color` per widget:

```toml
[widgets.battery]
disabled = true

[widgets.clock]
background_color = "#f5c2e7"
```

The `background_color` option accepts hex colors (`#rrggbb` or `#rgb`). If not specified, widgets use the theme's default background. The color respects the `background_opacity` setting and inherits to popovers.

See individual widget pages for all available options and CSS classes.
