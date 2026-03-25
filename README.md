# Lead Command Center — Med Spa POC

Real-time med spa lead generation dashboard: Google Sheets → n8n → Live Dashboard.

## Architecture

```
Google Sheets (2 tabs) → n8n Workflow → Webhook API → HTML Dashboard
```

**Workflow nodes:**
| # | Node | Purpose |
|---|------|---------|
| 1 | Webhook (GET /leads) | API for the dashboard |
| 2 | Google Sheets - Scraped Data | Reads "C1 - Scraped Data" tab |
| 3 | Google Sheets - Outreach | Reads "Outreach" tab |
| 4 | Merge Sheets | Combines both datasets |
| 5 | Clean & Transform | Normalizes data, computes KPIs, geocodes locations |
| 6 | Respond to Webhook | Returns JSON to dashboard |

## Setup (5 Steps)

### 1. Configure Google Sheets in n8n
- Go to n8n → **Settings → Credentials → Add Credential**
- Select **Google Sheets OAuth2 API**
- Follow the OAuth2 flow to authorize access

### 2. Import Workflow
- Go to **Workflows → Import from File**
- Select `lead_dashboard_workflow.json`

### 3. Configure the Sheet URL
- Open the imported workflow
- Click each **Google Sheets** node
- Paste your Google Sheet URL in the "Document" field
- Verify the sheet tab names match yours:
  - `C1 - Scraped Data | Apify | n8n`
  - `Outreach`

### 4. Test the Workflow
- Click **"Test workflow"** (▶ button)
- All 6 nodes should light up green

### 5. Open the Dashboard
- **Double-click** `dashboard.html` — opens in your browser
- Dashboard auto-connects and refreshes every 10s

## Dashboard Features

| Feature | Description |
|---------|-------------|
| 📊 KPI Cards | Total scraped, emails sent, businesses, pending |
| 🗺️ Location Map | Interactive map showing all query locations |
| 📈 Outreach Stats | Progress bars for emails, outreach, coverage |
| 📊 Charts | Outreach status, email trends, scrape trends |
| 📋 Leads Dropdown | Collapsible table with Outreach + Scraped tabs |

## Transferring to Another Device

Open `dashboard.html` in any text editor. Find line ~10 in the `<script>` block:
```javascript
const API_URL = 'http://localhost:5678/webhook-test/leads';
```
Change it to match the new n8n instance URL.
