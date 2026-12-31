# Dataset Documentation

## Source

Consumer Financial Protection Bureau (CFPB)
Consumer Complaint Database Narratives Archive

Official archive:
https://www.consumerfinance.gov/foia-requests/foia-electronic-reading-room/cfpb-consumer-complaint-database-narratives-archive/

## Dataset Snapshot

- Download date: 2026-12-31
- Coverage: September 1, 2023 - April 30, 2026
- Archives: 13 (Exports 5 to 17)
- Raw records: 10,915,592
- Cleaned records: 2,279,089
- Product categories: 11

## Retained Fields

- complaint_id
- date_received
- product
- narrative

## Storage and Reproducibility

- Raw archives and CSV files are stored in data/raw/.
- Cleaned Parquet files are stored in data/processed/.
- Source URLs and SHA-256 hashes are recorded in manifest.csv.
- Aggregate ingestion reports are stored in reports/metrics/.
- Raw and processed datasets are excluded from Git tracking.

## Limitations

- Consumer-selected product labels may contain label noise.
- Complaint allegations are not independently verified.
- Narrative availability varies across products and time.
- Complaint categories are imbalanced.
- Duplicate or templated narratives may exist.
- The dataset represents US financial products.
- Narratives may contain residual identifying information.

## Responsible Usage

This project is an educational prototype and is not affiliated
with the CFPB.

Raw complaint narratives must not be published on GitHub.
Public demonstrations use synthetic or anonymised examples.