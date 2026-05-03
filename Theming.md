Theming options are spread across several config sections:

- `[theme]` - Global colors, accent, mode (auto/gtk/dark/light), blur, outlines
- `[bar]` - Bar background color, opacity, and outline, overrides global
- `[widgets]` - Widget background color, opacity, and outline, overrides global
- `[widgets.<name>]` - Per-widget background color and outline, overrides global and `[widgets]`

See [Configuration](Configuration) for all options.

## Theme Modes

| Mode | Description |
|------|-------------|
| `auto` | Derive a Material You palette from your wallpaper and rebuild when it changes |
| `gtk` | Derive colors from your GTK theme (`@accent_color`, `@window_bg_color`, etc.) |
| `dark` | Fixed dark theme |
| `light` | Fixed light theme |

## Adaptive Theming (`mode = "auto"`)

With `mode = "auto"`, VibePanel extracts a Material You color palette from your wallpaper image. When you change wallpapers, the panel rebuilds automatically with the new colors.

Wallpaper detection works with:

- **hyprpaper** (< 0.8.0 or >= 0.8.4)
- **swww** / **awww**
- **wpaperd**
- **waypaper**

```toml
[theme]
mode = "auto"
# scheme = "dark"           # Force light/dark polarity (omit = auto-derive from luminance)
# popover = "light"  # Opposite-polarity popovers for hybrid look
# accent = "#adabe0"        # Override wallpaper-derived accent
# wallpaper = "/path/to/image.png"  # Explicit wallpaper (default: auto-detect)
```

### Scheme Polarity

When `scheme` is not set, light/dark is auto-derived from the wallpaper's average luminance. Bright wallpapers produce a light theme, dark wallpapers produce a dark theme. Set `scheme` to `"dark"` or `"light"` to override.

### Accent in Auto Mode

The accent color is derived from the wallpaper by default. Set `accent` to any hex color to override. `accent = "none"` gives a monochrome look (foreground color as accent). `accent = "gtk"` has no effect in auto mode.

## Blur

### Panel-Controlled Blur (`ext-background-effect-v1`)

For compositors that support it you can set `theme.blur = true` to let VibePanel hints directly to the compositor. This gives the panel full control over what, where, and when to blur, generally producing better results than generic compositor layer rules.

```toml
[theme]
blur = true
```

Blurred surfaces: bar, popovers, quick settings, OSD, notification toasts, tray menus, and media pop-out.

> [!NOTE]
> Only Niri currently implements the `ext-background-effect-v1` protocol. `theme.blur = true` has no effect on compositors that don't support it.

### Compositor-Controlled Blur

For compositors without `ext-background-effect-v1`, blur the panel through compositor layer rules:

**Hyprland** (`~/.config/hypr/hyprland.conf`):

```ini
layerrule {
    name = vibepanel_blur
    match:namespace = ^vibepanel.*$
    blur = on
    blur_popups = on
    ignore_alpha = 0
}
```

## Outline

A 1-4px CSS border applied to the bar, widgets, and popover surfaces. Useful for aesthetics or to hide blur artifacts around rounded corners.

### Global Settings

```toml
[theme]
outline = true           # Enable outlines globally
outline_width = 1        # Width in pixels (1-4)
outline_color = "accent" # "subtle" | "accent" | "foreground" | hex color
outline_opacity = 1.0    # 0.0 (transparent) to 1.0 (opaque)
```

### Per-Scope Overrides

Toggle outlines on/off independently for the bar and widgets:

```toml
[bar]
outline = true    # Force outline on bar (omit = inherit theme.outline)

[widgets]
outline = false   # Suppress outline on widgets (omit = inherit theme.outline)
```

### Per-Widget Color Override

Individual widgets can override the outline color. This applies to both the widget on the bar and its popover surface:

```toml
[widgets.clock]
outline_color = "accent"   # "subtle" | "accent" | "foreground" | "#rrggbb"
```

In merge groups (widgets sharing a popover), the group uses the first widget's outline color.

## Popover Polarity

Popovers normally inherit the bar's light/dark scheme. `popover` lets popovers run on the opposite polarity for a hybrid light/dark look:

```toml
[theme]
mode = "dark"
popover = "light"  # Dark bar, light popovers
```

In `auto` mode with unspecified `popover`, popovers automatically use the opposite Material You scheme polarity. Not supported with `mode = "gtk"`.

## Styling Widgets with CSS

All widgets have CSS classes for their containers and labels that you can target:

```css
.clock {
    background-color: #1e1e2e;
    padding: 0px 40px
}

.clock-label {
    font-size: 20px;
    font-family: "JetBrains Mono";
    color: yellow;
}
```

See [Widgets](Widgets) for each widget's available CSS classes.

## Styling Popovers with CSS

Each widget's popover can be styled with the `.<widget>-popover` class:

```css
.clock-popover {
    background-color: #1e1e2e;
}
```

To style all popovers at once, use `.popover`:

```css
.popover {
    background-color: #1e1e2e;
    border-radius: 12px;
}
```

Popover background opacity can also be set in the config with `popover_background_opacity` under `[widgets]`. See [Configuration](Configuration) for details.

## CSS Variables

Override global theme values:

```css
:root {
    --color-accent-primary: #e06c75;
    --color-state-success: #98c379;
    --color-state-warning: #d19a66;
    --color-state-urgent: #e06c75;
}
```

See [CSS Variables](CSS-Variables) for the full reference.
