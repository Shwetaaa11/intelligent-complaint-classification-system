\# Project Progress



\## Current Phase



Phase 3 - Duplicate Detection and Chronological Splitting



\## Phase 0 - Project Setup



Status: Completed



\- Configured the dedicated Conda environment.

\- Initialized Git and GitHub.

\- Successfully tested local and public Streamlit deployment.



\## Phase 1 - Data Ingestion



Status: Completed



\- Processed all 13 CFPB complaint archives.

\- Recorded source URLs and SHA-256 checksums.

\- Implemented memory-efficient DuckDB ingestion.

\- Converted cleaned datasets to Parquet.

\- Validated cross-archive integrity.

\- Froze chronological split boundaries.



\## Phase 2 - Exploratory Data Analysis



Status: Completed



\- Analysed training and validation data only.

\- Analysed class imbalance and monthly complaint trends.

\- Examined narrative length distributions.

\- Compared narrative lengths across product categories.

\- Analysed common words, bigrams and class-specific vocabulary.

\- Investigated preliminary exact narrative duplicates.

\- Identified potential cross-split leakage and label inconsistency.

\- Saved nine aggregate EDA reports.

\- Saved four analytical visualisations.

\- Recorded library versions.



\## Dataset Results



\- Raw complaints: 10,915,592

\- Cleaned complaints: 2,279,089

\- Product categories: 11

\- Processed Parquet size: 335.45 MiB

\- Development records: 1,991,244



\## Preliminary Duplicate Findings



\- Distinct development narratives: 1,092,141

\- Redundant exact narrative records: 899,103

\- Repeated narrative groups: 147,709

\- Cross-split duplicate groups: 2,656

\- Conflicting label groups: 1,525



Formal narrative deduplication remains pending.



\## Open Issues



\- Significant temporal distribution shift.

\- Conda libmamba compatibility warning.

\- Narrative-level leakage prevention.

\- Privacy screening before cloud training.

\- Final model deployment feasibility.



\## Next Steps



\- Implement narrative normalisation.

\- Detect exact and near-duplicate narratives.

\- Construct duplicate groups.

\- Handle conflicting product labels.

\- Prepare leakage-controlled chronological splits.



\## Project Links



GitHub:

https://github.com/Shwetaaa11/intelligent-complaint-classification-system



Streamlit:

https://intelligent-complaint-classification.streamlit.app

## Phase 3 - Duplicate Detection and Dataset Splitting



Status: Completed - implementation and local verification.



\### Completed



\- Implemented full-dataset normalized exact hashing.

\- Benchmarked MinHash LSH on 5,000, 25,000 and 50,000 records.

\- Investigated transitive grouping and similarity drift.

\- Selected chronological representative-based grouping.

\- Processed 340,000 near-duplicate candidates.

\- Resolved conflicting training labels.

\- Validated chronological integrity.

\- Constructed final primary datasets containing 200,000 records.

\- Applied dominant-class capping to training only.

\- Constructed nested 5K, 30K and 120K training samples.

\- Preserved all 11 product categories across primary splits.

\- Verified a minimum test class support of 416 records.

\- Constructed a 40,000-record repeat-inclusive secondary test.

\- Prepared evaluation label-conflict sensitivity flags.

\- Completed a heavily redacted qualitative duplicate review.

\- Saved private dataset indexes and SHA-256 manifest.

\- Saved aggregate preparation and validation reports.



\### Next Phase



Phase 4 - Classical NLP and Machine Learning Models

