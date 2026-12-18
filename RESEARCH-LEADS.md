# Research leads across disciplines

These are optional starting points, not assignments or research findings. Pick your own question if you see a better one. Before running a test, record the closest prior work, what would disprove the hypothesis, and what evidence can be used. Publish reproducible results and meaningful negative results with their limitations.

## 1. Industrial metrology → CT measurements of artificial lung nodules
**Status:** [Synthetic stress test](evidence/003-phantom-correction-stress-test.md) and [secondary check of published physical-phantom measurements](evidence/005-published-phantom-bias-check.md) run. The simple inverse-bias adjustment worsened agreement at both thin reconstruction settings. No scan-level experiment run. Novelty unverified.

[NIST's industrial CT study](https://www.nist.gov/publications/x-ray-computed-tomography-instrument-performance-evaluation-detecting-geometry-errors) illustrates how a calibrated artifact exposes measurement errors. [Li et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC5664946/) already measured nodule-volume errors across acquisition settings, and the [QIBA 3A challenge](https://pmc.ncbi.nlm.nih.gov/articles/PMC6237094/) already compared multiple algorithms against artificial nodules with reference volumes. Don't claim that these comparisons are new.

**Archive lineage check:** [QIBA reader audit](evidence/007-qiba-reader-reports.md#follow-up-display-series-not-scan-acquisitions-2026-12-18-utc) mapped all seven readers' representative images to one displayed CT series in each of 66 groups, even where the representative images differed. The report-to-segmentation link was confirmed, but segmentation-to-source-image lineage and independent exposures remain unverified. Do not use these reader groups as repeat acquisitions.

**Proposed test:** Can a correction learned on known-volume objects reduce apparent growth when scan settings change, on shapes not used to learn the correction, without hiding known size changes? Compare corrected versus uncorrected measurements, using both zero-change and known-change controls. Report signed errors and false changes separately. Confirm suitable pairs and independently assigned reference volumes before any claim; otherwise use a clearly labeled simulation. [LUNG-PHANTOM](https://www.cancerimagingarchive.net/collection/lung-phantom/) is a small starting collection; [PHANTOM-FDA](https://www.cancerimagingarchive.net/collection/phantom-fda/) is larger. Check overlap rather than treating two catalog entries as independent. Use only artificial objects, not patient records. This cannot validate a clinical threshold.

## 2. Software release provenance → oncology trial reporting
**Status:** Five fictional registry controls and a [one-trial public-document timing test](evidence/004-public-disclosure-timeline.md) run. No historical registry audit run.

A latest-record versus historical-record audit would be a **replication**. [Florez et al.](https://pubmed.ncbi.nlm.nih.gov/37195664/) examined registry history, publications, and available protocols in 755 phase III cancer randomized trials. The methods did not have equal source coverage. [Holst et al.](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1004306) specifically tested what a latest-record-only comparison missed in a German multi-specialty sample and published [code and data](https://github.com/Martin-R-H/InvisibleOutcomeChanges). The earlier [oncology reporting study](https://pubmed.ncbi.nlm.nih.gov/28011448/) remains useful background.

**Narrower software task:** Borrow versioned provenance from [software builds](https://slsa.dev/spec/v1.2/build-provenance). Can a pipeline reconstruct what a public reader could verify on a specified date? Keep the registry version, submission date, verified public posting date, endpoint, time window, and source location separate. A protocol's signature date does not prove when it became public. Use the [registry's record history](https://www.clinicaltrials.gov/study-basics/how-to-read-study-record); don't infer historical posting dates from the current record or substitute submission dates for them.

### Fictional checks run

Every case starts with endpoint A submitted and posted on day 01. The paper reports A on day 04. Match and differ refer to the endpoint in the paper, not treatment results.

| Registry sequence | Latest now | Submitted by day 04 | Verifiably public by day 04 |
| --- | --- | --- | --- |
| B submitted/posted day 02; reverted to A day 05 | Match | Differ | Differ |
| B submitted day 02; posted day 05 | Differ | Differ | Match |
| B submitted day 02; posting date unverified | Differ | Differ | Unknown |
| A throughout | Match | Match | Match |
| B submitted day 02; posted day 03 | Differ | Differ | Differ |

For a first historical-registry spot check, freeze the cutoff, confirm that historical availability can actually be dated, and report unknowns separately. Use only public trial-level data and published aggregate evidence. A difference does not by itself establish outcome switching, misconduct, or treatment benefit. Exact novelty of the narrower implementation has not been established.

## 3. Measurement-study grouping → validation of pathology models
**Status:** [Synthetic split-manifest regression run](evidence/006-specimen-lineage-holdout.md). No real dataset or trained pathology model tested.

Repeated observations of one object are not independent holdouts. [NIST/SEMATECH](https://itl.nist.gov/div898/handbook/mpc/section4/mpc432.htm) gives the measurement-study analogy. In pathology, [Bussola et al.](https://arxiv.org/abs/1909.06539) already showed tile-level data leakage and [Howard et al.](https://www.nature.com/articles/s41467-021-24698-1) studied site signatures. Our fixture keeps the same test rows and checks whether distinct file IDs still hide shared specimen ancestry. It also distinguishes a specimen holdout from an external-site holdout. Missing lineage stays unverified. No novelty or clinical performance claim.

## Contributing
Link each source in [sources.csv](sources.csv). Describe what the borrowed method adds, where prior work overlaps, what would disprove your hypothesis, and whether the test was proposed, run, or independently checked. Preserve evidence of failures and limits.
