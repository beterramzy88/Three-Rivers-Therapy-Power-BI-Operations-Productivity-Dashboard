# Three Rivers Therapy \| Power BI Operations & Productivity Dashboard

> **Project type:** Healthcare operations analytics and business
> intelligence\
> **Organization:** Three Rivers Therapy\
> **Platform:** Microsoft Power BI\
> **Project collaboration:** Ryan

## Project Overview

This project delivers a multi-page Power BI reporting solution for Three
Rivers Therapy. It brings operational and service-delivery information
into interactive dashboards that help users review team productivity,
provider activity, patient service intensity, service utilization, and
occupancy trends.

The report combines KPI cards, provider and patient summaries, matrix
visuals, trend charts, and shared filters. The supplied report pages
cover WISe, FCS, Peer Respite, and outpatient productivity.

## Business Objectives

-   Monitor productivity and worked hours across providers and teams.
-   Compare patient hours with worked hours and review productivity
    percentages.
-   Track WISe team productivity and unit counts by provider.
-   Review patient service intensity and how it changes over time.
-   Analyze FCS productivity and service counts.
-   Monitor Peer Respite room utilization and occupancy.
-   Filter results by date, provider, patient, visit type, month, and
    year where applicable.
-   Bring operational indicators into a consistent reporting experience.

## Dashboard Pages

### 1. WISe Team Productivity

-   Total hours by provider.
-   WISe unit counts by provider and service/unit code.
-   Date, provider, month, and year filters.

### 2. Individual Productivity Over Time

-   Monthly total hours by provider.
-   Multi-provider trend comparison.
-   Year-month timeline and interactive filters.

### 3. WISe Patient Service Intensity

-   Active patient count, total WISe hours, and average service
    intensity.
-   Patient hours and below-target status.
-   Patient unit-count matrix.
-   Date, month, and year filters.

### 4. Historical Patient Service Intensity

-   Total WISe hours for the selected filter context.
-   Monthly service-intensity trends by patient.
-   Patient selection and date/month/year filters.

### 5. FCS Productivity

-   FCS counts by provider.
-   Provider-by-service-code matrix.
-   Monthly productivity trends.
-   Date, provider, month, and year filters.

### 6. Peer Respite Occupancy

-   Total rooms used.
-   Daily room usage and occupancy percentage.
-   Monthly average occupancy displayed as a column chart and a trend
    line.
-   Date, month, and year filters.

### 7. Outpatient Team Productivity

-   Follow-ups, intakes, ARNP intakes, and ARNP follow-ups.
-   Completed visits, no-shows, patient hours, and productivity
    percentage.
-   Patients not seen within six weeks.
-   Monthly patient-hours versus worked-hours trends.
-   Patient no-show counts and provider information.
-   Provider-level comparison of patient hours and worked hours.

### 8. Productivity Report

-   Patient hours.
-   Total worked hours.
-   Productivity percentage.
-   Provider-level comparison.

## Selected Insights Visible in the Screenshots

These are examples from the supplied screenshots and reflect only the
filters active in those views. They are not independently validated or
guaranteed to represent current organization-wide results.

-   The WISe Patient Service Intensity page displays **221 active
    patients**, **15K total WISe hours**, and an **average service
    intensity of 11.7**.
-   The Peer Respite Occupancy page displays **1,412 total rooms used**.
    The monthly occupancy chart reaches **93.3% in April 2026** in the
    displayed period.
-   The Outpatient Team Productivity page displays **7,991 completed
    visits**, **1,728 no-shows**, **7,964.5 patient hours**, and **51%
    productivity**.
-   The Productivity Report shows differences in patient hours, worked
    hours, and productivity percentages across providers. Some displayed
    productivity values exceed 100%, so the metric definition and
    reporting context should be confirmed with stakeholders.

## Interactivity and User Experience

The report uses a consistent visual language across pages:

-   Date-range slicers.
-   Dropdown slicers for dimensions such as provider, patient, visit
    type, month, and year.
-   KPI cards for headline measures.
-   Tables and matrix visuals for detailed breakdowns.
-   Line charts for monthly trends.
-   Column charts for occupancy comparisons.
-   Consistent colors, typography, and page layouts.

## Tools and Technologies

  -----------------------------------------------------------------------
  Area                                Technology
  ----------------------------------- -----------------------------------
  Business intelligence               Microsoft Power BI

  Reporting                           Power BI visuals, slicers, KPI
                                      cards, tables, and matrix visuals

  Version control                     Git and GitHub
  -----------------------------------------------------------------------

Add the exact data-source and data-preparation technologies used in the
final implementation before publishing this README. Do not list tools
that were not used.

## Suggested Repository Structure

``` text
three-rivers-therapy-powerbi/
├── README.md
├── report/
│   └── Three-Rivers-Therapy-Report.pbix
├── screenshots/
│   ├── wise-team-productivity.png
│   ├── individual-productivity.png
│   ├── wise-patient-service-intensity.png
│   ├── historical-patient-si.png
│   ├── fcs-productivity.png
│   ├── peer-respite-occupancy.png
│   ├── outpatient-team-productivity.png
│   └── productivity-report.png
└── docs/
    └── data-dictionary.md
```

This is a suggested structure. Include only files you are authorized to
share.

## Data Privacy and Repository Safety

This is a healthcare-related reporting project. Treat the report, source
files, screenshots, and exported data as confidential unless the client
has explicitly approved public sharing.

Before uploading to GitHub:

-   Do not commit patient names, patient IDs, dates of birth, clinical
    details, or other identifiable information.
-   Do not upload raw source exports or production datasets.
-   Do not publish credentials, API keys, connection strings, tokens, or
    environment files.
-   Review every screenshot for patient/provider information and
    client-sensitive metrics.
-   Use synthetic or anonymized sample data for public demonstrations.
-   Confirm with the client whether the PBIX file and screenshots may be
    shared.
-   Prefer a **private GitHub repository** unless public release has
    been approved.

A `.gitignore` file should exclude local data exports, credentials,
temporary files, and unapproved report artifacts.

## How to View the Report

1.  Open the `.pbix` file in Microsoft Power BI Desktop, if authorized
    and the required data connections are available.
2.  Configure approved data-source credentials and parameters.
3.  Refresh the model using an authorized data source.
4.  Navigate through the report tabs and use slicers to explore
    reporting periods and service areas.

The PBIX file may not refresh outside the client's environment if it
depends on private data sources, gateways, or credentials.

## Project Outcomes

The report provides a structured, multi-page view of operational
measures across several service programs. Users can move from high-level
KPIs to provider-, patient-, service-, and month-level detail to support
operational review.

Potential next steps: - Document metric definitions and calculation
logic. - Add a formal data dictionary. - Validate KPI definitions with
program stakeholders. - Document the refresh process and ownership. -
Prepare anonymized sample data and approved screenshots for portfolio
use.

## Disclaimer

This repository documents a Power BI reporting project. It is not a
clinical decision-support system and should not be used as a substitute
for clinical judgment. Figures shown in screenshots depend on the
selected filters and underlying source data.
