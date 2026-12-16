---
name: no-comments
description: Spawn Anti-Yapper Inquisitor, purge accepted comment noise, and offer code encodings for real constraints.
disable-model-invocation: true
---

# No comments

## Scope

Caller's target files, diff, PR, or commit range; otherwise `git diff main` (or `git diff HEAD` on `main`).

## Steps

1. **Spawn clean-room `anti-yapper-inquisitor`** with only the target scope (do not restate its rules). Use a general-purpose model at medium effort unless the caller overrides it:
   - Claude Code: `Agent`/`Task` with `subagent_type: "clanker:anti-yapper-inquisitor"` (or `"anti-yapper-inquisitor"` locally).
   - Antigravity: `invoke_subagent` with `TypeName: "anti-yapper-inquisitor"`.
   - Copilot CLI: `task` targeting `anti-yapper-inquisitor`.
   - Fallback: read `agents/anti-yapper-inquisitor.md` and run an clean-room audit pass.

2. **Audit the battle report:**
   - If the subagent edited any files, revert and re-run Step 1 once naming the violation.
   - **`HERESY — PURGE`:** accept comment-only noise deletions; reject any edit touching executable code, leaving scope, or stripping directives (`// nolint`, `# noqa`, `@ts-expect-error`, etc.), legal/SPDX headers, or real invariants.
   - **`ENCODE IN CODE`:** keep idiomatic, behavior-preserving encodings (types, enums, `const`/`readonly`, visibility, asserts, tests) as proposals; demote contrived ones to surviving relics. Do not delete these comments or touch executable code yet.

3. **Apply accepted purges:** delete accepted `HERESY — PURGE` comments cleanly. No replacement filler; no executable-code edits.

4. **Report:** terse summary only:
   - Modified files and exact comment lines purged.
   - Proposed encodings (`path:line`, constraint, encoding) — ask which to apply (delete each comment only after encoding it).
   - Rejected flags (if any) and surviving relics.
