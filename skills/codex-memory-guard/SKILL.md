---
name: codex-memory-guard
description: Interpret Codex RAM and duplicate MCP process reports, then check whether Windows Auto Clean reduced working sets without disconnecting tools.
version: 1.0.0
last_updated: "2026-12-28"
compatible_agents:
  tested:
    - codex
  untested:
    - claude
    - copilot
    - cursor
    - vscode
categories:
  - development
  - devops
job_roles:
  - developer
  - devops-engineer
author: Codex Memory Guard contributors
github: DZRWorks
license: MIT
---

# Codex Memory Guard

Use this skill when a developer has several Codex chats open and wants to understand why local tools appear to use so much RAM. Work with aggregate numbers wherever possible. You can interpret an existing report without installing software. For live inspection, the [Codex Memory Guard plugin](https://github.com/DZRWorks/codex-memory-guard) includes a Python 3.11+ command-line tool. The directory copy of this skill contains instructions only.

## Trigger phrases

- “Why do I have so many MCP processes after opening several Codex chats?”
- “Did Auto Clean actually free the memory shown in this report?”
- “Check Codex memory usage without changing my settings.”

## Interpretation workflow

1. Identify the operating system and whether the report covers the entire Codex process tree, one MCP group or a single process. Keep Windows private working set separate from resident memory estimates on other systems.
2. If the user supplied aggregate JSON, read the process count, private working set, commit and duplicate group count. Duplicate groups may already be included in the process tree total. Never add the two counts together as separate memory costs.
3. For fresh local readings, use only the installed plugin bundle. Verify its manifest and bundled script. From that folder run `python scripts/codex_memory_guard.py audit --share`. If the runtime is missing, explain the missing prerequisite and link to the [native setup](https://github.com/DZRWorks/codex-memory-guard#native-codex-installation). Do not install or change settings without an explicit request.
4. If a Windows watcher is already running, inspect `python scripts/codex_memory_guard.py watch status --json` privately. Check that the last cycle belongs to the current watcher. Separate the last trim timestamp from the latest monitoring check. Never describe a cleanup preview as measured savings.
5. Report the before and after private working set in MiB for the same processes, the commit change and the system-wide available RAM change. State which values were not measured. For a tool already in use, prefer a harmless connectivity check the user requested. Never close an old tool based on age or low CPU alone.

## Example

In a [published three-session test](https://github.com/DZRWorks/codex-memory-guard/blob/v2.3.2/docs/benchmark.md), one Playwright process used 51.52 MiB of private working set before the trim and 14.03 MiB after reuse. That is a 37.49 MiB reduction for that one process. Its commit was unchanged during the trim. The first subsequent operation was slower. Do not extrapolate that result to every process or claim a corresponding system-wide gain.

## Safe output

Return a short finding, the scope of the measurement, one caveat and the next useful check. Avoid sharing paths, process IDs, command lines, configuration files, environment values or access credentials. A report with no comparable baseline supports a description of present usage only.

Source and license: [Codex Memory Guard](https://github.com/DZRWorks/codex-memory-guard), [MIT](https://github.com/DZRWorks/codex-memory-guard/blob/v2.3.2/LICENSE).
