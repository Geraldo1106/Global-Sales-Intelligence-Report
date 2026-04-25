# Global Sales Intelligence Report — FY 2024

> Professional B2B SaaS sales analytics dashboard with interactive charts, KPI metrics, and actionable business insights.

![Global Sales Intelligence Dashboard](./screenshots/dashboard-hero.png)

## 📊 Overview

A comprehensive, data-driven sales dashboard built with **Chart.js** and responsive design patterns. Features real-time KPI visualization, regional performance analysis, pipeline funnel tracking, and quota attainment distribution for enterprise B2B SaaS organizations.

**Data Scope:** 14,280 closed transactions | Enterprise Segment | FY 2024

---

## ✨ Key Features

### 📈 **Interactive Visualizations**
- **Revenue Trend Chart** — Monthly booked revenue vs. target (line chart)
- **Product Mix Breakdown** — Revenue distribution by category (doughnut chart)
- **Regional Performance** — Geographic revenue analysis with win rates
- **Sales Funnel** — Pipeline progression from prospects to closed deals
- **Quarterly Performance** — Revenue & growth rate trends (dual-axis chart)
- **Quota Attainment Distribution** — Rep performance histogram

### 🎯 **KPI Metrics**
- **Total Revenue:** $48.7M (+23.4% YoY)
- **Average Deal Size:** $34.1K (+11.2% YoY)
- **Win Rate:** 38.6% (+5.1pp YoY)
- **Churn Rate:** 7.2% (-2.3pp YoY)

### 💡 **Key Insights**
1. **APAC is the Fastest-Growing Region** — 41% YoY growth with 68% of bookings in enterprise deals >$50K
2. **Mid-Funnel Conversion Leak** — Proposal-to-negotiation conversion dropped to 51% (from 63% in 2023)
3. **Top Quartile Reps Drive 61% of Revenue** — Bimodal distribution suggests peer coaching opportunity

### 🌍 **Geographic Breakdown**
| Region | Revenue | Deals | Win Rate | vs. Target |
|--------|---------|-------|----------|-----------|
| North America | $21.3M | 4,820 | 42% | +108% |
| APAC | $12.8M | 3,210 | 36% | +141% |
| EMEA | $9.6M | 2,890 | 35% | +97% |
| LATAM | $5.0M | 1,640 | 29% | +88% |

---

## 🛠 Tech Stack

- **Frontend:** HTML5, CSS3 (Grid/Flexbox), Chart.js 4.4
- **Fonts:** DM Serif Display, DM Mono, Epilogue (Google Fonts)
- **Responsive Design:** Mobile-first approach (768px breakpoint)
- **Data Visualization:** Chart.js with custom color palette

---

## 📐 Design System

### Color Palette
```css
--ink: #0d0d0d          /* Primary text */
--paper: #f5f0e8        /* Background */
--cream: #ede7d5        /* Secondary */
--accent: #c8412a       /* Red/alert */
--gold: #b8943f         /* Tertiary */
--slate: #4a5568        /* Muted text */
--success: #2d6a4f      /* Green/positive */
```

### Typography
- **Headers:** DM Serif Display (serif)
- **Data/Labels:** DM Mono (monospace)
- **Body:** Epilogue (sans-serif)

---

## 🚀 Getting Started

### View the Dashboard
1. Clone the repository:
   ```bash
   git clone https://github.com/Geraldo1106/Global-Sales-Intelligence-Report.git
   ```

2. Open `index.html` in your browser or deploy to a web server.

3. The dashboard will render all charts and data automatically.

### Customize Data
Edit the JavaScript section in `index.html` to update:
- Monthly revenue data (`actual` & `target` arrays)
- Regional metrics in the `regions` array
- Funnel stage data in `funnelData`
- Quarterly performance figures

---

## 📋 Methodology

**Data Sources:**
- Salesforce CRM export
- ERP billing records
- Customer success platform
- Data cleaned and reconciled across 14,280 closed transactions

**Analysis Tools:**
- Python (pandas, matplotlib)
- SQL for pipeline aggregation
- Power BI for operational reporting

**Calculations:**
- YoY comparisons use constant-currency FX rates
- Win rate calculated on closed opportunities with >$5K ACV
- Outliers >3σ excluded from cohort analysis

---

## 📱 Responsive Design

The dashboard adapts seamlessly across devices:
- **Desktop:** Full grid layout (4-column KPI, 2-column chart grids)
- **Tablet:** 2-column KPI grid, single-column charts
- **Mobile:** 1-column layouts, optimized typography

---

## 🎨 Screenshots

![Dashboard Header & KPIs](./screenshots/header-kpis.png)
![Revenue Trend & Product Mix](./screenshots/revenue-product-mix.png)
![Quota Attainment & Insights](./screenshots/quota-insights.png)

---

## 📊 Key Metrics Explained

### Win Rate
Percentage of closed-won opportunities out of total closed deals. Target: >35% annually.

### Churn Rate
Annual customer attrition as a % of ending ARR. Lower is better; 7.2% is healthy for SaaS.

### Deal Size (ACV)
Annual Contract Value average. Growth indicates upmarket success.

### Pipeline Conversion
Prospect → Prospect → Demo → Proposal → Negotiation → Closed Won

Current conversion rate: 3.9% (551 of 14,280 prospects)

---

## 🔄 Updates & Maintenance

To update the dashboard:
1. Edit data arrays in the `<script>` section
2. Adjust chart configurations as needed
3. Commit changes to main branch
4. Dashboard updates automatically on page refresh

---

## 👤 Author

**Gerald Cyril-Ita**  
Data Analyst | B2B SaaS  
[LinkedIn Profile](https://www.linkedin.com/in/gerald-cyril-ita-511a61234)

---

## 📄 License

This project is public and available for reference and educational purposes.

**Report Generated:** December 31, 2024  
**FY Scope:** January 1 – December 31, 2024
