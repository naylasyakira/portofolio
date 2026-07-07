---
name: Insight Architecture
colors:
  surface: '#faf9fc'
  surface-dim: '#dad9dd'
  surface-bright: '#faf9fc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f6'
  surface-container: '#eeedf1'
  surface-container-high: '#e8e8eb'
  surface-container-highest: '#e3e2e5'
  on-surface: '#1a1c1e'
  on-surface-variant: '#43474e'
  inverse-surface: '#2f3033'
  inverse-on-surface: '#f1f0f4'
  outline: '#73777f'
  outline-variant: '#c3c6cf'
  surface-tint: '#416084'
  primary: '#002645'
  on-primary: '#ffffff'
  primary-container: '#1a3c5e'
  on-primary-container: '#87a7ce'
  inverse-primary: '#a9c9f2'
  secondary: '#006a60'
  on-secondary: '#ffffff'
  secondary-container: '#8cf5e4'
  on-secondary-container: '#007166'
  tertiary: '#352100'
  on-tertiary: '#ffffff'
  tertiary-container: '#513500'
  on-tertiary-container: '#c79e60'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d1e4ff'
  primary-fixed-dim: '#a9c9f2'
  on-primary-fixed: '#001d36'
  on-primary-fixed-variant: '#28496b'
  secondary-fixed: '#8cf5e4'
  secondary-fixed-dim: '#6fd8c8'
  on-secondary-fixed: '#00201c'
  on-secondary-fixed-variant: '#005048'
  tertiary-fixed: '#ffddb0'
  tertiary-fixed-dim: '#ecbf7e'
  on-tertiary-fixed: '#281800'
  on-tertiary-fixed-variant: '#5f410b'
  background: '#faf9fc'
  on-background: '#1a1c1e'
  surface-variant: '#e3e2e5'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 16px
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  section-gap: 80px
---

## Brand & Style

This design system is built for a professional Data Analyst portfolio. The brand personality is **analytical, precise, and authoritative**, yet approachable. It aims to evoke a sense of technical mastery and "industry-readiness" by balancing academic rigor with modern business aesthetics.

The design style is **Corporate Modern with a Data-Driven twist**. It emphasizes information hierarchy through generous whitespace and a "content-first" layout. Visual interest is derived from functional elements—charts, data badges, and syntax highlighting—rather than decorative flourishes. The interface remains neutral to allow project visualizations to be the focal point.

**Key Principles:**
- **Clarity over Decoration:** Every line and shadow must serve a structural purpose.
- **Data as Art:** Use technical assets (CSV exports, code snippets, visualizations) as primary visual drivers.
- **Academic Reliability:** Utilize stable, geometric typography and a structured grid to signal methodical thinking.

## Colors

The palette is anchored by **Deep Navy (#1A3C5E)** to establish a foundation of professional trust and traditional "corporate blue" reliability. This is contrasted with **Teal (#2A9D8F)**, a color directly pulled from high-performing data visualization libraries, used sparingly for active states, badges, and primary call-to-actions.

**Functional Color Usage:**
- **Primary:** High-level navigation, page headers, and primary buttons.
- **Secondary/Accent:** Icons, status indicators, and highlighting key metrics.
- **Surface:** The background uses a cool-toned Light Gray (#F8FAFC) to reduce eye strain and provide a sophisticated alternative to pure white.
- **Typography:** Two tiers of Slate allow for clear distinction between structural titles (#1E293B) and long-form analytical body text (#334155).

## Typography

The typography system relies on **Inter** for its exceptional legibility and neutral, systematic character. It communicates precision without the coldness of a purely industrial typeface.

**Hierarchy Rules:**
- **Headlines:** Use Bold weights (700) with slight negative letter-spacing for a modern, compact "editorial" look in large formats.
- **Body Text:** Standard weight (400) is used for all descriptive text. Maintain a line height of 1.5x the font size to ensure readability in data-heavy case studies.
- **Monospaced Accents:** **JetBrains Mono** is introduced for technical labels, data points, and code snippets to reinforce the "Data Analyst" persona. Use this for tags, table headers, and small metadata.

## Layout & Spacing

The layout follows a **Fixed Grid** system centered on a 1200px container for desktop. This mimics the structured nature of a dashboard or professional report. 

**Structure:**
- **Grid:** 12-column system with 24px gutters.
- **Vertical Rhythm:** Based on an 8px base unit. Component padding, margins, and gaps should always be multiples of 8 (e.g., 8, 16, 24, 32, 48, 64).
- **Responsive Behavior:** 
  - **Desktop (1200px+):** 12 columns, 80px section gaps.
  - **Tablet (768px - 1199px):** 8 columns, 10% side margins, 64px section gaps.
  - **Mobile (<768px):** 4 columns, 16px side margins, 48px section gaps. Columns stack vertically.

## Elevation & Depth

This design system uses a **Tonal Layering** approach combined with **Low-Contrast Outlines**. Depth is created through subtle color shifts rather than aggressive shadows, maintaining a "flat but layered" professional look.

**Key Treatments:**
- **Cards:** Use a 1px solid border (#E2E8F0) and a very soft, diffused shadow (0px 4px 20px rgba(0, 0, 0, 0.03)). This keeps the interface feeling light and airy.
- **Primary Surfaces:** Pure white (#FFFFFF) for cards and modals to pop against the off-white (#F8FAFC) background.
- **Interactive States:** On hover, cards should transition to a slightly deeper shadow and a primary-colored border-bottom (2px) to indicate clickability without moving the element.
- **Depth Hierarchy:** 
  - Level 0: Background (#F8FAFC).
  - Level 1: Main Content Cards (#FFFFFF).
  - Level 2: Popovers/Modals (#FFFFFF + distinct 1px border).

## Shapes

The shape language is consistently **Rounded**, using a 0.5rem (8px) base radius. This specific radius is large enough to feel modern and friendly but sharp enough to retain a "software-tool" and professional technical feel.

**Application:**
- **Small Elements (Chips, Checkboxes):** 4px (Soft) to maintain crispness at small scales.
- **Standard Elements (Buttons, Inputs, Cards):** 8px (Rounded).
- **Featured Elements (Image Containers):** 12px (rounded-lg) for a more polished, "portfolio" aesthetic.

## Components

**Buttons:**
- **Primary:** Solid #1A3C5E with white text. 8px radius. Use Inter Bold 14px.
- **Secondary:** Transparent with #1A3C5E border and text. 
- **Tertiary/Ghost:** No border, Teal (#2A9D8F) text. Use for "View Source" or "Read More" links.

**Cards (The "Work" Unit):**
- Project cards feature a top-aligned thumbnail, followed by a metadata row using JetBrains Mono labels (e.g., "SQL | TABLEAU | PYTHON"), then the Inter Bold Title.
- Use internal padding of 24px for all card content.

**Badges/Chips:**
- Small, 4px rounded shapes. 
- Background: Light Teal (10% opacity of #2A9D8F).
- Text: Deep Teal (#2A9D8F) in JetBrains Mono 12px Bold.

**Input Fields:**
- 1px border (#E2E8F0).
- On focus: Border changes to #1A3C5E with a subtle 2px glow in primary color (20% opacity).

**Data Tables:**
- Clean, no vertical borders. 1px horizontal dividers.
- Header row in #F8FAFC with JetBrains Mono text.
- Evenly spaced columns to ensure high-density data remains readable.