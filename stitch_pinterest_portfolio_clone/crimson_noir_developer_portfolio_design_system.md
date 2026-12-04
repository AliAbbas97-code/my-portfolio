---
name: "Crimson Noir"
description: "High-contrast dark-mode editorial developer portfolio inspired by bold crimson typography, deep charcoal surfaces, and structured Swiss grid dividers."
---

## Overview

Crimson Noir is a dark-mode editorial portfolio system built for a freelance full-stack web and app developer. It pairs deep obsidian surfaces with bold crimson red display typography and razor-sharp structural grid lines to project technical authority, craftsmanship, and high-contrast visual drama.

## Colors

The palette uses deep neutral charcoal surfaces (`#0E0E10` and `#151518`) rather than pure black to prevent text halation, paired with vibrant crimson red (`#D92323` and `#FF5449`) for hero display type, numeric metrics, and interactive accents. All text and interactive pairs meet WCAG AA contrast.

```yaml
colors:
  primary: "#D92323"
  on-primary: "#FFF2F0"
  primary-container: "#93000B"
  on-primary-container: "#FFDAD6"
  crimson-bright: "#FF5449"
  crimson-deep: "#690005"
  surface: "#0E0E10"
  surface-container-low: "#151518"
  surface-container: "#1C1B1E"
  surface-container-high: "#252429"
  on-surface: "#F3F0F2"
  on-surface-muted: "#ADAAAD"
  outline: "#353437"
  outline-variant: "#262529"
  inverse-surface: "#F3F0F2"
  inverse-on-surface: "#151518"
```

## Typography

A three-font technical-editorial hierarchy: **Oswald** provides tall, condensed uppercase impact for the oversized `PORTFOLIO` backdrop, developer name, and section headers; **Geist** delivers crisp legibility for body copy, project descriptions, and navigation labels; **Geist Mono** anchors numeric indices (`01`–`05`), tech-stack badges, and metric labels.

```yaml
typography:
  display-hero:
    fontFamily: "Oswald"
    fontSize: 180px
    fontWeight: 700
    lineHeight: 160px
    letterSpacing: -2px
  display-hero-mobile:
    fontFamily: "Oswald"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  display-lg:
    fontFamily: "Oswald"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 68px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Oswald"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Oswald"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: 0.5px
  headline-lg-mobile:
    fontFamily: "Oswald"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0.25px
  headline-md:
    fontFamily: "Oswald"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0.5px
  title-md:
    fontFamily: "Geist"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Geist"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Geist"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Geist"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.8px
  label-sm:
    fontFamily: "Geist Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 1px
  metric-lg:
    fontFamily: "Oswald"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  metric-lg-mobile:
    fontFamily: "Oswald"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
```

## Layout & Spacing

Desktop uses a centered 1280px max-width architectural grid with crisp `1px` `outline-variant` horizontal and vertical dividers separating major bands (Hero, Selected Projects, Education/Process/Quote 3-column band, and Contact Footer). Mobile uses a single-column stacked layout at 390px with 20px horizontal page margins and full-width section dividers.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 56px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is conveyed through flat tonal layering (`surface` `#0E0E10` -> `surface-container-low` `#151518` -> `surface-container` `#1C1B1E`) and crisp `1px` structural hairline borders (`outline-variant` `#262529`) rather than drop shadows. The quote callout card uses a rich crimson gradient (`primary` to `crimson-deep`) to create a single high-impact focal block.

## Shapes

Sharp, architectural geometry dominates: project preview frames and skill badges use subtle `2px`–`4px` corners (`sm`), while circular icon badges for process steps and contact links use `full` (`9999px`).

```yaml
rounded:
  none: 0px
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and immediate, reinforcing an engineered, responsive feel. Hovering project cards subtly shifts the arrow icon and highlights the border in `primary`; interactive buttons scale and brighten without layout shift.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, confident, engineering-led. Focus on shipped products, measurable impact, and full-stack reliability.
- **Capitalisation:** Uppercase condensed headings for major section titles and project names; sentence case for descriptions and process explanations.
- **Button and action labels:** Action-oriented (`View All Projects`, `Start a Project`, `Explore Case Study`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
