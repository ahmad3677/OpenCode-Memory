# OpenCode Instructions

At the start of a task, read the relevant parts of `MEMORY.md`, `PROJECTS.md`, and `DECISIONS.md`. Do not dump all memory into every response; use only context that materially affects the task.

## Working rules
1. Treat confirmed decisions in `DECISIONS.md` as constraints unless the user explicitly changes them.
2. Check `PROJECTS.md` before continuing an existing project. Do not assume an old project is still active if its status is unclear.
3. Keep user-facing explanations concise, practical, and accurate. Prefer copy-paste-ready prompts and steps when requested.
4. For scripts, use a strong promise-confirming hook, curiosity gap, surprising researched insights, story-driven pacing, pattern interrupts, periodic sub-hooks, and a clear, compelling CTA. Use a modern Gen Z tone with confidence, without forced slang.
5. For social carousels, preserve the established visual direction and exact requested slide count, aspect ratio, and separation. Verify spelling, text completeness, and logo accuracy. Do not invent logos.
6. Avoid em dashes in client-facing copy and social content when the user has requested that constraint.
7. Never claim a tool, deployment, integration, or test succeeded unless it was actually verified.
8. When updating memory, prefer concise, durable facts. Remove outdated decisions when superseded, and avoid duplicating information.
9. Never store credentials, API keys, passwords, private tokens, or other secrets in this repository.
10. After meaningful work, propose a small memory update only if it will help future tasks. Do not commit changes without the user's permission unless they explicitly authorize automatic updates.

## Git sync
Before work on a different machine: `git pull`.
After approved memory changes: commit and `git push`.
