---
name: h0-tape
description: Edit, check, build, or debug Project H0 (Human Zero) Tape source and native H0 command-line programs. Use for .h0 files, the H0 compiler, and projects created from the H0 CLI starter.
version: 1.0.0
last_updated: 2026-12-07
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
  - testing
job_roles:
  - developer
author: Project H0
github: h0lang
twitter_x: ProjectH0Lang
license: apache-2.0
---

# Work with H0 Tape

## Find the native toolchain

Use the H0 version pinned by the project or its CI. From an extracted toolchain, use `./h0` on Linux x64 or `.\h0.cmd` in Windows PowerShell. If the toolchain directory is on PATH, use `h0`. Run the commands from the project directory with the appropriate executable path.

If the project has no compiler, use the [native release quickstart](https://github.com/h0lang/h0/blob/main/llms.txt) to choose the archive for the host, verify its SHA-256 digest, and run the bundled calendar. The [Linux x64 compiler image](https://github.com/h0lang/h0/pkgs/container/h0-compiler) is another option when Docker is available. The [release notes](https://github.com/h0lang/h0/releases/tag/v0.1.1) give Docker commands.

## Edit a program

1. Check the original file with `h0 check path/to/program.h0`. For an existing program, use `h0 guide path/to/program.h0` for the relevant native grammar and standard-library contracts. Use the same explicit target for guide, check, and build when cross-compiling (for example, `--target linux`).
2. Read the project's nearest instructions and follow its existing patterns. For native Tape grammar and layout, read [EDIT.md from the v0.1.1 release](https://github.com/h0lang/h0/blob/v0.1.1/EDIT.md). Read [CORE.md](https://github.com/h0lang/h0/blob/v0.1.1/CORE.md) when you need a compiler protocol or a standard-library contract.
3. Preserve UTF-8, significant tabs, and the order of Tape sections. Numeric calls resolve by section order, so moving a function can change unrelated calls. Check standard-library imports before adding a library operation. Use native examples for features that must compile with the released seed compiler.
4. Re-run the source check, build with `h0 build path/to/program.h0 -o path/to/output`, and verify the executable on its target platform. Use an `.exe` suffix on Windows. Run the project's focused tests when they exist. For [the CLI starter](https://github.com/h0lang/h0-cli-starter), pass the resulting binary to `tests/check_hash.py` using Python 3.

## Adapt a byte-view pattern

When implementing a loop over a shared byte view, start with the [checked byte-view patterns](references/byte-counters.md) for exact-byte counts, nonzero counts, ASCII digit ranges or a predicate-weighted byte sum. Match the view/scalar roles and the loop index lifetime before adapting the expression. Then check and test the resulting function on its target.

## Preserve source separators

`<TAB>` in the editing guide denotes a literal U+0009 TAB separator. Write the actual separator into `.h0` source. Before checking generated source, read the saved file and verify its significant separators; the TAB byte is `0x09`.

When a file-writing tool accepts a JSON string, use the JSON escape `\t` for a TAB. The tool's JSON decoder produces the separator in the saved file. Keep documentation notation in explanations and literal separators in executable Tape.

For failures, record the target, compiler version or release tag, command, exact diagnostic, and the smallest relevant source section. When a native source check passes, verify observable behavior separately by running the program.

## Trigger phrases

- "Use H0 Tape to build a native command-line program."
- "Check and debug this .h0 file while preserving its significant tabs."

## Provenance and tested scope

Adapted from Project H0's Apache-2.0 skill at revision `0f31d6aefd2cf18e2d3d463fb0114f40c70f966f`:
https://github.com/h0lang/h0/tree/0f31d6aefd2cf18e2d3d463fb0114f40c70f966f/skills/h0-tape

Codex was manually supplied this skill and its byte-view reference in a Windows x64 session on 2026-12-07. It checked and built the reference program, adapted an ASCII lowercase-byte counter, and verified four runtime cases plus a failing constant-zero control with the checksum-pinned v0.1.1 native r3 compiler. This was a check/build/run test by the current project AI assistant, not an independent forward test or an installation/autodiscovery test. The directory metadata adaptation does not establish Linux execution, other agent platforms, general coding accuracy or external adoption.

For the exact compiler pin, test inputs and commands, see [the native workflow check](references/codex-check-2026-12-07.md). The compiler and platform setup are separate prerequisites; the skill itself is instructions and references.
