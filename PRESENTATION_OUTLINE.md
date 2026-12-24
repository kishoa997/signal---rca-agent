# Presentation Outline — Read-Only Root Cause Agent

## Slide 1: Problem & Official Requirements
- **Problem:** Live data platforms emit alerts (`Sales drop`, `Stale table`, `Sales spike`) without explaining whether the cause is a failed job, schema drift, duplicate load, or a real business change.
- **Requirements (R1–R8):** Agentic workflow, live signal detection, read-only against every investigated system, structured `what / where / why` diagnosis with confidence & supporting evidence.

## Slide 2: System Design & 5 Read-Only Tools
- **Data Platform:** SQLite (`orders_raw`, `sales_daily`), pipeline jobs (`ingest_orders_job`, `load_sales_job`), job logs, change log, and lineage.
- **5 Read-Only Tools:** `run_select_query` (SELECT + row limit + timeout), `read_logs`, `get_recent_changes`, `get_lineage`, `get_job_runs`.
- **Agent Loop:** Signal → List candidate causes → Pick tool that best separates causes (≤10 calls) → Record evidence / rule out alternatives → Score confidence.

## Slide 3: Read-Only Proof
- SQLite opened with `mode=ro` + `PRAGMA query_only = ON`.
- `ReadOnlyGuard` blocks `INSERT`, `UPDATE`, `DELETE`, `DROP`, and mutating HTTP methods.
- Every investigation attaches an immutable `read_only_audit` log.

## Slide 4: Evidence-Based Confidence & Live Demo
- **30 / 40 / 30 Rubric:** Timing matches (30) + Logs/data prove mechanism (40) + Other causes ruled out (30).
- **Live Demo:** Inject `Renamed Column` or `Real Drop in Orders` → Click **Run Agentic RCA** → Inspect `what / where / why`, `100/100 High`, `evidence`, `ruled_out`, and `read_only_audit`.

## Slide 5: Test Results & Limitations
- **Test Results:** All 4 brief faults + read-only refusal tests (`INSERT`, `UPDATE`, `DELETE`, `DROP`) verified via `pytest`.
- **Limitations & Level 02:** Currently uses simulated SQLite tables; Level 02 connects to live PostgreSQL/warehouse read-only roles and external log/change APIs.
