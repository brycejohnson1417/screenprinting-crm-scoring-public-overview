# Scoring Model With Fake Numbers

This model is intentionally simplified for public explanation. It uses fake accounts and fake revenue values.

## Example Formula

```text
score =
  recency_score * 0.30 +
  frequency_score * 0.25 +
  value_score * 0.25 +
  responsiveness_score * 0.10 +
  data_quality_score * 0.10
```

## Synthetic Example

| Account | Recency | Frequency | Value | Responsiveness | Data Quality | Final Score | Bucket |
|---|---:|---:|---:|---:|---:|---:|---|
| Campus Club Supply | 92 | 86 | 78 | 70 | 95 | 84 | High priority |
| North Ridge Athletics | 61 | 74 | 82 | 58 | 88 | 72 | Watchlist |
| Harbor Alumni Group | 34 | 40 | 55 | 80 | 91 | 53 | Reactivation |

## Explainability

Each account should show the reason it landed in a bucket. Example:

> Campus Club Supply is high priority because recent orders, repeat activity, and clean account data suggest a strong follow-up opportunity.

## What Not To Expose Publicly

- Exact private scoring weights if they represent a business advantage.
- Real account value.
- Real contacts or order histories.
- Vendor API response shapes that reveal private operational details.

