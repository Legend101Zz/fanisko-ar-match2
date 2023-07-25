# Notes

Working notes for fanisko-ar-match2.

### 2023-07-06
- Extend the lint rule so the cost is paid once instead of once per page.
- Correct the request handler so the reported count matches the count actually performed.
- Guard the input validation so the ordering holds across runs.

### 2023-07-25
- Refactor the test fixture so the slow path is only taken when it is needed.
