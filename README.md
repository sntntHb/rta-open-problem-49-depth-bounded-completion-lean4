# RTA Open Problem #49 — Complete Resolution (Lean 4 + Python Verification)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-PR%20%235045-informational.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5045)

**Problem Source:** The RTA List of Open Problems (`FORM-21223`), **Problem #49** (Miki Hermann, December 1991).
**Title:** *"Can completion always be made terminating when limiting the depth of occurrences of critical pairs?"*
**Resolution:** **NO** (resolved completely for both the body question and the abstract question, with explicit minimal counterexamples formally verified in standalone pure Lean 4 `v4.36.0`).

## Summary of Results

1. **Negative Resolution of the Body of Problem #49:**
   There exists a finite 2-equation monadic equational system
   $$E_1 = \{\, a(b(x)) = b(a(x)),\; c(a(x)) = d(x) \,\}$$
   and a polynomial reduction ordering $`>_1`$ such that:
   - Unbounded Dershowitz–Jouannaud (1990) Knuth–Bendix completion diverges, generating the infinite interreduced system $`\{ a(b(x)) \to b(a(x)) \} \cup \{ c(b^k(a(x))) \to d(b^k(x)) \mid k \ge 0 \}`$.
   - For **every** finite overlap-depth bound $`n \in \mathbb{N}`$, restricting critical-pair generation to overlap positions of depth $`\le n`$ terminates at the finite interreduced terminal state $`R_1(n)`$ of size $`n + 2`$, because the unique remaining non-joinable critical pair lies at overlap depth $`n + 1 > n`$.
   - Hence there is **no** finite depth $`N`$ above which depth-$`n`$-bounded completion remains non-terminating.

2. **Negative Resolution of the Abstract of Problem #49:**
   There exists a finite 1-equation monadic equational system
   $$E_2 = \{\, a(b(a(x))) = b(a(x)) \,\}$$
   and a polynomial reduction ordering $`>_2`$ (counting occurrences of $`a`$) such that:
   - Unbounded completion diverges, generating $`\{ a(b^k(a(x))) \to b^k(a(x)) \mid k \ge 1 \}`$.
   - For **every** finite overlap-depth bound $`n \ge 2`$, depth-$`n`$-bounded completion **still** diverges, because overlapping $`a(b(a(x))) \to b(a(x))`$ with $`a(b^k(a(x))) \to b^k(a(x))`$ at **fixed depth 2** yields $`a(b^{k+1}(a(x))) \to b^{k+1}(a(x))`$ for every $`k \ge 1`$.
   - Hence limiting overlap depth cannot always force completion to terminate.

## Files

- `RTA49.lean` — Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization proving `RTA49.rta_open_problem_49_resolved`.
- `lean-toolchain` — Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Independent stdlib-only Python verifier (computational completion simulation + static audit + Lean 4 compilation and axiom check).
- `REPORT.md` — Full mathematical report, theorem inventory, and verification log.

## Quick Verification

```bash
python verify_all.py
```

Expected output: `ALL CHECKS PASSED`.
