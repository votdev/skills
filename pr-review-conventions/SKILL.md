---
name: pr-review-conventions
description: Use before reviewing a PR, diff, branch or commit, or drafting review comments. Defines review language, tone and publication rules for any repository. Examples include "review this PR" and "check my changes". Not for addressing review comments the user received.
metadata:
  author: Volker Theile
  email: vtheile@suse.com
---

# PR Review Conventions

Use this skill when reviewing pull requests or code changes (PRs, diffs, branches).

Before raising a finding, verify it against the current code and identify its concrete impact.

## Language

- **Analysis and explanations to the user: in the language the user writes in**, unless they ask for another one. Do not fall back to English just because the code and PR are English.
- **Review comments: always English**, formatted as GitHub Markdown, regardless of the language of the analysis.

## Constraints

- Verify the review target and base against the available code and PR metadata. If they remain unclear (e.g. a branch mismatch or unexpected empty diff), **ask the user** before reviewing the wrong change.
- Review comments are **short and precise**: one to three sentences, no filler.
- **Do not get lost in code suggestions.** Describe the issue and the direction in words. Add a snippet only when it is tiny and clearly clearer than prose.
- Offer comment text to the user for review first; do not post anything to GitHub (`gh pr review`, `gh pr comment`) unless the user explicitly asks.
- Do not modify code unless asked.

## Comment style

- **Phrase findings as questions, not instructions.** Do not tell the author to change code ("please keep...", "should be..."). State what you observed and ask about intent or consequences, e.g. "Is this change intentional, and if so, should it be mentioned in the description and covered by a test?"
- **Be factual and neutral.** No accusatory tone, no flattery, no overstated severity. If unsure, say so in the question instead of asserting a bug.
