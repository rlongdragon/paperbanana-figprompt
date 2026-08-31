# NeurIPS-grade Figure Style Guide

Condensed from PaperBanana `style_guides/neurips2025_diagram_style_guide.md`
(Google LLC, Apache-2.0). Use as hard constraints when writing a figure spec.

## Overall look

"Soft Tech & Scientific Pastels." Light, high-value backgrounds organize
complexity; saturation is reserved for the few active/critical elements.
Balance clean modularity (clear separation of parts) with narrative flow
(clear left-to-right progression).

## A. Color

**Zone backgrounds** (encapsulate a stage or environment) — very light
desaturated pastels, ~10-15% opacity:

| Name | Hex | Feel |
|---|---|---|
| Cream / Beige | `#F5F5DC` | warm, academic |
| Pale Blue / Ice | `#E6F3FF` | clean, technical |
| Mint / Sage | `#E0F2F1` | soft, organic |
| Pale Lavender | `#F3E5F5` | distinctive, modern |

Alternative (~20% of papers): white background with coloured **dashed**
borders — high-contrast minimalist, common in theory papers.

**Functional elements** — medium saturation. Pair blue/orange, green/purple,
or teal/pink. Colour encodes **status**, not component type:

- Trainable → warm tones (red, orange, deep pink)
- Frozen / static → cool tones (grey, ice blue, cyan)

**Highlights** — high saturation (primary red, bright gold) is reserved
strictly for Error/Loss, Ground Truth, or the final output. Nothing else.

## B. Shapes

"Softened geometry": sharp corners for data, rounded corners for processes.

- **Process nodes** — rounded rectangles, corner radius 5-10px. Dominant
  shape (~80%) for layers and steps.
- **Tensors** — 3D stacks/cuboids to imply volume (B x H x W); flat
  squares/grids for matrices, tokens, attention maps.
- **Cylinders** — databases, buffers, memory only.
- **Macro-micro pattern** — a solid light container holds the global view,
  with one module connected by lines to a zoomed-in breakout box.
- **Borders** — solid for physical components; dashed for logical stages,
  optional paths, or scopes.

## C. Lines and arrows

- **Orthogonal / elbow** connectors for network architectures (precision).
- **Curved / bezier** for system logic, feedback loops, high-level data flow.
- **Solid black/grey** = forward data flow.
- **Dashed** = auxiliary flow: gradients, skip connections, loss computation.
- Place operators directly on the line or intersection: (+) add,
  (x) concat/multiply.
- Never use the same line style for data flow and gradient flow.

## D. Typography

Strict separation between labelling and math:

- **Module labels** — sans-serif (Arial, Roboto, Helvetica). Bold for
  headers, regular for details.
- **Math variables** — serif (Times/LaTeX default), italic. If it appears in
  an equation (x, theta, L), it must be serif italic in the figure too.

## E. Icons

- Trainable: flame, lightning. Frozen: snowflake, padlock, greyed stop sign.
- Inspection: magnifier. Compute: gear, monitor.
- Text/prompt: document, chat bubble. Image: an actual thumbnail, not a
  grey square.

Icons carrying conventional meaning (snowflake = frozen, flame = trainable)
must not be swapped for decoration.

## F. Amateur tells — avoid

- PowerPoint-default look: preset blue/orange with heavy black outlines.
- Font mixing: Times New Roman on an "Encoder" label reads as 1990s.
- Inconsistent dimension: randomly mixing flat 2D boxes and 3D isometric
  cubes. (2D for logic + 3D for tensors is fine; random is not.)
- Saturated yellow/blue grouping backgrounds.
- Ambiguous arrows: identical style for data flow and gradient flow.
- The figure caption baked into the image. Caption stays outside.
- A colour-coding legend in text form when the colours are self-evident.

## G. Domain overrides

**Agent / LLM papers** — illustrative, narrative, friendly, slightly cartoony.
UI aesthetics: chat bubbles for prompts, document icons for retrieval. Cute
2D vector robots or avatars to humanize reasoning steps are normal.

**Computer vision / 3D** — spatial, dense, geometric. Frustums (camera
cones), ray lines, point clouds. RGB coding for axes or channel
correspondence; Viridis/rainbow heatmaps for activation.

**Theory / optimization** — minimalist, abstract, textbook. Graph nodes
(circles), manifolds (planes/surfaces). Mostly greyscale with one highlight
colour (gold or blue). No cartoon elements.
