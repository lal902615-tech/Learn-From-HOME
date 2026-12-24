---
name: "Learn From Home"
description: "A calm, bilingual Hindi-English learning and AI test-prep design system built on Mint Mist surfaces and Forest Emerald authority."
---

## Overview

Learn From Home is a mobile-first bilingual (Hindi & English) coaching, MCQ testing, live/recorded video learning, and AI doubt-solving platform built for students and independent educators. The aesthetic pairs **Mint Mist** tonal surfaces with **Forest Emerald** primary authority and warm **Saffron Amber** accents to create a calm, focused, distraction-free study environment. Elevation is communicated through subtle tonal surface shifts and crisp 1px borders rather than heavy shadows.

## Colors

The palette uses **Forest Emerald** for primary actions, active states, and mastery indicators, paired with **Saffron Amber** for paid-content badges, live class alerts, and streak highlights. Neutral surfaces sit on a cool Mint Mist tint to reduce eye strain during long reading and MCQ sessions.

- **Primary:** Forest Emerald (`#003B1B` / `#14532D`) — used for primary CTAs, active navigation, and AI readiness highlights.
- **Secondary:** Warm Amber (`#904D00` / `#FE932C`) — used for paid course tags, live class badges, and AI insight callouts.
- **Surface:** Mint Mist (`#F6FAF7`) — calm, low-glare reading canvas with pure white (`#FFFFFF`) elevated cards.

```yaml
colors:
  light:
    primary: "#003B1B"
    on-primary: "#FFFFFF"
    primary-container: "#14532D"
    on-primary-container: "#87C695"
    secondary: "#904D00"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFEDD5"
    on-secondary-container: "#663500"
    tertiary: "#591D28"
    on-tertiary: "#FFFFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    success: "#14532D"
    on-success: "#FFFFFF"
    success-container: "#DCFCE7"
    on-success-container: "#00391A"
    background: "#F6FAF7"
    on-background: "#181D1B"
    surface: "#F6FAF7"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F0F5F2"
    surface-container: "#EBEFEC"
    surface-container-high: "#E5E9E6"
    on-surface: "#181D1B"
    on-surface-variant: "#404941"
    outline: "#717970"
    outline-variant: "#C0C9BE"
  dark:
    primary: "#96D5A3"
    on-primary: "#00391A"
    primary-container: "#14532D"
    on-primary-container: "#87C695"
    secondary: "#FFB77D"
    on-secondary: "#4D2600"
    secondary-container: "#D97707"
    on-secondary-container: "#3C1C00"
    tertiary: "#FFB2BB"
    on-tertiary: "#571C27"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    success: "#96D5A3"
    on-success: "#00391A"
    success-container: "#14532D"
    on-success-container: "#DCFCE7"
    background: "#101413"
    on-background: "#DFE3E1"
    surface: "#101413"
    surface-container-lowest: "#0A0F0E"
    surface-container-low: "#181D1B"
    surface-container: "#1C211F"
    surface-container-high: "#262B29"
    on-surface: "#DFE3E1"
    on-surface-variant: "#C0C9BE"
    outline: "#8A9389"
    outline-variant: "#404941"
```

## Typography

Learn From Home uses **Manrope** for geometric, high-clarity English and numeric headings, **Noto Sans Devanagari** for crisp, legible Hindi and bilingual body copy, and **Reddit Mono** for exam timers, MCQ scores, and pricing figures (`tabular-nums`).

```yaml
typography:
  display-lg:
    fontFamily: "Manrope"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Manrope"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Manrope"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Manrope"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Manrope"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Noto Sans Devanagari"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Noto Sans Devanagari"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Noto Sans Devanagari"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Manrope"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Manrope"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Reddit Mono"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first single-column fluid layout (`390px` base viewport) with `16px` horizontal page padding and generous `24px` vertical section rhythm. Cards use `16px` internal padding and `12px` gaps between stacked items. Bottom navigation sits fixed at `z-30` with matching `pb-24` clearance on `<main>`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
```

## Elevation & Depth

Flat tonal layering (`surface` → `surface-container-low` → `surface-container-lowest`) paired with subtle `1px` `outline-variant` borders. Interactive cards and the floating AI Doubt action button use a soft ambient shadow without heavy drop shadows. No glassmorphism or backdrop-blur.

## Shapes

Soft Tactile Rounded geometry: `16px` (`lg`) for content cards and video thumbnails, `12px` (`md`) for buttons, MCQ options, and input fields, `8px` (`DEFAULT`) for badges and chips, and `full` (`9999px`) for language pills and avatars.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, low-distraction motion: `100ms` state feedback for MCQ option selection and language toggles, `200ms` smooth transitions for result drawers and AI analysis reveals. Only `transform`, `opacity`, and color properties animate.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Warm, encouraging, and clear academic tone in both **Hindi (Devanagari)** and **English**. Buttons use concrete action verbs ("टेस्ट शुरू करें / Start Test", "अनलॉक करें ₹499", "AI से पूछें / Ask AI"). Numbers, scores, timers, and prices always use `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
