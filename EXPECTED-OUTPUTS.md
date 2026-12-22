# Sample Outputs and Expected Findings

Status: calculated from the eight synthetic CSV records, not captured from Log Analytics. Actual KQL execution remains to be validated.

## Query 01: Timeline

| UTC time (15 December 2026) | Event ID | Application | Source IP | Result |
|---|---|---|---|---|
| 09:00 | evt-001 | Microsoft 365 | 192.0.2.10 | Failure (50126) |
| 09:02 | evt-002 | Microsoft 365 | 192.0.2.10 | Failure (50126) |
| 09:04 | evt-003 | Microsoft 365 | 192.0.2.10 | Failure (50126) |
| 09:06 | evt-004 | Microsoft 365 | 192.0.2.10 | Success (0) |
| 09:11 | evt-005 | Azure Portal | 198.51.100.20 | Success (0) |
| 10:00 | evt-007 | Microsoft 365 | 192.0.2.10 | Success (0) |

Expected rows: 6. The three failed sign-ins immediately precede a success from the same identity and IP. The 09:11 success uses another source address. Neither fact proves compromise.

## Query 02: Failures by source

| Identity | Source IP | Failures | Successes | First seen (UTC) | Last seen (UTC) |
|---|---|---:|---:|---|---|
| analyst@example.invalid | 192.0.2.10 | 3 | 2 | 09:00 | 10:00 |
| analyst@example.invalid | 198.51.100.20 | 0 | 1 | 09:11 | 09:11 |
| other@example.invalid | 203.0.113.30 | 1 | 1 | 09:20 | 10:30 |

Expected rows: 3. Sort order follows failure count descending. These are counts across the whole synthetic dataset, not within a sliding time window.

## Query 03: Failure-followed-by-success candidate

| Identity | Source IP | Failure count | First failure UTC | Last failure UTC | Success UTC | Success event |
|---|---|---:|---|---|---|---|
| analyst@example.invalid | 192.0.2.10 | 3 | 09:00 | 09:04 | 09:06 | evt-004 |

Expected rows: 1. The 10:00 success does not qualify because its preceding failures are more than 15 minutes earlier. The 09:11 success does not qualify because its IP differs. The query counts failures separately for each successful event and uses a strict earlier-than comparison.

## Analyst interpretation

Confirmed within the synthetic scenario: three failures from one identity/IP occurred within six minutes before a successful sign-in. A separate successful sign-in used another IP five minutes later. This supports investigation, not an account-takeover finding. To determine whether activity was unauthorised, obtain legitimate user confirmation, device and network context, authentication details, non-interactive sign-ins, relevant audit events, and any associated alerts.

## Limitations

These synthetic records omit MFA details, Conditional Access outcomes, device identifiers, geolocation, audit events and actual tenant provenance. IPs are reserved documentation examples, not threat indicators. `ResultType` is simplified to success `0` versus non-zero failure for this exercise; production sign-in interpretation requires checking the full record. Query 03 is a demonstration pattern, not a production-ready detection rule or a claim of validated performance.
