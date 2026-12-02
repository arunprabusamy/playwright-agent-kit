# Agents.md

## Rules

Before making changes, read the rule files that match your task. Do not rely on memory of the rules; open the file.

| When you are...                                               | Read first                     |
| ------------------------------------------------------------- | ------------------------------ |
| Creating or modifying a page object (anything under `pages/`) | `.agent/rules/page-objects.md` |
| Creating or modifying a test case (anything under `tests/`)   | `.agent/rules/test-cases.md`   |

If a task touches both (for example, a new test that needs a new page object), read both files.

If two rules appear to conflict, `page-objects.md` governs page-object code and `test-cases.md` governs test code. Ask the user instead of guessing.

## Guardrails

Automated checks (ESLint rules, a pre-commit gate and a Claude Code hook) enforce the rules above. Never turn them off to get your work past them; read `.agent/hooks/README.md` for what they cover and when disabling one is allowed.

## Authentication and fixtures

- Login runs once in the `setup` project (`tests/auth.setup.ts`), and every browser project reuses the saved session. Tests start logged in by default.
- When creating a new test, log in first, then inspect the page, so the elements match what the test will see. If the test uses `freshPage`, inspect it logged out.
- Use `freshPage` (`fixtures/pages.fixture.ts`) for a clean page with no stored session. It is the way to run a UI test without login.
- Use `unauthRequest` (`fixtures/api.fixture.ts`) for API tests without a token. There is no fixture named `unauth`.

## Code comments

- Match the comment style and density of the surrounding code.
- Add a comment when the WHY is not obvious: a workaround, a hidden constraint,
  or something that looks wrong but is intentional.
- Don't comment what the code already says. Don't guess reasons.
- Prefer a clearer name or test.step() over a comment.
- Fix or delete comments that are wrong or outdated.
- No commented-out code.

## Tooling

- Use the project's `@playwright/cli` (`npx playwright-cli`) for inspecting live pages and capturing snapshots. Try the CLI first.
- Use Playwright MCP only if the CLI cannot do the job or fails to run. When you do, add a comment explaining why MCP was needed.
