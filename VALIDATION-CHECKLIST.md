# Log Analytics Query Validation Checklist

Environment: authorised Azure Log Analytics workspace. These self-contained synthetic KQL queries do not require Entra diagnostic settings, Sentinel or ingestion. Record actual execution results before marking complete.

## Before execution
- [ ] Confirm the correct Azure subscription and permitted Log Analytics workspace.
- [ ] Confirm read access to query the workspace; do not modify data connectors or retention settings.
- [ ] Review the `.kql` file: it declares `SyntheticSignins` using `datatable`, not a real user table.
- [ ] Ensure no secrets, real users or customer logs have been inserted into the examples.
- [ ] Record date, workspace name (privately), analyst and test purpose.

## Query 01: timeline
- [ ] Open Logs for the chosen Log Analytics workspace.
- [ ] Paste the full `queries/01_timeline.kql` contents and select Run.
- [ ] Verify no parser/runtime errors.
- [ ] Confirm exactly 6 rows for `analyst@example.invalid`.
- [ ] Confirm ascending UTC timestamps and IDs evt-001, evt-002, evt-003, evt-004, evt-005, evt-007.
- [ ] Save a redacted screenshot or exported result and record pass/fail.

## Query 02: counts
- [ ] Run `queries/02_failures_by_source.kql` as a separate query.
- [ ] Confirm exactly 3 grouped rows.
- [ ] Confirm analyst/192.0.2.10 = 3 failures, 2 successes.
- [ ] Confirm analyst/198.51.100.20 = 0 failures, 1 success.
- [ ] Confirm other/203.0.113.30 = 1 failure, 1 success.
- [ ] Record any discrepancy and the exact error message.

## Query 03: sequence detection
- [ ] Run `queries/03_failure_followed_by_success.kql` separately.
- [ ] Confirm exactly 1 row: evt-004 at 09:06 UTC, with 3 preceding failures.
- [ ] Confirm first failure 09:00 UTC and last failure 09:04 UTC.
- [ ] Confirm evt-007 at 10:00 UTC and evt-005 at 09:11 UTC are excluded.
- [ ] Capture redacted output and record pass/fail.

## Negative and boundary tests
- [ ] In a temporary copy, change one of the three qualifying failure IPs and confirm the candidate disappears.
- [ ] In a temporary copy, move one qualifying failure to more than 15 minutes before evt-004 and confirm the candidate disappears.
- [ ] In a temporary copy, change evt-004 ResultType from `0` to a non-zero value and confirm no qualifying candidate remains.
- [ ] Restore the original file after each test; do not overwrite baseline evidence.

## Final acceptance
- [ ] All three queries execute without errors in the target KQL environment.
- [ ] Outputs match `EXPECTED-OUTPUTS.md`, or differences are explained and corrected.
- [ ] Screenshots/results are labelled synthetic and show query date and version.
- [ ] Findings distinguish suspicious patterns from confirmed compromise.
- [ ] Record query versions, environment, observed results, limitations and reviewer.
- [ ] Update README status only after the tests have actually passed.

## Troubleshooting
- Parser error: copy the complete file including its initial `let` declaration and final expression; run one file at a time.
- Empty or unexpected result: confirm that the full `datatable` block was included and the values were not edited.
- Permissions error: verify workspace read permissions with the owner; do not elevate privileges merely to run a demonstration.
- Query time selector: these are fixed datatable records, not workspace-ingested `SigninLogs`; do not assume the portal time picker filters them.
