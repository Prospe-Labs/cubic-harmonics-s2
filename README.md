# Three sharp inequalities for cubic spherical harmonics on S²

**Prospe Labs — version 1, 10 December 2026.** Contact: prospedesk@gmail.com

**Status.** The proofs were found with AI systems under human direction, and every step was cross-read by several independent AI
systems; the elementary computations were also checked numerically. **No external mathematician has refereed this note.** Please
treat it as a claim to be checked; reports of errors are welcome.

The note is [`article/cubic-harmonics-s2-v1.pdf`](article/cubic-harmonics-s2-v1.pdf) (6 pages; LaTeX source next to it). The
proofs are short and by hand: one polar chart, one meridian lemma and a projective normal form. No computer certificates are used.

## Results

Let ℋ₃ be the 7-dimensional space of real cubic harmonic polynomials on ℝ³, restricted to the unit sphere S² with the normalized
surface measure σ, and ‖Y‖₂² = ∫ Y² dσ. For every nonzero Y in ℋ₃:

| | statement | equality exactly for |
|---|---|---|
| **A** (sup norm) | ‖Y‖²_∞ ≥ (35/9) ‖Y‖₂² | the orbit of x₁x₂x₃ under O(3), up to scale |
| **B** (density at zero) | p_Y(0) ‖Y‖₂ ≥ 2/(3√7) | the zonal harmonics |
| **C** (nodal ratio) | E\|Y\| ≤ (273/80) p_Y(0) E[Y²] | the zonal harmonics |

Here p_Y(0) is the density at 0 of the law of Y under σ. By the identity of Sogge and Zelditch, Theorem C says that on the
nodal curve the ds/|∇Y|-average of |∇Y|² is at most 273/160 times its average over the sphere.

**Theorem A proves the case n = 3 of Conjecture 6.8 of V. G. Tkachev**
(*Hsiang cubics as spherical Chebyshev polynomials: equioscillation and idempotent quadrature*, arXiv:2610.13532), value and
equality case. The case n = 4 of that conjecture (the value 32/9 and the Lawson cubic) is not treated here.

## Files

| path | what |
|---|---|
| `article/cubic-harmonics-s2-v1.pdf` | the note |
| `article/cubic-harmonics-s2-v1.tex` | its LaTeX source (pdflatex, standard packages) |
| `SHA256SUMS` | checksums of the files above and of this README and the licence |
| `LICENSE` | MIT |

## How to cite

Prospe Labs, *Three sharp inequalities for cubic spherical harmonics on S²: sup norm, density at zero, and a nodal flux ratio*,
version 1, 10 December 2026, https://github.com/Prospe-Labs/cubic-harmonics-s2
