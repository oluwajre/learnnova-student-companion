---
name: "LearnNova Design System"
description: "A modern, encouraging, and structured educational design system for the LearnNova K–12 and lifelong learning Android companion."
---

## Overview

**LearnNova** (“Learn. Explore. Grow.”) balances the warmth, colour, and encouragement younger K–12 learners need with the structural clarity and focus expected from a serious learning platform like Coursera. Designed Android-first for Flutter implementation, the system avoids preschool toy aesthetics as well as sterile corporate density.

- **Brand Personality:** Encouraging, clear, curious, and trustworthy.
- **Design Style:** Modern Educational + Playful + Professional—tactile rounded cards on a soft cloud canvas, high-contrast typography, purposeful colour coding for subjects and progress, and distraction-free lesson reading views.
- **Target Audience:** Primary (5–11) and Secondary (12–18) learners across diverse curricula (starting with Nigerian Primary 1–6, JSS 1–3, SS 1–3), scalable to adult learners.

## Colors

The palette anchors on **Electric Indigo** (`#5146E5`) for primary focus and navigation, supported by **Fresh Teal** (`#19B5A5`) for growth and completion, **Warm Amber** (`#FFB547`) for milestones and streaks, and **Coral Pink** (`#FF718D`) for gentle highlights on a **Soft Cloud** (`#F7F8FC`) light canvas. Functional status colours remain distinct from brand accents.

- **Primary (`#3725CD` / `#5146E5`):** Main CTAs, active navigation states, and lesson focus indicators.
- **Secondary (`#006A60` / `#19B5A5`):** Progress momentum, course mastery, and supporting learning actions.
- **Tertiary (`#664100` / `#FFB547`):** Achievements, streaks, and encouraging milestones.
- **Coral Pink (`#FF718D`):** Secondary subject accents and bookmarks, used sparingly.
- **Dark Mode:** Deep slate-navy surfaces (`#031427` to `#26364A`) prevent pure-black halation during evening study.

```yaml
colors:
  electric-indigo: "#5146E5"
  fresh-teal: "#19B5A5"
  warm-amber: "#FFB547"
  coral-pink-brand: "#FF718D"
  soft-cloud: "#F7F8FC"
  success: "#16A34A"
  on-success: "#272727"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#D97706"
  on-warning: "#2A2A2A"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#3725CD"
    on-primary: "#FFFFFF"
    primary-container: "#5146E5"
    on-primary-container: "#DBD8FF"
    secondary: "#006A60"
    on-secondary: "#FFFFFF"
    secondary-container: "#74F8E6"
    on-secondary-container: "#007166"
    tertiary: "#664100"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#865700"
    on-tertiary-container: "#FFD6A2"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F7F8FC"
    on-background: "#0B1C30"
    surface: "#F7F8FC"
    surface-dim: "#CBDBF5"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#EFF4FF"
    surface-container: "#E5EEFF"
    surface-container-high: "#DCE9FF"
    surface-container-highest: "#D3E4FE"
    on-surface: "#0B1C30"
    surface-variant: "#E4E0F4"
    on-surface-variant: "#464555"
    outline: "#777587"
    outline-variant: "#C7C4D8"
    inverse-surface: "#213145"
    inverse-on-surface: "#EAF1FF"
    inverse-primary: "#C3C0FF"
    coral-pink: "#AA304E"
    on-coral-pink: "#FFFFFF"
    coral-pink-container: "#FFD9DD"
    on-coral-pink-container: "#400013"
  dark:
    primary: "#C3C0FF"
    on-primary: "#1F00A4"
    primary-container: "#5146E5"
    on-primary-container: "#DBD8FF"
    secondary: "#54DBCA"
    on-secondary: "#003732"
    secondary-container: "#00AE9E"
    on-secondary-container: "#003A34"
    tertiary: "#FFB955"
    on-tertiary: "#452B00"
    tertiary-container: "#865700"
    on-tertiary-container: "#FFD6A2"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#031427"
    on-background: "#D3E4FE"
    surface: "#031427"
    surface-dim: "#031427"
    surface-bright: "#2A3A4F"
    surface-container-lowest: "#000F21"
    surface-container-low: "#0B1C30"
    surface-container: "#102034"
    surface-container-high: "#1B2B3F"
    surface-container-highest: "#26364A"
    on-surface: "#D3E4FE"
    surface-variant: "#464555"
    on-surface-variant: "#C7C4D8"
    outline: "#918FA1"
    outline-variant: "#464555"
    inverse-surface: "#D3E4FE"
    inverse-on-surface: "#213145"
    inverse-primary: "#4F43E3"
    coral-pink: "#FFB2BC"
    on-coral-pink: "#670024"
    coral-pink-container: "#8A1638"
    on-coral-pink-container: "#FFD9DD"
```

## Typography

**Radio Canada Big** provides warm, approachable authority for headings and course titles, while **Red Hat Text** delivers open, effortless legibility for long-form lesson notes and quiz questions. **Fira Code** handles mathematical expressions, code, and tabular metrics.

```yaml
typography:
  display-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Radio Canada Big"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Radio Canada Big"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.1px
  title-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Red Hat Text"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Red Hat Text"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Red Hat Text"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Red Hat Text"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Red Hat Text"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Red Hat Text"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Fira Code"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Android-first mobile layout (`390px` reference viewport) built on a **4px / 8px spatial grid**. Screen gutters stay at `16px` (`page-margin`), cards use `16px` internal padding, and major vertical sections separate by `24px` (`gutter-lg`). Bottom navigation is fixed at `68px` height with `80px` bottom scroll clearance.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** (`surface` → `surface-container-lowest` white cards → `surface-container-low` inset callouts) paired with crisp `1px` `outline-variant` hairlines and subtle ambient shadows (`0 2px 10px rgba(11, 28, 48, 0.05)` in light mode). Avoid heavy drop shadows, glassmorphism blurs, or nested containers deeper than two levels.

## Shapes

Friendly, approachable geometry with generous rounding that maps directly to Flutter `BorderRadius.circular(...)` values: `12px` for inputs and quiz options, `16px` for standard cards, `24px` for featured hero cards and bottom sheets, and `9999px` (`full`) for pills, badges, and primary action buttons.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, encouraging, and honours `prefers-reduced-motion`. Interactive button presses and quiz selections respond within `120ms`; progress bars and lesson transitions ease smoothly over `250ms`. Only `transform`, `opacity`, and color properties animate.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  progress-fill:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Encouraging, clear, and respectful—never patronising or overly childish. Incorrect quiz answers explain *why* and guide the learner forward.
- **Capitalisation:** Sentence case for headings, buttons, and navigation labels; exact brand casing **LearnNova** everywhere.
- **Terminology:** Consistent hierarchy: *Curriculum → Level → Class → Subject → Course → Topic → Lesson*.
- **Action Labels:** Outcome-focused verbs (*Start Lesson*, *Check Answer*, *Save for Offline*, *Continue Algebra*).
- **Numbers & Dates:** Tabular numerals (`tabular-nums`) for scores, lesson counts, and streaks.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
