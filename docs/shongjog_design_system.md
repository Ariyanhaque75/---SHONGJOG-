---
name: "SHONGJOG (সংযোগ) — Mudi Dokan Retail Ops"
description: "A clean, minimalist, trustworthy charcoal graphite and crisp white design system tailored for Bangladeshi neighborhood grocery shopkeepers (Mudi Dokan)."
---

## Overview

**SHONGJOG (সংযোগ)** is a mobile-first retail operations dashboard designed for neighborhood grocery shopkeepers (*Mudi Dokan*) in Bangladesh. The interface prioritizes effortless scannability, high-contrast status clarity, and immediate one-tap restock or distributor actions so a busy shopkeeper can manage daily sales, expiry risks, and low-stock items at a glance.

The visual language is **Minimalist & Trustworthy**: crisp white surfaces (`#FFFFFF`), a grounded charcoal graphite primary (`#1D2B3E` / `#334155`), subtle warm amber accents for upcoming expiry warnings, and clear semantic red for urgent actions.

## Colors

The palette anchors on Charcoal Graphite (`#1D2B3E` accessible primary for crisp white text, `#334155` primary container) paired with crisp white surfaces (`#FFFFFF`) over a soft cool-neutral canvas (`#F5F3F5`), and subtle warm amber and urgent red semantic states.

- **Primary & Brand:** `#1D2B3E` delivers WCAG AA+ contrast with pure white (`#FFFFFF`) on primary action buttons such as "Order Now" and active toggles. `#059669` is preserved as `emerald-brand` for positive growth accents and icons.
- **Surfaces:** Pure white (`#FFFFFF`) cards over a soft cool-neutral canvas (`#F5F3F5`) keep the layout airy and legible under bright shop lighting, with `#131315` dark-mode surfaces and `#B9C7E0` soft slate-blue accents for comfortable night viewing.
- **Semantic Alerts:** Urgent red (`#BA1A1A` / `#FFDAD6`) highlights items expiring within 5 days and the "Expiring Soon" KPI card. Warm amber (`#B45309` / `#FEF3C7`) signals 14-day expiry warnings and subtle warm accents.

```yaml
colors:
  emerald-brand: "#059669"
  warning: "#B44E1E"
  on-warning: "#FFFFFF"
  warning-container: "#FCE8DD"
  on-warning-container: "#7C2D12"
  warm-accent: "#C25E28"
  light:
    primary: "#1D2B3E"
    on-primary: "#FFFFFF"
    primary-container: "#334155"
    on-primary-container: "#9EADC5"
    secondary: "#595F68"
    on-secondary: "#FFFFFF"
    secondary-container: "#DEE2EE"
    on-secondary-container: "#1D2B3E"
    tertiary: "#38270A"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#503D1E"
    on-tertiary-container: "#C3A881"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F5F3F5"
    on-background: "#1B1B1D"
    surface: "#FFFFFF"
    surface-dim: "#DBD9DB"
    surface-bright: "#FBF9FA"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3F5"
    surface-container: "#EFEDEF"
    surface-container-high: "#EAE7E9"
    surface-container-highest: "#E4E2E4"
    on-surface: "#1B1B1D"
    surface-variant: "#E1E2E9"
    on-surface-variant: "#44474C"
    outline: "#75777D"
    outline-variant: "#C5C6CD"
    inverse-surface: "#303032"
    inverse-on-surface: "#F2F0F2"
    inverse-primary: "#115E59"
  dark:
    primary: "#B9C7E0"
    on-primary: "#233144"
    primary-container: "#334155"
    on-primary-container: "#9EADC5"
    secondary: "#C2C6D1"
    on-secondary: "#2C3139"
    secondary-container: "#424750"
    on-secondary-container: "#B0B5C0"
    tertiary: "#DFC299"
    on-tertiary: "#3F2D10"
    tertiary-container: "#503D1E"
    on-tertiary-container: "#C3A881"
    error: "#E89B96"
    on-error: "#3B1010"
    error-container: "#5C2323"
    on-error-container: "#F2C4C0"
    background: "#131315"
    on-background: "#E4E2E4"
    surface: "#131315"
    surface-dim: "#131315"
    surface-bright: "#39393B"
    surface-container-lowest: "#0E0E10"
    surface-container-low: "#1B1B1D"
    surface-container: "#1F1F21"
    surface-container-high: "#2A2A2B"
    surface-container-highest: "#343536"
    on-surface: "#E4E2E4"
    surface-variant: "#44474C"
    on-surface-variant: "#C5C6CD"
    outline: "#8E9197"
    outline-variant: "#44474C"
    inverse-surface: "#E4E2E4"
    inverse-on-surface: "#303032"
    inverse-primary: "#1E293B"
```

## Typography

**Alata** brings geometric clarity and friendliness to headings and KPI figures, while **Instrument Sans** provides crisp, high-legibility neo-grotesque proportions for item names, stock counts, and action labels. **Source Code Pro** is reserved for tabular codes and SKU identifiers. All numeric values (BDT currency `৳`, stock counts, and day counts) use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Alata"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Alata"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Alata"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Alata"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

A **Fluid Grid** optimized for 390px mobile screens with 16px page margins, 12px card gaps, and 20px section spacing. On wider viewports (`md:` / `lg:`), the layout expands gracefully into a centered multi-column grid (max 1024px) without losing touch-friendly target sizes (minimum 44px height on interactive buttons).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 20px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** and **crisp 1px hairline outlines** (`outline-variant`) rather than heavy drop shadows. Primary cards sit on pure white (`surface`) over a soft off-white canvas (`background`), with subtle `shadow-sm` reserved only for the sticky top navigation bar and primary action cards.

## Shapes

Friendly, approachable geometry: 12px (`md`) rounded corners on cards and alert rows, 8px (`DEFAULT`) on buttons and input controls, and full pill (`9999px`) on status badges and the Shop/Distributor view toggle.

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

Interactions feel immediate and tactile. Button presses and toggle switches respond in 120ms with `ease-out`, while view transitions (such as switching between Shopkeeper View and Distributor View or confirming a restock order) settle cleanly in 200ms. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, practical, and supportive—like a reliable local trade partner.
- **Capitalisation:** Title Case for section headers, KPI labels, and action buttons (`Order Now`, `Call Now`, `Send Restock Request`); Sentence case for AI tips and status descriptions.
- **Terminology:** Use familiar Bangladeshi retail units (`packs`, `jars`, `bags`, `left`), BDT currency (`৳14,850`), and clear local brand names (`PRAN`, `Aarong`, `Fresh`, `Rupchanda`, `ACI`, `Radhuni`).
- **Button and action labels:** Action-oriented verb phrases (`Order Now`, `Call Now`, `Send Restock Request`, `Distributor View`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Alert** → `@components/alert.html` — `alert-info`
- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
