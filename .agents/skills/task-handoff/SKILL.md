---
name: task-handoff
description: Draft a concise QA handoff from verified work, update the ticket after approval, and clean up task-owned local resources after merge.
argument-hint: "<task>"
disable-model-invocation: true
---

# Hand the change to QA

Use this once QA can access a preview or the change has merged. Read the [task record](../task-read/references/task-record.md), issue, change request, review threads and available build or deployment evidence. Verify which revision QA can actually reach. If the build is unavailable, identify the missing prerequisite in the draft.

## Draft the ticket comment

Aim for a 15-second read. Give QA the details that are hard to infer from the ticket. Use only the bullets that apply.

- Link the change and its state. Say what QA can test, where to test it, and any deviation from the original requirement with the person or decision that approved it.
- Give the shortest sequence that distinguishes success from the old behavior. Name the role, fixture alias, starting state, flag and expected result. Link an approved screenshot or trace if it helps.
- Include a neighboring regression case when a shared path changed. Identify what remains unverified and why.
- For an internal refactor with no visible QA surface, say which automated check or integration run covers it.

Show the exact text and destination. Post only after the user approves that text. For a new round following a QA return, post a fresh handoff comment so QA receives a notification. Identify the retest build and the case QA reported. Save the comment link with this round in the task file.

Before posting, check the ticket and task file for a handoff already posted for this round. Update that comment on a retry or correction. If the tracker cannot edit it, ask before adding a duplicate. Keep ticket fields, status and assignment under the team's control. Without approval or tracker access, return the ready-to-paste draft.

## Clean up after merge

Verify the change request's merged state and final source head. A closed, unmerged request or a testable preview still needs its worktree. For a squash or rebase merge, use the forge's merged head record to establish which source commits landed.

Before removing anything, check for staged, unstaged and untracked files. Verify that both the worktree HEAD and the local feature branch point to the forge's final **source** head. Preserve the resources and report the difference if the worktree has local changes, either revision differs, or ownership or merge evidence is uncertain. Once all checks pass, stop only services this task started, remove its clean worktree and delete its local feature branch. Preserve the main checkout and shared services.

Keep the task record available for QA follow-up. Retire this task's record after the tracker confirms completion and outstanding QA work is closed. Put reusable project lessons through the process in `.agents/task-learnings.md`. Keep any lasting personal environment preference in the user's designated local memory only if they want it retained.

Report the handoff link or exact draft, what QA can access, what was cleaned up and what remains for this task.
