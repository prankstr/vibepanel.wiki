Disk space monitor for the filesystem holding a path.

Shares the system popover with [CPU](Widgets-CPU), [Memory](Widgets-Memory), [GPU](Widgets-GPU), and [Network Speed](Widgets-Network-Speed). The popover's Disk card shows root filesystem usage in its header; click that value to list every mounted drive with its usage, device, and filesystem type. When placed next to these widgets in a group, they automatically merge into a single button.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `path` | string | `"/"` | Any path on the filesystem to report, e.g. `"/home"` or `"~"` |
| `show_icon` | bool | `true` | Show icon |
| `format` | string | `"percentage"` | `"percentage"`, `"free"`, or `"used/total"` |
| `stable_width` | bool | `false` | Reserve label width for common values to reduce visual jitter |
| `background_color` | string | | Custom background color (hex) |

Format examples: `percentage` → `76%`, `free` → `106.0G`, `used/total` → `337.0/460.0G`

Vertical bars always show the percentage.

Usage is read in the background, so the widget shows `--` until the first result and `?` if the path cannot be queried. Paths on network or automount filesystems may update late while the server or device is slow to respond.

The drives list shows mounted local block devices (`/dev/...`). ZFS datasets, network filesystems, and MTP devices such as phones are not listed.

```toml
[widgets]
right = ["disk", "clock"]

[widgets.disk]
path = "/home"
format = "free"
```

For more drives, add `disk-<id>` widgets (e.g. `disk-data`), each with its own `[widgets.disk-<id>]` table:

```toml
[widgets]
right = ["disk", "disk-data", "clock"]

[widgets.disk-data]
path = "/mnt/data"
```

## Styling

| Class | Description |
|-------|-------------|
| `.disk` | Widget container |
| `.disk-icon` | Disk icon |
| `.disk-label` | Usage label |
| `.disk-high` | Added when usage ≥90% |
| `.disk-<id>` | Added to `disk-<id>` instances |

### System Popover

| Class | Description |
|-------|-------------|
| `.system-title-button` | Usage value in the Disk card header (click to list drives) |
