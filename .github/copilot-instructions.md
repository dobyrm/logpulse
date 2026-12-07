# Copilot Instructions

## Git Commit Guidelines

When generating, suggesting, or writing git commit messages, strictly follow the **Conventional Commits** specification.

### Format
```text
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Allowed Types
- `feat`: A new feature for the user or application
- `fix`: A bug fix
- `refactor`: Code restructuring without changing external behavior
- `perf`: Performance improvements
- `style`: Code style changes (formatting, missing semicolons, whitespace)
- `test`: Adding or updating unit/integration tests
- `docs`: Documentation changes only
- `build`: Changes affecting the build system or external dependencies
- `ci`: Changes to CI/CD configuration files and scripts
- `chore`: Maintenance tasks, tooling updates, or non-production changes
- `revert`: Reverts a previous commit

### Scope Rules
- Always include a `<scope>` in every commit message using the `<type>(<scope>): <description>` format.
- Use lowercase `kebab-case` for scopes (e.g., `auth`, `user-profile`, `api`, `db`, `ui`, `deps`, `config`).
- Derive `<scope>` from the primary module, feature, package, or layer affected by the changes.
- For global, repository-wide changes that do not belong to a single module, use `repo` or `config` as the `<scope>`.
- Omit `<scope>` ONLY when explicitly instructed by the user.
- Never include file paths or line numbers inside `<scope>`.

### Description & Body Rules
- Write the `<description>` in lowercase, using the **imperative mood** (e.g., "add", "fix", "remove", not "added", "fixes", "removing").
- Do not end the `<description>` line with a period (`.`).
- Keep the first line (subject) under **72 characters**.
- Use the body (separated by one blank line) only when the "why" or context of the change is not obvious from the subject line. Wrap body lines at 72 characters.
- For breaking changes, append `!` before the colon (e.g., `feat(api)!: change auth response payload`) and include a `BREAKING CHANGE:` footer explaining what changed and how to migrate.
- If staged changes span multiple unrelated concerns, suggest splitting them into separate atomic commits instead of writing one vague commit message.

### Examples
- `feat(auth): add refresh token rotation`
- `fix(checkout): prevent duplicate order submission on double click`
- `refactor(api): extract request validation into middleware`
- `chore(deps): bump typescript to 5.x`
- `docs(repo): update local setup instructions in readme`

## Issue and PR Guidelines

- Never create an issue.
- Never create a PR.
