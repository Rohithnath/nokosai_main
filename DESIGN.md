---
name: Obsidian Signal
colors:
  surface: '#121317'
  surface-dim: '#121317'
  surface-bright: '#38393d'
  surface-container-lowest: '#0d0e12'
  surface-container-low: '#1a1b1f'
  surface-container: '#1e1f23'
  surface-container-high: '#292a2e'
  surface-container-highest: '#343539'
  on-surface: '#e3e2e7'
  on-surface-variant: '#e7bcb9'
  inverse-surface: '#e3e2e7'
  inverse-on-surface: '#2f3034'
  outline: '#ae8785'
  outline-variant: '#5d3f3d'
  surface-tint: '#ffb3af'
  primary: '#ffb3af'
  on-primary: '#68000d'
  primary-container: '#ff5355'
  on-primary-container: '#5c000a'
  inverse-primary: '#bf0022'
  secondary: '#c6c7c4'
  on-secondary: '#2f312f'
  secondary-container: '#454745'
  on-secondary-container: '#b5b5b3'
  tertiary: '#c8c6c5'
  on-tertiary: '#313030'
  tertiary-container: '#929090'
  on-tertiary-container: '#2a2a29'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad7'
  primary-fixed-dim: '#ffb3af'
  on-primary-fixed: '#410005'
  on-primary-fixed-variant: '#930017'
  secondary-fixed: '#e2e3e0'
  secondary-fixed-dim: '#c6c7c4'
  on-secondary-fixed: '#1a1c1b'
  on-secondary-fixed-variant: '#454745'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474646'
  background: '#121317'
  on-background: '#e3e2e7'
  surface-variant: '#343539'
typography:
  display:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.03em
  display-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '500'
    lineHeight: 28px
    letterSpacing: '0'
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: '0'
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
    letterSpacing: 0.01em
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.04em
  label-sm:
    fontFamily: Inter
    fontSize: 10px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.06em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 3rem
  margin-mobile: 1.25rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system embodies high-contrast minimalism grounded in absolute functional precision. Built upon deep pitch black and sharp monochromatic typography, it harnesses surgical bursts of intense red to direct human attention with mathematical intent.

### Visual Identity & Movements
- **Hyper-Minimalism**: Negative space is not empty; it is structural. True black (`#000000`) acts as the infinite canvas.
- **Monolithic Grotesque Utility**: Information is delivered objectively without decorative artifacts.
- **Signal-Driven Focus**: Vivid kinetic energy is strictly concentrated into acute focal points, ensuring immediate visual clarity and zero visual fatigue.

## Colors

The palette is derived directly from strict architectural balance proportions:
- **VOID (`#000000`)**: Dominates ~70% of any composition. Acts as the primary screen background and foundational canvas.
- **ASH WHITE (`#F5F5F2`)**: Consumes ~20% of the surface. Used for primary typography, primary identity marks, structural borders, and key status rings.
- **SIGNAL RED (`#FF2D3D`)**: Reserved for <8% of the viewport. Serves exclusively as the single primary call-to-action, critical alert state, or singular focal shard.
- **SHARD PINK (`#FF6B75`)**: Subtle gradient terminals, interactive hover elevations, and controlled atmospheric glows.
- **DEEP RED (`#B8001A`)**: Pressed states, active down-press interaction, and high-intensity ambient drop glows.
- **GRAPHITE (`#141414`)**: Elevated surface container for cards, panels, module backgrounds, and secondary inputs.
- **SMOKE (`#8A8A8F`)**: Secondary metadata, captions, disabled borders, and inactive interface elements.

## Typography

Typography relies uniformly on **Inter** to maintain architectural neutrality and exceptional legibility across dense digital surfaces.

- **Display & Headlines**: Tightly tracked (`-0.03em` to `-0.01em`) to create a monolithic, assertive posture in `#F5F5F2`.
- **Body**: Neutral tracking, set at optimal leading ratios (`1.4` to `1.5`) for rapid parsing against pure black backgrounds.
- **Labels & Metas**: Elevated letter spacing (`+0.02em` to `+0.06em`) with medium to semi-bold weights, often rendered uppercase for tactical data readouts.

