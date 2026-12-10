# Personal Project Template

A reusable starter template for personal software projects managed with ChatGPT + Codex Desktop/CLI + GitHub.

## Quick start
1. Clone this repository locally.
2. Copy `.env.example` to `.env` and fill in local values. Never commit `.env`.
3. Replace the project name, goal, stack, and setup instructions in this README.
4. Update `PROJECT_STATUS.md` before and after meaningful work.
5. Add a project-specific CI workflow under `.github/workflows/`.

## Source of truth
- GitHub is the source of truth for code and project documentation.
- ChatGPT Project is the planning/review workspace.
- Codex Desktop and CLI work on the same local Git checkout; do not edit the same files concurrently.
- Deploy only after tests pass and the deployment target is configured.

## Local setup
Document exact prerequisites and commands here.

## Tests
Document the project's test command here.
