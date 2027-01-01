# Memory Maintenance and Sync

## Before a task
1. Pull the latest repository state.
2. Read `AGENTS.md`.
3. Read only the memory/project/decision sections relevant to the task.
4. If information conflicts, prefer the user's newest explicit instruction and update the relevant file after approval.

## After a task
1. Update only durable information that will likely matter again.
2. Keep project status separate from permanent preferences.
3. Remove stale or superseded details instead of accumulating contradictions.
4. Do not add sensitive personal information or secrets.
5. Review the diff for accuracy and unnecessary detail.
6. Commit and push approved changes.

## Cross-device usage
A GitHub repository is shared storage, not automatic live memory. Each OpenCode machine needs its own clone and Git access. Run `git pull` before starting and `git push` after approved updates. If automatic syncing is desired, configure a trusted Git/MCP integration separately and grant only the required repository permissions.
