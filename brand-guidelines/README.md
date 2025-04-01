# Brand Guidelines

## Introduction

This brand guidelines documentation contains all the CSS styles, color schemes, typography, animations, and design components that define the visual identity of our products. These guidelines are designed to create a consistent, accessible, and engaging user experience across all platforms and devices.

## Table of Contents

1. [Color System](#color-system)
2. [Typography](#typography)
3. [Animations](#animations)
4. [Components](#components)
5. [Layout System](#layout-system)
6. [Utilities](#utilities)
7. [Themes](#themes)
8. [Accessibility](#accessibility)
9. [Implementation](#implementation)

## Color System

The color system is defined in `01-color-system.css` and establishes the foundational palette for the brand:

- **Primary Colors**: Blue-based palette with light and dark variations
- **Neutral Colors**: Warm off-white backgrounds with carefully selected text colors for readability
- **Feedback Colors**: Distinct colors for success, error, warning, and informational states
- **Theme Variations**: Light theme (default) and dark theme with enhanced rainbow gradient effects
- **Accessibility**: High contrast theme for users with visual impairments

Our color system follows these principles:

- Consistent use of CSS variables for easy theming
- Sufficient contrast ratios for accessibility
- Thoughtful color combinations that convey meaning
- Gradient palettes for enhanced visual interest

## Typography

Typography (`02-typography.css`) establishes the textual presentation of the brand:

- **Font Families**: 
  - Base font: 'Inter' for UI and body text
  - Display font: 'Playfair Display' for headings
  - Monospace font: 'SFMono-Regular' for code blocks

- **Type Scale**: A modular scale with 1.2 ratio for consistent size hierarchy
- **Font Weights**: Light (300), Regular (400), Medium (500), Semibold (600), Bold (700)
- **Line Heights**: Different values for headings, body text, and extended reading
- **Responsive Adjustments**: Type scale adapts to different screen sizes

## Animations

Animations (`03-animations.css`) bring life to the interface with thoughtful motion:

- **Keyframe Animations**: Fade, slide, scale, pulse, bounce, and more
- **Timing Functions**: Custom cubic-bezier curves for natural motion
- **Utility Classes**: Ready-to-use animation classes for common needs
- **Themed Animations**: Special effects for dark theme, including glows and gradients
- **Accessibility**: Respects user preferences for reduced motion

The rainbow gradient animations are a signature brand element, particularly in the dark theme, providing a subtle but distinctive visual identity.

## Components

Components (`04-components.css`) define the styling for UI elements:

- **Buttons**: Primary, secondary, and text variants with multiple sizes
- **Cards**: Flexible content containers with headers, bodies, and footers
- **Messages**: User and AI message containers with metadata and rich content
- **Form Elements**: Inputs, textareas, checkboxes, radios, and selects
- **Themed Variants**: Enhanced component styling for dark theme

Each component is built with accessibility in mind, with proper focus states, hover effects, and semantic structure.

## Layout System

The layout system (`05-layout.css`) provides structure and spacing:

- **Container Sizes**: Responsive containers with predefined widths
- **Grid System**: Flexible 12-column grid with responsive breakpoints
- **Spacing Scale**: Consistent spacing values from extra small to 3x large
- **Flexbox Utilities**: Helper classes for flexible layouts
- **Z-index Management**: Organized stacking context for overlapping elements

## Utilities

Utility classes (`06-utilities.css`) provide atomic styling options:

- **Color Utilities**: Text and background color helpers
- **Border Utilities**: Border styles, widths, colors, and radius options
- **Shadow Utilities**: Box shadow variations for depth
- **Spacing Utilities**: Margin and padding helpers at all standard sizes
- **Accessibility Utilities**: Screen reader text, focus styles, and more

## Themes

The brand supports multiple themes:

- **Light Theme (Default)**: Clean, warm off-white backgrounds with blue accents
- **Dark Theme**: Deep dark backgrounds with enhanced blue accents and rainbow gradient effects
- **High Contrast Theme**: Maximized contrast for users with visual impairments

To switch themes, add the appropriate class to the body element:
- Light theme: default (no class needed)
- Dark theme: `<body class="dark-theme">`
- High contrast: `<body class="high-contrast">`

## Accessibility

Accessibility is a core principle of these brand guidelines:

- **Color Contrast**: All color combinations meet WCAG AA standards
- **Keyboard Navigation**: All interactive elements are keyboard accessible
- **Screen Reader Support**: Semantic HTML with appropriate ARIA attributes
- **Reduced Motion**: Animations can be disabled based on user preferences
- **Focus Indicators**: Clear visual focus states for keyboard users

## Implementation

### Basic Setup

1. Import all CSS files in the following order:

```html
<link rel="stylesheet" href="brand-guidelines/01-color-system.css">
<link rel="stylesheet" href="brand-guidelines/02-typography.css">
<link rel="stylesheet" href="brand-guidelines/03-animations.css">
<link rel="stylesheet" href="brand-guidelines/04-components.css">
<link rel="stylesheet" href="brand-guidelines/05-layout.css">
<link rel="stylesheet" href="brand-guidelines/06-utilities.css">
```

2. Add the required fonts to your HTML:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;500;600&display=swap">
```

3. Use semantic HTML with appropriate classes:

```html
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

### Theme Switching

To implement theme switching:

```javascript
// Toggle dark theme
function toggleDarkTheme() {
  document.body.classList.toggle('dark-theme');
  // Optional: save preference to localStorage
  localStorage.setItem('theme', document.body.classList.contains('dark-theme') ? 'dark' : 'light');
}

// Check for saved theme preference or system preference
function setInitialTheme() {
  const savedTheme = localStorage.getItem('theme');
  
  if (savedTheme === 'dark') {
    document.body.classList.add('dark-theme');
  } else if (savedTheme === null && window.matchMedia('(prefers-color-scheme: dark)').matches) {
    document.body.classList.add('dark-theme');
  }
}

// Call on page load
setInitialTheme();
```

### Responsive Design

The brand guidelines include responsive design at multiple breakpoints:

- Small (sm): 576px and up
- Medium (md): 768px and up
- Large (lg): 992px and up
- Extra Large (xl): 1200px and up
- Extra Extra Large (xxl): 1400px and up

Use the responsive classes with these breakpoints to create layouts that work across all devices.

## Version History

- **1.0.0** - Initial brand guidelines
- **1.1.0** - Added dark theme with rainbow gradient effects
- **1.2.0** - Enhanced accessibility with high contrast theme 