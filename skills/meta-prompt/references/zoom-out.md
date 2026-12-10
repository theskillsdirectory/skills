# Zoom-out mode

An existing project buried under layers of iterative AI patches, bloated abstractions, or shaky correctness (code, docs, decks, prompts, or processes).

## Two sizes

- **Compact (~60 words — default):** Smaller projects or quick resets.
- **Full (250–400 words):** Long-lived, high-stakes, or heavily tangled projects needing a structured turn-1 diagnosis.

## Core moves for Full mode

1. **Raw history + strong recency bias:** Read raw prompts, transcripts, and files—not summaries. Newer explicit intent wins while keeping still-valid constraints.
2. **10% intent filter + pushback license:** Separate the 10% core north star from 90% thinking aloud; state real intent in the user's words and say if the literal words or goal itself is wrong.
3. **High-variance zoom-out:** Lay out 5–10 options from safe to radical, hunting for the 10–50x simpler design that eliminates whole classes of work. Fix root causes one level up.
4. **Ruthless simplification:** Put the burden of proof on keeping abstractions, flags, caches/retries/fallbacks, duplicate paths, and scattered state—delete and measure so it works as well or better. Target 2–4x easier comprehension (never scatter complexity across 10 files). Write tight behavior tests before rewriting code; match checks to the medium (don't force unit tests on prose/art).
5. **External proof + anti-slop:** Run **100%/0% lie-detector checks** first, inspect raw outputs/traces and random samples (not just scores), test end-to-end cold (or with a fresh zero-context subagent), compare before/after blind, mark claims **proven vs. guessed**, and redo anything mode-collapsed/sloppy. Perfect one thin vertical slice before scaling.
6. **Turn-1 return contract + escape hatch:** Ask first for: (1) real intent, (2) top 5 ranked decisions to question, (3) gaps/blind spots, (4) high-variance options + pick, (5) before/after simplification plan, (6) obvious checks run (proven vs. guessed), (7) all questions in one numbered batch (`"1 yes, 2 drop"`). Keep working on unblocked items and end with `"or should I just go ahead and fix everything?"`.

Translate nouns to the medium: *code* (abstractions/branches/types), *docs/decks* (sections/slides/claims), *prompts* (prune default rules), *UI* (2-second clarity, real viewport screenshots—only if user-facing).

**Closing line:** *"Treat this as pointers, not a checklist—use your best judgment. The bar is looking at what you made and thinking 'this is way simpler and closer to what I actually wanted—and I didn't think of that.'"*

## Anchors

> **Compact reset (~55w):** Before you do anything, take 10 steps back. Read the raw history (not summaries), with strong recency bias. What are my real intentions here, not the literal words I typed? Question every big-picture decision. Approach this from first principles as if you were the best person in the world at this problem. Then ruthlessly simplify.

> **Gabriel Petersson:** See [“the master prompt (fix any vibecoded project)”](https://x.com/gabriel1/status/2130749150522114306) for a project reset that starts from the user’s underlying intent, looks for ways to remove complexity, and asks for evidence that the simpler version works.

**Intensifiers (max 2):** `remove 50% while improving quality`, `take 10 steps back`, `prove it, don't assume it`.
**Lends:** lie-detector proof, blind zero-context reviewer, batched numbered questions, `"or should I just go ahead?"`. **Often borrows:** from-scratch question.
