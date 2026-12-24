---
name: "Learn From Home"
description: "Bilingual (Hindi/English) smart learning platform design system with deep forest green primary, warm amber secondary accents, and crisp botanical light surfaces."
---

## Overview

Learn From Home is a mobile-first, bilingual (Hindi and English) smart learning platform for Indian school students (Class 6–12). The interface feels trustworthy, focused, and encouraging — pairing an academic deep forest green primary with warm amber highlights on calm, paper-like light surfaces.

## Colors

The palette uses a deep forest green (`primary`) for primary actions and active navigation, paired with warm amber (`secondary`) for highlights, ratings, and Pro upgrades, on soft mint-tinted neutral surfaces (`surface`).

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
```

## Typography

**Manrope** drives headlines, titles, and UI labels with clean geometric clarity, while **Noto Sans Devanagari** ensures crisp readability for Hindi and bilingual body copy. **Reddit Mono** is reserved for student IDs, PINs, and numeric counters.

```yaml
typography:
  headline-lg:
    fontFamily: "Manrope"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Manrope"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Manrope"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Manrope"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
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
    lineHeight: 20px
    letterSpacing: 0px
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
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first single-column layout (`max-w-xl` / `390px` mobile frame) with a sticky top header, generous `16px` page padding, and `12px`–`16px` vertical rhythm between form groups and cards.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
```

## Elevation & Depth

Tonal surface layering (`surface` -> `surface-container-low` -> `surface-container-lowest`) paired with subtle `1px` `outline-variant` borders. Avoid heavy drop shadows; reserve light elevation for primary action bars or active cards.

## Shapes

Friendly, approachable rounded corners across cards (`16px`–`20px`), form inputs (`12px`), and pill chips (`9999px`).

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

Snappy, low-friction transitions (`150ms` ease-out) on button presses, chip selections, and star ratings. Nothing loops or distracts from reading and form entry.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Warm, clear, and encouraging Hindi-first bilingual copy with an instant `HI / EN` toggle. Labels use concrete action verbs (e.g., "रजिस्टर करें / Complete Registration", "फ़ीडबैक भेजें / Submit Feedback") and clear helper text so students know what happens next.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
