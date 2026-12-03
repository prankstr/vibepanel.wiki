# Quick Settings

Quick settings panel with toggles and sliders for common system controls.

## Options

Toggle cards in the quick settings panel:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `network` | bool | `true` | Network card (Wi-Fi, Ethernet, and cellular) |
| `bluetooth` | bool | `true` | |
| `vpn` | bool | `true` | |
| `audio` | bool | `true` | |
| `mic` | bool | `true` | |
| `brightness` | bool | `true` | |
| `power` | bool | `true` | |
| `idle_inhibitor` | bool | `true` | |
| `updates` | bool | `true` | |
| `vpn_close_on_connect` | bool | `true` | Close panel when VPN connects |
| `audio_scroll_percentage` | integer | `5` | Volume change per scroll tick (% points, 1-25) |
| `remember_expanded_state` | bool | `false` | Keep expandable cards open across panel close/reopen |
| `shutdown_command` | string | `"systemctl poweroff"` | Command for shutdown action |
| `reboot_command` | string | `"systemctl reboot"` | Command for reboot action |
| `suspend_command` | string | `"systemctl suspend"` | Command for suspend action |
| `lock_command` | string | `"loginctl lock-session"` | Command for lock action |
| `logout_command` | string | `""` | Command for logout action. Empty = compositor-aware default logout |
| `background_color` | string | | Custom background color (hex) |

## Features

**Network card**: Shows Wi-Fi networks, wired ethernet connections, and cellular/mobile networks (via ModemManager, auto-detected). Supports both NetworkManager and iwd backends (auto-detected at startup, NetworkManager preferred). Supports connecting to new networks with password entry.

> [!NOTE]
> Only NetworkManager and iwd are supported. If you use neither, e.g. systemd-networkd, set `network = false`.

**Wi-Fi sharing**: The active Wi-Fi network's menu has a Share option that shows a QR code for joining the network, with a toggle to show the password. Works for open, WPA-PSK, and WPA3-SAE networks. With iwd only open networks can be shared since saved passwords can't be read.

**Volume scroll**: Adjust volume by scrolling the mouse wheel while hovering the audio icon in the quick settings widget.

**Overdrive**: Set `[audio].allow_overdrive = true` to allow volume controls above 100%.

**Application audio**: The expanded audio card lists active playback streams with individual volume sliders and mute buttons. This uses the PulseAudio protocol and also works with PipeWire through `pipewire-pulse`.

**Expanded card state**: Set `remember_expanded_state = true` to keep expanded cards open when Quick Settings is closed and reopened. Authentication dialogs, focus, and scroll position still reset.

**VPN**: Supports password-protected VPN connections. VibePanel includes a built-in NetworkManager SecretAgent that handles VPN authentication with an inline password prompt directly in the panel. The VPN card requires NetworkManager and is automatically hidden when using iwd.

**Power commands**: Override shutdown/reboot/suspend/lock/logout commands when the defaults do not match your session:

```toml
[widgets.quick_settings]
shutdown_command = "loginctl poweroff"
reboot_command = "loginctl reboot"
suspend_command = "loginctl suspend"
lock_command = "loginctl lock-session"
logout_command = "niri msg action quit"
```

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
| `.qs-wifi` | Network (Wi-Fi/Ethernet/Mobile) toggle card |
| `.qs-bluetooth` | Bluetooth toggle card |
| `.qs-vpn` | VPN toggle card |
| `.qs-updates` | Updates toggle card |
| `.qs-idle-inhibitor` | Idle inhibitor toggle card |
| `.qs-network-section` | Network type section (Ethernet, Mobile) |
| `.qs-network-section-row` | Section header row (Wi-Fi, Ethernet, Mobile) |
| `.qs-network-section-label` | Network section header label |
| `.qs-network-row` | Network connection row |
| `.qs-network-connection-row` | Active network connection row |
| `.qs-mobile-disabled-icon` | Mobile disabled icon state |
| `.qs-wifi-dim` | Dimmed full-signal icon behind a weak Wi-Fi signal (Material icons) |
| `.qs-scan-button` | Scan/refresh button (Wi-Fi, Bluetooth, Updates) |
| `.qs-scan-icon` | Scan/refresh icon |
| `.scanning` | Added to the scan button while scanning |

**Wi-Fi share dialog:**

| Class | Description |
|-------|-------------|
| `.qs-wifi-qr-window` | Dialog window |
| `.qs-wifi-qr-card` | Dialog card (also `.popover`) |
| `.qs-wifi-qr-ssid` | Network name |

**Popover slider rows:**

| Class | Description |
|-------|-------------|
| `.qs-audio-output` | Audio output slider row |
| `.qs-audio-mic` | Microphone input slider row |
| `.qs-brightness` | Brightness slider row |

**Application audio:**

| Class | Description |
|-------|-------------|
| `.qs-app-volume-list` | Application stream list |
| `.qs-app-volume-row` | Application stream row |
| `.qs-app-volume-icon-slot` | Application icon container |
| `.qs-app-volume-icon` | Application icon |
| `.qs-app-volume-icon-fallback` | Fallback application icon |
| `.qs-app-volume-title` | Application name |
| `.qs-app-volume-description` | Stream description |
| `.qs-app-volume-value` | Stream volume value |
| `.qs-app-volume-slider` | Stream volume slider |
| `.qs-app-volume-mute` | Stream mute button |
