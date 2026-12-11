---
name: "Caguljas Gold"
description: "Dark luxury Egyptian casino design system with burnished gold accents, deep obsidian-navy surfaces, and regal serif typography."
---

## Overview

**Caguljas Gold** is a commercial-grade virtual slot gaming platform inspired by Pragmatic Play's presentation, tactile polish, and theatrical bonus moments. Built for desktop and mobile browsers, it pairs a deep charcoal-obsidian lobby with dark navy architectural framing and burnished gold highlights. Every interaction feels weighty, immediate, and intentional—combining restrained glassmorphic overlays with crisp metallic rims.

## Colors

The palette anchors on deep obsidian-charcoal (`#16130B`) and midnight navy (`#0D1321`) surfaces, illuminated by burnished royal gold (`#F2CA50` primary, `#D4AF37` primary-container) for high-value actions, jackpots, and active reel frames. Status colors are reserved strictly for gameplay feedback (win states, bonus triggers, and alerts).

```yaml
colors:
  primary: "#F2CA50"
  on-primary: "#3C2F00"
  primary-container: "#D4AF37"
  on-primary-container: "#241A00"
  secondary: "#DAC58D"
  on-secondary: "#3C2F05"
  secondary-container: "#544519"
  on-secondary-container: "#F7E1A6"
  tertiary: "#BFCDFF"
  on-tertiary: "#082B72"
  tertiary-container: "#1E3366"
  on-tertiary-container: "#DBE1FF"
  error: "#FFB4AB"
  on-error: "#690005"
  error-container: "#93000A"
  on-error-container: "#FFDAD6"
  background: "#0B0D14"
  on-background: "#EAE1D4"
  surface: "#11141E"
  surface-dim: "#0B0D14"
  surface-bright: "#262B3D"
  surface-container-lowest: "#080A10"
  surface-container-low: "#151926"
  surface-container: "#1B2030"
  surface-container-high: "#23293D"
  surface-container-highest: "#2C334A"
  on-surface: "#EAE1D4"
  surface-variant: "#363020"
  on-surface-variant: "#D0C5AF"
  outline: "#99907C"
  outline-variant: "#3D382B"
  inverse-surface: "#EAE1D4"
  inverse-on-surface: "#1F1B13"
  inverse-primary: "#735C00"
  gold-rim: "#D4AF37"
  navy-deep: "#0B1120"
  win-emerald: "#22C55E"
  on-win-emerald: "#052E16"
```

## Typography

**Cormorant Garamond** delivers classical Egyptian gravitas for game titles, bonus announcements ("3 LAŽI!", "5 ZALIZAKA!"), and display headers. **PT Sans** handles all UI controls, paytable labels, and lobby metadata with high legibility at small sizes, while **Source Code Pro** provides tabular precision for virtual credit balances, bets, and win counters.

```yaml
typography:
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  title-lg:
    fontFamily: "PT Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0.1px
  title-md:
    fontFamily: "PT Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0.15px
  body-lg:
    fontFamily: "PT Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "PT Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "PT Sans"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "PT Sans"
    fontSize: 11px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.6px
  mono-lg:
    fontFamily: "Source Code Pro"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.2px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The lobby uses a **Fluid-to-Max-Width Grid** (max 1360px on desktop) with a strict 8px base unit. Game cards sit in a responsive multi-column grid (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4`). Inside the modal game launcher, the slot machine occupies 90%+ of the viewport with zero wasted chrome.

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

Depth is conveyed through **Tonal Navy-Obsidian Layers** (`background` → `surface-container-low` → `surface-container` → `surface-container-high`), paired with subtle 1px burnished-gold hairline borders (`outline-variant` or `gold-rim` at low opacity) and restrained backdrop blur (`backdrop-blur-md`) reserved exclusively for the game launcher backdrop and floating HUD overlays.

## Shapes

Corners are architectural and refined—never overly pill-like on containers. Game thumbnails and the launcher frame use `rounded-lg` (12px) or `rounded-xl` (16px), while primary spin controls use `rounded-full`.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Motion is theatrical yet disciplined. Button feedback lands immediately (`120ms`), modal game windows scale in with deceleration (`280ms`), and reel spins use smooth physics-inspired deceleration with a subtle settle bounce.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  card-hover:
    duration: 320ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  modal-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  modal-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Confident, witty, and theatrical—combining commercial casino polish with Caguljas's tongue-in-cheek Egyptian bravado.
- **Capitalisation:** Title Case for game titles ("Book of Caguljas"), uppercase for slot HUD labels (`BALANCE`, `BET`, `WIN`, `SPIN`) and dramatic bonus announcements (`3 LAŽI!`, `5 ZALIZAKA!`, `MAX WIN`).
- **Numbers:** Tabular figures (`tabular-nums`) for all credit balances, bets, and win counters. Virtual credits only; no real-money currency symbols.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
