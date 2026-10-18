# Window Title

Active window title with application icon.

Needs compositor IPC, see [Compositors](Compositors).

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `empty_text` | string | `""` | Text when no window focused |
| `template` | string | `"{display}"` | Title template |
| `show_app_fallback` | bool | `true` | Show app name when title empty |
| `max_chars` | integer | `0` | Max characters (0 = unlimited) |
| `show_icon` | bool | `true` | Show app icon |
| `icon_size` | integer | | Icon size in pixels (minimum 8). Default: theme icon size |
| `filter_by_output` | bool | `true` | Show the window on this bar's output. `false` shows the focused window on every bar |
| `uppercase` | bool | `false` | Uppercase the title |
| `background_color` | string | | Custom background color (hex) |

Template variables: `{title}`, `{app_id}`, `{app}`, `{content}`, `{display}`

## Styling

| Class | Description |
|-------|-------------|
| `.window-title` | Widget container |
| `.window-title-label` | Title text |
| `.window-title-app-icon` | Application icon |
