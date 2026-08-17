# Drug Discovery Assistant Using GNNs and Large Language Models

An explainable AI-based drug discovery system that predicts drug-protein
binding affinity using Graph Neural Networks (GNNs), transformer-based
protein embeddings, and Large Language Models (LLMs).

## Overview

The Drug Discovery Assistant combines molecular graph representation,
protein sequence encoding, deep learning, and Explainable AI (XAI) to
predict drug-protein binding affinity and provide interpretable biological
insights.

The system represents drug molecules as molecular graphs using SMILES
strings and processes protein sequences using ProtBERT. The resulting
representations are combined and used to predict binding affinity.

BioGPT is then used to generate natural-language explanations, while
attention weights from the GAT and ProtBERT models are visualized using
heatmaps to identify important atoms and protein residues.

## Key Features

- Drug molecule representation using molecular graphs
- Drug feature extraction using Graph Attention Networks (GAT)
- Protein sequence encoding using ProtBERT
- Drug-protein binding affinity prediction
- Explainable AI using attention weights
- Important atom and protein residue identification
- BioGPT-based natural-language explanations
- Attention heatmap visualization
- Support for DAVIS and KIBA benchmark datasets

## System Architecture

The system follows the pipeline:

SMILES + FASTA
        ↓
Data Preprocessing
        ↓
Molecular Graph + Protein Sequence
        ↓
GAT + ProtBERT
        ↓
Feature Fusion
        ↓
Binding Affinity Prediction
        ↓
Attention Extraction
        ↓
BioGPT Explanation
        ↓
Attention Heatmaps

## Tech Stack

- Python
- PyTorch
- PyTorch Geometric
- Graph Attention Network (GAT)
- ProtBERT
- BioGPT
- Hugging Face Transformers
- RDKit
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Jupyter Notebook
- Kaggle

## Datasets

The project uses two benchmark datasets:

- DAVIS
- KIBA

The datasets contain drug-protein pairs and experimentally measured
binding affinity values.

## Methodology

### 1. Data Preprocessing

Drug molecules represented as SMILES strings are converted into molecular
graphs using RDKit. Atoms are represented as nodes and chemical bonds as
edges.

Protein FASTA sequences are cleaned and converted into amino-acid tokens.

### 2. Molecular Encoding

A Graph Attention Network (GAT) processes the molecular graphs and learns
important molecular features and atom-level relationships.

### 3. Protein Encoding

ProtBERT generates contextual embeddings from protein amino-acid
sequences and captures relationships within the protein sequence.

### 4. Feature Fusion

The molecular and protein embeddings are concatenated into a unified
representation.

### 5. Binding Affinity Prediction

The combined representation is passed through the prediction network to
estimate the drug-protein binding affinity.

### 6. Explainability

Attention weights from GAT and ProtBERT are extracted to identify
important atoms and protein residues contributing to the prediction.

### 7. Natural Language Explanation

BioGPT converts the extracted information into a human-readable
biological explanation.

## Results

The final model achieved the following test results:

| Metric | Result |
|---|---:|
| Test MSE | 1.0089 |
| Test RMSE | 1.0044 |
| Test MAE | 0.8284 |
| Test MAPE | 13.24% |
| R² Score | 0.0340 |
| Pearson Correlation | 0.3484 |
| Approximate Accuracy | 86.76% |

## Project Structure

```text
drug-discovery-assistant-gnn-llm/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── DAVIS/
│   └── KIBA/
│
├── notebooks/
│   ├── data_preprocessing.ipynb
│   ├── model_training.ipynb
│   └── evaluation.ipynb
│
├── src/
│   ├── preprocessing/
│   ├── models/
│   ├── prediction/
│   ├── explainability/
│   └── visualization/
│
├── models/
│   └── trained_models/
│
└── outputs/
    ├── predictions/
    ├── explanations/
    └── heatmaps/
