# ObsisMc Skills

A collection of [Agent Skills](https://agentskills.io) for Claude Code and other compatible AI tools.

**English | [简体中文](docs/README.zh-CN.md)**

## Install

Install skills from this repo with [`skills`](https://www.npmjs.com/package/skills):

```bash
npx skills@latest add ObsisMc/skills
```

This repository follows the [Agent Skills open standard](https://agentskills.io/specification). Skills in the `skills/` directory can be used with any compatible agent tool.

For Claude Code, all skills are configured with `disable-model-invocation: true`, so they can only be run through an explicit `/skill-name` command and are not invoked implicitly by the model.

## Plugins

| Plugin | Description |
|--------|-------------|
| `speckit` | A collection of useful agent skills |

## Skills

| Skill | Plugin | Invocation | Description |
|-------|--------|------------|-------------|
| [agent-dev-standards](skills/agent-dev-standards/SKILL.md) | - | Explicit only | Initialize or audit a project's AI-collaboration standards: a lean root AGENTS.md with a Definition of Done, per-module README contracts, docs for engineering practice / testing / decisions / postmortems, an optional roadmap whose states are checked against the decision records, CONTRIBUTING + PR template, CI with format / lint / typecheck / coverage / commit-convention / docs gates, and the verify scripts that enforce them — specified as contracts and implemented on whatever toolchain the repository already uses |
| [bug-postmortem](skills/bug-postmortem/SKILL.md) | - | Explicit only | Write a code-level postmortem for a bug that escaped into production — why every safety net missed it, and what guardrail makes the same bug class fail loudly next time |
| [bugfix-refine](skills/bugfix-refine/SKILL.md) | speckit | Explicit only | Fix bugs and refine code quality in a speckit-managed project |
| [gh-daily-work-journal](skills/gh-daily-work-journal/SKILL.md) | - | Explicit only | Generate or revise a linked Chinese work journal from GitHub activity and existing diaries. Group related projects, retain independently valuable work, and explain each item from its context with reusable lessons when supported. |
| [ledger-reconcile](skills/ledger-reconcile/SKILL.md) | - | Explicit only | Reconcile bank/card statements with payment-facade exports (WeChat Pay, Alipay, PayPal, etc.) into a single deduplicated transaction ledger that highlights rows needing review in Excel |
| [uml-code-atlas](skills/uml-code-atlas/SKILL.md) | - | Explicit only | Produce a Mermaid UML architecture atlas (layering, data model, call chains, data flow, state machines, failure-mode analysis) for a codebase, PR, or design proposal |

## Credits

- [bug-postmortem](skills/bug-postmortem/SKILL.md) — the methodology is adapted from the postmortem practice in [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) (`docs/postmortem/`, `docs/AGENTS.md`, `docs/testing.md`), by way of [runoob's Chinese walkthrough](https://www.runoob.com/deepseek-harness/deeseek-harness-postmortem.html) of the same material. The skill is an independent rewrite: generalized away from that project's stack and language, and self-contained.

## Maintaining this repo

When adding, modifying, or removing a skill, the corresponding entry in the Skills table above **and** in the [Chinese README](docs/README.zh-CN.md) must be added, updated, or removed in the same change. See [AGENTS.md](AGENTS.md) for the enforced rule.

## License

Apache-2.0
