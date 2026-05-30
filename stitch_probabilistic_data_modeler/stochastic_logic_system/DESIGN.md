---
name: Stochastic Logic System
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#c7c4d7'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#908fa0'
  outline-variant: '#464554'
  surface-tint: '#c0c1ff'
  primary: '#c0c1ff'
  on-primary: '#1000a9'
  primary-container: '#8083ff'
  on-primary-container: '#0d0096'
  inverse-primary: '#494bd6'
  secondary: '#4edea3'
  on-secondary: '#003824'
  secondary-container: '#00a572'
  on-secondary-container: '#00311f'
  tertiary: '#ffb95f'
  on-tertiary: '#472a00'
  tertiary-container: '#ca8100'
  on-tertiary-container: '#3e2400'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  mono-data-lg:
    fontFamily: JetBrains Mono
    fontSize: 20px
    fontWeight: '500'
    lineHeight: 28px
  mono-data-sm:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin: 32px
  panel-padding: 20px
---

## Brand & Style

The design system is engineered for high-stakes mathematical modeling and data analysis. It prioritizes **precision, technical authority, and cognitive clarity**. The visual language is "Engineer-Grade"—a blend of **Minimalism** and **Glassmorphism** that eliminates decorative distractions in favor of functional density.

The aesthetic utilizes deep, architectural layers to organize complex information. The default dark mode reduces eye strain during long analytical sessions, while the "glass" control surfaces provide a sense of modern, high-fidelity depth. This system is designed to feel like a high-performance instrument: responsive, exact, and sophisticated.

## Colors

The palette is anchored by a deep **Slate/Navy (#0F172A)** base, providing a high-contrast foundation for data visualizations. 

- **Vibrant Indigo (#6366F1)**: Used for primary data series, active UI states, and main probability curves.
- **Emerald (#10B981)**: Used for success states, secondary data series, and shaded "under-the-curve" regions.
- **Amber (#F59E0B)**: Reserved for highlights, warning states, or specific delta changes in model parameters.
- **Glass Surfaces**: Utilize a semi-transparent Slate tint with a 1px border of `rgba(255, 255, 255, 0.1)` to create "engineer-grade" depth without heavy shadows.

## Typography

This design system employs a dual-font strategy to separate UI narrative from raw data.

1.  **Inter (Sans-Serif)**: Handles all structural UI elements, titles, and descriptive text. It is chosen for its exceptional legibility and neutral, professional tone.
2.  **JetBrains Mono (Monospace)**: Dedicated strictly to numerical outputs, mathematical formulas, and coordinate values on axes. This ensures that numbers align vertically in tables and charts, facilitating rapid comparison of probability values.

**Usage Note**: Use `label-caps` for table headers and chart axes to create a distinct hierarchy against the data points.

## Layout & Spacing

The layout utilizes a **Fixed Grid** system for the main analytical dashboard to ensure that complex charts do not distort at extreme widths. 

- **Grid**: 12-column system with a 1440px max-width for desktop.
- **Rhythm**: An 8px base scaling system (4px for tight increments).
- **Control Panels**: Situated in a 3-column side rail (left or right) using a glassmorphic background to separate "Parameters" from the "Visualization" area.
- **Responsive**: On tablet, the side rail collapses into a bottom-sheet; on mobile, charts occupy the full viewport width with scrollable parameter cards below.

## Elevation & Depth

Hierarchy is established through **Tonal Layering** and **Glassmorphism** rather than traditional drop shadows.

1.  **Level 0 (Base)**: The #0F172A background.
2.  **Level 1 (Panels)**: Semi-transparent glass (`rgba(30, 41, 59, 0.7)`) with a 12px backdrop blur. This layer is used for control cards and sidebar containers.
3.  **Level 2 (Popovers/Tooltips)**: Darker, more opaque navy with a crisp 1px stroke of Primary Indigo to highlight focus.

**Borders**: Use thin, 1px high-contrast strokes for data containers to maintain a "blueprint" feel. Avoid soft, diffused shadows.

## Shapes

The design system uses **Soft (0.25rem)** roundedness to maintain a technical, precise appearance.

- **Standard Elements**: 4px radius (inputs, small buttons).
- **Cards/Containers**: 8px radius (rounded-lg).
- **Interactive Nodes**: For graph handles or slider thumbs, use perfect circles to indicate touch/drag points.

The goal is to avoid the "consumer-friendly" look of pill shapes (unless for specific toggle states) in favor of a more structured, architectural geometry.

## Components

### Data Visualization (Graphs)
- **Axes**: 1px Slate-700 lines with JetBrains Mono labels.
- **Probability Regions**: Use a 20% opacity fill of the primary/secondary color, bounded by a 2px solid line of the same color.
- **Grid Lines**: Dotted or extremely faint solid lines (`rgba(255, 255, 255, 0.05)`).

### Interactive Controls
- **Glass Cards**: Control panels for "Normal Distribution" or "Piecewise" parameters should have a frosted effect to allow the background grid to peek through.
- **Sleek Toggles**: A minimalist track with a high-contrast Indigo thumb for active states.
- **Sliders**: The track should be a thin 2px line; the thumb should be a larger, 16px circle with a subtle glow when hovered.

### Form Inputs
- **Engineering Inputs**: Compact, mono-spaced font inside. Use "unit labels" (e.g., µ, σ, x) as prefix icons inside the input field.
- **Buttons**: Primary buttons are solid Indigo with white text; secondary buttons are "Ghost" style with a 1px stroke.

### Specialized Components
- **Formula Display**: A dedicated container using LaTeX formatting to show the current PDF (Probability Density Function) being modeled.