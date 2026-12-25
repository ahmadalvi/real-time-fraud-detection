# Real-Time Fraud Detection

Decides whether to **approve**, **review** or **block** a card transaction as it arrives.

The classifier is the easy part. The hard part is giving it accurate, current card history at scoring time, computed exactly as it was in training.

> **Status:** in progress. So far, only the project setup exists. The sections below say what is planned.

## Goals

1. Beat simple baselines on a time-based split.
2. Measure how much per-card history features add.
3. Prove that live features equal training features.
4. Measure latency under a stated load.
5. Choose decision thresholds from costs, not a default of 0.5.

## Planned design

```mermaid
flowchart LR
    CSV[(Past transactions)] --> T[Model training]
    CSV -->|replayed in time order| K[Kafka]
    K --> R[(Redis<br/>per-card history)]
    R --> S[Live scoring]
    T -->|model + thresholds| S
    S --> D[Approve / review / block]
```

## Data

[IEEE-CIS Fraud Detection](https://www.kaggle.com/c/ieee-fraud-detection) from Kaggle: about 590,000 labelled e-commerce transactions over roughly six months, of which about 3.5% are fraud.

The data is not included in this repository. To get it, accept the competition rules on Kaggle, download `train_transaction.csv` and place it in a `data/` folder.

## Setup

Requires [uv](https://docs.astral.sh/uv/).

```bash
uv sync
```

## Progress

- [ ] Project setup
- [ ] Data exploration and time-based split
- [ ] Baselines and a first model
- [ ] Card history features
- [ ] Streaming features with Kafka and Redis
- [ ] Live scoring API
- [ ] Cost-based decisions
- [ ] Monitoring and retraining

## Results

None yet. Every number added here will come from a real run.
