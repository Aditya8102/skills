---
name: kanso
description: Kanso style for docs, comments and code review. Use when writing or restructuring a README or docs, writing comments or docstrings, reviewing a change for clarity and duplication, or when the user says "make it Kanso", "clean this up" or "simplify the docs".
---

# Kanso style

The six rules are in the always-on rule. This skill says how they look on the page.
For writing or reviewing code beyond style, read [practices.md](practices.md).

Called as `/kanso review <path>`, review it against [Review](#review). Called as `/kanso <path>`, rewrite it in this style.

## Writing

Priority: correct, then clear, then relevant, then short.

- Documented behavior, parameters and results match the code. Never invent a detail, a result or an unsupported claim.
- Say what the code does, why it exists and how to use it. Name non-obvious decisions, assumptions and limits. Skip what the code already shows.
- Sentences under 25 words, one idea each. Active voice; present tense for current behavior.
- Simplify words without losing technical precision. Define a term once, then use only that term.
- Every line answers a question a reader has. No generic background or repeated summary.
- State facts directly, in a neutral tone. No qualifiers, introductory phrases, marketing, emojis or filler: robust, seamless, leverage, comprehensive, utilize, streamline, delve, cutting-edge.
- Tables, equations, diagrams and code examples only where they make the text clearer. Images for examples.
- A path or command in backticks.

## README shape

Only sections that have content, in this order:

1. Title and one sentence: what it does and for whom.
2. Quick start: setup and the main command, on the first screen.
3. What it does: a table, one row per feature or check.
4. Usage and outputs: options, output format, an example.
5. Layout: a tree with one line per entry.
6. Contributing: links to the check in `AGENTS.md` and to the style.

## Docs layout

- The README is the only entry point. Every other page is linked from it.
- Parallel parts get one page each, with the same headings in the same order. Within a page, state each fact once.
- A concept shared by several pages gets its own page; the others link to it.

## Code comments

- Module: a one-line docstring with a link to its doc page.
- Function: a one-line `input -> output` docstring.
- Constant: `NAME = value  # meaning; source`.
- Comment only the why the code cannot show. No comment that restates the code.
- No commented-out code. A known shortcut gets a `shortcut: <limit>, <when to upgrade>` comment.

## Review

Report each finding as: rule or practice broken, `file:line`, the fix in one sentence.
Order by impact. Skip anything a formatter or linter already enforces.
