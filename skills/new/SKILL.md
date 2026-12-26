---
name: new
description: Create a new project from a base repository (`dfliess/we-base` unless told otherwise) - clone its latest tag, write the project's rules, change the brand, check it, and publish to GitHub only after an explicit yes. Use when the user wants to start a product on the base. For a project with no base, use `/we:setup`.
argument-hint: "[project name] [another base: owner/repo or git URL]"
---

<what-to-do>

Create a project from the base. **The base's README, at the tag you start from, has the steps**, in its section about projects built on it. Read it in the clone and follow it; where it differs from what you remember, it wins. This skill sets the order, the questions, the checks and where to stop.

1. **Check access.** The base is `dfliess/we-base`, or the one in `$ARGUMENTS`. Run `git ls-remote --tags <base url>`. `dfliess/we-base` is private: if it fails, say that the user needs access to it, or another base, and stop.

2. **Ask**, in one round of plain chat, for what the arguments don't say. Then wait for the answers:
   - The project's name, as people will read it and as a repository name.
   - The GitHub owner, a user or an organization.
   - The local directory. It must not exist yet, or be empty.
   - What the product is, who uses it, its rules, and who approves a merge and a deploy.
   - The brand: tagline, colors and logo. Any of them can stay as the base's placeholder for now.

3. **Clone and start from the latest tag**, the highest `vX.Y.Z` with no suffix. Read the README, `AGENTS.md` and `docs/agents/` there. Turn off pushes to the base now, wherever the README puts that line. Leave for step 7 every command that reaches GitHub, even if the README has it earlier.

4. **Make the project's own changes**, all the ones the README lists:
   - Write `docs/agents/project.md` from the answers alone. Ask about a gap, or leave it out and say so; never invent a rule.
   - Change the brand as [Brand](#brand) says.

5. **Check.** Install, run the formatter (a longer name can break a line), then lint, check-types and the tests the brand touches. Fix what your changes broke. If the untouched tag fails the same way, it is the base's problem: report it and stop. Then commit on `main`; let the git hooks run.

6. **Show what will be created**, and stop:
   - The local directory, the base's tag, `git show --stat`, and the text of `docs/agents/project.md`.
   - What the checks said, and every place where the base's name or placeholder brand stays, with the reason.
   - The exact commands that reach GitHub: the repository with its owner, name and visibility, the push, and each setting they change.

   Ask whether to run them. Only an explicit yes to this question, in this conversation, counts: the request to create the project does not, and neither does a yes to something else.

7. **After the yes**, run exactly those commands. If the repository already exists or one fails, stop and say what was done and what was not. Without the yes, leave the project local and give the commands to run later.

End with the repository's link, what is still a placeholder, and `/we:update` as the way to bring the base's next versions.

</what-to-do>

<supporting-info>

## Brand

`git grep` for the base's name finds more than the brand. For each match:

- **Change** what a person reads: screens, page titles, mails, sign-in, the API's title and error messages. The base's tagline is brand text too, and the grep does not find it.
- **Change with it** the tests, stories and specs that check that text.
- **Leave** the internal name the README says to keep, ADRs, code comments, and migrations. Each needless edit is a future conflict, and an applied migration must not change.

A new logo needs a drawing from the user, or their ok on yours. Check that text on new colors keeps its contrast in light and dark mode.

## Limits

- Never push to the base, or to any remote before the yes.
- Keep the repository private unless the user asks for a public one. If the base is private, say first that a public project publishes the base's code and history.
- Don't delete the sample code, add features or choose hosting: that is the project's first work, with its own issues.
- Keep the base's history. The clone's common commit is what lets `/we:update` merge.

</supporting-info>
