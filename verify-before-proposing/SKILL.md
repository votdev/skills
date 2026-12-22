---
name: verify-before-proposing
description: Check that a finding is worth changing before proposing or implementing it. Use when suggesting improvements, hardening or refactorings, when turning review or design findings into code changes, when claiming a security issue, and when writing implementation plans.
metadata:
  author: Volker Theile
  email: vtheile@suse.com
---

# Verify before proposing

A finding can be true and still not be worth a change. Show both: that the code behaves this way, and that someone benefits from changing it.

This applies to changes you suggest. Work the user explicitly asked for needs no justification; mention concerns once, then do it.

## Before you propose a change

Answer these for every finding. If you cannot, report it as an observation, not as a recommendation.

1. **Who is harmed today?** Name the user, caller or script and what goes wrong for them. "Semantically more correct" harms nobody.
2. **How does the codebase do it elsewhere?** Count it, do not guess. If your change would be the only exception, it adds inconsistency.
3. **Where does it end?** If the same "problem" exists in hundreds of places, fixing a few is arbitrary. Say how many there are.
4. **Can you reproduce it?** Run it, or label it as derived from the code.
5. **Who notices the change?** Callers that rely on the current behavior, including third parties.

A goal that belongs to one task (a new interface, a rewrite, a plan) is no reason to change code outside it.

## Security claims

- Name the actor and the boundary they cross. If they can already achieve the same another way (e.g. an administrator who can schedule commands as root), it is not a security fix.
- Call hardening and hygiene by their names, not "vulnerability".
- A proof that needs privileges the attacker does not have shows the behavior, not that it can be exploited.

## Design

- Do not add a second check where the first one already enforces the rule. If you think the second one gains something (earlier error, no wasted work), say what, and ask.
- Put a shared helper next to its siblings, e.g. in the base class that already holds them.
- A change the user can drop without affecting the others is a separate item. Present it that way.

## Evidence

- Keep **tested**, **read from the code** and **assumed** apart, in the answer and in plans.
- Compare before and after on the same input.
- Check that the test reached the path: the precondition was really met (a task still running, a file still present) and caching or timing does not explain the result.
- Look up facts you write into commits, changelogs or docs (versions, names, model IDs). Do not fill them in from memory or from an example.

## Recommending

- Mark an option "Recommended" only if you can give the reason in one sentence. "Do nothing" is a valid option and often the right one.
- State the case against your own proposal with the proposal, not after the user asks.
- Do not let the number of findings stand in for their value. One justified change beats five plausible ones.

## Plans

- A plan is a set of untested claims. After a few rounds of refinement, build a thin slice and test it instead of polishing further.
- Before handing over or summarizing, check the current state of files and commits. Others may have changed them.
