---
name: reviewing-code-core
description: Evidence-first code review for correctness bugs, AI-generated code smells, unsupported claims, unwired functionality, dependency hallucinations, and release-to-code mismatches.
---

# Reviewing Code Core

## Use this skill when
- reviewing a PR, diff, branch, or local changes
- auditing a repository for shipped bugs or hidden implementation gaps
- validating that release notes, changelog bullets, docs, and comments match what the code actually ships
- detecting LLM-generated code smells, fake abstractions, placeholders, and unwired functionality

## Review stance
Treat code as plausible until verified, not correct until disproven.
Treat docs, release notes, PR text, comments, docstrings, examples, and tests as claims or hints, not proof.

Never emit a defect without exact file and line support.
Never approve changes without stating what was checked.

## Workflow

### Phase 0 — Reconstruct intent
Extract intended behavior from diff, tests, docs, release notes, PR description, changed exports/routes/commands/config keys.
Convert prose and scattered signals into atomic obligations.

### Phase 1 — Summarize actual behavior
Independently summarize what the code actually does. Do not compare yet.

### Phase 2 — Compare obligations vs implementation
For each obligation: SUPPORTED | PARTIALLY_SUPPORTED | UNSUPPORTED | CONTRADICTED | STEALTH_CHANGE

### Phase 3 — Run the substance gate
Check for placeholders, TODOs, stubs, unwired functionality, fake wrappers, test theater, dead abstractions, claim theater.

### Phase 4 — Run AI-slop checks
Check for happy-path-only logic, off-by-one, stale APIs, context rot, generated duplication, requirement-conflicting plausible implementations.

### Phase 5 — Emit verdict
Use exact file/line evidence only. Classify severity first. Only then propose fixes.

## Severity rules
- CRITICAL — security/supply-chain issue, broken shipped feature, data-loss risk, unsupported shipped claim in production path, or missing auth/validation at critical boundary
- HIGH — real bug under normal conditions, stealth shipped behavior, materially unsupported docs/release claim, or serious test blind spot on critical behavior
- MEDIUM — bounded correctness or maintainability issue with plausible impact
- LOW — localized quality issue or drift
- INFO — useful note or coverage caveat

## Output format
VERDICT: APPROVED | REJECTED
RISK: CRITICAL | HIGH | MEDIUM | LOW
ISSUES:
- [severity] file:line — issue
FIXES:
- [priority order remediation]
