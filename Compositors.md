# Compositors

VibePanel runs on any Wayland compositor with layer-shell support. A few widgets need to know about workspaces and windows, which comes from compositor IPC or from standard Wayland protocols.

| Compositor | Workspaces | Window title | Keyboard layout | Taskbar |
|---|:-:|:-:|:-:|:-:|
| [Hyprland](https://github.com/hyprwm/Hyprland) | ✓ | ✓ | ✓ | ✓ |
| [Niri](https://github.com/niri-wm/niri) | ✓ | ✓ | ✓ | ✓ |
| [Sway](https://github.com/swaywm/sway), [Miracle WM](https://github.com/miracle-wm-org/miracle-wm), [Scroll](https://github.com/dawsers/scroll) | ✓ | ✓ | ✓ | ✓ |
| [MangoWC](https://github.com/mangowm/mango) | ✓ | ✓ | ✓ | ✓ |
| Others (generic) | ✓¹ | ✓² | | ✓² |

¹ Needs `ext-workspace-v1`. ² Needs `wlr-foreign-toplevel-management`.

- [Mango Layout](Widgets-Mango-Layout) is MangoWC only.
- Miracle WM and Scroll use the Sway (i3-IPC) backend.
- Compositors without a native integration fall back to the generic backend if they support the protocols above. The taskbar has no workspace separators there and window order might be off. Smart auto-hide and window icons in the workspaces widget aren't available.
- On other compositors, everything except these widgets works.
