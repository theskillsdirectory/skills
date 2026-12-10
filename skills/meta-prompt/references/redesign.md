# Redesign mode

An existing project where a new requirement lands or one subsystem feels bolted-on/hacky. Scope is that change or part—if the *whole* project lost the plot, use `zoom-out`. Target: **60–150 words**.

## Core moves

1. **Restate goals first:** Have the agent read the relevant raw code/history and restate goals and problem in its own words before changing anything.
2. **Proportionate first-principles rule:** Don't bolt the change onto a broken assumption—redesign as if the requirement existed from day one. First-principles is permission to fix blocking structure, not a blanket order to rewrite healthy code when a clean targeted edit works.
3. **Option spread (when open):** Ask for 3–5 structurally distinct designs (including one that deletes/collapses abstractions), trade-offs, and the shortest clean migration path.
4. **Preservation boundary:** Name only the behaviors, interfaces, or tests that must hold.
5. **Match action to intent:** Wait for OK if the user wants a review/plan; carry through and verify behavior if they asked to just fix/refactor it.

**Closing line:** *"Don't settle for the safe patch—aim for the design that makes this whole area feel obvious in hindsight."*

## Anchors

> **First-principles pair:** Restate in your own words what you think my goals are and what the problem I'm trying to solve is. Redesign from first principles. When integrating a change, don't bolt it onto the existing design. Redesign as if the requirement had been there from the start. Ask: "if we were writing this from scratch with this new requirement, what would we build?"

> **Targeted revision example:** *Dump:* "Sources are fine, but the report buries the conclusion for my manager." → *Prompt:* `Revise the existing report so my manager sees the conclusion and practical implications immediately, with supporting evidence below. Keep the sound research and sources. Use your judgment on structure and length, cut repetition, and verify by reading it cold as my manager.`

**Intensifiers (max 2):** `take 10 steps back`, `approach this as the best person in the world at this problem`.
**Lends:** from-scratch anti-bolt-on question. **Often borrows:** test-first rewrite / behavior proof (from `zoom-out`).
