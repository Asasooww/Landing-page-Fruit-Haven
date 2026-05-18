---
name: Vibrant Harvest
colors:
  surface: '#fff8f1'
  surface-dim: '#dfd9d1'
  surface-bright: '#fff8f1'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f9f3eb'
  surface-container: '#f4ede5'
  surface-container-high: '#eee7df'
  surface-container-highest: '#e8e1da'
  on-surface: '#1e1b17'
  on-surface-variant: '#5b403f'
  inverse-surface: '#33302b'
  inverse-on-surface: '#f7f0e8'
  outline: '#906f6e'
  outline-variant: '#e4bdbc'
  surface-tint: '#bc0f2a'
  primary: '#b20024'
  on-primary: '#ffffff'
  primary-container: '#d62839'
  on-primary-container: '#fff2f1'
  inverse-primary: '#ffb3b1'
  secondary: '#286b34'
  on-secondary: '#ffffff'
  secondary-container: '#abf4ae'
  on-secondary-container: '#2e713a'
  tertiary: '#7a4f00'
  on-tertiary: '#ffffff'
  tertiary-container: '#9b6500'
  on-tertiary-container: '#fff3e9'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad8'
  primary-fixed-dim: '#ffb3b1'
  on-primary-fixed: '#410007'
  on-primary-fixed-variant: '#92001c'
  secondary-fixed: '#abf4ae'
  secondary-fixed-dim: '#90d794'
  on-secondary-fixed: '#002107'
  on-secondary-fixed-variant: '#07521f'
  tertiary-fixed: '#ffddb4'
  tertiary-fixed-dim: '#ffb955'
  on-tertiary-fixed: '#291800'
  on-tertiary-fixed-variant: '#633f00'
  background: '#fff8f1'
  on-background: '#1e1b17'
  surface-variant: '#e8e1da'
  red-dark: '#A81C29'
  red-light: '#F5E8EA'
  green-dark: '#2A5C32'
  green-light: '#EAF4EC'
  cream-mid: '#FAEBD7'
  cream-dark: '#F5ECD9'
  text-dark: '#1A1A1A'
  text-mid: '#444444'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 54px
    fontWeight: '900'
    lineHeight: '1.1'
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '900'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 42px
    fontWeight: '900'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Nunito Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.7'
  body-md:
    fontFamily: Nunito Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.7'
  body-sm:
    fontFamily: Nunito Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.6'
  label-lg:
    fontFamily: Nunito Sans
    fontSize: 14px
    fontWeight: '800'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Nunito Sans
    fontSize: 12px
    fontWeight: '800'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  button:
    fontFamily: Nunito Sans
    fontSize: 16px
    fontWeight: '800'
    lineHeight: '1.0'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  section-desktop: 72px
  section-mobile: 48px
  gutter: 24px
---

## Brand & Style

The design system is rooted in a **Modern Organic** aesthetic, blending the freshness of nature with the energy of a premium, fast-moving juice bar. The brand personality is playful, approachable, and unapologetically energetic, designed to make healthy choices feel like an indulgent treat.

The visual style leans into a refined **Glassmorphism** mixed with **Tactile** elements. We use high-contrast serif headings to provide an editorial, trustworthy foundation, while the rounded UI components and vibrant color pops ensure the experience remains friendly and accessible. The target audience values transparency, quality, and vitality. The UI should evoke a sense of "just-picked" freshness through subtle background blurs and soft, layered depth.

## Colors

This design system utilizes a high-saturation palette inspired by ripe fruits. 

- **Primary Red** is the driver for action and energy, used for key CTAs and pricing.
- **Secondary Green** provides the "organic" balance, used for status elements and lush background surfaces.
- **Tertiary Yellow** acts as a highlighter for ratings and urgency badges.
- **Neutral Cream** replaces standard whites to create a warmer, more appetizing canvas that feels premium rather than clinical.

