---
name: "ExamCore Design System"
description: "Warm, authoritative, high-legibility light-mode design system for an enterprise Computer-Based Testing and Examination Management platform."
---

## Overview

ExamCore is built for high-stakes academic, institutional, and professional examinations across Nigeria and international markets. The visual identity balances institutional authority with calm focus: warm ivory surfaces prevent eye strain during multi-hour assessments, burnt terracotta anchors primary actions, and deep spruce signals verified progress and readiness.

The aesthetic is **Tactile Modernism with Tonal Layering**: soft `16px` bento cards, pill-shaped interactive controls, and subtle surface shifts replace heavy borders and visual noise. During live examinations, all non-essential chrome steps back so candidates can concentrate on the question stem, options, and countdown timer.

## Colors

The palette pairs **Terracotta Scholar** (`#903F00` / `#B45309`) with **Deep Spruce** (`#216963`) on warm ivory neutrals (`#FBF9F6` to `#FFFFFF`). Semantic status tokens (`success`, `warning`, `error`) are reserved strictly for verification states, answer statuses, timer alerts, and grading outcomes.

- **Primary:** Burnt terracotta for primary calls to action, active navigation states, and current-question indicators.
- **Secondary:** Deep spruce for institutional badges, verified readiness, and completed assessment states.
- **Surface Hierarchy:** Warm ivory (`#FBF9F6`) page ground stepping up to pure white (`#FFFFFF`) for elevated question stems and active cards, and down to `#F5F3F0` / `#EFEEEB` for sidebars and inset containers.

```yaml
colors:
  success: "#166534"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#A16207"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#903F00"
    on-primary: "#FFFFFF"
    primary-container: "#B45309"
    on-primary-container: "#FFF1EB"
    secondary: "#216963"
    on-secondary: "#FFFFFF"
    secondary-container: "#A8ECE5"
    on-secondary-container: "#003734"
    tertiary: "#005998"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#D2E4FF"
    on-tertiary-container: "#001D36"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF9F6"
    on-background: "#1B1C1A"
    surface: "#FBF9F6"
    surface-dim: "#DBDAD7"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3F0"
    surface-container: "#EFEEEB"
    surface-container-high: "#EAE8E5"
    surface-container-highest: "#E4E2DF"
    on-surface: "#1B1C1A"
    surface-variant: "#FADDCE"
    on-surface-variant: "#564338"
    outline: "#897267"
    outline-variant: "#DDC1B3"
    inverse-surface: "#30312F"
    inverse-on-surface: "#F2F0ED"
    inverse-primary: "#FFB68E"
  dark:
    primary: "#FFB68E"
    on-primary: "#532200"
    primary-container: "#B45309"
    on-primary-container: "#FFF1EB"
    secondary: "#8FD3CC"
    on-secondary: "#003734"
    secondary-container: "#005550"
    on-secondary-container: "#ABEFE8"
    tertiary: "#9FCAFF"
    on-tertiary: "#003259"
    tertiary-container: "#00497E"
    on-tertiary-container: "#D2E4FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131412"
    on-background: "#E4E2DF"
    surface: "#131412"
    surface-dim: "#131412"
    surface-bright: "#393938"
    surface-container-lowest: "#0E0E0D"
    surface-container-low: "#1B1C1A"
    surface-container: "#1F201E"
    surface-container-high: "#2A2A28"
    surface-container-highest: "#343533"
    on-surface: "#E4E2DF"
    surface-variant: "#564338"
    on-surface-variant: "#DDC1B3"
    outline: "#A48C7F"
    outline-variant: "#564338"
    inverse-surface: "#E4E2DF"
    inverse-on-surface: "#30312F"
    inverse-primary: "#9B4500"
```

## Typography

ExamCore uses **Space Grotesk** for architectural headlines and metric figures, **Instrument Sans** for ultra-legible examination stems, options, and dashboard tables, and **Space Mono** for countdown timers, candidate IDs, OTP codes, and tabular scores. All numeric metrics and timers apply `tabular-nums` to prevent layout jitter.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.015em
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.005em
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.01em
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.03em
  mono-lg:
    fontFamily: "Space Mono"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0.02em
  mono-md:
    fontFamily: "Space Mono"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.02em
```

## Layout & Spacing

Desktop portals use a persistent `256px` left navigation rail paired with a fluid main workspace (`max-w-[1440px]`), collapsing to a top bar + drawer on tablet (`768px`) and mobile (`390px`). Live examination views omit the sidebar entirely, centering the question stem (`45–75ch`) beside a docked `300px` question navigation palette. A strict `4px` / `8px` spacing rhythm governs all padding and gaps.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** (`surface` → `surface-container-low` → `surface-container-lowest`) and soft ambient shadows (`0 4px 20px -2px rgba(27, 28, 26, 0.05)`) rather than heavy borders. Hairline `1px` `outline-variant` strokes are used sparingly only for interactive option cards, form inputs, and data table dividers.

## Shapes

ExamCore pairs `16px` (`rounded-lg`) bento cards with `9999px` (`rounded-full`) pill buttons and status badges, creating an approachable yet structured academic feel. Form inputs and answer option tiles use `12px` (`rounded-md`) to distinguish interactive input targets from primary pill actions.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and immediate. Option selections, button hovers, and question palette updates respond in `120ms` with `ease-out` timing. Modals and submission confirmations enter over `220ms` with a decelerating curve. Timers and live status indicators never bounce or pulse decoratively; only low-time warnings (`< 5:00`) shift to semantic `error` color.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Clear, calm, and authoritative—never playful or alarmist. Example: *"Your answers are saved automatically. Review flagged questions before submitting."*
- **Capitalisation:** Sentence case for all headings, navigation items, and button labels (`Start Examination`, `Flag for Review`, `Download Result Slip`).
- **Terminology:** Use *Candidate* (not test-taker), *Examination* (not quiz), *Invigilator* (for centre supervision), and *Question Bank* (not item pool).
- **Button and action labels:** Verb-led outcome phrases (`Create Examination`, `Verify & Continue`, `Submit Examination`), never generic `OK` or `Submit`.
- **Numbers, dates, and units:** Use `DD MMM YYYY` (e.g., `14 Dec 2026`), `HH:MM:SS` for countdowns, and `₦` (NGN) or `$` (USD) with `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
