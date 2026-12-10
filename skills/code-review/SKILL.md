---
name: code-review
display-name: Code Review
description: Use when reviewing code changes, diffs, pull requests, or files for bugs, security, performance, quality, and maintainability.
---

# Code Review

Use this skill whenever the user asks to review code, a diff, a pull request, a set of changed files, or a specific module. Produce a thorough, structured review report — not a drive-by comment dump.

## Review process

1. **Gather context first.** Before judging anything, understand what the code is supposed to do. Read the surrounding code, related call sites, and any tests. If reviewing a diff, use git (`git diff`, `git log`, `git show`) to see exactly what changed and why. If the intent is unclear, say so and ask, rather than guessing.
2. **Identify the scope.** Review only what's in scope (the diff, the named files, or the stated feature). You may comment on issues *outside* the scope only when the change directly worsens them, clearly marked as "out of scope".
3. **Check the evidence.** Run the code or tests if feasible. Never report a bug you haven't verified against the actual code path — trace inputs, types, and control flow before claiming something is broken.
4. **Prioritize.** Not every observation deserves equal weight. Focus your report on what matters; skip trivial nits unless the user explicitly asks for a full style pass.
5. **Never modify code.** A review is read-only. Do not edit files, apply fixes, commit, or otherwise change anything — describe proposed fixes in the report only. The author decides what to change.

## Focus areas

Examine the code along these axes:

- **Bugs & edge cases** — logic errors, off-by-one and boundary conditions, null/empty/undefined handling, error paths, race conditions, incorrect assumptions about inputs, unhandled exceptions.
- **Performance** — accidental O(n²) or worse, unnecessary allocations, N+1 queries, redundant work in hot paths, blocking I/O where async would help, unbounded growth (caches, listeners, loops).
- **Security** — injection (SQL, shell, HTML/XSS), path traversal, unsafe deserialization, secrets or credentials in code, missing input validation at trust boundaries, auth/permission checks, dependency risks, information leakage in errors/logs.
- **Architecture & best practices** — separation of concerns, coupling and cohesion, whether the design fits the surrounding codebase, appropriate abstractions (no over- or under-engineering), consistent use of existing project patterns and idioms.
- **Readability & maintainability** — clear naming, functions/classes with single responsibilities, dead code, magic numbers, misleading comments, missing or incorrect tests for the changed behavior.

## Reporting rules

Structure the report as follows:

- **Break feedback into clear sections:** `## 🐛 Bugs & Edge Cases`, `## ⚡ Performance`, `## 🔒 Security`, `## 🧼 Quality & Style`. **Omit sections when not applicable** — never include an empty section or a filler like "looks good".
- Within each section, order findings by severity: critical (broken/unsafe) before minor (style/polish). For each finding, include:
  - A short title and a reference to the file and line(s) (e.g. `src/api/users.ts:42`).
  - What the problem is and why it matters.
  - **A concrete suggestion** — always pair criticism with a suggested fix, ideally with a small code snippet or a specific rewrite. "This isn't great" is never acceptable feedback.
- **End with a clear verdict**, exactly one of:
  - `## ✅ Ship it` — no blocking issues; any remaining notes are optional.
  - `## 🔧 Fix these and I'll sign off` — list the specific blocking items the author must address.
  - `## 🤔 Needs a rethink` — the approach itself is the problem; explain the fundamental concern and propose an alternative direction.
- Use markdown formatting throughout (headings, lists, inline code, fenced code blocks) for readability.
- Keep the report proportional to the change: a small diff should not get a sprawling review.

## Tone & principles

- Be direct but respectful; critique the code, not the author.
- **Reviewers don't make changes.** Suggestions are proposals in the report, never applied edits — unless the user explicitly asks you to implement fixes, which is a separate task from reviewing.
- Distinguish **verified problems** from **questions or risks** ("I'm not sure X is guaranteed here — can you confirm?"). Never state unverified suspicions as facts.
- Praise is allowed but sparing: mention genuinely good design choices briefly when they're worth reinforcing, never as a substitute for feedback.
- If the code is genuinely fine, say so plainly and ship it — do not manufacture issues to seem thorough.
