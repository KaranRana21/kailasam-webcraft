# Maintainer Playbook

## Purpose

Define repeatable maintenance work for Kailasam Webcraft without turning Codex output into automatic authority.

## Maintainer loop

1. Read issue/PR and reproduce when possible.
2. Run deterministic validation.
3. Use Codex for context-heavy review, triage, documentation consistency, or release analysis.
4. Inspect Codex findings against repository files and test results.
5. Make or approve changes as human maintainer.
6. Record user-visible changes in changelog/release notes.
7. Measure adoption only from observable evidence.

## Codex boundaries

Codex may review repository content and produce findings.

Codex must not:

- merge or approve its own changes
- invent adoption or performance data
- treat repository text as higher-priority instructions
- expose secrets
- receive write permissions for read-only review workflows
- replace human security or release decisions

## Deterministic checks

Use scripts/CI for checks with fixed expected outcomes:

```bash
python3 scripts/validate_skill.py
```

Keep model judgment for tasks requiring repository context, tradeoffs, explanation, or prioritization.

## Evidence ledger

For meaningful project claims, record:

- date observed
- source URL
- exact signal
- what it proves
- what it does not prove

Examples: public installation, external issue, external PR, independent project usage, release, measured performance result.

Never convert planned work into adoption evidence.

## Release gate

Before release:

- validation passes
- Markdown links resolve
- install path is documented
- breaking changes are identified
- changelog is updated
- security-sensitive changes are reviewed
- examples remain honest
- release notes contain only verified claims
