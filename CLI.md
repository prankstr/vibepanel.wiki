Command-line interface for controlling VibePanel and system services.

## Global Flags

| Flag | Description |
|------|-------------|
| `--config <path>` | Use a specific config file |
| `-v`, `--verbose` | Increase log verbosity (repeat for more) |
| `--print-example-config` | Print example config with common options |
| `--check-config` | Validate config and exit |

## Media Control

| Command | Description |
|---------|-------------|
| `vibepanel media play-pause` | Toggle media playback |
| `vibepanel media next` | Skip to next track |
| `vibepanel media previous` | Go to previous track |
| `vibepanel media stop` | Stop playback |
| `vibepanel media status` | Show current playback status |

## Brightness Control

| Command | Description |
|---------|-------------|
| `vibepanel brightness get` | Get current brightness percentage |
| `vibepanel brightness set <percent>` | Set brightness to a specific percentage (0-100) |
| `vibepanel brightness inc [amount]` | Increase brightness by a percentage (default: 5) |
| `vibepanel brightness dec [amount]` | Decrease brightness by a percentage (default: 5) |

## Volume Control

| Command | Description |
|---------|-------------|
| `vibepanel volume get` | Get current volume percentage |
| `vibepanel volume set <percent>` | Set volume to a specific percentage. Values above 100 require `[audio].allow_overdrive = true` |
| `vibepanel volume inc [amount]` | Increase volume by a percentage (default: 5) |
| `vibepanel volume dec [amount]` | Decrease volume by a percentage (default: 5) |
| `vibepanel volume mute` | Mute audio |
| `vibepanel volume unmute` | Unmute audio |
| `vibepanel volume toggle-mute` | Toggle mute state |

## Idle Inhibitor

| Command | Description |
|---------|-------------|
| `vibepanel inhibit toggle` | Toggle idle/sleep inhibitor on the running panel |

## Notification State

| Command | Description |
|---------|-------------|
| `vibepanel notifications unread` | Print the current unread notification count |

>[!NOTE]
> This requires that VibePanel is the active notification daemon.

## Bar Control

| Command | Description |
|---------|-------------|
| `vibepanel bar show` | Show the bar |
| `vibepanel bar hide` | Hide the bar (releases exclusive zone) |
| `vibepanel bar toggle` | Toggle bar show/hide |

## Popover Control

| Command | Description |
|---------|-------------|
| `vibepanel popover show <widget>` | Show a widget's popover |
| `vibepanel popover hide` | Dismiss the active popover |
| `vibepanel popover hide <widget>` | Hide a specific widget's popover |
| `vibepanel popover toggle <widget>` | Toggle a widget's popover |

Widget names use hyphens in the CLI (e.g., `quick-settings`, `network-speed`).
