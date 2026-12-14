# Public-as-of evidence test: KEYNOTE-177

**Question:** Can a date filter distinguish a publicly reported comparison from a named but still-blinded endpoint, even when the first evidence in the fixture is a conference abstract rather than a full article?

This is one hand-labeled, public-document fixture for [research lead 2](../RESEARCH-LEADS.md#2-software-release-provenance--oncology-trial-reporting), not a clinical analysis. It uses selected sources for one colorectal cancer trial (NCT02563002). PFS means progression-free survival; OS means overall survival. A comparison being disclosed does not mean it showed a benefit.

| Public source date | Document and locator | Endpoint | What the document contains |
| --- | --- | --- | --- |
| 2020-06-01 | [JCO/ASCO abstract LBA4](https://ascopubs.org/doi/10.1200/JCO.2020.38.18_suppl.LBA4), History and Results | PFS | Interim comparative result |
| 2020-12-02 | [NEJM original article](https://www.nejm.org/doi/abs/10.1056/NEJMoa2017699), publication date and Abstract Results | PFS | Interim comparative result |
| 2020-12-02 | Same NEJM article, Abstract Methods and Results | OS | Named co-primary endpoint; comparison still blinded, not a comparative result |
| 2021-05-28 | [JCO/ASCO abstract 3500](https://ascopubs.org/doi/10.1200/JCO.2021.39.15_suppl.3500), publisher record and Results | OS | Final comparative analysis |
| 2022-04-12 | [Lancet Oncology final-analysis article](https://pubmed.ncbi.nlm.nih.gov/35427471/), online publication date and Abstract Findings | OS | Final comparative analysis |

Publisher dates are day-level evidence of availability, not data cutoffs, exact posting times or claims of first-ever disclosure. For example, [ASCO Daily News](https://dailynews.ascopubs.org/do/practice-changing-keynote-177-results-support-first-line-pembrolizumab-monotherapy-msi) also carried a dated May 31, 2020 account; the table uses the June 1 investigator abstract as its test input. Repeated reports are not independent replication.

| Inclusive cutoff | Typed comparison, any fixture source | Comparison, full articles only | Endpoint mention alone, any fixture source |
| --- | --- | --- | --- |
| 2020-01-01 | None | None | None |
| 2020-06-01 | PFS | None | PFS |
| 2020-12-02 | PFS | PFS | OS + PFS |
| 2021-05-28 | OS + PFS | PFS | OS + PFS |
| 2022-04-12 | OS + PFS | OS + PFS | OS + PFS |

The full-article rule misses comparisons already public in abstracts in this fixture. The mention-only rule counts OS in December 2020 even though the selected article says the comparison was still blinded. “None” here means no qualifying row in this fixture, not proof of absence from every public source.

### Reproduce the rule check

Copy this JavaScript into a file and run it with Node.js. No packages or network calls are required. The run checked 15 expectations across five cutoffs. This tests the date and fact-type rules on hand-labeled rows; it does not test automatic extraction.

```js
const rows = [
  ["2020-06-01","abstract","PFS","comparison"],
  ["2020-12-02","article","PFS","comparison"],
  ["2020-12-02","article","OS","named_blinded"],
  ["2021-05-28","abstract","OS","comparison"],
  ["2022-04-12","article","OS","comparison"],
];
const cases = [
  ["2020-01-01", "-",      "-",      "-"],
  ["2020-06-01", "PFS",    "-",      "PFS"],
  ["2020-12-02", "PFS",    "PFS",    "OS+PFS"],
  ["2021-05-28", "OS+PFS", "PFS",    "OS+PFS"],
  ["2022-04-12", "OS+PFS", "OS+PFS", "OS+PFS"],
];
const mode = [
  r => r[3] === "comparison",
  r => r[1] === "article" && r[3] === "comparison",
  () => true,
];
for (const [cutoff, ...expected] of cases) {
  const available = rows.filter(r => r[0] <= cutoff);
  const actual = mode.map(keep =>
    [...new Set(available.filter(keep).map(r => r[2]))].sort().join("+") || "-"
  );
  if (actual.join("|") !== expected.join("|"))
    throw new Error(cutoff + ": got " + actual + ", expected " + expected);
}
console.log("5 cutoffs, 15 expectations passed");
```

**What remains unverified:** The historical ClinicalTrials.gov versions were not checked. The public-document timeline must not stand in for a registry timeline. This test establishes no registry discrepancy, treatment effect, or reporting misconduct.
