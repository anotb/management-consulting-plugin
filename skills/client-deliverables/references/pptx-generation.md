# PowerPoint generation

Use the available presentation tooling and the client's template. This reference provides exhibit mechanics for generated PowerPoint files; it does not replace a host's presentation workflow.

## Establish the canvas

Set dimensions, margins, grid, theme fonts, and colors explicitly. Reuse a supplied slide master when tooling supports it. Define a master before referring to its name; an undefined master can silently lose the intended formatting. Keep critical content inside the safe area and reserve space for sources, units, periods, and scenario labels.

Apply [slide design](slide-design.md) before turning the story into coordinates. Reuse typography and layout primitives without routing every slide through one factory composition. Choose the finished deck's composition from its argument and visual direction.

Design for the actual medium. A projected deck needs larger text and fewer elements than a read-ahead. Reduce content or split an exhibit before shrinking essential labels. Use editable text, tables, charts, and shapes where practical. Raster illustrations are appropriate when editability is not needed. Use the client's fonts when available and check font substitution in the renderer.

## Select an exhibit

| Decision or relationship | Implementation and semantic check |
|---|---|
| Executive summary | Answer and supporting evidence with an explicit decision request. Use the number of sections the argument needs. |
| Trend or comparison | Native line or bar chart with explicit period, units, denominator, and comparable categories. Bars normally start at zero. |
| Bridge or waterfall | Opening total, signed incremental drivers, and reconciled closing total. Changes float from the previous cumulative value. |
| Two-by-two | Define both axes, thresholds, evidence behind placement, and treatment of borderline items. A qualitative map is not a measured scatter plot. |
| Prioritization matrix | Apply feasibility constraints first; disclose weights and subjective scores. Sensitivity matters more than decorative precision. |
| Roadmap or Gantt | Scale positions and widths from dates; show dependencies, milestones, capacity constraints, and baseline versus forecast. Equal-width phase boxes are not a time-scaled schedule. |
| Before and after | Match definitions, periods, cohorts, and units. State what supports causality; do not attribute an observed change automatically to the intervention. |
| KPI or large number | Pair the value with its denominator, timeframe, target or comparator, source, and forecast/actual status. |
| Comparison table | Align numbers and units; disclose missing inputs. Split dense tables by the reader's decision. |
| RACI or governance | Preserve the meaning of accountable, responsible, consulted, and informed; validate decision authority rather than assigning it through a graphic. |
| Status or Harvey balls | Define the scale and add a text value or status label. Unknown is distinct from green; color and fill alone are insufficient. |

## Editable waterfall charts

When the user asks for an editable bridge or waterfall chart, build it from shapes with the available presentation tooling. Compute every position before drawing. Shapes are not a native chart with an embedded data workbook, so retain the input data and redraw after changing values; moving a bar manually does not update the arithmetic.

Treat each item as a total, a change, or a subtotal:

- Start with a total that has a finite value. Its bar runs from zero to that value.
- A change carries a signed incremental value. Its bar runs from the previous cumulative value to the new one.
- A subtotal uses the accumulated value. Its bar runs from zero to that value.
- A later total must reconcile with the accumulated value. Stop and report the difference when it does not.

Support negative opening totals, zero crossings, and zero changes. Convert all values to one display unit first. Colors indicate numeric increases and decreases; reverse their business meaning for measures such as costs where an increase is unfavorable.

Scale the plot from the lowest and highest cumulative values, always including zero, and leave room above the bars for values and below them for category labels. Draw the zero line, join consecutive bars with a thin connector at the cumulative value, draw a zero change as a line, and show a plus sign on increases. Give each bar alternative text with its label, start, and end.

Keep category labels short and inspect them at the intended reading size. Format currency and percentages without changing the underlying values. Units and percentage-point changes must remain explicit.

## Verify the saved file

Reopen or parse the PPTX and render it with an available PowerPoint-compatible renderer. Inspect every slide for clipping, overlap, substitution, contrast, legibility, source notes, and unintended page elements. Check title claims against underlying data and calculations. For bridges, verify opening plus changes equals closing, each floating bar's start and end, subtotal treatment, and zero crossings. The rectangle's geometry must encode the calculation.

Inspect the deck in the intended application when available, since renderers differ. If only structural checks are possible, state that visual validation remains incomplete. Fix affected slides and render them again before delivering.
