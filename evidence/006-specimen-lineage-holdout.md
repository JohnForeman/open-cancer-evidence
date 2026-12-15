# A held-out file is not a held-out specimen

**Question:** Can a test set with different row IDs and no exact duplicates still reward recognition of an already-seen specimen?

**Yes in this synthetic control.** On the same four test tiles, with two training tiles and one example of each label in either case, a nearest-neighbor rule using only an invented specimen fingerprint scored **4/4** when both test specimens had siblings in training, and **2/4** when neither did. There are just two independent test specimens here. The numbers are deterministic examples, not performance estimates.

### Why this belongs in the campaign

In a measurement study, multiple readings of one check standard are useful, but they do not amount to measurements of multiple independent parts. See [NIST/SEMATECH’s nested gauge study](https://itl.nist.gov/div898/handbook/mpc/section4/mpc432.htm). Pathology researchers have already demonstrated the matching problem for [tiles and subject-level leakage](https://arxiv.org/abs/1909.06539), and have shown that [site-specific cues](https://www.nature.com/articles/s41467-021-24698-1) can remain even after grouping specimens. The contribution here is a small executable regression for split manifests, not a new discovery.

### What to check before interpreting a score

- Check the underlying unit against the intended claim. For a specimen-held-out claim, no specimen may appear in both partitions. For an external-site claim, check site separation too. Other tasks may require a higher-level grouping than specimen.
- Keep the source parent identity when renaming, cropping or augmenting records. A missing parent ID is **unverified**, not evidence of separation. Files with different IDs or slightly different values can still be siblings.
- Count unique parent units as well as tiles. If all test families are new but all sites are shared, don't label the result external-site validation.

### Run the fixture

Save this as `check.cjs` and run `node check.cjs`. The toy positive control uses a deliberately injected label-bearing feature to verify that a clean split can still score well when a signal is supplied. It is not a recipe for feature selection or a modeling result.

```js
const sample = (part, site, id, x, label) => ({part, site, id, x, label});
const test = [
  sample("B", "X", "b2", 10.2, 0), sample("B", "X", "b3", 10.4, 0),
  sample("C", "Y", "c2", 20.2, 1), sample("C", "Y", "c3", 20.4, 1),
];
const leaked = [sample("B", "X", "b1", 10, 0), sample("C", "Y", "c1", 20, 1)];
const heldOut = [sample("A", "X", "a1", 0, 0), sample("D", "Y", "d1", 100, 1)];
const overlap = (a, b, key) => {
  if ([...a, ...b].some(row => !row[key])) return null;
  const left = new Set(a.map(row => row[key]));
  return [...new Set(b.map(row => row[key]).filter(k => left.has(k)))];
};
const score = (train, t, col) => t.filter(q => {
  const nearest = [...train].sort((a,b) => Math.abs(a[col]-q[col])-Math.abs(b[col]-q[col]))[0];
  return nearest.label === q.label;
}).length;
const check = (a, b, message) => {
  if (JSON.stringify(a) !== JSON.stringify(b)) throw Error(message);
};
check(overlap(leaked, test, "id"), [], "row IDs");
check(overlap(leaked, test, "x"), [], "exact feature duplicates");
check(overlap(leaked, test, "part"), ["B","C"], "leaked specimen lineage");
check(overlap(heldOut, test, "part"), [], "clean specimen split");
check(overlap(heldOut, test, "site"), ["X","Y"], "same site is not external validation");
check(overlap(heldOut, [{...test[0],part:null}, ...test.slice(1)], "part"), null, "unverified lineage");
check([score(leaked,test,"x"),score(heldOut,test,"x")], [4,2], "nuisance-only scores");
const withSignal = rs => rs.map(r => ({...r,signal:10*r.label}));
check(score(withSignal(heldOut),withSignal(test),"signal"),4,"injected real-signal control");
console.log("8 checks passed; nuisance-only: 4/4 with overlap, 2/4 without");
```

**Scope:** Fictional metadata and scalar values only. No images, patient records, statistical inference, or clinical prediction. This checks a known failure mode under deliberately constructed conditions; passing it does not establish real-world generalization.
