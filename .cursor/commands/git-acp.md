# git-acp

Run the full flow in one go: add → commit → push (with branch creation).

## Instructions

### 1. Add

1. Run `git status` and `git diff` to review changes.
2. Stage the relevant changes: `git add -A` (or specific files if the user specifies).
3. Do not stage unrelated files (build artifacts, temp files, secrets).

### 2. Commit

1. Run `git diff --staged` to confirm what will be committed.
2. Check `git log --oneline -10` to match the repo's commit message style (this repo uses an emoji prefix, e.g. `:hammer: Update source`).
3. Create the commit with a short, clear message describing the "what" and "why": `git commit -m "<message>"`.

### 3. Push

1. Check the current branch: `git branch --show-current`.
2. **Before pushing, create a short branch based on the changes:**
   - Derive a concise, descriptive branch name in kebab-case from the change (e.g. `fix-auth-token`, `add-git-commands`).
   - Optionally prefix by type: `feat/`, `fix/`, `chore/`, `refactor/`.
   - Create and switch to it: `git checkout -b <branch-name>`.
   - Skip this step only if the user explicitly wants to push the current branch as-is.
3. Push with upstream tracking: `git push -u origin <branch-name>`.
4. Confirm the push succeeded.

## Notes

- Each commit should be one complete logical change.
- Never push directly to `main` — always work on a dedicated branch.
- If the push is rejected, run `git pull --rebase` then push again.
- Do not use `--force` unless the user explicitly asks for it.
