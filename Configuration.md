VibePanel works out of the box with sensible defaults. You only need a config file if you want to change something.

## Config File

The configuration uses TOML format and is named `config.toml`.

Config files are searched in order:

1. `$XDG_CONFIG_HOME/vibepanel/config.toml`
2. `~/.config/vibepanel/config.toml`
3. `./config.toml` (current directory)

Use `--config <path>` to specify an explicit path.

To get started with a config file:

```bash
mkdir -p ~/.config/vibepanel
vibepanel --print-example-config > ~/.config/vibepanel/config.toml
```

There is also a [minimal example](#minimal-example) at the bottom of this page.

Changes are reload instantly, just save and see your changes immediately.

## Bar Config

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `size` | integer | `32` | Bar height in pixels (all sizes scale from this) |
| `widget_spacing` | integer | `8` | Space between widgets (pixels) |
| `outer_margin` | integer | `4` | Distance from screen edge (pixels) |
| `section_edge_margin` | integer | `8` | Distance from bar edge to first/last section |
| `border_radius` | integer | `30` | Corner roundness (% of bar height) |
| `popover_offset` | integer | `1` | Gap between widgets and popovers |
| `outputs` | array | `[]` | Limit bar to specific outputs (empty = all) |
| `notch_enabled` | bool | `false` | Enable notch mode for displays with camera notch |
| `notch_width` | integer | `195` | Notch width in pixels (0 = auto-detect) |

The `size` value is the base for scaling - fonts, icons, and padding all scale proportionally.

**Multi-monitor:** By default, VibePanel displays on all monitors and handles hot-plug automatically. Use `outputs` to limit to specific monitors. To find output names: `hyprctl monitors` (Hyprland), `niri msg outputs` (Niri), or `wlr-randr`.

## Widget Config

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `left` | array | `["workspace", "window_title"]` | Widgets on the left |
| `center` | array | `[]` | Widgets in the center |
| `right` | array | `[...]` | Widgets on the right |
| `center_left` | array | | Left of notch (only with `notch_enabled`) |
| `center_right` | array | | Right of notch (only with `notch_enabled`) |
| `border_radius` | integer | `40` | Widget corner roundness (% of widget height) |

Widgets can be grouped to share a background:

```toml
right = [
  "system_tray",
  { group = ["cpu", "memory"] },
  "notifications",
]
```

**Notch mode:** When `notch_enabled = true`, use `center_left` and `center_right` instead of `center`:

```toml
[bar]
notch_enabled = true
notch_width = 195

[widgets]
left = ["workspace"]
center_left = ["window_title"]
center_right = ["clock"]
right = ["battery", "notifications"]
```

See [Widgets](Widgets) for all available widgets and per-widget options.

## Theme Config

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `mode` | string | `"dark"` | Theme mode (see below) |
| `accent` | string | `"#adabe0"` | `"gtk"`, `"none"`, or hex color |

**Theme modes:**

- `dark` / `light` - Fixed dark or light theme
- `gtk` - Derive colors from your GTK theme
- `auto` - Detect from widget background luminance
| `bar_background_color` | string | | Override bar background (CSS color) |
| `widget_background_color` | string | | Override widget background (CSS color) |
| `bar_opacity` | float | `0.0` | Bar background opacity (0.0-1.0) |
| `widget_opacity` | float | `1.0` | Widget background opacity (0.0-1.0) |

**State colors** (`[theme.states]`):

| Option | Type | Default |
|--------|------|---------|
| `success` | string | `"#4a7a4a"` |
| `warning` | string | `"#e5c07b"` |
| `urgent` | string | `"#ff6b6b"` |

**Typography** (`[theme.typography]`):

| Option | Type | Default |
|--------|------|---------|
| `font_family` | string | `"monospace"` |

See [Theming](Theming) for full theming reference.

## Other Config Sections

| Section | Description |
|---------|-------------|
| `[icons]` | `theme = "material"` or `"gtk"` |
| `[workspace]` | `backend = "auto"`, `"hyprland"`, `"niri"`, or `"mango"` |
| `[osd]` | `enabled`, `position`, `timeout_ms` |
| `[advanced]` | `pango_font_rendering` (see below) |

**Compositor backend:** When set to `auto` (default), VibePanel detects your compositor by checking for `HYPRLAND_INSTANCE_SIGNATURE`, then `NIRI_SOCKET`, and falls back to `mango` (MangoWC/DWL).

**Pango font rendering:** Enable `pango_font_rendering = true` if you see clipped glyphs or font sizing issues in layer-shell surfaces. This uses Pango instead of CSS for font rendering.

## CLI Commands

| Command | Description |
|---------|-------------|
| `vibepanel --print-example-config` | Print example config with common options |
| `vibepanel --print-config` | Print effective config (your settings merged with defaults) |
| `vibepanel --check-config` | Validate config and exit |

## Minimal Example

```toml
[bar]
size = 32

[widgets]
left = ["workspace", "window_title"]
right = ["quick_settings", "battery", "clock", "notifications"]

[theme]
mode = "dark"
accent = "#adabe0"
```

## More Examples

### Islands Look (Transparent Bar)

```toml
[theme]
bar_opacity = 0.0
widget_opacity = 1.0
```

### Solid Bar

```toml
[bar]
border_radius = 0

[theme]
bar_opacity = 1.0
bar_background_color = "#1a1a2e"
```

### Limit to Specific Monitor

```toml
[bar]
outputs = ["eDP-1"]
```

### Edge-to-Edge Bar

```toml
[bar]
outer_margin = 0
border_radius = 0
```
