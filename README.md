# Advanced Approximation Algorithms Notes

Lecture notes for **15-854(B) Advanced Approximation Algorithms** at Carnegie Mellon University, taught by **Anupam Gupta** and **Pravesh Kothari** in Fall 2021. Notes by Lichen Zhang.

**PDF:** [ApproxAlgorithmsNotes.pdf](ApproxAlgorithmsNotes.pdf)

**Topics:** set cover and max-coverage (greedy, LP rounding, hardness); Max-Cut (the Goemans–Williamson algorithm, integrality and rounding gaps, the spectral algorithm); sparsest cut (region growing and the Leighton–Rao LP, metric embeddings, spectral partitioning and Cheeger's inequality, the Arora–Rao–Vazirani algorithm); facility location (local search, LP rounding, hardness, primal-dual algorithms); hardness of approximation (vertex cover, sparsest cut, the Unique Games Conjecture, Boolean Fourier analysis, dictator tests); scheduling and strengthening LPs; iterated rounding; sum-of-squares SDP hierarchies; and behind the scenes: Gaussian elimination, the ellipsoid algorithm, and eigenvalue computations.

The notes are written from the lecturers' handwritten lecture notes as formal notes. Statements that were wrong in the handwritten notes are corrected. Any remaining errors are mine; corrections are welcome as issues.

## Building from source

```bash
latexmk -pdf main.tex
```
