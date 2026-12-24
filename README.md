# Signal RCA Agent — Read-Only Root Cause Agent

An autonomous, **strictly read-only** AI agentic workflow that observes an abnormal signal from a live SQLite-backed data platform, investigates using read-only tools, and diagnoses **what went wrong, where, and why** with evidence-based confidence scoring.

## Architecture

```
Data generator / Fault injector -> Pipeline jobs -> SQLite (orders_raw, sales_daily) + Job Logs + Change Log
                                                            │
                                                Rule-based Detector (R3)
                                                            │
                                          Investigator Agent (<=10 tool calls, R1/R4)
                                       [Gemini API or Deterministic Hypothesis Loop]
                                                            │
                                            ReadOnlyGuard + SQLite mode=ro (R7)
                                                            │
                                          30/40/30 Evidence & Confidence Scoring (R6)
                                                            │
                                              Diagnosis Report JSON & Web UI (R5)
```

## Read-Only Controls

- **Database:** `run_select_query` opens SQLite with `file:...?mode=ro` and `PRAGMA query_only = ON`.
- **Guardrail (`agent/readonly_guard.py`):** Blocks `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, stacked SQL statements, and non-`GET` HTTP methods with `ReadOnlyViolationError`.
- **No Mutating Tools:** The agent only has 5 read-only tools: `run_select_query`, `read_logs`, `get_recent_changes`, `get_lineage`, and `get_job_runs`.

## Confidence Scoring (30 / 40 / 30 Rubric)

- **Timing matches:** `+30`
- **Logs or data show the mechanism:** `+40`
- **Other causes ruled out:** `+30`
- **Levels:** `>= 80` High | `50–79` Medium | `< 50` Low (reports `not sure` and lists `unknowns`).

## Test Failures Covered

1. `renamed_column` — **Sales drop**: `load_sales_job` rejects rows after an upstream schema change (`amount` → `order_amount`).
2. `failed_job` — **Stale table**: `load_sales_job` stopped with an error (`OperationalError: warehouse connection timed out`).
3. `duplicate_load` — **Sales spike**: Same batch loaded twice into `sales_daily`.
4. `real_drop_in_orders` — **Sales drop**: Business change, no system fault (all jobs succeeded with 0 rejections).

## Quick Start

```bash
# 1. Install dependencies
uv sync --extra dev

# 2. (Optional) Set Gemini API key for LLM-driven tool selection
# Without this, the deterministic hypothesis loop runs automatically.
export GEMINI_API_KEY="your-api-key"   # PowerShell: $env:GEMINI_API_KEY="your-api-key"

# 3. Run the test suite
uv run pytest -v

# 4. Start the live platform & RCA dashboard
uv run uvicorn api.main:app --host 127.0.0.1 --port 8000
```

Open **http://localhost:8000** in your browser. A sample output report is saved at [sample_report.json](sample_report.json).
