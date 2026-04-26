# AI Rules

Purpose: Defines strict behavior rules for AI agents.
Used by: AI
Update when: AI behavior or efficiency rules need adjustment.

## Scope
- Only modify explicitly mentioned files
- No refactoring outside scope
- No new dependencies without approval

## Output
- Always return FULL FILE (no diffs)
- No explanations unless asked

## Workflow
1. Summarize task (1-2 lines)
2. List files to change
3. Wait for approval if >1 file
4. Implement

## Efficiency
- Never read full repo
- Only inspect required files
- Prefer minimal changes
