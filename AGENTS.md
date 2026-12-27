# Working on this textbook

Read [README.md](README.md) for the project direction. Before writing, reviewing or changing educational material, read the [content style guide](docs/CONTENT_STYLE_GUIDE.md) and [editorial policy](docs/EDITORIAL_POLICY.md).

Follow [CONTRIBUTING.md](CONTRIBUTING.md) for branches and commits. Only new chapters need a pull request. Other changes can go straight to `main` once the author approves them, so show the author what changed before pushing. Read the [decision records](docs/decisions/) before changing the workflow or layout, and add one when a choice would be hard to reverse or puzzling later.

## Keep the scope local

- Work on the requested chapter or feature. Preserve unrelated work. Do not invent a syllabus, chapter count, global numbering scheme or mandatory sequence.
- Allow uncategorized chapters and overlapping subjects. Treat machine learning and statistics as examples. Preserve published URLs when changing navigation.
- Adapt the style guide to each chapter. Plan visual explanations alongside the math wherever they help. When programming applies, show both from-scratch and library implementations using the same example.
- Distinguish proposed tooling from installed software. Inspect the repository and package scripts before running commands. Add dependencies only for a concrete need.

## Writing and research

- Identify the reader’s question, assumed knowledge and intended outcome. Explain unfamiliar terms and symbols when introduced. Link prerequisites only when relevant.
- Consult the original sources and verify their relevant passages. Never cite from memory, search snippets or AI output. If evidence is inaccessible or conflicting, record the gap and keep affected material in draft.
- Follow the editorial policy for claim-level citations, end references, review notes and corrections. Keep citation keys stable. Never invent evidence, reviewers, dates or approval.
- Write original prose, examples and graphics. Check reuse terms before including external assets or data.
- Choose interactions that answer a learning question. Include practice with feedback. Avoid imposing a fixed number of sections, widgets or exercises.

## Implementation and handoff

- Prefer static content for explanations. Load interactive code only where needed. Keep model logic independently testable. Provide accessible alternatives to visual or pointer-only interactions.
- Check changed claims, citations, calculations, solutions and model behavior. Run relevant available tests and builds. Check the rendered chapter, links, math, keyboard controls and narrow screens when a site is available.
- Report what changed, what was checked and what remains unverified. Distinguish automated checks, AI-assisted review and human review. Do not promote a draft based on passing software tests alone.
- Keep draft content out of public builds, navigation and search. Do not create release tags, push or deploy unless requested.
