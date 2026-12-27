# 2. Use pull requests only for new chapters

- **Date:** 2026-12-27
- **Status:** Accepted
- **Replaces:** the pull request rules in [decision 1](0001-project-workflow.md)

## Why this came up

Decision 1 sent every change through a pull request, even a typo fix. For a solo passion project that was more process than the work needed.

## Decision

- Each new chapter gets one pull request, opened when it's ready to join the textbook.
- Everything else can be committed straight to `main`.
- Risky or multi-day work uses a branch, merged without a pull request.
- GitHub no longer requires pull requests on `main`. It still blocks deleting `main` or overwriting its history.
- Issues and decision notes are optional.

## What else was considered

**Keeping a PR for every change.** This gives every change a review step, but it slows down small fixes the most.

**Dropping PRs entirely.** This is the simplest option. Chapters are where mistakes in math or sources would mislead readers, so they still deserve a deliberate review.

## What follows from this

- Most changes no longer have a built-in review step, so reading AI-written changes before committing them matters more.
- Once the site exists, an automatic build on every push becomes the main safety net. A failed build should leave the live site as it was.
- If mistakes start reaching the live site, revisit this.
