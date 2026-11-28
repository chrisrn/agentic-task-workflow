---
name: task-review
description: Run independent QA and code review on local changes or review someone else's pull or merge request. Optionally add Codex or Fable for a second opinion.
argument-hint: "[task, change request or URL] [codex | fable]"
disable-model-invocation: true
---

# Review the change

Resolve the target from the argument or current feature branch. Determine its author, target branch and head revision. Use local mode for the user's work, including an unpublished branch. Use remote mode for another author's request. If identity or target is ambiguous, clarify before writing to a forge.

## Local review

The implementing agent starts a fresh reviewer in a separate context. In Claude Code, use the Agent tool with a general-purpose subagent. In another host, use its equivalent or a separate session. A reviewer already assigned this role performs the review directly.

1. **Design QA from the requirement.** Give the reviewer the ticket or original brief, any later user decisions that define the expected behavior, and the review instructions. For observable behavior, have it return realistic actions, roles, starting states and expected outcomes before it opens the implementation plan, verification notes or diff. This keeps its cases independent of the author's tests.
2. **Inspect and run.** Give the reviewer the [task record](../task-read/references/task-record.md), worktree and base/head revisions. Inspect the branch against its merge base, plus staged, unstaged and relevant new files. In a feedback round, check the round's changes against its plan, including any failed job, merge conflict or QA case that prompted the round. Read surrounding callers and any real downstream consumer. Run uncovered or doubtful QA cases on the verified local build using disposable fixtures. The reviewer can run checks and exercise the app. Leave edits, commits and external comments to the author.
3. **Return findings.** Give each defect a severity, a real path and line on the reviewed revision, the triggering action, expected and observed impact, and supporting evidence. A credible code path may establish a defect even where live reproduction needs unavailable state. State that limit. Return unresolved hypotheses as questions. Include checks run, missing coverage and an explicit verdict.
4. **Close the loop.** The author verifies each finding, fixes accepted defects and gives reasons for declines. Rerun affected checks and send the fixes, evidence and decisions to the same reviewer. If it cannot resume, give a fresh reviewer the earlier findings. Follow-up review covers the fixes and newly affected behavior. Stop at approval or after three total passes. Return unresolved disagreements to the user and record their status.

## What to inspect

Use the repository's instructions, CI review criteria and relevant entries in `.agents/task-learnings.md`. Prioritize failures introduced or exposed by the change.

| Surface | Questions to answer |
| --- | --- |
| UI and accessibility | Can the affected role complete the flow with keyboard and pointer? What happens while loading, on an empty result, after a failed save or when the user retries? |
| APIs and clients | Do producer and consumer agree on validation, status codes, optional fields and event order? Can deployed clients read the response? |
| Access and data handling | Are permissions and ownership enforced on the server? Do logs, errors, caches and telemetry respect data boundaries? |
| Persistence and jobs | Can retries, concurrent requests or a partial write duplicate or lose work? Do migrations and reads handle existing records? |
| Reliability and cost | Are cancellations, upstream errors and stale data handled where callers expect? Check queries, precision and instrumentation where the change affects them. |
| Integration | Check applicable builds, type checks and tests. If the branch is behind and integration behavior is in doubt, test the combined result in a disposable worktree. Keep the author's branch intact. |

Rank findings by actual impact. Use Blocker, High, Medium, Low or Nit. Lead with what breaks and when. Give enough evidence for another engineer to decide. A question can capture an unconfirmed high-impact concern. Mention a run that disproves a suspicion in the verdict.

## Second opinion

Use one second-opinion agent per requested phase. In planning, follow [task-read](../task-read/SKILL.md#when-a-second-plan-helps). In review, offer a second opinion when the change reaches a critical path, affects several roles or spans a difficult contract. Use the agent named in the command. When suggesting one yourself, name the specific question and offer Codex, Fable or neither. During code review, start the primary reviewer while the user decides.

- **Codex.** Check the installed version, sign-in and model list. Recommend the most capable available model for the task and xhigh reasoning when supported. Let the user override either. Identify what OpenAI would receive and obtain approval for this run, within the project's source-sharing policy. A planning approval applies only to planning. Use a disposable, read-only snapshot with the necessary code, a sanitized brief and, for review, the scoped diff. Keep private task notes, credentials, environment files, and customer data out. Restrict filesystem access to the snapshot, disable shell network access and keep live app checks with the author. If a prerequisite is missing, identify the remedy and continue the main workflow.
- **Fable.** Start a fresh subagent on Fable when available in the host. Mention the additional model cost when offering it. If the lead already uses Fable, explain that the benefit is an independent context on the same model. A user's selection covers this in-host delegation under the project's existing permissions. If Fable is unavailable, tell the user and let them choose another option.

Write a self-contained brief for either agent. Summarize the relevant ticket, design or trace evidence whenever its original source is inaccessible. For local review, first give the second reviewer just the goal and relevant context from the task file so it can propose independent QA cases. Then supply the change for one review pass. The author runs its cases locally and checks each finding against the code. Send accepted findings from both reviewers to the primary reviewer for follow-up. For remote review, verify the second opinion before including it in the findings.

## Remote review

Read the ticket, description, existing human and automated comments, and current head before drafting. Check whether earlier comments still apply. Avoid duplicating an open thread. Report agreement or disagreement with significant automated findings and why.

Print every finding in the reply, severity first, with a copyable comment and current file and line. Write each comment as a short note to the author. Use backticks for code and include a suggestion block only when exact replacement text helps. Keep tool attribution out of comments.

When the user authorizes a pending review, save new Blocker through Low findings as **unsubmitted drafts**. Keep Nits in the reply. Anchor to a current diff line. For an off-diff issue, use a commit-pinned permalink in a pending overview comment if supported. If the forge or connector can only publish immediately, leave the text in the reply. Report which drafts were saved. The user submits the review and decides approval.
