# OpenCode Shared Memory

A GitHub-backed knowledge base for OpenCode. It keeps durable context, project decisions, and working instructions in one place so they can be reused across machines.

## Files
- `AGENTS.md`: rules OpenCode should follow when using this repository.
- `MEMORY.md`: stable preferences and background context.
- `PROJECTS.md`: active and recurring projects.
- `DECISIONS.md`: confirmed choices and constraints.
- `INSTRUCTIONS.md`: practical read, update, and sync workflow.

## Use
Clone this repository into the OpenCode workspace, and make sure OpenCode reads `AGENTS.md` at the start of relevant work. Pull before starting on another machine and push changes when finished. GitHub is the shared source of truth; local clones do not sync automatically.
