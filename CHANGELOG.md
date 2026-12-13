# Changelog

## 1.3.1 — 2026-12-13

A fix for the series. No API change.

- The x labels are written in point order. The last label used to come second in the markup, before the
  middle ones, so a screen reader or `textContent` read "14.11, 27.11, 17.11, 20.11, 23.11". Each label
  keeps its position and attributes, so the chart looks the same. A series with labels between the first
  and the last gets new bytes and new ids once, because ids are hashed from the markup. A series with
  only the first and the last label keeps its bytes.

## 1.3.0 — 2026-11-18

The heatmap as a status matrix, from issue #3 (ADR 022). Every new option is opt-in. Every heatmap's
bytes and ids change once, because of the new class tokens.

- `gutter` (10–50) moves the row labels into a left column on the cells' line: a row takes 26 px instead
  of 46. Labels end 6 px before the cells and are cut to what the column holds at 343 px; a cut label
  keeps its full text in a `<title>`.
- `domain: [lo, hi]` quantises over a fixed range instead of `[0, max]`. The scale prints `format(lo)`
  and `format(hi)`. A value outside throws; negative values are allowed inside a domain.
- `cells.short`, one to three characters per column, draws a header above the grid at 11 px. Every
  column gets one when the longest fits its band at 343 px, every k-th otherwise.
- `header: false` drops the column labels and `legend: false` drops the scale, together with their height.
- Class hooks per step: `-cell-N` on cells and swatches, `-gap` on the lines between cells, and
  `-cell-text-N` on cohort text. A page can repaint the steps for a run-time theme switch and render once.
- The heatmap's size budget is re-frozen at 2560 B (ADR 012); the module grows from 1819 to 2464 B gzipped.

## 1.2.0 — 2026-10-11

One option for the funnel, from its first consumer (ADR 010, addendum). Without it every chart keeps its
bytes and ids.

- `rates: 'inline'` puts each step's `rate` on the label line, muted, before the value
  (`↓ 7.8%  410`), instead of on a line of its own above the label. A rated row is 16 px shorter
  (20 px in `steps`); a five-step count funnel goes from 264 to 200 px. The chip counts towards the
  label-and-value split; the label is never cut for it. `rates: 'above'` is the default.

## 1.1.0 — 2026-10-10

Two options for the series, from its second consumer (ADR 021). Without them every chart keeps its bytes.

- `second` colours the second series (lines, columns, key). It takes `'tint'`, the brand's light mark,
  for nested pairs, or a `'#rrggbb'` fitted to the theme as `brand` is. The default stays the brand's
  opposite hue. Measured: `'tint'` passes the distinctness checks in 63 of 66 brand × surface cases.
  It falls just short (14.7 against a floor of 15) with red brands on light surfaces.
- `gutter: number` keeps that percent of the width clear left of the plot, so dense columns no longer
  start under the tick text. A percent, not pixels: `calc()` in an SVG attribute works in Chromium only.
- The README shows how to restyle the tick halo for a page on another surface (`.chart-tick`).
- The series' size budget is re-frozen at 3264 B (ADR 012).

## 1.0.0 — 2026-10-09

The whole catalog: nine charts beside the funnel, reviewed before release (ADR 020). A major version:
every chart's ids change, and `null` options now throw.

- The waterfall (`charts-waterfall.js`): totals from zero, deltas floating from the running total with a
  ghost of it behind them; totals in the brand, an increase in its lighter mark, a decrease in the
  opposite hue (ADR 014).
- The core: the row's label line is shared by the funnel and the waterfall (the funnel's bytes are
  unchanged); its palette can turn the brand's hue. Size budgets re-frozen (ADR 012).
- The daily series (`charts-series.js`): lines, an area or columns (grouped or stacked) at band centres,
  `null` as a break, a comparison period, one value axis with nice ticks through `format`, at most two
  series — the brand and its opposite hue (ADR 015).
- Sparklines and KPI tiles (`charts-spark.js`): a 32 px sparkline on its own min and max; a tile of label,
  value, a change coloured by direction × good with its arrow, and a trend (ADR 016).
- Rankings (`charts-rank.js`): one bar a row in the caller's order, negatives left of zero, one colour,
  an optional `highlight` with the rest in grey.
- Part to whole (`charts-share.js`): a 100% bar or a donut, up to six parts, in a fixed palette of six
  per theme checked for colour blindness — the one chart that ignores `brand` (ADR 017).
- Heatmaps and cohorts (`charts-heatmap.js`): a grid or a cohort triangle in five steps of the brand's
  hue, `null` as a dash, absent future cells not drawn, values in cohort cells when they fit (ADR 018).
  The core gains `shade` for the ramp.
- Meters (`charts-meter.js`): progress to a tier or a cap, a fill on a lighter track of the brand, tier
  marks as hairlines named on hover.
- Flows (`charts-sankey.js`): two to four columns of up to eight nodes, ribbons to the next column, short
  tags beside the nodes and the names in a key, one colour (ADR 019).
- The demo picks any of the ten charts.
- Fixes from the pre-release review (ADR 020): ids are 64 bits (one 32-bit hash had collisions), and take
  the raw values in every chart — **every chart's ids change, the funnel's included**; columns are at
  most 24 px; flags (`part`, `gap`, `stacked`) must be booleans and `group` only `'losses'`; `brand` must
  be a string; values or flows too small or too large to scale throw instead of drawing `NaN`; tick text
  never prints `Infinity`; every key line has a `<title>`; a sankey `short` tag is counted in characters;
  `options: null` and `null` shared options throw (absent means `undefined`).

## 0.1.1 — 2026-10-08

- Documentation only; the library's bytes are unchanged. The README gains npm and licence badges, the
  live demo link, a preview picture drawn by the library, and jsDelivr install lines; it names the
  publisher (301) and the sponsor (OktagonBet Partners). The npm homepage is the live demo.
- The demo's shape form no longer throws on money funnels or on part steps.
- The first release through the OIDC Trusted Publisher (`release.yml`).

## 0.1.0 — 2026-10-08

- The core (`charts.js`): the shared SVG builder, an OKLCH palette fitted to a light or dark surface,
  `init` and `palette`.
- The funnel (`charts-funnel.js`): `bars`, `steps` and `shape` forms; base and earned bars on one
  scale; `part` steps, losses and negative values on the same scale; gaps between blocks; rate chips;
  an accessible title per row.
- Renders under `default-src 'self'`; checked in Chromium, Firefox and WebKit at 375 and 1280 px.
