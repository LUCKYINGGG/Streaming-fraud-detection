# Notes

| Area                    | Central design question                                               |
| ----------------------- | --------------------------------------------------------------------- |
| Fraud detection         | How should we determine whether a transaction is suspicious?          |
| Stream processing       | How should we process continuously arriving transactions efficiently? |
| Monitoring              | How do we recognize abnormal system behavior?                         |
| Auditing                | How do we estimate how much fraud escapes detection?                  |
| Performance engineering | How do throughput, latency, memory and accuracy interact?             |

## Monitoring

### Business monitoring

- Transaction volume and value.
- Suspicious transaction frequency.
- Concentration of alerts.
- Estimated missed fraud.
- Detection effectiveness when labels become available.

### System monitoring

- Incoming transactions per second.
- Processing throughput.
- Decision latency.
- Pending transaction count.
- Memory consumption.
- Processing failures.
