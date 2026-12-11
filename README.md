# Disproof of Question 22 (Ballico–Gasparim–Rubilar 2022) and Gasparim–Köppe Theorem 5.3 Lower Bound on the Resolved Conifold $W_1$ in Lean 4

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234851-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4851)
[![Verify Lean 4](https://github.com/sntntHb/conifold-bundles-q22-disproof-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/conifold-bundles-q22-disproof-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076043.svg)](https://doi.org/10.5281/zenodo.25076043)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) complete negative resolution of **Question 22** in E. Ballico, E. Gasparim, and F. Rubilar, *25 open questions about vector bundles and their moduli* (*Proyecciones Journal of Mathematics* 41(2), 2022, pp. 403–436, `arXiv:2106.06434`; `FORM-21832`, completely disjoint from PR `#3684` on Question 19), together with a bonus refutation of the lower bound in Gasparim–Köppe (2010, Theorem 5.3) for splitting type $j = 3$.

## Main Results (Over Any Field $k$)

On the resolved conifold $W_1 = \mathrm{Tot}(\mathcal O_{\mathbb P^1}(-1) \oplus \mathcal O_{\mathbb P^1}(-1))$, Question 22 asks whether every admissible value of $h^1(W_1, \mathcal End(E))$ in the Gasparim–Köppe range $[(j^3 + 3j^2 - j)/3,\; (4j^3 - j)/3]$ is realized by some rank-2 vector bundle $E$ with $c_1(E) = 0$ and splitting type $j$. We prove:

1. **Exact Classification for Splitting Type $j = 2$ (`Question22.j2_exact_classification`, `j2_realized_values`, `question22_negative_j2`):** The admissible interval is $[6, 10]$, yet $h^1(W_1, \mathcal End(E_p)) \in \{6, 7, 9, 10\}$ for every such bundle — all four values are realized, while **$8 \in [6, 10]$ is a gap** (never realized).
2. **Global Impossibility of $h^1 = 8$ Across All Splitting Types $j \ge 0$ (`Question22.question22_negative_all_j`):** $j = 0 \implies h^1 = 0$; $j = 1 \implies h^1 = 1$; $j = 2 \implies h^1 \in \{6, 7, 9, 10\}$; $j \ge 3 \implies h^1 \ge 12 > 8$. Hence $h^1 = 8$ is never realized for any $j \ge 0$.
3. **Bonus Refutation of Gasparim–Köppe Theorem 5.3 for $j = 3$ (`Question22.j3_refutes_GK_lower_bound`):** Theorem 5.3 claims $h^1 \ge 17$ for $j = 3$. For $p_3 = (z^{-1} + z^2)u + (1 + z)v$, we prove formally over every field $k$ that $h^1(W_1, \mathcal End(E_{p_3})) \le 15 < 17$ (and verify exact dimension $13 < 17$ over $\mathbb Q, \mathbb F_2, \mathbb F_3$).

## Files

- [`Question22Resolution.lean`](Question22Resolution.lean) — 5,628-line standalone pure Lean 4 (`Init`-only) formalization (all 5 main theorems audited to `[propext, Classical.choice, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier checking exhaustive $\mathbb F_2$ (128 bundles) and $\mathbb F_3$ (2,187 bundles) sweeps for $j = 2$ and exact $j = 3$ cohomology over $\mathbb Q, \mathbb F_2, \mathbb F_3$.
- [`REPORT.md`](REPORT.md) — full literature audit through Dec 2026, proofs, and axiom audit.

## Verification

```bash
lean Question22Resolution.lean
python3 verify_all.py
```
