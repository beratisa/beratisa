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
| 🌐 | [b2bizconsult.com](#-b2bizconsultcom--product-website-9-languages) — product website for the AutoParts ,ERP, Accounting , HR SaaS, 9 languages | [b2bizconsult.com/en](https://b2bizconsult.com/en/) |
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

<table>
<tr><td width="50%" valign="top"><a href="screenshots/live_b2biz_home.jpg"><img src="screenshots/live_b2biz_home.jpg" alt="Home page"></a><br><sub>Home page</sub></td><td width="50%" valign="top"><a href="screenshots/live_b2biz_erp.jpg"><img src="screenshots/live_b2biz_erp.jpg" alt="Accounting / ERP section"></a><br><sub>Accounting / ERP section</sub></td></tr>
</table>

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

<table>
<tr><td width="50%" valign="top"><a href="screenshots/live_autoisa_desktop.jpg"><img src="screenshots/live_autoisa_desktop.jpg" alt="Web shop — desktop"></a><br><sub>Web shop — desktop</sub></td><td width="50%" valign="top"><a href="screenshots/autoisa_admin_oem_api.jpg"><img src="screenshots/autoisa_admin_oem_api.jpg" alt="AdminPro: inventory + Autodoc API results by OEM"></a><br><sub>AdminPro: inventory + Autodoc API results by OEM</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/autoisa_offer_builder.jpg"><img src="screenshots/autoisa_offer_builder.jpg" alt="Offer builder with RB1 / RB2 rebates"></a><br><sub>Offer builder with RB1 / RB2 rebates</sub></td><td width="50%" valign="top"><a href="screenshots/autoisa_rebate_matrix.jpg"><img src="screenshots/autoisa_rebate_matrix.jpg" alt="Rebate matrix by tier and margin class"></a><br><sub>Rebate matrix by tier and margin class</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/autoisa_b2b_portal.jpg"><img src="screenshots/autoisa_b2b_portal.jpg" alt="B2B portal: search with OEM replacements"></a><br><sub>B2B portal: search with OEM replacements</sub></td><td width="50%" valign="top"><a href="screenshots/autoisa_eshop_desktop.jpg"><img src="screenshots/autoisa_eshop_desktop.jpg" alt="Oils catalogue with filters"></a><br><sub>Oils catalogue with filters</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/autoisa_sales_audit.jpg"><img src="screenshots/autoisa_sales_audit.jpg" alt="Sales audit: who did what, by hour"></a><br><sub>Sales audit: who did what, by hour</sub></td><td width="50%" valign="top"><a href="screenshots/autoisa_sales_reports.jpg"><img src="screenshots/autoisa_sales_reports.jpg" alt="Sales reports and observations"></a><br><sub>Sales reports and observations</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/autoisa_sales_receipts.jpg"><img src="screenshots/autoisa_sales_receipts.jpg" alt="Sales & receipts"></a><br><sub>Sales & receipts</sub></td><td width="50%" valign="top"><a href="screenshots/autoisa_receivables_ageing.jpg"><img src="screenshots/autoisa_receivables_ageing.jpg" alt="Receivables ageing"></a><br><sub>Receivables ageing</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/autoisa_customers_gdpr.jpg"><img src="screenshots/autoisa_customers_gdpr.jpg" alt="Customer management with GDPR masking"></a><br><sub>Customer management with GDPR masking</sub></td><td width="50%" valign="top"><a href="screenshots/wms_receive.jpg"><img src="screenshots/wms_receive.jpg" alt="Warehouse app: receive by invoice"></a><br><sub>Warehouse app: receive by invoice</sub></td></tr>
</table>

<table>
<tr><td width="25%" valign="top"><a href="screenshots/live_autoisa_mobile.jpg"><img src="screenshots/live_autoisa_mobile.jpg" alt="Mobile web"></a><br><sub>Mobile web</sub></td><td width="25%" valign="top"><a href="screenshots/autoisa_eshop_mobile.jpg"><img src="screenshots/autoisa_eshop_mobile.jpg" alt="Mobile: vehicle selector"></a><br><sub>Mobile: vehicle selector</sub></td><td width="25%" valign="top"><a href="screenshots/autoisa_ios_vin.jpg"><img src="screenshots/autoisa_ios_vin.jpg" alt="iOS: VIN lookup"></a><br><sub>iOS: VIN lookup</sub></td><td width="25%" valign="top"><a href="screenshots/wms_lookup.jpg"><img src="screenshots/wms_lookup.jpg" alt="Warehouse app: scan lookup"></a><br><sub>Warehouse app: scan lookup</sub></td></tr>
</table>

---

## 📦 AutoPartsDropShiper — dropship storefront

**Live:** [autodropshipdemo.web.app](https://autodropshipdemo.web.app)

A variant of the platform for a seller who holds no stock: the catalogue comes from the Autodoc API first,
local stock second, and every card is **"Request offer"** instead of a price.

- Autodoc-style **brand → model → engine** selector (curated brand list, engines grouped by fuel) and **VIN** search
- Vehicle categories with fitment lookup; *COMPATIBLE* badges for the chosen car
- Offer-request basket and ticket flow; dropship **partner dashboard** (partners, commission, lead times, late tickets) for admins
- Backups: Supabase cron → GitHub Actions → Cloudflare R2 (daily / month-end retention), restorable on any PostgreSQL server

<table>
<tr><td width="50%" valign="top"><a href="screenshots/live_dropship_desktop.jpg"><img src="screenshots/live_dropship_desktop.jpg" alt="Storefront — request-offer catalogue"></a><br><sub>Storefront — request-offer catalogue</sub></td><td width="50%" valign="top"><a href="screenshots/dropship_reports.jpg"><img src="screenshots/dropship_reports.jpg" alt="Reports: health score and insights"></a><br><sub>Reports: health score and insights</sub></td></tr>
<tr><td width="100%" valign="top"><a href="screenshots/dropship_aging.jpg"><img src="screenshots/dropship_aging.jpg" alt="Partner dashboard: ageing and late shipments"></a><br><sub>Partner dashboard: ageing and late shipments</sub></td></tr>
</table>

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

<table>
<tr><td width="33%" valign="top"><a href="screenshots/live_site1_desktop.jpg"><img src="screenshots/live_site1_desktop.jpg" alt="1 · AutoDita"></a><br><sub>1 · AutoDita</sub></td><td width="33%" valign="top"><a href="screenshots/live_site2_desktop.jpg"><img src="screenshots/live_site2_desktop.jpg" alt="2 · Parts Catalogue"></a><br><sub>2 · Parts Catalogue</sub></td><td width="33%" valign="top"><a href="screenshots/live_site3_desktop.jpg"><img src="screenshots/live_site3_desktop.jpg" alt="3 · Garage"></a><br><sub>3 · Garage</sub></td></tr>
<tr><td width="33%" valign="top"><a href="screenshots/live_site4_desktop.jpg"><img src="screenshots/live_site4_desktop.jpg" alt="4 · Track"></a><br><sub>4 · Track</sub></td><td width="33%" valign="top"><a href="screenshots/live_site5_desktop.jpg"><img src="screenshots/live_site5_desktop.jpg" alt="5 · Black Edition"></a><br><sub>5 · Black Edition</sub></td><td width="33%" valign="top"><a href="screenshots/live_site6_desktop.jpg"><img src="screenshots/live_site6_desktop.jpg" alt="6 · Pink Pop"></a><br><sub>6 · Pink Pop</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/live_demo_adminpro.jpg"><img src="screenshots/live_demo_adminpro.jpg" alt="Back-office demo: AdminPro grid"></a><br><sub>Back-office demo: AdminPro grid</sub></td><td width="50%" valign="top"><a href="screenshots/live_demo_adminpro_oem.jpg"><img src="screenshots/live_demo_adminpro_oem.jpg" alt="OEM detail panel with catalogue photos"></a><br><sub>OEM detail panel with catalogue photos</sub></td></tr>
</table>

<table>
<tr><td width="33%" valign="top"><a href="screenshots/live_site1_mobile.jpg"><img src="screenshots/live_site1_mobile.jpg" alt="AutoDita — mobile"></a><br><sub>AutoDita — mobile</sub></td><td width="33%" valign="top"><a href="screenshots/live_site4_mobile.jpg"><img src="screenshots/live_site4_mobile.jpg" alt="Track — mobile"></a><br><sub>Track — mobile</sub></td><td width="33%" valign="top"><a href="screenshots/live_site6_mobile.jpg"><img src="screenshots/live_site6_mobile.jpg" alt="Pink Pop — mobile"></a><br><sub>Pink Pop — mobile</sub></td></tr>
</table>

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

<table>
<tr><td width="50%" valign="top"><a href="screenshots/erp_dashboard.jpg"><img src="screenshots/erp_dashboard.jpg" alt="Dashboard"></a><br><sub>Dashboard</sub></td><td width="50%" valign="top"><a href="screenshots/erp_ledger.jpg"><img src="screenshots/erp_ledger.jpg" alt="General ledger (immutable, Red Storno)"></a><br><sub>General ledger (immutable, Red Storno)</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/erp_sales.jpg"><img src="screenshots/erp_sales.jpg" alt="Sales & receivables (IFRS 15)"></a><br><sub>Sales & receivables (IFRS 15)</sub></td><td width="50%" valign="top"><a href="screenshots/erp_banking.jpg"><img src="screenshots/erp_banking.jpg" alt="Banking: camt.053 import, pain.001 batches"></a><br><sub>Banking: camt.053 import, pain.001 batches</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/erp_approvals.jpg"><img src="screenshots/erp_approvals.jpg" alt="Approvals with DB-enforced segregation of duties"></a><br><sub>Approvals with DB-enforced segregation of duties</sub></td><td width="50%" valign="top"><a href="screenshots/erp_payroll.jpg"><img src="screenshots/erp_payroll.jpg" alt="Payroll with 4-eye approval"></a><br><sub>Payroll with 4-eye approval</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/erp_hr.jpg"><img src="screenshots/erp_hr.jpg" alt="HR dashboard"></a><br><sub>HR dashboard</sub></td><td width="50%" valign="top"><a href="screenshots/erp_fleet.jpg"><img src="screenshots/erp_fleet.jpg" alt="Fleet management"></a><br><sub>Fleet management</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/erp_reports.jpg"><img src="screenshots/erp_reports.jpg" alt="Financial reports: trial balance, P&L, balance sheet"></a><br><sub>Financial reports: trial balance, P&L, balance sheet</sub></td><td width="50%" valign="top"><a href="screenshots/erp_fiscal.jpg"><img src="screenshots/erp_fiscal.jpg" alt="Fiscal compliance (ATK)"></a><br><sub>Fiscal compliance (ATK)</sub></td></tr>
</table>

<table>
<tr><td width="50%" valign="top"><a href="screenshots/erp_mobile_dashboard.jpg"><img src="screenshots/erp_mobile_dashboard.jpg" alt="Mobile: dashboard"></a><br><sub>Mobile: dashboard</sub></td><td width="50%" valign="top"><a href="screenshots/erp_mobile_payroll.jpg"><img src="screenshots/erp_mobile_payroll.jpg" alt="Mobile: payroll"></a><br><sub>Mobile: payroll</sub></td></tr>
</table>

---

## 📈 TradingBot 0.2 — FX desk & financial dashboard

G10 FX trading desk and financial aggregator, one `docker compose up`.

- **Flutter** client for Android, iOS, macOS, Windows, Linux and web: Markets, Desk (paper trading + webhooks), Agents, Calendar, Account; Black / Grey / White themes; Supabase Realtime with REST polling fallback
- **Self-hosted Supabase** (PostgreSQL, PostgREST, Auth with Google, Realtime, pg_cron) with row-level security and service roles
- **Rust** TradingView webhook receiver (constant-time passphrase check, de-duplication, millisecond response)
- **Python** desk engine with a scheduler (four daily cycles), market-data fetchers and reports; bridge that mirrors engine output into PostgreSQL and runs "Run now" commands from the app
- **Quant level 1**: six quant methods combined into a BUY / SELL / HOLD / DO NOTHING matrix on 15M · 1H · 4H · 1D with a paper blotter
- Pine Script strategies for TradingView (EUR/USD, mean-reversion, macro-driven); Caddy gateway and Cloudflare tunnel for remote access

<table>
<tr><td width="50%" valign="top"><a href="screenshots/tb_agents_grid.jpg"><img src="screenshots/tb_agents_grid.jpg" alt="10-agent decision grid across the G10 pairs"></a><br><sub>10-agent decision grid across the G10 pairs</sub></td><td width="50%" valign="top"><a href="screenshots/tb_agents_eurusd.jpg"><img src="screenshots/tb_agents_eurusd.jpg" alt="Agent statements for one pair, with the desk-lead summary"></a><br><sub>Agent statements for one pair, with the desk-lead summary</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/tb_agents_decision_path.jpg"><img src="screenshots/tb_agents_decision_path.jpg" alt="Decision path: Chartist → Sceptic → Guardian → Architect"></a><br><sub>Decision path: Chartist → Sceptic → Guardian → Architect</sub></td><td width="50%" valign="top"><a href="screenshots/tb_agents_chain.jpg"><img src="screenshots/tb_agents_chain.jpg" alt="Decision chain: each agent passes its statement to the next"></a><br><sub>Decision chain: each agent passes its statement to the next</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/tb_agents_cycles.jpg"><img src="screenshots/tb_agents_cycles.jpg" alt="Scheduled agent cycles (Europe open, London peak, NY overlap, US close)"></a><br><sub>Scheduled agent cycles (Europe open, London peak, NY overlap, US close)</sub></td><td width="50%" valign="top"><a href="screenshots/tb_agents_health.jpg"><img src="screenshots/tb_agents_health.jpg" alt="Service health: bridge, desk, quant, stocks, webhook"></a><br><sub>Service health: bridge, desk, quant, stocks, webhook</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/tb_desk_picker.jpg"><img src="screenshots/tb_desk_picker.jpg" alt="Desk picker: G10 FX and US / Europe equities"></a><br><sub>Desk picker: G10 FX and US / Europe equities</sub></td><td width="50%" valign="top"><a href="screenshots/tb_markets.jpg"><img src="screenshots/tb_markets.jpg" alt="Markets: live TradingView chart"></a><br><sub>Markets: live TradingView chart</sub></td></tr>
</table>

<table>
<tr><td colspan="2"><b>Stocks desk — 28 US and European large caps</b></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/tbs_agent_grid.jpg"><img src="screenshots/tbs_agent_grid.jpg" alt="Daily agent grid: 25 names × 11 agents"></a><br><sub>Daily agent grid: 25 names × 11 agents</sub></td><td width="50%" valign="top"><a href="screenshots/tbs_agents.jpg"><img src="screenshots/tbs_agents.jpg" alt="10-agent decision grid for equities"></a><br><sub>10-agent decision grid for equities</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/tbs_market_review.jpg"><img src="screenshots/tbs_market_review.jpg" alt="Market review: S&P 500, Nasdaq 100, Magnificent 7"></a><br><sub>Market review: S&P 500, Nasdaq 100, Magnificent 7</sub></td><td width="50%" valign="top"><a href="screenshots/tbs_earnings.jpg"><img src="screenshots/tbs_earnings.jpg" alt="Earnings scorecard by company"></a><br><sub>Earnings scorecard by company</sub></td></tr>
<tr><td width="50%" valign="top"><a href="screenshots/tbs_heatmap.jpg"><img src="screenshots/tbs_heatmap.jpg" alt="Heatmap, sector rotation and indices"></a><br><sub>Heatmap, sector rotation and indices</sub></td><td width="50%" valign="top"><a href="screenshots/tbs_forecasts.jpg"><img src="screenshots/tbs_forecasts.jpg" alt="Forecast poll: weekly analyst consensus"></a><br><sub>Forecast poll: weekly analyst consensus</sub></td></tr>
<tr><td width="100%" valign="top"><a href="screenshots/tbs_quant_matrix.jpg"><img src="screenshots/tbs_quant_matrix.jpg" alt="Quant level 1: strategy × timeframe matrix"></a><br><sub>Quant level 1: strategy × timeframe matrix</sub></td></tr>
</table>

---

## Tech stack

**Front end:** Flutter / Dart (web, PWA, Android, iOS, macOS, Windows, Linux) ·
**Back end:** Supabase, PostgreSQL (RLS, `SECURITY DEFINER` RPCs, triggers, pg_cron), PostgREST, Deno / TypeScript edge functions ·
**Services:** Python, Rust · **Infra:** Docker Compose, nginx / Caddy, Firebase Hosting, Cloudflare (Pages, tunnels, R2 backups), GitHub Actions ·
**Integrations:** Autodoc / TecDoc (RapidAPI), TradingView, ISO 20022, Google / Facebook OAuth ·
**Domain:** IFRS, VAT and fiscalisation (XK / MK / AL), treasury, ALM, regulatory reporting
