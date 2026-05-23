# Telangana Mobility and EV Adoption Analytics

Power BI analytics project using Telangana public vehicle sales data to analyze vehicle demand, EV adoption, manufacturer market share, fuel transition, and private/commercial mobility trends.

## Business Problem

Mobility and transportation stakeholders need to understand how vehicle demand is changing across time, manufacturers, fuel types, vehicle classes, and usage types.

This project uses Telangana RTA vehicle sales data, with optional weather enrichment, to answer:

- How are vehicle sales trending month over month and year over year?
- Which manufacturers lead the market?
- How fast is EV adoption growing?
- Which fuel types are gaining or declining?
- How do private and commercial vehicle patterns differ?
- Does rainfall or temperature seasonality align with vehicle demand?

## Dataset

| Item | Details |
|---|---|
| Vehicle Sales Source | https://data.telangana.gov.in/dataset/regional-transport-authority-vehicle-online-sales-data-2019-2026 |
| Weather Source 2023-2026 | https://data.telangana.gov.in/dataset/telangana-weather-data-2023-2026 |
| Weather Source 2018-2022 | https://data.telangana.gov.in/dataset/telangana-weather-data-2018-2022 |
| Provider | Government of Telangana Open Data |
| Grain | Vehicle sale/registration-style records, plus weather records by date/location |
| Refresh Status | Public open data, likely periodic |

## Tools Used

- SQL: data quality checks, trend queries, segment aggregations
- Python: EDA, category cleanup, seasonality exploration
- Power BI: dashboarding and DAX measures
- Excel: KPI review or summary table if needed

## Repository Structure

```text
telangana_mobility_ev_analytics/
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
├── docs/
│   ├── business_problem.md
│   ├── data_dictionary.md
│   ├── data_quality_report.md
│   ├── metric_definitions.md
│   ├── insights.md
│   ├── recommendations.md
│   └── resume_bullets.md
├── notebooks/
├── outputs/
├── powerbi/
├── sql/
├── PROJECT_LOG.md
└── README.md
```

## Planned Dashboard Pages

1. Executive Overview
2. Manufacturer and Model Share
3. EV and Fuel Transition
4. Vehicle Class and Usage
5. Seasonality and Weather Impact

## Key Metrics

- Total vehicles
- EV vehicles
- EV share %
- Manufacturer market share %
- Fuel type share %
- MoM growth %
- YoY growth %
- Rolling 3-month sales
- Private vehicle share %
- Commercial vehicle share %

## Resume Bullet

Developed a Power BI dashboard using Telangana RTA vehicle sales data to analyze EV adoption, manufacturer market share, fuel transition, private/commercial demand, and monthly vehicle sales trends.

