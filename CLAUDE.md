# Project Rules

## Git Workflow

### Branching
- For every new issue/task, create a feature branch from `staging` with the format:
  `feature/{issue-id}-{short-description}`
  Example: `feature/DEV-10-setup-project`

### Commits
- Write clear, descriptive commit messages
- Use conventional format: `type(scope): description`
  - Types: feat, fix, refactor, test, docs, chore
  - Example: `feat(holidays): implement GET /api/v1/holidays endpoint`

### Pull Requests
- Always raise PRs against the `staging` branch (never directly to `main`)
- PR title should be concise and descriptive
- PR description must include:
  - Summary of what was implemented
  - List of changes made
  - Related Linear issue ID
  - Test plan

### Merge Strategy
- All code goes through PR review before merging to `staging`
- `staging` is merged to `main` for production releases
