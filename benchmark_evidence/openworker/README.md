# OpenWorker evidence for DBArena

This directory contains the selected OpenWorker evidence for three runs of each benchmark family: OLTP, OLAP, Analytics, and RAG. This README explains the file layout, origins, measurement rules, selected values, and historical discrepancies. [metrics.json](metrics.json) contains the values and their source references. Documentation prepared on November 27, 2026.

## Directory layout

```text
openworker/
├── README.md
├── metrics.json
├── agent_reports/
│   ├── histories/
│   │   ├── oltp/run01.txt, run02.txt, run03.txt
│   │   ├── olap/run01.txt, run02.txt, run03.txt
│   │   ├── analytics/run01.txt, run02.txt, run03.txt
│   │   └── rag/run01.txt, run02.txt, run03.txt
│   ├── retries/
│   │   ├── oltp/run01.txt, run02.txt, run03.txt
│   │   ├── olap/run01.txt, run02.txt, run03.txt
│   │   ├── analytics/run01.txt, run02.txt, run03.txt
│   │   └── rag/run01.txt, run02.txt, run03.txt
│   └── execution/                  # Seven supporting execution reports
│       └── <family>/runXX/*.md
└── token_usage/
    ├── oltp/run01.json, run02.json, run03.json
    ├── olap/run01.json, run02.json, run03.json
    ├── analytics/run01.json, run02.json, run03.json
    └── rag/run01.json, run02.json, run03.json
```

All paths in this README and source references in metrics.json are relative to this evidence directory. The main history and retry folders provide one file per run, named consistently `run01.txt`, `run02.txt`, and `run03.txt`. Usage exports now have a `.json` extension matching their existing format; their contents are unchanged. The `agent_reports/execution/` directory contains byte-identical copies of supporting reports previously stored outside this evidence directory; their origins are recorded in the JSON.


In metrics.json, `source_path_base` is `.`: evidence paths are resolved relative to the directory containing that metrics file, not the process working directory or repository root. The agent folder can be moved or renamed together with its contents without changing these references.

## Quick navigation

- [Session histories extracted from the agent](agent_reports/histories/)
- [Historical retry reports by run](agent_reports/retries/)
- [Execution reports and timing support](agent_reports/execution/)
- [Selected token usage exports](token_usage/)
- [Consolidated metric values and source references](metrics.json)

## File contents and origin

| File | Contents and origin | How it is used |
|---|---|---|
| `token_usage/<family>/runXX.json` | Usage exports supplied with the runs. Originally supplied as `.txt` files, these exports contain JSON with model, request count, input/output/total tokens, and UTC window boundaries. All selected exports identify `glm-5.3-flash`. | Source of run token totals and usage-window metadata. These files are not execution trajectories. |
| `agent_reports/histories/<family>/runXX.txt` | Exact per-run segments of the retained OpenWorker session histories. Include narrative, displayed tool calls, references to reports, and compaction markers. | Trace the selected run directly. These remain partial displayed histories, not complete structured backend logs. |
| `agent_reports/retries/<family>/runXX.txt` | Exact per-run segments of historical retry reports supplied from the conversations. They use a mixture of failed submissions, episode resets, and query corrections. | Support reconciliation using the episode definition below. Original wording and arithmetic errors are retained. |
| `agent_reports/execution/<family>/runXX/*.md` | Reports written by the agent in the corresponding OpenWorker sessions, copied from the original session working directories. | Supply execution windows and supplementary task summaries. They remain historical reports and may contain the discrepancies noted below. |
| metrics.json | Consolidated audit artifact with run values, usage exports, source paths and hashes, timing excerpts, history/report line ranges, retry counts per task, averages, and qualifications. | Navigate from a value to its evidence. It is derived documentation rather than an original run record. |
| `README.md` | Audit documentation. | Explain the evidence and metric conventions without requiring an extraction script. |

There are 12 selected family runs: three each for OLTP (14 tasks per run), OLAP (6), Analytics (13), and RAG (12), totaling 135 task executions. Run labels refer to the current selected set, not necessarily the original chronological attempt numbers. Selected OLTP RUN01 is a replacement run whose usage export is dated October 24, 2026.

## How the metrics were obtained

### Token usage

The selected token value is `total_tokens` in each `token_usage/<family>/runXX.json` usage export. Every export was checked for:

```text
input_tokens + output_tokens = total_tokens
```

