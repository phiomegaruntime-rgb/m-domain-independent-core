# Core, implementation and verification

## Fixed reference and accessible representation

The unchanged primitive formula is `M = (F <-> F)^infinity`.
The original [README](../README.md) defines the domain-independent core.
The [recursive substrate protocol](../M_RECURSIVE_PROTOCOL.md) defines retention,
relation, derivation, reinsertion, recalculation, subtraction, inversion and
saturation within an accessible substrate. It does not replace the formula.

| Relationship | Original source | Verification / boundary |
|---|---|---|
| Primitive comparison, structural subtraction, residual, REOPEN and frontier | [m_core.py](../m_core.py) | [Core tests](../tests/test_m_core.py); candidate generation is external to this engine |
| Reinsertion, recalculation and global saturation | [m_recursive_protocol.py](../m_recursive_protocol.py), [protocol](../M_RECURSIVE_PROTOCOL.md) | [Recursive tests](../tests/test_recursive_protocol.py), [contract tests](../tests/test_protocol_contract.py); a stopped execution is not saturation |
| Fixed point vs epistemic verdict | [Protocol sections 8-9](../M_RECURSIVE_PROTOCOL.md) | [Fixed-point verdict tests](../tests/test_fixed_point_verdicts.py); a fixed point is not itself proof of a necessary result |
| Application to a domain | [Evidence map](EVIDENCE.md) | Source inputs, assumptions, comparators and measurement define the verified scope |

## Operational research loop

- Identify the question, available substrate, relations, required inputs and
  constraints at the relevant scale. Record their sources.
- Distinguish necessity from available support, and candidate measures from
  observed outcomes. Include the evaluator and its assumptions.
- Preserve alternatives, incompatible constraints and exact discrepancies.
  Reinsert genuine information; update conclusions that depend on it.
- Run the appropriate executable checks against the pinned source. Keep
  reproducible outputs, including regressions and counterexamples.
- Separate a local result from the exhaustion of the accessible substrate.
  An execution budget, missing source or untested verifier cannot establish
  universal closure. The original protocol defines OPEN, SATURATED, FROZEN
  and OPEN_UNRESOLVED; use those labels only under its stated conditions.

The existing test command is `python -m pytest -q`. This navigation change
does not rerun or extend the scientific tests. It checks Git object preservation
and links, not the empirical validity of all research claims.
