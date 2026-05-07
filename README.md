# BH Village Games

**Bahari Hai Village Games Report**

Repository: `wildlife-dynamics/bh-village-games`

---

## Overview

The **Bahari Hai Village Games** workflow transforms patrol and observation data into an engaging, gamified community reporting system. 

It generates **community feedback tables**, **leaderboards**, **icon-based performance bars**, **donut charts**, monthly heatmaps, and hotspot maps — all compiled into a professional Word report and an interactive dashboard.

The system encourages villages to compete positively in reducing illegal activities such as poaching, mangrove logging, and illegal fishing.

---

## Features

- **Community Feedback Tables** — Color-coded performance (Green / Yellow / Red) for Poaching, Mangrove Logging, Illegal Fishing, Arrests, and Poached Turtles
- **Monthly Heatmap** — Illegal events distribution across villages and months
- **Per-Village Donut Charts** — Activity breakdown for 13 village groupings
- **Quarterly Leaderboards** — Village rankings per illegal activity
- **Icon Bars** — Visual performance summaries using custom icons for each village and overall
- **Geospatial Hotspots** — Illegal events, poaching, mangrove logging, illegal fishing, and arrests maps
- **Automated Word Report** — All visuals professionally assembled
- **Interactive Dashboard** — Filterable by Year with responsive widgets

---

## Prerequisites

- Access to the **Ecoscope Workflows** platform
- Patrol findings CSV containing village, station, observation categories, and dates
- Internet access for fetching marine layers and icons (handled automatically)

---

## Step-by-Step Configuration

### Step 1 — Add the Workflow Template

1. Go to **Workflow Templates** → **Add Workflow Template**
2. Paste the repository URL `https://github.com/wildlife-dynamics/bh-village-games.git`

3. Click **Add Template**

### Step 2 — Select and Configure the Workflow

1. Find **bh_village_games** in the template list and open it.
2. Fill in the configuration form:

#### Workflow Details
- **Workflow Name**: e.g., `Bahari Hai Village Games - April 2026`
- **Description**: Optional notes

#### Time Range
- **Timezone**: Usually `Africa/Nairobi` (UTC+3)
- **Since / Until**: Define the reporting period

#### Input Files (automatically fetched)
- Patrol CSV (pre-configured URL in the workflow)
- Marine layers (pre-configured)
- Report template (pre-configured)

### Step 3 — Submit & Run

Click **Submit**. The workflow will:
- Fetch patrol data
- Fetch the report template
- Fetch marine layers shapefiles to be used for mapping
- Clean and prepare the patrol data
- Generate all charts, tables, and maps
- Render the final Word report
- Save everything to `${ECOSCOPE_WORKFLOWS_RESULTS}`

---
## Output Files

All outputs are saved in the results directory.

### Feedback and performance
- Community Feedback Tables (Poaching, Mangrove, Fishing, Arrests, Turtles)
- Monthly Illegal Events Heatmap
- 13 Per-Village Donut Charts
- Quarterly Leaderboards (per activity)
- Per-Village Icon Bars (13 villages)
- All Villages Combined Icon Bar


### Illegal Activity Outputs
- Illegal Activity Summary dashboard
- Illegal Activities Donut chart
- Evidence breakdowns (Mangrove Logging, Poaching, Illegal Fishing Gear)
- Illegal Events by Sector (stacked)
- Arrests by Village
- Top 5 Villages charts (by category + monthly trend)

### Maps (HTML + PNG)
- **Illegal Events Map**
- **Weighted Patrol Effort Map**
- **Standardised Event Rate Map**
- **Ecograph Patrol Effort Map**
- Specific hotspot maps: Mangrove Logging, Poaching, Illegal Fishing, Arrests, Poached Turtles

### Final Report
- `patrol_report.docx` – Complete formatted report with all visuals

---
