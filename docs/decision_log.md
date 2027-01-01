\# Technical Decision Log



Last updated: 2026-12-31



\## Development Environment



\- Python: 3.11.18

\- Conda version: 24.11.3

\- Conda environment: complaint-nlp

\- Conda solver: classic

\- JupyterLab: 4.7.0

\- DuckDB: 2.0.1

\- Operating system: Windows 11

\- Primary development environment: JupyterLab

\- Transformer training environment: Google Colab

\- Backup GPU environment: Kaggle Notebooks



\## Project Constraints



\- RAM: 8 GB

\- Processor: AMD Ryzen 5 5500U

\- No dedicated NVIDIA GPU

\- Budget: INR 0

\- Memory-efficient data processing

\- No paid APIs or cloud services



\## Version Control



\- GitHub username: Shwetaaa11

\- Repository: intelligent-complaint-classification-system

\- Default branch: main

\- Raw datasets, sensitive processed data and model artifacts

&#x20; are excluded from Git tracking.



Repository URL:

https://github.com/Shwetaaa11/intelligent-complaint-classification-system



\## Deployment



\- Framework: Streamlit

\- Hosting: Streamlit Community Cloud

\- Deployment branch: main

\- Entry point: app/streamlit\_app.py

\- Initial deployment feasibility test: Successful

\- Public access verification: Successful

\- Verification method: Chrome Guest mode

\- Final model deployment feasibility: Pending



Application URL:

https://intelligent-complaint-classification.streamlit.app



\## Dataset Selection



\- Source: CFPB Consumer Complaint Database Narratives Archive

\- Selected period: September 1, 2023 - April 30, 2026

\- Selected archives: Exports 5 through 17

\- Total archives: 13

\- Download date: 2026-12-31

\- Dataset snapshot recorded in data/manifest.csv

\- SHA-256 checksum recorded for every source archive



Official source:

https://www.consumerfinance.gov/foia-requests/foia-electronic-reading-room/cfpb-consumer-complaint-database-narratives-archive/



\## Dataset Storage



\- Raw archives and CSV files: data/raw/

\- Processed Parquet datasets: data/processed/

\- Dataset manifest: data/manifest.csv

\- Aggregate quality reports: reports/metrics/

\- Data storage remains inside the existing OneDrive project

&#x20; directory, as approved.

\- Git exclusion verified for raw and processed data folders.

\- OneDrive synchronisation is separate from Git exclusion.



\## Data Processing Decisions



\- Analytical database: DuckDB

\- Database connection: In-memory

\- Configured memory limit: 2 GB

\- Processing threads: 2

\- Storage format: Apache Parquet

\- Compression: ZSTD

\- Sequential archive processing

\- Original source files preserved

\- CSV columns initially loaded as VARCHAR

\- Dates converted using TRY\_CAST

\- Complaint IDs validated using regular expressions

\- Records without usable narratives excluded

\- Original narrative text preserved

\- No product category merging performed



\## Model Input and Target



| Field | Purpose |

|---|---|

| complaint\_id | Identification and duplicate checks |

| date\_received | Chronological splitting |

| product | Target variable |

| narrative | Model input |



Only narrative text will be used as a prediction feature.



Sub-product, issue, company and other potentially

target-revealing variables will not be used for prediction.



\## Dataset Ingestion Results



| Metric | Value |

|---|---:|

| Archives processed | 13 |

| Raw complaints | 10,915,592 |

| Records excluded for missing narratives | 8,636,503 |

| Cleaned complaints | 2,279,089 |

| Unique complaint IDs | 2,279,089 |

| Duplicate complaint ID rows | 0 |

| Incomplete cleaned records | 0 |

| Product categories | 11 |

| Monthly coverage | 32 months |

| Total processed Parquet size | 335.45 MiB |



All archives passed schema validation, data-quality checks

and aggregate Parquet validation.



Cross-archive complaint ID integrity was verified.



Counts are preliminary because narrative-level duplicate

detection has not yet been performed.



\## Frozen Chronological Split Boundaries



| Split | Start date | End date | Preliminary records |

|---|---|---|---:|

| Training | 2023-09-01 | 2025-06-30 | 1,675,180 |

| Validation | 2025-07-01 | 2025-09-30 | 316,064 |

| Calibration | 2025-10-01 | 2025-12-31 | 210,802 |

| Test | 2026-01-01 | 2026-04-30 | 77,043 |



\- Boundaries verified using monthly and category counts.

\- All 11 product categories are represented in every split.

\- Chronological boundaries frozen before exploratory modelling.

\- Record counts may change after narrative deduplication.

