# Belief Propagation with Guided Decimation (BPGD) for qLDPC & Circuit-Level Decoding

This repository contains a Python implementation and benchmarking study of **Belief Propagation with Guided Decimation (BPGD)** from Yao et al. ([arXiv:2312.10950v2](https://arxiv.org/abs/2312.10950)), along with a preliminary extension to circuit-level `Stim` Detector Error Models (DEMs).

## Overview

The notebook (`bpgd_qldpc_and_circuit_level_dem.ipynb`) is organized into two parts:

### Part I: Code-Capacity Benchmarks (Figs. 4–8 of Yao et al.)
* **Algebraic Code Constructions:** Exact implementations of the Panteleev–Kalachev ([arXiv:1904.02703v3](https://arxiv.org/abs/1904.02703)) CSS qLDPC codes verified for commutativity ($H_X H_Z^T = 0 \pmod 2$), dimension $k$, column/row weights, and girth $\ge 6$:
  * **A5** `[[180, 10]]` (Generalized Bicycle)
  * **B1** `[[882, 24]]` and **B2** `[[882, 48]]` (Generalized Hypergraph Product)
  * **C2** `[[1922, 50]]` (Hypergraph Product)
* **Binary BPGD (Figs. 4–6):** Vectorized flooding sum-product BP and BPGD under i.i.d. bit-flip noise on `B1` and `C2`, benchmarked against standalone BP and `BP-OSD-0` (`ldpc`).
* **Quaternary BPGD (Figs. 7–8):** Joint 4-state Pauli BP (`Q-BP`) and `Q-BPGD` under depolarizing noise on `A5` and `B2`:
  * On `A5` ($p = 0.04$): `Q-BPGD` ($T=10$) reduces BLER from `2.10e-4` (`Q-BP`) to `5.00e-5`.
  * On `B2` ($p = 0.04$): `Q-BPGD` ($T=10$) reduces BLER from `3.80e-4` (`Q-BP`) to `2.00e-5`.

### Part II: Preliminary Extension to Circuit-Level `Stim` DEMs
* Compiles a $d=5$, $r=5$ rotated surface code memory circuit in `Stim` into a space-time Detector Error Model ($m = 120$ detectors, $n = 1677$ fault mechanisms, heterogeneous priors).
* Evaluates message damping and five decimation policies (`abs_bias`, `llr_shift`, `min_llr`, `unsat_abs`, `unsat_min`) against `BP-OSD-0` and `MWPM` (`PyMatching`).
* **Key observation ($d=5, p=0.005$, 3,000 shots):**
  * Naive largest-bias decimation ($\arg\max \vert{}b_v\vert{}$) stalls at ~32% non-convergence even at $R=40$ rounds—likely because sparse space-time DEMs ($n \gg m$) are mostly quiet, causing repeated clamping of already-certain zero-faults.
  * Switching to global `min_llr` ($\arg\min b_v$) reduces non-convergence from 33.6% to 12.8% ($R=20$) and 8.1% ($R=40$). A gap to `BP-OSD-0` and `MWPM` remains, particularly when non-convergent shots are counted as failures.

## Repository Structure

```text
.
├── bpgd_qldpc_and_circuit_level_dem.ipynb   # Main notebook (code, sweeps, plots, references)
└── README.md
