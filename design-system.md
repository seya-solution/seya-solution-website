---
name: "Seya Solution Design System"
description: "Corporate-modern digital agency design system built on Deep Navy (#061B35), Cyan Blue (#00C8F0), and crisp white surfaces with Poppins and Inter typography."
---

## Overview

Seya Solution is an international digital marketing and creative services agency (*Your Growth • Our Strategy*). The design system balances authoritative corporate trust with modern digital energy: deep navy anchor sections (`#061B35`) paired with crisp white (`#FFFFFF`) and ice-blue (`#F3F8FC`) content canvases, punctuated by luminous cyan (`#00C8F0`) and sky blue (`#38BDF8`) interactive highlights.

The aesthetic is **Corporate / Modern** with restrained **Minimalism**—generous whitespace, clean grid geometry, rounded cards with subtle ambient shadows, and zero visual clutter.

## Colors

The palette preserves Seya Solution's exact brand colors while providing contrast-verified surface, text, and border tokens for both light content sections and deep navy showcase bands.

- **Primary (`#061B35`):** Deep Navy Blue used for hero bands, authority sections, footer, and primary dark buttons. Paired with pure white (`#FFFFFF`).
- **Secondary (`#00C8F0`):** Cyan Blue used for primary conversion CTAs on dark backgrounds, active indicators, and glowing accents. Paired with Deep Navy (`#061B35`) text for > 8:1 contrast.
- **Accent (`#38BDF8`):** Sky Blue used for subtle highlights, icon tints, and hover states.
- **Surfaces (`#FFFFFF`, `#F3F8FC`):** Alternating white and light ice-blue sections create clean visual rhythm without heavy dividers.
- **Text (`#10243A`):** Dark Navy for primary headings and body copy on light backgrounds, supported by `#354860` and `#4D6078` for secondary copy.

```yaml
colors:
  primary: "#061B35"
  on-primary: "#FFFFFF"
  secondary: "#00C8F0"
  on-secondary: "#061B35"
  accent: "#38BDF8"
  on-accent: "#061B35"
  surface: "#FFFFFF"
  on-surface: "#10243A"
  surface-light: "#F3F8FC"
  on-surface-light: "#10243A"
  surface-alt: "#EBF1FF"
  on-surface-alt: "#10243A"
  navy-elevated: "#1E314C"
  on-navy-elevated: "#FFFFFF"
  on-navy-muted: "#B5C7E9"
  navy-muted: "#354860"
  navy-subtle: "#4D6078"
  navy-border: "#D5E3FF"
  cyan-tint: "#DBF5FF"
  on-cyan-tint: "#003642"
  cyan-deep: "#00677D"
  on-cyan-deep: "#FFFFFF"
  sky-tint: "#E3F3FF"
  on-sky-tint: "#00354A"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
```

## Typography

A dual sans-serif pairing of **Poppins** for display and section headings (geometric authority and modern agency presence) with **Inter** for body copy, navigation, and form controls (crisp legibility at all sizes), plus **Source Code Pro** for step numbers and tabular metadata.

```yaml
typography:
  display-lg:
    fontFamily: "Poppins"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 60px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Poppins"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Poppins"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Poppins"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Poppins"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Poppins"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.2px
```

## Layout & Spacing

The layout uses a responsive **12-column Fixed-Max-Width Grid** (`max-w-7xl` / `1280px`) on desktop with `24px`–`32px` page gutters, collapsing cleanly to 2-column tablet (`768px`) and 1-column mobile (`390px`) layouts. An `8px` base rhythm governs all section padding (`64px`–`96px` vertical) and card grids (`24px` gaps).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-md: 64px
  section-lg: 96px
```

## Elevation & Depth

Hierarchy relies on **tonal surface alternation** (`#FFFFFF` vs. `#F3F8FC` vs. `#061B35`) combined with **subtle ambient shadows** (`0 10px 30px -10px rgba(6, 27, 53, 0.08)`) and crisp `1px` borders (`#D5E3FF`) on interactive cards. On dark navy surfaces, elevated cards use `#1E314C` with subtle cyan border highlights on hover.

## Shapes

Modern, approachable corporate geometry: `16px` (`rounded-lg`) for service, portfolio, and value cards; `12px` (`rounded-md`) for inputs and inner media containers; `9999px` (`rounded-full`) for pill badges and primary CTA buttons (or `10px`–`12px` for structured form buttons).

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, responsive, and understated. Interactive elements (buttons, cards, nav links) animate `transform`, `opacity`, and `color` over `150ms–250ms` with `ease-out` deceleration. Hero background gradients drift subtly without distracting from copy. All animations respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  card-lift:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  accordion-toggle:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Confident, clear, consultative, and growth-focused. Plain-spoken professionalism without hype or empty buzzwords.
- **Capitalisation:** Title Case for navigation, section headings, and primary buttons; Sentence case for descriptions, FAQ answers, and form labels.
- **Button labels:** Action-oriented phrases (`Get a Free Consultation`, `Explore Our Services`, `Send Inquiry`, `View Project`).
- **Integrity:** Never invent fake client names, testimonials, metrics, or office addresses. Keep portfolio items clearly structured and easy to replace.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
