---
name: Synthetic Logic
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
  on-surface-variant: '#bac9cc'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#849396'
  outline-variant: '#3b494c'
  surface-tint: '#00daf3'
  primary: '#c3f5ff'
  on-primary: '#00363d'
  primary-container: '#00e5ff'
  on-primary-container: '#00626e'
  inverse-primary: '#006875'
  secondary: '#f5fff5'
  on-secondary: '#003920'
  secondary-container: '#00ffa3'
  on-secondary-container: '#007146'
  tertiary: '#f2e9ff'
  on-tertiary: '#3c0090'
  tertiary-container: '#d9c8ff'
  on-tertiary-container: '#6c00f7'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#9cf0ff'
  primary-fixed-dim: '#00daf3'
  on-primary-fixed: '#001f24'
  on-primary-fixed-variant: '#004f58'
  secondary-fixed: '#52ffac'
  secondary-fixed-dim: '#00e290'
  on-secondary-fixed: '#002111'
  on-secondary-fixed-variant: '#005231'
  tertiary-fixed: '#e9ddff'
  tertiary-fixed-dim: '#d1bcff'
  on-tertiary-fixed: '#23005b'
  on-tertiary-fixed-variant: '#5700c9'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  headline-xl:
    fontFamily: JetBrains Mono
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: JetBrains Mono
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: JetBrains Mono
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: JetBrains Mono
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
  code-inline:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1440px
  gutter: 1.5rem
  margin-desktop: 2rem
  margin-mobile: 1rem
  stack-xs: 0.5rem
  stack-sm: 1rem
  stack-md: 2rem
  stack-lg: 4rem
---

## Brand & Style

The brand personality is technical, precise, and high-performance. It targets backend engineers, DevOps specialists, and infrastructure architects who value speed and reliability. The visual language evokes the feeling of a high-end command center—powerful, immersive, and uncompromisingly modern.

The design style utilizes **Glassmorphism** layered over a **High-Contrast Dark** foundation. It prioritizes clarity through structured information density while using vibrant accents to highlight key interactions and system states. The interface should feel like a premium developer tool: sophisticated, data-rich, and visually striking.

## Colors

The palette is rooted in a deep "Midnight Slate" spectrum. The background utilizes a very dark charcoal-slate to reduce eye strain during long sessions while providing a canvas for high-chroma accents.

- **Primary (Electric Blue):** Used for primary actions, active states, and critical paths.
- **Secondary (Vibrant Cyan):** Used for success states, growth metrics, and secondary highlights.
- **Tertiary (Neon Purple):** Used sparingly for specialized data visualizations or rare system events.
- **Neutral (Slate/Charcoal):** A range of greys with blue undertones to maintain a cohesive cool temperature across the UI.

## Typography

The typography strategy creates a clear distinction between "The Code" and "The Content." 

**JetBrains Mono** is the primary choice for headings and labels. Its monospaced nature signals a developer-first environment and provides an organized, rhythmic feel to page headers and status badges. **Geist** handles the heavy lifting for body copy and documentation, offering exceptional legibility and a neutral, modern tone that balances the distinctive monospace headings.

Maintain tight line heights for headings to keep the layout feeling compact and technical. Use `label-md` for metadata and technical specs to reinforce the IDE-inspired aesthetic.

## Layout & Spacing

This design system employs a **12-column fluid grid** for desktop, collapsing to 4 columns on mobile. 

The spacing rhythm is built on an 8px base unit. To reflect the density of technical dashboards, horizontal gutters are kept relatively tight (`1.5rem`), while vertical "stack" spacing is used generously to separate logical sections. Content should be contained within a maximum width of 1440px to ensure readability on ultra-wide monitors common in developer setups.

On mobile, margins reduce to `1rem` and glassmorphic elements should lose their external glow to maintain performance and focus on content clarity.

## Elevation & Depth

Depth is achieved through **Tonal Layering** and **Glassmorphism** rather than traditional shadows. 

1.  **Base Layer:** Solid `#0F172A` (Slate).
2.  **Surface Layer:** Semi-transparent charcoal (`rgba(30, 41, 59, 0.7)`) with a `12px` backdrop blur.
3.  **Border Treatment:** Elements feature a subtle 1px inner border (stroke) using a low-opacity version of the primary color. This simulates "etched glass" edges.
4.  **Interaction Glows:** Active elements (like primary buttons) emit a soft, diffused radial glow (`box-shadow: 0 0 20px rgba(0, 229, 255, 0.3)`).

Avoid heavy black shadows. Instead, use "ambient light" logic where the vibrancy of the primary color acts as the primary depth indicator.

## Shapes

The shape language is "Soft-Technical." Elements use `rounded-lg` (1rem) for standard components and `rounded-xl` (1.5rem) for main feature cards and large containers. 

This level of roundedness contrasts with the rigid, monospaced typography to prevent the UI from feeling too "brutalist" or cold. It makes the high-performance tool feel accessible and modern. Small elements like checkboxes and input fields should strictly follow the `rounded-md` (0.5rem) standard to maintain a crisp, functional appearance.

## Components

### Buttons
- **Primary:** Solid Electric Blue background with dark slate text. On hover, apply a `20px` cyan outer glow and scale slightly (1.02x). Use `rounded-xl`.
- **Secondary:** Transparent background with a 1px Electric Blue border. Text color is Electric Blue.

### Cards
- Use the glassmorphic style: `backdrop-filter: blur(16px)`, semi-transparent background, and a subtle top-to-bottom linear gradient (from `white/10%` to `white/0%`).
- Include a 1px "ghost" border to define edges against the dark background.

### Input Fields
- Dark, recessed background (`#020617`). 
- On focus, the border transitions from slate to Electric Blue, and a subtle blue inner glow is applied. 
- Use JetBrains Mono for placeholder text to maintain the technical vibe.

### Chips & Badges
- Small, pill-shaped (`rounded-full`) tags for status (e.g., "Deployed", "Building"). 
- Use high-contrast combinations: Deep green background with Secondary Cyan text for success; Deep red background with bright pink text for errors.

### Code Blocks
- Distinct containers with a darker-than-base background.
- Syntax highlighting should use the Primary, Secondary, and Tertiary palette colors for consistency.