\- Calibration and test narrative text will not be examined

&#x20; for exploratory modelling decisions.



\## Observed Dataset Limitations



\- Significant class imbalance.

\- Narrative availability varies across periods and categories.

\- Only approximately 3.39% of complaints in the test period

&#x20; contain usable narratives.

\- Credit reporting represents approximately 75.45% of training

&#x20; records but only 3.87% of test records.

\- Category distribution differs substantially across periods.

\- The cause of this distribution shift has not been established.

\- Consumer-selected labels may contain label noise.

\- Duplicate and templated narratives may exist.

\- Complaint allegations are not independently verified.

\- The dataset represents US financial products.



The approved chronological split boundaries remain unchanged.



\## Data Privacy and Responsible Usage



\- Raw complaint narratives will not be published on GitHub.

\- Sensitive personal information will not be displayed in

&#x20; public notebook outputs or project documentation.

\- Public demonstrations will use synthetic or appropriately

&#x20; anonymised examples.

\- Data privacy will be reviewed before transferring narrative

&#x20; data to cloud training environments.

\- The application is an educational prototype and is not

&#x20; affiliated with the CFPB.



\## Known Environment Issues



\- Conda-libmamba-solver compatibility warning persists.

\- Classic dependency solver configured successfully.

\- Environment creation and activation are functional.

\- DuckDB 2.0.1 relations use fetchall() rather than fetchone()

&#x20; for retrieving single-row query results in this implementation.

## Exploratory Data Analysis



\- EDA restricted to training and validation periods.

\- Development records analysed: 1,991,244.

\- Vocabulary sample: 22,000 training complaints.

\- Sampling strategy: 2,000 complaints per product category.

\- Sampling seed identifier: 42.

\- Vocabulary representations: unigrams and bigrams.

\- Minimum document frequency: 50.

\- Narrative length measured in characters.



\## Preliminary Duplicate Analysis



\- Exact narrative comparison: SHA-256 hashing.

\- Distinct development narratives: 1,092,141.

\- Redundant records: 899,103 (45.15%).

\- Repeated groups: 147,709.

\- Largest duplicate group: 24,444.

\- Conflicting label groups: 1,525.

\- Cross-split duplicate groups: 2,656.



These findings are preliminary. Formal duplicate handling

will be completed in Phase 3.



\## EDA Library Versions



\- DuckDB: 2.0.1

\- Pandas: 3.1.2

\- NumPy: 2.4.6

\- Matplotlib: 3.11.2

\- Seaborn: 0.13.2

\- Scikit-learn: 1.9.1



\## Phase 3 - Duplicate Detection and Sampling Decisions



\### Normalized Exact Duplicate Detection



\- Hash algorithm: SHA-256.

\- Applied across the complete filtered dataset.

\- Retained the earliest complaint by received date.

\- Complaint ID used as a deterministic same-date tie-breaker.

\- Original narratives preserved for model training.



\### Near-Duplicate Detection



\- Representation: word five-shingles.

\- Candidate retrieval: MinHash LSH using datasketch.

\- MinHash permutations: 128.

\- Random seed: 42.

\- LSH candidate retrieval threshold: 0.65.

\- Exact Jaccard verification threshold: 0.80.

\- Grouping: chronological representative-based grouping.

\- Methodology tuned using training-period data only.



Union-Find grouping was rejected because it introduced

transitive similarity drift.



\### Label Conflict Resolution



\- Excluded 1,486 conflicting exact-duplicate training

&#x20; representatives.

\- Excluded 269 conflicting near-duplicate training

&#x20; representatives.

\- Training exclusions used training-period labels only.

\- Preserved evaluation representatives with conflict flags

&#x20; for subsequent sensitivity analysis.



\### Sampling Decisions



\- Candidate pools: 200K training, 40K validation,

&#x20; 40K calibration and 60K test.

\- Final training size: 120,000.

\- Dominant credit-reporting category capped at 45,119.

\- All other eligible training-category records retained.

\- Validation size: 20,000.

\- Calibration size: 20,000.

\- Primary test size: 40,000.

\- Secondary repeat-inclusive test size: 40,000.

\- No evaluation oversampling.

\- Nested training experiment sizes: 5K, 30K and 120K.



\### Limitations and Reproducibility



\- Near-duplicate search is approximate and candidate-limited.

\- Exact normalized hash checks cover the full filtered dataset.

\- Primary and secondary test samples overlap.

\- Repeat-inclusive group identifiers use known near-duplicate

&#x20; mappings, with exact hashes as fallback.

\- Private split indexes are excluded from Git.

\- Aggregate reports and split checksums are version-controlled.

