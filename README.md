# NHS Referral to Treatment Waiting List & Performance Analysis — 2025/26

This portfolio project examines how England’s waiting list for planned specialist care changed between April 2025 and March 2026. It tracks waiting-list size, performance against the 18-week standard, and where long waits were most common. The analysis is designed to help NHS elective care teams identify which providers and specialties may need a closer look.

## Key terms

- **Referral to Treatment (RTT)** measures how long someone waits from referral to the start of planned specialist treatment.
- **Elective care** means planned care, such as a scheduled operation or course of treatment.
- **RTT pathway** is one journey through the referral and treatment process. One patient can be on more than one pathway.
- **Incomplete pathway** means the patient was still waiting for treatment on that pathway at the end of the reporting month.
- **Provider** is the hospital or organisation delivering the care.
- **Commissioner** is the organisation responsible for arranging and funding the care.
- **Treatment function** is the area of care recorded in the dataset, such as General Surgery or Urology.

## Project questions

- How did the number of pathways still waiting for treatment change each month?
- What share of those pathways had been waiting up to and including 18 weeks, and how did that compare with the NHS operational standard of 92%?
- Which providers and specialties accounted for the most pathways waiting more than 52 weeks?

## Data and tools

The project uses 12 monthly Referral to Treatment extracts published by NHS England, covering April 2025 to March 2026. The extracts report grouped counts of pathways. A waiting-list total therefore measures pathways, and one patient can contribute to more than one pathway.

- **Power Query** was used to inspect the revised March 2026 extract.
- **Python and pandas** are used to preview the data and will support repeatable checks across the monthly files.
- **SQL** is planned for validation and analysis.
- **Power BI** is planned for the interactive report.

[Download the NHS England RTT data for 2025/26](https://www.england.nhs.uk/statistics/statistical-work-areas/rtt-waiting-times/rtt-data-2025-26/)

[Read the NHS England RTT definitions and methodology](https://www.england.nhs.uk/statistics/statistical-work-areas/rtt-waiting-times/rtt-statistics-user-guidance/)

## Current progress

- Collected all 12 monthly extracts and organised them in a local `data/raw` folder.
- Opened the revised March 2026 extract in Power Query to understand what a row represents.
- Used Python to display the first 10 rows and six selected columns from the March file.
- Confirmed how a specialty row differs from a subtotal in the preview. For Buckshaw Hospital and National Commissioning Hub 1, the March sample shows one incomplete General Surgery pathway and one incomplete Urology pathway. The `Total` row shows two incomplete pathways for that group.

**Next step.** Check whether the reporting period, provider code, commissioner code, RTT part type and treatment function code together identify each row in the full March extract.

## Project documentation

This repository will be updated as the analysis progresses, with notes on data preparation, cleaning decisions, validation checks, the data model and reporting methodology. The raw CSVs, working notebook and Power BI report are kept locally.
