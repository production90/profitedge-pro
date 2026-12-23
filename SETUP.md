# ProfitEdge Pro — Setup & Deployment Guide

## Prerequisites

- A Google Cloud project with **Google Sheets API** enabled
- An API key from Google Cloud Console
- Your DEPL Google Sheets with data (Selling Rates, ZBC, Order sheets)
- A web browser (Chrome, Edge, Firefox, Safari)

---

## Step 1: Get a Google Sheets API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project (or use existing)
3. Navigate to **APIs & Services → Library**
4. Search for **Google Sheets API** → Click **Enable**
5. Go to **APIs & Services → Credentials**
6. Click **Create Credentials → API Key**
7. Copy the key — you'll paste it into ProfitEdge Pro

### Restrict the API Key (Recommended)
- Under **API restrictions**, select **Restrict key**
- Choose **Google Sheets API** only
- Under **Website restrictions**, add your deployment URL

---

## Step 2: Prepare Your Sheets

Ensure each sheet is either:
- **Publicly viewable** (Share → Anyone with the link → Viewer), OR
- Accessible via your API key's service account

### Required Sheet IDs
Find the ID in each sheet's URL: `docs.google.com/spreadsheets/d/{SHEET_ID}/edit`

| Sheet | Purpose |
|-------|---------|
| Selling Rates v2 | Customer selling prices per model |
| ZBC Monthly | Zero Based Cost data per month tab |
| 18″ Tor Orders | PO and dispatch for 18″ fans |
| 16″ Falcon Orders | PO and dispatch for 16″ fans |
| 20″ Farrata Orders | PO and dispatch for 20″ fans |
| Dispatch Summary | Day-to-day line-wise production |

---

## Step 3: Deploy

### Option A: Local (Just open it)
```
Open index.html in your browser
```

### Option B: GitHub Pages
```bash
git init
git add .
git commit -m "ProfitEdge Pro initial deploy"
git remote add origin https://github.com/YOUR_ORG/profitedge-pro.git
git push -u origin main
```
Then enable GitHub Pages in repo Settings → Pages → Source: main branch.

### Option C: Netlify
1. Go to [netlify.com](https://netlify.com)
2. Drag the `profitedge-pro` folder onto the deploy area
3. Done — you get a live URL instantly

### Option D: Vercel
```bash
npm i -g vercel
cd profitedge-pro
vercel
```

### Option E: Own Server (Nginx/Apache)
Copy `index.html` to your web root:
```bash
cp index.html /var/www/html/profitedge/
```

---

## Step 4: Configure in Browser

1. Open the deployed URL
2. Login as **Admin** (default PIN: check with system owner)
3. Click **⚙ Sheets** in the toolbar
4. Paste your **Google Sheets API Key**
5. Verify/update the **Sheet IDs** if different from defaults
6. Click **Save** → **↻ Refresh**
7. Data should load within seconds

---

## Troubleshooting

| Issue | Solution |
|-------|---------|
| "API key not set" | Click ⚙ Sheets and paste your API key |
| Sheets not loading | Verify sheet is shared as "Anyone with link" |
| CORS errors | Use API key approach (not OAuth) for public sheets |
| Charts not showing | Wait for Chart.js CDN to load, or check network |
| PDF download fails | Ensure jsPDF CDN loads (check browser console) |

---

## Security Notes

- API key is stored in browser localStorage (per-device)
- No data is sent to any server except Google Sheets API
- All processing happens client-side in the browser
- Role-based access is UI-level (not server-enforced)
- For production use, restrict API key to your domain
