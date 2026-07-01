---
name: Curated Bridge
colors:
  surface: '#fbf9f9'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e3e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#303031'
  inverse-on-surface: '#f2f0f0'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#5d5f5d'
  on-secondary: '#ffffff'
  secondary-container: '#e2e3e1'
  on-secondary-container: '#636563'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#cca730'
  on-tertiary-container: '#4f3e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#e2e3e1'
  secondary-fixed-dim: '#c6c7c5'
  on-secondary-fixed: '#1a1c1b'
  on-secondary-fixed-variant: '#454746'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#fbf9f9'
  on-background: '#1b1c1c'
  surface-variant: '#e3e2e2'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 84px
    fontWeight: '700'
    lineHeight: 92px
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.1em
  mono-data:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 32px
  margin-mobile: 20px
  margin-desktop: 64px
  section-gap: 128px
---

## Brand & Style

The design system is anchored in the concept of the "Bridge"—a structural and metaphorical connection between historical heritage and contemporary expression. The brand personality is authoritative yet welcoming, mirroring the experience of walking through a high-end, light-filled gallery. 

The aesthetic follows a **Premium Editorial Minimalism** style. It leverages extreme whitespace to allow artwork to breathe, punctuated by sharp, intentional typography. The goal is to evoke the feeling of a physical art catalog: tactile, deliberate, and sophisticated. The UI disappears to prioritize the art, using "invisible" navigation and structural asymmetry to create a sense of discovery and expansion.

## Colors

The palette is intentionally restrained to act as a neutral canvas. 
- **Base:** The primary surface uses Ivory (#F9F9F7) rather than pure white to provide a warmer, more organic feel reminiscent of high-quality archival paper.
- **Ink:** All typography and structural elements use Charcoal (#1A1A1A) to ensure high legibility and a sharp, modern edge.
- **Accents:** While the system defaults to a Gold/Brass tertiary for UI states, the "Art Accent" is dynamic. In implementation, secondary accents should be programmatically extracted from the featured artwork to create a harmonious visual bridge between the interface and the content.
- **Status:** Use muted, low-saturation tones for functional feedback to avoid clashing with the artwork’s natural palette.

## Typography

The typography strategy relies on "Scale as Style."
- **Display Faces:** Montserrat is used in heavy weights and large scales for headlines, acting as a structural element of the layout. 
- **Body Text:** Inter provides a neutral, highly legible contrast to the expressive headlines. 
- **Technical Accents:** Geist is utilized for labels, dates, and cataloging data, providing a subtle "technical/curatorial" feel that mimics museum wall plaques.

Key instructions: 
- Use `display-lg` for hero sections, often overlapping image boundaries. 
- Use `label-caps` for section headers and breadcrumbs to maintain the editorial rhythm.
- Maintain tight tracking on large headlines and generous leading on body text.

## Layout & Spacing

This design system employs an **Asymmetric Fluid Grid**. 
- **The 12-Column Rule:** While based on a 12-column grid, elements should frequently break the grid or be offset (e.g., a 6-column image paired with a 4-column text block shifted 1 column over) to create a dynamic, magazine-like flow.
- **Vertical Rhythm:** Large vertical gaps (`section-gap`) are used to separate different "exhibitions" or content blocks, forcing the user to slow down and appreciate each item.
- **Responsive Behavior:** On mobile, the layout collapses into a single-column stack, but maintains high contrast by keeping image-to-text ratios high. Desktop layouts should maximize "negative space" on the left or right of the viewport to emphasize the premium nature of the content.

## Elevation & Depth

To maintain a flat, editorial feel, this design system avoids traditional drop shadows. Depth is achieved through **Tonal Layering and Sharp Overlaps**.

- **Level 0 (Base):** The Ivory (#F9F9F7) background.
- **Level 1 (Content):** Artwork images and text blocks.
- **Layering:** Use "Hard Overlaps" where text sits directly on top of images or secondary color blocks without shadows. 
- **Borders:** Use thin (1px) Charcoal borders only when necessary to define boundaries in dense information areas (like ticket pricing or schedule tables).
- **Glassmorphism:** Reserved strictly for the global navigation bar when scrolling over vibrant art, using a high-intensity backdrop blur (20px) and 80% opacity Ivory tint.

## Shapes

The shape language is **Strictly Geometric and Sharp**. 
- All buttons, images, and container cards must have 0px corner radius. This reinforces the "framed artwork" and "printed page" metaphor.
- Circles are permitted only for specific functional icons or decorative "stamp" elements to provide a singular point of organic contrast against the rigid rectangular grid.

## Components

### Buttons
Primary buttons are solid Charcoal rectangles with Ivory text in `label-caps`. Secondary buttons use a 1px Charcoal border (Ghost style). Hover states should invert colors instantly (no slow transitions) to mimic the precision of a high-end interface.

### Cards (Art Tiles)
Art tiles should be borderless. The image should take up 100% of the container width. Metadata (Title, Artist, Year) should be placed below the image using an asymmetric alignment—for example, the Title aligned left and the Year aligned right on the same line.

### Input Fields
Fields consist of a single bottom-border (1px Charcoal). Labels use `label-caps` and sit above the line. There are no background fills for inputs to keep the "paper" aesthetic.

### Lists & Navigation
Navigation links should have a "strike-through" or "underline" hover effect that appears instantly. Lists in the "Curator's Notes" or "Exhibition Details" sections should use large indentation rather than bullet points.

### The "Bridge" Element
A unique component consisting of a thin vertical or horizontal line that connects two disparate pieces of content (e.g., an image and its description), representing the "Bridge" theme of the museum.