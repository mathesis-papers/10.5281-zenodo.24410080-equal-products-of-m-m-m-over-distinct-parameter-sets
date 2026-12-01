# Equal products of m!/m^m over distinct parameter sets

**Authors:** Haobo Ma, Wenlin Zhang

We answer Problem 5.6 of Aivazidis, Loukaki and Müller in the negative (J. Group Theory 27 (2024), p. 1281): the product of the weights f(m)=m!/m^m does not determine a finite set of distinct integers greater than one. The same example answers arXiv:2209.00986v1, Problem 12.6, and v2, Problem 5.6. The two disjoint eighteen-element sets have equal products and equal parameter sums. Their equality follows from the adjacent-weight identity f(n+1)/f(n)=(n/(n+1))^n and an explicit prime-exponent table. For every cardinality at least nineteen, infinitely many rational values have two distinct representations with equal cardinalities and equal sums.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24410081](https://doi.org/10.5281/zenodo.24410081)
- Concept DOI: [https://doi.org/10.5281/zenodo.24410080](https://doi.org/10.5281/zenodo.24410080)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [alm2024-factorial-product-uniqueness](https://mathesis-omega-research.apps.chrono-ai.fun/papers/alm2024-factorial-product-uniqueness?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Equal products of m!/m^m over distinct parameter sets. Mathesis, version 3. https://doi.org/10.5281/zenodo.24410081

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/736015507f370926a4b39c6a5ca4f090fc50cae3/D5/S3/FiniteGroups/FactorialProductNonunique.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/736015507f370926a4b39c6a5ca4f090fc50cae3/D5/S3/FiniteGroups/FactorialProductNonunique.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/736015507f370926a4b39c6a5ca4f090fc50cae3/D5/S3/FiniteGroups/FactorialProductNonunique.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/736015507f370926a4b39c6a5ca4f090fc50cae3/D5/S3/FiniteGroups/FactorialProductNonunique.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
