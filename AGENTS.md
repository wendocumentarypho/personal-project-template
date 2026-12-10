# Agent Instructions

## Before changing anything
- Read `README.md`, `PROJECT_STATUS.md`, and relevant files under `docs/`.
- Run `git status --short` and inspect existing uncommitted changes.
- Do not overwrite or discard user changes.
- Confirm the task's expected outcome and acceptance criteria.

## Implementation
- Prefer small, reviewable changes.
- Preserve existing behavior unless the task explicitly changes it.
- Avoid unnecessary dependencies and broad refactors.
- Explain important technical choices.
- Do not invent test results; run tests and report actual output.

## Git safety
- Never run `git reset --hard`, force-push, or destructive cleanup unless explicitly approved.
- Do not commit or push without explicit user confirmation.
- Before a push, summarize changed files, tests, and secret scan results.
- Use descriptive commit messages.
- Keep `main` deployable.

## Security
- Never commit `.env`, credentials, access tokens, private keys, or personal data.
- Check staged files with `git diff --cached` before committing.
- Use GitHub Actions Secrets / deployment secrets for CI credentials.
- Do not upload datasets, model weights, or licensed assets without checking size and permission.

## Documentation
- Update `README.md` when setup or usage changes.
- Update `PROJECT_STATUS.md` after meaningful milestones.
- Update `CHANGELOG.md` for user-visible changes.
- Record significant architecture decisions in `docs/decisions/`.

## Completion report
Report:
1. What changed and why.
2. Files changed.
3. Tests actually run and results.
4. Known limitations or risks.
5. Whether commit/push/deployment remains pending.
6. Recommended next task.
