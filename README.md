# RAG-Based GeoFM Adapter for Satellite Image Classification

**Research Project – IIST**

## Overview
A retrieval-augmented machine learning framework for adapting Geospatial Foundation Models (GeoFMs) to satellite image classification.

The research combines semantic retrieval, physics-aware re-ranking, and a lightweight Transformer fusion network while keeping the pretrained GeoFM backbone frozen.

## Research Contributions
- Designed a retrieval-augmented machine learning framework for satellite image classification.
- Built a FAISS-based semantic retrieval system using 384-dimensional GeoFM embeddings.
- Applied physics-aware re-ranking using NDVI, NDWI, and NDBI.
- Developed a lightweight Transformer fusion network with a frozen pretrained GeoFM backbone.
- Evaluated the approach on the EuroSAT dataset against a linear probing baseline.

## Technologies
Python · PyTorch · FAISS · Vision Transformer · GeoFM · Remote Sensing

## Repository Structure
```text
.
├── data/
│   └── README.md
├── docs/
│   └── README.md
├── notebooks/
│   └── README.md
├── results/
│   └── README.md
├── src/
│   └── README.md
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset
This project reports evaluation on the EuroSAT dataset. See `data/README.md` before adding dataset files. Do not commit datasets unless their terms permit redistribution.

## Setup
Create and activate a Python virtual environment, then install dependencies:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

## Implementation Status
This repository starter contains project documentation and environment setup files. Add the actual model, retrieval pipeline, training/evaluation scripts, and experiment outputs before presenting it as a reproducible implementation.

## Reproducibility
When adding experiments, document:
- GeoFM backbone and checkpoint source
- Embedding extraction settings and embedding dimension
- FAISS index configuration
- Physics-aware re-ranking formula and weights
- Transformer architecture and training settings
- EuroSAT split, metrics, and baseline configuration

## Research Context
Research work focused on efficient adaptation of Geospatial Foundation Models for satellite image classification, exploring an alternative to full fine-tuning.
