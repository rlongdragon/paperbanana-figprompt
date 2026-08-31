---
name: figprompt
description: Turn a method description plus figure caption into a single self-contained prompt for generating a publication-quality academic figure. Outputs the prompt only — it does not generate the figure. Hand the result to Codex (for SVG/TikZ/matplotlib code) or to an image model. Adapted from the PaperBanana pipeline. Trigger on /figprompt, "figure prompt", "paper diagram prompt", "幫我生圖表提示詞".
---

# figprompt

Compile a rough research description into one dense, unambiguous figure spec.

**You produce a prompt. You do not produce the figure.** Never call an image
tool, never write the SVG yourself, never render anything. The deliverable is
a single fenced block the user copies elsewhere.

## Step 0 — Gather input

Needed:

- **Content** — the method text, or bullet notes. For a plot: the raw data.
- **Visual intent** — the figure caption, or one sentence on what the figure
  must convey.

Infer the rest, state what you inferred, do not interrogate:

- **Domain** — agent/LLM, CV/3D, or theory. Drives the style override in
  `style-guide.md` §G.
- **Target format** — default `SVG`. Switch to `TikZ` if the user works in
  LaTeX and wants it inline, `matplotlib`/`plotly` for a data plot,
  `HTML+CSS` for a slide or web figure.
- **Reference figure** — if the user names or attaches one they admire, mine
  it for layout and palette and say so. Absent one, pick a layout metaphor in
  Step 1. Do not stall waiting for a reference.

Missing content or caption is the only reason to ask before proceeding.

## Step 1 — Plan the semantics

Before styling, fix what the figure *says*. Pick one organizing metaphor —
pipeline, layered stack, control loop, branching tree, hub-and-spoke, map —
and let it drive the layout.

Then enumerate:

- Every element, with its exact on-figure label.
- Every connection: source, target, and what flows along it.
- The reading order, normally left-to-right or top-to-bottom.
- What is deliberately omitted. A figure that mirrors the whole method is a
  bad figure; the caption defines the scope.

Fidelity to the source text outranks everything else. Invent no component
that the content does not support.

## Step 2 — Apply the style guide

Read `style-guide.md` in this skill directory and bind every abstract choice
to a concrete value:

- Literal hex codes, never "a light blue".
- Shape and corner radius per element.
- Line style and routing per connection, with the data-flow vs
  gradient-flow distinction made explicit.
- Font family and weight per text class; serif italic for math variables.
- Named icons where a convention exists (snowflake = frozen, flame =
  trainable).

Vagueness degrades the output. "Rounded rectangle, `#E6F3FF` fill, `#4A90D9`
1.5px border, 8px radius" beats "a nice blue box" every time.

Honour the domain override in §G — a theory figure styled like an agent
figure is wrong even if it is pretty.

## Step 3 — Self-critique before emitting

Check the spec against these, and fix what fails rather than reporting it:

- Does every element trace back to the source content? No hallucinations.
- Does the scope match the caption — nothing critical dropped?
- Are all example values (formulas, numbers, tensor shapes) actually correct?
- Is the caption text kept *out* of the figure itself?
- Do data flow and auxiliary flow use visibly different line styles?
- Any label likely to overlap or be obscured at print size?
- Is there a redundant colour legend that should be cut?
- For plots: is every data point enumerated with exact coordinates?

## Step 4 — Emit

Output exactly two things.

First, three to five lines of plain prose: the metaphor chosen, the palette
chosen, and any assumption you made. This is for the user, not for Codex.

Then one fenced code block — the whole prompt, self-contained, with no
reference to this conversation. Structure it as:

```
ROLE — expert scientific figure illustrator for a top-tier AI conference.

TASK — produce <format> for the figure specified below. Output only the
<format> source, no commentary.

CANVAS — dimensions, aspect ratio, background.

ELEMENTS — every node: id, label text, shape, size, fill hex, stroke hex,
stroke width, corner radius, position.

CONNECTIONS — every edge: from, to, routing (orthogonal/bezier), line style
(solid/dashed), colour, arrowhead, any operator glyph on the line, and any
edge label.

TYPOGRAPHY — font family, size, and weight per text class. Math in serif
italic.

LAYOUT — reading order, alignment, spacing, grouping containers and their
fills.

CONSTRAINTS — the amateur tells from the style guide, phrased as
prohibitions. No caption inside the figure. No text overlap. Distinct line
styles for data vs gradient flow.

VERIFY — render it, check every label is legible and unclipped at the stated
size, check no two elements overlap, fix and re-render before returning.
```

For a code target, add: make it a single self-contained file, no external
assets, no network fetches, embed fonts by family name with a fallback stack.

For an image-model target, drop the VERIFY and file-structure lines and write
the whole thing as flowing visual prose — diffusion models parse description,
not field lists.

## Notes

Length is a feature. A good spec here runs 600-1200 words. Under-specified
prompts produce generic figures; that is the failure mode this skill exists
to prevent.
