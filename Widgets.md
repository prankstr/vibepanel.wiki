## Available Widgets

| Widget | Description |
|--------|-------------|
| `workspaces` | Workspace indicators (click to switch) |
| `window_title` | Active window title with icon |
| `clock` | Date and time with calendar popover |
| `battery` | Battery status with power profile popover |
| `cpu` | CPU usage |
| `memory` | Memory usage |
| `tray` | System tray icons |
| `notifications` | Notification center with Do Not Disturb |
| `quick_settings` | Quick settings panel |
| `updates` | System updates indicator |
| `spacer` | Layout spacer (flexible or fixed width) |

## Placement

```toml
[widgets]
left = ["workspaces", "window_title"]
center = []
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

---

### clock

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `format` | string | `"%a %d %H:%M"` | strftime format |
| `show_week_numbers` | bool | `false` | Show week numbers in calendar |
| `background_color` | string | | Custom background color (hex) |

Format examples: `"%H:%M"` → `14:30`, `"%I:%M %p"` → `02:30 PM`. See [strftime.org](https://strftime.org).

#### Styling

| Class | Description |
|-------|-------------|
| `.clock` | Widget container |
| `.clock-label` | Time label |

---

### battery

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_percentage` | bool | `true` | Show "85%" text |
| `show_icon` | bool | `true` | Show battery icon |
| `background_color` | string | | Custom background color (hex) |

#### Styling

| Class | Description |
|-------|-------------|
| `.battery` | Widget container |
| `.battery-icon` | Battery icon |
| `.battery-percentage` | Percentage label |
| `.battery-charging` | Added when charging |
| `.battery-low` | Added when battery ≤20% |

---

### workspaces

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `label_type` | string | `"none"` | `"icons"`, `"numbers"`, or `"none"` |
| `separator` | string | `""` | Separator between indicators |
| `background_color` | string | | Custom background color (hex) |

Label types:

- `icons` - Symbols: `●` (active), `○` (occupied), `◆` (urgent)
- `numbers` - Workspace names/numbers
- `none` - Minimal dots (CSS-styled)

#### Styling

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

---

### window_title

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `empty_text` | string | `"—"` | Text when no window focused |
| `template` | string | `"{display}"` | Title template |
| `show_app_fallback` | bool | `true` | Show app name when title empty |
| `max_chars` | integer | `0` | Max characters (0 = unlimited) |
| `show_icon` | bool | `true` | Show app icon |
| `uppercase` | bool | `false` | Uppercase the title |
| `background_color` | string | | Custom background color (hex) |

Template variables: `{title}`, `{app_id}`, `{app}`, `{content}`, `{display}`

#### Styling

| Class | Description |
|-------|-------------|
| `.window-title` | Widget container |
| `.window-title-label` | Title text |
| `.window-title-app-icon` | Application icon |

---

### tray

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `max_icons` | integer | `12` | Maximum tray icons |
| `pixmap_icon_size` | integer | `18` | Icon size in pixels |
| `background_color` | string | | Custom background color (hex) |

#### Styling

| Class | Description |
|-------|-------------|
| `.tray` | Widget container |
| `.tray-item` | Individual tray icon |

---

### quick_settings

Toggle cards in the quick settings panel:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `wifi` | bool | `true` | |
| `bluetooth` | bool | `true` | |
| `vpn` | bool | `true` | |
| `audio` | bool | `true` | |
| `mic` | bool | `true` | |
| `brightness` | bool | `true` | |
| `power` | bool | `true` | |
| `idle_inhibitor` | bool | `true` | |
| `updates` | bool | `true` | |
| `background_color` | string | | Custom background color (hex) |

#### Styling

| Class | Description |
|-------|-------------|
| `.quick-settings` | Widget button |

**Popover toggle cards:**

| Class | Description |
|-------|-------------|
| `.qs-wifi` | Wi-Fi toggle card |
| `.qs-bluetooth` | Bluetooth toggle card |
| `.qs-vpn` | VPN toggle card |
| `.qs-updates` | Updates toggle card |
| `.qs-idle-inhibitor` | Idle inhibitor toggle card |

**Popover slider rows:**

| Class | Description |
|-------|-------------|
| `.qs-audio-output` | Audio output slider row |
| `.qs-audio-mic` | Microphone input slider row |
| `.qs-brightness` | Brightness slider row |

---

### notifications

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `background_color` | string | | Custom background color (hex) |

VibePanel includes its own notification daemon.

#### Styling

| Class | Description |
|-------|-------------|
| `.notifications` | Widget button |
| `.notifications-icon` | Bell icon |
| `.has-critical` | Added when critical notification present |

---

### updates

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `check_interval` | integer | `3600` | Check interval in seconds |
| `terminal` | string | `""` | Terminal for upgrade command (auto-detected) |
| `background_color` | string | | Custom background color (hex) |

Supported package managers: `pacman`/`paru` (Arch), `dnf` (Fedora).

Supported terminals: `ghostty`, `foot`, `alacritty`, `kitty`, `wezterm`, `gnome-terminal`, `konsole`.

#### Styling

| Class | Description |
|-------|-------------|
| `.updates` | Widget container |
| `.updates-icon` | Package icon |
| `.updates-count` | Update count badge |
| `.updates-error` | Added on check failure |
| `.updates-checking` | Added while checking |

---

### cpu

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show icon |
| `show_percentage` | bool | `true` | Show percentage |
| `background_color` | string | | Custom background color (hex) |

#### Styling

| Class | Description |
|-------|-------------|
| `.cpu` | Widget container |
| `.cpu-icon` | CPU icon |
| `.cpu-label` | Percentage label |
| `.cpu-high` | Added when usage ≥80% |

---

### memory

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show icon |
| `format` | string | `"percentage"` | `"percentage"`, `"absolute"`, or `"both"` |
| `background_color` | string | | Custom background color (hex) |

Format examples: `percentage` → `76%`, `absolute` → `8.2G`, `both` → `8.2/16G`

#### Styling

| Class | Description |
|-------|-------------|
| `.memory` | Widget container |
| `.memory-icon` | Memory icon |
| `.memory-label` | Usage label |
| `.memory-high` | Added when usage ≥80% |

---

### spacer

A layout primitive for controlling widget positioning. Spacers either expand to fill available space (only with notch or a center section) or have a fixed width.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `width` | integer | | Fixed width in pixels (omit for flexible) |

**Inline syntax:**

```toml
[widgets]
left = ["workspace", "spacer", "clock"]      # flexible - expands to fill
left = ["workspace", "spacer:50", "clock"]   # fixed 50px width
```

**Use cases:**

Push widgets to the edge of a section:

```toml
left = ["workspace", "spacer", "clock"]  # clock pushed to right edge of left section
```

Position widgets near the notch:

```toml
[bar]
notch_enabled = true

[widgets]
left = ["workspace", "spacer", "window_title"]
right = ["clock", "spacer", "battery"]
```

Fixed spacing between widgets:

```toml
left = ["workspace", "spacer:20", "clock"]  # 20px gap
```

Note: The spacer widget does not support the `background_color` option.
