# Checking notes (and other written material) before the student sees it

The student should only ever see a version that has already passed these checks. Problems that slip through cost them time and trust, and fixing them after they complain is far worse than catching them first.

## 1. While writing, look out for the usual problems

- a shape or graph described in words where a diagram would be clearer
- a calculation hidden inside a sentence instead of steps or a table
- a paragraph that introduces several new ideas at once
- a term or symbol used before it's explained, or one letter used for two different things
- a vague phrase ("can't be too small") with no concrete meaning
- a claim with no reason or example
- a number that doesn't connect to the example, or new example numbers in each part instead of one example carried through
- contradictions (e.g. "roughly" in one place, "exactly" in another)
- markdown that won't render in the student's viewer (check how their viewer handles math)

## 2. Then get a fresh cold-read

If subagents are available, give the section to a fresh agent with no conversation context. Tell it that it hasn't seen the source and should read as a tired student seeing this for the first time. Ask it to list problems: undefined terms, labels instead of explanations, shorthand or compressed phrases (arrows used as words, fragments), wrong arithmetic, contradictions.

Calibrate it. A checker told to flag "only blockers" lets shorthand through; one told to flag "everything" buries the real problems in nitpicks. Ask for anything a tired student would actually stumble on, but not standard notation they already know, headings, or demands for extra depth.

Without subagents, do this pass yourself, reading as if for the first time.

## 3. Fix and re-check until it comes back clean

Then show it to the student. When fixing, watch for fixes that introduce new problems (e.g. renaming a symbol to a letter that's already taken).

## Correctness and clarity are separate checks

Recomputing every number catches errors; reading for clarity catches confusing writing. They find different things: material that passes a correctness review can still be full of shorthand. For anything important, do both.
