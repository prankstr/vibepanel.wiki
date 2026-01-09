VibePanel runs on Wayland with Hyprland, Niri, MangoWC, or DWL.

It can run on other compositors as well but the Workspace and Window title widgets will not function.

## Runtime Dependencies

| Distro | Command |
|--------|---------|
| Arch | `sudo pacman -S gtk4 gtk4-layer-shell libpulse upower networkmanager bluez` |
| Fedora | `sudo dnf install gtk4 gtk4-layer-shell pulseaudio-libs upower NetworkManager bluez` |
| Ubuntu/Debian | `sudo apt install libgtk-4-1 gtk4-layer-shell libpulse0 upower network-manager bluez` |

Optional: `power-profiles-daemon` for power profile switching in the battery popover.

## Install

### Binary (Recommended)

```sh
curl -LO https://github.com/prankstr/vibepanel/releases/latest/download/vibepanel-x86_64-unknown-linux-gnu
install -Dm755 vibepanel-x86_64-unknown-linux-gnu ~/.local/bin/vibepanel
```

### From Source

**Build dependencies:**

| Distro | Command |
|--------|---------|
| Arch | `sudo pacman -S base-devel rust gtk4 gtk4-layer-shell libpulse` |
| Fedora | `sudo dnf install gcc rust cargo gtk4-devel gtk4-layer-shell-devel pulseaudio-libs-devel` |
| Ubuntu/Debian | `sudo apt install build-essential rustc cargo libgtk-4-dev libgtk4-layer-shell-dev libpulse-dev pkg-config` |

**Build:**

```sh
git clone https://github.com/prankstr/vibepanel.git
cd vibepanel
cargo build --release
install -Dm755 target/release/vibepanel ~/.local/bin/vibepanel
```

Requires Rust 1.70+ and GTK4 4.0+.

## First Run

```sh
vibepanel &
```

VibePanel works out of the box. To customize:

```sh
mkdir -p ~/.config/vibepanel
vibepanel --print-example-config > ~/.config/vibepanel/config.toml
```

See [Configuration](Configuration) for options.

## Auto-start

**Hyprland** (`~/.config/hypr/hyprland.conf`):
```
exec-once = vibepanel
```

**Niri** (`~/.config/niri/config.kdl`):
```
spawn-at-startup "vibepanel"
```

**MangoWC** (`~/.config/mango/config.conf`):
```
exec-once = vibepanel
```
