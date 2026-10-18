# Compositors

VibePanel runs on any Wayland compositor with layer-shell support. A few widgets need compositor IPC and only work on the compositors below.

| Compositor | Workspaces | Window title | Keyboard layout | Taskbar |
|---|:-:|:-:|:-:|:-:|
| [Hyprland](https://github.com/hyprwm/Hyprland) | ✓ | ✓ | ✓ | |
| [Niri](https://github.com/niri-wm/niri) | ✓ | ✓ | ✓ | ✓ |
| [Sway](https://github.com/swaywm/sway), [Miracle WM](https://github.com/miracle-wm-org/miracle-wm), [Scroll](https://github.com/dawsers/scroll) | ✓ | ✓ | ✓ | |
| [MangoWC](https://github.com/mangowm/mango) | ✓ | ✓ | ✓ | ✓ |

- [Mango Layout](Widgets-Mango-Layout) is MangoWC only.
- Miracle WM and Scroll use the Sway (i3-IPC) backend.
- On other compositors, everything except these widgets works.
