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

## Data sources

The project uses 12 monthly NHS England RTT extracts covering April 2025 to March 2026.

- [NHS England RTT data for 2025/26](https://www.england.nhs.uk/statistics/statistical-work-areas/rtt-waiting-times/rtt-data-2025-26/)
- [NHS England RTT definitions and methodology](https://www.england.nhs.uk/statistics/statistical-work-areas/rtt-waiting-times/rtt-statistics-user-guidance/)

## Tools and why they were chosen

- **Python and pandas — data profiling and validation.** I chose Python because I can write a check once, run it against each monthly CSV, and see exactly which file has an issue before combining the extracts.
- **SQL — validation and analysis.** I plan to use SQL to query the prepared data and calculate measures by reporting month, provider, and specialty.
- **Power BI — interactive reporting.** I chose Power BI so readers can explore the results without running Python code. For example, an elective care manager will be able to select Urology and see the waiting-list trend, 18-week performance, and long waits for that specialty.

## Current progress

- Collected all 12 monthly extracts and organised them in a local `data/raw` folder.
- Used Python to preview the first 10 rows and six selected columns from the revised March 2026 extract. The preview showed how the file reports counts by specialty and includes subtotals across specialties.
- Tested whether the reporting period, provider code, commissioner code, RTT part type, and treatment function code together identify each row. The combination was unique across all **184,184 rows** in the March extract.
- Extended the check to all 12 monthly extracts. Across **2,194,667 rows**, no rows shared the same five key values within any monthly file, and no rows had a blank in any of the five key columns.

## Project documentation

- [March 2026 Python profiling notes](docs/01-march-2026-profiling.md) — the preview and initial row-key check, with the Python code and results.
- [Monthly row-key validation](docs/02-monthly-key-validation.md) — the Python code and results for checking repeated keys and blank key fields across all 12 extracts.

This repository will be updated as the project progresses, with notes on cleaning decisions, validation checks, the data model, and reporting methodology. The raw CSVs, working notebook, and Power BI project files are kept locally.
