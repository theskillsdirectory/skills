---
name: meta-prompt
description: Turn raw dictation or messy project notes into a prompt for another AI agent. Use when explicitly asked to rewrite a brief or turn feedback into an agent prompt.
version: 1.0.0
last_updated: 2026-12-10
compatible_agents:
  tested:
    - claude
  untested:
    - codex
    - copilot
    - cursor
    - vscode
categories:
  - productivity
  - writing
job_roles:
  - developer
  - writer
  - researcher
author: randomdori
github: randomdori
license: MIT
disable-model-invocation: true
---


Invoke with `/meta-prompt` in Claude Code. [Source and examples](https://github.com/randomdori/meta-prompt).

# Meta Prompt

Write a brief the working agent can act on. Do not do the work yourself.

## Workflow

1. Find the intended result and why it matters. Separate hard limits from optional ideas, examples, and thinking aloud. Preserve exact values and vivid phrasing. Follow explicit corrections over earlier wording.
2. Choose one mode per brief. Read only its reference. If two requests can run independently, give each its own brief rather than blending modes.
3. Write in the user's voice. For a fresh task, produce a standalone brief; for an existing session, point to relevant history or files instead of recapping them. Mark missing essentials as `[PLACEHOLDERS]`. Ask at most two questions, only if the answer would change the route.
4. Keep the requested deliverable and action verb. When the work needs evidence, specify a test, benchmark, held-out set, or cold reader. Give optional methods as seeds, not rules. Borrow at most one compatible move from another mode.

## Choose a mode

| Situation | Deciding signal | Mode |
| --- | --- | --- |
| New work | Success can be judged by outside evidence | [Discovery](references/discovery.md) |
| New work | A repeated task should serve a longer-lived outcome | [Altitude](references/altitude.md) |
| New work | Taste, feeling, or creative direction matter most | [Creative](references/creative.md) |
| Existing work | The last few turns are drifting | Course-correct, below |
| Existing work | One requirement or subsystem needs rethinking | [Redesign](references/redesign.md) |
| Existing work | The whole approach is in doubt | [Zoom-out](references/zoom-out.md) |

## Course-correct

Use 1–5 sentences. Say what to stop, what the user actually wants, and what to keep. For misalignment, ask the agent to restate the goal before editing. For shallow work, name one deeper source, method, or independent check. No recap or motivational closing.

## Output

- `Mode: <mode> • <short reason>`
- One fenced block containing only the paste-ready prompt for that brief.
- `To fill in:` only if there are placeholders or open choices worth resolving.

On “shorter,” “wilder,” “wrong mode,” or “full version,” revise the brief rather than starting the work.

Invoke with `/meta-prompt` in Claude Code. [Source and examples](https://github.com/randomdori/meta-prompt).
