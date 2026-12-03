# Token-Efficient Codex Skill

<p>
  <img alt="Codex" src="https://img.shields.io/badge/Codex-Compatible-111827">
  <img alt="AI Skill" src="https://img.shields.io/badge/AI-Skill-2563EB">
  <img alt="Token Optimized" src="https://img.shields.io/badge/Token-Optimized-16A34A">
</p>

A concise Codex skill for reducing context and token usage during software engineering tasks.

## Highlights

- Searches only for relevant files and symbols
- Reads focused sections instead of entire files
- Makes small, coherent code changes
- Runs the narrowest useful test or validation
- Produces brief implementation reports
- Supports project work, MCP/API integration, testing, and debugging

## Installation

### Workspace installation

Copy the skill into your project:

```text
.agents/skills/token-efficient/SKILL.md
```

### Global installation

Copy the skill into your Codex user directory:

```text
~/.codex/skills/token-efficient/SKILL.md
```

## Repository Structure

```text
.
├── README.md
└── .agents/
    └── skills/
        └── token-efficient/
            └── SKILL.md
```

## Behavior

The skill follows a simple workflow:

1. Identify the exact target.
2. Search narrowly.
3. Read only relevant context.
4. Make a focused edit.
5. Run targeted validation.
6. Return a concise result.

## Example Result Format

```text
Changed:  Updated the authentication guard in src/auth.ts
Verified: npm test -- auth.guard.test.ts
Remaining: None
```

## Contributing

Contributions are welcome. Keep changes focused and preserve the skill's low-token philosophy.
