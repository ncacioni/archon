Design architecture and produce formal specifications for a feature or system.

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
node .archon/runtime/config-loader.js resolve-all architect spec-writer security --output .claude/scratchpad/agent-map.json
```

Read `.claude/scratchpad/agent-map.json` for ALL subsequent phases. When a phase says "spawn the **X**", look up `agents["X"]` in the map and spawn using the listed `agents`, `strategy`, and `agents_dir`.

**Do NOT call resolve individually during later phases. The agent map is the single source of truth.**

### Phase 1: Architecture

Spawn the **architect** agent to produce an ADD (Architectural Design Document):

1. **Context & Problem Statement** — what are we solving and why
2. **Decision Drivers** — constraints, quality attributes, business requirements
3. **Considered Options** — 2-3 alternatives with trade-off analysis
4. **Decision Outcome** — chosen option with rationale
5. **Architecture Views** — C4 diagrams (Context, Container, Component)
6. **Data Model Overview** — high-level ERD
7. **API Contract Summary** — endpoints, auth, error strategy
8. **Security Considerations** — STRIDE summary for key components
9. **Deployment & Infrastructure** — how it runs
10. **Consequences** — positive, negative, risks

Return the complete ADD as your final message, then use the Write tool to persist it to `.claude/scratchpad/add.md`.

### Phase 2: Specifications

Spawn the **spec-writer** agent to produce formal specs based on the ADD:

- **API Specification** (OpenAPI 3.1) — if API involved
- **Database Schema** (SQL DDL) — if data storage involved
- **Domain Model** (Mermaid class diagram) — for domain logic
- **State Machines** (Mermaid stateDiagram) — for stateful workflows
- **UI Wireframes** — if frontend involved
- **Environment Config** — required variables and secrets

Return the complete spec as your final message, then use the Write tool to persist it to `.claude/scratchpad/spec.md`.

### Phase 3: Security Review

Spawn the **security** agent to review the ADD and specs:
- STRIDE on proposed architecture
- Veto trigger check
- Advisory findings

**If blockers found → flag and revise ADD/specs before marking complete.**

Return the complete security review as your final message, then use the Write tool to persist it to `.claude/scratchpad/security-review.md`.

## Progress Reporting

After each phase completes, report a concise status update to the user:

- **Phase 1**: Present ADD summary (problem, options considered, recommended decision, key architecture views)
- **Phase 2**: Report specs produced (which artifacts, key contracts, notable decisions)
- **Phase 3**: Report security review results (blockers, advisories, revisions needed)

## Rules

- ADD is the primary artifact — it captures the WHY, not just the WHAT
- Specs define contracts, not implementations
- Every endpoint needs auth, error handling, and validation defined
- Present options with trade-offs — let the user make final decisions on significant choices
- Security review happens before design is considered final
