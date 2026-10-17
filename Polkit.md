Opt-in polkit authentication agent. Privileged actions prompt for your password in a VibePanel dialog instead of a separate agent like polkit-gnome or hyprpolkitagent.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | bool | `false` | Use VibePanel as the polkit authentication agent |

```toml
[polkit]
enabled = true
```

Only one agent can run per session, so stop any other polkit agent first. If another agent is already running, VibePanel shows a notification and doesn't start its own.

There is no identity picker. VibePanel authenticates as your own user if allowed, otherwise root, otherwise the first identity polkit offers.

Press Esc or Cancel to cancel. Clicking outside the dialog doesn't dismiss it.

## Requirements

- The polkit agent library: `polkit` (Arch), `polkit-libs` (Fedora), `libpolkit-agent-1-0` (Ubuntu/Debian)
- A login session (systemd-logind or elogind)

## Styling

| Class | Description |
|-------|-------------|
| `.polkit-popover` | Dialog card (also `.popover`) |
| `.polkit-popover-badge` | Lock icon badge |
| `.polkit-popover-title` | Title |
| `.polkit-popover-message` | Message from the requesting app |
| `.polkit-popover-user` | User being authenticated |
| `.polkit-popover-error` | Error message |
| `.polkit-popover-info` | Info message (e.g. fingerprint prompt) |
| `.polkit-popover-actions` | Button row |

The dialog uses the `vibepanel-polkit` layer shell namespace.
