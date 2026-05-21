# Plan: Entity P&L EBIT & EBIT% Business Logic

## Business Requirement
- **EBIT** = Revenue − Total Cost (entity level)
- **EBIT%** = EBIT / Revenue × 100
- Grouping dimension: `region_entity` (BGSW, BGSV, BGSJ, etc.)
- "Revenue" = SUM of rows where `cost_category = 'Revenue Summary'`
- "Total Cost" = SUM of ALL rows where `cost_category = 'Cost Summary'`

---

## Current State (what exists today)

| Item | Detail |
|---|---|
| `_build_ebit_sql` | Exists — uses `cost_category_class` sub-categories to split Direct/Indirect cost. Formula: `(Direct + Indirect) / Revenue × 100`. **Not entity-level.** Wrong formula per new spec. |
| `is_entity_pl_query` + `_build_entity_pl_intent` | Entity P&L fast-path. Returns an **intent** (not SQL) that aggregates only Cost Summary rows by `entity_category`. No Revenue, no EBIT computation. |
| Routing conflict | Any query with "entity p&l" + "ebit" hits `is_entity_pl_query` first → returns wrong intent (cost-only aggregation). |
| Evidence broker | `ebit_percentage` column mapped, `ebit_value` / `total_cost` NOT mapped. |

---

## Change Set — 7 precise changes

---

### CHANGE 1 — New detection function `is_entity_pl_ebit_query`
**File:** `python_backend/services/semantic_sql_service.py`  
**Location:** ~line 1234 (immediately after `is_entity_pl_query` function)

**Add:**
```python
def is_entity_pl_ebit_query(query: str) -> bool:
    """Detect entity P&L EBIT / EBIT% queries.
    
    True when query mentions BOTH an EBIT keyword AND an entity P&L context keyword.
    Must be checked BEFORE is_entity_pl_query in the routing pipeline.
    """
    q = query.lower()
    ebit_triggers = ['ebit', 'ebit%', 'ebit %', 'profit margin', 'operating margin',
                     'profitability']
    entity_pl_triggers = ['entity p&l', 'entity pl', 'entity pnl', 'p&l ebit',
                          'entity ebit', 'p&l profit', 'entity profit',
                          'entity margin', 'by entity']
    has_ebit = any(t in q for t in ebit_triggers)
    has_entity_pl = any(t in q for t in entity_pl_triggers)
    return has_ebit and has_entity_pl
```

**Why before `is_entity_pl_query`:** `is_entity_pl_query` matches on "entity p&l" broadly. If we don't intercept "entity p&l EBIT" first, it routes to the cost-only intent path and EBIT is never computed.

---

### CHANGE 2 — New fast-path in `get_intent` (BEFORE entity P&L check)
**File:** `python_backend/services/semantic_sql_service.py`  
**Location:** ~line 4414 (the `if is_entity_pl_query(query):` block)

**Before** the existing `if is_entity_pl_query(query):` block, add:

