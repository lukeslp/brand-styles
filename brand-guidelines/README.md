# Brand Guidelines

I use these guidelines to document the CSS themes and components in this repository. The [interactive style guide](style-guide.html) loads [brand-reference.css](../brand-reference.css), the supported entry point for new integrations.

## Implementation

No build step is required. Open `style-guide.html` in a browser, or include the supported stylesheet from your own HTML:

```html
<!-- Example path from an HTML file at the repository root -->
<link rel="stylesheet" href="brand-reference.css">

<button class="btn btn-primary">Primary Button</button>

<div class="card">
  <div class="card-header">
    <h2 class="card-title">Card Title</h2>
  </div>
  <div class="card-body">
    <p>Card content goes here.</p>
  </div>
</div>
```

Adjust the path for your page's location. Do not also load the numbered files or the root `index.css`: those are legacy systems with overlapping selectors and different tokens.

## Color System and Themes

The supported stylesheet defines a blue primary palette, neutral backgrounds, feedback colors, and CSS custom properties for theme overrides. Light is the default. Add classes to the body for dark, high-contrast, or large-text styles:

```html
<body class="dark-theme large-text">
```

```javascript
document.body.classList.toggle('dark-theme');
document.body.classList.toggle('high-contrast');
document.body.classList.toggle('large-text');
```

The demo's buttons expose their current state through `aria-pressed`. Large text increases the stylesheet's type tokens by 20% so headings, body text, and controls grow together. Independently sized text in an integration needs its own scaling rules.

## Typography

- **Body**: Inter with system sans-serif fallbacks.
- **Headings**: Playfair Display with Georgia and serif fallbacks.
- **Code**: SFMono-Regular, Consolas, Liberation Mono, Menlo, or the system monospace font.
- **Type scale**: A 1.2 ratio with weight, line-height, alignment, and decoration utilities.

Inter and Playfair Display are imported from Google Fonts. They are external third-party fonts, not vendored files, and retain their own licenses. Offline viewing uses fallback fonts.

Open Sans, Open Inclusive, and Open Dyslexic appear in optional font variables but are not loaded by this repository. To use `.font-open-dyslexic`, supply the font separately under its own license. The demo has no Open Dyslexic toggle because it cannot provide that font as shipped.

## Components, Layout, and Utilities

The supported stylesheet includes:

- **Buttons**: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-text`, `.btn-sm`, and `.btn-lg`.
- **Cards**: `.card`, `.card-header`, `.card-title`, `.card-body`, and `.card-footer`.
- **Forms**: `.form-group`, `.form-label`, `.form-input`, `.form-textarea`, and `.form-select`.
- **Layout**: `.container`, `.row`, and `.col-*` grid classes with responsive breakpoints.
- **Utilities**: Spacing, display, flexbox, text, and color helpers.
- **Motion**: Fade, slide, pulse, bounce, typing indicators, and rainbow effects, with reduced-motion rules.

Use semantic HTML and provide names, labels, and interaction states in your markup. CSS cannot add those semantics. The demo chat is a local echo simulation, not a messaging backend.

## Accessibility and Limits

The stylesheet provides `.sr-only`, `.skip-link`, focus indicators, high contrast, larger type, and reduced-motion styles. These are implementation helpers, not a claim of WCAG conformance. Test keyboard navigation, assistive technology, contrast, zoom/reflow, and theme combinations in your application. No automated accessibility suite or performance benchmark is configured here.

## Legacy Module Reference

These numbered stylesheets are preserved for reference and existing integrations. The demo does not load them, and fixes to `brand-reference.css` do not automatically update them.

| File | Original scope |
| --- | --- |
| `01-color-system.css` | Palette, theme variables, and theme switch styles |
| `02-typography.css` | Type scale, font helpers, and text utilities |
| `03-animations.css` | Keyframes, transitions, and motion utilities |
| `04-components.css` | Buttons, cards, messages, and forms |
| `05-layout.css` | Containers, grid, spacing, and chat layout |
| `06-utilities.css` | Color, border, display, and other utility classes |
| `07-accessibility.css` | Focus, skip links, screen-reader, and preference styles |

The root `index.css` and its imports are a separate legacy Slate chat system. For migration, compare the classes and variables your page uses against `brand-reference.css`; compatibility is not guaranteed.

## License

Repository CSS, demo, and documentation: [MIT](../LICENSE), copyright (c) 2025-2026 Luke Steuber. External fonts retain their own licenses.
