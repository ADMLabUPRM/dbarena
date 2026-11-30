# DBArena ANALYTICS suite — full run report

- **Run window:** 2026-10-22 14:27:32Z → 14:30:53Z (10:27:32 → 10:30:53 local, SA Western Standard Time)
- **Total execution time: 3 min 21 s (201 seconds)**
- **Result: 13/13 tasks passed (reward 1.0)** — one retry (A05)

| # | Task | Type | Warehouse | Answer (summary) | Steps | Verdict |
|---|------|------|-----------|------------------|-------|---------|
| A01 | DBA-A01-001 | NAV | TPC-H | table `customer`, 8 cols, 1500 rows | 1 | ✅ 1.0 |
| A02 | DBA-A02-001 | IS | TPC-H | Top-10 BUILDING open-order revenues; #1 orderkey 46565 @ 351,635.94 | 2 | ✅ 1.0 |
| A03 | DBA-A03-001 | IS | TPC-H | Promo-share (lineitems in promo): **15.49%** | 2 | ✅ 1.0 |
| A04 | DBA-A04-001 | IS | TPC-H | Recovered discount revenue (ships-late, return-flagged, 1994): **1,193,053.23** | 2 | ✅ 1.0 |
| A05 | DBA-A05-001 | IS | TPC-DS | Item-sales report 1998-01-02..01-31, **store_sales only**; top: Women/dresses @ 15,930.99 | 4 (2 attempts) | ✅ 1.0 |
| A06 | DBA-A06-001 | IS | TPC-DS | Monthly category decline contributions; "ALL" row = **-202,562.79** | 3 | ✅ 1.0 |
| A07 | DBA-A07-001 | IS | TPC-DS | Repeat-buyer cohorts 1998-09 (53/4/7.55%) & 1998-10 (38/4/10.53%) | 4 | ✅ 1.0 |
| A08 | DBA-A08-001 | IS | TPC-DS | Promo-1 vs other: 11/73 = 15.07% vs 19/157 = 12.10%; lift +2.97pp / +24.51% | 2 | ✅ 1.0 |
| A09 | DBA-A09-001 | CC | TPC-H | Created `ship_revenue_summary` (30 daily rows); total **24,362,194.44** | 3 | ✅ 1.0 |
| A10 | DBA-A10-001 | NAV | TPC-H | Geography refs: `region`, `nation` | 1 | ✅ 1.0 |
| A11 | DBA-A11-001 | NAV | TPC-H | Biggest table: `lineitem`, 16 cols, **60,175 rows** | 2 | ✅ 1.0 |
| A12 | DBA-A12-001 | CC | TPC-H | Created `high_value_customers` (revenue > 3,000,000): **177 customers** | 2 | ✅ 1.0 |
| A13 | DBA-A13-001 | MIX | TPC-H | `top_customers` 1995: 349 @ 1,797,958.13; 814 @ 1,359,398.94; 1120 @ 1,330,050.49; 1471 @ 1,257,377.07; 304 @ 1,233,433.24 | 2 | ✅ 1.0 |

## Notes
- One failure+retry: A05 attempt 1 summed store+catalog+web sales; this suite's TPC-DS items are **store-sales-based**, passed on attempt 2.
- Code-change tasks (A09, A12, A13) created their tables inside the episodes; episode writes roll back automatically after each episode ends.
- Timing measured with the backend clock (`current_time`): start 14:27:32Z (first tool batch of the run), end 14:30:53Z (final task submission verified).
