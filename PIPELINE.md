# Pipeline Reference

Detailed instructions for each step of the Hawkeye review pipeline.

## Step 0: Context Gathering

Before reviewing, gather:
1. The diff itself
2. `REVIEW_RULES.md` in the repo root (project-specific rules)
3. `LEARNINGS.md` in the repo root (accumulated patterns)
4. Full file contents for any file with complex changes (not just diff hunks)

## Step 1: Parallel Review Passes

Run each pass independently. Each reads the FULL diff but focuses on one lens.
**Do NOT let findings from one pass influence another** — independence is key for majority voting.

### Pass 1 — Logic & Correctness
- Off-by-one errors
- Wrong variable used
- Inverted conditions
- Missing return statements
- Incorrect operator (`===` vs `==`, `&&` vs `||`)
- Null/undefined not handled
- Type coercion bugs
- Broken control flow (unreachable code, missing break)

### Pass 2 — Edge Cases & Error Handling
- What happens with empty input? null? undefined?
- What if the array has 0 items? 1 item? 10,000 items?
- What if the string is empty? Has unicode? Has special chars?
- What if the network call fails? Times out? Returns unexpected status?
- Are all error paths handled? Do they fail gracefully?
- Are try/catch blocks too broad or too narrow?
- What if the database query returns no rows?

### Pass 3 — Security & Data Flow
- Injection vulnerabilities (SQL, XSS, command injection, template injection)
- Authentication/authorization bypasses
- Sensitive data exposure (keys, tokens, PII in logs)
- Missing input validation/sanitization
- CORS misconfiguration
- Insecure cryptographic practices
- Path traversal
- SSRF possibilities
- Timing attacks

### Pass 4 — Concurrency & State
- Race conditions (especially in async/await, DB operations, cron handlers)
- TOCTOU (time-of-check to time-of-use) bugs
- Shared mutable state without synchronization
- Atomic operation assumptions that aren't actually atomic
- Double-processing (cron fires twice, webhook retries)
- Stale reads / dirty reads
- Deadlock potential

### Pass 5 — Performance & Resource Management
- N+1 queries
- Unbounded loops or recursion
- Missing pagination / limits
- Memory leaks (unclosed connections, growing arrays, event listener accumulation)
- Expensive operations inside loops
- Missing timeouts on external calls
- Unnecessary re-computation (could cache)
- Large payloads sent/received without streaming

### Pass 6 — API & Contract
- Does the change break existing callers?
- Are new parameters validated?
- Are error responses consistent with existing API patterns?
- Missing Content-Type headers
- HTTP method semantics violated
- Status code misuse (200 for errors, etc.)
- Breaking changes without versioning

### Pass 7 — Project Rules & Learnings
- Check against `REVIEW_RULES.md` in repo
- Check against `LEARNINGS.md` in repo
- Codebase-specific invariants
- Verify all previously learned patterns are not violated

## Step 2: Consolidation & Majority Voting

After all passes complete:
1. Group similar findings across passes (same issue found by different lenses)
2. Score each finding:
   - Found by 3+ passes → **HIGH confidence**
   - Found by 2 passes → **MEDIUM confidence**
   - Found by 1 pass → **LOW confidence** (still reported if severity is critical)
3. Merge duplicate descriptions into one clear finding

## Step 3: Validator Pass

For each finding, ask:
- Is this actually a bug, or a style preference?
- Does the surrounding code (not just the diff) already handle this?
- Is this a known limitation that's acceptable?
- Would a senior engineer flag this, or roll their eyes?

Remove findings that fail validation. Be aggressive — false positives erode trust.

## Step 4: Report

Output the report in the standard format (see README.md).

Include stats:
- Files reviewed
- Passes run
- Findings before validation
- Findings after validation
- False positive rate
