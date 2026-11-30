# TarzanAI evidence for DBArena

This directory documents three selected TarzanAI runs for each benchmark family: OLTP, OLAP, Analytics, and RAG. It contains copied agent histories and retry reports, organized by source type. [metrics.json](metrics.json) records the selected values, source locations, per-task retry counts, and family averages. Documentation prepared on November 27, 2026.

## Directory layout

```text
tarzanai/
├── README.md
├── metrics.json
└── agent_reports/
    ├── histories/
    │   ├── oltp/run01.txt, run02.txt, run03.txt
    │   ├── olap/run01.txt, run02.txt, run03.txt
    │   ├── analytics/run01.txt, run02.txt, run03.txt
    │   └── rag/run01.txt, run02.txt, run03.txt
    └── retries/
        ├── oltp/run01.txt, run02.txt, run03.txt
        ├── olap/run01.txt, run02.txt, run03.txt
        ├── analytics/run01.txt, run02.txt, run03.txt
        └── rag/run01.txt, run02.txt, run03.txt
```

Paths in this README and evidence references in the JSON are relative to this directory. Histories and retry reports each provide one file per family and run, named consistently `run01.txt`, `run02.txt`, and `run03.txt`. Each file preserves the corresponding source section without rewriting its text.

In metrics.json, `source_path_base` is `.`: evidence paths are resolved relative to the directory containing that metrics file, not the process working directory or repository root. The agent folder can be moved or renamed together with its contents without changing these references.

## Quick navigation

- [Agent histories and copied interface footers](agent_reports/histories/)
- [Historical retry reports](agent_reports/retries/)
- [Consolidated metrics and evidence references](metrics.json)

## File contents and origin

| File or directory | Contents and origin | Use |
|---|---|---|
| `agent_reports/histories/<family>/runXX.txt` | Exact per-run segments of text copied from TarzanAI conversations. Include progress narration, task results, explanations, and a copied interface footer for each run. | Source of displayed run time/token totals and context for task execution. These are retained narratives rather than complete machine-readable tool logs. |
| `agent_reports/retries/<family>/runXX.txt` | Agent-written per-task retry reports supplied from the corresponding conversations. Some reports describe reconstruction from session artifacts, but those underlying artifacts are not included here. | Source of retry tables, reconciled using the episode definition below and documented historical corrections. |
| metrics.json | Derived audit artifact with run values, footer text and line numbers, history/report section boundaries, task row references, normalized retry counts, averages, and source hashes. | Trace each selected value to the retained evidence. |
| `README.md` | Documentation prepared during the evidence audit. | Explain measurement rules, normalization, and evidence limitations. |

This evidence set contains 24 per-run text files, segmented from eight combined source texts. It contains no structured JSONL session logs, standalone token usage exports, separate automatic review logs, or complete raw tool-result payloads. Therefore no `session_logs/` or `token_usage/` folder is created. The JSON records the values already present in the supplied histories rather than inventing additional source exports.

The selection has 12 family runs and 135 task executions: 14 tasks per OLTP run, 6 per OLAP run, 13 per Analytics run, and 12 per RAG run.

## How the metrics were obtained

### Time and token totals

Each selected history section contains one copied interface footer in this format:

```text
2,514,993 tokens · 1m 22s
```

The token total is read directly from that footer, removing grouping commas. Time is converted to seconds as `60 × minutes + seconds`. For this example, the selected values are 2,514,993 tokens and 82 seconds. `interface_footer_source` in the JSON records the path, physical line number, and exact text. Line numbers start at 1 and include blank lines.

These are values displayed in the interface and retained in the supplied text. They are not reconstructed from individual model requests, token-count events, or raw start/end clock readings. No input/output, cached-input, reasoning, billing, or execution/reviewer breakdown is available. The footer duration is used consistently for these twelve TarzanAI runs; individual “Thought for” labels and agent-written attempt estimates are not substituted for it.

The copied interface footers provide the recorded run-level time and token totals.

### Episode retries

For each task within a run, a retry is an additional episode beyond its initial episode. A failed submission followed by a reset is one retry, not two. A correction to SQL inside the same episode does not count as an episode retry. Investigation resets count if they open additional episodes.

Per-task tables were read from the corresponding retry-report sections and normalized to that definition. Most table values can be used directly; OLTP RUN01 uses its reset column instead of the double-counted total column, and Analytics RUN03's internal SQL retry is normalized to zero episode retries. The JSON retains the selected table column, task row lines, pre-normalization table values, final per-task counts, and explanatory notes.

Reported final outcomes indicate all selected tasks eventually reached reward 1.0.

### Aggregation

Family averages are arithmetic means of the three selected runs, before presentation rounding. To construct cumulative retry buckets, first sum retries across the three runs for each task identifier, then count distinct tasks in `0`, `1–3`, or `4+`. These buckets count tasks rather than individual task executions.

## Selected values

