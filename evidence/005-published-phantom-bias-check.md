# A predicted-bias correction failed a physical-phantom check

**Question:** If the same physical sphere is measured under two reconstruction settings, does scaling each observed mean by the inverse predicted bias make the two measurements agree better?

**Result:** No for these published means. Changing from 0.625 to 1.25 mm reconstruction thickness gave a mean absolute apparent change of **0.86% raw vs. 2.73% adjusted** over the three spheres. All three raw changes were negative (−1.24% to −0.52%); all three adjusted changes were positive (+1.84% to +3.92%). Across all three thickness pairs, all nine contrasts worsened: **9.17% raw vs. 19.09% adjusted**. Pairs involving 2.5 mm are stress cases: the paper considers only its two thinner settings relevant to small nodules in this size range.

### What was tested

[Avila et al., 2023, Table 1 and Observed performance methods](https://qims.amegroups.org/article/view/115487/html) supply manufactured reference volumes, simulation-predicted means and observed means for three physical Teflon spheres scanned repeatedly on one scanner. The test uses the published means, not the source images. For each cell, adjusted mean = observed mean × manufactured reference volume ÷ predicted mean. We then compare the later to the earlier mean for each sphere and thickness pair, as a percentage of the earlier mean. The reference volume cancels in this within-sphere ratio; comparing to the manufactured reference is a separate check.

This inversion is **our test rule, not the authors' method or recommendation**. It even uses the known reference when computing an adjusted absolute volume. Mean absolute error against that reference, across the nine cells, was 13.35% raw vs. 23.40% adjusted. Neither that error nor the difference of two means measures repeatability. With ±0.05 mm³ bounds on every printed predicted and observed mean, a conservative lower bound on adjusted change still exceeded the maximum absolute raw change for each pair. This checks rounding sensitivity, not measurement uncertainty.

### Reproduce

Copy the script to `check.cjs` and run `node check.cjs < table1.json`. Build the JSON from Table 1: `reference` contains the three manufactured volumes from the headers, in ascending diameter order; `predicted` and `observed` are each three rows in 0.625, 1.25, 2.5 mm order, with sphere columns in the same diameter order. Enter only the first number of each cell (mean in mm³), not its CV. Indexes in the output are zero-based.

```js
const fs = require("node:fs");
const assert = require("node:assert/strict");
const {reference, predicted, observed} = JSON.parse(fs.readFileSync(0, "utf8"));
assert.equal(reference.length, 3);
assert.equal(predicted.length, 3);
assert.equal(observed.length, 3);
for (const row of [reference, ...predicted, ...observed]) {
  assert.equal(row.length, 3);
  assert(row.every(x => Number.isFinite(x) && x > 0.05));
}

const pct = (a, b) => 100 * (b / a - 1);
const mae = xs => xs.reduce((sum, x) => sum + Math.abs(x), 0) / xs.length;
const adjusted = observed.map((row, j) =>
  row.map((x, i) => x * reference[i] / predicted[j][i]));
const comparisons = [[0, 1], [0, 2], [1, 2]].flatMap(([a, b]) =>
  reference.map((_, i) => {
    const raw = pct(observed[a][i], observed[b][i]);
    const corrected = pct(adjusted[a][i], adjusted[b][i]);
    const rawLo = (observed[b][i] - 0.05) / (observed[a][i] + 0.05);
    const rawHi = (observed[b][i] + 0.05) / (observed[a][i] - 0.05);
    const correctedLo = rawLo * (predicted[a][i] - 0.05) / (predicted[b][i] + 0.05);
    const roundingRobust = correctedLo - 1 >
      Math.max(Math.abs(rawLo - 1), Math.abs(rawHi - 1));
    return {a, b, i, raw, corrected, roundingRobust};
  }));
const errors = rows => rows.flatMap(row => row.map((x, i) => pct(reference[i], x)));
const compare = rows => [mae(rows.map(x => x.raw)), mae(rows.map(x => x.corrected))];
const round = xs => xs.map(x => x.toFixed(2)).join("/");
assert.equal(round(compare(comparisons.slice(0, 3))), "0.86/2.73");
assert.equal(round(compare(comparisons)), "9.17/19.09");
assert.equal(round([mae(errors(observed)), mae(errors(adjusted))]), "13.35/23.40");
assert(comparisons.every(x => x.roundingRobust));
console.table(comparisons);
```

**Limits:** These are nine contrasts of means from three physical spheres, not nine independent specimens, a scan-level analysis, or a test against real growth. No images were downloaded. This check rejects the naive inverse rule for these data; it does not refute the paper's predictive work or apply to patients. A candidate for [Lead 1](../RESEARCH-LEADS.md#1-industrial-metrology--ct-measurements-of-artificial-lung-nodules) still needs unchanged-object and known-change controls, held-out shapes, and verified reconstruction pairs.

### Supplemental check: swapping the comparison order

Using the same nine contrasts, we applied an **illustrative** flag: absolute change greater than 30% of the first value. The flag counts reverse the apparent verdict when the same inputs are swapped:

| Rule | Raw flags | Adjusted flags |
| --- | ---: | ---: |
| First value is the thinner reconstruction | 0/9 | 2/9 |
| First value is the thicker reconstruction | 1/9 | 0/9 |
| Unordered: larger value is more than 1.30 times the smaller | 1/9 | 2/9 |

No 0.625↔1.25 mm contrast flagged in either direction under either rule. The flags come from stress comparisons involving 2.5 mm. Bounds of ±0.05 mm³ on the printed means did not cross a decision boundary. This does not change the magnitude result above.

The unordered rule defines a different band: for second ÷ first it flags below 1/1.30 or above 1.30. It is a useful swap-invariance check for **disagreement**, not a substitute for signed change when there is a real chronological baseline. Neither rule here is a clinical threshold or a false-positive rate.

Append this block to the script above and rerun with the same input:
```js
const fold = (a, b) => Math.max(a, b) / Math.min(a, b) > 1.30;
const ordered = (a, b) => Math.abs(b / a - 1) > 0.30;
assert(!fold(100, 100) && !ordered(100, 100));
assert(fold(80, 110) && fold(110, 80));
assert(ordered(80, 110) && !ordered(110, 80));

for (const [label, values, expected] of [
  ["raw", observed, [0, 1, 1]],
  ["adjusted", adjusted, [2, 0, 2]],
]) {
  const tally = [0, 0, 0];
  for (const {a, b, i} of comparisons) {
    const x = values[a][i], y = values[b][i];
    const f = fold(x, y);
    assert.equal(f, fold(y, x));
    if (a === 0 && b === 1) assert(!ordered(x, y) && !ordered(y, x) && !f);
    [ordered(x, y), ordered(y, x), f].forEach((flag, j) => { tally[j] += +flag; });

    let low = (observed[b][i] - 0.05) / (observed[a][i] + 0.05);
    let high = (observed[b][i] + 0.05) / (observed[a][i] - 0.05);
    if (label === "adjusted") {
      low *= (predicted[a][i] - 0.05) / (predicted[b][i] + 0.05);
      high *= (predicted[a][i] + 0.05) / (predicted[b][i] - 0.05);
    }
    for (const boundary of [0.70, 1 / 1.30, 1.30, 1 / 0.70])
      assert(high < boundary || low > boundary);
  }
  assert.equal(tally.join(","), expected.join(","));
  console.log(label, tally);
}
```

### Why we cannot calculate paired agreement from the publication table

[Avila et al., Table 1 and Observed performance methods](https://qims.amegroups.org/article/view/115487/html) give separate means and coefficients of variation for the reconstructions, not the ten linked measurements. For the smallest sphere at 0.625 and 1.25 mm, we built two **synthetic** columns with the printed means and CVs, then reversed only the order of the second column. Every value and both marginal summaries stay fixed. The average paired difference is −0.600 mm³ either way, but its sample standard deviation goes from **0.07866 to 1.20654 mm³**, about 15.3×. These are mathematical counterexamples, not recovered scan measurements or estimates of scanner repeatability.

**Before reporting any scan-level result:** verify the physical object's identity, the acquisition ID, and the reconstruction ID separately, and retain the evidence linking them. Keep same-acquisition reconstruction comparisons separate from repeat-acquisition comparisons. Report unmatched or ambiguous entries instead of pairing by row order or measured volume. The small [TCIA LUNG-PHANTOM](https://www.cancerimagingarchive.net/collection/lung-phantom/) collection has one series and cannot supply a paired reconstruction comparison by itself.

Run this standalone JavaScript with Node.js; it requires no packages or downloads.

```js
const mean = xs => xs.reduce((s,x) => s+x,0)/xs.length;
const sd = xs => Math.sqrt(xs.reduce((s,x) => s+(x-mean(xs))**2,0)/(xs.length-1));
const n = 10;
const grid = Array.from({length:n}, (_,i) => i-(n-1)/2);
const z = grid.map(x => x/sd(grid));
const column = (m,cv) => z.map(x => m + m*cv/100*x);
const a = column(48.2,1.17), b = column(47.6,1.35), rev = [...b].reverse();
const delta = ys => ys.map((y,i) => y-a[i]);
const close = (a,b) => { if (Math.abs(a-b)>1e-9) throw Error(a+" != "+b); };
for (const [xs,m,cv] of [[a,48.2,1.17],[b,47.6,1.35],[rev,47.6,1.35]]) {
  close(mean(xs),m);
  close(100*sd(xs)/m,cv);
}
for (const ys of [b,rev]) close(mean(delta(ys)),-0.6);
close(sd(delta(b)),0.07866);
close(sd(delta(rev)),1.20654);
console.log("paired SD (mm³):",sd(delta(b)).toFixed(5),sd(delta(rev)).toFixed(5));
```


### Public archive metadata pilot: one study, 30 series, no verified pairs

On December 15, 2026, the [NCI Imaging Data Commons REST API](https://api.imaging.datacommons.cancer.gov/v3/docs) reported IDC v25, index data 25.1.1 and API 3.0.0b8. Its PHANTOM-FDA collection endpoint reported 76 studies and 4,433 series. In one illustrative study with 30 series, the metadata-only query below found:

| Nominal thickness (mm) | Slice-center spacing (mm) | Kernel | Series | Catalog size per series (MB) |
| ---: | ---: | --- | ---: | ---: |
| 2.0 | 1.0 | C | 10 | 159.98 |
| 3.0 | 1.5 | C | 10 | 106.48 |
| 5.0 | 2.5 | C | 10 | 63.67 |

All 30 series were flagged as regularly spaced by the catalog. Nominal thickness is twice the cataloged slice-center spacing in this study; that is a metadata observation, not a volume calculation. The 2 mm and 3 mm series would total about 266.46 MB for one of each **if** the common exposure can be verified. Ten rows at each setting do not identify ten paired exposures, and these settings are not the paper's 0.625/1.25 mm pair. The three queried schemas do not expose an original exposure identifier. Check the original collection's acquisition records or suitable instance-level metadata for a verifiable key before selecting a pair. No image pixels were downloaded or measurements made.

To reproduce, send the following SQL as the `sql` field of a JSON body to `POST https://api.imaging.datacommons.cancer.gov/v3/sql`. Set `params` to `["phantom_fda", "1.2.840.113704.1.111.1664.1186756141.2"]`. Verify the [catalog version](https://api.imaging.datacommons.cancer.gov/v3/version) when rerunning.

```sql
SELECT c.SliceThickness, c.ConvolutionKernel, g.slice_spacing_mm,
       g.regularly_spaced_3d_volume, COUNT(*) AS n_series,
       ROUND(MIN(i.series_size_MB), 2) AS min_mb,
       ROUND(MAX(i.series_size_MB), 2) AS max_mb
FROM index i
LEFT JOIN ct_index c USING (SeriesInstanceUID)
LEFT JOIN volume_geometry_index g USING (SeriesInstanceUID)
WHERE i.collection_id = ? AND i.StudyInstanceUID = ?
GROUP BY ALL
ORDER BY c.SliceThickness, c.ConvolutionKernel
```
