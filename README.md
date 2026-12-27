# Interactive textbook

A growing collection of long-form, interactive chapters about concepts I’m learning. Each chapter should help a reader understand an idea, experiment with it, practice using it and check the evidence behind the explanation.

**Project status** — Planning and editorial guidelines. The site, dependencies, tests and deployment workflows have yet to be set up.

## How the collection grows

Start with one question worth exploring. Publish one chapter at a time. There is no fixed chapter count, required reading order or expectation that every topic fits into a single curriculum.

Machine learning and statistics are possible sections. A chapter can stand alone, appear under several subjects or move between sections as the collection grows. Give it a stable address such as `/chapters/least-squares/` so reorganizing the navigation keeps existing links working. Link prerequisites and related topics when they genuinely help.

For example, a chapter on least squares could ask what makes one line fit a set of points better than another. Readers could move the line, watch the squared errors change, then predict what happens when they move a single point. The same chapter could appear under statistics and machine learning.

## Reading experience

Build the explanation around what readers can see and try. Wherever possible, pair the math with a visual so readers can see how changing a value affects both the picture and the equation. The [content style guide](docs/CONTENT_STYLE_GUIDE.md) gives a worked example and flexible chapter conventions.

- Support long reading sessions with clear headings, in-page navigation, readable typography and responsive layouts.
- Place diagrams, adjustable graphs, simulations or animations near the ideas they explain. Load heavier components as needed.
- When programming helps, compare a from-scratch implementation with a library solution on the same input.
- Include meaningful practice with worked solutions or explanatory feedback. A prediction or short exercise can work as well as a quiz.
- Make important explanations available without operating a widget. Support keyboard navigation, reduced motion and text alternatives.
- Connect claims to numbered citations and finish each chapter with its own references. See the [editorial policy](docs/EDITORIAL_POLICY.md).

The planned reading layout includes a floating table of contents, reading progress, a shared glossary and interactive previews for terms and citations. Possible later features include dark mode, bookmarks saved on the device, concept maps, full-screen experiments and a way to report errors through GitHub Issues.

## Proposed technology

| Area | Starting choice | Purpose |
| --- | --- | --- |
| Site | Astro, with Starlight as an option | Generate static pages. Evaluate Starlight for search and navigation against the desired reading layout. |
| Writing | MDX | Combine Markdown prose with reusable interactive components. |
| Interactivity | React and TypeScript | Run exercises and simulations in the browser. Keep calculations separate from rendering for testing. |
| Styling | CSS, optionally Tailwind CSS | Provide a consistent reading experience across screen sizes. |
| Equations and diagrams | KaTeX and Mermaid | Render mathematical notation and structured diagrams. |
| Visualizations | D3.js, Plotly.js, Three.js | Choose by need for custom graphics, scientific plots or 3D scenes. |
| Animation and code | Motion or GSAP, Pyodide | Optional tools for animation or browser-based Python exercises. |
| References | Zotero, BibTeX, Citation.js and CSL | Collect sources, version bibliographic data and format citations and chapter bibliographies. |
| Testing | Vitest and Playwright | Check calculations, simulations, navigation and exercises. |
| Publishing | Git, GitHub Actions and GitHub Pages | Track changes, validate releases and host the static site. |

Start with Git, Node.js LTS and npm. Pin the Node version and commit the lockfile when scaffolding the site. Install specialized libraries only when a chapter needs them. The initial design needs no Docker, database or application server. Revisit hosting if accounts, synchronized progress or server-side execution become necessary.

## Adding a chapter

1. Choose a concept, a reader question and what the reader should be able to do afterward.
2. Research the topic and record evidence using the [editorial policy](docs/EDITORIAL_POLICY.md).
3. Draft a standalone explanation. Add examples, visuals and practice suited to the topic.
4. Check the prose, examples, interactions, answers and references. Record what was verified and what remains open.
5. Preview on desktop and mobile, then publish when the chapter passes review.

Each new chapter joins the textbook through one pull request. Other changes can go straight to `main`. [CONTRIBUTING.md](CONTRIBUTING.md) walks through the routine. [AGENTS.md](AGENTS.md) guides AI-assisted work.

## Repository layout

These exist now:

```text
README.md            project direction
AGENTS.md            rules for AI helpers
CONTRIBUTING.md      how a change gets from idea to main
docs/
  CONTENT_STYLE_GUIDE.md   how chapters teach
  EDITORIAL_POLICY.md      how facts and sources get checked
  decisions/               what was decided and why
  templates/               starting files for chapters and review records
```

These are planned and get added when something needs them:

```text
research/
  references.bib           shared bibliography
  fact-checks/<slug>.md    review record for each chapter
src/
  content/chapters/<slug>/
    index.mdx              the writing
    visuals/               visuals only this chapter uses
  components/              visuals and interface parts shared by chapters
  lib/                     calculations, kept separate so they can be tested
tests/
```

A `<slug>` is the short name in a chapter's address, such as `least-squares`. A visual starts in its chapter's folder and moves to `src/components/` when a second chapter needs it.

## Planned publishing workflow

- Preview locally with `npm run dev` once the site is configured. Check every push and every chapter pull request without changing the public site.
- Run the build, citation checks, calculation tests and browser tests in GitHub Actions. Keep drafts out of public output and search indexes.
- Publish by pushing a release tag such as `v0.1.0` on a reviewed commit. Configure the Pages environment to allow release tags. Have Actions validate the tag and commit, repeat checks, build the tagged revision and deploy the static output to GitHub Pages.
- Use patch releases for corrections, minor releases for new chapters or exercises and major releases for substantial reorganizations. Record changes and corrections in GitHub Releases or a changelog.

Tags version the whole site. Start with one live edition. Hosting older editions at separate URLs would require additional build and deployment work. A custom domain can come later.
