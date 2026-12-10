# Development Workflow

## Start a session
1. Open the ChatGPT Project for this repository.
2. Review `PROJECT_STATUS.md` and the latest GitHub changes.
3. In the local checkout, run `git status --short`.
4. If the working tree is clean, run `git pull --ff-only`.
5. Agree on the task and acceptance criteria before implementation.

## During development
- Use Codex Desktop for interactive work and reviewing diffs.
- Use Codex CLI for terminal-driven tasks, scripts, environment checks, and tests.
- Both tools must use the same local checkout; do not run concurrent edits on the same files.
- For risky work, create a feature branch.

## Finish a task
1. Run relevant tests.
2. Inspect `git diff` and `git status`.
3. Review staged files for secrets and large/unlicensed assets.
4. Update docs and `PROJECT_STATUS.md`.
5. Ask for approval before commit and push.
6. Verify the GitHub commit and CI result.
7. Verify deployment and health checks if this project is deployed.
