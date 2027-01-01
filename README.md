# Lean formalization: Theorems 1.2 and 1.3

[![Lean verification](https://github.com/h-lu/structurally-aligned-switched-dae-lean/actions/workflows/palomar-preflight.yml/badge.svg?branch=main)](https://github.com/h-lu/structurally-aligned-switched-dae-lean/actions/runs/51671150598)

**Formalization scope:** Theorems 1.2 and 1.3 of the linked paper, both registered at the pinned Palomar source. Main mechanical verification is separate and passed. [verification run](https://github.com/h-lu/structurally-aligned-switched-dae-lean/actions/runs/51671150598).

[![Palomar registered](https://data.palomar-registry.org/badges/PALOMAR-2026-12-24-000283.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-24-000283&version=1)

**Official Palomar registration:** [PALOMAR-2026-12-24-000283, version 1](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-24-000283&version=1).

[Published manuscript](https://github.com/h-lu/structurally-aligned-switched-dae-public/blob/be4430fb5697ce3e044b2751603ec883cb38731c/paper.pdf) · [Zenodo](https://doi.org/10.5281/zenodo.25581863) · [Hexagon](https://hexagonmath.org/2612.06769v1).

- Theorem 1.2: for finite nonempty families of consistency projectors and supported real flow matrices, no minimum dwell time is required. The singular limit equals the supremum of periodic DAE rates and the largest irreducible quotient exponent. The exact failure criterion compares boundedness of all projection products on the full space and on irreducible quotients.
- Theorem 1.3: a finite periodic exponent gives a uniform polynomial-exponential estimate and an exponent upper bound. Fixed-time worst norms converge for all admissible families, including infinite limits. For every prescribed positive perturbation sequence tending to zero, the joint limiting rates fill the closed interval between the periodic and full DAE exponents.

The Challenge imports only pinned Mathlib; the Solution proves both declarations. See the [theorem-to-Lean correspondence](audit/CROSSWALK.md). Local compiler and independent kernel replays accepted the two targets using only the three standard axioms. The dedicated Apache-2.0 snapshot has been independently verified and officially registered in Palomar. The registered source commit is `61b6e661764bf97cf977b8785dfcfecac1ee7b5f`; the registry records both complete declarations, con-ron and nanoda verification, and no review warnings.

Reuse: the Lake configuration and Mathlib revision are pinned. No project-specific proof is imported from another formalization. Mathlib and its dependencies retain their licenses; the original files in this Lean-only repository, including source, configuration, and documentation, are licensed under Apache-2.0 (see [LICENSE](LICENSE)). The published research manuscript and its reproduction archive remain CC BY 4.0 in the separate paper repository; neither is included here. Codex GPT-6.3 Astra produced the formalization and local tests.

From this directory: `lake exe cache get`, `lake build Challenge Solution`, and `lake comparator --config comparator.json` with the official sandbox enabled.

## Registered source manuscript

This is a dedicated formalization repository. The paper and its TeX are external, pinned at [paper release commit be4430fb](https://github.com/h-lu/structurally-aligned-switched-dae-public/tree/be4430fb5697ce3e044b2751603ec883cb38731c). The exact external file fingerprints are recorded in [PAPER-SHA256.md](PAPER-SHA256.md).
