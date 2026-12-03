# AI Agentic Data Migration: Reference Card & Cheat Sheet

> Scope: database and data warehouse migrations (on-prem ↔ cloud, engine ↔ engine, warehouse ↔ warehouse) driven or assisted by LLM-based AI agents.
> Tool versions, features and prices change quickly. Verify against vendor docs before committing to a design.

---

## Table of Contents

1. [Quick Mental Model](#1-quick-mental-model)
2. [Data Migration Fundamentals](#2-data-migration-fundamentals)
3. [Agentic Architecture](#3-agentic-architecture)
4. [Core Structures & Elements](#4-core-structures--elements)
5. [Command Cheat Sheet](#5-command-cheat-sheet)
6. [Type Mapping Tables](#6-type-mapping-tables)
7. [Function Reference](#7-function-reference)
8. [Sample Project: Migration Agent](#8-sample-project-migration-agent)
9. [End-to-End Process & Runbooks](#9-end-to-end-process--runbooks)
10. [Best Practices & Guardrails](#10-best-practices--guardrails)
11. [Use Cases](#11-use-cases)
12. [Tools & Platforms Landscape](#12-tools--platforms-landscape)
13. [Selection Guide & Decision Trees](#13-selection-guide--decision-trees)
14. [Troubleshooting & Pitfalls](#14-troubleshooting--pitfalls)
15. [Glossary & One-Page Summary](#15-glossary--one-page-summary)

---

## 1. Quick Mental Model

```
 SOURCE ──► ASSESS ──► CONVERT ──► LOAD ──► SYNC (CDC) ──► VALIDATE ──► CUTOVER ──► DECOMMISSION
   │          │           │          │          │             │            │
   └──────────┴───────────┴──────────┴──────────┴─────────────┴────────────┘
              AI AGENT LAYER: plan · generate · execute · verify · explain · escalate
```

**The golden rule of agentic migration:**

> *LLMs propose and explain. Deterministic tools execute and verify. Humans approve irreversible steps.*

| Layer | Responsibility | Deterministic? |
|---|---|---|
| LLM (reasoning) | Schema analysis, SQL/PLSQL conversion drafts, error diagnosis, report writing | No |
| Tools (execution) | Dump/restore, DMS tasks, COPY, CDC, checksum queries | Yes |
| Validators | Row counts, hashes, sampling, schema diff, query-result parity | Yes |
| Policy / guardrails | Allow-lists, dry-run, approvals, budgets | Yes |
| Human | Approve DDL on prod, cutover, rollback decision | n/a |

---

## 2. Data Migration Fundamentals

### 2.1 Migration types

| Type | Example | Typical difficulty |
|---|---|---|
| Homogeneous | PostgreSQL → PostgreSQL (RDS → Aurora) | Low–Medium |
| Heterogeneous | Oracle → PostgreSQL, SQL Server → MySQL | High (schema + code conversion) |
| Warehouse → warehouse | Teradata → Snowflake, Redshift → BigQuery | High (SQL dialect, loading model) |
| Platform lift & shift | VM-hosted DB → managed service | Low |
| Modernization | RDBMS → lakehouse (Delta/Iceberg) | Medium–High |
| Consolidation / merge | Many databases → one | Medium (key collisions, MDM) |
| Application-driven | Monolith DB → per-service databases | High (data ownership) |

### 2.2 The 6 Rs (cloud strategy)

`Rehost` · `Replatform` · `Refactor/Re-architect` · `Repurchase` · `Retire` · `Retain`

### 2.3 Migration strategies

| Strategy | How | Downtime | Risk | Use when |
|---|---|---|---|---|
| **Big bang** | Freeze, copy all, switch | Hours–days | Concentrated | Small data, tolerant business |
| **Trickle / phased** | Move by domain/tenant/table group | Low per phase | Spread | Many independent domains |
| **Full load + CDC** | Bulk copy, then stream changes until cutover | Minutes | Medium | Large, always-on systems |
| **Dual write** | App writes to both | ~0 | High (consistency) | Rarely recommended; needs reconciliation |
| **Strangler fig** | Route slices of traffic/features to new DB | ~0 | Medium | Application modernization |
| **Blue/green DB** | Parallel environment, switch endpoint | Seconds–minutes | Low–Medium | Managed services with replication |
| **Expand/Contract** | Backward-compatible schema steps | 0 | Low | Online schema evolution |

### 2.4 Key concepts

| Term | Meaning |
|---|---|
| **Full load** | Initial bulk copy of existing data |
| **CDC** (Change Data Capture) | Streaming inserts/updates/deletes from the source log (WAL, binlog, redo, transaction log) |
| **Cutover** | Switching applications to the target |
| **RPO / RTO** | Max data loss / max downtime tolerated |
| **Replication lag** | Delay between source commit and target apply |
| **Idempotency** | Re-running a step yields the same end state |
| **Checkpoint / watermark** | Persisted progress marker enabling resume |
| **Schema drift** | Source schema changes during migration |
| **Reconciliation** | Proving source and target equivalence |
| **Parity testing** | Same queries, same results on both systems |
| **Rollback / fallback** | Return path if cutover fails (often reverse replication) |
| **Quiesce** | Pause writes to reach a consistent point |

### 2.5 What actually migrates

1. **Data**: rows, LOBs, partitions
2. **Schema**: tables, columns, types, constraints, indexes, sequences
3. **Code**: views, procedures, functions, triggers, packages, jobs
4. **Security**: users, roles, grants, row-level security, masking policies
5. **Operations**: backups, monitoring, alerts, maintenance, scheduler jobs
6. **Consumers**: applications, BI dashboards, ETL/ELT pipelines, ML features

> Most schedule overruns come from item 3 and 6 (code and consumers), not item 1.

---

## 3. Agentic Architecture

### 3.1 What makes it "agentic"

A classic migration tool follows a fixed script. An **agent** runs a loop: *observe → reason → act → observe*, choosing tools dynamically, handling errors, and replanning.

```
┌─────────────────────────────────────────────────────────────┐
│                       ORCHESTRATOR                          │
│  goal, constraints, state, budget, policy                   │
└───────┬─────────────────────────────────────────────┬───────┘
        │ plan / delegate                             │ results
┌───────▼────────┐  ┌────────────┐  ┌───────────┐  ┌──▼────────┐
│ Assessment     │  │ Conversion │  │ Execution │  │ Validation │
│ agent          │  │ agent      │  │ agent     │  │ agent      │
└───────┬────────┘  └─────┬──────┘  └─────┬─────┘  └──┬─────────┘
        │                 │               │            │
   ┌────▼─────────────────▼───────────────▼────────────▼────┐
   │ TOOL LAYER (typed, logged, allow-listed, dry-run aware) │
   │ introspect · convert_sql · run_ddl · bulk_load · cdc ·  │
   │ checksum · diff · query_parity · rollback · notify      │
   └──────────────────────────┬──────────────────────────────┘
                              │
        ┌─────────────────────▼───────────────────┐
        │ SOURCE DB     │ STAGING     │ TARGET DB │
        └─────────────────────────────────────────┘
        ┌─────────────────────────────────────────┐
        │ STATE STORE · AUDIT LOG · HUMAN APPROVAL│
        └─────────────────────────────────────────┘
```

### 3.2 Agent roles

| Agent | Inputs | Outputs | Typical tools |
|---|---|---|---|
| **Assessment** | Connection, catalog | Inventory, complexity score, risk list | `introspect_schema`, `profile_table`, `scan_code` |
| **Planner** | Inventory, constraints | Ordered migration plan (DAG) | `estimate_duration`, `dependency_graph` |
| **Schema/Code Converter** | Source DDL/PLSQL | Target DDL/code + notes | `convert_sql`, `lint_sql`, `explain_diff` |
| **Executor** | Approved plan | Created objects, loaded data | `run_ddl`, `bulk_load`, `start_cdc` |
| **Validator** | Source+target | Pass/fail evidence | `row_count`, `checksum`, `query_parity` |
| **Remediator** | Failures | Fix proposals, retries | `diagnose_error`, `patch_ddl` |
| **Reporter** | Audit log | Runbook, status, sign-off docs | `render_report` |
| **Supervisor** | All state | Escalations, approvals | `request_approval`, `notify` |

### 3.3 Agent loop (pseudocode)

```python
while not goal_reached(state) and budget.ok():
    observation = observe(state)                     # last tool result, metrics
    thought_and_action = llm.decide(goal, state, observation, tools)
    if policy.requires_approval(thought_and_action):
        approved = human.approve(thought_and_action)
        if not approved: state.record("rejected"); continue
    result = tools.execute(thought_and_action, dry_run=state.dry_run)
    state.update(result); audit.log(thought_and_action, result)
    if result.failed: state.failures += 1; maybe_replan_or_escalate(state)
```

### 3.4 Patterns

| Pattern | Description | Use in migration |
|---|---|---|
| **ReAct** | Reason + act in alternation | Error diagnosis loops |
| **Plan-and-Execute** | Plan once, execute steps, replan on failure | Whole migration waves |
| **Reflection / Critic** | Second pass reviews output | Review converted PL/SQL before apply |
| **Multi-agent supervisor** | Router delegates to specialists | Large estates |
| **Human-in-the-loop gates** | Pause for approval | Prod DDL, cutover, deletes |
| **Tool-use with structured outputs** | JSON schema for plans | Machine-checkable plans |
| **Retrieval (RAG)** | Fetch dialect docs, internal standards | Conversion rules, naming conventions |
| **Generate-and-verify** | LLM output must pass compiler/tests | Converted SQL must parse and match results |

### 3.5 Where LLMs help most (and least)

| High value | Medium | Low / risky |
|---|---|---|
| PL/SQL, T-SQL, BTEQ → target code drafts | Data profiling interpretation | Deciding cutover time unsupervised |
| Explaining legacy logic, documentation | Index/partition recommendations | Running destructive SQL without gates |
| Error log triage | Test-case generation | Trusting row-count-only validation |
| Mapping/naming standardization | Plan sequencing | Handling secrets in prompts |
| Generating reconciliation queries | Lineage inference | Numeric/timezone semantics without tests |

---

## 4. Core Structures & Elements

### 4.1 Migration plan (JSON schema sketch)

```json
{
  "migration_id": "mig-2026-orders-001",
  "source": {"engine": "oracle", "version": "19c", "dsn_ref": "vault://src/orders"},
  "target": {"engine": "postgres", "version": "16", "dsn_ref": "vault://tgt/orders"},
  "strategy": "full_load_plus_cdc",
  "waves": [
    {
      "name": "wave-1-reference-data",
      "objects": ["COUNTRIES", "CURRENCIES"],
      "depends_on": [],
      "steps": ["convert_schema", "apply_ddl", "bulk_load", "validate"]
    },
    {
      "name": "wave-2-transactional",
      "objects": ["CUSTOMERS", "ORDERS", "ORDER_ITEMS"],
      "depends_on": ["wave-1-reference-data"],
      "steps": ["convert_schema", "apply_ddl", "bulk_load", "start_cdc", "validate", "cutover"]
    }
  ],
  "constraints": {
    "max_downtime_minutes": 15,
    "max_lag_seconds_at_cutover": 5,
    "prod_ddl_requires_approval": true
  },
  "validation": {
    "row_count": "exact",
    "checksum": {"mode": "per_chunk", "chunk_rows": 100000},
    "sample_rows": 1000,
    "query_parity": ["q_top_customers", "q_monthly_revenue"]
  },
  "rollback": {"strategy": "reverse_cdc", "retain_source_days": 14}
}
```

### 4.2 Tool definition (LLM function-calling schema)

```json
{
  "name": "run_checksum",
  "description": "Compute chunked checksums for a table on source and target and compare. Read-only.",
  "input_schema": {
    "type": "object",
    "properties": {
      "table": {"type": "string"},
      "key_column": {"type": "string"},
      "chunk_rows": {"type": "integer", "default": 100000}
    },
    "required": ["table", "key_column"]
  }
}
```

**Tool design rules:** narrow scope · typed inputs · read-only vs mutating clearly separated · `dry_run` flag · idempotent · return structured results with a short `summary` · never return secrets.

### 4.3 State machine for an object

```
DISCOVERED → ASSESSED → CONVERTED → REVIEWED → DDL_APPLIED → LOADED
          → CDC_SYNCING → VALIDATED → CUT_OVER → VERIFIED → DECOMMISSIONED
                         ↘ FAILED ↗ (retry / remediate / escalate)
```

```python
from enum import Enum
class ObjState(str, Enum):
    DISCOVERED="discovered"; ASSESSED="assessed"; CONVERTED="converted"
    REVIEWED="reviewed"; DDL_APPLIED="ddl_applied"; LOADED="loaded"
    CDC_SYNCING="cdc_syncing"; VALIDATED="validated"; CUT_OVER="cut_over"
    VERIFIED="verified"; FAILED="failed"
```

### 4.4 Core artifacts

| Artifact | Purpose |
|---|---|
| `inventory.json` | Objects, sizes, dependencies, owners |
| `complexity_report.md` | Score per object (code lines, features used) |
| `type_mapping.yaml` | Source→target type rules and overrides |
| `conversion/<obj>.sql` + `.notes.md` | Converted code + rationale and open issues |
| `plan.json` | Ordered waves, steps, constraints |
| `state.db` | Resumable progress and checkpoints |
| `audit.jsonl` | Every tool call, args, result, approver |
| `validation/<obj>.json` | Evidence per object |
| `cutover_runbook.md` | Step list with owners and timings |
| `rollback_runbook.md` | Tested reverse path |

### 4.5 Complexity scoring (simple heuristic)

```
score = 1·tables + 2·views + 5·procedures + 8·packages + 4·triggers
        + 10·(proprietary features: CONNECT BY, MERGE variants, XML, spatial, etc.)
        + 0.001·GB_data
Low < 100 · Medium 100–500 · High > 500
```

### 4.6 Guardrail policy (YAML)

```yaml
policy:
  environments:
    dev:  {mutating_tools: allow, approval: none}
    test: {mutating_tools: allow, approval: none}
    prod: {mutating_tools: allow_listed, approval: required}
  forbidden_statements: ["DROP DATABASE", "TRUNCATE .* prod", "DELETE FROM .* WITHOUT WHERE"]
  budgets: {max_llm_usd: 200, max_tool_calls: 2000, max_retries_per_step: 3}
  data_handling:
    send_row_data_to_llm: false      # schema + metadata only by default
    mask_pii_in_samples: true
  logging: {audit: true, redact_secrets: true}
```

---
## 5. Command Cheat Sheet

### 5.1 PostgreSQL

```bash
# Logical dump (custom format, parallel directory format)
pg_dump -h SRC -U user -d db -Fc -f db.dump
pg_dump -h SRC -U user -d db -Fd -j 8 -f dump_dir
pg_dump --schema-only -d db > schema.sql
pg_dumpall --globals-only > globals.sql              # roles, tablespaces

# Restore
pg_restore -h TGT -U user -d db --no-owner --no-privileges -j 8 db.dump
psql -h TGT -d db -f schema.sql

# Bulk copy
psql -c "\copy t TO 't.csv' CSV HEADER"
psql -c "\copy t FROM 't.csv' CSV HEADER"

# Native logical replication (publisher → subscriber)
-- source: ALTER SYSTEM SET wal_level = logical;  (restart)
CREATE PUBLICATION mig_pub FOR ALL TABLES;
-- target:
CREATE SUBSCRIPTION mig_sub CONNECTION 'host=SRC dbname=db user=repl password=***'
  PUBLICATION mig_pub WITH (copy_data = true);
SELECT * FROM pg_stat_subscription;                  -- lag / status
SELECT slot_name, confirmed_flush_lsn, pg_current_wal_lsn() FROM pg_replication_slots;

# Post-load
ANALYZE;  -- refresh stats
SELECT setval(pg_get_serial_sequence('t','id'), (SELECT max(id) FROM t));
```

### 5.2 MySQL / MariaDB

```bash
mysqldump --single-transaction --routines --triggers --events --set-gtid-purged=OFF db > db.sql
mysqlpump / mydumper -t 8 -B db -o dump/             # parallel dump
myloader -t 8 -d dump/ -o                            # parallel restore
mysql -e "SELECT ... INTO OUTFILE '/tmp/t.csv' FIELDS TERMINATED BY ','"
mysql -e "LOAD DATA LOCAL INFILE 't.csv' INTO TABLE t FIELDS TERMINATED BY ','"
# Binlog position for CDC start
mysql -e "SHOW BINARY LOG STATUS\G"                  # older: SHOW MASTER STATUS
# Online schema change
gh-ost --alter="ADD COLUMN x INT" --database=db --table=t --execute
pt-online-schema-change --alter "ADD COLUMN x INT" D=db,t=t --execute
```

### 5.3 SQL Server

```bash
sqlcmd -S SRC -d db -Q "BACKUP DATABASE db TO DISK='/bak/db.bak' WITH COMPRESSION, CHECKSUM"
bcp db.dbo.t out t.dat -c -t, -S SRC -U user
bcp db.dbo.t in  t.dat -c -t, -S TGT -U user -b 100000
sqlpackage /Action:Export /SourceConnectionString:"..." /TargetFile:db.bacpac
sqlpackage /Action:Import /SourceFile:db.bacpac /TargetConnectionString:"..."
```

### 5.4 Oracle

```bash
expdp user/pw DIRECTORY=dp_dir DUMPFILE=exp%U.dmp SCHEMAS=app PARALLEL=8 LOGFILE=exp.log
impdp user/pw DIRECTORY=dp_dir DUMPFILE=exp%U.dmp REMAP_SCHEMA=app:app2 TABLE_EXISTS_ACTION=REPLACE
# GoldenGate / LogMiner / DMS used for CDC (see tools section)
ora2pg -c ora2pg.conf -t SHOW_REPORT --estimate_cost          # assessment
ora2pg -c ora2pg.conf -t TABLE -o tables.sql                  # export types: TABLE, VIEW, PROCEDURE, PACKAGE, COPY, INSERT...
```

### 5.5 pgloader (MySQL/SQLite/MSSQL → Postgres)

```bash
pgloader mysql://u:p@src/db postgresql://u:p@tgt/db
# with command file
pgloader migrate.load
```
```
LOAD DATABASE
  FROM mysql://u:p@src/db
  INTO postgresql://u:p@tgt/db
WITH include drop, create tables, create indexes, reset sequences, workers = 8, concurrency = 2
CAST type tinyint to boolean using tinyint-to-boolean,
     type datetime to timestamptz drop default drop not null using zero-dates-to-null
BEFORE LOAD DO $$ CREATE SCHEMA IF NOT EXISTS app; $$;
```

### 5.6 AWS (DMS, SCT, S3)

```bash
# Replication instance + endpoints + task
aws dms create-replication-instance --replication-instance-identifier mig-ri \
   --replication-instance-class dms.r5.xlarge --allocated-storage 200
aws dms create-endpoint --endpoint-identifier src --endpoint-type source \
   --engine-name oracle --server-name SRC --port 1521 --username u --password '***' --database-name ORCL
aws dms create-endpoint --endpoint-identifier tgt --endpoint-type target \
   --engine-name postgres --server-name TGT --port 5432 --username u --password '***' --database-name db
aws dms test-connection --replication-instance-arn RI_ARN --endpoint-arn EP_ARN
aws dms create-replication-task --replication-task-identifier t1 \
   --source-endpoint-arn S --target-endpoint-arn T --replication-instance-arn RI \
   --migration-type full-load-and-cdc \
   --table-mappings file://mappings.json --replication-task-settings file://settings.json
aws dms start-replication-task --replication-task-arn TASK --start-replication-task-type start-replication
aws dms describe-replication-tasks --filters Name=replication-task-id,Values=t1
aws dms describe-table-statistics --replication-task-arn TASK
aws dms start-replication-task-assessment-run ...      # premigration assessment
aws s3 sync ./export s3://bucket/mig/ --storage-class STANDARD
```

`mappings.json` essentials:
```json
{"rules":[
 {"rule-type":"selection","rule-id":"1","rule-name":"inc","object-locator":{"schema-name":"APP","table-name":"%"},"rule-action":"include"},
 {"rule-type":"transformation","rule-id":"2","rule-name":"lc","rule-target":"table","object-locator":{"schema-name":"APP","table-name":"%"},"rule-action":"convert-lowercase"}
]}
```

### 5.7 Google Cloud & Azure

```bash
# GCP Database Migration Service
gcloud database-migration connection-profiles create postgresql src-cp --region=us-central1 --host=SRC ...
gcloud database-migration migration-jobs create job1 --region=us-central1 --type=CONTINUOUS \
   --source=src-cp --destination=dst-cp
gcloud database-migration migration-jobs start job1 --region=us-central1
gcloud database-migration migration-jobs promote job1 --region=us-central1     # cutover

# BigQuery
bq load --source_format=PARQUET --autodetect ds.t gs://bucket/path/*.parquet
bq query --use_legacy_sql=false 'SELECT COUNT(*) FROM ds.t'
bq extract --destination_format=PARQUET ds.t gs://bucket/out/*.parquet
gsutil -m rsync -r ./export gs://bucket/mig/

# Azure DMS / CLI
az dms project create ... ; az dms project task create ...
az datamigration sql-managed-instance create ...
azcopy copy './export' 'https://acct.blob.core.windows.net/mig?SAS' --recursive
```

### 5.8 Snowflake, Redshift, Databricks

```sql
-- Snowflake: stage → COPY
CREATE STORAGE INTEGRATION s3_int TYPE=EXTERNAL_STAGE STORAGE_PROVIDER='S3' ENABLED=TRUE
  STORAGE_AWS_ROLE_ARN='arn:aws:iam::...:role/sf' STORAGE_ALLOWED_LOCATIONS=('s3://bucket/mig/');
CREATE STAGE mig_stage URL='s3://bucket/mig/' STORAGE_INTEGRATION=s3_int FILE_FORMAT=(TYPE=PARQUET);
COPY INTO db.sch.t FROM @mig_stage/t/ MATCH_BY_COLUMN_NAME=CASE_INSENSITIVE ON_ERROR=ABORT_STATEMENT;
SELECT * FROM TABLE(INFORMATION_SCHEMA.COPY_HISTORY(TABLE_NAME=>'T', START_TIME=>DATEADD(hour,-6,CURRENT_TIMESTAMP())));
-- Snowpipe for continuous ingestion; Streams+Tasks for incremental processing
CREATE STREAM t_stream ON TABLE t;
-- Zero-copy clone for test: CREATE TABLE t_test CLONE t;
```
```sql
-- Redshift
COPY t FROM 's3://bucket/mig/t/' IAM_ROLE 'arn:aws:iam::...:role/rs' FORMAT AS PARQUET;
UNLOAD ('SELECT * FROM t') TO 's3://bucket/out/t_' IAM_ROLE '...' FORMAT PARQUET;
SELECT * FROM stl_load_errors ORDER BY starttime DESC LIMIT 20;
```
```sql
-- Databricks / Delta
COPY INTO main.sch.t FROM 's3://bucket/mig/t/' FILEFORMAT=PARQUET COPY_OPTIONS('mergeSchema'='true');
CONVERT TO DELTA parquet.`s3://bucket/mig/t/`;
OPTIMIZE main.sch.t ZORDER BY (id);  VACUUM main.sch.t RETAIN 168 HOURS;
```

### 5.9 Debezium / Kafka Connect (CDC)

```bash
curl -X POST -H "Content-Type: application/json" http://connect:8083/connectors -d '{
 "name":"src-pg",
 "config":{
  "connector.class":"io.debezium.connector.postgresql.PostgresConnector",
  "database.hostname":"SRC","database.port":"5432","database.user":"repl","database.password":"***",
  "database.dbname":"db","topic.prefix":"src","plugin.name":"pgoutput",
  "slot.name":"dbz_slot","publication.name":"dbz_pub","snapshot.mode":"initial"}}'
curl http://connect:8083/connectors/src-pg/status
curl -X POST http://connect:8083/connectors/src-pg/restart
```

### 5.10 Schema change tooling

```bash
# Flyway
flyway -url=jdbc:postgresql://TGT/db -user=u -password=*** migrate | info | validate | repair | baseline | clean(!)
# Liquibase
liquibase update | rollback-count 1 | diff | generate-changelog | status --verbose
# Alembic (Python)
alembic revision --autogenerate -m "add x"; alembic upgrade head; alembic downgrade -1
# Atlas (declarative)
atlas schema diff --from "postgres://SRC" --to "postgres://TGT"
atlas schema apply --url "postgres://TGT" --to file://schema.hcl --dry-run
# dbt
dbt run --select tag:migrated; dbt test; dbt build --target prod
# sqlglot (CLI via Python)
python -c "import sqlglot;print(sqlglot.transpile('SELECT NVL(a,0) FROM t',read='oracle',write='postgres')[0])"
```

### 5.11 Data movement helpers

```bash
rclone sync src:bucket dst:bucket --transfers 32 --checksum
rsync -avz --partial --checksum ./export/ user@host:/data/
split -l 5000000 big.csv chunk_ ; gzip chunk_*          # parallel loads
sha256sum export/* > manifest.sha256 ; sha256sum -c manifest.sha256
```

---

## 6. Type Mapping Tables

> Always confirm with real data. Edge cases: precision, scale, timezone, empty string vs NULL, encodings, LOBs.

### 6.1 Oracle → PostgreSQL

| Oracle | PostgreSQL | Notes |
|---|---|---|
| `NUMBER(p,0)` p≤4 / ≤9 / ≤18 | `smallint` / `integer` / `bigint` | Else `numeric(p)` |
| `NUMBER(p,s)` | `numeric(p,s)` | `NUMBER` without precision → `numeric` or `double precision` (decide) |
| `VARCHAR2(n BYTE/CHAR)` | `varchar(n)` | Byte vs char semantics |
| `CHAR(n)` | `char(n)` | Padding semantics |
| `CLOB` / `NCLOB` | `text` | |
| `BLOB` / `RAW` | `bytea` | Large objects: consider `lo_*` |
| `DATE` | `timestamp(0)` | Oracle DATE includes time |
| `TIMESTAMP WITH TIME ZONE` | `timestamptz` | |
| `INTERVAL` | `interval` | |
| `''` (empty string = NULL) | `''` is not NULL | **Semantic difference** |
| `SEQUENCE` + trigger | `GENERATED ... AS IDENTITY` | |
| `ROWNUM` | `LIMIT` / `row_number()` | |
| `CONNECT BY` | `WITH RECURSIVE` | |
| `NVL`, `DECODE` | `COALESCE`, `CASE` | |
| `SYSDATE` | `now()` / `clock_timestamp()` | |
| `MERGE` | `INSERT ... ON CONFLICT` / `MERGE` (PG15+) | |
| Packages | Schemas + functions / extension (e.g., orafce) | |

### 6.2 MySQL → PostgreSQL

| MySQL | PostgreSQL | Notes |
|---|---|---|
| `TINYINT(1)` | `boolean` | Check values beyond 0/1 |
| `INT UNSIGNED` | `bigint` | No unsigned in PG |
| `AUTO_INCREMENT` | `identity` / `serial` | Reset sequences |
| `DATETIME` | `timestamp` | No tz |
| `TIMESTAMP` | `timestamptz` | |
| `0000-00-00` | `NULL` | Invalid in PG |
| `ENUM` | `enum` type or `text`+CHECK | |
| `JSON` | `jsonb` | |
| `TEXT/LONGTEXT` | `text` | |
| `BLOB` | `bytea` | |
| Backtick identifiers | Double quotes / lowercase | Case folding |
| `GROUP_CONCAT` | `string_agg` | |
| `IFNULL` | `COALESCE` | |
| `LIMIT a,b` | `LIMIT b OFFSET a` | |

### 6.3 SQL Server → Snowflake / PostgreSQL

| SQL Server | Snowflake | PostgreSQL |
|---|---|---|
| `INT / BIGINT / SMALLINT` | `NUMBER(38,0)` aliases | `integer/bigint/smallint` |
| `BIT` | `BOOLEAN` | `boolean` |
| `NVARCHAR(n)` | `VARCHAR(n)` | `varchar(n)` |
| `DATETIME2` | `TIMESTAMP_NTZ` | `timestamp` |
| `DATETIMEOFFSET` | `TIMESTAMP_TZ` | `timestamptz` |
| `UNIQUEIDENTIFIER` | `VARCHAR(36)` | `uuid` |
| `MONEY` | `NUMBER(19,4)` | `numeric(19,4)` |
| `VARBINARY(MAX)` | `BINARY` | `bytea` |
| `IDENTITY` | `AUTOINCREMENT` | `identity` |
| `TOP n` | `LIMIT n` | `LIMIT n` |
| `ISNULL` | `IFNULL/COALESCE` | `COALESCE` |
| `GETDATE()` | `CURRENT_TIMESTAMP` | `now()` |
| `#temp` tables | `TEMPORARY TABLE` | `TEMP TABLE` |
| T-SQL procedures | Snowflake Scripting / JS / Python | PL/pgSQL |

### 6.4 Teradata / Redshift / Hive → BigQuery / Snowflake (highlights)

| Source concept | Target approach |
|---|---|
| Teradata PI / PPI | Cluster/partition keys (BQ: `PARTITION BY`, `CLUSTER BY`; SF: clustering keys) |
| BTEQ / FastLoad scripts | `COPY INTO` / load jobs + orchestration |
| `QUALIFY` | Supported in Snowflake and BigQuery |
| Redshift `DISTKEY/SORTKEY` | Drop; use clustering/partitioning |
| Hive partitions | Partitioned external tables / Iceberg |
| `FLOAT` | Avoid for money; use `NUMERIC` |

---

## 7. Function Reference

### 7.1 Agent tool functions (the "API surface")

Group these as **read-only** (safe), **mutating** (gated), **control** (flow).

| Group | Function | Purpose |
|---|---|---|
| Discovery (RO) | `introspect_schema(conn)` | Tables, columns, PK/FK, indexes, constraints |
| | `list_objects(conn, kind)` | Views, procedures, triggers, jobs |
| | `profile_table(conn, table)` | Row count, null %, distinct, min/max, size |
| | `get_dependencies(conn)` | Object dependency graph |
| | `scan_code(conn)` | Detect proprietary features in code |
| | `estimate_size(conn)` | GB per table, growth rate |
| Planning | `score_complexity(inventory)` | Complexity per object |
| | `build_plan(inventory, constraints)` | Ordered waves (topological sort) |
| | `estimate_duration(plan, throughput)` | Time forecast |
| Conversion | `map_types(src_type, rules)` | Deterministic type mapping |
| | `transpile_sql(sql, read, write)` | Dialect conversion via sqlglot |
| | `convert_procedure(code, src, tgt)` | LLM-assisted code conversion |
| | `lint_sql(sql, dialect)` | Parse/validate syntax |
| | `explain_diff(src, tgt)` | Summarize semantic differences |
| Execution (MUT) | `apply_ddl(conn, ddl, dry_run)` | Create/alter objects |
| | `bulk_load(table, mode, chunk)` | Parallel load |
| | `start_cdc(config)` / `stop_cdc()` | Begin/stop streaming |
| | `reset_sequences(conn)` | Align sequences with max(id) |
| | `rebuild_indexes(conn, table)` | Post-load indexes |
| | `update_stats(conn)` | ANALYZE / gather stats |
| | `grant_privileges(conn, spec)` | Security objects |
| Validation (RO) | `row_count(conn, table)` | Exact/approx counts |
| | `checksum_table(conn, table, key, chunks)` | Chunked hash compare |
| | `compare_schemas(src, tgt)` | Structural diff |
| | `sample_compare(src, tgt, table, n)` | Random row compare |
| | `query_parity(query_id, src, tgt)` | Result-set equivalence |
| | `lag_status(cdc)` | Replication lag |
| | `perf_compare(query_set)` | Latency regression test |
| Remediation | `diagnose_error(log)` | Classify and propose fix |
| | `patch_ddl(ddl, error)` | Suggested corrected DDL |
| | `retry_step(step_id, backoff)` | Controlled retry |
| Control | `request_approval(action)` | Human gate |
| | `checkpoint(state)` / `resume(id)` | Persist/restore |
| | `rollback(step_id)` | Revert step |
| | `cutover(plan)` | Switch endpoints (gated) |
| | `notify(channel, msg)` | Slack/email/ticket |
| | `render_report(audit)` | Final documentation |

### 7.2 SQL validation snippets

```sql
-- Row count
SELECT COUNT(*) FROM t;

-- Aggregate fingerprint (numeric + string)
SELECT COUNT(*), SUM(amount), MIN(created_at), MAX(created_at),
       COUNT(DISTINCT customer_id) FROM orders;

-- PostgreSQL chunked row hash
SELECT (id/100000) AS chunk,
       COUNT(*) AS n,
       md5(string_agg(md5(t::text), '' ORDER BY id)) AS h
FROM orders t GROUP BY 1 ORDER BY 1;

-- Snowflake
SELECT FLOOR(id/100000) chunk, COUNT(*), HASH_AGG(*) FROM orders GROUP BY 1 ORDER BY 1;

-- BigQuery
SELECT DIV(id,100000) chunk, COUNT(*), BIT_XOR(FARM_FINGERPRINT(TO_JSON_STRING(t))) FROM ds.orders t GROUP BY 1;

-- Set difference (same engine, after staging both sides)
SELECT * FROM src_copy EXCEPT SELECT * FROM tgt;
SELECT * FROM tgt EXCEPT SELECT * FROM src_copy;

-- Orphan check after FK deferral
SELECT c.* FROM child c LEFT JOIN parent p ON p.id=c.parent_id WHERE p.id IS NULL;

-- Null / duplicate key checks
SELECT COUNT(*) - COUNT(col) AS nulls FROM t;
SELECT key, COUNT(*) FROM t GROUP BY key HAVING COUNT(*)>1;
```

> **Caution:** hashes differ across engines when type formatting differs (timestamps, floats, trailing spaces, encodings). Normalize first (`CAST`, `TO_CHAR`, `TRIM`, UTC) or compare aggregates + sampled normalized rows.

### 7.3 `sqlglot` essentials

```python
import sqlglot
from sqlglot import parse_one, transpile, exp

sql = "SELECT NVL(a,0), TO_CHAR(d,'YYYY-MM-DD') FROM t WHERE ROWNUM <= 10"
print(transpile(sql, read="oracle", write="postgres", pretty=True)[0])

tree = parse_one(sql, read="oracle")
for col in tree.find_all(exp.Column): print(col.name)       # AST walk
tree.find(exp.Where)                                         # locate node
sqlglot.errors.ParseError                                    # catch unsupported syntax
# Dialects: oracle, postgres, mysql, tsql, snowflake, bigquery, redshift, databricks, spark, teradata, duckdb ...
```

### 7.4 Python library cheat list

| Need | Library |
|---|---|
| SQL parse/transpile | `sqlglot` |
| DB access | `sqlalchemy`, `psycopg`, `oracledb`, `pymysql`, `pyodbc`, `snowflake-connector-python`, `google-cloud-bigquery` |
| Dataframes / diffs | `pandas`, `polars`, `duckdb` |
| Data-diff style | `datafold/data-diff` (OSS, reduced-maintenance; verify status) |
| Validation | `great_expectations`, `soda-core`, `pandera` |
| Orchestration | `dagster`, `airflow`, `prefect` |
| Agents / LLM | `anthropic` SDK, LangGraph, custom loop |
| Schema | `alembic`, `atlas` (CLI) |
| Retries | `tenacity` |
| Models/validation | `pydantic` |

---
## 8. Sample Project: Migration Agent

A compact, runnable-style reference implementation: **Oracle/MySQL → PostgreSQL** with schema conversion, guarded execution, validation and an audit log. Adapt connectors to your stack.

### 8.1 Layout

```
migration-agent/
├── pyproject.toml
├── config/
│   ├── policy.yaml
│   └── type_mapping.yaml
├── agent/
│   ├── main.py            # CLI entry
│   ├── loop.py            # LLM tool-calling loop
│   ├── tools.py           # tool implementations + JSON schemas
│   ├── policy.py          # guardrails, approvals
│   ├── state.py           # SQLite state + audit
│   ├── convert.py         # sqlglot + LLM conversion
│   └── validate.py        # counts, checksums, parity
├── tests/
│   ├── test_convert.py
│   └── test_validate.py
└── runbooks/
```

### 8.2 `state.py`: resumable state and audit log

```python
import json, sqlite3, time, uuid

class State:
    def __init__(self, path="state.db"):
        self.db = sqlite3.connect(path, check_same_thread=False)
        self.db.executescript("""
        CREATE TABLE IF NOT EXISTS objects(name TEXT PRIMARY KEY, kind TEXT, state TEXT, detail TEXT, updated REAL);
        CREATE TABLE IF NOT EXISTS audit(id TEXT, ts REAL, tool TEXT, args TEXT, result TEXT, approver TEXT);
        """)

    def set(self, name, kind, state, detail=""):
        self.db.execute("REPLACE INTO objects VALUES(?,?,?,?,?)", (name, kind, state, detail, time.time()))
        self.db.commit()

    def get(self, name):
        r = self.db.execute("SELECT state FROM objects WHERE name=?", (name,)).fetchone()
        return r[0] if r else None

    def audit(self, tool, args, result, approver=None):
        self.db.execute("INSERT INTO audit VALUES(?,?,?,?,?,?)",
            (str(uuid.uuid4()), time.time(), tool, json.dumps(args, default=str),
             json.dumps(result, default=str)[:20000], approver))
        self.db.commit()
```

### 8.3 `policy.py`: guardrails

```python
import re, yaml

class Policy:
    def __init__(self, path="config/policy.yaml"):
        self.cfg = yaml.safe_load(open(path))["policy"]
        self.forbidden = [re.compile(p, re.I) for p in self.cfg["forbidden_statements"]]
        self.calls = 0

    MUTATING = {"apply_ddl", "bulk_load", "start_cdc", "cutover", "reset_sequences"}

    def check(self, tool, args, env):
        self.calls += 1
        if self.calls > self.cfg["budgets"]["max_tool_calls"]:
            raise RuntimeError("tool call budget exceeded")
        if tool == "apply_ddl":
            for rx in self.forbidden:
                if rx.search(args.get("ddl", "")):
                    raise PermissionError(f"forbidden statement: {rx.pattern}")
        needs_approval = (env == "prod" and tool in self.MUTATING) or tool == "cutover"
        return {"allowed": True, "needs_approval": needs_approval}
```

### 8.4 `convert.py`: deterministic first, LLM second, verify always

```python
import sqlglot, yaml
from sqlglot import errors

TYPE_MAP = yaml.safe_load(open("config/type_mapping.yaml"))   # e.g. {"oracle": {"NUMBER(10,0)": "bigint", ...}}

def transpile_sql(sql: str, read: str, write: str = "postgres") -> dict:
    try:
        out = sqlglot.transpile(sql, read=read, write=write, pretty=True)
        return {"ok": True, "sql": ";\n".join(out)}
    except errors.ParseError as e:
        return {"ok": False, "error": str(e)[:500]}

def lint_sql(sql: str, dialect: str = "postgres") -> dict:
    try:
        sqlglot.parse(sql, read=dialect)
        return {"ok": True}
    except errors.ParseError as e:
        return {"ok": False, "error": str(e)[:500]}

def convert_procedure(client, code: str, src: str, tgt: str = "postgres") -> dict:
    """LLM-assisted conversion with mandatory verification pass."""
    prompt = f"""Convert this {src} stored code to {tgt} (PL/pgSQL if applicable).
Rules: keep semantics identical; list every assumption; mark anything uncertain with -- TODO(review);
do not invent tables or columns. Return JSON: {{"code": "...", "assumptions": ["..."], "risks": ["..."]}}

CODE:
{code}"""
    msg = client.messages.create(model="claude-sonnet-5-5", max_tokens=4000,
                                 messages=[{"role": "user", "content": prompt}])
    import json
    text = msg.content[0].text.strip().removeprefix("```json").removesuffix("```").strip()
    data = json.loads(text)
    data["lint"] = lint_sql(data["code"], tgt)          # generate-and-verify
    return data
```

### 8.5 `validate.py`: evidence, not opinions

```python
import hashlib, decimal, datetime

def _norm(v):
    if v is None: return "∅"
    if isinstance(v, decimal.Decimal): return format(v.normalize(), "f")
    if isinstance(v, float): return f"{v:.9g}"
    if isinstance(v, datetime.datetime): return v.replace(microsecond=0, tzinfo=None).isoformat()
    if isinstance(v, str): return v.rstrip()
    if isinstance(v, (bytes, memoryview)): return bytes(v).hex()
    return str(v)

def row_count(conn, table):
    cur = conn.cursor(); cur.execute(f"SELECT COUNT(*) FROM {table}"); return cur.fetchone()[0]

def chunk_hashes(conn, table, key, cols, chunk_rows=100_000):
    """Client-side normalized hash per key range. Engine-agnostic, slower but comparable."""
    cur = conn.cursor()
    cur.execute(f"SELECT {key}, {', '.join(cols)} FROM {table} ORDER BY {key}")
    out, h, n, bucket = {}, hashlib.sha256(), 0, None
    for row in cur:
        b = int(row[0]) // chunk_rows
        if bucket is None: bucket = b
        if b != bucket:
            out[bucket] = (n, h.hexdigest()); h, n, bucket = hashlib.sha256(), 0, b
        h.update("|".join(_norm(x) for x in row).encode()); n += 1
    if bucket is not None: out[bucket] = (n, h.hexdigest())
    return out

def compare_table(src, tgt, table, key, cols):
    s, t = chunk_hashes(src, table, key, cols), chunk_hashes(tgt, table, key, cols)
    bad = sorted(k for k in set(s) | set(t) if s.get(k) != t.get(k))
    return {"table": table, "src_rows": row_count(src, table), "tgt_rows": row_count(tgt, table),
            "mismatched_chunks": bad[:50], "pass": not bad}
```

### 8.6 `tools.py`: tool registry (schemas + dispatch)

```python
from agent import convert, validate

TOOL_SCHEMAS = [
  {"name": "introspect_schema", "description": "List tables, columns, keys of a connection (read-only).",
   "input_schema": {"type": "object", "properties": {"side": {"enum": ["source", "target"]}}, "required": ["side"]}},
  {"name": "transpile_sql", "description": "Deterministic dialect conversion via sqlglot.",
   "input_schema": {"type": "object", "properties": {"sql": {"type": "string"}, "read": {"type": "string"}}, "required": ["sql", "read"]}},
  {"name": "apply_ddl", "description": "Execute DDL on the target. Mutating. Use dry_run first.",
   "input_schema": {"type": "object", "properties": {"ddl": {"type": "string"}, "dry_run": {"type": "boolean"}}, "required": ["ddl"]}},
  {"name": "compare_table", "description": "Row count and chunked checksum compare source vs target (read-only).",
   "input_schema": {"type": "object", "properties": {"table": {"type": "string"}, "key": {"type": "string"}, "cols": {"type": "array", "items": {"type": "string"}}}, "required": ["table", "key", "cols"]}},
  {"name": "request_approval", "description": "Ask a human to approve a risky action; returns approved true/false.",
   "input_schema": {"type": "object", "properties": {"summary": {"type": "string"}}, "required": ["summary"]}},
]

class Tools:
    def __init__(self, src, tgt, state, dry_run_default=True):
        self.src, self.tgt, self.state, self.dry = src, tgt, state, dry_run_default

    def introspect_schema(self, side):
        conn = self.src if side == "source" else self.tgt
        cur = conn.cursor()
        cur.execute("""SELECT table_name, column_name, data_type, is_nullable
                       FROM information_schema.columns WHERE table_schema NOT IN ('pg_catalog','information_schema')
                       ORDER BY table_name, ordinal_position""")
        return {"columns": cur.fetchall()[:2000]}

    def transpile_sql(self, sql, read): return convert.transpile_sql(sql, read)

    def apply_ddl(self, ddl, dry_run=None):
        dry = self.dry if dry_run is None else dry_run
        if dry:
            return {"dry_run": True, "lint": convert.lint_sql(ddl)}
        cur = self.tgt.cursor(); cur.execute(ddl); self.tgt.commit()
        return {"applied": True}

    def compare_table(self, table, key, cols):
        return validate.compare_table(self.src, self.tgt, table, key, cols)

    def request_approval(self, summary):
        ans = input(f"\nAPPROVAL REQUIRED:\n{summary}\nApprove? [y/N] ").strip().lower()
        return {"approved": ans == "y"}

    def dispatch(self, name, args):
        return getattr(self, name)(**args)
```

### 8.7 `loop.py`: the agent loop (Anthropic tool use)

```python
import json, anthropic
from agent.tools import TOOL_SCHEMAS
from agent.policy import Policy

SYSTEM = """You are a database migration agent. Goal: migrate the given source to PostgreSQL safely.
Rules:
1. Introspect before acting. Prefer deterministic tools (transpile_sql) over your own rewriting.
2. Always call apply_ddl with dry_run=true first, then for real only after the dry run lints clean.
3. After every load, call compare_table. Never claim success without validation evidence.
4. Never send or request row-level data. Work from schema and aggregate statistics.
5. For anything irreversible or on prod, call request_approval first.
6. If a step fails 3 times, stop and summarize the blocker for a human.
Finish with a concise report: done, validated, open issues."""

def run_agent(goal, tools, state, env="dev", max_turns=40):
    client = anthropic.Anthropic()
    policy = Policy()
    messages = [{"role": "user", "content": goal}]
    for _ in range(max_turns):
        resp = client.messages.create(model="claude-sonnet-5-5", max_tokens=4000,
                                      system=SYSTEM, tools=TOOL_SCHEMAS, messages=messages)
        messages.append({"role": "assistant", "content": resp.content})
        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if b.type == "text")

        results = []
        for block in resp.content:
            if block.type != "tool_use": continue
            try:
                verdict = policy.check(block.name, block.input, env)
                approver = None
                if verdict["needs_approval"] and block.name != "request_approval":
                    ok = tools.request_approval(f"{block.name}({json.dumps(block.input)[:800]})")
                    if not ok["approved"]: raise PermissionError("human rejected")
                    approver = "human"
                out = tools.dispatch(block.name, block.input)
                state.audit(block.name, block.input, out, approver)
                results.append({"type": "tool_result", "tool_use_id": block.id,
                                "content": json.dumps(out, default=str)[:12000]})
            except Exception as e:
                state.audit(block.name, block.input, {"error": str(e)})
                results.append({"type": "tool_result", "tool_use_id": block.id,
                                "content": json.dumps({"error": str(e)}), "is_error": True})
        messages.append({"role": "user", "content": results})
    return "Stopped: max turns reached. See audit log."
```

### 8.8 `main.py`

```python
import argparse, psycopg, oracledb
from agent.state import State
from agent.tools import Tools
from agent.loop import run_agent

p = argparse.ArgumentParser()
p.add_argument("--env", default="dev"); p.add_argument("--apply", action="store_true")
a = p.parse_args()

src = oracledb.connect(user="ro_user", password="***", dsn="src-host/ORCL")   # READ-ONLY account
tgt = psycopg.connect("postgresql://migrator:***@tgt-host/app")
state = State()
tools = Tools(src, tgt, state, dry_run_default=not a.apply)
print(run_agent("Migrate schema APP (tables CUSTOMERS, ORDERS, ORDER_ITEMS) from Oracle to PostgreSQL "
                "and validate row counts and checksums.", tools, state, env=a.env))
```

### 8.9 Tests (generate-and-verify in CI)

```python
# tests/test_convert.py
from agent.convert import transpile_sql, lint_sql

def test_nvl_rownum():
    r = transpile_sql("SELECT NVL(a,0) FROM t WHERE ROWNUM<=5", "oracle")
    assert r["ok"] and "COALESCE" in r["sql"].upper()

def test_lint_rejects_garbage():
    assert not lint_sql("SELEC FROM")["ok"]
```

### 8.10 Extending the sample

| Extension | How |
|---|---|
| Real CDC | Add `start_cdc` wrapping Debezium REST or AWS DMS API; poll `lag_status` |
| Parallel loads | Table-level thread pool; per-table checkpoint in `state.db` |
| RAG over standards | Embed naming/type rules and dialect docs; retrieve into the prompt |
| Multi-agent | Separate converter and reviewer prompts; reviewer must pass before `apply_ddl` |
| Evals | Golden set of procedures with expected outputs + query-parity suite |
| Observability | Export audit to OpenTelemetry; dashboard of steps, retries, cost |
| Secrets | Fetch from Vault/Secrets Manager at tool level; LLM sees only aliases |

---

## 9. End-to-End Process & Runbooks

### 9.1 Phases

| Phase | Goals | Agent contribution | Exit criteria |
|---|---|---|---|
| **0. Discovery** | Inventory, owners, SLAs, dependencies | Auto-introspect, summarize, draw dependency graph | Signed inventory |
| **1. Assessment** | Complexity, risks, effort | Score objects, flag unsupported features, estimate | Risk register |
| **2. Strategy** | Choose approach, target, tooling | Compare options with constraints | Approved design |
| **3. Landing zone** | Network, IAM, KMS, target infra | Generate IaC drafts (Terraform) for review | Connectivity tested |
| **4. Schema/code conversion** | DDL + code on target | Transpile + LLM draft + lint + review | All objects compile |
| **5. Pilot** | Migrate one domain end to end | Run full pipeline in test | Pilot validated, timings known |
| **6. Full load + CDC** | Bulk data and stream | Orchestrate, monitor lag, remediate | Lag < threshold, validation green |
| **7. Test & parity** | Functional, performance, security | Generate tests, compare queries, perf-compare | Sign-off from app owners |
| **8. Cutover** | Switch consumers | Execute runbook with approvals | Apps healthy on target |
| **9. Hypercare** | Monitor, fix | Triage alerts, summarize incidents | Stable N days |
| **10. Decommission** | Retire source | Archive evidence, final report | Source retired after retention window |

### 9.2 Cutover runbook template

```
T-7d   Freeze schema changes on source; final conversion fixes merged
T-3d   Dress rehearsal on a production-like copy; record timings
T-1d   Confirm CDC lag < 5s; verify backups both sides; comms sent; rollback tested
T-0h   Enter maintenance mode / set source read-only      [APPROVAL: change manager]
T+5m   Wait for lag = 0; capture final LSN/SCN/binlog position
T+10m  Run final validation (counts + checksums + critical queries)   [GATE: all green]
T+15m  Reset sequences; enable constraints/triggers; update stats
T+20m  Repoint apps (DNS / connection strings / secrets)  [APPROVAL: cutover owner]
T+30m  Smoke tests; monitor errors, latency, locks
T+30m  Start reverse replication (target → source) for fallback
T+24h  Review; decide go/no-go on keeping fallback
Rollback trigger: error rate > X% or critical parity failure → repoint to source, reconcile delta
```

### 9.3 Validation levels

| Level | Check | Cost | Catches |
|---|---|---|---|
| L1 | Object counts, schema diff | Low | Missing objects |
| L2 | Row counts | Low | Gross loss/duplication |
| L3 | Aggregates (sum, min, max, distinct) | Medium | Truncation, rounding |
| L4 | Chunked checksums | Medium–High | Silent corruption |
| L5 | Sampled row-by-row | Medium | Encoding, tz, null semantics |
| L6 | Query parity on business queries | Medium | Logic and dialect differences |
| L7 | Performance and concurrency tests | High | Plan regressions |
| L8 | End-to-end app / UAT | High | Integration issues |

### 9.4 Error handling loop (agent)

```
error → classify (connectivity | permission | type | constraint | encoding | timeout | lock | quota)
      → known fix? apply deterministic remedy (retry/backoff, widen type, split batch)
      → else LLM diagnose with log excerpt (no row data) → propose patch → lint → dry-run → apply
      → 3 failures → escalate with summary, context, and suggested options
```

---
## 10. Best Practices & Guardrails

### 10.1 Migration engineering

1. **Assess before you promise.** Run automated assessment (code scan, feature compatibility, size) before estimating.
2. **Make every step idempotent and resumable.** Checkpoints per table/chunk; reruns must not duplicate.
3. **Load order:** tables without FKs → data → indexes → constraints/FKs → triggers → sequences → stats. Defer indexes and constraints for speed; validate afterward.
4. **Chunk large tables** by primary key range or partition; load in parallel; cap parallelism to protect the source.
5. **Use a consistent snapshot** (e.g., `pg_export_snapshot`, SCN, `--single-transaction`, GTID) so the full load and CDC start point align.
6. **Rehearse the cutover** at least twice on production-sized data. Time every step.
7. **Always keep a rollback path** (reverse replication or retained source in read-only) for an agreed window.
8. **Freeze or control schema drift** on the source during migration, or automate DDL propagation.
9. **Normalize semantics explicitly**: time zones (store UTC), collations, encodings (UTF-8), empty string vs NULL, case sensitivity of identifiers, numeric precision.
10. **Reset sequences/identities** and verify auto-generated keys after cutover.
11. **Re-gather statistics and re-tune** (indexes, partitions, memory); performance on the target is never "as is".
12. **Migrate consumers deliberately**: inventory BI tools, ETL jobs, APIs, reports, scheduled jobs; test each.
13. **Network:** private connectivity (VPN/Direct Connect/ExpressRoute/Interconnect); for >10 TB consider offline appliances (e.g., AWS Snowball family, Azure Data Box, Google Transfer Appliance). Check current availability.
14. **Cost control:** compute egress and storage costs; right-size replication instances; stop idle resources.

### 10.2 Agent-specific practices

| Practice | Why |
|---|---|
| **Deterministic tools first, LLM second** | Parsers/transpilers are reproducible; LLMs fill gaps |
| **Generate-and-verify** | Every LLM output must pass lint, compile, test or diff before use |
| **Least privilege** | Read-only source credentials; separate migrator role on target; no superuser for the agent |
| **Environment tiers** | Free in dev, gated in test, approval-only in prod |
| **Dry-run by default** | Mutating tools require explicit `--apply` |
| **Schema and metadata over data** | Keep row data and PII out of prompts; use aggregates and masked samples |
| **Structured outputs** | JSON schemas for plans and findings; validate with pydantic |
| **Bounded autonomy** | Max turns, tool calls, retries, spend; kill switch |
| **Full audit trail** | Log prompt version, model, tool call, args, results, approver |
| **Evidence-based completion** | The agent cannot declare success without validation artifacts |
| **Small, focused tools** | Easier for the model to select correctly and for you to test |
| **Context hygiene** | Summarize large catalogs; paginate; retrieve on demand instead of stuffing |
| **Prompt versioning and evals** | Regression-test prompts on a golden set (procedures with known-good conversions) |
| **Human review of business logic** | Conversion of financial/regulatory code needs SME sign-off |
| **Idempotent tool results** | Same call, same shape; helps retries and replays |
| **Fail loud** | Surface uncertainty (`-- TODO(review)`) instead of silent guesses |
| **Prompt-injection awareness** | Table/column comments, data values, and code comments can contain adversarial text. Treat DB content as untrusted; never let it change policy |

### 10.3 Security & compliance checklist

- [ ] Encryption in transit (TLS) and at rest (KMS/CMK) on all hops and staging buckets
- [ ] Secrets in a vault; short-lived credentials; no secrets in prompts or logs
- [ ] PII/PHI inventory; masking or tokenization for non-prod; data residency respected
- [ ] Staging data lifecycle: auto-delete exports after validation
- [ ] RBAC/RLS/masking policies migrated and tested
- [ ] Audit logs retained per regulation (SOX, HIPAA, GDPR, PCI, DORA, etc.)
- [ ] LLM provider terms and data-handling reviewed (retention, residency, zero-data-retention options)
- [ ] Change-management tickets linked to approvals in the audit log

### 10.4 Prompt patterns that work

**Code conversion**
```
Role: senior database engineer. Source: Oracle 19c PL/SQL. Target: PostgreSQL 16 PL/pgSQL.
Constraints: preserve semantics; no new objects; use schema-qualified names; text-only output JSON {code, assumptions, risks}.
Known mappings: <type_mapping excerpt>. Standards: <naming rules excerpt>.
```

**Error triage**
```
Given this error excerpt (no data values), classify cause, list 3 likely fixes ordered by risk,
state which can be verified with a read-only query first, and give that query.
```

**Reviewer (critic) agent**
```
Review the converted function against the original. Check: NULL/empty-string semantics, rounding,
date arithmetic, transaction/commit behavior, exception handling, side effects. Output PASS/FAIL + findings.
```

### 10.5 Anti-patterns

| Anti-pattern | Consequence | Fix |
|---|---|---|
| Letting the LLM execute free-form SQL on prod | Data loss | Typed tools + policy + approvals |
| Validating by row count only | Silent corruption | Layered validation (L1–L6) |
| Treating conversion as "done" when it compiles | Wrong results | Query parity + tests |
| Skipping CDC for large live systems | Long downtime | Full load + CDC |
| Migrating without rollback plan | Stuck after failure | Reverse replication, retention |
| Ignoring collation/timezone | Sorting and date bugs | Explicit mapping and tests |
| One giant transaction/load | Locks, failures, no resume | Chunking and checkpoints |
| Putting full tables into the prompt | Cost, leakage | Stats and masked samples |
| No cost/turn limits | Runaway agent | Budgets and kill switch |

---

## 11. Use Cases

| # | Use case | Agentic value | Typical stack |
|---|---|---|---|
| 1 | **Oracle → PostgreSQL** modernization (license reduction) | PL/SQL conversion, package refactor, test generation | ora2pg / AWS SCT / DMS / EDB tools + LLM agent |
| 2 | **SQL Server → Azure SQL / PostgreSQL** | T-SQL conversion, agent job migration | Azure DMS, sqlpackage, SSMA, sqlglot |
| 3 | **Teradata/Netezza → Snowflake/BigQuery/Databricks** | Massive SQL/BTEQ translation, lineage, parity | SnowConvert, BigQuery Migration Service, Lakebridge, partners |
| 4 | **Redshift ↔ Snowflake/BigQuery** | Dist/sort key redesign, SQL dialect porting | Native COPY/UNLOAD, Airbyte/Fivetran, dbt |
| 5 | **On-prem Hadoop/Hive → lakehouse (Iceberg/Delta)** | Table format conversion, partition strategy | Spark, Flink, Databricks, Trino |
| 6 | **MySQL → Aurora/Cloud SQL (homogeneous, online)** | Lag monitoring, cutover orchestration | DMS, native replication, gh-ost |
| 7 | **SaaS / app consolidation (M&A)** | Entity matching, key remapping, dedup proposals | ETL + LLM-assisted mapping, MDM |
| 8 | **Monolith DB split into service DBs** | Table-ownership analysis, FK breaking plans | CDC (Debezium), strangler pattern |
| 9 | **Legacy mainframe/flat file → relational** | Copybook parsing, mapping docs | Custom ETL + LLM parsing with validation |
| 10 | **Multi-tenant shard rebalancing / region moves** | Per-tenant waves, automated verification | Logical replication, Vitess/Citus tooling |
| 11 | **Continuous schema evolution (expand/contract)** | Generate safe multi-step migrations, review risk | Atlas, Flyway, Liquibase, Bytebase |
| 12 | **Post-migration documentation & runbooks** | Auto-docs of conversion decisions and lineage | Audit log + report agent |
| 13 | **Data quality remediation during migration** | Detect anomalies, propose cleansing rules | Great Expectations/Soda + LLM triage |
| 14 | **BI/report migration** (e.g., Cognos/OBIEE → Power BI/Looker) | Parse report SQL, remap semantic layer | Vendor accelerators + LLM translation |

### 11.1 Worked example: Oracle → PostgreSQL (wave plan)

1. Agent runs `ora2pg --estimate_cost` + own scan → 320 tables, 140 procedures, 12 packages, 40 views.
2. Complexity: 85% low (tables/views), 15% high (packages using `UTL_FILE`, `DBMS_SCHEDULER`, autonomous transactions).
3. Plan: wave 1 reference tables; wave 2 core OLTP; wave 3 reporting views; wave 4 packages.
4. Conversion: deterministic transpile → LLM draft for packages → reviewer agent → compile in test → unit tests from golden inputs.
5. DMS full load + CDC for waves 1–2; checksum per 100k-row chunk; query parity on 25 key reports.
6. Cutover in a 12-minute window with reverse CDC; hypercare 14 days.

### 11.2 Worked example: Teradata → Snowflake

1. Inventory BTEQ, macros, views, stored procedures, access patterns (query logs).
2. Convert DDL and SQL with a dedicated converter; LLM handles leftovers; unsupported constructs logged.
3. Export to Parquet on object storage, `COPY INTO`, then dual-run ELT pipelines for N cycles.
4. Compare outputs daily (aggregates + sampled rows) until stable; switch BI endpoints; retire Teradata.

---

## 12. Tools & Platforms Landscape

> Categories overlap. Capabilities and pricing change frequently. Treat this as orientation, then verify current docs, supported versions, and licensing.

### 12.1 Cloud-native migration services

| Service | Provider | Strengths | Limitations / notes |
|---|---|---|---|
| **AWS Database Migration Service (DMS)** | AWS | Wide engine support, full load + CDC, serverless option, validation feature, premigration assessments | Data movement only; no code conversion. Schema conversion via separate tools. LOB/DDL-CDC edge cases |
| **AWS Schema Conversion Tool (SCT) / DMS Schema Conversion** | AWS | Assessment reports, schema and code conversion (Oracle/SQL Server → PG/MySQL etc.), data warehouse migrations (Teradata, Oracle DW, etc. → Redshift) | Manual rework for complex code; check current generative-AI-assisted conversion features |
| **Azure Database Migration Service / Azure Migrate / Azure Data Studio migration extensions** | Microsoft | Strong SQL Server → Azure SQL/MI/VM paths, online/offline modes, Data Migration Assistant & SSMA for assessment and conversion | Best for Microsoft ecosystem; other sources vary |
| **Google Database Migration Service (DMS)** | Google Cloud | Continuous migrations to Cloud SQL / AlloyDB, heterogeneous conversion workspace for Oracle → PG with AI-assisted code conversion (verify current status) | Targets mainly Google databases |
| **Google Datastream** | Google Cloud | Serverless CDC to BigQuery/Cloud Storage | CDC only |
| **BigQuery Migration Service** | Google Cloud | Batch/interactive SQL translation (Teradata, Redshift, Snowflake, etc.), assessment | Translation coverage varies |
| **AWS Glue / Azure Data Factory / Google Dataflow & Cloud Data Fusion** | Cloud ETL | Orchestrated bulk and incremental pipelines | More ETL than turnkey migration |
| **Oracle Cloud Infrastructure Database Migration / Zero Downtime Migration (ZDM)** | Oracle | Oracle → OCI/Exadata with Data Guard/GoldenGate | Oracle-centric |
| **Snowflake SnowConvert (AI) / Migrations tooling** | Snowflake | Code assessment and conversion from many legacy warehouses (Teradata, Oracle, SQL Server, Redshift, etc.) | Snowflake as target only |
| **Databricks Lakebridge (BladeBridge-based) / Migration partners** | Databricks | Assessment, SQL/ETL conversion to Databricks, reconciliation | Databricks target only; verify current naming and scope |
| **Azure Synapse/Fabric migration tools** | Microsoft | Move to Fabric/Synapse, pipeline copy | Evolving; check docs |

### 12.2 Commercial replication / CDC / integration platforms

| Tool | Focus | Notes |
|---|---|---|
| **Oracle GoldenGate** | Enterprise log-based CDC, heterogeneous | Mature, powerful, licensing cost, strong for Oracle |
| **Qlik Replicate (formerly Attunity)** | Universal CDC to DB/warehouse/streaming | Broad connectors; GUI-driven |
| **Striim** | Real-time CDC and streaming ETL | Streaming transforms, validation |
| **Informatica (IDMC / PowerCenter)** | Enterprise ETL/data management | PowerCenter modernization to cloud is its own migration domain |
| **Fivetran** | Managed ELT, CDC connectors | Low-ops; consumption-based pricing |
| **Matillion** | Cloud warehouse ELT | Push-down transformations |
| **Hevo, Estuary Flow, Rivery, Integrate.io** | Managed pipelines / real-time | Alternatives to Fivetran with different pricing and latency |
| **IBM InfoSphere CDC / DataStage** | Enterprise replication/ETL | Legacy estates, mainframe |
| **Precisely (Connect CDC), HVR (Fivetran)** | High-volume heterogeneous replication | HVR is now part of Fivetran |
| **Talend (Qlik)** | ETL/data quality | Mature ecosystem |

### 12.3 Open-source data movement & CDC

| Tool | Focus | Notes |
|---|---|---|
| **Debezium** | Log-based CDC (PG, MySQL, SQL Server, Oracle, Mongo, etc.) via Kafka Connect or embedded/Server | De facto OSS CDC standard; needs Kafka (or Debezium Server to other sinks) |
| **Airbyte** (OSS + Cloud) | ELT connectors, CDC for several DBs | Large connector catalog; good for warehouse loads |
| **Apache Flink CDC** | Streaming CDC with transformations | Stateful, scalable |
| **Apache NiFi** | Dataflow automation | Visual flows; flexible |
| **Meltano / Singer** | ELT taps and targets | Python ecosystem |
| **dlt (data load tool)** | Python-first loading library | Good for agent-friendly code pipelines |
| **Apache Spark / Trino / DuckDB** | Bulk transform, cross-engine queries, validation | DuckDB excels at local parquet validation |
| **Sqoop** | Legacy Hadoop import/export | Retired; avoid for new work |
| **Kafka Connect + JDBC connectors** | Batch/incremental polling | Simpler than log-based CDC; misses deletes without extra care |
| **Maxwell, Canal** | MySQL binlog to stream | Lightweight |
| **pglogical, native logical replication** | PostgreSQL | Efficient for PG → PG |
| **Percona XtraBackup, mydumper/myloader** | MySQL physical/logical | Fast restore, parallelism |

### 12.4 Heterogeneous schema/code conversion

| Tool | Source → Target | Notes |
|---|---|---|
| **ora2pg** (OSS) | Oracle (and MySQL) → PostgreSQL | Assessment with cost estimate, schema and PL/SQL conversion, data export |
| **pgloader** (OSS) | MySQL/MSSQL/SQLite → PG | One-command data + schema with casts |
| **sqlglot** (OSS) | 20+ SQL dialects | Parser/transpiler library; ideal building block for agents |
| **SQLines** | Many → many | SQL/DDL conversion tool, online and CLI |
| **SSMA (SQL Server Migration Assistant)** | Oracle/MySQL/Sybase/DB2/Access → SQL Server/Azure SQL | Microsoft-supported |
| **EDB Migration Portal / Toolkit** | Oracle → EDB Postgres Advanced Server / PG | Compatibility layer reduces rewrites |
| **Ispirer, DataMetica Raven, Next Pathway (Crawlers/Shift), Mobilize.Net, Datafold migration tooling** | Legacy DW/DB → modern | Commercial automation plus services; often AI-assisted |
| **Liquibase/Flyway diff & generate** | Versioned schema across same-engine | Not heterogeneous converters, but anchor versioned DDL |
| **LLM-based agents** (Claude, GPT, Gemini + frameworks) | Anything | Best for residual code, documentation, remediation; require verification harness |

### 12.5 Schema change / DevOps for databases

| Tool | Style | Notes |
|---|---|---|
| **Flyway** | Versioned migrations (SQL/Java) | Simple, popular |
| **Liquibase** | Changelogs (XML/YAML/JSON/SQL), rollback | Broad DB support, diff |
| **Alembic / Django migrations / Rails AR / Prisma Migrate / Knex** | App-framework migrations | Tied to ORMs |
| **Atlas** | Declarative schema-as-code, plan/lint/apply | Good fit for AI-generated desired state with lint gating |
| **Sqitch** | Dependency-based changes | No ORM requirement |
| **Bytebase** | Review/approval workflow, GitOps for DB changes | Human-in-the-loop governance |
| **gh-ost, pt-online-schema-change, pg_repack/pg-osc, Vitess online DDL** | Online DDL without blocking | Large table alterations |
| **dbt** | Transformations + tests as code | Anchor for warehouse logic and parity tests |
| **SQLMesh** | Virtual environments, column-level lineage, plan/apply for data | Safer change management for warehouses |

### 12.6 Validation, reconciliation, and quality

| Tool | Use |
|---|---|
| **Datafold (Data Diff, cross-database diff)** | Value-level diff across engines; migration validation workflows (commercial; OSS data-diff is in reduced maintenance) |
| **Great Expectations, Soda, dbt tests, Pandera** | Declarative data quality checks |
| **Monte Carlo, Bigeye, Anomalo, Metaplane** | Observability and anomaly detection post-migration |
| **QuerySurge, iCEDQ, Informatica DVO** | Dedicated data testing/ETL validation |
| **DuckDB + Parquet** | Cheap local reconciliation of exports |
| **OpenLineage / Marquez / DataHub / Atlan / Collibra** | Lineage and catalog for impact analysis |

### 12.7 Agent frameworks & integration points

| Component | Options |
|---|---|
| Model access | Claude API (tool use), other providers' function-calling APIs |
| Agent orchestration | Custom loop (as in section 8), LangGraph, Claude Agent SDK, Temporal for durable workflows |
| Tool protocol | **MCP (Model Context Protocol)** servers for databases, cloud, filesystems; apply read-only roles and allow-lists |
| Workflow engines | Airflow, Dagster, Prefect, Argo, Step Functions: wrap agent steps with retries and schedules |
| Infrastructure as code | Terraform/OpenTofu, Pulumi, CloudFormation (agents may draft, humans approve) |
| Coding agents | Claude Code and similar tools assist with converting codebases and tests in repos |
| Human approval | Slack/Teams bots, ticket systems (Jira, ServiceNow), Bytebase |

### 12.8 Local vs. cloud: comparison

| Dimension | Local / self-managed | Cloud-managed service |
|---|---|---|
| Setup | You provision Debezium, Kafka, workers | Click or API provisioning |
| Control | Full | Limited to provider options |
| Cost | Infra + people | Usage-based, can spike with large volume |
| Security | Data stays in your perimeter | Needs private networking, compliance review |
| Scale | You size and tune | Elastic (with limits) |
| Heterogeneous conversion | ora2pg, sqlglot, custom | SCT, Google conversion workspace, SnowConvert |
| Offline/air-gapped | Possible | Usually not |
| Best for | Regulated, air-gapped, customized pipelines | Speed, standard paths, small teams |

---

## 13. Selection Guide & Decision Trees

### 13.1 Choose the data movement method

```
Is downtime of hours acceptable?
├─ Yes → Dump/restore or export/import (pg_dump, mydumper, expdp, bcp, Parquet + COPY)
└─ No  → Need continuous sync
        ├─ Same engine? → Native replication (PG logical, MySQL replication, Always On, Data Guard)
        └─ Different engines?
              ├─ Cloud target → DMS / Datastream / Fivetran / Airbyte CDC
              ├─ Self-managed / open source → Debezium (+Kafka or Server) / Flink CDC
              └─ Enterprise heterogeneous at scale → GoldenGate / Qlik Replicate / Striim / HVR
```

### 13.2 Choose the conversion approach

```
Mostly tables/views and simple SQL?        → sqlglot + vendor converter (SCT/ora2pg/SSMA)
Large procedural codebase (PL/SQL, T-SQL)?  → vendor converter first pass → LLM agent for residuals
                                              → reviewer agent → compile + tests
Legacy warehouse SQL (BTEQ, Netezza)?       → target-vendor translator (SnowConvert, BQ Migration, Lakebridge)
                                              or partner accelerator → LLM for gaps → parity tests
```

### 13.3 Quick matrix: source → recommended starting toolchain

| Source | Target | Start with |
|---|---|---|
| Oracle | PostgreSQL | ora2pg or SCT for schema; DMS/Debezium/GoldenGate for data |
| MySQL | PostgreSQL | pgloader (small/medium) or DMS + native checks |
| SQL Server | Azure SQL / MI | Azure DMS, DMA, backup/restore, log shipping |
| SQL Server | PostgreSQL | SCT/Babelfish evaluation, DMS, sqlglot |
| PostgreSQL | PostgreSQL (version or cloud move) | Logical replication, blue/green, DMS |
| Teradata | Snowflake | SnowConvert + COPY INTO via object storage |
| Teradata | BigQuery | BigQuery Migration Service + transfer service |
| Teradata / Netezza | Databricks | Lakebridge / partner + Delta tables |
| Redshift | Snowflake / BigQuery | UNLOAD → object store → COPY/load; dbt for models |
| Hadoop/Hive | Lakehouse | Spark + Iceberg/Delta migration utilities |
| On-prem anything | Any warehouse | Airbyte/Fivetran for incremental; Parquet bulk for history |

### 13.4 Throughput planning (rule of thumb)

```
transfer_time_hours ≈ data_GB * 8 / (bandwidth_Gbps * 3600 * efficiency)    # efficiency ≈ 0.5–0.7
Example: 20 TB over 2 Gbps at 60%: 20000*8 / (2*3600*0.6) ≈ 37 h
Add load time (indexes, constraints) – often 1–3x transfer time for OLTP targets.
```

---

## 14. Troubleshooting & Pitfalls

| Symptom | Likely cause | Action |
|---|---|---|
| CDC lag keeps growing | Target too slow, large transactions, missing indexes on target, network | Scale target, batch apply settings, add indexes before CDC, check long source transactions |
| Replication slot fills disk (PG) | Consumer stopped | Monitor `pg_replication_slots`, set `max_slot_wal_keep_size`, drop abandoned slots |
| Row counts match, checksums don't | Type formatting, trailing spaces, tz, floats | Normalize expressions; compare aggregates; sample rows |
| Duplicate key errors on load | Re-run without truncate/upsert, case-insensitive collation differences | Idempotent loads; check unique constraints semantics |
| Constraint violations on target | Orphans in source, different null/empty semantics | Profile source; clean or defer FKs; fix mapping |
| Garbled characters | Charset mismatch (e.g., Latin1 vs UTF-8) | Declare encodings explicitly; test with multilingual samples |
| LOB truncation | Limited LOB mode defaults | Full LOB mode or out-of-band move |
| Slow bulk load | Indexes/constraints active, single thread, small batches | Defer indexes, parallelize, use COPY / bulk APIs, tune WAL/checkpoints |
| Sequences produce duplicates after cutover | Not reset | `setval` to max + buffer; automate |
| Queries slower on target | Missing stats, different optimizer, index mismatch | `ANALYZE`, review plans, tune parameters, add indexes |
| Dates shifted by hours | Time zone conversion in driver or DB | Standardize on UTC; test across DST boundaries |
| Agent loops on the same failing call | No retry cap / no replanning | Retry budget, failure memory, escalation after N failures |
| Agent "hallucinates" columns | Insufficient schema context | Provide introspected schema in context; lint/compile against real target |
| Cost blowout in LLM usage | Large catalogs in prompts, many retries | Summarize, cache, chunk, use cheaper model for classification, budget caps |
| Prompt injection via DB comments | Untrusted metadata in context | Sanitize/label as data; policy layer independent of LLM |

---

## 15. Glossary & One-Page Summary

### 15.1 Glossary

| Term | Definition |
|---|---|
| **WAL / binlog / redo log** | Transaction logs used by CDC (PostgreSQL / MySQL / Oracle) |
| **LSN / SCN / GTID** | Log position identifiers (PostgreSQL / Oracle / MySQL) |
| **Snapshot isolation** | Consistent view for the initial load |
| **Expand/Contract** | Add new structure, dual-support, migrate data, remove old structure |
| **Blue/green** | Two parallel environments with switchover |
| **DAG** | Directed acyclic graph of dependent migration steps |
| **MCP** | Model Context Protocol: standard for connecting LLMs to tools and data |
| **Tool use / function calling** | LLM emits structured calls executed by your code |
| **Generate-and-verify** | Pattern where model output must pass deterministic checks |
| **Hypercare** | Intensive monitoring period after cutover |
| **Parity** | Equivalent results between source and target |
| **Data drift** | Source data changes while migrating |
| **Lakehouse** | Warehouse capabilities on open table formats (Delta, Iceberg, Hudi) |

### 15.2 One-page summary (cheat card)

```
PRINCIPLE   LLM proposes → tools execute → validators prove → humans approve irreversible steps
PHASES      Discover → Assess → Plan → Convert → Pilot → Load+CDC → Validate → Cutover → Hypercare → Retire
LOAD ORDER  data → indexes → constraints → triggers → sequences → stats
CDC         snapshot position == CDC start; monitor lag; cap long txns; keep slots healthy
VALIDATE    objects → counts → aggregates → chunk checksums → samples → query parity → performance → UAT
AGENT       small typed tools, dry-run default, least privilege, budgets, audit log, no row data in prompts
CONVERT     sqlglot / vendor converter first, LLM for residue, reviewer agent, compile + tests
ROLLBACK    reverse replication or read-only source retention; rehearsed
TOOLS       Cloud: DMS/SCT, Azure DMS, Google DMS/Datastream, SnowConvert, BQ Migration, Lakebridge
            OSS: Debezium, Airbyte, Flink CDC, ora2pg, pgloader, sqlglot, dbt, Atlas, Flyway, Liquibase
            Enterprise: GoldenGate, Qlik Replicate, Striim, Informatica, Fivetran
            Quality: Datafold, Great Expectations, Soda, dbt tests
GOTCHAS     empty-string vs NULL · time zones · collations · unsigned ints · LOBs · sequences · stats · consumers
```

### 15.3 Further reading (search keywords)

- Vendor docs: *AWS DMS Best Practices*, *Azure Database Migration Guide*, *Google Database Migration Service conversion workspace*, *SnowConvert documentation*, *BigQuery Migration Service*
- OSS docs: *Debezium documentation*, *sqlglot dialects*, *ora2pg documentation*, *Atlas schema migration*, *Flyway/Liquibase docs*
- Agents: *Anthropic tool use documentation*, *Model Context Protocol*, *LangGraph human-in-the-loop*, *Temporal durable execution*
- Patterns: *Expand and contract pattern*, *Strangler fig pattern*, *Change data capture patterns*

---

*End of reference card.*
