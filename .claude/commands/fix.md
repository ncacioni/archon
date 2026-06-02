Analyze and fix a bug, then verify with regression tests.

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
node .archon/runtime/config-loader.js resolve-all builder qa --output .claude/scratchpad/agent-map.json
```

Read `.claude/scratchpad/agent-map.json` for ALL subsequent phases. When a phase says "spawn the **X**", look up `agents["X"]` in the map and spawn using the listed `agents`, `strategy`, and `agents_dir`.

**Do NOT call resolve individually during later phases. The agent map is the single source of truth.**

### Phase 1: Analysis

Spawn the **builder** agent to:
- Reproduce or understand the bug from the description
- Trace the root cause through the codebase
- Identify affected code paths
- Check for related issues in nearby code

Return the complete analysis as your final message, then use the Write tool to persist it to `.claude/scratchpad/analysis.md`.

### Phase 2: Fix

The **builder** agent implements the fix:
- Apply minimal, targeted fix (no scope creep)
- Inline spec is sufficient — no formal spec needed for fixes
- Ensure fix is backward-compatible

Return a summary of the fix as your final message, then use the Write tool to persist the implementation log to `.claude/scratchpad/implementation-log.md`.

### Phase 3: Regression Testing

Spawn the **qa** agent to:
- Write/update tests that cover the bug scenario
- Verify the fix resolves the issue
- Run existing tests to check for regressions
- Confirm no architecture violations introduced

Return the complete QA review as your final message, then use the Write tool to persist it to `.claude/scratchpad/qa-review.md`.

## Progress Reporting

After each phase completes, report a concise status update to the user:

- **Phase 1**: Report root cause analysis (what's broken, where, why, affected code paths)
- **Phase 2**: Report what was changed (files modified, approach taken, key decisions)
- **Phase 3**: Report test results (tests added, all passing, regression check status)

## Rules

- Fix the root cause, not just the symptom
- Keep fixes minimal — don't refactor surrounding code
- Every fix must have a test that would have caught the bug
- If the fix reveals a deeper issue, flag it separately
