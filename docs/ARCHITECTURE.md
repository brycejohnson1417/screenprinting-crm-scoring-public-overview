# Architecture Diagram

```mermaid
flowchart LR
  Import["Synthetic CSV or API adapter"]
  Validate["Schema validation"]
  Normalize["Account normalization"]
  Score["Explainable scoring service"]
  Buckets["Priority buckets"]
  Dashboard["Operator dashboard"]
  Review["Follow-up review"]

  Import --> Validate
  Validate --> Normalize
  Normalize --> Score
  Score --> Buckets
  Buckets --> Dashboard
  Dashboard --> Review
```

## Boundary Notes

- Public data is synthetic.
- Credentials stay server-side in a real implementation.
- The scoring service should explain why an account is prioritized.
- The dashboard should separate data quality warnings from recommended action.