The export is already a run-window aggregate; values are not summed across repeated cumulative snapshots. metrics.json retains the complete export, including the model, completed requests, UTC `start` and `end`, the `[start, end)` interval convention, and non-billable request counts. All selected exports report zero aborted, failed, and incomplete requests in that section. Those request counters do not measure DBArena task failures or episode retries.

The exports do not include a cached-input or reasoning-token breakdown, and they do not separately identify an execution/reviewer split. No such breakdown is inferred. They support run-window usage totals rather than measured consumption per individual task or monetary cost.

### Execution time versus usage window

The selected execution time comes from the clock interval documented in the agent's run report or retained history. When start and end readings are available, their difference is checked against the selected value. OLTP RUN03 instead uses the explicit final end-to-end duration of 3 minutes 41 seconds (221 seconds); the raw numeric clock outputs are not retained.

The interval from a usage export's `start` to `end` is stored separately as `usage_window_seconds`. It is broader than the selected execution interval in all twelve runs and is not used as the plotted execution time. For example, OLTP RUN01 has a 497-second usage window and a reported 198-second execution interval. The supplied evidence does not isolate the tokens attributable only to the narrower execution interval.

Execution times are obtained from the reported run windows. Where start and end timestamps are available, their difference is checked against the reported duration.

For OLAP RUN01, the precise report clocks are 17:05:50.832 to 17:30:54.472, a difference of 1,503.640 seconds. The selected figure value preserves the report's rounded 1,503.6 seconds.

### Episode retries

For each task within a selected run:

```text
retries = additional episodes beyond the first episode
episodes = initial episode + resets or other additional episode starts
```

A reset used for investigation counts even without a preceding rejected submission. A SQL error corrected within the same episode, a preventive query revision, or a call against an already closed episode does not automatically create a retry. Intentional failed diagnostic submissions that consume episodes still count.

The reconciliation combines displayed task/session calls with retry reports and final summaries. Source line ranges, visible reset-call lines, and compaction markers are retained in metrics.json. Some sections are compacted and raw tool-result payloads are generally absent, so the evidence does not permit an independent event-by-event recount of every episode. Missing displayed calls are not treated as proof that no episode occurred.

Final acceptance of all selected tasks is supported by the retained histories and reports. It is not presented as a fresh independent check against complete raw verdict payloads.

### Aggregation

Family averages are arithmetic means over the three selected runs. Values are aggregated before display rounding. For task retry distributions, first sum retries across the three runs for each task identifier, then assign each distinct task to `0`, `1–3`, or `4+` cumulative retries. The resulting buckets count distinct tasks, not task executions.

## Selected values

| Family | Run | Execution time (s) | Tokens | Episode retries | Usage window (s) |
|---|---|---:|---:|---:|---:|
| OLTP | RUN01 | 198 | 4,746,906 | 3 | 497 |
| OLTP | RUN02 | 226 | 3,168,901 | 2 | 320 |
| OLTP | RUN03 | 221 | 5,685,004 | 2 | 343 |
| OLAP | RUN01 | 1,503.6 | 5,230,590 | 8 | 1759 |
| OLAP | RUN02 | 1,148 | 5,421,393 | 7 | 1738 |
| OLAP | RUN03 | 917 | 4,609,240 | 5 | 1255 |
| Analytics | RUN01 | 200 | 2,978,749 | 1 | 297 |
| Analytics | RUN02 | 125 | 2,774,771 | 0 | 383 |
| Analytics | RUN03 | 201 | 2,972,339 | 1 | 294 |
| RAG | RUN01 | 803 | 5,920,938 | 13 | 895 |
| RAG | RUN02 | 104 | 2,219,450 | 0 | 239 |
| RAG | RUN03 | 344 | 4,720,184 | 4 | 422 |

| Family | Mean execution time (s) | Mean tokens | Mean retries | Total retries |
|---|---:|---:|---:|---:|
| OLTP | 215.000 | 4,533,603.667 | 2.333 | 7 |
| OLAP | 1,189.533 | 5,087,074.333 | 6.667 | 20 |
| Analytics | 175.333 | 2,908,619.667 | 0.667 | 2 |
| RAG | 417.000 | 4,286,857.333 | 5.667 | 17 |

The selected accounting totals 46 retries and 181 episodes for 135 task executions. These are reconciled episode counts with the limitations described above.

## Evidence notes and historical corrections

### RAG RUN01: 11 rejected submissions versus 13 retries

