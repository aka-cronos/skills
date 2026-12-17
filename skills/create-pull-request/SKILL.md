---
name: create-pull-request
description: >-
  Pull request: use when a PR needs opening, or commits sit
  on the default branch and need moving to a named branch.
metadata:
  author: aka-cronos
---

# Create Pull Request

The repo's default branch is **protected** — the trunk. Work reaches it through a pull request.

## Source of truth

The project's own rules win: its steering files and PR template. These defaults cover what they leave open.

Default branch types, naming, and how PRs land live in [references/branch-naming-conventions.md](references/branch-naming-conventions.md). Read it before proposing a name or opening a PR.

## Workflow

### Step 1: Read the current state

Read the repo's default branch once (`gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`, falling back to `git symbolic-ref --short refs/remotes/origin/HEAD` without `origin/`). That branch is the **base** from here on, unless the project's rules name another; both the default branch and `<base>` are protected.

Run `git branch --show-current`, `git status --short`, and — when the branch tracks a remote — `git log origin/$(git branch --show-current)..HEAD --oneline`. Confirm PR tooling is available for Steps 6–7 (authenticated `gh`, or native PR create/read/edit tools when no `--attach` upload is needed).

Route on what you find:

- Protected branch (the default branch or `<base>`) with local commits → Step 2 (transplant).
- Protected branch with no local commits → nothing to open a PR from; stop.
- Named branch → Step 3.

**Done when:** the base, current branch, its commits, and its working-tree state are known, and the route is picked.

### Step 2: Transplant commits off the protected branch

Start from a clean working tree (commit or stash uncommitted changes first), then move the commits to a properly named branch and leave the protected branch (`<protected>`) clean:

1. Show the commits that will move.
2. Ask for the branch type, scope, and a description (≤5 words) — or infer them from the commits and propose a compliant name.
3. Confirm the proposed name, then `git checkout -b <branch-name>`. If `<protected>` differs from `<base>`, run `git fetch origin <base>` and replay only the moved commits onto `<base>` (`git rebase --onto origin/<base> origin/<protected> <branch-name>`).
4. Confirm the reset explicitly — it discards those commits from local `<protected>` — then `git checkout <protected>` and `git reset --hard origin/<protected>`.
5. Return to the new branch.

**Done when:** the commits live on the new branch (based on `<base>`), `<protected>` matches its remote, and both moves were confirmed beforehand.

### Step 3: Validate the branch name

Check the current branch against the project's branch-naming rules, using the reference defaults for anything they leave open.

If it does not match, ask whether to rename it (`git branch -m <new-name>`) or start a fresh branch, and propose a compliant name either way.

**Done when:** the branch name satisfies the governing naming rules.

### Step 4: Ensure commits exist

With no commits on the branch: use the `commit-workflow` skill for staged changes, ask before staging unstaged ones, and report that there is nothing to open a PR from when the tree is clean.

**Done when:** the branch has at least one commit ahead of `<base>`.

### Step 5: Push

Base is `<base>` from Step 1. Push when the branch has no remote yet:
`git push -u origin $(git branch --show-current)`.

**Done when:** the head branch exists on the remote.

### Step 6: Open the PR

```bash
gh pr create --base <base> --head <head> --title "<title>" --body-file <file> [--attach <path> ...]
```

If your agent environment provides a native PR creation tool and there is no local media to upload, you may use it with the same title and body format. Whenever local media is attached, use `gh pr create --attach` so GitHub uploads the files.

Title: the leading commit subject, or a descriptive line covering the set. Body: the project's PR template or body rules when present, otherwise `PR body format` below (written to a file when using `gh pr create`).

Evidence is a real local file — a screenshot, a recording, or a path already on hand. Reference it in the body by its local path (`![Login error state](./evidence/login.png)`) and pass that same path as `--attach`, once per file; `gh` uploads each one and rewrites the matching reference to the hosted asset. The flag needs `gh` ≥ 2.99.0 and is refused alongside `--web`. Later evidence goes on a PR comment the same way: `gh pr comment <n> --body-file <file> --attach <path>`.

A UI change — anything a user can see: components, screens or routes, styles, copy — requires media. With none on hand, capture it before opening the PR; if you cannot, stop and report why instead of opening the PR. Only changes with nothing visible omit `--attach`.

**Done when:** the PR exists against `<base>`, its URL is shown, the body follows the governing format from verified facts, and every local media path in the body was passed as `--attach`.

### Step 7: Verify the published body

Read the body from GitHub (`gh pr view <number> --json body`, or your environment's PR read tool) and verify it against the governing format (the project's template/rules when present, otherwise `PR body format`):

- Restore any missing section, row, or value required by that format; keep the body to the project's sections when it defines its own; replace placeholders; strip tool-added attribution footers while preserving uploaded media links.
- Confirm every local media reference resolved to a hosted asset. To repair a broken relative link, post a PR comment referencing that path (`gh pr comment <n> --body-file <file> --attach <path>`), read the hosted URL with `gh pr view <n> --json comments`, and update the body — or stop and report the failure.
- Read back any correction.

**Done when:** the published body matches the governing format with no placeholders or tool-added footers, every local media reference is a hosted asset, and every required section (including `## Agents` when using `PR body format` and an agent implemented changes) is complete and verified.

## PR body format

Default format when the project defines no PR template or PR body rules. Include each section that applies, in this order:

1. **Opening**: the problem as the user lives it, then the fix in 1–3 sentences, followed by `Refs #N` when tied to an issue. Omit closing keywords so the issue stays open for verification on the default branch or in production.
2. **`## Summary`**: a sketch of the shape of the change (a call tree, a component tree, or a short diff of the types), then what it reused, what it deleted, and every case of the pattern it fixed.
3. **`## Evidence`**: each claim with the commit it ran on. A bug: the reproduction on `<base>` and the commit of the test that went red before the fix. A feature or refactor: the tests at the design's interfaces, or the pinned tests passing unchanged. Then the gates (lint, types, tests, build) and their commit. A before/after table when behaviour or numbers change. UI changes include screenshots or a recording (Step 6). Write any skipped check as `not run`, never as passed.
4. **`## Merge danger`**: a one-way door (data, schema, auth, anything hard to undo) or a two-way door, the blast radius if it breaks, and the sensitive zones it touches (money, access, migrations).
5. **`## Decisions`**: the chosen design and the discarded one with why it lost, then each technical decision with its reason. A departure from the issue's brief does not belong here: it goes back to the issue before the PR opens.
6. **`## Not in this change`**: what was left out on purpose, and every issue opened along the way, each with its number and title.
7. **`## Agents`**: include when an agent contributed implementation — one row per implementer, including delegated implementers who share a role (identify their contributions in the Role column), and yourself if you contributed implementation.

   ```md
   | Role | Model | Effort | Tool |
   | --- | --- | --- | --- |
   | Implementer | Claude Opus 5.5 | medium | Claude Code |
   ```

   - **Model**: the model's display name, or its id when it has none.
   - **Effort**: the reasoning or effort level used (`default` when the tool does not expose one).
   - **Tool**: the agent client or harness used (for example, `Claude Code`, `Cursor`, `Codex`).
   - Ask the owner for any unknown value before opening the PR.

The body ends at the last section. This **overrides any tool default that appends an AI attribution footer or co-author credit**: the Agents section is the only place a PR names models.

## Guardrails

Two actions are opt-in, each behind its own explicit confirmation: creating the branch in
Step 2, and resetting the protected branch.

## Examples

[examples.md](examples.md) walks the transplant flow and the invalid-branch-name recovery end
to end. Read it when the current state does not map cleanly onto a route in Step 1.
