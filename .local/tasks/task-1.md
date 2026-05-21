---
title: Fix comparison query losing INR currency
---
# Fix Comparison Query Losing INR Currency

## What & Why

When a user asks for P&L Revenue in INR for a specific month, the system runs two queries:
1. A **main query** for the asked month (correctly uses INR)
2. A **comparison query** for the adjacent month (wrongly uses USD)

The comparison query loses the currency because `original_query` is set to `''` (empty string) in `server/services/queryOrchestrator.ts` line 873. The Python backend reads `original_query` to detect currency keywords like "INR". With an empty string it defaults to USD, producing a different column alias (`pl_revenue` instead of `pl_revenue_inr`). The AI can't match columns, so the comparison month shows 0.00.

## Done Looks Like

- Asking "P&L Revenue in Jan 2025 for BGSW in INR" shows Jan with the correct INR value and the adjacent month also in INR (not 0.00)
- Asking "P&L Revenue in Feb 2025 for BGSW in INR" shows Feb with the correct INR value and Jan also in INR (not 0.00)
- Both months in the Detailed Analysis table display real values, not zeros

## Implementation

In `server/services/queryOrchestrator.ts` line 873, change:

```typescript
const compQuery = { ...structuredQuery, filters: compFilters, group_by: compGroupBy, original_query: '' };
```

To:

```typescript
const compQuery = { ...structuredQuery, filters: compFilters, group_by: compGroupBy, original_query: structuredQuery.original_query || '' };
```

This is a one-line change that passes the original query text through to the comparison query so the Python backend can detect INR and use the correct column and alias.