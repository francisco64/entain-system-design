# Entain Batch ML Pipeline System Design

## Overview

This repository contains a system-design note and architecture diagram for a daily batch machine learning pipeline. The proposed pipeline scores betting customers after an early behaviour window, such as the first 20 bets, so the scores can be used for campaign activation and business reporting.

The repository is a documentation artifact rather than an implementation. It does not contain application source code, model training code, infrastructure code, or deployment configuration.

## Key Ideas

- Daily batch inference for customer scoring where immediate real-time decisions are not required.
- Validation as a hard gate before feature generation.
- Explicit invalid-record handling instead of silently dropping bad input rows.
- A shared, versioned customer feature layer used by both training and scoring.
- Cohort separation between matured labelled customers for training and newly eligible customers for scoring.
- Model artifact versioning, rerun support, backfill considerations, and operational monitoring.
- Drift monitoring to compare production feature and score behaviour against a training reference.

## Technical Approach

The design assumes raw betting events arrive from operational source systems and are landed into a raw data area. A daily scheduler triggers validation, which separates trusted records from invalid records that need review or correction. Validated betting data is transformed into customer-level features based on the early behaviour window.

Training and scoring both read from the same versioned feature layer:

- Training uses older customer cohorts where the future outcome is already known.
- Scoring uses newly eligible customers whose future outcome is not yet known.

This cohort split is the main mechanism used to avoid leakage between model development and production scoring. Model training uses time-based evaluation, stores approved artifacts in a model registry, and feeds an approved model into the daily batch scoring path. The scored outputs are intended for downstream CRM, campaign activation, BI, analytics, and reporting use cases.

## Repository Structure

```text
.
├── README.md
├── design_note.md
├── design_note.pdf
├── entain-batch-ml-pipeline.drawio
└── entain-batch-ml-pipeline.drawio.png
```

| Path | Purpose |
|---|---|
| `README.md` | Repository overview and navigation. |
| `design_note.md` | Main written design note with assumptions, component responsibilities, trade-offs, and monitoring considerations. |
| `design_note.pdf` | PDF export of the design note. |
| `entain-batch-ml-pipeline.drawio` | Editable Draw.io architecture diagram. |
| `entain-batch-ml-pipeline.drawio.png` | PNG export of the architecture diagram. |

## Architecture Diagram

The editable source diagram is stored in `entain-batch-ml-pipeline.drawio`, with a PNG export in `entain-batch-ml-pipeline.drawio.png`.

The diagram includes the following major areas:

- Betting source systems and raw data landing.
- Daily batch scheduler.
- Validation, invalid-record review, correction, and rerun flow.
- Validated bets and feature generation.
- Versioned customer features.
- Cohort split for training and scoring.
- Model training, model registry, and batch scoring.
- Scored customer outputs for CRM activation and BI/reporting.
- Schema contract, logging, monitoring, and drift monitoring.

## Component Summary

| Component | Responsibility | Input | Output |
|---|---|---|---|
| Betting source systems | Produce operational betting events. | Betting activity. | Raw bet records. |
| Raw betting data landing area | Store raw untrusted historical betting data. | Raw bet records. | Raw historical betting data available for batch reads. |
| Daily batch scheduler | Trigger the daily workflow and reruns. | Scheduled run or rerun request. | Validation and downstream batch jobs. |
| Validation job | Enforce business rules and data checks. | Raw batch read from landing data. | Validated bets, invalid rows, validation report. |
| Invalid / review | Keep bad rows explicit for investigation. | Invalid rows. | Reviewable invalid dataset. |
| Correction / rerun | Feed corrected data back into the workflow. | Reviewed or corrected issues. | Rerun request. |
| Validated bets | Provide a curated trusted data layer. | Valid rows. | Trusted input to feature generation. |
| Feature generation | Build customer-level features from the first 20 bets. | Validated bets. | Customer feature snapshot. |
| Versioned customer features | Provide a stable governed feature layer. | Feature snapshot. | Versioned feature dataset. |
| Cohort split | Separate training rows from scoring rows. | Versioned customer features. | Matured training cohort and newly eligible scoring cohort. |
| Training set | Hold labelled training data. | Older feature rows with known target. | Training dataset. |
| Model training | Train and evaluate the model on historical cohorts. | Training dataset. | Approved model and evaluation metrics. |
| Model registry | Store approved model artifacts and versions. | Approved model. | Loadable production model. |
| Batch scoring | Score daily eligible customers. | Approved model and scoring dataset. | Predictions. |
| Scored customers | Persist production predictions. | Predictions. | Activation and reporting dataset. |
| Drift monitoring | Compare production behaviour against the training reference. | Training reference and production outputs. | Retraining signal or alerts. |

## Tech Stack

This repository does not define an executable software stack. Based on the files present, the project uses:

- Markdown for the design note and README.
- Draw.io for the architecture diagram.
- PDF and PNG exports for shareable documentation outputs.

No `package.json`, `pubspec.yaml`, `requirements.txt`, `pyproject.toml`, Dockerfile, or similar runtime manifest is present.

## Techniques Covered

- Batch machine learning inference.
- Data validation and quarantine of invalid records.
- Feature engineering from early customer behaviour.
- Feature and model versioning.
- Time-based model evaluation.
- Cohort-based train/score separation.
- Idempotent reruns and controlled backfills.
- Operational monitoring and drift monitoring.
- System design trade-off analysis.

## Getting Started

There is no installation step required to read the project documentation.

To review the design:

1. Open `README.md` for the repository overview.
2. Read `design_note.md` for the full written design.
3. Open `entain-batch-ml-pipeline.drawio.png` for a quick visual reference.
4. Open `entain-batch-ml-pipeline.drawio` in Draw.io or diagrams.net if you need to edit the architecture diagram.
5. Use `design_note.pdf` when a PDF version is more convenient for sharing.

## Configuration

No environment variables, API keys, secrets, or external service configuration are documented in this repository.

## Usage

This repository is intended to be used as a design reference. It can support discussion around how to structure a batch ML scoring pipeline, including validation, feature generation, training, scoring, monitoring, and rerun responsibilities.

It is not directly runnable. There are no commands for starting an application, training a model, executing a pipeline, or deploying infrastructure in the current repository.

## Limitations

- The repository is a design prototype / documentation exercise, not a working pipeline.
- No source code, tests, CI configuration, deployment manifests, datasets, schemas, or model artifacts are included.
- The prediction target is intentionally described as an assumption, with examples such as retention, high-value customer status, or campaign response.
- Concrete technology choices for orchestration, storage, model training, model registry, monitoring, and deployment are not specified in code.
- Security, access control, data retention, privacy controls, and compliance processes are discussed only at a high system-design level.

## Future Improvements

- Add concrete schema examples for raw bets, validated bets, feature snapshots, and scored customer outputs.
- Define validation rules and failure categories in a machine-readable contract.
- Specify candidate orchestration, storage, training, registry, and monitoring technologies.
- Add a small synthetic example showing the first-20-bet feature window and train/score cohort split.
- Include sequence diagrams for normal daily runs, reruns after correction, and historical backfills.
- Add implementation scaffolding only if the repository moves beyond documentation into a working prototype.
