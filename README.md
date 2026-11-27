# Infinitely many irrational ζ(2n+1) in Lean 4 (Rivoal / Ball–Rivoal, formal-conjectures' statement)

Author: Sky ([@ChironTheCentaur](https://github.com/ChironTheCentaur)). Standalone package, 2026-11-27.

> **AI disclosure.** The Lean proofs and this package were written with AI assistance (Claude, by Anthropic), under
> the author's direction. The result is listed only because the Lean kernel checks it here and `#print axioms`
> shows nothing beyond Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## The theorem

Rivoal (2000), Ball–Rivoal (2001): infinitely many of the values ζ(3), ζ(5), ζ(7), … are irrational.

```lean
namespace RiemannZetaValues

theorem infinite_irrational_at_odd :
    { n : ℕ | ∃ x, Irrational x ∧ riemannZeta (2 * n + 1) = x }.Infinite
```

Same name and statement, token for token, as google-deepmind/formal-conjectures
(`FormalConjectures/Wikipedia/RiemannZetaValues.lean`, commit `ea8e3e19`, category research solved, proof `sorry`).
formal-conjectures is on another Lean toolchain and cannot be imported, so the statement is checked twice: by text
(`controls/ball_rivoal_fc_fidelity.py`) and by elaborating formal-conjectures' statement text in its own namespace and
comparing the resulting `Expr` with our theorem's type (`controls/BallRivoalFCExprFidelity.lean`). No hypothesis: no
RH, no GRH.

## The proof

Sprang's elementary route (J. Sprang, arXiv:1802.09410, §§1–3), in eight rungs:

1. `Endgame`: if only finitely many ζ(2k+1), k ≤ M, were irrational, a fixed integer polynomial Q with Q(2^{2k+1}) = 0
   for k ≤ M combines Sprang's linear forms into integers that tend to 0 yet are eventually nonzero.
2. `PartialFrac`: integral partial-fraction expansions of Sprang's rational functions R_n^{(D)}.
3. `SprangR`: the sums r_n^{(D,j)} are linear forms in odd zeta values with d_n-integral coefficients.
4. `SprangL14`, `SprangL15`, `HurwitzSum`: Sprang's Lemmas 1.4 (corrected) and 1.5, summing over divisors.
5. `DnGrowth`: d_n = lcm(1..n) ≤ e^{(1+ε)n}, from ψ(x) ~ x (`LeanClassics.PNT`).
6. `UpperBound`: d_n^s r_n → 0.
7. `Sandwich`, `Unimodal`, `PeakWidth`: the ratio of linear forms tends to 2^{β+1} − 1.
8. `Assembly`: Sprang's forms exist for every m, hence the theorem.

The mathematics is Rivoal's, Ball–Rivoal's and Sprang's; the formal proof is ours.

## Other Lean work we know of (searched 2026-11-27)

| where | what it has |
|---|---|
| google-deepmind/formal-conjectures `Wikipedia/RiemannZetaValues.lean` | the statement, proof `sorry`, no `formal_proof` link |
| formal-conjectures pull requests 2474, 3002, 3033 (closed) | "formally solved" submissions, closed unmerged |
| epoch-research/LeanOpenProblems | the statement (benchmark copy), no proof |
| this package | formal-conjectures' exact statement, proved |

Searched by GitHub code search (default branches only) and formal-conjectures' PR list. "None found" is a search
result with those limits, not proof that nothing exists.

## What is in the package

The import closure of the result, 155 modules (57084 lines of Lean) under their original module names.
`Zeta23/` is a subset of Anthropic's zeta-23-lean (Apache-2.0, `LICENSE.zeta23`, `NOTICE.zeta23`), ported to Lean
v4.35.0, used for ψ(x) ~ x. Only Mathlib (pinned at `56a005855ea17e0b0958f73ec801ae140b0a1679`) is fetched at build time. Source commit:
`6735f128ba33172908aead33feebb035fb70d6e6`.

## Verify it

```
python3 check.py
```

It runs `lake exe cache get` and `lake build` (every module), then:

* `AxiomAudit.lean`: 244 `#print axioms` lines. PASS needs every one to report only standard axioms, and the
  set of reported names to equal the set listed.
* `PlantedSorry.lean`: a planted `sorry` that the audit must report as `sorryAx`, so the audit is shown able to fail.
* `controls/BallRivoalFCPlant.lean`: 45 false variants across the eight rungs that must fail at exactly the expected
  lines, beside true restatements, which must be accepted.
* `MANIFEST.sha256`: every checked file hashes to the shipped bytes.

It writes `CHECK_RESULT.json` and exits 0 only on PASS.

Statement fidelity:

```
lake env lean controls/BallRivoalFCExprFidelity.lean     # prints FIDELITY EXPR-EQUAL
git clone https://github.com/google-deepmind/formal-conjectures FC
git -C FC checkout ea8e3e198ded6fc73efb7f5653b74b28ac4ae1a8
python3 -I controls/ball_rivoal_fc_fidelity.py FC --self-test
```
