# Kailasam Webcraft

**Open-source design-engineering skill for websites that feel authored, not AI-templated.**

Kailasam Webcraft is Karan Rana's open-source design-engineering system for building premium, production-ready websites with deliberate art direction, interaction craft, responsive composition, accessibility, performance, security, SEO, and functional QA.

This is an [Agent Skill](https://agentskills.io/), not a site theme, component library, or guarantee of a particular design award. Works standalone; optional specialized design and GSAP skills can extend it.

## Install

Requires Node.js/npm for installer. Use agent supported by [Skills CLI](https://skills.sh/).

```bash
npx skills add KaranRana21/kailasam-webcraft --skill kailasam-webcraft
```

Repository and skill identifier are both **Kailasam Webcraft** (`kailasam-webcraft`).

**Migrating an existing installation:** install the new identifier using the command above. Check installed skills with `npx skills list`; remove your previous identifier with `npx skills remove <previous-skill-name>` only after backing up any local customizations. Update project prompts to use `kailasam-webcraft`.

No OpenAI key required to **install** this instruction-only skill.

**Compatibility note:** Installation is via external Skills CLI; instructions are agent-agnostic. Exact installation behavior depends on CLI version and available agent adapters. Other named companion skills are **not** bundled.

## Use

Start any new website or redesign with:

> Use the `kailasam-webcraft` skill. Inspect existing repository, real brand assets, audience, and business goals. Define a creative thesis and write `DESIGN.md`. Make static composition exceptional before adding motion. Reject generic landing-page patterns. Implement useful interaction states, accessibility, honest content, responsive art direction, and production QA.

Want complete fill-in brief? Copy [NEW-WEBSITE-PROMPT.md](NEW-WEBSITE-PROMPT.md).

## What changes in practice?

| Generic AI website | Kailasam Webcraft |
| --- | --- |
| Identical centered hero + gradient + feature cards | Layout emerges from brand, content, and audience |
| Animation on every scroll event | Motion earns its place through frequency and purpose |
| Desktop design shrunk for mobile | Mobile composition and image crops art-directed separately |
| Placeholder reviews and invented metrics | Verifiable copy and genuine proof only |
| Production as afterthought | Performance, accessibility, security, SEO, and functional QA |

## Workflow

1. **Recon:** read brief, codebase, real assets, integrations, constraints, references.
2. **Creative thesis:** audience, primary action, design dials, brand tension, anti-goals.
3. **Design doctrine:** write `DESIGN.md` for project-specific decisions.
4. **Static design:** content hierarchy, rhythm, typography, material, intentional mobile layout.
5. **Anti-template review:** delete generic composition and unearned decoration.
6. **Interaction:** hover, active, focus, keyboard, touch, selected, error/loading.
7. **Motion gate:** animate only when it improves feedback, spatial continuity, explanation, or rare delight.
8. **Production check:** accessibility, reduced motion, Core Web Vitals, security, SEO, real conversion journeys.
9. **Verify:** tests, live behavior if deployed, cleanup, and content honesty.

Read full rules in [SKILL.md](skills/kailasam-webcraft/SKILL.md).

## Included

```text
skills/kailasam-webcraft/
  SKILL.md
  ADVANCED-COMPONENT-INTEGRATION.md
NEW-WEBSITE-PROMPT.md
LICENSE
README.md
```

[Advanced Component Integration](skills/kailasam-webcraft/ADVANCED-COMPONENT-INTEGRATION.md) covers spatial galleries, GSAP timelines, Three.js/WebGL effects, and complex UI components, including keyboard, touch, reduced-motion, performance, and failure fallbacks.

## Example briefs

- **[Local business](examples/local-business.md):** real menu, reservation links, contact info, review integrity.
- **[Creative portfolio](examples/creative-portfolio.md):** distinctive spatial navigation, credible case studies, restrained motion.
- **[Product site](examples/product-site.md):** conversion-led clarity, accessible interactions, fast product journeys.

Examples are prompts and quality criteria, **not deployed client work or fabricated adoption evidence**.

## Optional companion skills

When present, skill coordinates `design-taste-frontend`, `emil-design-eng`, `find-animation-opportunities`, `animate`, `improve-animations`, `review-animations`, and applicable `gsap-*` skills. They are separate projects/tools; installation is optional and not implied.

## Validate

```bash
python3 scripts/validate_skill.py
```

Checks required files, agent-skill frontmatter, and local Markdown links. [GitHub Actions](.github/workflows/validate-skill.yml) runs validator on pushes and pull requests. Structural validation cannot prove visual quality; test generated websites separately.

## Codex-assisted maintenance

Kailasam Webcraft treats Codex as maintainer infrastructure, not marketing decoration.

Documented maintainer workflows cover:

- PR review against skill rules
- issue triage and reproduction summaries
- documentation consistency checks
- release-note preparation
- cross-agent compatibility checks
- security review when available

See [Codex Maintenance](docs/CODEX-MAINTENANCE.md).

Repository includes manually triggered, read-only Codex GitHub Action workflow. It requires repository configuration before use and never treats generated output as automatic maintainer approval.

## Maintainer operating model

See [Maintainer Playbook](docs/MAINTAINER-PLAYBOOK.md).

Core rule: deterministic checks stay in scripts/CI; context-heavy review stays with Codex; human maintainer owns final decisions.

## Roadmap and release process

- [Public installer/agent compatibility test](https://github.com/KaranRana21/kailasam-webcraft/issues/1)
- [Evidence-backed before/after website example](https://github.com/KaranRana21/kailasam-webcraft/issues/2)
- [Release checklist](docs/RELEASE-PROCESS.md)
- [Codex maintainer workflows](docs/CODEX-MAINTENANCE.md)
- [Honest adoption measurement](docs/ADOPTION.md)
- [Maintainer playbook](docs/MAINTAINER-PLAYBOOK.md)

No independent installation, widespread adoption, performance benchmark, endorsement, or OpenAI affiliation is claimed without evidence.

## Maintain and contribute

See [CONTRIBUTING.md](CONTRIBUTING.md) for changes, validation, and PR expectations. Report vulnerabilities via [SECURITY.md](SECURITY.md). Review releases/changelog for evolution.

**Quality gate:** *Would a strong designer call this authored, and would a strong engineer trust it in production?*

Maintainer: [KaranRana21](https://github.com/KaranRana21) · License: [MIT](LICENSE)
