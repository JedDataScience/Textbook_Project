# Content style guide

**Help readers see the idea as they learn the math.** When a relationship can be drawn, show it where the reader first needs it. Give the reader something specific to look for, then connect what they see to the words, symbols and calculations on the page.

These are defaults for individual chapters. Adapt the depth, order, examples and media to the question at hand. A chapter can stand alone, span several subjects or have no section yet. There is no prescribed length, outline or number of visuals. The [chapter template](templates/chapter.mdx) is a starting point, and its sections are optional. The [editorial policy](EDITORIAL_POLICY.md) applies to every chapter.

## Start with a question readers can picture

Open with a practical problem, short story or surprising observation. State what the reader will be able to explain or do by the end. Choose the level for this chapter and name the specific skills it assumes. Offer a short refresher or link where a prerequisite first matters.

Write like a knowledgeable colleague working through the problem with the reader. Use familiar language while keeping technical distinctions precise. Give a concrete example before generalizing. When you use an analogy, explain where it stops working.

Define technical terms on first use. Reuse those definitions in a shared glossary and offer short previews on hover, keyboard focus or tap. Keep the first explanation readable without opening a preview.

## Design the visual and the math together

While outlining, ask where the reader would have to imagine a change, comparison, hidden step or abstract relationship. Plan a visual for each place it would help. A quick annotated sketch can be enough. Use interaction when changing something helps the reader answer a question.

| Reader’s question | What to show | How to connect it to the explanation |
| --- | --- | --- |
| What does this symbol measure? | A labeled point, interval, area or group | Put the symbol beside the feature and substitute its value into the equation. |
| What changes when I adjust one input? | A graph with one adjustable parameter | Keep other inputs fixed and update the graph, equation and result together. |
| Why does this step work? | Two diagrams or a sequence the reader can advance | Highlight the part that changes alongside the corresponding line of the derivation. |
| How do these cases differ? | Aligned plots or a small comparison table | Keep scales and units consistent and name the difference to look for. |
| How does this process unfold? | A sequence of states with a worked example | Trace the same example through each state. Use plain labels when no math is involved. |

### Example — How far off was the prediction?

Suppose a delivery took **5 minutes**. A model predicted **3 minutes**. Was the prediction too high or too low, and by how much?

```text
         predicted       observed
             ▼               ▼
     2       3       4       5       6    minutes
             └──────────────►│
                +2 minutes
```

Read the arrow from the prediction to the observation. It points right by two minutes, so the model predicted too little time. We call this signed difference the **residual**.

$$
\underbrace{r}_{\text{residual}}
= \underbrace{y}_{\text{observed}} - \underbrace{\hat y}_{\text{predicted}}
= 5 - 3 = +2\text{ minutes}
$$

**Ask before revealing** — If the prediction moves to 6 minutes, which way will the arrow point? What sign will the residual have?

In the interactive version, keep the observation fixed. Let readers drag the prediction or enter a number. Update the arrow, substituted values and result in the same view. At 5, show coincident markers and a zero residual. At 6, the arrow points left and the equation reads $5 - 6 = -1$ minute. Explain that the model now predicts one minute too much.

This is a small, invented example of the teaching approach. A published chapter would cite the definition and follow the usual verification process.

## Keep the reasoning easy to follow

- **Build intuition first.** Move from the problem to a picture and a numerical example, then generalize to a formula. Reuse the same values, symbols and units across the explanation, visual, code and exercise.
- **Show the essential derivation inline.** Explain why each important step follows. Offer an expandable, complete walkthrough for intermediate algebra, proofs or advanced detail. Keep assumptions and conclusions visible.
- **Explain the result.** Translate the answer back into the original problem. Try a boundary case or counterexample when it clarifies the limits of the method.
- **Guide the eye.** Label features directly, keep scales stable during comparisons and use a caption to tell readers what to notice. Pair color with text, shape or line style.
- **Let readers control the pace.** Start with a meaningful example. Label controls and units, offer reset and allow readers to pause or step through motion. Provide keyboard controls, reduced motion and a text or table alternative that communicates the same finding.

## Practice and programming

Place practice near the idea it tests. Choose from predictions, interactive experiments, multiple-choice questions, numerical problems, written explanations, coding exercises, case studies and end-of-chapter challenges. Select the formats that serve the learning goal. Offer hints and revealable solutions that explain the reasoning, including why a plausible wrong answer might be tempting.

When programming applies, include **both a from-scratch implementation and a library implementation**. Use the same small input for both so readers can compare results with the visual and the hand calculation.

1. Implement the key steps directly. Connect the code to the equation or diagram using recognizable variable names and a trace of one example.
2. Solve the same problem with an established library. Explain relevant defaults, inputs and outputs.
3. Show the expected results side by side. Verify agreement or explain differences such as rounding or a different convention. Invite readers to change one input and predict the outcome.

Choose the language and library for the subject. Keep the explanation usable without running code. Skip programming when it adds no insight.

## Layout and references

Use one continuous scrolling article by default. Combine the clear navigation of technical documentation with the generous spacing and detailed figures of a scientific publication. Use descriptive headings, a floating table of contents, section links and a reading progress indicator. On small screens, collapse navigation and place each visual directly below the sentence that introduces it.

Give prose a comfortable line length. Let figures use extra width when detail warrants it. Keep the active visual and its equation visible together wherever possible, including when a reader adjusts a control.

Use linked numbered citations such as `[1]` with a short source preview available by hover, focus or tap. Keep a direct link to the full entry. End each chapter with **References** in first-citation order, including sources for visual models, data and code where applicable.

## Before handing off a chapter

Read it once from the learner’s perspective. Can you tell what to look at, connect each symbol to its meaning, predict a change and explain the result? Try the same path on a narrow screen and without dragging, hovering or playing an animation. Then complete the [editorial checks](EDITORIAL_POLICY.md#verify-the-teaching-material).
