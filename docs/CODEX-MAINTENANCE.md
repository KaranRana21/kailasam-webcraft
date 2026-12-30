# Codex-assisted OSS maintenance

Kailasam Webcraft is intentionally designed so Codex can reduce maintainer workload while keeping human ownership of decisions.

OpenAI's current Codex-for-OSS program looks for active open-source maintenance, including PR review, issue triage, release management, and ongoing responsibility. This repository therefore keeps Codex workflows concrete and reviewable rather than claiming hypothetical adoption.

## Current repository workflow

`AGENTS.md` defines maintainer rules and boundaries.

`.github/workflows/codex-maintenance.yml` provides a manually triggered, read-only Codex workflow for maintainer analysis. It is deliberately not enabled on arbitrary public pull requests.

## Intended uses

### PR review

Codex reviews proposed changes against:

- skill consistency
- correctness
- accessibility
- responsive behavior
- performance
- security
- content honesty
- documentation consistency

Human maintainer decides whether feedback is accepted.

### Issue triage

Codex can summarize reproducible installer, compatibility, or instruction-quality reports and propose minimal documentation/test changes.

Private logs and credentials must never enter prompts.

### Release stewardship

Codex can draft:

- changelog entries
- migration notes
- release checklists
- verification summaries

Human maintainer signs off before publication.

### Security

When Codex Security access is available, security review should be treated as separate from normal design review. Findings require human validation before remediation or disclosure.

## Why API credits would matter

API credits would let this project run repeatable maintainer workflows as public usage grows:

- review every eligible PR
- triage issue reports
- audit skill/docs consistency
- prepare releases
- validate security-sensitive changes
- reduce repetitive maintainer work

This is a maintainer-automation use case, not a claim that credits are currently available.

## Evidence policy

Only report observed:

- public PRs
- public issues
- releases
- independent installations
- public project references
- measured maintenance time
- measured workflow outcomes

Never convert planned workflows into adoption claims.
