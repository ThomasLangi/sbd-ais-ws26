# Exc_8
## 1. Architecture Decision

The original example met the on-call engineer's requirement (p95 of 11.6 seconds), 
but not the operations team's requirement (87.3% correct rows).

I chose architecture B (Alert early, correct later) because it meets the requirements of both teams. 
An alert is sent as soon as three severe crashes are detected. 
Late records are included using a watermark of 30 seconds.

The on-call engineer receives alerts immediately, while the operations team waits for the final counts. 
The disadvantage is that every reader of `crash_alerts` must handle duplicates and updates correctly.


## 2. Spark Query

Spark processes new records in micro-batches and keeps the crash count for each user and interval in its state.

![Query runs](ui-runs.png)

The query ID stays the same after the restart, but the Run ID changes. 
Spark reuses the Kafka offsets and state from the checkpoint. 
This is similar to architecture A (State file) from Exercise 7.

![Batch duration and watermark](ui-delay.png)

Most micro-batches take around 1–1.5 seconds. The watermark gap is around 31 seconds, 
but alerts are sent earlier because we use update mode.

![State](ui-state.png)

Spark keeps around 2,000–2,600 state rows. Old state rows are regularly removed when their intervals are complete. 
No late rows were dropped in the displayed run.


## 3. Pager

The pager ignored 13 repeated alerts after the restart and 151 updates caused by changes in the crash count.

Without the `if` statement, the on-call engineer would receive multiple notifications for the same problem (821 instead of 657). 
The pager ensures that each problem only triggers one notification.

## 4. check_all output

```text
  1 s  query started; writing 2,000 live records/s into `logs`
       watch it in the Spark UI (http://localhost:4040 -> Structured Streaming) and the topic crash_alerts in Kafka UI
 47 s  the query stopped right after writing alerts (simulated crash)
 49 s  query restarted from its checkpoint
131 s  260,000 records written (13,014 late); waiting until the query has processed them

THE CHECK: 260,000 log records in 130 s, 13,014 of them late (by up to 30 s);
           your query was stopped once and restarted from its checkpoint.
THE TRUTH: 657 problems (a user with more than 2 severe crashes in one 10-second interval) in 8 intervals,
           counted over every record written, late ones included.

ON-CALL ENGINEER: a page at most 20 s after the interval ends, for 95 % of the problems
  delay of the page after the interval ends             p50 -0.2 s · p95 17.2 s       MET
    (negative: paged before the interval was over)
  problems paged                                        657 of 657 (100.0 %)
  messages in crash_alerts → pages                      821 → 657
    ignored: repeats (written again after the restart)  13
    ignored: updates (a new count, same problem)        151

OPERATIONS TEAM: a correct report, at least 99 % of the rows right, late records included
  rows correct (right problem, right count)             657 of 657 (100.0 %)          MET
    missing: a problem not in the report                0
    wrong count                                         0
    extra: in the report, but not a problem             0
  read from                                             ops_view(messages)

RESULT: on-call engineer served (p95 17.2 s, needs ≤ 20 s) · operations team served (100.0 % correct, needs ≥ 99 %)
```