```python
# FAST PATH: Entity P&L EBIT — must be checked BEFORE generic entity P&L
# Formula: EBIT = Revenue - Total Cost, EBIT% = EBIT / Revenue × 100
if is_entity_pl_ebit_query(query):
    logger.info("FAST PATH: Entity P&L EBIT detected")
    # Build a minimal intent — filters only; SQL is built by _build_entity_pl_ebit_sql
    # Group by region_entity always; add month/year if requested
    _ebit_currency = detect_currency(query)
    _ebit_filters = []
    
    # Year filter
    year_match = re.search(r'\b(20\d{2})\b', query)
    if year_match:
        _ebit_filters.append({'column': 'year', 'operator': '=', 'value': int(year_match.group(1))})
    
    # Month filter (re-use month_names dict from _build_entity_pl_intent)
    _month_names = {'jan':1,'january':1,'feb':2,'february':2,'mar':3,'march':3,
                    'apr':4,'april':4,'may':5,'jun':6,'june':6,'jul':7,'july':7,
                    'aug':8,'august':8,'sep':9,'september':9,'oct':10,'october':10,
                    'nov':11,'november':11,'dec':12,'december':12}
    for mn, mv in sorted(_month_names.items(), key=lambda x: len(x[0]), reverse=True):
        if mn in query.lower():
            _ebit_filters.append({'column': 'month', 'operator': '=', 'value': mv})
            break

    # Entity filter (BGSW, BGSV, etc.)
    _entity_list = ['bgsw/ne-mx','bgsw/ebs-pl','bgsw','bgsv','bgsj','bgsg',
                    'bhcs','rbna','rbmi','rbks','rbgb']
    for ent in _entity_list:
        if ent in query.lower():
            _ebit_filters.append({'column': 'region_entity', 'operator': '=',
                                  'value': ent.upper()})
            break

    _ebit_group_by = ['region_entity']
    _q_lower = query.lower()
    if any(p in _q_lower for p in ['by month', 'monthly', 'month wise']):
        _ebit_group_by = ['month'] + _ebit_group_by
    if any(p in _q_lower for p in ['by year', 'yearly', 'year wise', 'annual']):
        _ebit_group_by = ['year'] + _ebit_group_by

    _ebit_intent = {
        'query_type': 'aggregation',
        'metrics': [{'name': 'amount_usd' if _ebit_currency == 'usd' else 'amount_inr',
                     'aggregation': 'SUM'}],
        'filters': _ebit_filters,
        'group_by': _ebit_group_by,
        'order_by': {'column': 'ebit_value', 'direction': 'DESC'},
        'limit': 100,
        'currency': _ebit_currency,
        'use_calculation': 'entity_pl_ebit',   # ← routing signal to compile_calculations
    }
    time_scope = detect_time_scope_from_query(query)
    _ebit_intent = self.apply_default_time_filters(_ebit_intent, cube_id, time_scope)
    _ebit_intent['original_query'] = query
    return {
        'success': True,
        'intent': _ebit_intent,
        'raw_query': query,
        'matched_calculation': 'entity_pl_ebit',
        'business_logic': business_logic,
        'time_scope': time_scope,
        'view_type': detected_view_type,
    }
```

---

### CHANGE 3 — New SQL builder `_build_entity_pl_ebit_sql`
**File:** `python_backend/services/semantic_sql_service.py`  
**Location:** Add immediately after `_build_ebit_sql` (~line 6510)

**Formula:**
- `revenue`         = SUM(CASE WHEN cost_category = 'Revenue Summary' THEN amount ELSE 0 END)
- `total_cost`      = SUM(CASE WHEN cost_category = 'Cost Summary'   THEN amount ELSE 0 END)
- `ebit_value`      = revenue − total_cost
- `ebit_percentage` = EBIT / NULLIF(revenue, 0) × 100

```python
def _build_entity_pl_ebit_sql(
        self, where_parts: List[str], params: List,
        select_cols: str, group_by_clause: str,
        rounding: int, amt_col: str = 'amount_usd') -> Dict[str, Any]:
    """Entity-level P&L EBIT / EBIT%.

    Formula per spec:
      EBIT   = Revenue − Total Cost
      EBIT%  = EBIT / Revenue × 100

    Where:
      Revenue    = SUM of cost_category = 'Revenue Summary' rows
      Total Cost = SUM of ALL cost_category = 'Cost Summary' rows

    Groups by region_entity (+ month/year if requested).
    """
    where_clause = " AND ".join(where_parts)
    sql = f"""
        SELECT
            {select_cols},
            ROUND(SUM(CASE
                WHEN cost_category = 'Revenue Summary'
                THEN {amt_col} ELSE 0
            END)::numeric, {rounding}) AS revenue,
            ROUND(SUM(CASE
                WHEN cost_category = 'Cost Summary'
                THEN {amt_col} ELSE 0
            END)::numeric, {rounding}) AS total_cost,
            ROUND((
                SUM(CASE WHEN cost_category = 'Revenue Summary' THEN {amt_col} ELSE 0 END)
                - SUM(CASE WHEN cost_category = 'Cost Summary'   THEN {amt_col} ELSE 0 END)
            )::numeric, {rounding}) AS ebit_value,
            ROUND(
                100.0 * (
                    SUM(CASE WHEN cost_category = 'Revenue Summary' THEN {amt_col} ELSE 0 END)
                    - SUM(CASE WHEN cost_category = 'Cost Summary'   THEN {amt_col} ELSE 0 END)
                )
                / NULLIF(
                    SUM(CASE WHEN cost_category = 'Revenue Summary' THEN {amt_col} ELSE 0 END),
                    0
                ),
                {rounding}
            ) AS ebit_percentage
        FROM cube_fact_data
        WHERE {where_clause}
          AND cost_category IN ('Revenue Summary', 'Cost Summary')
        GROUP BY {group_by_clause}
        ORDER BY ebit_value DESC
    """
    logger.info(
        f"Generated Entity P&L EBIT SQL: EBIT = Revenue - Total Cost, "
        f"EBIT% = EBIT / Revenue × 100, using {amt_col}"
    )
    return {
        'success': True,
        'sql': sql,
        'params': params,
        'calculation_type': 'entity_pl_ebit',
    }
```

