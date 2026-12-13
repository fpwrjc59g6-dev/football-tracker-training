# Shared AI workspace instructions

This repository is part of Sean's multi-project workspace.

## Project context
AI football annotation and training; compare with football-tracker before choosing canonical repo

## Required start-of-session reading
1. Read this repository's `CLAUDE.md`, `BUILD_PLAN.md`, README and current status documents if present. These are project-specific instructions and remain authoritative.
2. Read the shared workspace in the private repository `fpwrjc59g6-dev/settik`, folder `AI_WORKSPACE/`: `README.md`, `AGENT_PROTOCOL.md`, `STATUS.md`, `DECISIONS.md`, and the matching project record.
3. Read the relevant shared GitHub Issue and latest comments. The central work queue is maintained in `fpwrjc59g6-dev/settik` with project prefixes.
4. Inspect this repository's current branch, working tree, recent commits and existing local instructions before changing files.

## Cross-agent handover
- Use the relevant issue in `fpwrjc59g6-dev/settik` as the shared cross-project task record.
- Before work, comment on that issue with agent identity, approach and intended files.
- At handover, record branch/commit/PR, changed files, checks and results, risks/unverified items, and exact next action.
- Keep this repository's own project status/build-plan documents current.
- Do not assume this shared workspace is automatically cloned locally; retrieve it through authenticated GitHub access if needed.
- Never assume another provider's private chat history is available.

## Rules
- Existing project-specific instructions take precedence over generic workspace rules. Do not silently override them.
- No secrets in code, commits, issues or chat.
- No new subscriptions, paid API usage or hosting costs without Sean's explicit approval.
- Do not publish, deploy, alter production data or rotate credentials unless explicitly permitted by the project's own instructions or Sean's approval.
- Work on feature branches and use pull requests. Do not silently rewrite history or overwrite another agent's work.
