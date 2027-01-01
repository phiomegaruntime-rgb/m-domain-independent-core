# Provenance and preservation contract

Reference repository: [phiomegaruntime-rgb/m-domain-independent-core](https://github.com/phiomegaruntime-rgb/m-domain-independent-core).
Reference commit: [47d668e8c71ef4309b4096d2c0baf4235a528348](https://github.com/phiomegaruntime-rgb/m-domain-independent-core/commit/47d668e8c71ef4309b4096d2c0baf4235a528348).
Reference tree: `e1378a4d4099a6f18acab8b8a8649cfdeba735fa` (GitHub recursive tree response, not truncated).

- 14 original blobs and the original tests subtree.
- All existing paths, modes, object types and object identities must remain
  exactly the same in an additive navigation candidate.
- The [machine-readable original tree and repository-head manifest](original-tree.json)
  records the reference for comparison.
- [Release v0.1.0](https://github.com/phiomegaruntime-rgb/m-domain-independent-core/releases/tag/v0.1.0), release ID 401125097;
  tag ref object `7fa4ec0a45d72fbcc5f27832c6692f16be9be508`.
- [Existing closed pull request #1](https://github.com/phiomegaruntime-rgb/m-domain-independent-core/pull/1) remains in place.
- Other existing branches and their reference heads appear in the
  [repository map](REPOSITORY_MAP.md). No source repository is moved or deleted.

## Acceptance checks for this navigation layer

1. Candidate commit has the exact reference commit as its parent.
2. Recursive candidate tree is complete and every original entry has identical
   path, mode, type, SHA and (where returned) size.
3. The only new files are navigation documents and this manifest;
   no modified, removed or renamed files.
4. Existing branch heads and the known release/tag remain unchanged when
   the candidate is published on a new branch. Check again before any merge.
5. The local links in the new Markdown documents resolve in the candidate
   tree. Pinned external links point to the recorded public sources.

Git object comparison establishes preservation of the observed tree, not
scientific correctness, a comprehensive offline backup, or the continued
availability of an external repository. The account inventory is a record
of accessible state, not a claim that inaccessible material is absent.
No release, tag, repository setting, or existing issue/PR is altered by the
navigation files.
