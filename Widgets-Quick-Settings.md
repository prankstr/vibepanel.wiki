# Quick Settings

Quick settings panel with toggles and sliders for common system controls.

## Options

Toggle cards in the quick settings panel:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `wifi` | bool | `true` | |
| `bluetooth` | bool | `true` | |
| `vpn` | bool | `true` | |
| `audio` | bool | `true` | |
| `mic` | bool | `true` | |
| `brightness` | bool | `true` | |
| `power` | bool | `true` | |
| `idle_inhibitor` | bool | `true` | |
| `updates` | bool | `true` | |
| `background_color` | string | | Custom background color (hex) |

## Styling

| Class | Description |
|-------|-------------|
| `.quick-settings` | Widget button |

**Popover toggle cards:**

| Class | Description |
|-------|-------------|
| `.qs-wifi` | Wi-Fi toggle card |
| `.qs-bluetooth` | Bluetooth toggle card |
| `.qs-vpn` | VPN toggle card |
| `.qs-updates` | Updates toggle card |
| `.qs-idle-inhibitor` | Idle inhibitor toggle card |

**Popover slider rows:**

| Class | Description |
|-------|-------------|
| `.qs-audio-output` | Audio output slider row |
| `.qs-audio-mic` | Microphone input slider row |
| `.qs-brightness` | Brightness slider row |
