---
name: verify-before-proposing
description: Use before proposing or implementing a non-trivial change to existing code - bug and regression fixes, optimization, refactoring, simplification, security analysis, architecture and planning, code review, and PR feedback including Copilot and CodeRabbit. Verify the problem, benefit and cost first. Also use when a follow-up asks for more, in any language, such as "can this be simpler?", "is this worth changing?", "gibt es Optimierungspotential?", "mach die Optimierung", "fix the review comments" and "look at the latest review".
metadata:
  author: Volker Theile
  email: votdev@gmx.de
---

# Verify before proposing

This covers implementing as well as recommending. Check again when a follow-up asks for more, e.g. another optimization.

A finding can be true and still not be worth a change. Show both: that the code behaves this way, and that someone benefits from changing it.

Apply this to your own findings and proposals as well as to feedback from others, with or without a PR. Work the user explicitly asked for needs no fresh approval for the same scope; verify the approach and mention concerns once, then do it. Being asked to evaluate a problem is not permission to edit code. Being asked to fix it authorizes verified, in-scope fixes, not every suggested redesign.

## Before you propose a change

Answer these for every finding. If it causes no real problem, or you cannot answer a question, report it as an observation, not as a recommendation.

1. **Who has a problem with it today?** Name the user, caller or script and what goes wrong for them. "Semantically more correct" is not a problem anyone has.
2. **How does the codebase do it elsewhere?** Count it, do not guess. If your change would be the only exception, it adds inconsistency. Consistency is no reason to keep a pattern that causes the problem from question 1.
3. **Where does it end?** If the same "problem" exists in hundreds of places, fixing a few is arbitrary. Say how many there are, then leave them alone or propose the whole set as a separate task.
4. **Can you reproduce it?** Run it, or label it as derived from the code.
5. **Who notices the change?** Callers that rely on the current behavior, including third parties. Before you drop or skip an input case, search for the code that produces it. If the system itself creates that input, skipping it is a regression.

A goal that belongs to one task (a new interface, a rewrite, a plan) is no reason to change code outside it.

## Security claims

- Name the actor and the boundary they cross. If they can already achieve the same another way (e.g. an administrator who can schedule commands as root), it is not a security fix.
- Call hardening and hygiene by their names, not "vulnerability".
- A proof that needs privileges the attacker does not have shows the behavior, not that it can be exploited.

## Design

- Do not add a second check where the first one already enforces the rule. If you think the second one gains something (earlier error, no wasted work), say what, and ask.
- An abstraction (interface, factory, base class, config option) needs a reason that exists today: a second real caller, a deliberate test boundary, or logic that must stay in sync. A possible future caller is not one. If existing code lacks such a reason, that alone is an observation, not a recommendation.
- A change the user can drop without affecting the others is a separate item. Present it that way.

## Evidence

- Keep **tested**, **read from the code** and **assumed** apart, in the answer and in plans.
- Compare before and after on the same input. For a regression, include the version before it, and compare competing fixes with the simplest one that works before you refine any of them.
- Check that the test reached the path: the precondition was really met (a task still running, a file still present) and caching or timing does not explain the result.
- **Your own claims need the same check.** Look up facts before you argue with them or write them into commits, changelogs, docs or review replies: versions, names, model IDs, history, deployment (e.g. "behind the proxy the user is X", "older releases lack Y"). Use the code, `git log` or tags, not memory or an example. When you revise a text, keep its trailers and tell the user about any you add.

## Recommending

- Mark an option "Recommended" only if you can give the reason in one sentence. "Do nothing" is a valid option and often the right one.
- State the case against your own proposal with the proposal, not after the user asks.
- Do not let the number of findings stand in for their value. One justified change beats five plausible ones.

## Keep the scope

- **Write down the goal first.** Take the done criterion from the issue ("Expected Behavior") or the user's task, state it in the conversation, and measure every finding against it.
- **Count the cost.** Compare the size and new responsibilities of the proposed change with the original task. If a small fix has grown several times over, stop and say so.
- **"Can this be optimized?" is a question.** "No, leave it" is a valid answer. Otherwise name the gain (measured for performance, concrete for readability), how often it matters, and the expected diff size. If the gain is limited to a rare case and the code gets more complex, recommend leaving it. If the implementation outgrows what the user approved, stop and ask.
- **A framework limit is a decision, not a task.** If a finding can only be closed by replacing a part of the framework (a store, an access check, a client), list what would have to be rebuilt and ask before you write it. If the guarantee is not available in the platform (e.g. no atomic "annotate and delete"), offer "accept and document" as an option from the start.
- **Do not stack guards.** Each guard for a narrow window brings its own cases and tests, and the next review finds new windows around them. Prefer a documented limit over a guard, unless it prevents data loss or a security hole.
- **Question your own code first.** If a finding is about code that was added for an earlier finding, removing that code is the first option, not another guard.
- **Simplify from the starting point.** When the user asks for something simpler, sketch the smallest solution from the original state (the base branch for a PR) instead of defending the current implementation or plan.
- **Name what a removal takes away.** When you remove or shorten something, list the behavior or rules that go with it, before the user has to ask.

## Review feedback

Comments of reviewers and review bots (Copilot, CodeRabbit) are findings, not tasks. Reviewers may lack task or deployment context, so judge the evidence, not the source or the number of comments. Every push can bring new findings, so chasing them until none are left does not converge.

For each new batch of feedback, give a brief checkpoint after checking the findings and before changing code. In later rounds, report only what changed:

- the goal in one sentence
- the size of the diff against the base branch and the review round, if known; do not invent missing history
- the findings, sorted as described below, with what you will fix and what needs a decision

**Sort each finding before you touch code.** Verify it first: read the code, reproduce it, check the deployment path it applies to.

- **Breaks the goal or is a regression of this change:** fix it, if fixes are authorized. A rare security or data-loss regression belongs here too.
- **Real but unlikely, or outside the goal:** show it to the user with the cost and let them decide.
- **Wrong:** decline it, with the same proof a fix would need. Bots are often right about a detail, so check that before you decline the whole finding.
- **Not verified:** report it as an observation. Do not call it wrong.

Then:

- **Maintainers outweigh bots on requirements, not facts.** Treat maintainer requests as requirements to discuss, not proof that a technical claim is correct. Raise conflicts between them and the goal with the user early, with the options, instead of building one side first.
- **Re-check after two rounds.** Compare the diff, the goal and the open findings. If the diff has outgrown the goal, propose to go back to the core fix. Once the goal and agreed checks pass, finish.
- **Do not reopen accepted trade-offs** because another reviewer repeats them, only for new evidence or changed requirements.
- **Write the decision down once.** Record declined or deferred findings with the reasons and accepted limits in the conversation. For PR feedback, draft one comment that later reviews can refer to. Publish only after the user has reviewed and authorized it.

## Plans

- A plan is a set of untested claims. After a few rounds of refinement, build a thin slice and test it instead of polishing further.
- Before handing over or summarizing, check the current state of files and commits. Others may have changed them. Fetch before you amend or rebase: the branch may have been pushed in the meantime.
