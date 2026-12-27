# How changes get made

This is a solo project, so the routine is short. New chapters get a careful review in a pull request. Everything else goes straight to `main`.

| Kind of work | What to do |
| --- | --- |
| New chapter | Write it on a branch, then open one pull request when it's ready to join the textbook |
| Chapter fixes, docs, styling and small features | Commit straight to `main` |
| Risky work, or anything that takes several days | Use a branch, then merge it yourself without a pull request |

## Terms

- **Commit** — a saved set of changes with a message saying what they do.
- **Push** — upload your commits to GitHub.
- **Branch** — a separate line of work, so unfinished changes stay out of `main`.
- **Pull request (PR)** — a page on GitHub for reading through a branch's changes before they join `main`.

## Habits that apply to everything

- **Make small commits.** One change per commit is easy to find and easy to undo.
- **Read every change before committing it**, especially anything AI wrote. `git diff` shows what changed. If you can't explain a line, ask about it first.
- **Preview the site before pushing**, once there is one.
- **Fix a failed build first.** Once the site exists, GitHub should build it on every push. A failed build should never replace the live site.

## Everyday changes

```bash
git switch main
git pull                      # get the latest version first
# ...make your change...
git diff                      # read what changed
git add <files>
git commit -m "fix: correct residual sign in the drag demo"
git push
```

In a Conductor workspace, you're on the workspace's own branch. Commit there, then run:

```bash
git pull --rebase origin main   # put your commits on top of the latest main
git push origin HEAD:main       # send them straight to main
```

To undo a commit you've already pushed, run `git revert <commit>` and push again. It adds a new commit that reverses the old one, so no history is lost.

## New chapters

1. Start a branch, such as `git switch -c chapter/linear-regression`, or a new Conductor workspace.
2. Copy the [chapter template](docs/templates/chapter.mdx) and the [review record template](docs/templates/review-record.md).
3. Write and commit as you go. Follow the [content style guide](docs/CONTENT_STYLE_GUIDE.md).
4. Do the checks in the [editorial policy](docs/EDITORIAL_POLICY.md) and record them.
5. Push the branch with `git push -u origin HEAD`, then open a PR and work through its checklist.
6. Choose **Squash and merge**, which turns the branch into a single commit on `main`. Then delete the branch.

This repository is public, so anyone can read a branch once you push it, even if the chapter isn't on the site.

## Commit messages

Start each message with the kind of change. PR titles work the same way.

| Prefix | Use it for |
| --- | --- |
| `chapter:` | Writing or correcting a chapter |
| `feature:` | Site features and shared components |
| `fix:` | Something broken |
| `docs:` | Guides, templates and decisions |
| `setup:` | Tools, dependencies and automated checks |

## Optional

- **Issues:** open one for anything you'd otherwise forget.
- **Decision notes:** add a short file to [`docs/decisions/`](docs/decisions/) for big choices you might question later, such as which site framework to use.
