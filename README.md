# ProfitEdge Pro — DEPL Production Profitability Intelligence

**Dynamic Engineers Pvt Ltd** | Kolkata, India | Est. 1958
*"Delivering Comfort on time since 1958"*

---

## What is ProfitEdge Pro?

ProfitEdge Pro is a **single-page production profitability dashboard** built for Dynamic Engineers Pvt Ltd (DEPL), an OEM fan manufacturer producing 16″ Falcon, 18″ Tor, and 20″ Farrata fans for brands including Crompton, Havells, Almonard, Orient, Goldmedal, and Singer.

It connects live to Google Sheets data and provides real-time GP (Gross Profit) analysis, production priority ranking, customer scorecards, dispatch tracking, and cost intelligence — all in one browser tab.

---

## Key Features

### 📊 18 Analysis Panels
- **Command Center** — Executive dashboard with priority ranking, dispatch progress, KPIs
- **Margin Analysis** — All models ranked by GP% with rate vs ZBC comparison
- **Model Profit** — Aggregated model-wise profitability summary
- **Customer Profit** — Customer-wise GP with revised ZBC and remarks
- **Pareto 80/20** — Identify models driving 80% of GP
- **Material Mix** — Copper vs Aluminium profitability comparison
- **Target Price** — Calculate break-even and target selling rates
- **Pricing Simulator** — What-if rate change impact analysis
- **Scoreboard** — Customer ranking with star ratings (0-100 score)
- **Cost Master** — Full ZBC (Zero Based Cost) database
- **Delivery Risk** — Dispatch gap and pending order monitor
- **GP Trend** — Month-over-month GP% trend with charts
- **Performance Trend** — Customer-wise MoM comparison with GP/Fan
- **Reports** — Centralized download hub
- **Profit Per X** — Line-wise allocation optimizer
- **ZBC Simulator** — Component-level cost change modeler
- **Line Performance Intelligence** — Live OEE tracking from dispatch sheet
- **Gamification** — Daily streak, achievement badges, GP thermometer, mood ring

### 📥 Export Capabilities
- **PDF** — Per-tab branded PDF with watermarks and DEPL letterhead
- **CEO Brief** — 1-page executive summary PDF with Avg GP/Fan
- **Scoreboard PDF** — Individual customer scorecards with model details
- **Excel** — 14-sheet workbook export (SheetJS)
- **Email** — Gmail integration for report delivery
- **ZBC Simulator PDF** — Component-wise cost change report

### 🔒 5-Role Access Control
| Role | Sidebar Access | Toolbar | Editing | Data Visibility |
|------|---------------|---------|---------|-----------------|
| 🔑 Admin (PIN) | All 18 panels | Full | Full | Full |
| 👔 CEO | 6 panels | Excel + CEO Brief | None | Full |
| 🏭 Production Manager | 4 panels | None | None | Rate/ZBC/GP blurred |
| 📦 Supply Chain Manager | 9 panels | None | Simulator only | Full |
| 👁 Viewer | All (blurred) | None | None | All data blurred |

### 🎮 Gamification
- 🔥 Daily Streak Counter (resets if you miss a day)
- 🏅 Achievement Badges (Target Hit, Zero Loss, Dispatch King, etc.)
- 🌡️ GP Thermometer (mercury fills to target)
- 😊 Production Mood Ring (green/amber/red pulse)
- 🏆 Customer of the Month spotlight
- 🎊 Confetti burst when GP target is hit

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | Single HTML file (~465 KB) |
| Charts | Chart.js 4.4.1 |
| PDF | jsPDF 2.5.1 + AutoTable 3.8.2 |
| Excel | SheetJS (XLSX) 0.18.5 |
| Auth | Google Identity Services (OAuth) + Admin allowlist |
| Data Source | Google Sheets API v4 (user's own credentials) |
| Storage | localStorage (config only — token kept in memory) |
| Hosting | Any static host (GitHub Pages, Netlify, Vercel) |

---

## Data Architecture

### Google Sheets (5 source sheets)
1. **Selling Rates v2** — Customer × Model selling prices
2. **ZBC Monthly** — Zero Based Cost per cost key per month
3. **18″ Tor Orders** — PO and dispatch data for 18″ fans
4. **16″ Falcon Orders** — PO and dispatch data for 16″ fans
5. **20″ Farrata Orders** — PO and dispatch data for 20″ fans
6. **Dispatch Summary** — Day-to-day line-wise production (for LPI)

### FG Code Convention
`XX-YY-ZZ-MM` → Customer-Type-Body-Material
- XX: Customer (CR=Crompton, HV=Havells, OR=Orient, etc.)
- YY: Type (PF=Pedestal, WF=Wall, TF=Table, AF=All-Metal)
- ZZ: Body (CB=Chrome Body, MB=Matt Body, etc.)
- MM: Material (AL=Aluminium, CU=Copper)

### Cost Key Convention
`SS-TTT-MMNN` → Size-Type-Material-Variant
- SS: Size (18/16/20)
- TTT: Type (PED/WAL/TAB/OSC)
- MM: Material (AL/CU)
- NN: Variant number (00/01)

---

## Quick Start

ProfitEdge Pro uses **Sign in with Google** (OAuth) + an **Admin‑controlled user allowlist** — sheets stay
**private** and no API key is stored.

1. Create a **Google OAuth Client ID** (Web app) in [Google Cloud Console](https://console.cloud.google.com/apis/credentials) and add your site URL as an authorized origin.
2. Create an **Access‑Control Sheet** with a tab named **Users** (headers: Email, Name, Role, Enabled, AddedOn).
3. Deploy (GitHub Pages / Netlify / Vercel) and open your URL.
4. Click **⚙ Setup** → paste the **Client ID** + **Access‑Control Sheet ID** → Save.
5. **Sign in with Google** → **🔑 Admin unlock (PIN)** → add your team in **👥 Users**.
6. Share the data sheets with each enabled user's Google account.

See `SETUP.md` for the full step‑by‑step. *(Google login needs a real registered origin — use your deployed URL, not the claude.ai preview.)*

---

## System Stats

| Metric | Value |
|--------|-------|
| Lines of Code | ~7,500 |
| JS Functions | 160+ |
| try/catch Blocks | 110+ |
| localStorage Keys | 11 |
| Tables | 15 |
| Chart Canvases | 12 |
| KPI Cards | 28+ |
| PDF Generators | 10 |

---

## Admin & Owner

**Amitabha Dey**
Production Planning & Control Head
Dynamic Engineers Pvt Ltd, Kolkata

---

## License

Proprietary — Dynamic Engineers Pvt Ltd © 2026
All rights reserved. Unauthorized distribution prohibited.
