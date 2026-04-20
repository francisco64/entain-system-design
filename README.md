# Design Note

## Assumptions that drive the design

- The assumed application is **daily customer scoring for campaign activation and business reporting**.
- The first 20 bets are treated as an **early-behaviour window** that is informative enough to support useful prediction.
- A prediction target exists **after** that early window, for example:
  - retained in the next 30 days
  - high-value customer in the next period
  - likely responder to a campaign
- Because the target happens **after** the first 20 bets, customers used for training must be **old enough for the outcome to already be known**.
- Customers scored in production are **newly eligible customers** whose future outcome is still unknown.
- This assumption drives the **cohort split** and keeps training and scoring disjoint.

## Why batch scoring was chosen

The key design choice is not batch training, because training is usually batch anyway. The real choice is the **inference mode**.

I assumed **daily batch inference** because the most plausible downstream applications for this feature set are:

- **campaign activation**: once-a-day targeting, suppression, or prioritization
- **BI / reporting**: daily score distributions, segment counts, and business tracking

These use cases do not need instant decisions. They need a reliable daily scored population. That makes batch inference simpler, cheaper, easier to validate, and easier to rerun.

If the application instead required **continuous updates as events arrive**, for example:
- continuously refreshed campaign eligibility
- near-real-time risk monitoring
- live operational dashboards with current-state features

then a **streaming design** would make more sense, because the value would come from processing new events continuously rather than waiting for the next daily batch.

---

## Component summary

| Component | Responsibility | Input | Output |
|---|---|---|---|
| Betting source systems | Produce operational betting events | Betting activity | Raw bet records |
| Raw betting data landing area | Store raw untrusted historical betting data | Raw bet records | Raw historical betting data available for batch reads |
| Daily batch scheduler | Trigger the daily workflow and reruns | Scheduled run or rerun request | Validation and downstream batch jobs |
| Validation job | Enforce business rules and data checks | Raw batch read from landing data | Validated bets, invalid rows, validation report |
| Invalid / review | Keep bad rows explicit for investigation | Invalid rows | Reviewable invalid dataset |
| Correction / rerun | Feed corrected data back into the workflow | Reviewed / corrected issues | Rerun request |
| Validated bets | Curated trusted data layer | Valid rows | Trusted input to feature generation |
| Feature generation | Build customer-level features from the first 20 bets | Validated bets | Customer feature snapshot |
| Versioned customer features | Stable governed feature layer for downstream use | Feature snapshot | Versioned feature dataset |
| Cohort split | Separate training rows from scoring rows | Versioned customer features | Matured training cohort, newly eligible scoring cohort |
| Training set (matured labels) | Training cohort with known outcomes | Older feature rows with known target | Training dataset |
| Model training | Train and evaluate the model on historical cohorts | Training dataset | Approved model, evaluation metrics |
| Model registry | Store approved model artifact/version | Approved model | Loadable production model |
| Newly eligible customers | Select rows ready for inference now | Cohort split output | Scoring dataset |
| Batch scoring | Score daily eligible customers | Approved model + scoring dataset | Predictions |
| Scored customers | Persist production predictions | Predictions | Activation/reporting dataset |
| CRM / campaign activation | Use scores for campaign decisions | Scored customers | Daily targeting / suppression / prioritization |
| BI / analytics / reporting | Use scores for analysis and dashboards | Scored customers | Reporting views |
| Schema contract | Govern validation and feature definitions | Rules / schema definitions | Controlled inputs and outputs |
| Logging / monitoring | Collect reports, metrics, and alerts | Pipeline events | Operational visibility |
| Drift monitoring | Compare production feature/score behaviour against training reference | Training reference + production outputs | Retraining signal / alerts |

---

## Core design choices

### Validation before feature generation
Raw data is treated as untrusted. Validation is a hard gate before feature generation so downstream consumers only read trusted rows.

### Explicit invalid-record path
Invalid rows are not dropped silently. They are isolated into a review path and can be corrected and rerun. In practice, the invalid output can include useful debugging fields such as failed rule category and expected values for rule-based checks.

### Shared feature layer
Training and scoring both read from the same versioned feature layer. This keeps feature definitions consistent across model development and production use.

### Cohort split
The cohort split is the key block in the design.

- **Training rows** are older customers whose outcome is already known.
- **Scoring rows** are newly eligible customers whose outcome is not known yet.

This matters because if the same active rows were used for both training and scoring, model metrics would become overoptimistic and the production setup would leak future information into development.

### Versioning
The feature layer and model artifacts are versioned so reruns, backfills, retraining, and scored outputs are traceable.

### Time-based evaluation
Model training includes a **time-dependent split**:
- older periods for training
- later periods for evaluation

This is important because the problem is time ordered. Evaluation on later data is a more realistic estimate of production behaviour, and those evaluation metrics are part of the logged training metrics.

---

## How training and scoring stay disjoint

The assumed application predicts a **future customer outcome from early behaviour**. Because of that:

- training needs customers for whom the later outcome is already observed
- scoring needs customers who have reached the first-20-bet feature window but whose later outcome is still unknown

So the separation is not based on different feature logic. It is based on **different customer cohorts at different points in time**.

That is why the cohort split exists in the architecture.

---

## Reruns, idempotency, and backfills

- Reruns happen when invalid rows are corrected or an affected batch must be rebuilt.
- Idempotency depends on tracking:
  - run ID
  - batch date / input snapshot
  - feature version
  - model version
- Reproducibility in training also depends on storing:
  - random seed
  - training configuration
  - hyperparameters
- Backfills are used when historical outputs must be regenerated in a controlled way.

---

## What is monitored in production

| Area | What is monitored | Why it matters |
|---|---|---|
| Data quality | batch arrival, freshness, valid vs invalid row counts, invalid counts by rule | Detect broken inputs early |
| Feature pipeline | feature row counts, feature freshness, cohort counts | Confirm the daily pipeline produced usable data |
| Training | train/evaluation metrics, dataset size, model version, seed, hyperparameters | Detect overfitting and keep training reproducible |
| Scoring | number of scored customers, scoring failures, daily score distribution | Confirm scoring completed and outputs look reasonable |
| Drift | feature distribution shift between training reference and current production scoring data | Detect when the model may no longer generalize well |
| Alerting | missing batch, spike in invalid rows, unexpected drop in eligible customers, strong drift, repeated retraining without improvement | Escalate operational or model issues quickly |

---

## Assumptions and system-design trade-offs

### Assumptions
- The main business use is **daily activation and reporting**, so daily batch inference is sufficient.
- The first 20 bets contain enough signal for useful early-customer prediction.
- Training rows already contain the target once enough time has passed.
- Invalid records can be reviewed and, when useful, corrected and rerun.
- Retraining can improve model quality after meaningful drift.
- Historical scores are not automatically recomputed after every new model unless a separate rescoring policy is added.

### Trade-offs
- **Batch inference vs streaming**: batch is simpler and more reproducible; streaming would provide fresher outputs but with more operational complexity.
- **Single governed feature layer vs separate training/scoring feature paths**: one shared layer improves consistency; separate paths could be more specialized but would increase the risk of feature mismatch.
- **Explicit invalid-data review vs direct dropping**: quarantine improves trust and debuggability; it adds operational steps.
- **Versioned outputs vs overwrite-only outputs**: versioning improves auditability and backfills; it increases storage and metadata management.
