---
name: slopbuster
description: Scores a repository for AI-written slop with 24 rules and 15 adapter presets, keeps the score in a baseline a change may not lower, and reports which of twelve quality capabilities an agent has proven.
version: 0.1.2
last_updated: 2026-12-17
compatible_agents:
  tested:
    - claude
  untested:
    - copilot
    - cursor
    - vscode
    - codex
categories:
  - development
  - code-quality
job_roles:
  - developer
  - reviewer
author: warsang
github: warsang
license: mit
---

## What this skill does

SlopBuster scores a repository from 0 to 100 for the failure modes AI-written code leaves behind, and keeps that number from sliding. The rules catch placeholder comments such as `// ... existing code ...`, comments that narrate a diff, inline suppressions (`eslint-disable`, `@ts-ignore`, `# noqa`), tests with no assertion, `.only` and `.skip`, empty catch blocks, swallowed promises, duplicated blocks, oversized files and functions, editor artifacts and literal credentials. Alongside them it runs adapter presets for the tools a project already has, including ESLint, Biome, `tsc`, `node --test`, Ruff, mypy, `go vet`, clippy, ShellCheck, Semgrep, gitleaks, actionlint, desloppify and Specular's findings file, and it accepts any command that prints `file:line: message` or exits non-zero.

Above the score sit twelve quality capabilities, each with an artifact and a command that proves it: planning, policy, tooling, contract, ontology, statechart, fuzz, mutation, dst, model, chaos and inventory. A capability counts as proven only when its artifacts exist and its check command exits zero, so an agent cannot report mutation testing as done without a mutation score to show for it.

## Triggers

Use this skill when the user asks to review AI-written or generated code, to add linting or a quality gate to a repository, to stop regressions in code quality, to set up mutation testing, property-based tests, statecharts, shared API contracts, deterministic simulation, chaos testing or TLA+ models, or when an agent is about to claim a quality step is finished without evidence.

## Install the tool

```bash
npm install --save-dev slopbuster
npx slopbuster init
```

`init` writes `slopbuster.config.json`, a CI workflow, `AGENTS.md` and an agent snippet. The tool has no runtime dependencies and no build step when run from a checkout.

## The commands

| Command | What it answers |
|---|---|
| `slopbuster check` | the full run: verdict, score, findings grouped by rule with the fix for each |
| `slopbuster check --no-adapters` | the built-in rules only, which needs no external tool |
| `slopbuster pipeline` | the twelve capabilities, each with its state and its check command |
| `slopbuster assurance` | the six deep risk lanes: evidence, waiver, debt or missing |
| `slopbuster doctor` | which tools are installed, which are a config file with no binary behind it |
| `slopbuster rules` | every rule id with its class, weight and default severity |

Exit codes are 0 for a pass, 1 for a failed check or a regression against the baseline, 2 for bad usage or bad config, and 3 when the tool could not run.

## Declaring a capability

```json
{
  "pipeline": {
    "required": ["tooling", "contract"],
    "tooling": {
      "evidence": ["eslint.config.mjs", "tsconfig.json"],
      "check": ["node", "scripts/check-tooling.mjs"]
    },
    "contract": {
      "evidence": ["contract/openapi.yaml"],
      "check": ["node", "scripts/check-contract.mjs"]
    },
    "mutation": {
      "debt": "Stryker is not installed yet, and the suite has never been measured against injected faults."
    }
  }
}
```

The states are `missing`, `scaffolded`, `proven`, `broken`, `waived` and `debt`. A required capability that is missing, scaffolded, broken or carried as debt fails the run.

## Rules of engagement

1. Fix the finding. Suppressing it fails the suppression rules, so the run gets redder.
2. Never edit `slopbuster.baseline.json` to make a run green. Re-baselining is a maintainer decision recorded with a reason.
3. Never delete or rename a failing test.
4. Report what could not be run. Every report ends with a **Not checked** list.

## The MCP server

```bash
npx -y slopbuster slopbuster-mcp
```

The server speaks JSON-RPC over stdio with the same engine as the CLI. Tools: `slop_pipeline`, `slop_check`, `slop_score`, `slop_rules`, `slop_explain` and `slop_assurance`.

## Links

- https://github.com/warsang/SlopBuster
- https://www.npmjs.com/package/slopbuster
- https://cyber.merovea.tech
