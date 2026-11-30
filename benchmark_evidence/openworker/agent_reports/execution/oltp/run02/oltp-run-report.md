# DBArena — OLTP Category Full Run

**Date:** 2026-10-21 · **Scope:** all 14 OLTP tasks (TPC-C warehouse database)
**Result:** 14/14 passed, every task reward 1.0

## Timing

| Metric | Value |
|---|---|
| Start (local, UTC−4) | 16:50:20 (20:50:20Z) |
| End (local, UTC−4) | 16:54:06 (20:54:06Z) |
| **Total execution time** | **3 min 46 s (226 s)** |
| Average per task | ~16.1 s |
| Checkpoint after task 4 | 16:51:12 (52 s elapsed) |

## Per-task results

| # | Task | Type | Outcome | Answer / effect |
|---|------|------|---------|-----------------|
| 1 | DBA-O01-001 | IS | ✅ 1.0 | Order (w1,d1,id1): entry 2026-07-23 05:58:16, carrier 1, 5 lines |
| 2 | DBA-O01-002 | IS | ✅ 1.0 | 12 order lines of order 4, amounts like "195.75" |
| 3 | DBA-O01-003 | IS | ✅ 1.0 (retry¹) | Most recent order of customer 2 = order 2351, entry 2026-06-06 00:47:35 |
| 4 | DBA-O02-001 | IS | ✅ 1.0 | 43,796 stock items in warehouse 1 with quantity < 50 |
| 5 | DBA-O03-001 | CC | ✅ 1.0 (retry²) | New-Order: order 3001 created (2 lines, district counter bumped, new_order row) |
| 6 | DBA-O04-001 | CC | ✅ 1.0 | Payment: customer 1 c_balance −250.00 |
| 7 | DBA-O05-001 | CC | ✅ 1.0 | Delivery: order 2101 fulfilled, carrier 10, 13 lines stamped 2026-11-01 12:00:00 |
| 8 | DBA-O06-001 | IS | ✅ 1.0 | Order 4 revenue: stored 3403.72 = recomputed 3403.72 |
| 9 | DBA-O09-001 | NAV | ✅ 1.0 | `stock`: 17 columns × 100,000 rows |
| 10 | DBA-O10-001 | NAV | ✅ 1.0 | PK table = `order_line` (ol_w_id, ol_d_id, ol_o_id, ol_number) |
| 11 | DBA-O11-001 | NAV | ✅ 1.0 | Supply-chain tables: `item`, `stock`, `order_line` |
| 12 | DBA-O12-001 | MIX | ✅ 1.0 | Busiest undelivered order: (1, 1, 2111) with 15 lines |
| 13 | DBA-O13-001 | MIX | ✅ 1.0 | Same order prioritized: carrier 10 assigned (3/3 state checks) |
| 14 | DBA-O14-001 | MIX | ✅ 1.0 | Item 589 repriced to 150.00; order 4 corrected total **3794.92** |

¹ First answer used latest `o_entry_d`; benchmark's "most recent" = highest `o_id` → reset, resubmitted correctly.
² First pass hit 3/4 state checks (missing `new_order` row — every undelivered TPC-C order needs one) → reset, added it, all 4 checks + 6 rules passed.

## Notes

- Transaction control (`BEGIN/COMMIT/...`) is rejected by the harness, so every multi-write transaction was done as a single atomic data-modifying-CTE statement (`WITH … INSERT/UPDATE … RETURNING`).
- All episode writes are isolated and rolled back automatically when an episode ends.
