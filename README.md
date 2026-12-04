# Sharp Birkhoff–Hopf Contraction, Exact Gap Infimum $1 - \tanh(|\beta|L)$, Sylvester Inertia, and Full-Spectrum Analysis of Source-Weighted Hypercube Kernels

Companion verification repository for **AIRR Record `ARR-2026-1A608PTGTC9XX9JZ` (v3)**  
Author: **Lluis Eriksson** (Independent Researcher, Östersund, Sweden — `editor@airr.science`)  
Published on: https://airr.science/papers/ARR-2026-1A608PTGTC9XX9JZ/

## Main Results

For finite source-weighted hypercube spin kernels $A_{w,\beta,L}(\sigma,\tau) = w(\sigma)\exp(\beta\sum_{j=1}^L \sigma_j\tau_j)$ on $X_L = \{-1,1\}^L$ with arbitrary strictly positive weights $w \in \mathbb{R}_{>0}^{2^L}$ and real coupling $\beta \in \mathbb{R}$:

1. **Theorem 1 (Elementary Birkhoff–Hopf–Ostrowski Contraction):** Proves the exact zero-calculus polynomial identity $4(\kappa^2(R-x)y - x(R-y)) = \kappa^2(R-d)^2 - (R+d)^2 - (\kappa^2-1)s^2$ and derives $|\lambda_2/\lambda_1| \le (\kappa-1)/(\kappa+1)$ with strict inequality whenever a split column pair has submaximal cross-ratio.
2. **Theorem 2 (Hypercube Cross-Ratio Rigidity, $L \ge 2$ Strictness, and $L = 1$ Attainment):** Proves exact weight invariance, antipodal rigidity ($|E| \le 4L$), $L \ge 2$ two-sided pigeonhole submaximality forcing strict $\delta(A_{w,\beta,L}) > 1 - \tanh(|\beta|L) = 2/(e^{2|\beta|L}+1)$, and exact $L=1$ unique attainment at uniform weights $w_0 = w_1$.
3. **Theorem 3 (Two-Corner Finite-$\varepsilon$ Sandwich, Complete Range, and Spin-Flip Symmetry):** Establishes an exact non-asymptotic finite-$\varepsilon$ upper bound for $w_\varepsilon$, proving the complete gap range $[1-\tanh|\beta|, 1)$ ($L=1$) and $(1-\tanh(|\beta|L), 1)$ ($L \ge 2$), plus exact $\beta \leftrightarrow -\beta$ gap invariance for all spin-flip-symmetric weights $w(-\sigma)=w(\sigma)$.
4. **Theorem 4 (Walsh–Hadamard Spectrum, Orthogonality, and Sylvester Inertia Dichotomy):** Proves the arbitrary-$L$ Walsh–Hadamard eigen-decomposition, full orthogonality $\sum_k \chi_S(k)\chi_T(k) = 2^L\delta_{ST}$, balanced subset-parity count $2^{L-1}$, and universal Sylvester inertia $(2^L,0,0)$ ($\beta>0$), $(1,0,2^L-1)$ ($\beta=0$), and $(2^{L-1},2^{L-1},0)$ ($\beta<0$) for every $w > 0$.

## Verification Suite

- **Lean 4.36.0 (Mathlib-free, `-DwarningAsError=true`):** `lean/HypercubeBirkhoffGapV3.lean` + `lean/AuditAxioms.lean` — 14 declarations (11 universal theorems + 3 zero-axiom benchmark certificates), `0 sorry`, `0 native_decide`, `0` custom axioms.
- **AST-Audited Zero-Float Rational Verifier:** `scripts/verify_hypercube_v3.py` (`ZERO_FLOAT_AST_CLEAN`, Faddeev–LeVerrier + Sturm root brackets, `24/24` live red-team rejections, `4/4` pytest integration checks).
- **Deterministic Canonical Digest (`master_sha256`):**  
  `69c4a61bb23f4f2e83c215526cd5e646214082e7c25233a4c960c3f449ba9504`

## Reproduce Locally

```bash
cd lean
lean -DwarningAsError=true -o HypercubeBirkhoffGapV3.olean HypercubeBirkhoffGapV3.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
cd ..
python3 scripts/verify_hypercube_v3.py
pytest -q tests/test_hypercube_v3.py
```

## Licenses

- Manuscript (`paper/`): CC-BY-4.0
- Derived verification data (`results/`): CC0-1.0
- Lean 4 & Python code (`lean/`, `scripts/`, `tests/`): MIT (`LICENSE`)
