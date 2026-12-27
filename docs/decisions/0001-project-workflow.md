# 1. Use a light pull request workflow

- **Date:** 2026-12-27
- **Status:** Partly replaced by [decision 2](0002-relaxed-solo-workflow.md), which limits pull requests to new chapters. The folder layout and order of work still apply.

## Why this came up

This is a one-person passion project, built with help from AI agents. It should follow real software practices and stay organized enough to follow along with. The process also has to be light enough to keep using.

## Decision

- Every change reaches `main` through a pull request. GitHub blocks direct pushes.
- PRs don't require an approval, because GitHub doesn't let you approve your own.
- PRs are squash merged, so each one becomes a single commit on `main`.
- Guides live in `docs/`. `README.md`, `AGENTS.md` and `CONTRIBUTING.md` stay at the top level, where people and tools look for them.
- Each chapter gets its own folder, so its text and visuals stay together.

## What else was considered

**Committing straight to `main`.** This is the fastest option, but there's no natural point to stop and review, which matters when AI agents write some of the changes.

**A full team process** with sprints, a project board and a separate `develop` branch. Those help several people coordinate. For one person they're mostly upkeep.

## What follows from this

- Even a small fix needs a branch and a PR.
- Nobody else has to approve a change, so reading your own PR carefully is the main safeguard.
- Once the site exists, its automated checks should also have to pass before a PR can merge.
- Order of work: this workflow, then a bare site, then the simple linear regression chapter, then shared components drawn from what that chapter needed.
