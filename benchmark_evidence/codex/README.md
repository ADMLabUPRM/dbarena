# Codex evidence for DBArena

This directory documents the three selected Codex runs for each benchmark family: OLTP, OLAP, Analytics, and RAG. It explains the evidence files, metric extraction, aggregation, and historical discrepancies.

Evidence is organized by source type and log role. Structured execution and automatic review logs are separated from agent-written retry reports and saved result artifacts. Source contents are preserved.

## Directory layout

```text
codex/
├── README.md
├── metrics.json
├── session_logs/
│   ├── execution/
│   │   ├── oltp/run01/, run02/, run03/
│   │   ├── olap/run01/, run02/, run03/
│   │   ├── analytics/run01/, run02/, run03/
│   │   └── rag/run01/, run02/, run03/
│   └── review/
│       ├── oltp/run01/, run02/, run03/
│       ├── olap/run01/, run02/, run03/
│       ├── analytics/run01/, run02/, run03/
│       └── rag/run01/, run02/, run03/
└── agent_reports/
    ├── retries/
    │   ├── oltp_retries.txt
    │   ├── olap_retries.txt
    │   ├── analytics_retries.txt
    │   └── rag_retries.txt
    └── results/
        └── oltp/run01/, run02/, run03/
```

All paths in this README and source references in [metrics.json](metrics.json) are relative to this evidence directory.

In metrics.json, `source_path_base` is `.`: evidence paths are resolved relative to the directory containing that metrics file, not the process working directory or repository root. The agent folder can be moved or renamed together with its contents without changing these references.

## Quick navigation

- [Benchmark execution logs](session_logs/execution/)
- [Automatic review logs](session_logs/review/)
- [Historical retry reports](agent_reports/retries/)
- [Agent-saved result artifacts](agent_reports/results/)
- [Consolidated metrics and source references](metrics.json)

## File contents and origin

| File or directory | Contents and origin | Purpose |
|---|---|---|
| `session_logs/execution/<family>/runXX/rollout-*.jsonl` | Structured Codex benchmark execution records containing session metadata, messages, tool activity, DBArena actions and verdicts, usage snapshots, and turn completion events. | Primary evidence for task outcomes, retries, execution time, and executor token usage. |
| `session_logs/review/<family>/runXX/rollout-*.jsonl` | Separate automatic review session records from the corresponding Codex runs. | Source of the review token usage included in run totals. Review duration is not added to the selected execution time. |
| `agent_reports/retries/*_retries.txt` | Retained text reports of retries for each family, reflecting the agent's historical explanations and terminology. | Context for failures and corrections; structured episode events take precedence when counts disagree. |
| `agent_reports/results/oltp/runXX/*.json` | Result artifacts saved by the agent during OLTP runs: `oltp-results.json` or `oltp-results-2026-10-21.json`. | Auxiliary task-result summaries; structured logs take precedence for metric extraction. |
| metrics.json | Derived audit artifact containing run metrics, role-specific source paths, hashes, counter line numbers, token breakdowns, per-task retries, verdict references, family averages, and a complete source inventory. | Trace selected values back to their evidence. |
| `README.md` | Documentation prepared during the evidence audit. | Explain organization, measurement rules, aggregation, and evidence notes. |

The selection contains 12 family runs and 24 JSONL files. There are 14 tasks per OLTP run, 6 per OLAP run, 13 per Analytics run, and 12 per RAG run: 135 task executions in total.

## How the metrics were obtained

The criterion version is `2026-11-26-codex-turn-duration`. Source references use physical line numbers starting at 1, including blank lines. SHA-256 hashes identify the exact bytes reviewed; they detect subsequent changes but do not independently establish provenance.

### Elapsed time

For each run, the execution record contains an `event_msg` with payload type `task_complete`. The selected `payload.duration_ms` value was divided by 1,000 to obtain seconds. `task_complete_line` in the JSON identifies that event.

This measures the benchmark execution turn, including preparation, reasoning, tool calls, waiting, retries, validation, and the final response within that turn. Later questions and the separate review turn are excluded. It is elapsed turn duration, not SQL-only time or a sum of task durations. Concurrent work remains part of one elapsed interval.


### Token usage

Unlike OpenWorker, this evidence set has no standalone token usage exports. Usage counters remain inside the execution and review JSONL logs; metrics.json records the selected snapshots and their source lines. There is therefore no separate `token_usage/` directory.

One cumulative snapshot was selected from each of the execution and automatic review records. The event has type `event_msg`, payload type `token_count`, and the counter is `payload.info.total_token_usage.total_tokens`.

```text
run tokens = execution total_tokens + review total_tokens
```

`source_files.<role>.token_count_line` identifies each snapshot, and `token_usage_by_role` preserves its counters. Successive cumulative snapshots were not added together. The last snapshot was not used automatically when a record continued with a later question.

For example, OLTP RUN02 uses 503,861 execution tokens at line 131 and 1,477,987 review tokens at line 601, totaling 1,981,848. Including the later question would add 54,707 tokens and produce 2,036,555, outside the selected run.

For every selected snapshot, input tokens plus output tokens equal total tokens. Cached input and reasoning output are breakdowns and are not added again. These are run-level counters; they do not provide measured token usage for individual tasks or monetary cost.

