---
name: moltskin-browser
description: Compare the visible controls on a web page in two authorized Moltskin Browser test profiles and report exactly what changed.
version: 1.0.0
last_updated: 2026-12-16
compatible_agents:
  tested:
    - codex
  untested:
    - claude
    - copilot
    - vscode
    - cursor
categories:
  - testing
  - development
job_roles:
  - developer
author: Orlando Liu
github: yushui2022
license: mit
---

## What this skill does

Use [Moltskin Browser](https://github.com/yushui2022/Moltskin-Browser) to compare the same page in two local Chromium profiles. A tester can see which links, buttons and field labels differ between an owner and a member.

## When to use it

Use this for a read-only comparison of two roles or locales in an application the user is authorized to test. Moltskin is a browser with isolated profiles and configurable browser fingerprints. This task only needs the ordinary page snapshot feature.

## Trigger phrases

- "Compare the workspace navigation as an owner and a member."
- "Check which settings are visible to these two test users in Moltskin."

## Procedure

1. Confirm the target URL, two existing test profile names, and the specific part of the UI to compare. The desktop app needs to be running. Use the [upstream CLI guide](https://github.com/yushui2022/Moltskin-Browser/blob/main/skills/moltskin-browser/SKILL.md) for installation.
2. Check the connection with `moltskin-browser status`. Use only the profiles the user named. Leave any login or verification to the user.
3. For each role, open the requested page in its profile and read the visible controls. Use the same page and viewport for both checks. For an already opened page, select its tab without reloading it. Check the exact profile name in the desktop app before running the example. An unknown name may create a new profile. If `moltskin-browser run --help` lists `--no-create`, add that flag to stop on a misspelling. The PyPI 1.0.4 CLI uses the command shown below.

   ```sh
   moltskin-browser run --profile "PROFILE_NAME" <<'PY'
   open_or_reuse_tab("https://your-test-site.example/settings")
   log(snapshot_text(max_elements=60, include_text=False))
   PY
   ```

4. Check the page title and make sure each view has finished loading. Expand the snapshot or scroll if the section is missing. Mark redirects, incomplete renders and sign-in screens as inconclusive.
5. Return a table of control labels, their visibility in each profile, and any ambiguity. Omit account identifiers and private field values. Do not click an action, submit a form, or infer server-side authorization from a missing control.

## Example

For a request to compare team navigation, a possible result is:

| Control | Owner | Member |
| --- | --- | --- |
| View members | Visible | Visible |
| Invite member | Visible | Not visible in the inspected panel |

## Notes

This is a UI comparison. Report which area was inspected and any pages that could not be compared. The [project documentation](https://github.com/yushui2022/Moltskin-Browser/blob/main/docs/API.md) covers the local browser interfaces.
