# Cloud Security Incident Reconstruction Lab

**Status: In progress | First release: synthetic-data investigation starter**

Author: Moses Idam

## Objective
Build an evidence-led cloud security investigation portfolio, beginning with suspicious Microsoft Entra ID sign-in patterns, KQL analysis and incident timeline reconstruction.

## What is included now
- `data/synthetic_signins.csv`: eight invented sign-in records using reserved documentation IP ranges and invalid example identities.
- `queries/01_timeline.kql`: chronological activity for the test identity.
- `queries/02_failures_by_source.kql`: success/failure counts by identity and source.
- `queries/03_failure_followed_by_success.kql`: detect at least three failures followed by success within 15 minutes, for the same identity and source IP.

## Run the queries
Open Azure Log Analytics Logs or another compatible KQL environment and paste one entire `.kql` file into the query editor. Each query declares its own `datatable` with the synthetic records. No live tenant data, connector, workspace ingestion or Sentinel deployment is needed to understand the logic. Run each query separately. The CSV is provided for independent review and does not need importing.

## Expected results from the supplied synthetic data
- Timeline: six events for `analyst@example.invalid`.
- Failure summary: three failures and two successes from `192.0.2.10`; one success from `198.51.100.20`.
- Sequence detection: one candidate, last failure at 09:04 UTC followed by success at 09:06 UTC on 15 December 2026.

These are expected results derived from the invented dataset, **not evidence of compromise**. A matching sign-in sequence alone does not prove malicious access. No queries have been run against a live Microsoft Entra tenant as part of this release.

## Review and validation materials
- `EXPECTED-OUTPUTS.md`: calculated sample outputs and analyst interpretation.
- `KQL-REVIEW.md`: static syntax/logic review and correction record.
- `VALIDATION-CHECKLIST.md`: step-by-step Log Analytics tests, including negative cases.

## Investigation questions
1. Which failed sign-ins precede the successful sign-in?
2. Does the sequence share the same identity and IP address?
3. Are later successful sign-ins from another source relevant?
4. What audit, MFA, device, application and contextual evidence is missing?
5. What alternative benign explanations remain possible?

## Next milestones
- Validate query outputs in a KQL environment and capture sanitised screenshots.
- Add a timestamped evidence register, hypotheses and incident report.
- Test the detection against additional benign cases and document false positives.
- Optionally integrate authorised live test-tenant logs into Log Analytics and Sentinel after checking permissions, licensing and costs.

## Security and integrity
All records are synthetic. Do not upload customer logs, tokens, passwords or personal information. Preserve source records, document provenance, use UTC and distinguish observations from inferences.

## References
- https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins
- https://learn.microsoft.com/en-us/azure/sentinel/create-analytics-rules
