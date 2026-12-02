# Erdős Problem 166 in Lean 4: R(4,k) ≥ c·k³/(log k)⁶

A complete Lean 4 / Mathlib formalization of a lower bound for the off-diagonal
Ramsey number R(4,k) of the form `k³ / (log k)^{O(1)}`, answering
[Erdős Problem 166](https://www.erdosproblems.com/166)
(Justin Sun Prize catalog entry JSP-000163).

The proof follows Mattheus and Verstraëte, *The asymptotics of r(4,t)*,
Ann. of Math. 199 (2024) ([arXiv:2306.04007](https://arxiv.org/abs/2306.04007)):
a Hermitian unital over GF(q²), its secant lines, and random bipartitions of the
cliques of secants through each point, followed by a container argument and random
sampling. One step differs. The paper's eigenvalue estimate is replaced by a direct
counting bound over the cliques, which is simpler to formalize but gives exponent 6
on the logarithm instead of the paper's 4. Any fixed exponent answers the problem.

## Main result

In `Erdos166.lean`:

```lean
theorem r4_lower : ∃ c C : ℝ, 0 < c ∧ 0 < C ∧ ∀ᶠ k : ℕ in Filter.atTop, ∃ N : ℕ,
    C * (k : ℝ) ^ 3 / (Real.log k) ^ c ≤ N ∧
    ∃ G : SimpleGraph (Fin N), G.CliqueFree 4 ∧ Gᶜ.CliqueFree k
```

For every large `k` there is a graph on `N ≥ C·k³/(log k)^c` vertices with no 4-clique
and no independent set of size `k`, so R(4,k) > N. The proof uses `c = 6` and
`C = 1/(88000³ · 1.2·10⁶)`.

The statement uses only Mathlib definitions (`SimpleGraph`, `CliqueFree`, graph
complement, `Real.log`). It is the graph-existence form of the bound. The step from it
to a statement about a Ramsey-number function, such as `erdos_166` in
[formal-conjectures](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/ErdosProblems/166.lean),
is the usual one-line argument and is not formalized here.

## Axioms

```
#print axioms r4_lower
-- 'r4_lower' depends on axioms: [propext, Classical.choice, Quot.sound]
```

These are Lean's three standard axioms. The file contains no `sorry`, `admit`,
`axiom` declarations, `native_decide`, `implemented_by`, `unsafe`, `opaque` or
`set_option`.

## Building

You need [elan](https://github.com/leanprover/elan) (the Lean version manager).

```bash
git clone https://github.com/ojrad13o/erdos-166-r4k-lower-bound-lean.git
cd erdos-166-r4k-lower-bound-lean
lake exe cache get        # download prebuilt Mathlib
lake build                # check Erdos166.lean
lake env lean Check.lean  # print the axioms of r4_lower
```

Pinned versions: Lean `v4.37.0-rc1` (`lean-toolchain`) and Mathlib commit
`d4b51dd69405cb20aa3911863691c93959225bc7` (`lakefile.toml`, `lake-manifest.json`).
GitHub Actions builds the project and runs the axiom check on every push
(`.github/workflows/lean_action_ci.yml`).

## Verification status

The full file was checked on [live.lean-lang.org](https://live.lean-lang.org)
(Lean v4.37.0-rc1 with Mathlib master) on 2026-12-02 with 0 errors and the axioms
shown, and re-checked in a fresh session together with an independently typed copy
of the statement. The Mathlib pin above is the commit in that site's project
manifest as of 2026-11-27; if the first build fails on a Mathlib API change, bump
the pin. It has not yet been built locally with `lake`; the first GitHub Actions
run provides that check.

## Prior work

An independent Lean formalization of Erdős Problem 166, with the stronger exponent 4,
exists in
[plby/lean-proofs](https://github.com/plby/lean-proofs/blob/main/src/latest/ErdosProblems/Erdos166.lean)
(added 2026-08-17). It uses a different route, through a general off-diagonal Ramsey
construction. This repository was developed separately and does not use it.

## Authors

- Mathematics: Sam Mattheus and Jacques Verstraëte.
- Formalization: Jaden Radcliff and Claude (Anthropic). The Lean proof was generated
  by Claude, an AI model, and checked by the Lean kernel.

## License

Apache 2.0. See `LICENSE`.
