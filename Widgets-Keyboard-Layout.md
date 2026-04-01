Displays the active keyboard layout and cycles to the next layout on click.

Works on Hyprland, Niri, Sway, and MangoWC.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show keyboard icon |
| `show_label` | bool | `true` | Show layout label |
| `format` | string | `"short"` | `"short"` (e.g. `"US"`) or `"long"` (e.g. `"English (US)"`) |
| `background_color` | string | | Custom background color (hex) |

## Styling

| Class | Description |
|-------|-------------|
| `.keyboard-layout` | Widget container |
| `.keyboard-layout-icon` | Keyboard icon |
| `.keyboard-layout-label` | Layout label |
| `.clickable` | Added when more than one layout is configured |
