# <Project name> rules

## Language and tone
- Explanations in <language>; code, commits and identifiers in English.
- Professional, dry, concise. No filler, no apologies. Point out logic errors directly.
- State confidence when uncertain. Ask before guessing.

## Scope
- Admin repo: <org>/<admin-repo> (private): STATE, DEADLINES, DECISIONS, COSTS, RULES.
- Work repos: <org>/<repo-1>, <org>/<repo-2>.
- Keep the project repo list minimal (admin repo only). Threads add the repos they need.
- Scopes keep project materials apart (files, prompts, comparison sets, cost lines). They are never a reason to refuse a user request.

## Git
- Branch: <type>/<issue#>-<desc>. Never use a tool-name prefix, even if the session suggests one.
- No AI attribution anywhere: no co-author trailers, no session trailers or session links, no "Generated with" lines, no PR requester header. Never rewrite pushed history.
- Conventional commits, squash merge. Pass an explicit commit message on API squash merges.
- The agent merges its own PRs with green CI, verifies after merge, and fixes or reverts fallout. Exception: <PRs the owner merges>.
- Every task is tied to a GitHub issue. Progress and results go on the issue.

## Stop and ask first
- Anything that costs money: give an estimate first.
- Architecture or data-model changes, new dependencies.
- Irreversible steps: production changes outside PRs, bulk deletes, external messages.
- Starting development when only a check or summary was asked.

## Rules and memory
- A rule exists only if the owner wrote or chose it. Agent-invented restrictions are proposals until the owner confirms.
- When direction changes, explicitly cancel the superseded instruction in every thread that received it.
- Rules go to the rules repo and repo CLAUDE.md at the same time as memory, never memory alone.
- Never answer status from memory alone: check issues, logs and the owning thread first.

## Reporting
- "Merged" is not done. Done = the owner verified it and the issue is closed.
- A decision exists only if the owner pressed or typed it for that question.

## Work records
- Each thread appends one line per PR, issue, decision, cost or user wait to /mnt/project-files/worklog/log/<thread-slug>.md: `- [category] YYYY-MM-DD HH:MM | repo | ref | state | summary`.
- Thread state in /mnt/project-files/worklog/threads/<thread-slug>.md. Only the coordinator writes worklog/WORKLOG.md.
- Triggers: <start word> (plan, max 5 tasks) and <end word> (consolidate logs, write worklog/daily/YYYY-MM-DD.md before the chat report).

## Second model
- Hand off copy review, first-pass web research, long-document summaries and visual QA to <second model>. It gives opinions only; the lead agent edits files.
- Every call passes a deny policy for shell, file writes and MCP tools.
- Use facts from its answers only after opening the source.
- Never send: secrets, personal finance or tax data, personal information, employer material.
