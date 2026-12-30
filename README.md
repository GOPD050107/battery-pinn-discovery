# Battery cathode screening with a physics-guided neural network

A PyTorch surrogate model that ranks hypothetical cathode compositions by predicted volumetric energy density (VED), so that slower first-principles calculations can focus on fewer candidates.

> **Status:** the code has not been uploaded yet. This page documents the method and results. See the [manuscript draft](https://gopd050107.github.io/assets/Manuscript.pdf).

## Method

1. Collect 29,377 lithium-containing oxides from the Materials Project.
2. Build 22 descriptors from composition, structure, formation energy, energy above hull and band gap.
3. Train a feed-forward network (256, 128, 64 units) with batch normalization, dropout, AdamW and a 70/15/15 split.
4. Generate 500,000 compositions within four known cathode families and rank them by predicted VED.

The physics enters through the descriptors and the restricted search space.

## Results

| Metric | Value |
|---|---|
| R² on held-out compounds | 0.9989 |
| Compositions screened | 500,000 in under 15 minutes on one Tesla T4 |
| Highest-ranked family | Cobalt-doped high-voltage spinel |

## Limitations

- VED is a calculated target. R² shows agreement with that calculation, not accuracy against real cells.
- Predicted values are for ranking and are not cell specifications.
- No candidate has been checked with density functional theory or synthesized.

## Credits

David G. Puga and Dr. Kun Wang, Inamori School of Engineering, Alfred University. Guidance from Naimul Haque. Sponsored by the NSF Energy Storage Engine. Data from the Materials Project.
