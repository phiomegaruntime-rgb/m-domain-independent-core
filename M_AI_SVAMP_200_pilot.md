# M — Shared-model relational representation and verification: a 200-problem SVAMP pilot
**Massimiliano Brighindi — M (relational mechanics) | AI-assisted implementation and verification | 21 December 2026**

## What was investigated
Can reconstructing dependencies, availability, referents, units and actual events before choosing an equation improve the performance of the same learned model? This is a controlled pilot, not a demonstration of superiority of M over general reasoning or modern LLMs. It does not modify M's core formula or any commercial AI weights.

Data: SVAMP, Patel, Bhattamishra and Goyal, *Are NLP Models really able to Solve Simple Math Word Problems?* (NAACL 2021). Original source: https://github.com/arkilpatel/SVAMP/blob/main/SVAMP.json ; exact blob aad093525105c6331581d7082250b9c22578271e; SHA256 5be77703a6d891ae476d7c082787ad361392aa02453b132516cdd5f4e7934e3e. 1,000 existing benchmark problems, 800 fixed for training and 200 for testing (number-masked exact body-template groups do not cross partition; near-paraphrases may cross). 793 eligible training items; all 200 test items scored. Protocol, split and code locked before primary test inference; predictions committed to SHA256 before scoring.

## Primary comparison
One local TF-IDF/logistic equation classifier with shared 92 × 16,000 coefficients, identical candidate equation classes and one probability pass per configuration. Only the input representation and final relational constraints differ. Same arithmetic eligibility; not equal computation time.

| Configuration | Correct / 200 | Accuracy |
|---|---:|---:|
| Ordinary input | 34 | 17.0% |
| M relational representation | 39 | 19.5% |
| M representation + relational constraints | 50 | 25.0% |

Combined vs ordinary: +8.0 percentage points; 18 gains, 2 losses; 95% paired bootstrap CI +4.0 to +12.5 pp; exact two-sided McNemar p=0.00040245. Input representation alone: +2.5 pp, CI -0.5 to +5.5 pp, inconclusive. Available correct equation in 196/200 cases. Absolute accuracy remains weak and the intervention is narrow; 12 explicit witnesses and four additional heuristic interventions were activated.

## Exploratory equal-text-length control
A newly fitted shared classifier with a local lexical-context view and an M view, identical whitespace word count per item, same 793 training items, same held-out 200 test cases and one probability pass per view. This control was designed after observing primary results, so it is **not independent external validation**.

| Configuration | Correct / 200 | Accuracy |
|---|---:|---:|
| Ordinary local context | 38 | 19.0% |
| M relational representation | 43 | 21.5% |
| M representation + relational constraints | 53 | 26.5% |

Combined vs ordinary context: +7.5 pp; 20 gains, five losses; 95% paired bootstrap CI +3.0 to +12.5 pp; exact two-sided McNemar p=0.0040773. Input-only effect remains inconclusive. Equal word count does not equal computation.

## Why a relation matters
Example chal-163: a problem asks for the difference between salty and sweet cookies **eaten**, not those initially present. The applicable quantities are 28 and 15, giving 13. Ordinary and M-input-only selected -3; the explicit event relation recovered the available correct expression. The two primary regressions are also documented: a rate per necklace and a maximum bus capacity mistaken for an actual count. The native source audit detected one numerical inconsistency, chal-680: equation (4−2)+3=5, native answer 1; excluded during training and no test label modified.

## Reproduction and limits
A fresh fit produced bit-identical model, primary predictions, scored rows and report. Internal algorithmic audit recomputed 18,400 equation availability checks and 600 selected primary answers; the additional control audit recomputed 600 selected answers. The public lightweight reproduction archive contains scripts, frozen protocols, splits, all outputs, audits, SHA-256 manifests and pinned source retriever. The original source data and serialized model are not redistributed; the verified model can be regenerated. The main-input computation median was about 0.042s ordinary vs 0.133s enriched for 200 items (local hardware; additional feature construction/constraint overhead). This is a local statistical classifier, **not ChatGPT**, and no missing-information or self-correction benchmark is asserted.

The next required step is an independent replication on modern language models with matched inference resources, strong conventional semantic comparators, locked scoring and transparent negative results. We welcome researchers who wish to reproduce or falsify this limited result. M as a conceptual method is attributed to Massimiliano Brighindi; software and experiment were implemented with AI assistance.
