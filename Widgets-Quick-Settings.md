# Quick Settings

Quick settings panel with toggles and sliders for common system controls.

## Options

Toggle cards in the quick settings panel:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `wifi` | bool | `true` | Network card (Wi-Fi and Ethernet) |
| `bluetooth` | bool | `true` | |
| `vpn` | bool | `true` | |
| `audio` | bool | `true` | |
| `mic` | bool | `true` | |
| `brightness` | bool | `true` | |
| `power` | bool | `true` | |
| `idle_inhibitor` | bool | `true` | |
| `updates` | bool | `true` | |
| `vpn_close_on_connect` | bool | `true` | Close panel when VPN connects |
| `background_color` | string | | Custom background color (hex) |

## Features

**Network card**: Shows Wi-Fi networks and wired ethernet connections. Supports connecting to new networks with password entry.

**Bluetooth**: Supports device pairing with PIN/passkey authentication dialogs when required.

**VPN**: Supports password-protected VPN connections. When connecting to a VPN that requires authentication, the system secret agent will prompt for credentials.

## Styling

### Bar Widget

| Class | Description |
|-------|-------------|
| `.quick-settings` | Widget button |

### Popover

| Class | Description |
|-------|-------------|
| `.quick-settings-popover` | Popover container |

**Toggle cards:**

| Class | Description |
|-------|-------------|
| `.qs-wifi` | Network (Wi-Fi/Ethernet) toggle card |
| `.qs-bluetooth` | Bluetooth toggle card |
| `.qs-vpn` | VPN toggle card |
| `.qs-updates` | Updates toggle card |
| `.qs-idle-inhibitor` | Idle inhibitor toggle card |
| `.qs-ethernet-section` | Ethernet connections section |

**Popover slider rows:**

| Class | Description |
|-------|-------------|
| `.qs-audio-output` | Audio output slider row |
| `.qs-audio-mic` | Microphone input slider row |
| `.qs-brightness` | Brightness slider row |
