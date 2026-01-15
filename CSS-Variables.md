All CSS variables are set on `:root` and can be overridden in your `style.css`.

## Color Variables

### Background

| Variable | Description |
|----------|-------------|
| `--color-background-bar` | Bar background. Config: `[bar] background_color` |
| `--color-background-widget` | Widget/popover background. Config: `[widgets] background_color` |

### Foreground

| Variable | Description |
|----------|-------------|
| `--color-foreground-primary` | Primary text and icons |
| `--color-foreground-muted` | Secondary text (70% opacity) |
| `--color-foreground-subtle` | Tertiary text (40% opacity) |
| `--color-foreground-disabled` | Disabled controls |

### Accent

| Variable | Description |
|----------|-------------|
| `--color-accent-primary` | Primary accent (buttons, highlights). Config: `[theme] accent` |
| `--color-accent-subtle` | Hover backgrounds (20% accent) |
| `--color-accent-slider` | Slider fill color |
| `--color-accent-text` | Text on accent backgrounds |

### State

| Variable | Default | Description |
|----------|---------|-------------|
| `--color-state-success` | `#4a7a4a` | Success/positive. Config: `[theme.states] success` |
| `--color-state-warning` | `#e5c07b` | Warning/caution. Config: `[theme.states] warning` |
| `--color-state-urgent` | `#ff6b6b` | Error/critical. Config: `[theme.states] urgent` |

### Overlays & Borders

| Variable | Description |
|----------|-------------|
| `--color-card-overlay` | Base card overlay |
| `--color-card-overlay-hover` | Hover state |
| `--color-card-overlay-subtle` | Subtle highlight |
| `--color-card-overlay-strong` | Active/pressed state |
| `--color-border-subtle` | Subtle borders |
| `--color-row-background` | Row background |
| `--color-row-background-hover` | Row hover state |
| `--color-slider-track` | Unfilled slider track |

### Shadows

| Variable | Description |
|----------|-------------|
| `--shadow-soft` | Soft drop shadow (menus, popovers) |
| `--shadow-strong` | Stronger shadow (elevated surfaces) |

---

## Size Variables

All sizes scale proportionally from `bar.size` in your config.

### Dimensions

| Variable | Description |
|----------|-------------|
| `--bar-height` | Bar height |
| `--bar-padding` | Padding around bar |
| `--widget-height` | Widget height |
| `--widget-padding-x` | Widget horizontal padding |
| `--widget-padding-y` | Widget vertical padding |
| `--widget-opacity` | Widget background opacity. Config: `[widgets] background_opacity` |

### Spacing

| Variable | Description |
|----------|-------------|
| `--spacing-internal` | Internal element spacing |
| `--spacing-widget-edge` | Widget content edge padding |
| `--spacing-widget-gap` | Gap between widget children |

### Border Radii

| Variable | Description |
|----------|-------------|
| `--radius-bar` | Bar corner radius |
| `--radius-widget` | Widget corner radius |
| `--radius-surface` | Popover/menu corner radius |
| `--radius-pill` | Small pill shapes |

---

## Typography Variables

| Variable | Description |
|----------|-------------|
| `--font-family` | Font stack. Config: `[theme.typography] font_family` |
| `--font-size` | Base font size |
| `--font-size-lg` | Large (1.1em) - headings |
| `--font-size-base` | Base (1.0em) - primary content |
| `--font-size-md` | Medium (0.9em) - row titles |
| `--font-size-sm` | Small (0.85em) - secondary text |
| `--font-size-xs` | Extra small (0.7em) - timestamps |

---

## Icon Variables

| Variable | Description |
|----------|-------------|
| `--icon-size` | Standard icon size |
| `--pixmap-icon-size` | System tray icon size |

---

## Structural Classes

General classes for bar structure. Widget-specific classes are documented in [Widgets](Widgets).

### Bar

| Class | Description |
|-------|-------------|
| `.bar` | Main bar container |
| `.bar-section--left` | Left section |
| `.bar-section--center` | Center section |
| `.bar-section--right` | Right section |
| `.bar-section--center-left` | Center-left (notch mode) |
| `.bar-section--center-right` | Center-right (notch mode) |
| `.notch-spacer` | Notch spacer element |

### Widgets

| Class | Description |
|-------|-------------|
| `.widget` | Widget container |
| `.content` | Widget inner content box |
| `.widget-group` | Grouped widgets container |

### Buttons

| Class | Description |
|-------|-------------|
| `.vp-btn-reset` | Reset button (strips GTK chrome) |
| `.vp-btn-compact` | Compact button (icon-only) |
| `.vp-btn-accent` | Accent button (filled) |
| `.vp-btn-card` | Card button (subtle background) |
| `.vp-btn-link` | Link button (text only) |
| `.vp-btn-ghost` | Ghost button (transparent) |

### Cards & Rows

| Class | Description |
|-------|-------------|
| `.vp-card` | Card container |
| `.vp-row` | Row container |

### Text Colors

| Class | Description |
|-------|-------------|
| `.vp-primary` | Primary foreground |
| `.vp-muted` | Muted foreground |
| `.vp-accent` | Accent color |
| `.vp-error` | Error/urgent color |

### Surfaces

| Class | Description |
|-------|-------------|
| `.vp-surface-popover` | Popover surface |
| `.widget-menu` | Widget menu popover |

### Quick Settings

Toggle cards and slider rows in the quick settings popover have per-element classes for granular styling.

**Toggle cards:**

| Class | Description |
|-------|-------------|
| `.qs-wifi` | Wi-Fi toggle card |
| `.qs-bluetooth` | Bluetooth toggle card |
| `.qs-vpn` | VPN toggle card |
| `.qs-updates` | Updates toggle card |
| `.qs-idle-inhibitor` | Idle inhibitor toggle card |

**Slider rows:**

| Class | Description |
|-------|-------------|
| `.qs-audio-output` | Audio output slider row |
| `.qs-audio-mic` | Microphone input slider row |
| `.qs-brightness` | Brightness slider row |
