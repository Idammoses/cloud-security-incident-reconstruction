# KQL Review: Syntax and Logic

Review status: static review plus independent calculation against the CSV. No Kusto engine execution has occurred.

## Query 01
- `datatable` schema and eight rows have consistent field counts and types by inspection.
- The identity filter selects six records; ordering is chronological.
- The query uses a fixed synthetic dataset, so the Log Analytics time-range selector should not be treated as a live-data filter.

## Query 02
- `countif(ResultType != "0")` and `countif(ResultType == "0")` provide expected totals for the simplified dataset.
- Results are grouped by identity and IP, so one identity can have multiple rows.
- The totals are not bounded to a rolling detection window.

## Query 03: corrected logic
- Earlier implementation counted all failures by identity/IP first, then checked only the latest failure against each success. This could include stale failures in the count and create false positives.
- Corrected version joins successes with earlier failures from the same identity and IP, limits each success to its own preceding 15-minute window, then counts and thresholds failures.
- This still does not deduplicate retries, handle every production sign-in nuance or establish malicious intent. Test edge cases before using as a detection.

## Syntax notes
- Each `.kql` file is self-contained and begins with `let SyntheticSignins = datatable(...) [...]`.
- Run one file at a time in a KQL-capable query editor.
- `datetime(...)`, `summarize`, `countif`, `join kind=inner`, `project`, and `order by` are standard KQL constructs.
- The corrected query requires no live `SigninLogs` table.
- Static review is not a substitute for executing the query in Log Analytics.
