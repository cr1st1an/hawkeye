# 🦅 Hawkeye

A thorough, multi-pass code review pipeline that catches what linters miss.

Hawkeye runs **7 independent review passes** with different lenses, uses **majority voting** for confidence scoring, and accumulates **project-specific learnings** over time.

## What It Catches

- Logic bugs, off-by-one errors, inverted conditions
- Edge cases: empty inputs, unicode, large datasets, network failures
- Security: injection, auth bypasses, data exposure, SSRF
- Concurrency: race conditions, TOCTOU, deadlocks, double-processing
- Performance: N+1 queries, memory leaks, missing timeouts, unbounded loops
- API contract violations: breaking changes, status code misuse, missing validation
- Project-specific patterns via learnings file

## How It Works

### 7 Independent Passes

Each pass reads the full diff but focuses on one lens. Independence is key — findings from one pass don't influence another.

| Pass | Focus |
|------|-------|
| 1 | Logic & Correctness |
| 2 | Edge Cases & Error Handling |
| 3 | Security & Data Flow |
| 4 | Concurrency & State |
| 5 | Performance & Resource Management |
| 6 | API & Contract |
| 7 | Project Rules & Learnings |

### Majority Voting

After all passes complete:
- Found by 3+ passes → **HIGH confidence**
- Found by 2 passes → **MEDIUM confidence**
- Found by 1 pass → **LOW confidence** (still reported if severity is critical)

### Validator Pass

Every finding is challenged:
- Is this actually a bug, or a style preference?
- Does surrounding code already handle this?
- Would a senior engineer flag this, or roll their eyes?

False positives are aggressively filtered. Trust is earned by precision.

## Quick Start

### Review last commit
```bash
cd <repo> && git diff HEAD~1 > /tmp/diff.txt
```

### Review a branch
```bash
cd <repo> && git diff main..dev > /tmp/diff.txt
```

Then feed the diff to Hawkeye (see [Pipeline](#pipeline) for the full process).

## Report Format

```markdown
## Code Review: [context]

### Summary
[2-3 sentence overview]

### Findings

#### 🔴 Critical (must fix)
**[Title]** — Confidence: HIGH
File: `path/to/file` line XX
[Description + suggested fix]

#### 🟡 Warning (should fix)
...

#### 🔵 Info (consider)
...

### Clean Areas
[What looks good]
```

## Severity Levels

| Level | Criteria |
|---|---|
| 🔴 Critical | Will cause bugs in production, data loss, security vulnerability, or crash |
| 🟡 Warning | Could cause bugs under certain conditions, performance issue, or maintenance risk |
| 🔵 Info | Code smell, minor improvement, or unlikely edge case worth knowing |

## Project Rules

Add `REVIEW_RULES.md` to your repo root:

```markdown
# Review Rules

## Always check
- All DB queries must use parameterized bindings
- Cron handlers must be idempotent
- No hardcoded secrets

## Ignore
- Style-only issues (we use prettier)
```

## Learnings

Hawkeye gets smarter over time. After each review, add missed patterns to `LEARNINGS.md`:

```markdown
## [Date] - [Context]
**Found**: [What was found]
**Root cause**: [Why it happened]
**Pattern**: [Generalizable pattern to check for]
**Pass**: [Which pass should catch this]
```

Learnings are loaded in Pass 7 and checked against every future diff.

## Contributing

Hawkeye is open source. Contributions welcome:
- New review patterns
- Language-specific pass refinements
- Learnings from your projects
- Integration tools (GitHub Actions, CLI wrappers)

## License

MIT
