# Webapp Architecture

## Structure

src/app
- routing and pages

src/components
- reusable UI components

src/lib
- helpers, utilities, business logic

src/features
- larger feature modules

src/data
- local data access or mock data

## Principles

- UI components should not contain complex business logic.
- Business logic belongs in src/lib or src/features.
- External APIs should be wrapped behind clear functions.
- Environment variables belong in .env.local, never hardcoded.