## Layout & Spacing

A disciplined 12-column mathematical grid governs desktop viewports, condensing to 8 columns on tablet and 4 columns on mobile devices.

### Rhythm & Composition
- **Density**: High information density paired with generous negative borders. Void black `#000000` cushions interface modules to eliminate visual friction.
- **Vertical Rhythm**: Built upon a strict 4px base increment (`0.25rem`). Component stacks adhere to exponential spacing increments (`space-sm` for inline controls, `space-md` for internal panel padding, `space-xl` for sectional breaks).
- **Responsive Adaptations**: Margins collapse from `3rem` on desktop down to `1.25rem` on mobile, maximizing usable area while retaining a clean frame around cards.

## Elevation & Depth

Depth is not achieved via traditional skeuomorphic dropshadows or heavy blurs, but through controlled luminescence and tonal contrast:

1. **Surface Base (Level 0)**: Pitch black (`#000000`).
2. **Elevated Panels (Level 1)**: Solid Graphite (`#141414`) bordered by crisp hairline strokes (`1px solid rgba(245, 245, 242, 0.08)`).
3. **Floating Overlays & Modals (Level 2)**: Graphite (`#141414`) with outer hairline border (`1px solid rgba(245, 245, 242, 0.16)`) and a subtle deep floor shadow: `0 16px 40px rgba(0, 0, 0, 0.8)`.
4. **Active Signal Accent (Focus/Highlight)**: An ambient chromatic aura utilizing Signal Red and Shard Pink: `0 0 24px rgba(255, 45, 61, 0.35)`.

## Shapes

The design system employs a **Soft (Level 1)** rounded geometry:
- Standard UI components, text inputs, chips, and small action controls carry `0.25rem` (4px) corner radii.
- Surface cards, modals, and container shells adopt `0.5rem` (8px).
- Structural indicator rings and circular badges remain fully rounded (`9999px`).

This balance ensures visual sharpness without the aggressive severity of raw 0px brutalism, maintaining an engineering-grade aesthetic.

## Components

### Buttons
- **Primary CTA**: Background `#FF2D3D` (Signal Red), text `#F5F5F2` (Ash White), border `none`. Hover state transitions to `#FF6B75` with a subtle glow `0 0 16px rgba(255, 45, 61, 0.4)`. Active state descends to `#B8001A`. Strictly limited to one per major screen view.
- **Secondary**: Background `#141414` (Graphite), border `1px solid rgba(245, 245, 242, 0.2)`, text `#F5F5F2`. Hover state shifts border to `#F5F5F2`.
- **Ghost/Tertiary**: Background transparent, text `#8A8A8F`. Hover state text `#F5F5F2`.

### Cards & Panels
- Background `#141414` (Graphite) framed by a 1px border `rgba(245, 245, 242, 0.08)`.
- Internal padding: `space-md` or `space-lg`. Corner radius: `0.5rem`.

### Input Fields
- Background `#000000`, border `1px solid rgba(245, 245, 242, 0.15)`, text `#F5F5F2`, placeholder `#8A8A8F`.
- Focus state: Border transitions to `#F5F5F2` with a `1px` inner halo; error state transitions border to `#FF2D3D`.

### Checkboxes & Radios
- Unchecked: `#000000` with `1px solid #8A8A8F`.
- Checked: Background `#FF2D3D`, border `#FF2D3D`, glyph `#F5F5F2`.

### Chips & Badges
- Background `rgba(245, 245, 242, 0.05)`, border `1px solid rgba(245, 245, 242, 0.1)`, text `#8A8A8F`.
- Signal Status Badge: Small 6px dot filled with `#FF2D3D` adjacent to Ash White label text.

### Lists
- Separator hairline: `1px solid rgba(245, 245, 242, 0.06)`. Hover state on interactive list rows subtly lifts the surface to `rgba(255, 255, 255, 0.03)`.