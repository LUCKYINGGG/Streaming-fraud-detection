[Project overview](../README.md) · [Experiment plan](EXPERIMENT.md)

# System architecture

The planned application runs in one Python process. Two components have different views of the same payment. The simulator can read the historical label. The detector learns it only when the simulator delivers the outcome.

## Follow one payment

Suppose a payment arrives Monday at 10:00. This example uses a simulated 24-hour delay. The score and threshold are illustrative.

| Simulated time | Event | What the detector can do |
| --- | --- | --- |
| Monday 10:00 | Payment 42 arrives | Save the features available now. Score it with model v1. |
| Monday 10:00 | Score 0.12, threshold 0.15 | Record the decision to leave it unflagged. Its outcome is pending. |
| Tuesday 00:00 | Training checkpoint | Exclude payment 42 from supervised training and validation. |
| Tuesday 10:00 | Fraud confirmed | Record one missed fraud against v1. Keep the original score and decision. |
| Next checkpoint | Outcome is available | Include the example if it falls in the selected training period. |

During the initial warm-up, transactions and outcomes accumulate without predictions. The evaluation excludes this period. Once scoring begins, both strategies receive the same transactions in the same order.

## Responsibilities

| Component | Owns | Boundary |
| --- | --- | --- |
| Dataset adapter | Field meanings, units, missing values and timestamp conversion | Emits transactions in `(event_time, transaction_id)` order. Separates labels from features. |
| Simulator | Virtual clock, delayed outcomes and training checkpoints | Delivers transactions and outcomes as separate events. Changing playback speed preserves their order. |
| Scoring and review | Fitted preprocessing, classifier, threshold and model version | Produces a risk score and a review flag. The payment has already completed. |
| Training | Selection of eligible history, chronological validation and candidate comparison | Replaces the active version only at an accepted checkpoint. Keeps the previous version if validation fails. |
| Reporting | Alert volumes, confirmed misses and processing times | Uses stored decisions. Pending outcomes remain separate from known legitimate payments. |

At a checkpoint, take a snapshot of outcomes released strictly before that time. Activate any accepted candidate before scoring the next transaction. For equal timestamps, process the checkpoint first, then transactions by ID, then outcomes. This proposed ordering keeps the replay deterministic.

## SQLite history

One local database per replay keeps the first schema small. The simulator reads the labeled source separately. The detector stores an outcome row only after the label is released.

~~~mermaid
erDiagram
    TRANSACTIONS ||--o{ PREDICTIONS : receives
    TRANSACTIONS ||--o| OUTCOMES : resolves

    TRANSACTIONS {
        integer transaction_id PK
        integer event_time
        text features_json
    }
    PREDICTIONS {
        integer transaction_id PK, FK
        text strategy PK
        text model_version
        integer scored_at
        real score
        real threshold
        integer flagged
    }
    OUTCOMES {
        integer transaction_id PK, FK
        integer confirmed_at
        integer is_fraud
    }
~~~

The field layout is a proposal. The three tables serve different purposes.

- **Transactions** preserve the original feature values. The feature snapshot excludes labels, future aggregates and information learned during review.
- **Predictions** have a composite key of `(transaction_id, strategy)`. A scored payment can have one fixed-model decision and one retrained-model decision. A later model update cannot overwrite either.
- **Outcomes** store one final label per payment. A missing row means the outcome is pending. Training joins transactions to outcomes by ID, so two predictions never create two training examples.

A small run log can record the configuration, training cutoffs, model versions and promotion decisions. A model version identifies the fitted preprocessing and classifier used together.

## Technology choices

| Choice | Reason |
| --- | --- |
| Python with a virtual clock | Reproduce weeks of activity in a local run without waiting for real time to pass. |
| pandas and NumPy | Prepare the selected feature columns and training batches. |
| scikit-learn pipeline with logistic regression | Establish an interpretable baseline and apply the same fitted transformations during scoring. |
| SQLite through Python's `sqlite3` | Query historical decisions and eligible labels without managing a database server. |
| pytest and a command-line report | Check behavior at time boundaries and make each experiment repeatable. |

Start with one local trainer. A future Spark implementation could reuse the event definitions, eligibility rules, retraining schedule and evaluation criteria. It would need its own data loading, fitted transformations, model persistence and scoring integration. The reason to revisit training infrastructure would be measured limits on memory or retraining time.

## What stays outside the first release

The first replay reveals every outcome after a fixed delay, so it can count missed fraud directly. If a later simulator reveals only reviewed or disputed outcomes, sampling unflagged payments becomes useful for estimating what remains unseen. That change would also affect which labels are available for training.

The first monitor uses exact counts. Approximate counters, a dashboard and independent producers and consumers can follow once the baseline works.