---

### CHANGE 4 — Add `entity_pl_ebit` to `METRIC_CATALOG` and routing in `compile_calculations`
**File:** `python_backend/services/semantic_sql_service.py`

**4a — METRIC_CATALOG** (~line 486 area):
```python
"entity_pl_ebit": {
    "builder": "_build_entity_pl_ebit_sql",
    "description": "Entity P&L EBIT and EBIT% (Revenue minus Total Cost)",
    "examples": ["entity p&l ebit", "ebit by entity", "entity profit margin"],
},
```

**4b — `compile_calculations` routing** (after the `elif catalog_key == 'ebit':` block, ~line 6109):
```python
elif catalog_key == 'entity_pl_ebit':
    return self._build_entity_pl_ebit_sql(
        where_parts, params, select_cols, group_by_clause,
        rounding, amt_col)
```

**4c — fallback `use_calculation` check** (in the `calc_name_lower` section, ~line 6144):
```python
elif 'entity_pl_ebit' in calc_name_lower or (
        'entity' in calc_name_lower and 'ebit' in calc_name_lower):
    return self._build_entity_pl_ebit_sql(
        where_parts, params, select_cols, group_by_clause,
        rounding, amt_col)
```

---

### CHANGE 5 — Evidence broker: column labels + calcTypeLabels
**File:** `server/services/evidenceBroker.ts`

**5a — COLUMN_LABELS map** (~line 413, after `ebit_percentage` entry):
```typescript
'ebit_percentage':  { label: 'EBIT %',       type: 'percentage' },   // update label
'ebit_value':       { label: 'EBIT',          type: 'monetary'   },   // ADD new
'total_cost':       { label: 'Total Cost',    type: 'monetary'   },   // ADD new
'revenue':          { label: 'Revenue',       type: 'monetary'   },   // ADD new (if not already)
```

**5b — `calcTypeLabels` map** (~line 748, after `ebit:` entry):
```typescript
entity_pl_ebit: 'Entity P&L EBIT — EBIT = Revenue − Total Cost, EBIT% = EBIT / Revenue × 100',
```

**5c — Chart block `buildChartBlock`** (~line 349):
In the `isPercentageColumn` check / chart rendering section, ensure `ebit_value` is treated as a monetary bar metric (not percentage) so it renders as a bar chart grouped by entity. The existing `ebit_percentage` is already in the percentage exclusion list (line 349: `c === 'ebit_percentage'`). No change needed there — EBIT% will auto-render as percentage line/bar. `ebit_value` will auto-render as monetary bar via the `monetary` label type.

---

### CHANGE 6 — LLM system prompt RULE update
**File:** `server/services/evidenceBroker.ts`  
**Location:** ~line 820 (existing EBIT rule in `generatePromptWithCitations`)

Add after the existing EBIT rule:
```
entity_pl_ebit   = Entity-level EBIT:
  revenue        = SUM of 'Revenue Summary' rows (amount in USD or INR)
  total_cost     = SUM of ALL 'Cost Summary' rows
  ebit_value     = revenue − total_cost (positive = profitable)
  ebit_percentage = ebit_value / revenue × 100 (%)
  — Report EBIT% as the headline metric; show ebit_value as USD context.
  — If ebit_value is negative, entity is running at a loss.
```

---

### CHANGE 7 — (Optional) Bosch seed: add query patterns
**File:** `server/seed/bosch-business-logic.ts`

