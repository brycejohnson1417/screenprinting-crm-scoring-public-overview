# Failure Modes And Mitigations

## Duplicate Accounts

Risk: the same organization appears under multiple names.

Mitigation: normalize names, emails, domains, and external IDs before scoring.

## Stale Imports

Risk: old data can produce stale priority recommendations.

Mitigation: display import timestamp and suppress action recommendations when data is too old.

## Malformed Orders

Risk: missing dates, amounts, or account names can distort scoring.

Mitigation: validate rows and route broken records into a review bucket.

## API Rate Limits

Risk: live vendor APIs may throttle repeated imports.

Mitigation: schedule imports, cache responses, and use incremental sync checkpoints.

## Over-Weighted Revenue

Risk: high historical spend can hide declining engagement.

Mitigation: balance value with recency, responsiveness, and data quality.

