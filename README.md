# Slate CSS Architecture

This directory contains the CSS for the Slate chat application, providing a unified UX for multiple chat providers. The CSS has been structured to be modular, maintainable, and scalable.

## CSS Structure

The CSS is organized into modular files based on functionality:

1. **index.css** - Main file that imports all other CSS modules
2. **variables.css** - CSS custom properties (variables) for theming
3. **base.css** - Base element styling and accessibility
4. **layout.css** - Layout containers and structure
5. **messages.css** - Message styling and states
6. **forms.css** - Form elements and inputs
7. **code.css** - Code block styling
8. **components.css** - UI components like toasts
9. **utilities.css** - Utility classes for spacing, alignment, etc.
10. **animations.css** - Animations and transitions
11. **themes.css** - Theme variations (dark mode, provider-specific)
12. **responsive.css** - Media queries and responsive design

## How to Use

To use these styles in the application, simply import the `index.css` file, which will load all other modules:

```html
<link rel="stylesheet" href="css/index.css">
```

## Adding New Styles

When adding new styles:

1. Determine which module the styles belong to
2. Add styles to the appropriate file
3. Use existing CSS variables from `variables.css` when possible
4. For provider-specific styling, add to `themes.css`
5. For new components, consider adding a new file and importing it in `index.css`

## CSS Variables

The theme is controlled by CSS variables defined in `variables.css`. This allows easy theming and consistent styling throughout the application. To modify the theme:

- Edit the variables in `:root` for global changes
- Add classes to change variables for specific themes (like dark mode)

## Responsive Design

Responsive breakpoints are defined in `responsive.css` with the following structure:

- Mobile: `@media (max-width: 768px)`
- Small mobile: `@media (max-width: 480px)`
- High contrast: `@media (prefers-contrast: high)`
- Reduced motion: `@media (prefers-reduced-motion: reduce)`

## Accessibility

Accessibility features are implemented throughout the CSS with:

- High contrast mode support
- Reduced motion preferences
- Proper focus styles
- Screen reader utilities (`sr-only` class)
- Semantic layouts 