Add to `cube_query_patterns`:
```typescript
{
  pattern_text: 'entity p&l ebit',
  calculation_name: 'entity_pl_ebit',
  description: 'Entity P&L EBIT and EBIT% by region entity',
  example_query: 'What is the EBIT for entity P&L in 2025?',
},
{
  pattern_text: 'ebit by entity',
  calculation_name: 'entity_pl_ebit',
  description: 'EBIT grouped by entity (region_entity)',
  example_query: 'Show EBIT % by entity for Jan 2025',
},
```

---

## Data Flow (end-to-end trace)

```
User: "Show EBIT and EBIT% for entity P&L Jan 2025"
         ↓
get_intent()
  ├── is_entity_pl_ebit_query()  → TRUE (has 'ebit' + 'entity p&l')
  ├── Builds intent: filters=[year=2025, month=1],
  │                  group_by=['region_entity'],
  │                  use_calculation='entity_pl_ebit'
  └── Returns intent (fast path, no LLM call)
         ↓
compile_calculations()
  ├── Builds WHERE: cube_id=... AND year=2025 AND month=1
  ├── Builds select_cols: 'region_entity'
  ├── catalog_key = 'entity_pl_ebit'
  └── Calls _build_entity_pl_ebit_sql()
         ↓
SQL:
  SELECT region_entity,
         SUM(CASE WHEN cost_category='Revenue Summary' THEN amount_usd ELSE 0 END) AS revenue,
         SUM(CASE WHEN cost_category='Cost Summary'    THEN amount_usd ELSE 0 END) AS total_cost,
         (revenue_sum - cost_sum) AS ebit_value,
         100 * (revenue_sum - cost_sum) / NULLIF(revenue_sum, 0) AS ebit_percentage
  FROM cube_fact_data
  WHERE cube_id=... AND year=2025 AND month=1
    AND cost_category IN ('Revenue Summary','Cost Summary')
  GROUP BY region_entity
  ORDER BY ebit_value DESC
         ↓
Evidence Broker:
  - calcTypeLabel: "Entity P&L EBIT — EBIT = Revenue − Total Cost..."
  - Columns formatted: revenue (mUSD), total_cost (mUSD), ebit_value (mUSD), ebit_percentage (%)
  - Chart: bar chart by region_entity, bars = ebit_value
         ↓
LLM narrative:
  - "BGSW has EBIT of $X.XX mUSD (EBIT% = Y.Y%) for Jan 2025..."
  - Lists all entities sorted by EBIT descending
```

---

## Edge Cases

| Case | Handling |
|---|---|
| Query: "EBIT for BGSW entity P&L" | Entity filter `region_entity = 'BGSW'` added → single row returned |
| Query: "monthly entity EBIT 2025" | `by month` detected → group_by = ['month', 'region_entity'] |
| Revenue = 0 for an entity | `NULLIF(revenue, 0)` → `ebit_percentage` = NULL (shown as N/A) |
| EBIT is negative (loss) | ebit_value will be negative; LLM told to flag as "running at a loss" |
| User asks just "entity P&L EBIT" (no year/month) | `apply_default_time_filters` fills in current year/latest month |
| Query: "entity ebit %" only (no "p&l" keyword) | Only triggers if 'by entity' or 'entity' + 'ebit' both present |

---

## Files Changed Summary

| File | Change |
|---|---|
| `python_backend/services/semantic_sql_service.py` | Add `is_entity_pl_ebit_query()` ← `_build_entity_pl_ebit_sql()` ← routing in `get_intent` + `compile_calculations` + `METRIC_CATALOG` entry |
| `server/services/evidenceBroker.ts` | Add `ebit_value`, `total_cost`, update `ebit_percentage` label, add `entity_pl_ebit` to calcTypeLabels, add LLM rule |
| `server/seed/bosch-business-logic.ts` | Add 2 query patterns (optional but recommended) |

---

## What is NOT changing

- `_build_ebit_sql` (existing) — untouched. Still used for non-entity P&L EBIT queries (e.g., "what is EBIT for MS view").
- `_build_entity_pl_intent` — untouched. Still handles entity P&L cost category drill-downs.
- `is_entity_pl_query` — untouched. Our new check runs before it.
- All capacity builders — untouched.
