# Task record

Keep one local Markdown file per task across worktrees and sessions. From a checkout of the application, run `git rev-parse --path-format=absolute --git-common-dir` and use the returned directory as the parent of `task-workflow/tasks/<key>.md`. For a URL or free-form brief, use its stable issue number or choose a short slug. Use letters, digits, hyphens and underscores for the key. This location keeps the record outside the files Git can stage.

| Section | Keep here |
| --- | --- |
| Links | Issue or brief, integration branch and baseline SHA, task branch and worktree, owned services and ports, change request, tested revision and this round's QA handoff comment. Keep the prior handoff link when QA reopens the task. |
| Context | Who hits the problem, how to reproduce it and the sources that established the requirement. |
| Plan | Proposed or approved state, acceptance cases, approach, affected files and suites. For a feedback round, list outstanding threads, failed CI and merge conflicts with their evidence and starting revision. |
| Verification | Action, role or fixture alias, expected and observed result, evidence and revision. Distinguish pass, fail and unverified. Include commands, suite results and independent review outcome. |
| Decisions | Choice, who made it and why. Include accepted deviations, corrected assumptions and the disposition of disputed findings. On a QA return, record what failed and how it escaped testing and review. |

Update facts in place. Keep previous decisions that still explain the change and identify which results apply to the current revision. Use fixture aliases and access-controlled evidence links. Keep secrets, personal data and raw production payloads out of the record. If work on the task is happening concurrently, merge the existing notes as you update them.
