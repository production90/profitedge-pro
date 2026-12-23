# ProfitEdge Pro — Setup & Deployment Guide

ProfitEdge Pro now uses **Sign in with Google** (OAuth) plus an **Admin‑controlled user allowlist**.
Each person logs in with their own Google account; the app reads your sheets **with their credentials**, so your
sheets stay **private** (shared only with the people you choose). A user gets in only after the **Admin adds and
enables** their account. No API key is stored, and nothing is made public.

> Works on any static host (GitHub Pages, Netlify, Vercel, your own server). It does **not** work inside the
> claude.ai artifact preview — Google requires a registered website origin, so test on your real URL.

---

## Overview of what you set up (once)

1. A **Google OAuth Client ID** (Google Cloud Console) with your site URL as an authorized origin.
2. An **Access‑Control Google Sheet** with a tab named **Users**.
3. First login: sign in with Google → unlock with the **Admin PIN** → add your team in **👥 Users**.
4. Share the data sheets (and the Access‑Control sheet) with each person's Google account.

---

## Step 1 — Create a Google OAuth Client ID

1. Go to [Google Cloud Console](https://console.cloud.google.com) → create/select a project.
2. **APIs & Services → Library** → enable **Google Sheets API**.
3. **APIs & Services → OAuth consent screen**:
   - User type: **External**
   - Fill app name, support email, developer email.
   - **Scopes**: add `.../auth/spreadsheets` and `.../auth/userinfo.email`.
   - **Test users**: add every Gmail address that will use ProfitEdge (up to 100).
     *(While the app is in “Testing”, users see a one‑time “Google hasn't verified this app → Advanced → Continue” screen. That's normal.)*
4. **APIs & Services → Credentials → Create Credentials → OAuth client ID**:
   - Application type: **Web application**
   - **Authorized JavaScript origins**: add your exact site origin(s), e.g.
     - `https://YOUR_USER.github.io` (GitHub Pages)
     - `http://localhost:8000` (for local testing)
   - Create → copy the **Client ID** (ends with `.apps.googleusercontent.com`).

---

## Step 2 — Create the Access‑Control Sheet

1. Create a new Google Sheet (or use a tab in your master sheet).
2. Name one tab exactly **`Users`**.
3. Put these headers in row 1:

   | A | B | C | D | E |
   |---|---|---|---|---|
   | Email | Name | Role | Enabled | AddedOn |

4. Copy the Sheet ID from its URL: `docs.google.com/spreadsheets/d/{SHEET_ID}/edit`.
5. Share this sheet as **Editor** with the Admin's Google account (and Viewer with staff is optional — the app
   also works if it's shared only as each person is enabled).

**Roles** (column C) are one of: `admin`, `ceo`, `scm`, `pm`, `viewer`.
**Enabled** (column D) is `TRUE` / `FALSE`.

---

## Step 3 — Deploy the app

### GitHub Pages
```bash
git push    # the repo is already set up
```
Repo **Settings → Pages → Source: Deploy from a branch → main / (root)**. Your URL:
`https://YOUR_USER.github.io/profitedge-pro/`

### Netlify / Vercel
Drag the folder onto [netlify.com](https://netlify.com), or run `vercel` in the folder. Both deploy **private**
repos with full functionality.

> Whatever URL you land on, add it to **Authorized JavaScript origins** in Step 1.

---

## Step 4 — First run (bootstrap the Admin)

1. Open your deployed URL → the **Sign in** screen appears.
2. Click **⚙ Setup (Admin — first run)** → paste your **Client ID** and **Access‑Control Sheet ID** → **Save**.
3. Click **Sign in with Google** and consent.
4. You'll see **“Awaiting approval”** (you're not in the list yet). Click **🔑 Admin unlock (PIN)** and enter the Admin PIN.
5. You're now in as Admin. Click **👥 Users** → add yourself and your team (email, name, role) → they're enabled by default.
6. In Google Drive, **share the data sheets** (Selling Rates, ZBC, the three order sheets, Dispatch Summary) with
   each person's Google account so their dashboard has data.

From then on, enabled users just click **Sign in with Google** and go straight in.

---

## Managing users (anytime)

Admin → **👥 Users**:
- **Add** a Google email with a role (enabled immediately).
- **Change role** from the dropdown.
- **Enable / Disable** — a disabled user is locked out at next login.

All changes are written to the **Users** tab, so they apply on every device.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `redirect_uri_mismatch` / `origin` error | Add your exact site URL to **Authorized JavaScript origins** (Step 1). |
| Login works but **no data** | Share the data sheets with that user's Google account (Drive → Share). |
| “Awaiting approval” for a known user | Open **👥 Users** and set **Enabled** = TRUE for their email. |
| Can't load the access list | Check the **Access‑Control Sheet ID** in ⚙ Setup; the tab must be named **Users** and shared with you as Editor. |
| “Google hasn't verified this app” | Expected in Testing mode → **Advanced → Continue**. Add the user under **Test users**. |
| Doesn't work in the claude.ai preview | Expected — Google needs a registered origin. Use your GitHub Pages / Netlify URL. |

---

## Security notes

- The OAuth **access token lives only in memory** (never saved to disk).
- Sheets are read with **each user's own Google credentials** — nothing is made public, no shared API key.
- Access is gated by the **Admin allowlist** (the `Users` tab) plus Google sign‑in.
- The Admin **PIN** is a master key for the first‑run bootstrap and for switching roles; change `ADMIN_PIN` in
  `index.html` before going live.
- Role‑based blurring/visibility is UI‑level; true data privacy comes from **who each sheet is shared with** in Drive.
