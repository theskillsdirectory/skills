---
name: prove-it
description: Before claiming work is done, fixed, working or passing, run the smallest real check that could prove the claim wrong, show the evidence, and state exactly what was checked and what was not
version: 1.0.0
last_updated: 2026-11-29
compatible_agents:
  tested:
    - claude
    - cursor
    - codex
  untested:
    - copilot
    - vscode
categories:
  - testing
  - development
job_roles:
  - developer
author: DeadInternetStudios
github: DeadInternetStudios
license: MIT
---

## What this skill does

Prove-it is the habit of verifying before claiming. A claim without a check is a guess, and most bad "done" messages share one shape: the work probably is fine, and nobody can tell from the message whether it was ever tried. This skill takes two minutes and it is the whole difference between a claim you have to take on faith and evidence you can look at.

When it applies, the agent:

1. **Names the claim.** One sentence: what exactly is supposed to work now. "The login fix is in" is not a claim. "A user with a wrong password now sees the error message instead of a blank page" is.
2. **Picks the smallest check that could prove it wrong.** A test that fails without the change and passes with it, a build, running the thing itself, a screenshot for anything visual. Reading the code again is not a check.
3. **Runs it for real, after the last edit.** Shows the output, or a short summary that says where the full output lives. Never reports a result it did not see, and never reuses a result from before the last change.
4. **States the scope plainly.** "Checked X on Y" is honest. "The app works" from one passing test is not. If a formal check was used, it says whether it was exhaustive, bounded or sampled, and on what model.
5. **Says what is unverified.** If a check cannot run here, it names it, says why, and says what would settle it. An honest "not checked" beats a confident guess.

## When to use it

- Before saying done, fixed, works, passing or ready
- Before committing or opening a pull request
- When wrapping up any change, especially AI-generated changes, where confident "done" messages often arrive without anything having been run

## Trigger phrases

- "is it done"
- "did you actually test it"
- "ship it"
- "mark it complete"
- "the fix is in"

## How to choose the check

| Claim | Smallest real check |
|---|---|
| A bug is fixed | Reproduce the bug on the old code, then show it gone on the new code |
| Code changed | The failing-then-passing test, or the existing suite for that area |
| A build or config change | Run the build or the command the config controls |
| Something visual | A screenshot, actually looked at, not just taken |
| A refactor changed nothing | The same tests, same results, before and after |
| Words only (docs, copy) | Say so. The check is names, links and commands spelled right |
| Data or migration | Row counts or a spot check against the source, before and after |

If the smallest check is expensive (a full end-to-end suite), run the cheap one now and name the expensive one as unverified, with the command that would run it.

## Example

Bad:

> Fixed the login bug, should work now.

Nothing there is checkable: no test named, no output, no scope. "Should" is the tell.

Good:

> Fixed. The wrong-password case showed a blank page; the new test `test_wrong_password_shows_error` failed before the change and passes now. Full suite: 42 passed. The reset-password email is not checked, it needs a mail server this machine does not have.

## Notes

- End every report with one plain sentence: what was checked, on what, and what was not checked.
- Common mistakes: reporting tests from before the last change, a new test that would also pass on the broken code, screenshots taken but never looked at, checking only the happy path.
- This skill is vendored from the 100x Engineer Skill suite (upstream standalone version 0.2.0, MIT): https://github.com/DeadInternetStudios/100x-engineer-skill — it works on its own, no other files needed. The `version` above follows this directory's convention of starting submissions at 1.0.0.
