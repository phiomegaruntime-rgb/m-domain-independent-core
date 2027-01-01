# Preservation verification — 2027-01-01

AI-assisted audit of the published navigation branch, using GitHub reads after
the browser commits. This records the observed state before this audit note
was added. It does not assert an exhaustive backup or scientific replication.

## Reference and observed candidate

- Reference: `47d668e8c71ef4309b4096d2c0baf4235a528348`
- Candidate: `af889800bade448019c34ad26c6232d4d5a09335`
- Candidate tree: `4ce11207b7b867ecb2d15d630ad70cc567e02200`
- GitHub comparison: [reference to candidate](https://github.com/phiomegaruntime-rgb/m-domain-independent-core/compare/47d668e8c71ef4309b4096d2c0baf4235a528348...af889800bade448019c34ad26c6232d4d5a09335).

| Check | Observed |
|---|---|
| Recursive tree truncated | false |
| Original file blobs with identical path, mode, type, SHA and size | 14/14 |
| Original tests subtree identical | yes |
| Original paths modified, deleted or renamed | 0 |
| New file contents read back equal to prepared contents | 6/6 |
| All 37 recorded default-branch heads unchanged | 37/37 |
| All three pre-existing M core branch heads unchanged | 3/3 |
| Known release ID and v0.1.0 tag object unchanged | yes |
| Local links in prepared documentation resolve against candidate tree | yes |

## Correction to acceptance check 1 in PROVENANCE.md

The initial plan was a single candidate commit. The GitHub integration
denied writing; the authenticated browser allowed a new branch and three
successive additive commits. The literal requirement that the final
candidate's immediate parent is the reference is therefore not met.
The equivalent preservation constraint for this actual execution is
a verified direct, linear descendant chain. The first navigation commit
has the reference as its sole parent; each later commit has its predecessor
as its sole parent:

```
47d668e8c71ef4309b4096d2c0baf4235a528348 (reference)
 -> 829e7b486c35e4ab8aa7c17aec523df309647618
 -> 95d6189c3f36f1bcd01a53573ccfd26694217981
 -> af889800bade448019c34ad26c6232d4d5a09335
```

The check itself was reopened when the publication method changed.
This note supersedes only the immediate-parent wording for a multicommit
candidate, not the original tree identity requirements. No original source
was altered. Recheck the tree and branch heads after appending this note
and before any merge.
