# Exercise 7

## 1. Architecture Decision

I chose Architecture B – The lake is the truth.

Instead of maintaining a separate state file, the job determines the last processed Kafka offsets directly from the lake.

This avoids inconsistencies between a state file and the actual data. 
New records are first written to a staging folder and then published to the lake using an atomic rename.

## 2. Implementation

```python
def run_once():
    start = lake_position()
    new = read_new(start)
    run = write_files(new, STAGING)
    publish(run)
```

The job first checks which offsets are already stored in the lake and reads only the new records.

The new data is written to a staging folder before being published.

If the job crashes before publishing, the lake remains unchanged and the records are processed again during the next run.

If the job crashes after publishing, the records are already in the lake and `lake_position()` prevents them from being processed again.

This ensures exactly-once behavior under the tested crash scenarios.

## 3. Test Results

The `check_all(run_once)` function was executed successfully.

| Situation | Records in Lake | Duplicates | Missing | Not Loaded | Result |
|---|---:|---:|---:|---:|---|
| 1. First run | 2,000,000 | 0 | 0 | 0 | PASS |
| 2. New records | 2,100,000 | 0 | 0 | 0 | PASS |
| 3. Nothing new | 2,100,000 | 0 | 0 | 0 | PASS |
| 4. Crash while writing | 2,100,000 | 0 | 0 | 100,000 | PASS |
| 4. Recovery | 2,200,000 | 0 | 0 | 0 | PASS |
| 5. Crash after writing | 2,200,000 | 0 | 0 | 100,000 | PASS |
| 5. Recovery | 2,300,000 | 0 | 0 | 0 | PASS |

**Final checker output:**

`Exactly once after every run: YES`

All five test situations passed. No duplicates or missing records were detected, and all temporarily unloaded records were successfully recovered during the next run.