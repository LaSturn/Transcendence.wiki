# Git Workflow

## Branches

- `main`: stable and demonstrable version
- `develop`: integration branch for validated work
- `feature/*`: new features
- `fix/*`: bug fixes
- `docs/*`: documentation updates

## Rules

- No direct push to `main`
- No direct push to `develop`
- Every feature must go through a Pull Request
- Pull Requests target `develop`
- At least one review is required before merge
- Critical technical changes should be reviewed by the Technical Lead (Philippe)

## Standard workflow

1. Pick an issue
2. Create a branch from `develop`
3. Commit regularly
4. Push the branch
5. Open a Pull Request to `develop`
6. Ask for review
7. Merge after approval