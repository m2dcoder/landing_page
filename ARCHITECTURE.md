# Architecture

Purpose: Describes the technical structure and design rules.
Used by: AI + Human
Update when: Structure or design principles change.

## Structure
- app → routing
- components → UI
- lib → logic
- features → grouped logic
- data → data access

## Rules
- No logic in UI
- External APIs via wrappers
- Config via env only
