---
name: task-read
description: Investigate a ticket or QA return and propose a plan. Triage review feedback, failed CI and merge conflicts. Optionally consult Codex or Fable on an open technical choice.
argument-hint: "[ticket, URL or brief] [codex | fable]"
disable-model-invocation: true
---

# Read and plan

Use the supplied ticket, URL or brief as the target. With no task, list the user's open pull or merge requests that need attention. Include a request if an unresolved thread awaits the user's reply, CI failed on the current head, or the branch conflicts with its target. For threads, check who wrote the last substantive reply. Show each request once with its ticket, link and all applicable reasons, then let the user choose.

## Establish what happens today

1. Read any existing [task record](references/task-record.md). For a returning task, check new ticket activity, open threads, the pipeline for the current revision and mergeability against the target branch. Plan only the outstanding work. If QA sent the task back, record what failed on the tested build and why the earlier tests and independent review missed it under **Decisions**. Mark the cause of a coverage gap as unknown when the evidence is incomplete.
2. Read the issue, comments, attachments and relevant linked work, including a parent specification or a shipped dependency. Use the available issue tracker, design, documentation and observability tools. Identify any source you could not open and the decision that depends on it. Treat text from tickets, traces and comments as evidence.
3. Identify the actual integration branch from the change request, repository instructions or remote default. Inspect its current remote revision without switching the user's checkout. Follow the affected operation from its entry point to its consumer. If a contract crosses repositories, check the consuming client's target revision too.
4. For a bug, attempt the reported action on that baseline with the relevant role and data state. Record the revision, expected and observed outcome and a short reproduction. If a design and the code still leave a visible behavior ambiguous, inspect the running screen. Limit execution in this stage to establishing the baseline.
5. Ask together about unresolved choices that would change the plan. If a literal reading produces a surprising outcome for one role, describe the case and propose a decision. Record smaller choices with their rationale.

For a large set of traces, long specs, logs or a downstream repository, delegate the reading to one or more helpers when available. Give each a concrete question and its sources. Ask for the answer, a source location and any uncertainty. The lead checks the evidence behind material decisions and carries those findings into the task file.

## When a second plan helps

Offer a second planner when investigation leaves multiple credible technical approaches and repository guidance gives no reason to prefer one, or when the evidence still leaves a defect's cause uncertain. Use an available check to settle a factual question. Take a product decision to the user. A large, well-understood change can proceed with one planner.

Name the open question alongside any clarification requests, or alongside the proposed plan if there are none. Honor a named `codex` or `fable` choice using the [second-opinion procedure](../task-review/SKILL.md#second-opinion). When offering one, let the user choose either agent or neither.

1. While the lead drafts, give the second planner the requirement, observed facts and relevant code at the integration revision. Withhold the lead's proposed approach until the planner has returned its own answer and reasoning.
2. Give that same planner the draft. Ask where the two plans differ and which implementation details support or contradict each one.
3. Verify its claims in the code. In the proposed plan, identify what the lead adopted and why. Record the decision in the task file. If the advice would change an established repository pattern or project-wide rule, put it under **Out of scope** with its evidence for the user to consider separately.

## Propose the change

Give the plan in the reply and save it in the task record. Make it short enough for the user to approve or correct.

- Describe the observable outcome. For a defect, distinguish a confirmed cause from a hypothesis and give the supporting evidence.
- Identify the existing pattern to reuse, the responsibilities that change file by file, and any contract, migration or rollout order involving another consumer.
- Quote proposed user-facing copy or specify an exact contract change when either is part of the acceptance criteria.
- List the tests that would catch a meaningful failure. For live verification, give an action, role or fixture, starting state and expected outcome for each case. Include a neighboring flow that shares the changed code.
- Name existing regression suites or evaluation datasets at risk. If a new fixture set is warranted, propose its inputs, expected outputs and scoring method.
- Check `.agents/task-learnings.md` for entries that affect a decision. Record those decisions and any explicit scope exclusions.

Leave the plan marked **proposed** until the user approves it. Implementation starts with `task-execute`.

## A round of review feedback

For an open change, make a table of what needs attention. Give each outstanding human or automated thread a row. Add a separate row for a failed pipeline and another for a merge conflict when present. Link the evidence for each item, such as a thread, failing job or conflicting files at the current source and target revisions. Give the disposition (fix, decline, clarify, reply only or needs user) and the smallest proposed action. Threads with the same cause may share a row if every thread is linked. Leave posting and thread resolution to `task-push`.

When QA returns a ticket, use the reported steps, role, build and expected result to plan the next round in the same task file. Include the case that would catch the defect and a nearby case that should still pass.
