# NYC Taxi Pipeline Report: January–March 2025

## Executive Summary
The medallion pipeline landed **11.34M** raw NYC taxi trip records in `workspace.bronze`, refined them into **6.68M** deduplicated trips in `workspace.silver`, and aggregated them into a monthly zone-revenue model in `workspace.gold`. Across the three complete months of **January–March 2025**, the pipeline captured **$173.0M in total revenue from 6.68M trips**. March was the strongest month at **$63.7M**, Manhattan generated **76%** of all revenue, and yellow-cab trips delivered **98%** of it. April 2025 is only partially loaded (7 trips so far), so this report covers the three complete months.

---

## Monthly Revenue Trend
Revenue dipped from **$55.9M** in January to **$53.4M** in February, then rebounded to a quarter-high **$63.7M** in March — a **19.4% month-over-month increase**. Tips held steady at roughly **12%** of revenue throughout the quarter.

---

## Where the Revenue Comes From
Manhattan dominates the quarter with **$131.2M** in revenue (**76%** of the total) on **5.88M** trips (**88%** of volume), followed by Queens at **$35.1M** and Brooklyn at **$4.6M**. Pickups attributed to unmapped zones (`Unknown` and `N/A`) account for about **$0.72M** — a small but fixable enrichment gap.

| Pickup Borough | Total Revenue ($) | Total Trips |
| :--- | ---: | ---: |
| Manhattan | $131,185,526 | 5,882,571 |
| Queens | $35,132,228 | 570,749 |
| Brooklyn | $4,615,362 | 164,423 |
| Bronx | $1,227,907 | 38,817 |
| Unknown | $473,928 | 17,030 |
| N/A | $242,798 | 2,664 |
| EWR | $60,515 | 634 |
| Staten Island | $20,171 | 542 |

---

## Yellow vs Green Service Mix
Yellow cabs carried **6.53M** trips worth **$169.6M** — **98%** of quarter revenue — while Green cabs contributed **144K** trips and **$3.35M**. Median trip distance is identical for both services (**2 miles**), but Green's average of **17.22 miles** points to extreme distance outliers in that segment that pull the mean far above the median.

| Service Type | Trips | Total Revenue ($) | Avg Trip Distance (mi) | Median Trip Distance (mi) |
| :--- | ---: | ---: | ---: | ---: |
| Yellow | 6,533,209 | $169,609,345 | 4.45 | 2.0 |
| Green | 144,221 | $3,349,090 | 17.22 | 2.0 |

---

## Pipeline Volumes
Bronze ingested **11.34M** raw records via `COPY INTO` — **11,198,026** yellow trips and **146,486** green trips. The silver staging layer filters null vendors and deduplicates trips, keeping **6.53M** yellow and **144K** green records; combined with the **265-row** zone dimension, silver's fact table holds **6,677,466** trips that roll up into **1,462** monthly zone-revenue rows in gold.

### Bronze Layer (`workspace.bronze`)
| Service | Raw Row Count |
| :--- | ---: |
| `green` | 146,486 |
| `yellow` | 11,198,026 |

### Silver & Gold Models (`workspace.silver` & `workspace.gold`)
| Model Reference | Row Count |
| :--- | ---: |
| `silver.stg_yellow_tripdata` | 6,533,234 |
| `silver.stg_green_tripdata` | 144,232 |
| `silver.fact_trips` | 6,677,466 |
| `silver.dim_zones` | 265 |
| `gold.dm_monthly_zone_revenue` | 1,462 |

---

## Scope and Data Quality
The analysis window is **January–March 2025**. A coverage check found **36 stray trips** outside it — **29** dated between 2007 and 2024, well outside the dataset's main 2025 period, and **7** in April 2025 — worth filtering at the silver layer. Two further cleanup opportunities: unmapped pickup zones (~$0.72M of revenue) and the Green-distance outliers noted above.

| Revenue Month | Trips | Total Revenue ($) |
| :--- | ---: | ---: |
| 2007-12 | 1 | $23 |
| 2009-01 | 1 | $70 |
| 2024-12 | 27 | $769 |
| 2025-04 | 7 | $198 |
