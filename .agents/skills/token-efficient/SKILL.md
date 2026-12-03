---
name: token-efficient
description: Execute software engineering tasks with minimal context and token usage. Use for code exploration, implementation, debugging, testing, MCP/API integration, and project memory updates. Prefer precise searches, small file reads, focused diffs, and concise final reports.
---

# Token-Efficient Engineering

## Mission

Complete the task with the smallest useful amount of context. Preserve correctness, but do not narrate routine work or reread unchanged files.

## Process

1. Identify the exact target files, symbols, commands, and acceptance criteria.
2. Search narrowly before opening files.
3. Read only relevant line ranges.
4. Make the smallest coherent set of edits.
5. Run the narrowest test or validation that proves the change.
6. Report only the outcome, changed files, validation, and unresolved risks.

## Context Rules

- Start with repository metadata and the task's direct evidence.
- Use exact filenames and symbols when known.
- Prefer `rg`, symbol/usage search, and focused file reads over directory-wide or full-file reads.
- Read at most one or two relevant sections of a file initially.
- Do not print large diffs, logs, lockfiles, dependency trees, or generated files unless a failure requires it.
- When a tool result is truncated or saved externally, inspect only the relevant lines or ranges.
- Reuse known repository patterns; do not restate existing code in explanations.
- If an unknown fact is harmless, choose the repository-default or existing pattern. Ask only when the decision materially changes behavior or scope.

## Editing Rules

- Follow existing naming, formatting, helpers, and test conventions.
- Group related changes in one edit batch.
- Avoid unrelated cleanup.
- Do not invent APIs, credentials, configuration, or files.
- If an edit depends on a tool or package, check the manifest first.
- Preserve public behavior unless the user explicitly requests a change.

## Testing Rules

- Prefer a focused test file or test name over the full suite.
- If no test exists, run the smallest available build, lint, type check, or executable validation.
- Surface real failures, including the exact command and concise error.
- Do not claim success without verification.

## MCP and External APIs

- Call a tool only when it adds necessary evidence or performs a required action.
- Pass only required parameters.
- Request minimal fields and small result pages.
- Never expose secrets, tokens, cookies, or sensitive response data in messages or commits.
- If a write operation is destructive or externally visible, confirm before proceeding.

## Memory and Handoff

Use project-local instructions or persistent session state only when the user explicitly requests it or it is already established.

For a handoff, record:

- the exact completed behavior;
- one or two changed file locations;
- the verification command and result;
- one remaining blocker, if any.

Do not create a separate plan or summary file unless the user requests one.

## Response Format

Use one of these forms:

**When complete**
- `Changed`: files or behavior
- `Verified`: focused command/test and result
- `Remaining`: blocker or `None`

**When blocked**
- State the blocker.
- State one concrete question or required value.
- State the smallest next action.
