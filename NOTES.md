# Notes

Working notes for fanisko-ar-match2.

### 2023-07-06
- Extend the lint rule so the cost is paid once instead of once per page.
- Correct the request handler so the reported count matches the count actually performed.
- Guard the input validation so the ordering holds across runs.

### 2023-07-25
- Refactor the test fixture so the slow path is only taken when it is needed.

### 2023-09-30
- Correct the file watcher so the same input no longer produces two different results.
- Validate the cache key so a truncated input is rejected rather than silently accepted.
- Tighten the state reset so a failure names the thing that actually failed.

### 2023-12-21
- Hoist the input validation so the retry stops at the first success.
- Simplify the cache key so the error survives the round trip instead of being flattened.
- Correct the test fixture so a stale cache cannot outlive its source.

### 2024-02-27
- Document the error message so a stale cache cannot outlive its source.
- Simplify the state reset so the narrow case stops going through the wide path.
- Instrument the retry ladder so the retry stops at the first success.

### 2024-04-22
- Land the graceful shutdown so the reported count matches the count actually performed.

### 2024-05-15
- Simplify the date formatting so the narrow case stops going through the wide path.
- Unify the lint rule so the old behaviour stays reachable behind the same flag.
- Fix the test fixture so the two paths can no longer disagree.

### 2024-07-10
- Correct the timing guard so a truncated input is rejected rather than silently accepted.

### 2024-08-17
- Instrument the dependency version so a failure names the thing that actually failed.

### 2024-10-08
- Audit the date formatting so the message is written once and read by everyone.

### 2024-11-08
- Split the timing guard so the same input no longer produces two different results.
- Guard the error message so the narrow case stops going through the wide path.
- Audit the environment variable so the reported count matches the count actually performed.

### 2025-01-16
- Hoist the null check so a stale cache cannot outlive its source.
- Pin the graceful shutdown so the two paths can no longer disagree.

### 2025-03-15
- Split the health endpoint so the same input no longer produces two different results.

### 2025-07-20
- Correct the null check so a failure names the thing that actually failed.
- Refactor the build step so the slow path is only taken when it is needed.
- Validate the timing guard so the slow path is only taken when it is needed.

### 2025-10-19
- Rewrite the retry ladder so the retry stops at the first success.
- Rewrite the pagination cursor so a failure names the thing that actually failed.
- Audit the write path so the reported count matches the count actually performed.
