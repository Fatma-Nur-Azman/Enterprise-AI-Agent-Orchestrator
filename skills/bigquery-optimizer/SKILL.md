# BigQuery Optimizer

Configuration standards for maximizing BigQuery performance and minimizing costs.

## Project Information

- **Project:** `enterprise-data-warehouse`
- **Location:** `europe-west2`
- **Dataset:** `erp_core`

## Cost Analysis Scripts

```bash
# Analyze query costs for the last 7 days
./scripts/analyze-cost.sh

# Analyze for last 30 days
DAYS=30 ./scripts/analyze-cost.sh
```

This script generates a report showing:
- Top query users by cost
- Most expensive queries (> 10 GB scanned)
- Estimated total monthly cost
