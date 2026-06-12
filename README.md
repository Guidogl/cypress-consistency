# cypress-consistency

[![skills.sh](https://skills.sh/b/guidogl/cypress-consistency)](https://skills.sh/guidogl/cypress-consistency)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE.txt)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)
[![Cypress](https://img.shields.io/badge/Cypress-12%2B-17202C?logo=cypress&logoColor=white)](https://www.cypress.io)

An agent skill that makes generated cypress code consistent: one canonical, modern idiom set
instead of a mix of legacy and current APIs.

## What it does

Cypress is stable, but generated tests fight its command-queue model: assigning `cy.get` results to variables, `cy.wait(3000)` hard sleeps, the removed `cy.route`/`cy.server`, async/await around commands. This skill pins the canonical idioms — chained commands, aliased intercepts, `cy.session` login caching, data-cy selectors — and catalogs the anti-patterns that make suites flaky.

## Install

**skills.sh**

```bash
npx skills add guidogl/cypress-consistency
```

**Claude Code plugin marketplace**

```
/plugin marketplace add guidogl/cypress-consistency
```

## Contents

- `SKILL.md` — the skill instructions: canonical idioms, pitfalls, version notes, workflow.
- `references/cypress-patterns.md` — deep reference: legacy→modern migration map and
  expanded per-topic patterns, gotchas, and code examples.

## License

Apache-2.0 — see [`LICENSE.txt`](./LICENSE.txt).
