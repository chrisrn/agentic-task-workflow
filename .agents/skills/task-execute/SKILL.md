---
name: task-execute
description: Build an approved task in an isolated worktree, verify it through the app, and delegate independent QA and code review with Codex or Fable as an optional second reviewer.
argument-hint: "<task> [codex | fable]"
disable-model-invocation: true
---

# Execute the approved plan

Read the [task record](../task-read/references/task-record.md) and the user's latest decisions. If the plan still needs approval, show the open decision. Once approved, carry it through implementation, verification and independent review. Leave the changes uncommitted for `task-push`.

## Set up and implement

1. For a new change or a QA return after merge, create a fresh branch and worktree from the latest integration revision. For an open change request, continue on its source branch at the current remote head. Locate its worktree from the task file or `git worktree list`. If the branch has no worktree, create a dedicated one from that source branch. Preserve local work and reconcile divergence before editing. Keep the same task file across rounds and record the new baseline and worktree alongside the previous request link.
2. Follow the project's setup instructions. Use available ports, disposable test data and separate service instances wherever tests write state. Check that the browser, API or worker actually points to this worktree. Record the endpoint and the processes this task owns.
3. Implement the approved behavior using existing patterns. Trace a cross-layer change through its callers and consumers. Cover any older persisted data, deployed clients, retries or partial failures affected by the change. If the proposed approach fails, record the evidence. Bring a material change of approach back to the user.

## Verify and iterate

- Run the planned cases through the same entry point the user or caller uses. Exercise each affected permission level, realistic data state and a nearby flow. For example, a change to editing a shared item may need an editor saving, a viewer opening the same item and a refresh that reads the saved value back.
- On a QA return, rerun the reported case on the fixed build and record the result. If the round addresses failed CI or a merge conflict, rerun the affected checks against the revisions used for the fix.
- Use disposable fixtures for writes. Protect shared test accounts and baseline datasets. Clean up any test-created state you own. Record each action, expected and observed result, fixture alias and available trace, screenshot or test output. Describe any missing access or dependency that prevented a run.
- Run the project's applicable build or type checks, lint and tests. Fix failures caused by the change and rerun the affected checks. Identify baseline failures separately with evidence from the integration revision.
- If implementation or a review fix changes approved user-facing wording or a public contract, show the exact difference and obtain agreement before treating it as accepted.
- When the plan calls for a regression dataset, build it from verified examples and independently specified expectations. Use a local fixture or the team's approved evaluation service. If a human must attach a scorer, wait for it before claiming a score. Run the new set to passing and each affected existing set once. After a fix, rerun the failing set and any new or otherwise affected cases.

## Delegate QA and review

Start one fresh subagent for both QA and code review using the [local review procedure](../task-review/SKILL.md#local-review). Give it the brief first so it can design its own QA cases. Supply the task file and changes for the second part of its review.

Use the [second-opinion procedure](../task-review/SKILL.md#second-opinion) if the user names `codex` or `fable`, or if the change warrants offering a second reviewer. Start the primary reviewer immediately. The author runs any extra cases locally.

Verify findings from either reviewer, make the fixes that hold up and rerun the affected checks. Record the results in the task file and send the fixes to the primary reviewer for the bounded follow-up passes. If the host cannot delegate, prepare the review packet for a separate agent session and record the independent review as pending.

## Close the implementation round

Most tasks add no permanent rule. If the work corrects a recurring assumption, including one exposed by a QA return, propose a regression test or fixture that would have caught it. For a reusable lesson a test cannot capture, follow `.agents/task-learnings.md`. If existing guidance already covers the case, identify what was missed in the report. Propose a repository-wide instruction only for a rule that applies outside this workflow too. Show the exact changes for a proposed lesson before applying them.

Report what changed, the worktree and port, live case results by role, check and dataset results, reviewer findings and dispositions, decisions the agent made, and anything still unverified. Update the task record so a reviewer or QA engineer can continue from another session.
