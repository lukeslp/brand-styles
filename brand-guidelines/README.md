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
7. [Accessibility](#accessibility)
8. [Themes](#themes)
9. [Implementation](#implementation)

## Color System

The color system is defined in `01-color-system.css` and establishes the foundational palette for the brand:

- **Primary Colors**: Blue-based palette with light and dark variations
- **Neutral Colors**: Warm off-white backgrounds with carefully selected text colors for readability
- **Feedback Colors**: Distinct colors for success, error, warning, and informational states
- **Theme Variations**: Light theme (default) and dark theme with enhanced rainbow gradient effects
- **Accessibility**: High contrast theme for users with visual impairments
- **Theme Toggle**: Customizable theme switching functionality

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

**Alternative Font Options**: In addition to the base fonts, you can opt for:
  - **Open Sans**: A versatile and modern sans-serif font available via Google Fonts.
  - **Open Inclusive**: Designed to be inclusive and accessible.
  - **Open Dyslexic**: A dyslexia-friendly font enhancing readability.

To include these fonts, add links similar to:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Open+Sans&display=swap">
<!-- For Open Inclusive and Open Dyslexic, follow the provider's instructions -->
```

- **Type Scale**: A modular scale with 1.2 ratio for consistent size hierarchy
- **Font Weights**: Light (300), Regular (400), Medium (500), Semibold (600), Bold (700)
- **Line Heights**: Different values for headings, body text, and extended reading
- **Text Utilities**: Classes for text alignment, transformation, decoration, etc.
- **Responsive Adjustments**: Type scale adapts to different screen sizes
- **Theme-Specific Adjustments**: Typography weight and contrast adjustments for dark and high-contrast themes

## Animations

Animations (`03-animations.css`) bring life to the interface with thoughtful motion:

- **Keyframe Animations**: Fade, slide, scale, pulse, bounce, and more
- **Timing Functions**: Custom cubic-bezier curves for natural motion
- **Utility Classes**: Ready-to-use animation classes for common needs
- **Themed Animations**: Special effects for dark theme, including glows and gradients
- **Rainbow Gradients**: Signature rainbow border animation for UI elements
- **Input Focus Effects**: Enhanced focus animations for the dark theme
- **Accessibility**: Respects user preferences for reduced motion

The rainbow gradient animations are a signature brand element, particularly in the dark theme, providing a subtle but distinctive visual identity.

## Components

Components (`04-components.css`) define the styling for UI elements:

- **Buttons**: Primary, secondary, and text variants with multiple sizes
- **Cards**: Flexible content containers with headers, bodies, and footers
- **Messages**: User and AI message containers with metadata and rich content
- **Form Elements**: Inputs, textareas, checkboxes, radios, and selects
- **Themed Variants**: Enhanced component styling for dark theme
- **Focus States**: Consistent focus styling with theme-specific enhancements
- **Accessibility**: Proper ARIA attributes and keyboard navigation support

Each component is built with accessibility in mind, with proper focus states, hover effects, and semantic structure.

## Layout System

The layout system (`05-layout.css`) provides structure and spacing:

- **Container Sizes**: Responsive containers with predefined widths
- **Grid System**: Flexible 12-column grid with responsive breakpoints
- **Spacing Scale**: Consistent spacing values from extra small to 3x large
- **Flexbox Utilities**: Helper classes for flexible layouts
- **CSS Grid**: Modern grid layout utilities
- **Z-index Management**: Organized stacking context for overlapping elements
- **Chat Layout**: Specialized layout for chat interface components
- **Responsive Breakpoints**: Media queries for adapting layouts to different screen sizes

## Utilities

Utility classes (`06-utilities.css`) provide atomic styling options:

- **Color Utilities**: Text and background color helpers
- **Border Utilities**: Border styles, widths, colors, and radius options
- **Shadow Utilities**: Box shadow variations for depth
- **Spacing Utilities**: Margin and padding helpers at all standard sizes
- **Display Utilities**: Control element display properties
- **Flex and Grid Utilities**: Layout control helpers
- **Typography Utilities**: Text styling helpers
- **Gradient Utilities**: Pre-defined gradient classes
- **Opacity and Visibility**: Control element transparency
- **Accessibility Utilities**: Screen reader text, focus styles, and more

## Accessibility

Accessibility (`07-accessibility.css`) ensures our products are usable by everyone:

- **Screen Reader Utilities**: Classes to make content accessible to screen readers
- **Focus Styles**: Enhanced focus indicators for keyboard navigation
- **Skip Links**: Allow keyboard users to skip to main content
- **Reduced Motion**: Respect user preferences for reduced animations
- **High Contrast Theme**: Enhanced visibility for users with visual impairments
- **Large Text Theme**: Increased text size for better readability
- **Keyboard Navigation**: Improved experience for keyboard-only users
- **ARIA Support**: Styling for proper ARIA attributes
- **Color Contrast**: Utilities to ensure text legibility
- **Print Accessibility**: Optimized styling for printed content

Accessibility is a fundamental principle that's integrated throughout all aspects of the design system.

## Themes

The brand supports multiple themes:

- **Light Theme (Default)**: Clean, warm off-white backgrounds with blue accents
- **Dark Theme**: Deep dark backgrounds with enhanced blue accents and rainbow gradient effects
- **High Contrast Theme**: Maximized contrast for users with visual impairments
- **Large Text Theme**: Increased text size for improved readability

To switch themes, add the appropriate class to the body element:
- Light theme: default (no class needed)
- Dark theme: `<body class="dark-theme">`
- High contrast: `<body class="high-contrast">`
- Large text: `<body class="large-text">`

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
<link rel="stylesheet" href="brand-guidelines/07-accessibility.css">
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

### Theme Toggle UI

To add a visual theme toggle switch:

```html
<div class="theme-toggle">
  <span>Light</span>
  <label class="theme-switch">
    <input type="checkbox" id="themeToggle">
    <span class="slider"></span>
  </label>
  <span>Dark</span>
</div>

<script>
  const themeToggle = document.getElementById('themeToggle');
  
  // Initialize toggle state based on current theme
  themeToggle.checked = document.body.classList.contains('dark-theme');
  
  // Listen for changes
  themeToggle.addEventListener('change', function() {
    toggleDarkTheme();
  });
</script>
```

### Applying Alternative Fonts

To apply alternative fonts for accessibility:

1. Include the required font files:

```html
<!-- Include Open Sans -->
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@300;400;600;700&display=swap">

<!-- For Open Dyslexic, you may need to host the font files yourself or use a service that provides them -->
<link rel="stylesheet" href="path/to/opendyslexic.css">
```

2. Apply the font using either utility classes or body classes:

```html
<!-- Option 1: Apply to specific elements using utility classes -->
<div class="font-open-sans">
  This text uses Open Sans.
</div>

<p class="font-open-dyslexic">
  This paragraph uses Open Dyslexic for better readability.
</p>

<!-- Option 2: Apply site-wide using body classes -->
<body class="font-open-sans">
  <!-- All text will use Open Sans by default -->
</body>

<body class="font-open-dyslexic">
  <!-- All text will use Open Dyslexic with enhanced spacing -->
</body>
```

3. JavaScript for font preference toggle:

```javascript
function setFontPreference(fontFamily) {
  // Remove existing font classes
  document.body.classList.remove('font-open-sans', 'font-open-inclusive', 'font-open-dyslexic');
  
  // Add selected font class
  if (fontFamily) {
    document.body.classList.add(`font-${fontFamily}`);
    // Optional: save preference to localStorage
    localStorage.setItem('fontPreference', fontFamily);
  }
}

// Apply saved font preference on page load
function applyFontPreference() {
  const savedFont = localStorage.getItem('fontPreference');
  if (savedFont) {
    setFontPreference(savedFont);
  }
}

// Call on page load
applyFontPreference();
```

### Responsive Design

The brand guidelines include responsive design at multiple breakpoints:

- Small (sm): 576px and up
- Medium (md): 768px and up
- Large (lg): 992px and up
- Extra Large (xl): 1200px and up
- Extra Extra Large (xxl): 1400px and up

Use the responsive classes with these breakpoints to create layouts that work across all devices.

### Accessibility Implementation

Ensure your implementation follows these accessibility best practices:

1. Use semantic HTML elements (`<button>`, `<nav>`, `<header>`, etc.)
2. Include proper ARIA attributes where needed
3. Ensure all interactive elements are keyboard accessible
4. Test with screen readers
5. Add skip links for keyboard navigation
6. Include the keyboard navigation detection script

## Version History

- **1.0.0** - Initial brand guidelines
- **1.1.0** - Added dark theme with rainbow gradient effects
- **1.2.0** - Enhanced accessibility with high contrast theme
- **1.3.0** - Added dedicated accessibility stylesheet and keyboard navigation utilities 