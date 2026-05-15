---
name: Luminous Agency Narrative
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c3c6d7'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8d90a0'
  outline-variant: '#434655'
  surface-tint: '#b4c5ff'
  primary: '#b4c5ff'
  on-primary: '#002a78'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#0053db'
  secondary: '#d2bbff'
  on-secondary: '#3f008e'
  secondary-container: '#6001d1'
  on-secondary-container: '#c9aeff'
  tertiary: '#4cd6ff'
  on-tertiary: '#003543'
  tertiary-container: '#007792'
  on-tertiary-container: '#dbf4ff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#eaddff'
  secondary-fixed-dim: '#d2bbff'
  on-secondary-fixed: '#25005a'
  on-secondary-fixed-variant: '#5a00c6'
  tertiary-fixed: '#b7eaff'
  tertiary-fixed-dim: '#4cd6ff'
  on-tertiary-fixed: '#001f28'
  on-tertiary-fixed-variant: '#004e60'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Sora
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-xl:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-xl-mobile:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 32px
  margin-mobile: 20px
  section-padding-desktop: 160px
  section-padding-mobile: 80px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is engineered for a high-end digital agency where technical precision meets creative excellence. The aesthetic is rooted in **Modern Dark** principles with a heavy emphasis on **Glassmorphism** and **Atmospheric Lighting**. 

The goal is to evoke a sense of "The Future of Performance"—a space where data-driven SEO and world-class design coexist. By utilizing deep blacks and vibrant, glowing accents, we create a high-contrast environment that directs the user's focus toward conversion points and portfolio highlights. The interface should feel expensive, responsive, and cutting-edge.

## Colors

The palette is anchored by a deep obsidian background (`#0F0F0F`), providing a limitless canvas for light-based elements. 

- **Primary Blue:** A high-vibrancy electric blue used for primary actions and brand presence.
- **Accent Gradients:** A transition from Primary Blue to a deep Violet (`#7C3AED`) is used to signify "energy" and "growth" in SEO metrics and call-to-action areas.
- **Atmospheric Glows:** Use low-opacity radial gradients of the primary blue in the background to break up large dark sections, creating a sense of depth and "screen glow."
- **Text:** Pure white is reserved for headlines to ensure maximum readability against the dark void, while muted grays are used for secondary information.

## Typography

This design system utilizes **Sora** for headlines to provide a geometric, technical, and slightly futuristic feel. Its wide stance and bold weights are ideal for making strong agency statements. 

**Inter** is used for all body and UI text to maintain a professional, utilitarian balance. It ensures that complex SEO data and service descriptions remain legible even at smaller sizes.

- **Scale:** Use generous vertical rhythm. Headlines should have tight letter-spacing to appear more "designed" and impactful.
- **Contrast:** Always use a minimum of two weight steps between headlines and body text to maintain a clear visual hierarchy.

## Layout & Spacing

The layout follows a **12-column fluid grid** with a fixed maximum container width to prevent line lengths from becoming unreadable on ultra-wide monitors.

- **Vertical Rhythm:** We use a generous "breathable" approach. Section padding is intentionally high (160px+) to allow the glassmorphic elements and glow effects to stand out without feeling cluttered.
- **Adaptive Strategy:** On mobile, margins tighten, and multi-column service grids collapse into a single-column stack. Typography scales aggressively to ensure the "Display" headlines remain the focal point.
- **Alignment:** Use a mix of center-aligned hero sections for impact and left-aligned content blocks for detailed service explanations.

## Elevation & Depth

Elevation in this design system is not achieved through traditional drop shadows, but through **Tonal Layers and Backdrop Blurs**.

- **Glassmorphism:** Surfaces use a semi-transparent white fill (3-5% opacity) paired with a heavy backdrop blur (20px to 40px). 
- **Borders:** "Ghost" borders are used to define edges—1px solid strokes with 10% white opacity. This creates a "etched glass" look.
- **Glow Effects:** Critical components (like the 'Submit' button or 'Featured Case Study') utilize a background glow. This is a blurred radial gradient placed *behind* the element, rather than a shadow attached to it, giving the impression of an emissive light source.

## Shapes

The shape language is **Rounded**, reflecting a modern and approachable professional tone. 

- **Standard Radius:** 0.5rem (8px) for input fields and small UI elements.
- **Container Radius:** 1.5rem (24px) for cards and section containers to emphasize the "capsule" or "lens" look of the glassmorphism.
- **Interactive Elements:** Buttons should use a more pronounced 1rem (16px) or fully pill-shaped radius to differentiate them from static informational cards.

## Components

### Buttons
- **Primary:** Rounded corners, background gradient (Primary Blue to Secondary Purple), white text, and a subtle outer glow on hover.
- **Secondary:** Transparent background with a 1px white border (15% opacity) and backdrop blur.

### Cards
- **Service Cards:** Glassmorphic base, ghost border, and a 32px padding. Icons should be "Dual-tone" using the primary blue and tertiary cyan.
- **Testimonial Cards:** Smaller radius, centered text, and a prominent 48px avatar at the top.

### Input Fields
- **Search/Form Fields:** Darker than the background (`#000000`), subtle blue border-bottom on focus, and placeholder text in `text-secondary`.

### Navigation
- **Sticky Header:** 100% width, fixed, with a strong backdrop blur (30px) and a bottom "hairline" border. This ensures navigation is always accessible without obscuring the vibrant background glows.

### Performance Indicators (SEO)
- **Data Chips:** Small, pill-shaped badges with a low-opacity primary blue background and bold blue text, used to highlight growth percentages (e.g., +150% Traffic).