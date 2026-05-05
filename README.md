# Screenprinting CRM Scoring Public Overview

This is a redacted public overview of a screenprinting CRM scoring workflow. It describes the product problem, architecture, and scoring model without exposing production source, customer records, private API credentials, or raw order exports.

If this becomes a public repo, use the generalized name `screenprinting-crm-scoring-public-overview` unless the business explicitly approves branded naming.

## Product Problem

Sales and account teams need to know which customers and leads deserve attention first. Raw order/customer records are useful, but operators need a clearer view of recency, order volume, value, trend, and follow-up priority.

## What The System Does

- Imports customer/order data from a print operations platform or CSV export.
- Normalizes account identity across repeated orders and contacts.
- Scores accounts using recency, frequency, value, and operational signals.
- Ranks customers and leads into action-oriented buckets.
- Provides dashboard views for follow-up, reactivation, and high-value accounts.

## Architecture Notes

- Ingestion adapter for vendor API or redacted CSV input.
- Normalization layer for customers, contacts, orders, and account identity.
- Scoring service with explainable scoring components.
- Dashboard UI with ranking, filters, and account detail drilldowns.
- Server-side credential handling only; no API tokens in browser code.

## Data And Privacy Boundary

Public examples must use synthetic customers, fake order IDs, fake contacts, and placeholder revenue.

Do not publish:

- Raw customer/order exports.
- Real contact names, emails, phone numbers, schools, groups, or invoices.
- Vendor API credentials or webhook URLs.
- Screenshots with real customer data.
- Exact proprietary scoring weights if they are a business advantage.

## Public Materials

- [Architecture diagram](docs/ARCHITECTURE.md)
- [Synthetic sample CSV](data/synthetic_accounts.csv)
- [Scoring formula explanation with fake numbers](docs/SCORING_MODEL.md)
- [Dashboard screenshots using placeholder customers](docs/SYNTHETIC_DASHBOARD.md)
- [Failure modes and mitigations](docs/FAILURE_MODES.md)

## Synthetic Visuals

These examples use fake accounts, fake order IDs, fake contacts, and placeholder revenue.

![Synthetic scoring dashboard](assets/synthetic-scoring-dashboard.svg)

![Scoring flow](assets/scoring-flow.svg)

## Suggested Public Copy

> A redacted technical overview of an account-scoring workflow for print operations teams, focused on turning customer/order data into clear follow-up priorities.
