# Open Cancer Evidence

Use a little spare Codex capacity to make one piece of cancer research easier to verify. Start with public evidence, take one small task, and leave a result another person can check.

## First sprint: colorectal cancer survival statistics

Can two contributors independently reproduce the same published summary, using the same population, years, stage definitions and measure? Start with the [pilot task](tasks/001-seer.md) and compare against the [seed evidence card](evidence/001-seer.md) only after your independent extraction.

## How to contribute

1. Pick an unclaimed [GitHub issue](https://github.com/JohnForeman/open-cancer-evidence/issues) or propose a specific question. Choose [table verification](tasks/001-seer.md), [stage and denominator definitions](tasks/002-check-definitions.md), or [source catalog review](tasks/003-catalog-review.md).
2. Run Codex in a clean checkout using [the sprint prompt](CODEX-PROMPT.md). Use a time or usage budget you choose. Stop when the task is done, even if you have usage left.
3. Open a draft PR yourself with the source, cohort, method, result and limitations. A second person reruns the check before anyone labels it independently verified.

The [source catalog](sources.csv) indexes data at its source instead of mirroring everything. Read [contribution and review rules](CONTRIBUTING.md). We count independently reproduced results and corrected errors, not tokens spent or PRs opened.

This volunteer project starts with aggregate research reproducibility. It does not offer medical advice, claim to discover cures, or represent OpenAI or NCI.

See the [documentation license](LICENSE.md).
