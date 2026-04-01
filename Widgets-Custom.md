# Custom

User-defined widgets for script output, buttons, and custom indicators.

Custom widgets use the `custom-<name>` prefix. Each instance gets its own `[widgets.custom-<name>]` config section.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `icon` | string | | Icon name (Material Symbol or GTK icon name) |
| `image` | string | | Path to an image file (SVG, PNG, etc.). Takes precedence over `icon` |
| `label` | string | `""` | Static label text (also used as fallback when `exec` returns empty) |
| `exec` | string | | Shell command whose stdout becomes the label |
| `template` | string | | Format string with `{output}` placeholder for exec output |
| `interval` | integer | `0` | Re-run `exec` every N seconds (0 = run once at startup) |
| `on_click` | string | | Command to run on left-click (re-runs `exec` afterward) |
| `tooltip` | string | | Static tooltip text |
| `max_chars` | integer | | Truncate label to N characters with ellipsis (minimum 1; unset = no limit) |
| `background_color` | string | | Custom background color (hex) |

When `exec` returns empty output and no `label` fallback is set, the widget auto-hides until the next non-empty result.

## Examples

### Power Button

```toml
[widgets]
right = ["custom-power", "tray", "clock"]

[widgets.custom-power]
icon = "system-shutdown-symbolic"
label = "Power"
tooltip = "Power menu"
on_click = "wlogout"
on_click_right = "systemctl suspend"
```

### Weather

```toml
[widgets]
right = ["custom-weather", "clock"]

[widgets.custom-weather]
exec = "curl -s 'wttr.in/?format=1'"
template = " {output}"
interval = 600
on_click = "xdg-open https://wttr.in"
tooltip = "Weather"
max_chars = 30
show_if = "ping -c1 -W1 1.1.1.1"
show_if_interval = 300
```

### Distro Logo

```toml
[widgets]
right = ["custom-distro", "clock"]

[widgets.custom-distro]
image = "/usr/share/pixmaps/distro-logo.svg"
tooltip = "My Distro"
```

## Styling

| Class | Description |
|-------|-------------|
| `.custom-<name>` | Instance-specific class (e.g. `.custom-power`) |
| `.clickable` | Added when any click handler is set |
