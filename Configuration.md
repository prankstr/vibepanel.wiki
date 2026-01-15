VibePanel works out of the box with sensible defaults. Create a config file to customize behavior or style it with theming.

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

## `[bar]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `size` | integer | `32` | Bar height in pixels (all sizes scale from this) |
| `spacing` | integer | `8` | Space between widgets (pixels) |
| `screen_margin` | integer | `4` | Distance from screen edge (pixels) |
| `inset` | integer | `8` | Distance from bar edge to first/last widget |
| `border_radius` | integer | `30` | Corner roundness (% of bar height) |
| `popover_offset` | integer | `1` | Gap between widgets and popovers |
| `outputs` | array | `[]` | Limit bar to specific outputs (empty = all) |
| `notch_enabled` | bool | `false` | Enable notch mode for displays with camera notch |
| `notch_width` | integer | `195` | Notch width in pixels (0 = auto-detect) |
| `background_color` | string | | Override bar background (CSS color) |
| `background_opacity` | float | `0.0` | Bar background opacity (0.0-1.0) |

**Size:** This value is the base for scaling - fonts, icons, and padding all scale proportionally.

**Multi-monitor:** By default, VibePanel displays on all monitors and handles hot-plug automatically. Use `outputs` to limit to specific monitors. To find output names: `hyprctl monitors` (Hyprland), `niri msg outputs` (Niri), or `wlr-randr`.

**Notch mode:** When `notch_enabled = true`, the `center` section is disabled. Use the `spacer` widget in `left` and `right` sections to push widgets toward the notch:

```toml
[bar]
notch_enabled = true
notch_width = 195

[widgets]
left = ["workspaces", "spacer", "window_title"]
```

## `[widgets]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `left` | array | `["workspaces", "window_title"]` | Widgets on the left |
| `center` | array | `[]` | Widgets in the center |
| `right` | array | `[...]` | Widgets on the right |
| `border_radius` | integer | `40` | Widget corner roundness (% of widget height) |
| `background_color` | string | | Override widget background (CSS color) |
| `background_opacity` | float | `1.0` | Widget background opacity (0.0-1.0) |

Widgets can be grouped to share a background:

```toml
right = [
  "tray",
  { group = ["cpu", "memory"] },
  "notifications",
]
```

When you create a group with widgets that have color configured the group will get the color of the first widget in the group.

See [Widgets](Widgets) for all available widgets, per-widget options, and more spacer examples.

## `[theme]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `mode` | string | `"dark"` | Theme mode (see below) |
| `accent` | string | `"#adabe0"` | `"gtk"`, `"none"`, or hex color |

**Theme modes:**

- `dark` / `light` - Fixed dark or light theme
- `gtk` - Derive colors from your GTK theme
- `auto` - Detect from widget background luminance

**Icons** (`[theme.icons]`):

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `theme` | string | `"material"` | `"material"` (bundled) or `"gtk"` (system theme) |
| `weight` | integer | `400` | Material icon stroke weight (100-700, lower = thinner) |

The `weight` option only applies when using `theme = "material"`.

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

## `[osd]`

On-screen display for volume, brightness, and other system changes.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | bool | `true` | Enable/disable OSD |
| `position` | string | `"bottom"` | `"bottom"`, `"left"`, or `"right"` |
| `timeout_ms` | integer | `1500` | How long OSD stays visible (milliseconds) |

## `[advanced]`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `compositor` | string | `"auto"` | `"auto"`, `"hyprland"`, `"niri"`, or `"mango"` |
| `pango_font_rendering` | bool | `false` | Use Pango instead of CSS for font rendering |

**Compositor backend:** When set to `auto` (default), VibePanel detects your compositor by checking for `HYPRLAND_INSTANCE_SIGNATURE`, then `NIRI_SOCKET`, and falls back to `mango` (MangoWC/DWL).

**Pango font rendering:** Enable `pango_font_rendering = true` if you see clipped glyphs or font sizing issues in layer-shell surfaces.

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
background_opacity = 0.0

[widgets]
left = ["workspaces", "window_title"]
right = ["quick_settings", "battery", "clock", "notifications"]
background_opacity = 1.0

[theme]
mode = "dark"
accent = "#adabe0"

[theme.icons]
theme = "material"
```

## More Examples

### Islands Look (Transparent Bar)

```toml
[bar]
background_opacity = 0.0

[widgets]
background_opacity = 1.0
```

### Solid Bar

```toml
[bar]
border_radius = 0
background_opacity = 1.0
background_color = "#1a1a2e"
```

### Limit to Specific Monitor

```toml
[bar]
outputs = ["eDP-1"]
```

### Edge-to-Edge Bar

```toml
[bar]
screen_margin = 0
border_radius = 0
```
