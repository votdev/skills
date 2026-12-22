---
name: verify-before-proposing
description: Check that a finding is worth changing before proposing or implementing it. Use when addressing PR review comments, working through review feedback, evaluating Copilot or CodeRabbit bot findings, suggesting improvements, hardening or refactorings, claiming a security issue, or writing implementation plans.
metadata:
  author: Volker Theile
  email: vtheile@suse.com
---

# Verify before proposing

A finding can be true and still not be worth a change. Show both: that the code behaves this way, and that someone benefits from changing it.

This applies to changes you suggest. Work the user explicitly asked for needs no justification; mention concerns once, then do it. Review comments are the exception, see [Review feedback](#review-feedback).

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
- Look up facts you write into commits, changelogs, docs or review replies (versions, names, model IDs, what older releases do). Do not fill them in from memory or from an example.

## Recommending

- Mark an option "Recommended" only if you can give the reason in one sentence. "Do nothing" is a valid option and often the right one.
- State the case against your own proposal with the proposal, not after the user asks.
- Do not let the number of findings stand in for their value. One justified change beats five plausible ones.

## Review feedback

Comments of reviewers and review bots (Copilot, CodeRabbit) are findings, not tasks. Being asked to work through them is not approval of every change they suggest. A bot has no context of the goal, and it finds something new after every push, so chasing it does not converge.

### Triage before coding

- **Fix the goal in one place first.** Take the done criterion from the issue ("Expected Behavior"), write it down, and measure every finding against it.
- **Sort each finding before you touch code:** (a) breaks the goal or is a regression of this change, (b) a real but theoretical window, (c) outside the goal, (d) wrong. Verify it first (read the code, reproduce it, check the deployment path it applies to). Only (a) is fixed without asking. Show (b) and (c) to the user with the cost. Declining (d) needs the same proof as a fix: bots are often right about a detail.
- **Maintainers outweigh bots.** A human request is a real requirement. Raise conflicts between it and the goal with the user early, with the options, instead of building one side first.
- **A framework limit is a decision, not a task.** If a finding can only be closed by replacing a part of the framework (a store, an access check, a client), list what would have to be rebuilt and ask before you write it. If the guarantee is not available in the platform (e.g. no atomic "annotate and delete"), offer "accept and document" as an option from the start.

### Keep the diff small

- **Do not stack guards.** Each guard for a narrow window brings its own cases and tests, and the next review finds new windows around them. Prefer a documented limit over a guard, unless it prevents data loss.
- **Question your own code first.** If a finding is about code that was added for an earlier finding, removing that code is the first option, not another guard.
- **Count the cost.** Note the size of the diff against the size of the issue. If a small fix has grown several times over, stop and say so.
- **Re-check after two rounds.** Compare the diff, the goal and the open findings. If the diff has outgrown the goal, propose to go back to the core fix.
- **Simplify from the base branch.** When the user asks for something simpler, sketch the smallest fix from the base branch instead of defending the current diff.
- **Name what a removal takes away.** When you remove or shorten something, list the behavior or rules that go with it, before the user has to ask.

### Replying

- **Your own claims need the same check.** Verify statements about versions, history and deployment (e.g. "behind the proxy the user is X", "older releases lack Y") with the code, `git log` or tags before you use them as an argument in a reply.
- **Write the decision down once.** When you decline or defer findings, give the reason and the accepted limits in one PR comment, so that later reviews and bots find them.

## Plans

- A plan is a set of untested claims. After a few rounds of refinement, build a thin slice and test it instead of polishing further.
- Before handing over or summarizing, check the current state of files and commits. Others may have changed them. Fetch before you amend or rebase: the branch may have been pushed in the meantime.
