# Brand Styles

I use this repository for reusable CSS themes, typography, components, and layout utilities. The [interactive style guide](brand-guidelines/style-guide.html) demonstrates the supported stylesheet, [brand-reference.css](brand-reference.css), with theme controls and a simulated chat.

## Usage

Link the stylesheet from your HTML, adjusting the relative path for your project:

```html
<link rel="stylesheet" href="brand-reference.css">

<button class="btn btn-primary">Primary Button</button>
```

No build step or package installation is required. Open `brand-guidelines/style-guide.html` in a browser to try the demo. The chat echoes typed messages locally after a delay; it does not connect to a chat service.

Add or toggle these classes on the body element:

```javascript
document.body.classList.toggle('dark-theme');
document.body.classList.toggle('high-contrast');
document.body.classList.toggle('large-text');
```

Light is the default theme. Large text scales the stylesheet's type tokens by 20%, including headings and controls. Custom styles with independent font sizes need their own scaling rules. When building toggle buttons, keep their `aria-pressed` attributes synchronized with the active classes, as the demo does.

## Stylesheet Structure

Use one stylesheet system at a time. The systems overlap and are not interchangeable.

- **`brand-reference.css`**: Supported entry point for new integrations and the demo. Contains custom properties, themes, components, animations, layout, utilities, and accessibility helpers.
- **`index.css` and the other root modules**: Legacy Slate chat styles, retained for existing integrations. `index.css` imports `variables.css`, `base.css`, `layout.css`, `messages.css`, `forms.css`, `code.css`, `components.css`, `utilities.css`, `animations.css`, `themes.css`, and `responsive.css`.
- **`brand-guidelines/01-07-*.css`**: Earlier modular brand styles, retained for reference. The current demo does not load them.

See the [brand guidelines](brand-guidelines/README.md) for component examples and [project notes](PROJECT_PLAN.md) for cleanup decisions and verification limits. Compare selectors and tokens when migrating from legacy styles; some markup or overrides may need changes.

## Fonts and Current Limits

The stylesheet imports Inter and Playfair Display from Google Fonts. These are external third-party resources, not bundled font files; their licenses are separate from this repository's MIT license. Without a network connection, system fallback fonts are used.

Open Dyslexic, Open Sans, and Open Inclusive are named in optional font variables but are not loaded. The `.font-open-dyslexic` helper requires a separately supplied font; the demo omits that control.

The styles include focus indicators, screen-reader utilities, high contrast, and reduced-motion rules. These helpers do not establish WCAG conformance. Keyboard, screen-reader, contrast, zoom, and responsive testing remain necessary for each integration. There is no configured test runner, type check, or build pipeline.

## License

[MIT](LICENSE), copyright (c) 2025-2026 Luke Steuber.
