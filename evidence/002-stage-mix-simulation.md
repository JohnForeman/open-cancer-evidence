# Stage-mix simulation: a known bias, not a cancer finding

**Status:** Executed toy control; no independent review yet. The numbers below are not estimates of a treatment or screening effect.

Source: [NCI SEER colorectal Stat Facts, Survival by Stage](https://seer.cancer.gov/statfacts/html/colorect.html#survival), cohort 2016–2022, accessed 2026-12-14. The published stage-specific relative-survival percentages are fixed inputs, not individual survival probabilities.

Using localized, regional, distant and unknown in that order, compare a weighted score using displayed case-share weights 34%, 37%, 23%, 6% with hypothetical weights 44%, 37%, 13%, 6%.

```python
rates = [91.3, 75.2, 16.9, 49.7]
original = [0.34, 0.37, 0.23, 0.06]
shifted = [0.44, 0.37, 0.13, 0.06]
def score(weights):
    return sum(w * p for w, p in zip(weights, rates))
print(f"{score(original):.3f} {score(shifted):.3f} {score(shifted) - score(original):.3f}")
print(f"{score(original) - score(original):.3f}")
```

Expected output: `65.735 73.175 7.440`, then `0.000` when using common weights. The 7.44 percentage-point difference comes entirely from the hypothetical shift in the mix. This weighted score does **not** reproduce SEER's published combined relative-survival estimate; it illustrates why comparisons need to separate composition from within-stage change.