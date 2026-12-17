[Project overview](../README.md) · [System architecture](ARCHITECTURE.md)

# Fixed model versus periodic retraining

**Question** · If analysts can review the same number of payments each week, which strategy identifies more fraud?

This is a proposed experiment. The data profile below comes from historical records. The model comparison has yet to run.

## Replay data

The first 35 days of the labeled [IEEE-CIS Fraud Detection dataset](https://www.kaggle.com/competitions/ieee-fraud-detection/data) contain 151,205 transactions, including 4,003 labeled as fraud. Day 1 starts at the first `TransactionDT` value of 86,400. Each day covers 86,400 seconds. Weeks are consecutive seven-day blocks from that starting point.

![Five weeks of transaction volume and historical fraud rates](assets/replay-profile.svg)

| Replay days | Transactions | Labeled fraud | Fraud rate | Proposed use |
| --- | ---: | ---: | ---: | --- |
| 1–7 | 27,596 | 804 | 2.91% | Warm-up |
| 8–14 | 28,463 | 717 | 2.52% | Warm-up and initial validation |
| 15–21 | 35,701 | 869 | 2.43% | Score with the shared initial model |
| 22–28 | 34,906 | 724 | 2.07% | Compare after the first retraining opportunity |
| 29–35 | 24,539 | 889 | 3.62% | Compare after the second opportunity |

To reproduce the profile, read `train_transaction.csv`, compute `day = 1 + (TransactionDT - 86400) // 86400`, and keep days 1–35. Group by `1 + (day - 1) // 7`. Count rows and sum `isFraud` in each group. Only the simulator and retrospective profile have access to the original labels.

The dataset is a historical replay source. The outcome delay below is a simulation assumption. Document the availability of each input feature before using it. An anonymized field with unknown timing can compromise a claim about what was knowable at scoring time.

## Proposed schedule

Use a 24-hour label delay and a weekly checkpoint after 14 days of warm-up. Each checkpoint occurs at the start of the named day. Only outcomes released before the checkpoint are available. A one-day gap before validation also simulates what the trainer could have known when validation began.

| Checkpoint | Fit on days | Gap | Validate on days | Outcomes pending | Score on days |
| --- | --- | --- | --- | --- | --- |
| Start of day 15 | 1–9 | 10 | 11–13 | 14 | 15–21 |
| Start of day 22 | 1–16 | 17 | 18–20 | 21 | 22–28 |
| Start of day 29 | 1–23 | 24 | 25–27 | 28 | 29–35 |

1. Fit preprocessing and logistic regression using only the training slice. Use the validation slice to set a score threshold targeting a 5% review rate.
2. Give both strategies the same initial model and threshold. The fixed strategy keeps them for the full run.
3. At subsequent checkpoints, train a candidate and score the candidate and incumbent on the same validation slice. Prefer the candidate only if it catches more fraud at equal review capacity. Keep the incumbent on a tie or if the comparison is inconclusive.
4. Record new decisions as payments arrive. After day 35, release outstanding outcomes before calculating the final metrics.

The schedule, 5% target and replacement rule are starting assumptions. Fix them before comparing the strategies. If the policy changes after examining its results, use a later, untouched period for a fresh evaluation.

## How to compare the strategies

**Equal review capacity.** For each scored week, rank each strategy's scores from highest to lowest. Break ties by ascending transaction ID. Take the first `floor(0.05 × weekly transactions)` for each strategy. Compare the number of fraud cases in those equally sized lists and the fraction of all fraud they capture. Use the same ranking rule within each validation slice when comparing models.

**Actual decisions.** During replay, each strategy flags a transaction when its score meets or exceeds its current threshold. The resulting workload can exceed or fall below 5%. Report alert volume, precision, recall and missed fraud from those original decisions. The retrospective ranking above never changes a recorded flag.

**Processing cost.** Measure scoring time per transaction and elapsed time per training run separately. Record the machine, selected features and sample sizes. Keep simulated time separate from wall-clock time.

## Evidence required before reporting results

- Changing a future label leaves all earlier predictions, preprocessing and model choices unchanged.
- Both strategies score the same transaction IDs. They agree through day 21 and can diverge only after an accepted replacement.
- For each strategy, flagged plus unflagged equals the number scored. After the last outcome arrives, detected plus missed fraud equals all fraud in the scored period.
- Repeating a replay with the same data, configuration and seed reproduces model choices and decisions. Timing measurements may vary.
