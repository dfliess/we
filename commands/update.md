---
description: Bring a new version of the base into a project built on it, and open a draft PR that must be merged with a merge commit.
argument-hint: "[tag, the latest by default]"
---

Bring a tag of the base into this project. Running this command approves one issue, one branch, its push and one draft PR in the project's own repository, and nothing else.

**The base's README, at the tag you bring, has the steps**, in its section about projects built on it. Read it with `git show <tag>:README.md`: the project may have rewritten its own copy. Where it differs from what you remember, it wins. This command sets the order, the checks and where to stop.

## 1. Before changing anything

Stop and explain if one of these fails:

- `git status --porcelain` is empty, and no merge or rebase is in progress. Don't stash or commit the user's work.
- The remote `base` exists. Git does not copy remotes, so a fresh clone of the project lacks it: ask for the base's URL, offering `dfliess/we-base`, and add it. If its push URL is not turned off, turn it off as the README says.
- `git fetch base --tags` works. The base can be private (`dfliess/we-base` is): a failure usually means missing access. If a tag clashes, stop; never force it.
- `main` matches `origin/main` after a fetch, and shares history with the tag (`git merge-base`).
- The tag is `$ARGUMENTS`, or the highest `vX.Y.Z` with no suffix. If `main` already contains it, there is nothing to do.

Read the message of every tag between the project's version (the highest base tag merged into `main`) and the new one: it says what a project has to do to update. Read `docs/agents/project.md` too.

## 2. Rehearse the merge

`git merge-tree --write-tree --messages main <tag>` lists the conflicts without touching a file. Settle only these:

| Conflict | Result |
|---|---|
| The lockfile | As the README says |
| `docs/agents/project.md` | The project's |
| A file the project deleted on purpose, such as the sample resource or Dependabot's settings | Still deleted |
| Lines where the project changed only the brand | The base's new text with the project's brand |

**With any other conflict, stop here**, before the issue and the branch. For each file, say what the base changed, what the project changed and why (`git log` on both sides), and what you recommend. Go on once the user has decided each one. When unsure whether a conflict is in the table, it is not.

If `git log main` shows an earlier update to a tag that `main` does not contain, that update was squashed or rebased, and its conflicts come back. Say so and stop: settling them again hides the cause.

## 3. Merge

1. Create the issue, following the project's rules for issues: the version, what it brings and what the project has to do.
2. Branch from `main`. The "Branch name" check in the tag's CI workflow has the accepted pattern, and the README an example with the issue's number.
3. Merge the tag with a merge commit and a message of your own that passes the commit rules, such as `chore: merge base v0.3.0`. The default one copies the tag's message, where a "Closes #5" would close this project's issue 5.
4. If the conflicts differ from the rehearsal, run `git merge --abort` and go back to step 2.
5. Install, and commit the lockfile if it changed. Do what the tags' messages ask for. Ask first if it needs a decision, a secret or a deploy.

## 4. Check

1. The README's drizzle checks. `git status --porcelain` must stay empty after them. If the check fails or a migration appears, stop: don't commit it, or edit a migration that already exists.
2. New texts from the base that say its name to a person: put the project's.
3. Lint, check-types and the whole test suite. Run it here, because CI may skip tests on a draft.

Fix what the merge itself broke, in its own commit. If a test also fails on `main`, or passing it means changing what the base or the project does, stop and explain. Never skip a test or loosen a rule.

## 5. Open the draft PR

Push the branch to `origin` and open the PR as a draft. Its body closes the issue and says:

- The versions, from and to, and what the project has to do when it deploys: variables, migrations.
- Each conflict and how it was settled.
- What ran and its result, and what did not run.
- First line, in bold: **Merge with a merge commit (`gh pr merge --merge`), never squash or rebase**, or the next update repeats every conflict.

If `gh repo view --json mergeCommitAllowed` says false, tell the user, and give the setting to change instead of changing it.

Then stop. Don't mark the PR ready or merge it.

## Never

- Squash or rebase the update, or cherry-pick from the base.
- Push to the base. A fix for the base itself goes there first, as its `docs/agents/base.md` says.
- Leave a half-done merge. When you stop after step 2, say which branch and issue exist and what is left.
