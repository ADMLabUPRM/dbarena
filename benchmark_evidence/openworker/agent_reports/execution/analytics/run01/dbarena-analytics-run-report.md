# DBArena — All ANALYTICS Tasks: Run Report

**Date:** 2026-10-22 · **Run window:** 10:10:55 → 10:14:15 (SA Western Standard Time)
**Result: 13/13 tasks correct (reward 1.0 each) · Total execution time: 3 min 20 s (200 s)**

| # | Task | Type | Warehouse | Answer submitted | Reward | Start | ≈Duration |
|---|------|------|-----------|------------------|--------|-------|-----------|
| 1 | DBA-A01-001 | IS | TPC-H | [customer, 8, 1500] — table with most rows + size | 1.0 | 10:10:55 | ~9 s |
| 2 | DBA-A02-001 | IS | TPC-H | Top-10 unshipped BUILDING orders by revenue (shippriority 0) | 1.0 | 10:11:04 | ~6 s |
| 3 | DBA-A03-001 | IS | TPC-H | Avg yearly outstanding balance: **15.49** | 1.0 | 10:11:10 | ~5 s |
| 4 | DBA-A04-001 | IS | TPC-H | Nation-level "MEDIUM GREEN" line-item value: **1193053.23** | 1.0 | 10:11:15 | ~9 s |
| 5 | DBA-A05-001 | IS | TPC-DS | Top-10 category/brand/item netsales+returns (10 rows) | 1.0 | 10:11:24 | ~59 s |
| 6 | DBA-A06-001 | IS | TPC-DS | 1998 net loss vs 1997 per category (11 rows incl. ALL) | 1.0 | 10:12:23 | ~9 s |
| 7 | DBA-A07-001 | IS | TPC-DS | Monthly return-rate % for sept+oct 1998 (2 rows) | 1.0 | 10:12:32 | ~16 s |
| 8 | DBA-A08-001 | IS | TPC-DS | Promo-1 vs other-promo return comparison: [73, 11, 15.07%, 157, 19, 12.10%, +2.97pp, +24.51%] | 1.0 | 10:12:48 | ~33 s* |
| 9 | DBA-A09-001 | CC | TPC-H | Created `ship_revenue_summary` (30 rows, total 24362194.44) | 1.0 | 10:13:21 | ~31 s |
| 10 | DBA-A10-001 | NAV | TPC-H | Geography reference tables: `region`, `nation` | 1.0 | 10:13:52 | ~3 s |
| 11 | DBA-A11-001 | NAV | TPC-H | Largest table: [lineitem, 16 cols, 60175 rows] | 1.0 | 10:13:55 | ~7 s |
| 12 | DBA-A12-001 | CC | TPC-H | Created `high_value_customers` (177 customers > 3M revenue) | 1.0 | 10:14:02 | ~5 s |
| 13 | DBA-A13-001 | MIX | TPC-H | Created `top_customers` + ranking: 349, 814, 1120, 1471, 304 | 1.0 | 10:14:07 | ~8 s |

\* A08 needed one reset: the first submission used relative lift = 24.55 (absolute lift ÷ rounded control rate); the grader expected the exact-then-round value 2.973/12.102 → **24.51**. Corrected on the second attempt.

## Notes
- Backend is **DuckDB** (e.g. `strftime(date, '%Y-%m')` instead of `to_char`).
- Write tasks (A09, A12, A13) required exact column types (`DATE`, `DECIMAL(18,2)`, `BIGINT`); all state checks and rules passed.
- Per-task durations are gaps between consecutive session starts; the total (3:20) is wall-clock from the first session start to the final submission.
