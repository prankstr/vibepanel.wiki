# Mango Layout

Per-output layout indicator and chooser for [Mango](https://github.com/mangowm/mango).

Clicking the widget opens a popover where you can select another layout.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show layout icon |
| `show_label` | bool | `true` | Show layout name |
| `layouts` | array | all layouts | Layouts shown in the chooser, in display order |
| `background_color` | string | | Custom background color (hex) |

Supported layout names: `tile`, `scroller`, `grid`, `monocle`, `deck`, `center_tile`, `right_tile`, `vertical_scroller`, `vertical_tile`, `vertical_grid`, `vertical_deck`, `dwindle`, `fair`, and `vertical_fair`.

```toml
[widgets]
left = ["workspaces", "mango_layout"]

[widgets.mango_layout]
show_icon = true
show_label = true
layouts = ["tile", "scroller", "grid", "monocle", "dwindle"]
```

## Styling

### Bar Widget

| Class | Description |
|-------|-------------|
| `.mango-layout` | Widget container |
| `.mango-layout-icon` | Layout icon |
| `.mango-layout-label` | Layout name |

### Popover

| Class | Description |
|-------|-------------|
| `.mango-layout-popover` | Popover container |
| `.mango-layout-grid` | Layout preview grid |
| `.mango-layout-tile` | Layout choice |
| `.mango-layout-tile-icon` | Layout preview icon |
| `.mango-layout-tile-label` | Layout name |
| `.mango-layout-selected` | Selected layout |