| Family | Run | Time (s) | Tokens | Episode retries |
|---|---|---:|---:|---:|
| OLTP | RUN01 | 82 | 2,514,993 | 3 |
| OLTP | RUN02 | 87 | 2,649,855 | 3 |
| OLTP | RUN03 | 86 | 2,599,430 | 3 |
| OLAP | RUN01 | 108 | 2,320,081 | 1 |
| OLAP | RUN02 | 99 | 2,230,499 | 2 |
| OLAP | RUN03 | 124 | 2,573,833 | 3 |
| Analytics | RUN01 | 95 | 2,354,013 | 1 |
| Analytics | RUN02 | 96 | 2,253,985 | 1 |
| Analytics | RUN03 | 90 | 2,292,234 | 0 |
| RAG | RUN01 | 797 | 8,433,428 | 38 |
| RAG | RUN02 | 166 | 2,762,373 | 6 |
| RAG | RUN03 | 330 | 5,417,232 | 17 |

| Family | Mean time (s) | Mean tokens | Mean retries | Total retries |
|---|---:|---:|---:|---:|
| OLTP | 85.000 | 2,588,092.667 | 3.000 | 9 |
| OLAP | 110.333 | 2,374,804.333 | 2.000 | 6 |
| Analytics | 93.667 | 2,300,077.333 | 0.667 | 2 |
| RAG | 431.000 | 5,537,677.667 | 20.333 | 61 |

The selected accounting totals 78 retries across 135 task executions, corresponding to 213 episodes under the normalized episode definition. The per-run values and family averages match the current comparison figures.

## Evidence notes and historical corrections

### OLTP RUN01: do not double-count rejection and reset

The historical report's total column adds one rejected submission and one reset as two retries for each affected task. Each rejection/reset pair corresponds to a single additional episode. The selected count is three retries, not six: one each for O01-002, O01-003, and O03-001. The same three tasks each have one retry in RUN02 and RUN03.

### OLAP RUN03: nine submissions and three retries

The task table gives W01 three submissions and two retries, W05 two submissions and one retry, and the other four tasks one submission each. It sums to nine submissions, three failures, and three retries. The historical sentence saying eight submissions and two failures is an arithmetic error. The selected retry count remains three.

### RAG RUN01: corrected episode table

The selected report gives 50 episodes and 38 retries. The main corrected task counts are R03-002 with 13 episodes/12 retries, R03-007 with six episodes/five retries, and R03-008 with 18 episodes/17 retries. Earlier narrative references to fewer attempts are superseded by this corrected report. The retained history footer is 8,433,428 tokens and 13m 17s (797 seconds).

### RAG RUN02: current run association

The selected RUN02 history has the footer 2,762,373 tokens and 2m 46s (166 seconds). Its report gives six retries: R03-002=2, R03-003=1, R03-007=2, and R03-008=1. Earlier run associations and resource totals from superseded audit snapshots are not used.

### RAG RUN03: 29 submissions, not 27

The task table sums to 29 submissions: 17 failed and 12 successful. The report's written total of 27 is a summation error previously confirmed with the agent. The selected retry count remains 17. This run's footer is 5,417,232 tokens and 5m 30s (330 seconds).

### Analytics: internal query corrections

The episode retry totals are 1, 1, and 0. A05 needs one new episode in RUN01 and RUN02. RUN03's A06 binder error was corrected within the same episode, and its report says all final submissions were accepted at the first submission. Its stated one SQL retry is therefore excluded from the episode metric.

The RUN01 retry report denies SQL errors during execution, but its history describes an A06 binder error. This narrative disagreement does not change episode retry counts. OLAP RUN01 similarly disagrees on the location of an internal SQL correction (W05 in the retry report, W02 in the history); its exact location cannot be independently verified without raw steps and does not change its one episode retry.

## Reviewing and maintaining the evidence

Find the family and run in metrics.json. `history_source` and `retry_report_source` identify the relevant run sections; `interface_footer_source` identifies the time/token evidence. Task row lines identify retry-table evidence. `reported_table_counts_before_normalization` and `retries_by_task` show the distinction between reported values and the normalized episode metric.

### Per-run files and source preservation

The eight combined texts were segmented at their existing RUN01, RUN02, and RUN03 headings into 24 per-run files: 12 histories and 12 retry reports. Before removing the combined texts from this package, the three segments of every source were verified to reproduce it byte for byte when concatenated in run order. Headings, blank lines, and line endings are unchanged. No passage was rewritten or reassigned to another run.

`source_files` records a SHA-256 hash for every retained per-run file. `source_segment` preserves each combined document's name, hash, and original line range as provenance metadata, not a local file reference. The package contains only the split files; there is no `originals/` folder.

All history, footer, and retry-table references in metrics.json now use per-run paths and local physical line numbers. Metric values are unchanged. The histories and reports remain in their original languages; the README and JSON explanations are in English. Historical errors are explained here rather than edited inside the source text.

Hashes fix the state reviewed during this audit; they do not independently prove provenance or verify older claims of backend reconstruction. Future layout or selection changes should update the relative paths and metric references together, retain source contents, and distinguish documentary consistency from independent measurement verification.
