---
name: Engineering Deep-Dive
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#45474c'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#75777d'
  outline-variant: '#c5c6cd'
  surface-tint: '#545f73'
  primary: '#091426'
  on-primary: '#ffffff'
  primary-container: '#1e293b'
  on-primary-container: '#8590a6'
  inverse-primary: '#bcc7de'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#201100'
  on-tertiary: '#ffffff'
  tertiary-container: '#3c2300'
  on-tertiary-container: '#c88000'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e3fb'
  primary-fixed-dim: '#bcc7de'
  on-primary-fixed: '#111c2d'
  on-primary-fixed-variant: '#3c475a'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Source Serif Four
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 32px
  body-md:
    fontFamily: Source Serif Four
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  label-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
  code-block:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 24px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max-width: 720px
  gutter: 1.5rem
  section-gap: 4rem
  stack-sm: 0.5rem
  stack-md: 1rem
  stack-lg: 2rem
---

## Brand & Style
The brand personality is authoritative, intellectual, and precise. It is designed for senior engineers and technical decision-makers who value depth and clarity over flash. The visual direction follows a **Modern Corporate** aesthetic with a heavy leaning toward **Minimalism**.

The UI focuses on "Architecture as Art"—using structural lines, nodes, and geometric connectivity as subtle decorative motifs. The emotional response should be one of trust and focus, minimizing distractions to facilitate deep cognitive work and technical absorption.

## Colors
The palette is rooted in a professional "Deep Tech" foundation.
- **Primary (Slate Blue):** Used for typography, navigation, and structural elements to maintain a grounded, serious tone.
- **Accent (Logic Green):** Reserved for highlights, success states, and indicating system reconciliation or "active" logic paths.
- **Warning (Warning Amber):** Utilized sparingly for callouts, "watch out" sections, or contrasting notes.
- **Backgrounds:** A clean white (#ffffff) or ultra-light slate (#f8fafc) to maximize contrast for long-form reading.

## Typography
Typography is the core of this design system. 
- **Headings:** Hanken Grotesk provides a modern, high-tech sans-serif feel that remains readable at all sizes. 
- **Body:** Source Serif Four is chosen for its exceptional legibility in long-form technical content, reducing eye strain during deep dives.
- **Labels & Code:** Geist is used for metadata and code snippets to maintain a precise, developer-centric aesthetic.

## Layout & Spacing
This design system utilizes a **Fixed Grid** approach for the primary reading experience. The central content column is constrained to 720px to optimize line length for readability. 

- **Desktop:** Content is centered with generous side margins to prevent "width fatigue." 
- **Tablet/Mobile:** The layout transitions to a fluid model with 24px side gutters.
- **Vertical Rhythm:** A strict 8px baseline grid is used to ensure consistent spacing between paragraphs, headings, and code blocks.

## Elevation & Depth
Depth is communicated through **low-contrast outlines** and **ambient shadows**. Surfaces are largely flat to maintain a minimalist aesthetic, with elevation reserved for interactive or floating elements.

- **Cards & Code Blocks:** Use a 1px border (#e2e8f0) and a very soft, diffused shadow (y: 4px, blur: 12px, opacity: 0.05) to separate them from the primary background.
- **Overlays:** Modals or tooltips use a slightly more pronounced shadow to indicate hierarchy, but avoid high-contrast "pop" to keep the vibe sophisticated.

## Shapes
The shape language of this design system is **Soft**. A 0.25rem (4px) base radius is applied to buttons, input fields, and small UI components. Larger containers like code blocks or info-cards may scale up to 0.5rem (8px). This subtle rounding maintains a professional, engineered feel while avoiding the clinical harshness of sharp corners.

## Components
- **Code Blocks:** High-contrast background (#0f172a), Geist font, and syntax highlighting using a custom palette that incorporates Logic Green and Warning Amber. Include a "Copy" button in the top right.
- **Buttons:** Primary buttons are Slate Blue with white text; secondary buttons use a ghost style with a subtle Slate border.
- **Callout Cards:** Use a left-border accent (4px width). Info callouts use Logic Green; Warning callouts use Warning Amber. The background of the card should be a 5% opacity tint of the accent color.
- **Inline Links:** Heavy underline (2px) in Logic Green that transitions to a solid background on hover for high visibility without disrupting the reading flow.
- **Decorative Elements:** Use SVG patterns of connected nodes or "circuit paths" in a very light slate (#f1f5f9) in the margins or behind section headers to reinforce the "systems architecture" theme.