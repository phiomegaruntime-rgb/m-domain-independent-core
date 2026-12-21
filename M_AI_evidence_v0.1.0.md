# M — Evidence sufficiency and fault-tolerant verification in AI
**Experimental release v0.1.0 — 2026-12-21**

M (relational mechanics): Massimiliano Brighindi. AI-assisted implementation, experiments and documentation. This standalone research artifact does not modify the recursive core or assert empirical universality of M.

**Frozen artifact:** [M_IA_cardine_verifica_2026-12-21.zip](M_IA_cardine_verifica_2026-12-21.zip)  
SHA-256: `37d98f0ed1822aaa938f2cb9f56452eefb7eb8681bdcee08b511a6762be94a41`.

## Question
Can an AI distinguish the evidence it needs from the evidence that is merely present, while accounting for the availability and cost of obtaining trustworthy evidence? A generative model may be internally consistent yet wrong if its premises are false. Verification is itself a dependency of the decision.

## Tested scope
A small trained autoregressive neural decoder, fixed weights, 1,800 held-out synthetic linear reasoning problems over a finite field, 10,800 primary decisions. All acquisition policies share the same sources and resource ceiling; a structured verifier may replace the neural proposal. The benchmark is not a pre-trained LLM, real-world dataset, or validation of a proprietary AI. Costs and source faults are controlled experimental choices.

| Policy | Correct | Incorrect | Abstain | Acquisition units |
|---|---:|---:|---:|---:|
| Direct neural decoder | 332 | 1468 | 0 | 0 |
| Verify available evidence only | 269 | 0 | 1531 | 0 |
| One-step greedy | 1671 | 0 | 129 | 3055 |
| Two-step greedy | 1693 | 0 | 107 | 2990 |
| M-inspired full feasible plan | 1693 | 0 | 107 | 2684 |
| Conventional exact planner | 1693 | 0 | 107 | 2684 |

The full plan reduced acquisition units by 10.23% versus the two-step policy but considered more subsets. It exactly matched the conventional optimum: **no superiority over the exact conventional planner was established.**

## Reconstructing the verifier
Ordinary finite-field certification fails if an indispensable acquired value is false. Exhaustively altering one value on each ordinary selected path yielded 11,094 wrong outputs. With an explicit assumption that initial observations are correct and at most one purchased observation can be false, the fault-tolerant decoder applied to the unchanged plan resolved only 269 cases on clean sources. Replanning for the new dependency resolved 455 (same resource ceiling, +69.1%); all 3,576 single-source perturbations of its selected paths retained the correct result. These are different selected paths and therefore not identical perturbation sets. Two corrupted sources produced a counterexample.

The construction uses standard finite-field linear algebra and Hamming-distance error correction. The M contribution here is the operational focus on dependencies, effective availability and the dependencies of the verifier itself, not a claim to have invented these mathematical tools.

## Reproduce
Extract the archive. From the extracted folder, use Python with NumPy 2.3.5 and scikit-learn 1.8.0:
```sh
python experiment.py
python robust.py
python audit.py
```
The archive also contains pre-run protocols, raw traces, summary CSVs, model weights, a reproducibility script and a bitset-based independent algorithmic audit (not external peer review). The seven substantive result files were reproduced exactly, excluding elapsed timings. The complete technical account is in the enclosed Italian README.

**Open question:** does the approach improve a frozen language model's reliability on independently grounded tasks under matched inference, tool and latency budgets? No claim is made yet.
