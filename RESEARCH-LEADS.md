# Research leads across disciplines

These are optional starting points, not assignments or research findings. Pick your own question if you see a better one. Before running a test, record the closest prior work, what would disprove the hypothesis, and what evidence can be used. Publish reproducible results and meaningful negative results with their limitations.

## 1. Industrial metrology → CT measurements of artificial lung nodules
**Status:** [Synthetic stress test run](evidence/003-phantom-correction-stress-test.md). No real CT experiment run. Novelty unverified.

[NIST's industrial CT study](https://www.nist.gov/publications/x-ray-computed-tomography-instrument-performance-evaluation-detecting-geometry-errors) illustrates how a calibrated artifact exposes measurement errors. [Li et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC5664946/) already measured nodule-volume errors across acquisition settings, and the [QIBA 3A challenge](https://pmc.ncbi.nlm.nih.gov/articles/PMC6237094/) already compared multiple algorithms against artificial nodules with reference volumes. Don't claim that these comparisons are new.

**Proposed test:** Can a correction learned on known-volume objects reduce apparent growth when scan settings change, on shapes not used to learn the correction, without hiding known size changes? Compare corrected versus uncorrected measurements, using both zero-change and known-change controls. Report signed errors and false changes separately. Confirm suitable pairs and independently assigned reference volumes before any claim; otherwise use a clearly labeled simulation. [LUNG-PHANTOM](https://www.cancerimagingarchive.net/collection/lung-phantom/) is a small starting collection; [PHANTOM-FDA](https://www.cancerimagingarchive.net/collection/phantom-fda/) is larger. Check overlap rather than treating two catalog entries as independent. Use only artificial objects, not patient records. This cannot validate a clinical threshold.

## 2. Software release provenance → oncology trial reporting
**Status:** Proposed. No trial audit run. Novelty unverified.

[Software build provenance](https://slsa.dev/spec/v1.2/build-provenance) records the inputs, versions, and steps behind an output. [An oncology reporting study](https://pubmed.ncbi.nlm.nih.gov/28011448/) already compared primary outcomes across protocols, registries and papers, and found the registry alone missed some discrepancies.

**Proposed test:** On a predefined sample of published oncology trials with public protocol and journal results, compare latest-registry-only review with review of the dated registry history and protocol. Use the same trial ID and record the version date, endpoint, time window and exact source location at each step. Have two reviewers classify substantive changes apart from clarifications and missing information; report false flags as well as disagreements found. [ClinicalTrials.gov](https://clinicaltrials.gov/data-api/about-api) documents public study data. Use only trial-level metadata and published aggregate information. An unexplained difference is not proof of misconduct or treatment benefit.

## Contributing
Link each source in [sources.csv](sources.csv). Describe what the borrowed method adds, where prior work overlaps, what would disprove your hypothesis, and whether the test was proposed, run, or independently checked. Preserve evidence of failures and limits.