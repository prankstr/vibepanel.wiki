Theming options are spread across several config sections:

- `[theme]` - Global colors, accent, mode (auto/gtk/dark/light)
- `[bar]` - Bar background color and opacity, overrides global
- `[widgets]` - Widget background color and opacity, overrides global
- `[widgets.<name>]` - Per-widget background color, overrides global and `[widgets]`

See [Configuration](Configuration) for all options.

For more control a lot of things can be styled with CSS, place a `style.css` file in your config directory (`~/.config/vibepanel/`) and add some CSS. When you create `style.css` you have to restart the bar but after that all changes are live-reloaded.

## Styling Widgets with CSS

All widgets have CSS classes for their containers and labels that you can target:

```css
.clock {
    background-color: #1e1e2e;
    padding: 0px 40px
}

.clock-label {
    font-size: 20px;
    font-family: "JetBrains Mono";
    color: yellow;
}
```

See [Widgets](Widgets) for each widget's available CSS classes.

## Styling Popovers with CSS

Each widget's popover can be styled with the `.<widget>-popover` class:

```css
.clock-popover {
    background-color: #1e1e2e;
}
```

To style all popovers at once, use `.popover`:

```css
.popover {
    background-color: #1e1e2e;
    border-radius: 12px;
}
```

Popover background opacity can also be set in the config with `popover_background_opacity` under `[widgets]`. See [Configuration](Configuration) for details.

## CSS Variables

Override global theme values:

```css
:root {
    --color-accent-primary: #e06c75;
    --color-state-success: #98c379;
    --color-state-warning: #d19a66;
    --color-state-urgent: #e06c75;
}
```

See [CSS Variables](CSS-Variables) for the full reference.
