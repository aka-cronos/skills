# PR Workflow Examples

## Example 1: Transplanting commits off `main`

**State:** on `main`, two commits ahead of `origin/main` — "feat(auth): add login form" and
"feat(auth): add validation".

**Run:**

1. Show both commits and ask for type and scope. User: "feature, authentication".
2. Propose `feature/auth-login-form` → confirm → `git checkout -b feature/auth-login-form`.
3. Ask: "Reset `main` to `origin/main`? This discards those commits from local `main`.
   (yes/no)" → confirm → `git checkout main && git reset --hard origin/main`.
4. `git checkout feature/auth-login-form && git push -u origin feature/auth-login-form`.
5. Base is `main`.
6. Create with this body file:

   ```markdown
   Signing in today means waiting for an emailed link; people who check mail on another device give up. This adds an email and password form as the entry point of the auth flow.

   Refs #12

   ## Summary

   `routes/login.tsx` → `LoginForm` → `signIn()` (existing, `lib/auth/session.ts`). Reuses the field schema from `lib/auth/input.ts`; deletes nothing.

   ## Evidence

   - `login.test.tsx` covers invalid credentials and a successful sign-in, green on `a1b2c3d`.
   - Gates (lint, types, tests, build) green on `a1b2c3d`.
   - ![Login error state](./evidence/login-error.png)

   ## Merge danger

   Two-way door: a new route, no schema change. Touches access (sign-in).

   ## Decisions

   - Validation runs on the client and again in `signIn()`, which already owned it, rather than in a new route action.

   ## Not in this change

   - Password reset: #14 "auth: reset a forgotten password".

   ## Agents

   | Role | Model | Effort | Tool |
   | --- | --- | --- | --- |
   | Implementer | Claude Opus 5.5 | medium | Claude Code |
   ```

   Passed with `--attach ./evidence/login-error.png`. No attribution footer.

## Example 2: Branch name off-convention

**State:** on `my-feature-branch` with commits ready.

**Run:**

1. Validation fails — no recognized type prefix.
2. Tell the user: "`my-feature-branch` doesn't match the conventions; it should look like
   `feature/<scope>-<description>`."
3. Ask: "Rename this branch or create a new one? (rename/new)"
4. Rename → `git branch -m feature/<scope>-<description>`. New → run the Example 1 transplant.
5. Continue from Step 4.