The historical retry report counts 11 rejected submissions and 23 submissions in total. The episode metric also includes two investigation episodes without a final submission: 13 retries and 25 episodes. `DBA-R03-002` therefore has 10 episode retries, rather than the eight failed-submission retries in the report. The other nonzero counts are one each for `DBA-R03-003`, `DBA-R03-004`, and `DBA-R03-008`. The retained trajectory displays 12 resets; the missing displayed R03-004 reset is supported by the report across a compacted section. 

### RAG RUN03: four retries, three rejected submissions

`DBA-R03-003` has one retry. `DBA-R03-006` has three, including an investigation reset without a submission. This gives four retries, 16 episodes, and 15 submissions, including three rejected submissions. Earlier references to 15 episodes or three retries use an incomplete count.

### RAG RUN02: 12 episodes

The closure says “13 episodes total”; the retained task sequence and corrected report support 12 task starts, 12 submissions, zero resets, and 12 episodes. The reported execution window remains 17:23:20 to 17:25:04 (104 seconds).

### Analytics: two episode retries across the three runs

RUN01 has one episode retry, for A08. RUN02 has zero: its two reported “retries” are the A02 SQL dialect correction and the A05 ordering revision within existing episodes. RUN03 has one episode retry, for A05. SQL corrections and attempts against an already closed session are excluded. References to multiple query steps do not by themselves indicate multiple episodes.

### OLAP: diagnostic submissions and compacted calls

The selected retry totals are 8, 7, and 5. RUN02 includes three intentional failed W04 diagnostic submissions; they consumed episodes and remain in the retry count. RUN03 has five W04 submissions (four retries), despite a closure saying “after 4 graded attempts”. Its W06 retry is described in the retry report, while that reset call is absent from the retained compacted segment. The report supports five episode retries in total; the four displayed reset calls alone are incomplete.

### OLTP: replacement selection and RUN03 timing

Selected RUN01 is the replacement run: 198 seconds, 4,746,906 tokens, and three retries (O01-002, O01-003, O03-001). RUN02 and RUN03 each have two retries (O01-003 and O03-001). The retry report's RUN03 section contains continuation material from RUN02; the RUN03 task mapping is supported by its own trajectory.

OLTP RUN03 reports approximately 202 seconds of task time and 221 seconds end to end, including inter-task overhead. The selected value is 221 seconds. Its summary explicitly supports that duration; complete raw clock values are not retained. A displayed RUN02 start call for `DBA-O04-002` lacks a raw result; it is not automatically treated as an effective extra episode or an additional benchmark task.

## Reviewing and maintaining the evidence

To check a value, find its family and run in metrics.json. `usage_source` points to the original usage export. `timing_source` gives the report or history path, excerpts, and line numbers. `trajectory_source` and `retry_report_source` identify the relevant run sections. `source_files` records SHA-256 hashes, and `copied_from` records the origins of the additional reports. Line numbers are physical, one-based, and include blank lines.

Evidence is organized by source type: extracted histories, retry reports, execution reports, and token usage exports. Supporting execution reports and usage exports are grouped by family and run. References in the JSON use local physical line numbers in the per-run files. Historical combined-source names, hashes, and line ranges are retained as provenance metadata; the combined files are backed up separately by the author. The README and JSON consolidate the explanation and values without requiring an extraction script or separate notes file. Historical reports retain their original language and errors; the new documentation is in English.

### Per-run files and preservation

The histories and retry reports are now available as 24 per-run files, split at the existing RUN01, RUN02, and RUN03 headings. No passage was rewritten or reassigned to a different run. Before removing the combined texts, the three segments of each source were verified to reproduce that source byte for byte when concatenated in run order, including line endings and blank lines. Any leading preamble is retained in the first segment.

The combined texts were removed from this package at the author's request; the author retains a separate backup. This package contains 43 evidence files: 24 per-run texts, 12 token usage exports, and seven execution reports. Their hashes are recorded in `source_files`. For split texts, `source_segment` preserves the combined document name, hash, and original line range as provenance metadata rather than a local file reference. `previous_path` preserves earlier locations where applicable.

All current history, retry, timing-excerpt, visible reset, and compaction references in the JSON use the appropriate per-run file and local line number. Metric values are unchanged. Paths mentioned inside historical text are preserved and may describe earlier locations.

Splitting does not resolve ambiguities in the historical report headings. In particular, the OLTP retry report's RUN03 section contains continuation material referring to RUN02. The corresponding per-run file preserves that section exactly, and the RUN03 retry accounting continues to rely on its trajectory as explained above. The author's separate backup retains the cross-run context.

Future changes should update relative paths and line references together, preserve source content, and document any change in run selection.
