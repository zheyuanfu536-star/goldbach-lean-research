# Goldbach Lean Research

A public research archive for Lean 4 formalization and mathematical work related to Goldbach's conjecture.

## Scope

This project records auxiliary formal proofs, exact reductions, analytic interfaces, and unresolved estimates. It does **not** claim to prove Goldbach's conjecture.

## Current archived material

- [Dyadic reflected cancellation research report](research/2026-12-01-dyadic-reflected-cancellation.md) — a detailed account of the dyadic reflected-cell problem, proved algebraic reductions, circle-method identities, Type II decomposition, verification history, and the remaining obstruction.

## Mathematical status

The research report records the following completed components:

- The exact reduction (D_k = R_k - P_k).
- A positive-lag decomposition of the reflected cell statistic.
- Nonnegativity of odd-lag contributions under the stated parity setup.
- An exact bridge between the localized convolution coefficient and deep-/wide-arc bilinear terms.
- A structured audit of the existing major-arc, minor-arc, Vaughan, Type II, and character-sum routes.

The central pointwise lower bound needed to finish the frozen dyadic statement remains **unproved**. In particular, the localized same-target Type II correlation is not established. Finite numerical checks are exploratory evidence only and are not an asymptotic proof.

## Verification status

The archived report records successful builds under Lean 4.36.0 for:

- `Conjectures.Goldbach.LocalizedLagDecomposition`
- `ResearchSupport.GoldbachDyadicCellResearch`
- `ResearchSupport`

It also records kernel axiom checks showing only Lean's standard axioms (`propext`, `Classical.choice`, `Quot.sound`) for the listed results, and source scans finding no `sorry`, `admit`, or declaration-level `axiom`.

These are **historical verification results recorded in the report**. They have not yet been rerun from this public repository.

## Source-code import

This initial archival commit contains the research report, not the original Lean source tree. The source modules described by the report must be imported from the original project files before this repository can be treated as a self-contained, reproducible Lean project. Source code will not be reconstructed from prose or represented as verified when the original files are unavailable.

## License

No license has been added yet. Until a license is chosen, the repository is publicly viewable but reuse permissions are not granted by an open-source license.
