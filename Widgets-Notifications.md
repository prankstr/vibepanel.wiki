# Notifications

Notification center with Do Not Disturb support.

VibePanel includes its own notification daemon.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `toast_position` | string | `"top-right"` | Toast corner/edge: `"top-right"`, `"top-center"`, `"top-left"`, `"bottom-right"`, `"bottom-center"`, or `"bottom-left"` |
| `background_color` | string | | Custom background color (hex) |

## CLI

| Command | Description |
|---------|-------------|
| `vibepanel notifications unread` | Print the current unread notification count |

>[!NOTE]
> This requires that VibePanel is the active notification daemon.

## Styling

### Bar Widget

| Class | Description |
|-------|-------------|
| `.notifications` | Widget button |
| `.notification-icon` | Bell icon |
| `.has-critical` | Added to the bell icon when a critical notification is present |

### Popover

| Class | Description |
|-------|-------------|
| `.notification-popover` | Popover container |
| `.notification-header` | Header row |
| `.vp-popover-icon-btn` | Header buttons (mute, clear all) |
| `.notification-header-icon` | Header button icons |
| `.notification-row` | Individual notification row |
| `.notification-row-icon` | Notification app icon |
| `.notification-app-name` | App name label |
| `.notification-summary` | Notification title |
| `.notification-body` | Notification body text |
| `.notification-dismiss-btn` | Dismiss button |
| `.notification-critical` | Added for critical notifications |
| `.notification-low` | Added for low priority notifications |

### Toasts

| Class | Description |
|-------|-------------|
| `.notification-toast` | Toast container |
| `.notification-toast-icon` | Toast app icon |
| `.notification-toast-app` | Toast app name |
| `.notification-toast-summary` | Toast title |
| `.notification-toast-body` | Toast body text |
| `.notification-toast-dismiss` | Toast dismiss button |
| `.notification-toast-critical` | Added for critical toasts |
| `.notification-toast-low` | Added for low priority toasts |
