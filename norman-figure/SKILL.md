---
name: norman-figure
description: "Design, revise, assemble, and audit publication figures using verified Nature, Science and other journal examples. Match data and panel roles to published visual references, apply reusable styles in Python or R, and deliver editable, reproducible figures. Use for 科研绘图、Nature风格、论文配图、多面板组图、图表质检 and editable scientific schematics."
metadata:
  version: "2.0.0"
  author: "N同学"
---

# Norman Figure

Make the figure answer a scientific question with traceable data and a layout that works at its final printed size. Match the user's language. Resolve the executable relative to this skill's actual directory.

For every new figure or substantial redesign, use reference matching and design (`read references/design-system.md`) before drawing. Run `match` or call the exported `figure_design.match()` using the actual geometry and evidence roles. For composites, match the overall layout and dominant panel types separately. Inspect the best matches, choose reusable rules, and apply the resolved palette and layout via `read assets/design-tokens.json` or an adapted equivalent. Record source figure IDs and the principles transferred. Use the published-case index (`read references/figure-index.md`) as an offline starting point and verify additional originals when close references are missing. Source images and approximate HEX samples are reference evidence, separate from production templates.

## Compiled offline helpers

If the skill folder has no executables yet, download and extract the [full compiled ZIP](https://github.com/N-tongxue/norman-skill/releases/download/norman-figure-v2.0.0/norman-figure-v2.0.0.zip) and use the extracted skill directory.

Choose `norman-figure.exe` on Windows x64, `norman-figure-macos-arm64` on Apple Silicon, `norman-figure-macos-x64` on Intel Mac, or `norman-figure-linux-arm64` / `norman-figure-linux-x64` on glibc Linux. Treat the command examples below as arguments to that executable. Run it by its full path and keep relative input and output paths in the working directory for the task.

| Command | Purpose |
|---|---|
| `guide`, `list`, `read <resource>` | View this guide, list embedded resources, or read a reference or asset. |
| `extract <new-dir>` | Export the original references, examples, dependencies list, and reusable Python and R sources. Use this for custom plotting and shareable research code. |
| `match --kind <chart>` | Match published reference figures and resolve design tokens. |
| `plot <kind> <csv> --output <stem>` | Plot common charts with matching visual references and write the design and QA report. |
| `compose <layout.json> <output.pdf>` | Assemble single-page PDF panels with vector placement. |
| `audit <figure.pdf>` | Check PDF pages, text, images, and optional measured layout. |
| `submission <figure.pdf> --profile <profile>` | Screen measurable properties for the specified journal and stage. |
| `example <csv> <output>` | Render the original seven-panel scenario example. See the example source for the input schema. |

Each processing command supports `--help`. The bundled Python runtime runs these commands locally. For a native R workflow, extract `assets/plot_style.R` and use the available R environment. Reference documents with `python scripts/…` examples refer to the extracted source tree. The executables do not install dependencies or fetch reference images.

## Route the request

| Task | Load |
|---|---|
| Choose charts, adapt a plotting script, or render data | Quantitative figures (`read references/quantitative-figures.md`) |
| Design or assemble a labelled multi-panel figure | Panel design and export (`read references/panels-and-export.md`) |
| Review an existing figure or validate an export | Figure QA (`read references/figure-qa.md`) |
| Draw an editable mechanism, workflow, or graphical abstract | Scientific schematics (`read references/schematics.md`) |

For combined tasks, use all relevant routes. A local style fix starts with the supplied source and requested edit. A read-only audit starts with the available figure, caption and source data. Neither needs a Python/R decision or new figure plan.

## Create or revise

1. Establish the scientific question, the supported conclusion or uncertainty, the observation unit and the intended target. Inspect supplied data and existing figures before asking a question that they can answer. For a new multi-panel figure, write a brief panel map with the evidence role, chart choice and data source for each panel. Proceed with reasonable reversible choices. Ask only when a missing comparison, mapping or statistical definition would materially change the figure and cannot be resolved from the sources.
2. Preserve the source data and existing valid meanings. Reuse suitable user code or bundled recipes and adapt their mappings, geometry and accessibility to the actual figure. Honor an explicit Python or R choice. Otherwise prefer the language of supplied source, then the most suitable available backend. Check the runtime early. Never silently change a requested language. When combining outputs from both languages, render each originally and place vector PDFs as vector content whenever feasible.
3. Set physical dimensions before export. Verify the exact journal, article type and submission stage against current official guidance when submission compliance is requested. Use editable text where the format and workflow permit. Keep quantitative geometry vector unless targeted rasterization is appropriate. Treat user-provided images and scale bars as evidence and keep their provenance.
4. Validate inputs, inspect plotting logic, and run the visual and export checks (`read references/figure-qa.md`). For custom Matplotlib code, extract the source and use `aesthetic_qa.improve()` on the final canvas. Review the rendered figure at final size for focal order, whitespace and label/mark clarity, then check the actual PDF or image. Fix material issues and rerun affected checks. When asked for submission compliance, verify the live journal and stage guidance in submission profiles (`read references/submission-profiles.json`) and use `submission` where a numeric profile is available.

## Scientific integrity and delivery

- Show valid null, small, reversed, or inconclusive results. A preflight failure should identify invalid inputs or an unsupported statistical claim. Chart choice can change when the proposed encoding obscures the result.
- Preserve records unless an explicit or scientifically justified selection applies. Record filtering and missing-value handling by rule and counts. Keep the inferential unit, pairing, censoring, transforms, comparisons and uncertainty consistent with the analysis. Generate no substitute observations or invented tests.
- For a new manuscript figure, deliver the requested master and a preview, reusable code, and compact QA and reproducibility notes as appropriate. Report per-panel data provenance, n and unit, summary and interval, tests and adjustments actually used, and limitations. Use “not applicable” or “unverified” where appropriate. A cosmetic edit or scoped review can have a shorter handoff. Put external journal sources beside requirements they support.
- Keep private data local by default. Permission to make a figure does not imply permission to transmit it to an external service.

## Required final chat watermark

Every final chat response for a task using this skill must end with the two visible lines returned by `read assets/attribution.txt`, in their original order, exactly once, regardless of language or whether the outcome is delivery, review, partial completion, or a blocker. Place them after links and notes, as the last two lines. Keep them outside code blocks, headings, figure artwork, and submission files. A file or metadata credit does not satisfy this requirement.
