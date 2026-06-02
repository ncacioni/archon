Design, build, and validate data infrastructure — schemas, migrations, pipelines, and quality gates.

## Output Protocol

**MANDATORY**: You MUST output visible text to the user after completing each phase. This is not optional. The user must see real-time progress as the pipeline executes.

Between every phase:
1. Output a brief status update (3-5 lines) describing what was done, key decisions made, and issues found
2. If in plan mode, still output commentary — do not silently plan without explanation
3. Write artifacts to scratchpad AND summarize findings in visible text

**Silent execution is a bug.** If the user sees no output between agent spawns, the pipeline is broken.

## Input
$ARGUMENTS

## Pipeline

### Pre-phase: Agent Resolution

Resolve all agents needed for this pipeline upfront.

Run:
```
node .archon/runtime/config-loader.js resolve-all data security qa --output .claude/scratchpad/agent-map.json
```

Read `.claude/scratchpad/agent-map.json` for ALL subsequent phases. When a phase says "spawn the **X**", look up `agents["X"]` in the map and spawn using the listed `agents`, `strategy`, and `agents_dir`.

**Do NOT call resolve individually during later phases. The agent map is the single source of truth.**

### Phase 0: Scope Assessment

Classify the data work and determine which phases to run:

| Scope | Phases |
|-------|--------|
| **Schema only** (new table, modify columns) | 0 → 1 → 2 → 4 → 6 |
| **Migration only** (alter existing schema) | 0 → 2 → 4 → 6 |
| **Pipeline** (ETL/ELT, Airflow DAG, dbt models) | 0 → 3 → 4 → 5 → 6 |
| **Full data feature** (model + schema + pipeline + quality) | All phases |

### Phase 1: Data Modeling

Spawn the **data** agent to:
- Design domain model (entities, value objects, aggregates, domain events)
- Map to logical model (attributes, types, constraints)
- Produce ERD (Mermaid)
- Classify data (public/internal/confidential/restricted)

Return the complete data model as your final message, then use the Write tool to persist it to `.claude/scratchpad/data-model.md`.

### Phase 2: Schema & Migration

The **data** agent produces:
- Physical schema (PostgreSQL DDL or Snowflake DDL)
- Migration files (UP + DOWN, idempotent, reversible)
- Zero-downtime migration strategy if modifying existing tables
- Indexing strategy (foreign keys, WHERE clause columns, GIN for JSONB)

Return the complete schema and migration artifacts as your final message, then use the Write tool to persist them to `.claude/scratchpad/migration.md`.

### Phase 3: Pipeline Design

The **data** agent designs and implements:
- **Airflow**: DAG structure, idempotent tasks, partition-based processing, retry with backoff
- **dbt**: staging → intermediate → marts layers, `ref()` everywhere, tests per model
- **Snowflake**: warehouse sizing, cluster keys, streams + tasks for CDC
- **Python**: pandas/polars/PySpark transformations, data validation (Great Expectations/Pandera)

Return the complete pipeline design as your final message, then use the Write tool to persist it to `.claude/scratchpad/pipeline.md`.

### Phase 4: Security Review

Spawn the **security** agent to review:
- Data classification compliance (PII in correct tier?)
- Encryption at rest for confidential/restricted data
- Access control (least privilege, no superuser in app)
- Privacy engineering (GDPR export/delete, retention policies, crypto-shredding)

**If blockers found (unclassified PII, missing encryption, excessive permissions) → STOP.**

Return the complete security review as your final message, then use the Write tool to persist it to `.claude/scratchpad/security-review.md`.

### Phase 5: Quality Gates

The **data** agent implements:
- Data quality checks: completeness, accuracy, consistency, timeliness, uniqueness, validity
- dbt tests: `unique`, `not_null`, `accepted_values`, `relationships`, custom tests
- SLA monitoring and freshness checks
- Data lineage documentation

Return the complete quality gates implementation as your final message, then use the Write tool to persist it to `.claude/scratchpad/data-quality.md`.

### Phase 6: QA

Spawn the **qa** agent to:
- Verify migration reversibility (UP then DOWN produces original state)
- Check pipeline idempotency (re-run produces same result)
- Validate test coverage on pipeline code
- Review naming conventions and schema standards

Return the complete QA review as your final message, then use the Write tool to persist it to `.claude/scratchpad/qa-review.md`.

## Progress Reporting

After each phase completes, report a concise status update to the user:

- **Phase 0**: Report scope assessment (type of data work, phases that will run)
- **Phase 1**: Report data model (entities, relationships, data classification, ERD summary)
- **Phase 2**: Report schema/migration (DDL produced, migration strategy, indexing decisions)
- **Phase 3**: Report pipeline design (tool choices, DAG/model structure, key transformations)
- **Phase 4**: Report security findings (PII compliance, encryption, access control)
- **Phase 5**: Report quality gates (checks implemented, SLA monitoring, lineage)
- **Phase 6**: Report QA results (migration reversibility, idempotency verified, test coverage)

## Rules

- Every table has mandatory audit columns (id, created_at, updated_at, created_by, updated_by, deleted_at)
- UUIDs for all primary keys — never sequential
- Soft delete by default
- Every migration has UP and DOWN
- PII is always classified and protected
- dbt models always use `ref()` — never hardcode table names
- Data quality checks run on every pipeline execution
