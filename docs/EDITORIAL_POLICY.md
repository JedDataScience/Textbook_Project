# Editorial policy

Readers should be able to follow the reasoning, try the idea and verify the evidence. Apply this policy to every chapter, including captions, diagrams, datasets, interactive demonstrations, exercises and answers. Chapter structure and subject grouping remain flexible.

## Evidence and attribution

Choose sources suited to the claim. Prefer established textbooks for foundations, primary research or systematic reviews for empirical findings, and applicable standards or official documentation for technical behavior. University materials can supplement these sources. Use blogs, search results and AI suggestions as leads. Verify the underlying evidence directly.

- Read the relevant passage in the edition or version cited. Check its definitions, scope, assumptions and limitations. An abstract alone cannot establish details found only in the full text.
- Trace each substantive factual claim to evidence. Cross-check disputed, consequential or surprising claims against independent sources. Note credible disagreement and qualify conclusions accordingly.
- Distinguish established results, interpretations, analogies and original examples. Identify synthetic data. For real data, document provenance, version, units, transformations and reuse terms.
- Write in your own words. Credit adapted material and record licenses or permissions. Citation alone does not establish permission to reproduce a figure, exercise or dataset.
- Never invent sources, quotations, identifiers, page numbers or review credentials. If support cannot be verified, remove the claim or leave it in a draft with an explicit research note.

## Citations and chapter references

Use linked numbered citations near the supported statement as the initial convention. A single citation may cover a clearly bounded passage. Cite figures, data and models where readers encounter them. Explain which parts are original.

End every chapter with a **References** section listing the works actually cited, in order of first appearance. Reuse one number for repeated citations to the same work. Provide precise locators such as pages, sections, equations or figure numbers whenever available.

| Source | Details to record when applicable |
| --- | --- |
| Book | Author, title, edition, publisher, year and relevant chapter or pages |
| Paper | Authors, title, venue, year, volume, pages or article number and DOI |
| Standard or documentation | Issuing body, title, identifier, version, section and stable link |
| Dataset or web resource | Creator, title, release or update date, URL or DOI, access date for changing content and license |

### Citation keys

A citation key is the short ID that points to one source in the shared bibliography. Build it from the first author's family name, the year and the first main word of the title, in lowercase with no spaces or accents. Skip small words such as "a", "the" and "on". For example, Francis Galton's 1886 paper "Regression Towards Mediocrity in Hereditary Stature" becomes `galton1886regression`.

- For a source with no named author, use the publisher or organization's short name.
- For a source with no date, write `nd` in place of the year.
- If two sources would share a key, add `b` to the end of the second one, then `c`, and so on.
- Once a chapter uses a key, keep it. Renaming it breaks the citation.

Check that links resolve to the intended work and that every citation has a matching entry. Keep optional further reading distinct from evidence cited.

## Verify the teaching material

1. **Prose and notation** — Check definitions, factual statements, units, symbols and conditions against sources. Explain where a simplified explanation stops applying.
2. **Mathematics** — Verify formulas and derivations. Independently recalculate worked examples and check rounding, boundary cases and invalid inputs.
3. **Visuals and simulations** — State the learning objective, model, assumptions and limitations. Check labels, scales and units. Compare outputs with independently known results and test edge cases. Explain what a schematic animation omits.
4. **Practice** — Solve each exercise independently. Verify answers, hints, distractors and feedback. Account for equivalent answers and numerical tolerances when grading.
5. **Reading experience** — Check rendered equations, citation links, mobile layout, keyboard operation and text alternatives. Ensure readers can understand the central lesson without relying on color or motion alone.

## Review and publication

Keep a short review record per chapter in `research/fact-checks/<slug>.md`, starting from the [review record template](templates/review-record.md). Record the revision, actual review date, who or what performed each check, evidence locations, results and unresolved issues. A compact table is sufficient.

| Claim or item | Source and locator or independent check | Result and remaining work |
| --- | --- | --- |
| Example entry for a model | Compare with a hand-calculated case and a boundary case | Pending |

### Chapter status

Write the status at the top of the chapter file, as in `status: draft`. That line is the official status. Log each change in the review record.

| Value | Meaning | Public site |
| --- | --- | --- |
| `draft` | Starting point for every chapter. | Hidden |
| `research-in-progress` | Evidence is still being gathered. | Hidden |
| `author-verified` | The author has completed and recorded the checks. | Can be published |
| `independently-reviewed` | Someone other than the author completed a documented review. | Can be published |
| `expert-reviewed` | A subject-matter expert completed a documented review. Optional. | Can be published |
| `requires-updating` | A known issue warrants rechecking. | Flagged, or withdrawn if seriously misleading |

Reserve the two reviewed values for people who meet those descriptions. Identify the scope of any partial review.

Publish only after the author has verified the material, unresolved accuracy issues have been addressed and the chapter includes its references. AI assistance and automated tests can help find problems. Neither establishes that a source supports a claim or that a human reviewed it.

## Corrections

Give readers a way to report the chapter, passage, issue and supporting evidence. Investigate reports against the cited sources. Correct affected text, visuals, exercises and tests together. Recheck changed material, update the review record and document substantive corrections in release notes. Flag or withdraw seriously misleading material while it is being corrected.
