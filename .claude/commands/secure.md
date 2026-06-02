Perform a focused security audit on the codebase or specific components.

## Output Protocol

**MANDATORY**: You MUST output visible text to the user after completing each phase. This is not optional. The user must see real-time progress as the pipeline executes.

Between every phase:
1. Output a brief status update (3-5 lines) describing what was done, key decisions made, and issues found
2. If in plan mode, still output commentary — do not silently plan without explanation
3. Write artifacts to scratchpad AND summarize findings in visible text

**Silent execution is a bug.** If the user sees no output between agent spawns, the pipeline is broken.

## Input
$ARGUMENTS

If no specific scope provided, audit the entire project.

## Pipeline

### Pre-phase: Agent Resolution

Resolve all agents needed for this pipeline upfront.

Run:
```
node .archon/runtime/config-loader.js resolve-all security architect --output .claude/scratchpad/agent-map.json
```

Read `.claude/scratchpad/agent-map.json` for ALL subsequent phases. When a phase says "spawn the **X**", look up `agents["X"]` in the map and spawn using the listed `agents`, `strategy`, and `agents_dir`.

**Do NOT call resolve individually during later phases. The agent map is the single source of truth.**

### Phase 1: Security Audit

Spawn the **security** agent to perform a comprehensive review:

1. **STRIDE Threat Modeling** — for each component under review:
   - Spoofing: authentication weaknesses
   - Tampering: data integrity issues
   - Repudiation: missing audit trails
   - Information Disclosure: data leakage risks
   - Denial of Service: resource exhaustion
   - Elevation of Privilege: authorization gaps

2. **OWASP Top 10 Scan** — check for all categories

3. **Veto Trigger Scan**:
   - Secrets in code or committed config
   - Deprecated cryptography (MD5, SHA1 for security, DES, RC4)
   - Injection vulnerabilities (SQL, command, XSS)
   - Authentication/authorization bypass
   - Missing input validation at trust boundaries
   - Internal details in API error responses
   - HTTP instead of HTTPS
   - Excessive permissions

4. **Dependency Audit** — check for known CVEs in dependencies

Return the complete findings as your final message, then use the Write tool to persist them to `.claude/scratchpad/security-review.md`.

### Phase 2: Architecture Review (if structural issues found)

Spawn the **architect** agent to review:
- Trust boundaries and attack surface
- Data flow security (encryption in transit/at rest)
- Authentication/authorization architecture
- API security patterns

Return the complete architecture review as your final message, then use the Write tool to persist it to `.claude/scratchpad/add.md`.

### Phase 3: Remediation Plan

Consolidate all findings with:
- **BLOCKED** items (veto triggers — must fix immediately)
- **HIGH** (should fix within 7 days)
- **MEDIUM** (fix within 30 days)
- **LOW** (fix within 90 days)
- Concrete fix suggestions with code examples for each finding

## Progress Reporting

After each phase completes, report a concise status update to the user:

- **Phase 1**: Report audit findings (STRIDE results per component, OWASP checks, veto triggers found, dependency CVEs)
- **Phase 2**: Report architecture-level security concerns (if triggered)
- **Phase 3**: Present the full remediation plan — this IS the final output to the user

## Rules

- Veto triggers are non-negotiable blockers
- Be concrete: "Use bcrypt with cost factor 12" not "use a strong hashing algorithm"
- Provide code examples for fixes when possible
- Never suggest disabling security features for convenience
- Prioritize by exploitability and impact, not theoretical risk
