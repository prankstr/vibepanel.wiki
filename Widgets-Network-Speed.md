Live network download and upload speed.

Shares the system popover with [CPU](Widgets-CPU), [Memory](Widgets-Memory), [Disk](Widgets-Disk), and [GPU](Widgets-GPU). When placed next to these widgets in a group, they automatically merge into a single button.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `show_icon` | bool | `true` | Show network icon |
| `show_arrows` | bool | `true` | Show ↓/↑ direction arrows |
| `format` | string | `"both"` | `"both"`, `"download"` / `"dl"`, or `"upload"` / `"ul"` |
| `background_color` | string | | Custom background color (hex) |

The widget opens the shared system popover and shows aggregate download and upload history across interfaces.

## Styling

| Class | Description |
|-------|-------------|
| `.network-speed` | Widget container |
| `.network-speed-icon` | Network icon |
| `.network-speed-dl-arrow` | Download direction arrow (↓) |
| `.network-speed-dl-label` | Download speed label |
| `.network-speed-ul-arrow` | Upload direction arrow (↑) |
| `.network-speed-ul-label` | Upload speed label |
