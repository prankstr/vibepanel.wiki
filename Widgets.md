## Available Widgets

| Widget | Description |
|--------|-------------|
| [battery](Widgets-Battery) | Battery status with power profile popover |
| [clock](Widgets-Clock) | Date and time with calendar popover |
| [custom-\<name\>](Widgets-Custom) | User-defined widget (script output, buttons, indicators) |
| [cpu](Widgets-CPU) | CPU usage |
| [disk](Widgets-Disk) | Disk space usage (`disk-<id>` for more drives) |
| [gpu](Widgets-GPU) | GPU usage (AMD and NVIDIA) |
| [keyboard_layout](Widgets-Keyboard-Layout) | Keyboard layout indicator (click to cycle) |
| [mango_layout](Widgets-Mango-Layout) | Per-output Mango layout indicator and chooser |
| [media](Widgets-Media) | MPRIS media player controls |
| [memory](Widgets-Memory) | Memory usage |
| [network_speed](Widgets-Network-Speed) | Network download/upload speed |
| [notifications](Widgets-Notifications) | Notification center with Do Not Disturb |
| [quick_settings](Widgets-Quick-Settings) | Quick settings panel |
| [spacer](Widgets-Spacer) | Layout spacer (flexible or fixed width) |
| [taskbar](Widgets-Taskbar) | Open windows as clickable buttons (Niri and MangoWC) |
| [tray](Widgets-Tray) | System tray icons |
| [updates](Widgets-Updates) | System updates indicator |
| [weather](Widgets-Weather) | Current weather with forecast popover |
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

Adjacent widgets in a group that share a popover (`cpu`, `memory`, `disk`, `gpu`, `network_speed`) are automatically merged into a single visual button with a shared hover background and ripple effect. Widgets with custom `on_click_right` or `on_click_middle` handlers are excluded from merging.

Clock and weather widgets in the same group also merge into one button with a shared calendar/weather popover. Set `[widgets.clock] show_weather = false` to keep them separate.

Non-merged widget groups (widgets that don't share a popover) paint each widget's own background color independently within the group. Merge groups render as a single button and inherit the first widget's background color.

## Per-Widget Options

Configure widgets with `[widgets.<name>]` sections.

### Disabling Widgets

To hide a widget, either omit it from your placement arrays above, or use `disabled = true` to keep the default placement while hiding specific widgets:

```toml
[widgets.battery]
disabled = true
```

### Background Color

Set a custom `background_color` per widget:

```toml
[widgets.clock]
background_color = "#f5c2e7"
```

The `background_color` option accepts hex colors (`#rrggbb` or `#rgb`). If not specified, widgets use the theme's default background. The color respects the `background_opacity` setting and inherits to popovers.

### Outline Color

Set a per-widget outline color that applies to both the widget on the bar and its popover surface:

```toml
[widgets.clock]
outline_color = "accent"   # "subtle" | "accent" | "foreground" | "#rrggbb"
```

See [Theming](Theming) for global outline configuration.

### Click Handlers

All widgets support custom click handlers:

| Option | Type | Description |
|--------|------|-------------|
| `on_click_right` | string | Shell command to run on right-click |
| `on_click_middle` | string | Shell command to run on middle-click |

```toml
[widgets.clock]
on_click_right = "notify-send hello"
on_click_middle = "xdg-open https://example.com"
```

### Conditional Visibility

Any widget can be conditionally shown or hidden based on a shell command's exit status:

| Option | Type | Description |
|--------|------|-------------|
| `show_if` | string | Shell command — exit 0 shows the widget, non-zero hides it |
| `show_if_interval` | integer | Re-evaluate `show_if` every N seconds (unset = check once at startup) |

```toml
[widgets.custom-power]
icon = "system-shutdown-symbolic"
on_click = "wlogout"
show_if = "command -v wlogout"
```

See individual widget pages for all available options and CSS classes.
