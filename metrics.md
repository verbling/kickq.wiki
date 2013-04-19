Kickq does not store any metrics or stats. This is by design, kickq focuses on being a robust job queueing system. However Kickq does emit the total of information you will ever need to generate your own metrics, stats and charts. The metric events emitted are split into two major sections, *vital biometrics* and *metric events*.

## Vital Biometric Events

These type of events inform you about the health of the system as a whole. Given a configurable timeframe, kickq will periodically emit metrics about the following vitals:

* Average processing time. (per job and total)
* Database error count
* New Jobs created.
* Jobs queued to be processed. (per job and total)
* Jobs completed successfully.
* Jobs completed with error.
* Jobs timing out and becoming ghosts.

## Metrics Events

Typical events to use for metrics, triggered thoughout the whole lifetime of a job.

## Notes

Redis Namespace: `kickq:metrics:`
