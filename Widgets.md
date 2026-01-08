# Widgets

## Available Widgets

| Widget | Description |
|--------|-------------|
| `workspace` | Workspace indicators (click to switch) |
| `window_title` | Active window title with icon |
| `clock` | Date and time with calendar popover |
| `battery` | Battery status with power profile popover |
| `cpu` | CPU usage |
| `memory` | Memory usage |
| `system_tray` | System tray icons |
| `notifications` | Notification center with Do Not Disturb |
| `quick_settings` | Quick settings panel |
| `updates` | System updates indicator |

## Placement

```toml
[widgets]
left = ["workspace", "window_title"]
center = []
right = ["system_tray", "quick_settings", "battery", "clock", "notifications"]
```

Group widgets to share a background:

```toml
right = [
  "system_tray",
  { group = ["cpu", "memory"] },
  "notifications",
]
```

## Per-Widget Options

Configure widgets with `[widgets.<name>]` sections.

To hide a widget, either omit it from your placement arrays above, or use `disabled = true` to keep the default placement while hiding specific widgets:

```toml
[widgets.battery]
disabled = true
```

---

### clock

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `format` | string | `"%a %d %H:%M"` | strftime format |
| `show_week_numbers` | bool | `false` | Show week numbers in calendar |

Format examples: `"%H:%M"` → `14:30`, `"%I:%M %p"` → `02:30 PM`. See [strftime.org](https://strftime.org).

---

### battery

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_percentage` | bool | `true` | Show "85%" text |
| `show_icon` | bool | `true` | Show battery icon |

---

### workspace

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `label_type` | string | `"none"` | `"icons"`, `"numbers"`, or `"none"` |
| `separator` | string | `""` | Separator between indicators |

Label types:
- `icons` - Symbols: `●` (active), `○` (occupied), `◆` (urgent)
- `numbers` - Workspace names/numbers
- `none` - Minimal dots (CSS-styled)

See [Theming](Theming) for custom workspace indicator styling.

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

Template variables: `{title}`, `{app_id}`, `{app}`, `{content}`, `{display}`

---

### system_tray

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `max_icons` | integer | `12` | Maximum tray icons |
| `pixmap_icon_size` | integer | `18` | Icon size in pixels |

---

### quick_settings

Toggle cards in the quick settings panel:

| Option | Type | Default |
|--------|------|---------|
| `wifi` | bool | `true` |
| `bluetooth` | bool | `true` |
| `vpn` | bool | `true` |
| `audio` | bool | `true` |
| `mic` | bool | `true` |
| `brightness` | bool | `true` |
| `power` | bool | `true` |
| `idle_inhibitor` | bool | `true` |
| `updates` | bool | `true` |

---

### notifications

No configuration options. VibePanel includes its own notification daemon.

---

### updates

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `check_interval` | integer | `3600` | Check interval in seconds |
| `terminal` | string | `""` | Terminal for upgrade command (auto-detected) |

Supported package managers: `pacman`/`paru` (Arch), `dnf` (Fedora).

Supported terminals: `ghostty`, `foot`, `alacritty`, `kitty`, `wezterm`, `gnome-terminal`, `konsole`.

---

### cpu

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show icon |
| `show_percentage` | bool | `true` | Show percentage |

---

### memory

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show icon |
| `format` | string | `"percentage"` | `"percentage"`, `"absolute"`, or `"both"` |

Format examples: `percentage` → `76%`, `absolute` → `8.2G`, `both` → `8.2/16G`
