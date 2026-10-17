# Updates

System updates indicator.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `check_interval` | integer | `3600` | Check interval in seconds |
| `terminal` | string | | Terminal for the upgrade command. Default: `$TERMINAL`, then auto-detected |
| `update_command` | string | | Command to run instead of the built-in upgrade command |
| `background_color` | string | | Custom background color (hex) |

Supported package managers: `pacman`/`paru` (Arch), `dnf` (Fedora), `flatpak` (universal, auto-detected).

Supported terminals: `ghostty`, `foot`, `alacritty`, `kitty`, `wezterm`, `gnome-terminal`, `konsole`, `xfce4-terminal`, `xterm`.

The widget hides itself when there are no updates.

`update_command` replaces the built-in command entirely, including the Flatpak update. It's used by both the bar widget and the Quick Settings updates card:

```toml
[widgets.updates]
update_command = "topgrade"
```

## Styling

| Class | Description |
|-------|-------------|
| `.updates` | Widget container |
| `.updates-icon` | Package icon |
| `.updates-count` | Update count badge |
| `.updates-error` | Added on check failure |
| `.updates-checking` | Added while checking |
| `.qs-updates-header-row` | Header row (refresh button and last-check label) |
