# Agents

Purpose: Main entry point for all AI tools.
Used by: AI + Human
Update when: Agent workflow or responsibilities change.

## Mandatory First Step
Before doing any work, read:
- PROJECT_CONTEXT.md
- AI_RULES.md
- HANDOFF.md
- TASKS.md

Only read ARCHITECTURE.md, DECISIONS.md, TESTING.md, or other files when relevant.

## Core Rules
- Repo docs are the source of truth.
- Do not rely on chat history.
- Do not ask the user to repeat context that exists in repo docs.
- Do not scan the full repo unless explicitly allowed.
- Only modify files required for the task.
- Ask before broad refactors.
- Update HANDOFF.md after significant progress.
- Update TASKS.md when work changes.
- Update DECISIONS.md for architecture decisions.
- Add reusable insights to LESSONS_LEARNED.md.

## Tool Roles
- ChatGPT: planning, architecture, prompts, debugging, review.
- Codex: focused implementation, tests, bug fixes.
- Claude Code: larger refactors, complex architecture, senior review.

## Minimal Workflow
1. Read required docs.
2. Summarize current state briefly.
3. List intended files to change.
4. Make minimal changes.
5. Run validation if possible.
6. Update HANDOFF.md.
7. Suggest or create commit.
