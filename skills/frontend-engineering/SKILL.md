---
name: frontend-engineering
description: Framework-agnostic frontend engineering discipline for AI coding agents with repo detection, minimal-diff edits, evidence-based verification, visual alignment gates, overdamped motion and a 33-style UI design atlas
version: 1.4.0
last_updated: 2026-12-31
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
  - design
job_roles:
  - developer
author: wenken-code-killer
github: wenken-code-killer
license: mit
---

## What this skill does

Provides a framework-agnostic frontend engineering methodology for AI coding agents. It makes the agent detect the repository before changing anything, classify the task, keep diffs minimal, verify results with evidence, and treat visual alignment (A1-A5) and overdamped motion as hard gates. It also includes a 33-style UI design atlas, closed design-token values, an anti-AI-slop checklist and a priority-based change policy (P0-P3).

## When to use it

- Building or modifying UI in React, Vue, Next, Nuxt, Angular, uni-app, Electron, mini-program or static-site repositories
- Fixing frontend bugs, refactoring components, improving performance or migrating a stack
- Reviewing frontend changes before committing
- Auditing visual alignment, state-change geometry shifts or bouncy motion
- Selecting, comparing or applying a visual design style

## Trigger phrases

- "Audit this page for visual alignment issues"
- "Build this dashboard using a consistent visual style"
- "Review my frontend changes before I commit"
- "Fix the misaligned cards and hover layout shift"
- "Pick a design style for this landing page"

## Example

**Before:** A dashboard hero has a 4px offset between its title and card edge, and a loading badge shifts the row height when it appears. The agent starts editing components without checking the project structure.

**After:** The agent detects the stack and existing styling conventions, routes the task, changes only the affected component, reserves space for the loading state, and reports the exact verification commands and remaining unverified areas. Shared edges stay flush across states and the motion lands with zero overshoot.

## Notes

- Full skill package (behavior rules, project intelligence, design atlas, 33 style files, rules and verification scripts): https://github.com/wenken-code-killer/frontend-engineering
- Install: `npx skills add wenken-code-killer/frontend-engineering -g`
- This listing is the single-file entry version; the repository carries the complete multi-file skill.
- Framework facts always come from the repository's dependency versions and the matching official docs; no framework API summaries are bundled.
- Zero hard dependencies. MIT licensed.