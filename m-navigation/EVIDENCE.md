# Evidence map: claims, artifacts and open dependencies

All entries are descriptions of existing public results, not new replications
or claims of universal validity of M.

| Case | Source and reproduction | Reported result and limitation |
|---|---|---|
| Evidence sufficiency and fault-tolerant verification | [Report](../M_AI_evidence_v0.1.0.md), [frozen archive](../M_IA_cardine_verifica_2026-12-21.zip), [release v0.1.0](https://github.com/phiomegaruntime-rgb/m-domain-independent-core/releases/tag/v0.1.0) | 1,800 synthetic finite-field tasks; full feasible plan matched the conventional exact planner (not superiority). Robust verification depends on a stated single-corruption assumption; two corruptions yielded a counterexample. |
| SVAMP 200-problem pilot | [Report](../M_AI_SVAMP_200_pilot.md), [reproduction archive](../M_SVAMP_200_reproduction_2026-12-21.zip), [public figure](../M_SVAMP_200_LinkedIn_EN.png) | Shared local classifier: 34/200 ordinary, 50/200 representation plus constraints. Representation alone inconclusive; absolute accuracy low, computational resources not matched; no modern LLM superiority established. |
| SIE CPU mean pooling | [Pinned case dossier](https://github.com/phiomegaruntime-rgb/m-domain-independent-core/tree/856b2fdeeb17a616795870fdafbbe7335256e47c/case-studies/sie-mean-pooling) | Component experiment: large measured shapes faster; small tested shape slower. Numerical tolerance, not bitwise equivalence; not adopted upstream; no whole-server performance claim. |
| C89d exact affine replay | [Pinned independent repository](https://github.com/phiomegaruntime-rgb/c89d-affine-replay/tree/77d5651ebbde534734804812f5a5b5cf6f2155a1) | Exact recount reported against Ricardo Pinho's published certificate, with attribution and pinned input. Maintainer classification remains for review. Verification of a certificate does not establish a general methodological advantage. |

## Next frontier

- For each claim, trace the originating artifact, frozen input, code, output,
  comparator, assumptions and status of independent reproduction.
- Distinguish original author attribution, AI-assisted work, upstream source
  ownership, upstream acceptance and independent review.
- Keep negative results and failed assumptions alongside positive results.
- Acquire and verify missing dependencies before making stronger claims.
- New empirical comparisons must use a locked protocol and relevant strong
  alternatives with matched resources where applicable.

The SHA-256 values for scientific archives and the source/version requirements
are in their original reports. Git identity is recorded separately in
[PROVENANCE.md](PROVENANCE.md); it is not a new verification of archive internals.
