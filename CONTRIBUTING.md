# How changes get made

Every change follows the same path, whether it's a new chapter, a site feature or a typo. `main` always holds finished, reviewed work.

**One idea = one issue = one branch = one pull request.**

## Terms

- **Issue** — a to-do item on GitHub.
- **Branch** — a separate line of work, so unfinished changes stay out of `main`. Each Conductor workspace has its own branch.
- **Pull request (PR)** — a proposed change you can read through before it joins `main`.
- **Squash merge** — combines all of a PR's commits into one, so `main` reads as a list of finished changes.

## The routine

1. **Open an issue.** Say what you want and how you'll know it's done. Small fixes can skip this step.
2. **Start a workspace.** Create a new Conductor workspace from `main`. It makes the branch for you.
3. **Do the work.** Commit whenever something works. The commits get squashed later, so they don't need to be tidy.
4. **Open a PR.** Fill in the checklist. Write `Closes #12` in the description to close issue 12 when the PR merges.
5. **Review it yourself.** Read every changed line under **Files changed** on GitHub. If you can't explain a line, ask about it before merging.
6. **Squash and merge**, then delete the branch.
7. **Update your main copy.** In your Desktop project folder, run `git pull`.

If a PR grows a second idea, move that idea to its own issue. Small PRs are easier to review and to undo.

## PR titles

Each PR title becomes a line in the history of `main`. Start it with the kind of change:

| Prefix | Use it for | Example |
| --- | --- | --- |
| `chapter:` | Writing or correcting a chapter | `chapter: draft simple linear regression` |
| `feature:` | Site features and shared components | `feature: add floating table of contents` |
| `fix:` | Something broken | `fix: correct residual sign in the drag demo` |
| `docs:` | Guides, templates and decisions | `docs: add chapter template` |
| `setup:` | Tools, dependencies and automated checks | `setup: create the Astro site` |

## Chapters

A chapter can take several PRs, such as research, then a draft, then its visuals. It can merge into `main` as a draft, as long as drafts stay off the public site. This repository is public, so anyone can still read a draft on GitHub.

Follow the [content style guide](docs/CONTENT_STYLE_GUIDE.md) while writing and the [editorial policy](docs/EDITORIAL_POLICY.md) while checking.

## Recording decisions

When you make a choice you might question in six months, add a short file to [`docs/decisions/`](docs/decisions/). Number it in order and cover what you decided, what else you considered and why. If you change your mind later, add a new record and link it from the old one.
