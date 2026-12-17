# Streaming Fraud Detection

**Can weekly retraining help analysts catch more fraud with the same number of reviews?**

This project explores that question by replaying completed payments in the order they occurred. A model must decide which transactions to flag before it learns their outcomes. When a fraud label arrives, the system can evaluate the original decision and use the example in a later training run.

**Project status** · The architecture and first experiment are documented. Implementation and model comparisons are pending.

## How it works

![The simulator releases transactions and delayed outcomes separately. The detector records its decisions in SQLite and uses confirmed history to train and validate new model versions.](doc/assets/system-design.svg)

The **simulator** controls time. The **fraud detection system** scores each payment, records the decision and monitors the stream. For example, if a customer reports a Monday payment as fraudulent on Wednesday, Tuesday’s training run must exclude that payment.

[Explore the architecture and SQLite schema](doc/ARCHITECTURE.md) · [Read the experiment plan](doc/EXPERIMENT.md)

## Why compare models over time?

The busiest week in the proposed 35-day replay had **35,701 transactions and 869 fraud cases**. The last week had **24,539 transactions and 889 fraud cases**. That shift gives us a way to test how both strategies perform as the mix of payments changes.

![Weekly IEEE-CIS transaction counts and fraud rates. Between weeks four and five, volume fell from 34,906 to 24,539 while the share labeled fraud rose from 2.07% to 3.62%.](doc/assets/replay-profile.svg)

These are historical counts from the labeled IEEE-CIS data. The [weekly breakdown](doc/EXPERIMENT.md#replay-data) includes the day boundaries and label counts.

## First experiment

Both strategies start with the same model and score the same subsequent transactions.

| Strategy | What happens at each weekly checkpoint |
| --- | --- |
| Fixed baseline | Keep the initial model and its review threshold. |
| Periodic retraining | Train a candidate using available outcomes. Compare it with the active model before deciding whether to switch. |

We will compare how many fraud cases each strategy catches at equal review capacity. Separately, we will measure how often each model flags a payment during replay and how long scoring takes.

The first version targets one machine with **Python**, **scikit-learn** and **SQLite**. A command-line report will summarize the replay. A dashboard and distributed training are possible extensions.
