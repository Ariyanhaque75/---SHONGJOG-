# সংযোগ - (SHONGJOG)

**Smart Inventory, Expiry Risk Alerts & Direct B2B Restock for Bangladesh's Neighborhood *Mudi Dokans* & FMCG Distributors**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Event: Aethermind 2026](https://img.shields.io/badge/Aethermind%202026-Round%201%20Static%20Mockup-1D2B3E)](https://aethermind.bracucc.org)
[![Category: 2.3 FMCG & Retail](https://img.shields.io/badge/Category-2.3%20Daily%20Goods%20%26%20Retail-059669)](#competition-alignment--sdg-impact)

> **Aethermind 2026 Round 1 Compliance Notice (Strict Rule 3.2 & 5.3):**  
> Prior to **December 11, 2026 at 12:00 PM**, this public repository contains **only the static Round 1 frontend UI/UX mockup and documentation**. In strict compliance with Section 3.2 and Section 5.3 of the Aethermind 2026 Official Rulebook, **no backend server, database schema, external API integration, or AI/ML model code** is included in this Round 1 submission. All interactive flows (demo reset, restock cart, order tracking, profile updates, and analytics calculations) run purely client-side using static sample data and browser `localStorage`.

---

## Project Overview

In Bangladesh, the daily goods (FMCG) supply chain relies on millions of neighborhood grocery shops (*Mudi Dokans*). Most small shopkeepers still track inventory manually, leading to frequent stock-outs on fast-moving essentials, shelf-expiry losses, and fragmented ordering from distributors.

**সংযোগ - (SHONGJOG)** bridges shopkeepers and FMCG distributors through a unified, mobile-first and desktop-responsive B2B retail platform featuring:
- **Dual Role Workspace**: Dedicated portals for **Shopkeepers** and **Distributors** (accessible via OTP demo flow or instant **View Demo Without Login**, which resets demo data cleanly on each launch).
- **Urgent Stock & Expiry Alerts**: Low-to-high quantity alerts with one-tap restocking, customizable distributor threshold levels, and expiry-clearance alerts.
- **Direct B2B Restock Cart & 4-Stage Order Tracking**: Shopkeepers place orders directly into grouped distributor carts; distributors accept, pack, dispatch, and update live delivery tracking notes across both dashboards.
- **Daily & Monthly Profit Analytics**: Interactive timeframe comparisons, net profit/loss calculator, and area-wise demand forecasting views.
- **Transparent Tiered SaaS Plans**:
  - **Shopkeeper Plans**: `Basic` (৳0/mo — up to 100 products, 5 distributors), `Pro` (৳750/mo — up to 500 items, 10 distributors), `Max` (৳1,200/mo — up to 2,000 items, 30 distributors).
  - **Distributor Plans**: `Basic` (৳0/mo — up to 50 stores, 500 products), `Pro` (৳1,000/mo — up to 150 stores, 1,200 products), `Max` (৳2,000/mo — up to 500 stores, 2,000 products).
- **Light & Dark Mode + Bilingual UI**: Full Light & Dark theme coverage with English/বাংলা navigation support.

---

## Competition Alignment & SDG Impact

- **Competition:** [Aethermind 2026 — The National Innovation Challenge](https://aethermind.bracucc.org) (Hosted by BRAC University Computer Club — BUCC)
- **Category:** **2.3 Daily Goods (FMCG) and Retail**
- **UN Sustainable Development Goals (SDGs):**
  - **SDG 8 — Target 8.3** *(Promote development-oriented policies and digital tools that support productive activities, entrepreneurship, and the formalization and growth of micro-, small-, and medium-sized enterprises)*: Equips neighborhood *Mudi Dokans* with digital stock, B2B ordering, and profit visibility without complex hardware.
  - **SDG 12 — Target 12.3** *(Halve per capita global food waste and reduce food losses along production and supply chains)*: Helps shops and distributors detect near-expiry FMCG inventory early and clear stock before spoilage.

---

## Submission Links (Round 1)

- **Team Name:** `<!-- Add Your Team Name -->`
- **Live Static Prototype:** `<!-- Add Your Vercel / Netlify / GitHub Pages URL -->`
- **Lean Canvas / Pitch Deck (PDF):** `<!-- Add Public Google Drive PDF Link -->`
- **3-Minute Video Pitch (YouTube):** `<!-- Add Public/Unlisted YouTube Link -->`

---

## Pages & Routes (Static Round 1 Prototype)

| Screen | Light Mode | Dark Mode |
| --- | --- | --- |
| Entry / Redirect | [index.html](./index.html) | — |
| Welcome & Role Login | [WelcomeLogin.html](./welcome-login/WelcomeLogin.html) | [WelcomeLoginDark.html](./welcome-login-dark/WelcomeLoginDark.html) |
| Shopkeeper Dashboard | [ShopkeeperDashboard.html](./shopkeeper-dashboard/ShopkeeperDashboard.html) | [ShopkeeperDashboardDark.html](./shopkeeper-dashboard-dark/ShopkeeperDashboardDark.html) |
| Distributor Dashboard | [DistributorDashboard.html](./distributor-dashboard/DistributorDashboard.html) | [DistributorDashboardDark.html](./distributor-dashboard-dark/DistributorDashboardDark.html) |
| Restock Cart & Orders | [RestockCart.html](./restock-cart/RestockCart.html) | [RestockCartDark.html](./restock-cart-dark/RestockCartDark.html) |
| Add New Stock (Scan UI) | [AddStock.html](./add-stock/AddStock.html) | [AddStockDark.html](./add-stock-dark/AddStockDark.html) |
| Sales & Profit Analytics | [SalesAnalytics.html](./sales-analytics/SalesAnalytics.html) | [SalesAnalyticsDark.html](./sales-analytics-dark/SalesAnalyticsDark.html) |
| Plans & Pricing (Shopkeeper) | [PricingPlans.html](./pricing-plans/PricingPlans.html) | [PricingPlansDark.html](./pricing-plans-dark/PricingPlansDark.html) |
| Plans & Pricing (Distributor) | [DistributorPricingPlans.html](./pricing-plans/DistributorPricingPlans.html) | [DistributorPricingPlansDark.html](./pricing-plans-dark/DistributorPricingPlansDark.html) |
| Color Palette Reference | [ColorPalette.html](./design-system/ColorPalette.html) | — |

Design system documentation: [docs/shongjog_design_system.md](./docs/shongjog_design_system.md)

---

## Planned Round 3 Architecture (Dec 11 – Dec 20 Build Phase)

> *Note: None of the backend/AI components below exist in this repository prior to December 11, 2026 at 12:00 PM.*

During the official 10-day Round 3 building window, the team plans to implement:
- **Backend & Database:** REST/GraphQL APIs with persistent relational storage for shop inventories, distributor catalogs, batch expiry dates, and real-time order state transitions.
- **Custom AI Engine (Beyond Prompt Wrappers):** Domain-specific expiry-risk scoring, demand forecasting per retail zone using historical order velocity, and OCR/barcode batch-date extraction on stock intake.

---

## Local Preview & Deployment

### Run Locally
Zero build step required. Serve the root folder using any static file server:

```bash
# Node.js
npx serve .

# Or Python
python -m http.server 8080
```

Then open `http://localhost:3000` (for `serve`) or `http://localhost:8080` (for Python).

### Static Hosting
- **Vercel** (`vercel.json` included): Import the repository with **Framework Preset: Other**, leave Build Command empty, Output Directory `.` (or run `npx vercel --prod`).
- **Netlify** (`netlify.toml` included): Connect the repository or drag-and-drop into Netlify Drop (`publish = "."`).
- **GitHub Pages** (`.nojekyll` included): Push to a public repository and enable **Settings → Pages → Deploy from a branch** (`main` / `/ (root)`).

---

## Tools, Libraries & AI Usage Disclosure (Section 7.2)

In full compliance with **Section 7.2 (Rules for Using AI and Outside Tools)** of the Aethermind 2026 Official Rulebook:

- **Frontend Styling & Icons (Open-Source / Public CDNs):**
  - [Tailwind CSS](https://tailwindcss.com/) (Play CDN + `forms`, `container-queries` plugins)
  - [Google Fonts](https://fonts.google.com/) (`Alata`, `Instrument Sans`, `Hind Siliguri`, `Noto Sans Bengali`, `Jost`, `Source Code Pro`)
  - [Google Material Symbols Outlined](https://fonts.google.com/icons)
- **AI-Assisted Tools Used:**
  - **Google Stitch**: Used for initial UI/UX wireframe exploration and layout prototyping.
  - **Antigravity (AI Coding Assistant)**: Used to refactor, structure, and organize the static HTML/CSS/JS frontend prototype, responsive layouts, and documentation.
- **Media / Assets:**
  - Brand logo (`assets/shongjog-logo.png`) and visual mockups are used solely for prototype presentation. Any AI-generated visual media used in our pitch deck or video will be clearly labeled as required by Section 7.2.

---

## Team & Fair Play Compliance (Section 1.0, 5.2 & 7.3)

- Repository created on or after **November 25, 2026**.
- All team members are current undergraduate students participating in **Aethermind 2026** and commit directly from their own GitHub accounts during the build phase.

---

## License

This project is open-source under the [MIT License](./LICENSE).
