---
name: Apex Performance
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#383939'
  surface-container-lowest: '#0d0e0f'
  surface-container-low: '#1b1c1c'
  surface-container: '#1f2020'
  surface-container-high: '#292a2a'
  surface-container-highest: '#343535'
  on-surface: '#e3e2e2'
  on-surface-variant: '#cfc4c5'
  inverse-surface: '#e3e2e2'
  inverse-on-surface: '#303031'
  outline: '#988e90'
  outline-variant: '#4c4546'
  surface-tint: '#c6c6c6'
  primary: '#c6c6c6'
  on-primary: '#303030'
  primary-container: '#000000'
  on-primary-container: '#757575'
  inverse-primary: '#5e5e5e'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#c8c6c5'
  on-tertiary: '#313030'
  tertiary-container: '#000000'
  on-tertiary-container: '#767575'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#121414'
  on-background: '#e3e2e2'
  surface-variant: '#343535'
typography:
  display-lg:
    fontFamily: Archivo Narrow
    fontSize: 80px
    fontWeight: '700'
    lineHeight: 88px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Archivo Narrow
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Archivo Narrow
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Archivo Narrow
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-bold:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  stack-sm: 8px
  stack-md: 24px
  stack-lg: 48px
  section-gap: 120px
---

## Brand & Style

This design system embodies the spirit of elite athleticism: disciplined, high-velocity, and uncompromisingly premium. The aesthetic is rooted in **Minimalism** and **High-Contrast** principles, stripping away the non-essential to focus on performance data and product imagery. 

The UI should evoke the feeling of a high-end training facility or a precision-engineered piece of equipment. We utilize heavy whitespace to create a sense of scale and importance. Visual interest is driven not by decorative flourishes, but by structural geometry, dramatic type scaling, and subtle technical textures that reference performance materials like carbon fiber and breathable mesh. The target audience is the dedicated athlete who demands clarity and speed from their digital tools.

## Colors

The palette is strictly monochrome to maintain a high-performance, premium feel. 

- **Primary Black (#000000):** The foundation of the dark mode experience. Used for backgrounds and primary containers to create infinite depth.
- **Pure White (#FFFFFF):** Used exclusively for high-impact typography, primary actions, and critical data points.
- **Technical Grays:** #1A1A1A (Carbon) is used for secondary containers; #333333 (Graphite) for borders and dividers.
- **Functional Accents:** While the core is monochrome, status indicators (success/error) should be highly desaturated or rendered in pure white with icon-based differentiation to maintain the aesthetic integrity.

## Typography

Typography is the primary driver of the brand's voice. We use **Archivo Narrow** for all headlines to achieve a condensed, assertive, and athletic look reminiscent of sports apparel branding. Bold weights and uppercase transformations are the default for any text that needs to command attention.

For body copy and functional labels, **Hanken Grotesk** provides a sharp, contemporary contrast. It offers superior legibility for technical specifications and performance data. 

**Instruction:**
- Use `display-lg` for hero sections with tight leading.
- Use `label-bold` for navigation and small headers to maintain a technical "blueprint" feel.
- Avoid italics; favor weight shifts to create emphasis.

## Layout & Spacing

The layout follows a **Fluid Grid** model with aggressive margins to focus the user's eye on the center of the experience.

- **Grid:** 12-column system for desktop, 4-column for mobile.
- **Dynamic Rhythm:** We utilize a base 4px unit, but prioritize large jumps in spacing (e.g., 48px to 120px) to create a premium, editorial feel. 
- **The "Power Margin":** Desktop layouts should maintain a 64px minimum outer margin to frame the content as a gallery piece.
- **Alignment:** Strictly left-aligned or centered headlines. Avoid justified text. Components should feel "locked" into the grid with no soft padding offsets.

## Elevation & Depth

In this design system, depth is not created with shadows, but through **Tonal Layering** and **High-Contrast Outlines**.

- **Surface Tiers:** The background is pure black (#000000). Interactive or elevated cards use a slightly lighter "Carbon" gray (#1A1A1A).
- **Hard Edges:** No blurs are permitted. All depth is structural. 
- **Borders:** Use 1px solid white borders for primary buttons and 1px "Graphite" (#333333) for secondary containers.
- **Mesh Texture:** Backgrounds for large sections may feature a subtle, repeating SVG mesh or carbon fiber pattern at 5% opacity to add tactile quality without sacrificing "clean" aesthetics.

## Shapes

The shape language is strictly **Sharp (0)**. 

Every UI element—from buttons and input fields to cards and images—must feature 90-degree corners. This reinforces the "precision engineering" narrative and aligns with the aggressive, high-performance nature of the brand. Rounded corners are prohibited as they soften the visual impact we aim to achieve.

## Components

### Buttons
- **Primary:** Pure white background, black uppercase bold text. No border. Sharp corners.
- **Secondary:** Transparent background, 1px white border, white uppercase text.
- **Interaction:** On hover, primary buttons invert to a white border with a black background.

### Input Fields
- **Default:** Transparent background with a 1px graphite (#333333) bottom border only. 
- **Focus:** Border color shifts to pure white. Labels use `label-bold` and sit above the line.

### Cards
- **Style:** Background #1A1A1A or #000000 with a 1px #333333 border. 
- **Image handling:** High-contrast photography, desaturated or black-and-white by default, shifting to full color on interaction.

### Chips & Tags
- **Style:** Small, sharp rectangles with a #333333 background and white `label-bold` text. Used for categories like "TRAINING," "RUNNING," or "ELITE."

### Progress Bars (Performance Meters)
- **Style:** 2px thin lines. The background track is #333333, and the active progress is pure white. No rounded caps on the ends.

### Lists
- Separated by 1px solid graphite dividers. High-density layout with generous horizontal padding.