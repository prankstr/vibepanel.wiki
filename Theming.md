Basic theming is done through `[theme]` config options. See [Configuration](Configuration#theme-config) for colors, opacity, accent, and mode settings.

For more control a lot of things can be styled with CSS, place a `style.css` file in your config directory (`~/.config/vibepanel/`) and add some CSS. When you create `style.css` you have to restart the bar but after that all changes are live-reloaded.

## Styling Widgets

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
