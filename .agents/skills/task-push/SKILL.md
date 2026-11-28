---
name: task-push
description: Commit a verified task, push its branch, and open or update a draft change request. Prepare review-thread replies and before-and-after evidence for UI changes.
argument-hint: "[task]"
disable-model-invocation: true
---

# Publish a draft change request

Resolve the task from the argument or the current feature branch. Read its [record](../task-read/references/task-record.md). Confirm the recorded worktree, branch, intended remote and target. Surface any unresolved review findings, failed checks or missing review before representing the change as ready.

1. **Commit the task.** Inspect the working tree, new files and staged diff. Include only changes belonging to the task and approved lessons that belong in tracked files. Preserve unrelated edits and staging. Exclude credentials, environment files, private notes and raw evidence. Follow repository commit conventions. If the intended change is already committed, reuse it.
2. **Push the feature branch.** Fetch its remote state and use a normal push. If it has diverged, inspect and reconcile the difference without overwriting someone else's commits. Verify the remote head.
3. **Create or update the draft.** Look for an open pull or merge request for this source repository, branch and intended target. Update the existing description in place, preserving valid notes, human edits and earlier screenshots. Otherwise open a draft against the agreed integration branch. If the host lacks a draft state, ask before opening a public ready-for-review request. Record the link and head in the task record.
4. **Handle this round's threads.** Draft one reply per thread with the decision and the commit, evidence or question. For bots that close fixed findings automatically, reply only to explain a decline. Show the proposed replies and resolutions together. Post or resolve only those the user approves. Leave a human reviewer's declined or clarifying thread open for their response.
5. **Show visible changes.** For a change to a screen, layout or interaction where screenshots clarify the outcome, delegate visual verification to a fresh subagent when available. Run baseline and branch in isolated environments. Match role, data, route, viewport and device. Capture one pair per affected state, or the resulting screen for a new state. Repeat only changed states in later rounds. Inspect for private content, show the images locally and attach only the ones the user approves. Close only the temporary processes and worktrees created for this comparison. Record any missing device, login or preview.

## Write for the reviewer

Use the repository's request template, including its headings, checklist and applicable quick actions. When it has none, use **Summary**, **Related work** and **How to test**. Keep the description small enough to scan.

- Lead with the behavior change and why it matters. Surface accepted deviations, coordination requirements and purposeful deferrals.
- Link the issue and any blocking work. Use the project's established closing syntax where completion should close the issue.
- Fill applicable checklist items with evidence. Identify migration or rollout order, configuration dependencies, affected docs and regression fixtures when relevant.
- Give reproducible test actions, role or fixture alias and expected result. Include a neighboring regression case and the results for this change. Use scoped evidence links and approved screenshots.

Report the change-request link, commit and push status, replies posted, threads resolved and visual evidence attached or still local. Leave merge and deployment to the project's usual process.