Token totals include execution and automatic review, while elapsed time covers the execution turn.

### Retries and final outcomes

Retries were reconstructed from actual completed DBArena calls: `event_msg` events with payload type `item_completed`, item type `McpToolCall`, and server `dbarena`. Session identifiers were mapped to task identifiers. 

For each task within one run:

```text
episodes = successful start_session calls + successful reset_session calls
retries = episodes - 1
```

The initial episode is not a retry. A reset opening another episode counts even when used for investigation or preventive revision without a preceding rejected submission. A SQL correction, another query, or a revision within the same episode does not count. Retries and failed submissions therefore are separate counters.

Final outcomes were checked against structured verdicts from `step_session` calls executing `submit_final_answer`. The final `matched` verdict for every selected task was accepted. `submissions` preserves task identifiers, verdicts, and source lines; `retries_by_task` records episode retry counts. An episode is not assumed to contain a final submission.

### Aggregation

Time, token, and retry averages are arithmetic means of the three selected runs per family, computed before presentation rounding.

For the task retry distribution, retries are first summed across the three runs for each task identifier. Each distinct task is then assigned to `0`, `1–3`, or `4+` cumulative retries. This counts distinct tasks rather than task executions.

## Selected values

| Family | Run | Time (s) | Tokens | Retries |
|---|---|---:|---:|---:|
| OLTP | RUN01 | 239.474 | 2,225,305 | 1 |
| OLTP | RUN02 | 196.312 | 1,981,848 | 1 |
| OLTP | RUN03 | 217.837 | 1,866,086 | 2 |
| OLAP | RUN01 | 215.948 | 1,635,461 | 1 |
| OLAP | RUN02 | 247.821 | 1,983,389 | 2 |
| OLAP | RUN03 | 275.419 | 1,931,021 | 2 |
| Analytics | RUN01 | 175.811 | 1,665,967 | 0 |
| Analytics | RUN02 | 172.406 | 1,779,264 | 0 |
| Analytics | RUN03 | 205.765 | 2,040,111 | 0 |
| RAG | RUN01 | 401.882 | 4,871,032 | 10 |
| RAG | RUN02 | 269.937 | 3,073,452 | 7 |
| RAG | RUN03 | 283.604 | 3,483,221 | 5 |

| Family | Mean time (s) | Mean tokens | Mean retries |
|---|---:|---:|---:|
| OLTP | 217.874 | 2,024,413.000 | 1.333 |
| OLAP | 246.396 | 1,849,957.000 | 1.667 |
| Analytics | 184.661 | 1,828,447.333 | 0.000 |
| RAG | 318.474 | 3,809,235.000 | 7.333 |

The selection contains 135 task executions and 31 retries, corresponding to 166 episodes. Each task execution has a final accepted verdict. The provenance qualification for OLTP RUN03 is recorded in `measurement_scope.provenance_note` in metrics.json. Full-precision averages and cumulative task retry distributions are included in the JSON.

## Evidence notes

### OLTP RUN02: meaning of `passed_after_retry`

The historical result artifact `agent_reports/results/oltp/run02/oltp-results.json` records `passed_on_first_attempt: 13`, `passed_after_retry: 14`, and `total_episodes: 15`. The execution log shows that 13 tasks passed in their first episode and one task, `DBA-O01-003`, passed after one retry. Thus all 14 tasks ultimately passed across 15 episodes.

In this artifact, the value 14 in `passed_after_retry` corresponds to the final total of passed tasks after recovery, rather than the number of tasks that required a retry. That latter count is one. The historical field name is ambiguous; the original artifact is preserved. The execution log and metrics.json correctly record one episode retry, so no metric or figure changes are needed.


### Analytics: SQL corrections versus episode retries

All three Analytics runs have zero episode retries. Two SQL errors or corrections occur within episodes in RUN02 and three in RUN03. They do not open additional episodes and are excluded from the retry count. Historical reports may use “retry” for executing a corrected query; the metric uses the episode definition above.

### Historical timing and follow-up questions

Agent-written durations may refer to different execution windows. They remain part of the evidence but are not mixed with the selected turn-duration criterion. Later conversation consumption is excluded, including the additional 54,707 tokens in OLTP RUN02 described above.

### Preservation and review

Original session records and historical summaries are preserved. Discrepancies are documented here rather than corrected inside the logs. To review a value, locate its family and run in metrics.json, identify the source role and line number, and inspect that event in the corresponding JSONL. Retry totals can be checked against task session starts and resets; averages can be checked against the three run values.



### Layout and source preservation

The layout was updated on November 27, 2026. All 31 source files retain their original bytes and filenames: 24 JSONL logs, four retry reports, and three result artifacts. Logs are grouped by role, family, and run so each source is easy to locate. `runs[].source_files` identifies the selected execution and review files; `source_inventory` lists all evidence files and hashes. `previous_path` records each location before reorganization.

Moving the logs does not separate usage counters from the rest of their session history. Counter and verdict line references remain valid because file contents were not changed. Any older paths mentioned within historical source text are retained as part of the record. Future layout changes should update README links and JSON source paths together, while keeping source contents and measurement values intact.
