# Agentic Task Workflow

Five Claude Code skills take a full-stack change from a ticket to a QA handoff. Other coding agents can use the same instructions. A typical task uses **2 agents**. The lead owns the task through handoff. One independent reviewer handles both QA and code review.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"lineColor": "#7c858f", "edgeLabelBackground": "#ffffff", "primaryTextColor": "#1d2430"}}}%%
flowchart LR
    R("task-read<br/>Plan")
    E("task-execute<br/>Build and test")
    V("task-review<br/>Review loop")
    P("task-push<br/>Draft PR")
    H("task-handoff<br/>QA handoff")

    HP(["Helpers"])
    P2(["Optional 2nd plan<br/>Codex or Fable"])
    FR(["Fresh reviewer<br/>up to 3 passes"])
    R2(["Optional 2nd reviewer<br/>Codex or Fable"])
    T[("Task file")]
    L[("Learnings")]
    RR{{"New round"}}

    R --->|you approve| E
    E ---> V
    V ---> P
    P -->|you merge| H
    P -.->|review comments| RR
    H -.->|QA issues| RR
    RR -.-> R

    R <-.-> HP
    R <-.-> P2
    V <--> FR
    V <-.-> R2

    R -->|plan| T
    E <-->|results| T
    T --> V
    T --> P
    T --> H

    E -->|lessons| L
    L --> R
    L --> V

    classDef main fill:#eaf1fd,stroke:#1d5fbf,color:#123a75,stroke-width:1.5px
    classDef sub fill:#f3eefb,stroke:#6a3fa5,color:#3d2363
    classDef opt fill:#f3eefb,stroke:#6a3fa5,color:#3d2363,stroke-dasharray:5 4
    classDef alt fill:#fff3e4,stroke:#b85a00,color:#5a2d00,stroke-dasharray:5 4
    classDef round fill:#ffffff,stroke:#7c858f,color:#1d2430,stroke-dasharray:5 4
    classDef file fill:#fff8db,stroke:#b8962a,color:#5a4600
    class R,E,V,P,H main
    class FR sub
    class HP opt
    class P2,R2 alt
    class L,T file
    class RR round
```

A second plan and a second reviewer are **independently optional**, depending on the complexity of the task. Ask for a second plan when investigation leaves the cause unclear or two designs look equally viable. Ask for a second reviewer when a change affects several user roles or a critical path such as authorization. Using both brings the total to **4 agents**, plus any helpers used to read sources or capture UI evidence.

## Commands

| Claude Code command | What you get |
| --- | --- |
| [`/task-read [task] [agent]`](.agents/skills/task-read/SKILL.md) | A baseline reproduction and a plan with acceptance cases. Can delegate bulk reading and get an independent plan for an open technical choice. With no task, lists open changes with unanswered feedback, failed CI or merge conflicts. |
| [`/task-execute <task> [agent]`](.agents/skills/task-execute/SKILL.md) | The approved change in its own worktree, live checks by role, regression results and independent review. Leaves the work uncommitted. |
| [`/task-review [target] [agent]`](.agents/skills/task-review/SKILL.md) | A standalone review of your own changes or another author's pull or merge request. Findings include a location, failure case and impact. |
| [`/task-push [task]`](.agents/skills/task-push/SKILL.md) | A scoped commit and a draft pull or merge request with reproduction steps and results. Can update an existing draft and prepare replies to feedback. |
| [`/task-handoff <task>`](.agents/skills/task-handoff/SKILL.md) | A short QA comment with the build, role, steps, expected outcome and remaining gaps. Posts after text approval. Cleans up task-owned resources after merge. |

For `[agent]`, use `codex` or `fable`, or omit it. For example, `/task-read APP-42 fable` requests a second plan. During execution or standalone review, the same argument requests a second reviewer.

## Install in an application

Clone or download this repository. From the root of the application where you want to use the skills, run the following in a POSIX shell. Set `workflow` to your copy. The commands skip existing skill directories and preserve your project's learnings.

```sh
workflow=/absolute/path/to/agentic-task-workflow
mkdir -p .agents/skills .claude/skills
for source in "$workflow"/.agents/skills/task-* "$workflow"/.claude/skills/task-* "$workflow"/.agents/task-learnings.md; do
  target=${source#"$workflow"/}
  if [ -e "$target" ] || [ -L "$target" ]; then continue; fi
  cp -RP "$source" "$target" || break
done
```

Start Claude Code in the application and type `/task-read`. Each directory in `.claude/skills/` links to the maintained skill under `.agents/skills/`. If your checkout cannot preserve symlinks, copy the five real skill directories into both locations. [Claude Code skill discovery](https://code.claude.com/docs/en/skills)

In Codex, invoke the same skills with `$task-read`, `$task-execute` and so on. Both configurations use explicit invocation. With another coding agent, give it the relevant `SKILL.md` from the installed tree and the task as input. A host with no subagent support can use a separate session for independent review.

## Try one change

Suppose an editor saves a renamed project, sees the new name, then refreshes and sees the old one.

1. Run `/task-read APP-42` with the ticket or supply the brief directly. The plan should say how to reproduce the stale name and how to tell whether the write failed or the client read a cached value.
2. Approve or amend the plan, then run `/task-execute APP-42`. The author tests save and refresh. The reviewer receives the requirement first and can independently ask what a second viewer sees. Execution includes this review. Use the standalone review command when you want another pass or are reviewing someone else's change.
3. Run `/task-push APP-42` to open the draft. If review comments, failed CI or a merge conflict need attention, `task-read` plans the next round and `task-push` updates the same open request after the fixes.
4. When a testable build exists, run `/task-handoff APP-42`. QA gets the build, fixture and expected result. If QA reports that the title still reverts, return to `task-read` on the same ticket. After merge, the fix starts on a fresh branch. Once the new build is testable, approve a fresh handoff comment so QA sees the retest request.

## What carries between sessions

The **[task file](.agents/skills/task-read/references/task-record.md)** lives under `task-workflow/tasks/` in the application's shared Git directory. Each task has its own private file across worktrees. The lead writes the plan, decisions and verification results, then uses them for the draft change request and QA handoff. The reviewer reads the file after designing cases from the ticket. Optional helpers receive the relevant excerpts and return their findings to the lead.

The **[learnings file](.agents/task-learnings.md)** helps agents avoid repeating mistakes. When an agent makes a wrong assumption or QA catches a defect the agents missed, the lead proposes a short entry explaining what happened and what to check next time. The lead consults those lessons during planning, and the reviewer checks the ones that apply.

When the same lesson guides a decision on **three distinct tasks**, the lead proposes making it permanent in a test, a fixture or a skill. For example, if agents have repeatedly mistaken an on-screen update for a successful save, the lead can propose a rule for `task-execute` to reload the page and verify the saved value. You approve the change before it lands. Once it does, the team can retire the original entry and future tasks inherit the improved check.

The workflow uses the application's own integration branch, test commands, fixtures and change-request template. Connected tools are optional. For example, Atlassian or Linear can supply a ticket, Figma a design, GitHub or GitLab a review, and Datadog or Sentry a trace. A supplied brief and local test evidence also work.
