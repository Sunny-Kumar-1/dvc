# DVC Data & Model Versioning Demo

Compact, hands-on **Data Version Control (DVC)** repository demonstrating how to generate datasets with Python/Pandas and version large data artifacts separately from Git history using a DVC remote store (`s3/`).

## Overview

Storing CSV datasets and model weights directly in Git bloats repository history. This project tracks only lightweight `.dvc` pointer files in Git while storing the actual hashed data blobs inside the DVC cache/remote directory.

## Workflow

```mermaid
flowchart LR
    S[dvc.py<br/>Pandas DataFrame] --> C[data/sample.csv]
    C -->|dvc add data| P[data.dvc<br/>Tracked in Git]
    C -->|dvc push| R[s3/ Remote Store<br/>MD5 Hashed Blobs]
    R -->|dvc pull| C
```

1. **Generate Data (`dvc.py`)** — Creates a `data/` directory and writes `data/sample.csv` using Pandas (`name`, `Age`, `city`).
2. **Track with DVC (`data.dvc`)** — Stores dataset metadata & MD5 hash pointer in Git instead of the raw CSV.
3. **Remote Storage (`s3/`)** — Keeps content-addressed data blobs (`s3/files/md5/...`) synced via DVC push/pull workflows.

## Repository Structure

```text
dvc/
├── dvc.py          # Generates data/sample.csv with Pandas
├── data.dvc        # DVC pointer file tracked in Git
├── .dvc/           # DVC configuration
├── .dvcignore
├── s3/             # Local S3-style DVC remote blob store
├── LICENSE
└── README.md
```

## Tech Stack

`Python` · `Pandas` · `DVC` · `Git` · `S3-style Remote`

## How to Run

```bash
git clone https://github.com/Sunny-Kumar-1/dvc.git
cd dvc
pip install dvc pandas
python dvc.py
dvc status
dvc pull   # Fetch tracked artifacts from configured remote
```

---
<sub>Built by [Sunny Kumar](https://github.com/Sunny-Kumar-1) · Portfolio: [sunny-kumar-1.github.io](https://sunny-kumar-1.github.io)</sub>
