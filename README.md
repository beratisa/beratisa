# Berat Isa — Finance professional & full-stack developer

25+ years in banking and finance (treasury, ALM, corporate finance, regulatory reporting), and the
designer and developer of production software for auto parts trading, accounting/ERP and FX trading.
I build end-to-end: **Flutter** apps (web, mobile, desktop), **Supabase / PostgreSQL** back ends with
row-level security, edge functions, **Docker** stacks, and **Python / Rust** services.

🌐 [b2bizconsult.com](https://b2bizconsult.com) · ✉️ [sales@b2bizconsult.com](mailto:sales@b2bizconsult.com)

> Source code of these projects is private (commercial products). Walk-throughs and code reviews are available on request.

---

## Projects

| | Project | Try it |
|---|---|---|
| 🌐 | [b2bizconsult.com](#-b2bizconsultcom--product-website-9-languages) — product website for the AutoParts SaaS, 9 languages | [b2bizconsult.com/en](https://b2bizconsult.com/en/) |
| 🚗 | [AutoISA — Autoparts 360](#-autoisa--autoparts-360) — B2C / B2B auto parts platform | [auto-isa.com](https://auto-isa.com) |
| 📦 | [AutoPartsDropShiper](#-autopartsdropshiper--dropship-storefront) — dropship storefront, Autodoc-first, request-for-offer | [autodropshipdemo.web.app](https://autodropshipdemo.web.app) |
| 🛒 | [Multi-site auto parts marketplace](#-multi-site-auto-parts-marketplace--6-live-demos) — 6 branded web shops on one back end | [6 live demos](#-multi-site-auto-parts-marketplace--6-live-demos) |
| 📊 | [B2biz Accounting, ERP, HR & Fleet](#-b2biz-accounting-erp-hr--fleet) — IFRS accounting for Kosovo · North Macedonia · Albania | Docker (demo on request) |
| 📈 | [TradingBot 0.2 — FX desk & financial dashboard](#-tradingbot-02--fx-desk--financial-dashboard) | Docker (demo on request) |

---

## 🌐 b2bizconsult.com — product website (9 languages)

**Live:** [b2bizconsult.com/en](https://b2bizconsult.com/en/) · [6 live demos](https://b2bizconsult.com/demo/en/) · [price list](https://b2bizconsult.com/pricing/en) · [book a demo](https://b2bizconsult.com/cal/)

Marketing and sales site for the AutoParts 360 SaaS, hand-built static site on **Cloudflare Pages**.

- **9 languages** (English, German, French, Italian, Greek, Swedish, Croatian, Albanian, Macedonian) with language memory, `?lang=` links, hreflang / canonical tags and a full sitemap
- Interactive product sections built in HTML / CSS / SVG / JS: live stock-sync animation, VIN demo, phone mock-ups, ERP / HR / fleet, warehouse and POS
- Seven product videos, five-tier price list plus standalone Accounting and HR plans, light / dark theme
- **6-demo landing page** with per-language Open Graph images and campaign short links (`/6demos=en`); Google Calendar demo booking
- Cloudflare `_redirects` / `_headers`, Email Routing; no framework, no build step, fast on mobile

---

## 🚗 AutoISA — Autoparts 360

**Live:** [auto-isa.com](https://auto-isa.com)

SaaS platform for auto parts dealers: one system for B2C retail, a B2B partner network
(wholesale, repair shops, mechanics), in-store sales and inventory. Marketed by B2bizConsult as *Autoparts 360*.

- **Flutter** (web / PWA, desktop, mobile) on **Supabase** (PostgreSQL, Auth with Google / Facebook, RLS, storage, edge functions)
- Global search across parts, oils, filters and accessories by **OEM, article number, VIN, barcode**; role-based rate limits
- **Autodoc / TecDoc API** integration through a budgeted edge function: brand-matched photos, OEM equivalents cross-reference, vehicle fitment and **VIN → "My Garage"** with *COMPATIBLE* badges
- **AdminPro** back office: frozen-column data grid with expandable API "jumbotron", offers with RB1 / RB2 / RB3 rebates, sales book, customers and sub-users, CSV import with validation and rollback, purchase book with PDF
- **B2B portal**: client-specific prices, credit limits, partner categories, dropship partners
- Multi-language (Albanian, Macedonian, English, Turkish), purchase / sales ledgers for Kosovo, Albania and North Macedonia, daily FX rates

---

## 📦 AutoPartsDropShiper — dropship storefront

**Live:** [autodropshipdemo.web.app](https://autodropshipdemo.web.app)

A variant of the platform for a seller who holds no stock: the catalogue comes from the Autodoc API first,
local stock second, and every card is **"Request offer"** instead of a price.

- Autodoc-style **brand → model → engine** selector (curated brand list, engines grouped by fuel) and **VIN** search
- Vehicle categories with fitment lookup; *COMPATIBLE* badges for the chosen car
- Offer-request basket and ticket flow; dropship **partner dashboard** (partners, commission, lead times, late tickets) for admins
- Backups: Supabase cron → GitHub Actions → Cloudflare R2 (daily / month-end retention), restorable on any PostgreSQL server

---

## 🛒 Multi-site auto parts marketplace — 6 live demos

One Flutter code base and one Supabase project serving **six independently branded web shops**.
Each shop has its own users, customers, suppliers, prices, campaigns and storage, isolated by
**PostgreSQL row-level security**; one login works on every shop.

| # | Demo | Desktop | Mobile view* |
|---|---|---|---|
| 1 | AutoDita | [2602web1-b2biz.web.app](https://2602web1-b2biz.web.app) | [phone frame](https://2602web1-b2biz.web.app/mobile.html?lang=en) |
| 2 | Parts Catalogue | [web2-b2biz.web.app](https://web2-b2biz.web.app) | [phone frame](https://web2-b2biz.web.app/mobile.html?lang=en) |
| 3 | Garage | [web3-b2biz.web.app](https://web3-b2biz.web.app) | [phone frame](https://web3-b2biz.web.app/mobile.html?lang=en) |
| 4 | Track | [web4-b2biz.web.app](https://web4-b2biz.web.app) | [phone frame](https://web4-b2biz.web.app/mobile.html?lang=en) |
| 5 | Black Edition | [web5-b2biz.web.app](https://web5-b2biz.web.app) | [phone frame](https://web5-b2biz.web.app/mobile.html?lang=en) |
| 6 | Pink Pop | [web6-b2biz.web.app](https://web6-b2biz.web.app) | [phone frame](https://web6-b2biz.web.app/mobile.html?lang=en) |

\*Opens the shop inside a 390 × 844 phone frame, so the mobile layout can be seen on a desktop. Add `?lang=en` (or `sq`, `mk`, `de`) to any shop link to choose its language.

**Try:** search `1K0 698 151`, `BOSCH` or `W 712/95` · choose a vehicle and a category · add to cart and check out ·
open the menu ☰ → **Back office demo** for **AdminPro** and the **B2B portal** on sample data (best on desktop).

- Supplier offer feeds (CSV / API) → pricing rules (markup or commission model, per shop / supplier / brand / category / customer tier) → best offer per part number
- Global search: part no. / OEM / brand / description + exact **EAN barcode**, vendor-number → OEM triangulation that pins the typed supplier number and its same-OEM siblings, local-stock fallback, and a debounced, local-first **OEM-equivalents** lookup (paid API only when nothing is stocked)
- Cart, checkout (cash on delivery), orders, coupons / UTM capture, per-shop marketing consent
- Shared multi-language layer (Albanian, Macedonian, English, German); each shop has its own theme, layout, logo, fonts and copy
- Back office demo: AdminPro with product photos, expandable OEM detail panel with catalogue photos and replacements, offers, customers; B2B price lookup with hold-to-reveal client price (RB1 / RB2 / RB3)

---

## 📊 B2biz Accounting, ERP, HR & Fleet

IFRS accounting + ERP for **Kosovo · North Macedonia · Albania** — Flutter (web, macOS, Windows, Linux, Android, iOS)
on its own PostgreSQL database, fully containerised with **Docker** (PostgreSQL 16, PostgREST, nginx gateway, Deno connector) and VS Code Dev Container.

- **Country chosen at installation** → chart of accounts (102 IFRS accounts with statutory Albanian / Macedonian names), VAT codes, currency, tax-ID validation, statutory deadlines
- **Ledger kernel in the database**: idempotent posting RPC, gapless numbering, deferred double-entry check, immutable journals (Red Storno), period states up to hard close, one-click month-end, IAS 21 FX revaluation, IFRS 16 leases
- **O2C / P2P**: credit-limit gate, 3-way match, reverse charge, **ISO 20022 pain.001** payment batches, **camt.053** bank import with auto-matching
- **Inventory** with FIFO lots per location and staff custodian, IFRS 9 ECL and IAS 2 NRV aging
- **Governance**: 5-level approval matrix with parallel forks and 2-of-N, DB-enforced segregation of duties, SHA-256 hash-chained audit log
- **Fiscal compliance** XK / MK (fiscal records, offline deadlines, cash limits, e-Faktura status)
- **HR & payroll** XK / MK / AL (contracts, leave with public holidays, reviews, loans, advances, per diem, bonuses incl. IFRS 2, onboarding, budgets, whistleblowing) on a 4-eye engine
- **Fleet management** (VIN register, driver licence/CPC gatekeeper, booking calendars with .ics, maintenance and tyres, depreciation, TCO)
- **Event bridge**: idempotent inbox / outbox; read-only connector that turns AutoISA sales and payments into journal entries
- Tested: SQL test suites, app-contract check, Flutter tests of every page in 3 countries × 3 languages × light / dark

---

## 📈 TradingBot 0.2 — FX desk & financial dashboard

G10 FX trading desk and financial aggregator, one `docker compose up`.

- **Flutter** client for Android, iOS, macOS, Windows, Linux and web: Markets, Desk (paper trading + webhooks), Agents, Calendar, Account; Black / Grey / White themes; Supabase Realtime with REST polling fallback
- **Self-hosted Supabase** (PostgreSQL, PostgREST, Auth with Google, Realtime, pg_cron) with row-level security and service roles
- **Rust** TradingView webhook receiver (constant-time passphrase check, de-duplication, millisecond response)
- **Python** desk engine with a scheduler (four daily cycles), market-data fetchers and reports; bridge that mirrors engine output into PostgreSQL and runs "Run now" commands from the app
- **Quant level 1**: six quant methods combined into a BUY / SELL / HOLD / DO NOTHING matrix on 15M · 1H · 4H · 1D with a paper blotter
- Pine Script strategies for TradingView (EUR/USD, mean-reversion, macro-driven); Caddy gateway and Cloudflare tunnel for remote access

---

## Tech stack

**Front end:** Flutter / Dart (web, PWA, Android, iOS, macOS, Windows, Linux) ·
**Back end:** Supabase, PostgreSQL (RLS, `SECURITY DEFINER` RPCs, triggers, pg_cron), PostgREST, Deno / TypeScript edge functions ·
**Services:** Python, Rust · **Infra:** Docker Compose, nginx / Caddy, Firebase Hosting, Cloudflare (Pages, tunnels, R2 backups), GitHub Actions ·
**Integrations:** Autodoc / TecDoc (RapidAPI), TradingView, ISO 20022, Google / Facebook OAuth ·
**Domain:** IFRS, VAT and fiscalisation (XK / MK / AL), treasury, ALM, regulatory reporting
