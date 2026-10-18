VibePanel runs on Wayland with [Hyprland](https://github.com/hyprwm/Hyprland), [Niri](https://github.com/niri-wm/niri), [Sway](https://github.com/swaywm/sway), [Mango](https://github.com/mangowm/mango), [miracle-wm](https://github.com/miracle-wm-org/miracle-wm) and [scroll](https://github.com/dawsers/scroll).

It can run on other compositors as well but the Workspace and Window Title widgets will not function. See [Compositors](Compositors) for per-widget support.

Mango support requires its JSON IPC socket and `MANGO_INSTANCE_SIGNATURE` in VibePanel's environment.

## Runtime Dependencies

> [!NOTE]
> VibePanel requires GTK 4.22 or newer since 0.17. Distros with older GTK, for example Fedora 43, Debian 13, or Ubuntu 24.04, should stay on 0.16.x.

| Distro | Command |
|--------|---------|
| Arch | `sudo pacman -S gtk4 gtk4-layer-shell libpulse upower networkmanager bluez` |
| Fedora | `sudo dnf install gtk4 gtk4-layer-shell pulseaudio-libs upower NetworkManager bluez` |
| Ubuntu/Debian | `sudo apt install libgtk-4-1 libgtk4-layer-shell0 libpulse0 upower network-manager bluez` |

Optional: `power-profiles-daemon` for power profile switching in the battery popover.

Optional: `iwd` as an alternative to NetworkManager for Wi-Fi management (auto-detected at startup; NetworkManager preferred when both are present).

Optional: `modemmanager` for cellular/mobile network support in the network card.

Optional: `cava` for the audio visualizer in the [media widget](Widgets-Media). Without it the visualizer is silently disabled.

Optional: the polkit agent library for the [polkit agent](Polkit).

## Install

### Arch Linux (AUR)

```sh
# Prebuilt release binary (x86_64)
yay -S vibepanel-bin

# Build the latest release from source
yay -S vibepanel

# Build the current main branch from source
yay -S vibepanel-git
```

### Fedora

```sh
# Install RPM with the Terra Repository: https://terrapkg.com/
sudo dnf install --nogpgcheck --repofrompath 'terra,https://repos.fyralabs.com/terra$releasever' terra-release
sudo dnf install vibepanel
```

```sh
# Install with COPR
sudo dnf copr enable prankstr/vibepanel
sudo dnf install vibepanel
```

### Nix

```sh
# Try it
nix run github:prankstr/vibepanel

# Install
nix profile install github:prankstr/vibepanel
```

### Other

Install [runtime dependencies](#runtime-dependencies) for your distro first.

#### Binary

```sh
curl -LO https://github.com/prankstr/vibepanel/releases/latest/download/vibepanel-x86_64-unknown-linux-gnu
install -Dm755 vibepanel-x86_64-unknown-linux-gnu ~/.local/bin/vibepanel
```

#### From Source

**Build dependencies:**

| Distro | Command |
|--------|---------|
| Arch | `sudo pacman -S base-devel rust gtk4 gtk4-layer-shell libpulse` |
| Fedora | `sudo dnf install gcc rust cargo gtk4-devel gtk4-layer-shell-devel pulseaudio-libs-devel systemd-devel` |
| Ubuntu/Debian | `sudo apt install build-essential rustc cargo libgtk-4-dev libgtk4-layer-shell-dev libpulse-dev libudev-dev pkg-config` |

**Build:**

```sh
git clone https://github.com/prankstr/vibepanel.git
cd vibepanel
cargo build --release
install -Dm755 target/release/vibepanel ~/.local/bin/vibepanel
```

Requires Rust 1.88+ and GTK 4.22+.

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

**Sway** (`~/.config/sway/config`):

```
exec vibepanel
```
