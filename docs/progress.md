\# Project Progress



\## Current Phase



Phase 2 - Exploratory Data Analysis



\## Phase 0 - Project Setup



Status: Completed



\- Created the dedicated Conda environment.

\- Configured Python 3.11.18 and JupyterLab 4.7.0.

\- Initialized Git and created the GitHub repository.

\- Configured dataset and model artifact exclusions.

\- Successfully tested Streamlit locally and on Community Cloud.

\- Verified public access to the test application.



\## Phase 1 - Data Ingestion



Status: Completed



\- Verified the official CFPB narratives archive.

\- Downloaded and processed all 13 selected archives.

\- Recorded source URLs, download dates and SHA-256 checksums.

\- Implemented reusable ingestion and data-quality functions.

\- Converted cleaned datasets to Parquet using DuckDB.

\- Validated individual archives and combined dataset integrity.

\- Saved aggregate ingestion and coverage reports.

\- Verified and froze chronological split boundaries.

\- Completed dataset documentation.



\## Dataset Results



\- Raw records: 10,915,592

\- Cleaned records: 2,279,089

\- Unique complaint IDs: 2,279,089

\- Duplicate complaint ID rows: 0

\- Product categories: 11

\- Processed Parquet size: 335.45 MiB

\- Date range: September 2023 - April 2026



\## Preliminary Split Sizes



| Split | Records |

|---|---:|

| Training | 1,675,180 |

| Validation | 316,064 |

| Calibration | 210,802 |

| Test | 77,043 |



Counts are preliminary and precede narrative deduplication.



\## Project Links



GitHub:

https://github.com/Shwetaaa11/intelligent-complaint-classification-system



Streamlit:

https://intelligent-complaint-classification.streamlit.app



\## Open Issues



\- Conda libmamba compatibility warning.

\- Significant category distribution shift across time.

\- Narrative-level duplicate detection is pending.

\- Privacy screening before cloud training is pending.

\- Final model deployment feasibility is pending.



\## Next Steps



\- Create the EDA notebook.

\- Analyse training and validation data only.

\- Evaluate class imbalance.

\- Analyse complaint lengths and monthly trends.

\- Explore vocabulary and n-grams.

\- Investigate duplicate and templated narratives.

\- Prepare leakage-controlled chronological datasets.

