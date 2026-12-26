# Maximum k-fault-tolerant outer mutual-visibility sets in K(n,2) for n >= 61 and floor(3n/2)-9 <= k <= 2n-13 in the outer part of Cicerone's Problem 1

**Authors:** Haobo Ma, Wenlin Zhang

For the outer part of Cicerone's Problem 1 (arXiv:2612.20000v1, §6.3, p. 26), we determine the maximum size of a k-fault-tolerant outer mutual-visibility set in K(n,2) for n ≥ 61 and floor(3n/2) − 9 ≤ k ≤ 2n − 13 by counting omitted pairs meeting a triple. An extremal set omits k + 11, k + 12 or k + 13 pairs. We characterize all extremal sets by the degrees in the graph of omitted pairs and the adjacencies among its degree-four vertices. At the second fault level of the interval for odd n and the third for even n, this graph consists of one or two disjoint K₅ components, respectively, and a cubic graph. The bound excluding vertices of degree five is sharp. When every triple that spans at most two edges meets at most twelve edges, a noncomplete graph of order n ≥ 61 and maximum degree at least five has at most floor(3n/2) + 6 edges.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25654216](https://doi.org/10.5281/zenodo.25654216)
- Concept DOI: [https://doi.org/10.5281/zenodo.25654215](https://doi.org/10.5281/zenodo.25654215)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [cicerone-2026-kneser-post-subcubic-outer](https://mathesis-omega-research.apps.chrono-ai.fun/papers/cicerone-2026-kneser-post-subcubic-outer?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Maximum k-fault-tolerant outer mutual-visibility sets in K(n,2) for n >= 61 and floor(3n/2)-9 <= k <= 2n-13 in the outer part of Cicerone's Problem 1. Mathesis, version 1. https://doi.org/10.5281/zenodo.25654216

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3679e2c8305650f2aea5ba53a2795e7acc715361/D5/S3/Combinatorics/Graph/Kneser/FaultVisibilityVariableDegree.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3679e2c8305650f2aea5ba53a2795e7acc715361/D5/S3/Combinatorics/Graph/Kneser/FaultVisibilityVariableDegree.lean) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3679e2c8305650f2aea5ba53a2795e7acc715361/D5/S3/Combinatorics/Graph/Kneser/FaultVisibilityVariableDegree.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3679e2c8305650f2aea5ba53a2795e7acc715361/D5/S3/Combinatorics/Graph/Kneser/FaultVisibilityVariableDegree.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