Color modes are strictly light-based to maintain the "fresh" brand perception, utilizing `cream-dark` for subtle borders and `text-dark` for maximum legibility in editorial content.

## Typography

The typography system relies on a high-contrast pairing:
1. **Playfair Display** (Headings): Used for all brand storytelling and section titles. Its high-contrast strokes evoke quality and traditional craft.
2. **Nunito Sans** (Body/Labels): A rounded, friendly sans-serif that ensures high legibility and maintains the approachable brand voice.

**Scale & Hierarchy:**
- Headlines use tight line heights to maintain a "blocky," impactful editorial feel.
- Body text uses generous line-height (1.7) to ensure a comfortable reading experience on cream backgrounds.
- Labels and Tags are always set in uppercase with slight letter spacing to differentiate functional UI from narrative content.

## Layout & Spacing

This design system uses a **Fluid Grid** model with a 12-column layout for desktop and a single-column stack for mobile. 

**Grid Rhythm:**
- Desktop: 12 columns, 24px gutters, and 40px side margins.
- Mobile: 4 columns, 16px gutters, and 20px side margins.

**Spacing Philosophy:**
We employ an 8px base grid. Section spacing is generous to emphasize a "premium" feel and give fruit imagery room to breathe. Components within cards use tighter 16px (md) spacing, while larger layout blocks use 40px (xl) or 72px gaps to clearly define content transitions.

## Elevation & Depth

Visual hierarchy is established through **Tonal Layering** and **Soft Shadows**. 

1.  **Level 0 (Base):** The `cream` background serves as the foundation.
2.  **Level 1 (Cards):** Standard containers use a 2px `cream-dark` border or a very subtle `0 2px 12px rgba(0,0,0,0.06)` shadow.
3.  **Level 2 (Interaction):** On hover, cards and buttons lift using a more aggressive shadow: `0 12px 30px rgba(0,0,0,0.1)`. 
4.  **Glassmorphism:** For feature overlays or floating product cards, a `backdrop-filter: blur(10px)` is applied over semi-transparent `white` (0.8 opacity) to create a sense of light, airy depth.
5.  **Accent Depth:** Primary CTA buttons utilize a tinted shadow (`rgba(214,40,57,0.35)`) to make them appear as if they are glowing with energy.

## Shapes

The shape language is **Organic and Friendly**. 

- **Full Pills:** Used for all buttons, tags, and navigation links. This reinforces the "smooth" and "inviting" nature of the brand.
- **Large Radius:** Product cards and hero sections use 24px (rounded-xl) corners.
- **Standard Radius:** Internal UI elements like inputs or small cards use 16px (rounded-lg) corners.

Avoid sharp 90-degree angles in all customer-facing components to maintain the "fresh/organic" visual metaphor.

## Components

### Buttons
- **Primary:** Pill-shaped, `primary-red` background, white text. Hover state: `red-dark` with a `translateY(-4px)` lift and tinted shadow.
- **Secondary:** Pill-shaped, `green` background, white text.
- **Ghost:** `cream-dark` border, `text-dark` font, pill-shaped.

### Cards
- **Product Cards:** `white` or `cream-mid` background, 24px border radius. Must include a `1.08x` scale effect on the primary image during hover.
- **Offer/Promo Cards:** Feature a `10px` backdrop blur and a thin `1px` white border (0.2 opacity).

### Form Inputs
- **Text Fields:** 16px rounded corners, `cream-dark` 2px border, `Nunito Sans` body-md text. Focus state should use a `secondary-green` border.

### Chips & Tags
- **Small Tags:** Uppercase `label-sm` font, pill-shaped, `red-light` background with `primary-red` text.

### Progress & Indicators
- Use `tertiary-yellow` for all "positive" indicators like star ratings or "Limited Stock" badges.
- Use Emoji icons (e.g., 🍓, 🧃) alongside text labels to inject brand personality into lists and headers.