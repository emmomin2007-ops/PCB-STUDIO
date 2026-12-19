# DR-0004: PCBSim reference import: history, provenance and integrity

**DR-0004   Type:** governance change

**What changes and why:**

Scope: the one import of PCBSim as a read-only reference (the owner's Stage 0 decision 3; workflow specification section 8.1, first paragraph). No workflow text is edited.

Source, as approved by the owner on 2026-12-11. The audit verifies it and does not choose it:

- repository: `https://github.com/emmomin2007-ops/pcb-tester` (the owner's public fork of `https://github.com/rafaelandresmaio2005-ui/pcb-tester`)
- branch: `windows-port`
- source commit: `a297f9282ab2bb21078d57fa4ffb954c3ac32449` (read from the source at step 10; it begins with `a297f92`)
- source tree: `9bb700b53f94c33268f50d468aaa13fbb38029b1`
- history: the 196 commits reachable from the source commit

If the source does not match any of these values, the import stops and the owner is asked. If the branch has moved past `a297f92`, the import still takes `a297f92`.

History. Each of these commits enters the repository unchanged: hash, author, committer, dates and message. Nothing is rewritten, squashed, filtered or given our trailers. Three sentences of the workflow specification (`PCBStudio_AI_DEVELOPMENT_WORKFLOW_v1.md`, revision 4) therefore cannot hold for the imported commits. This record names them:

1. Section 8: "Every commit carries trailers: `Change:`, `Slice:`, `Task:`, `Kind: plan | implement | test | repair | status | docs`."
2. Section 8.1: "Every commit that copies outside code carries `Origin: <repository>@<commit>:<path>`."
3. Section 8.1: "a commit with an `Origin:` trailer needs a matching, complete row in the design and in the module's `SPEC.md`"

What holds instead:

- Integration method. Git's documented sequence ("How to use the subtree merge strategy"):

  ```
  git merge -s ours --no-commit --allow-unrelated-histories <source commit>
  git read-tree --prefix=reference/pcbsim/ -u <source commit>
  git commit
  ```

  The result is one commit of ours with two parents, the slice branch and the source commit, and the source tree unchanged at `reference/pcbsim/`. Only this commit carries our trailers and `Origin:`. Provenance is recorded at this project-owned boundary and in the audit record, never inside an imported commit.
- Private-address check, mandatory, before any import. The audit reads every author and committer address of the 196 commits and shows the list to the owner. If his private address is in it, the import stops and he is asked. The addresses are not copied into the audit record.
- Full-file integrity evidence:
  (a) the tree of `reference/pcbsim/` in the integration commit equals the source tree;
  (b) the source commit is an ancestor of the integration commit;
  (c) 196 commits are reachable from the source commit;
  (d) the SHA-256 of every file at the source commit is listed in `docs/licences/PCBSIM-SHA256.txt`, and the list computed from the integration commit is identical;
  (e) the Windows check repeats (a) and (b) on every pull request and on `main`.
- The origin row sits in the design of the Stage 0 plan and in `docs/licences/PCBSIM-AUDIT.md`. The reference copy is not a module. No file is added inside `reference/pcbsim/`, because that would end its identity with the source tree.
- Steps 2 to 6 of section 8.1 begin when a piece is taken from the reference copy into a module. The import characterizes nothing.

The original fork and the Windows port stay untouched. This record does not state what PCBSim's licence is; the audit record does. This record is not legal advice.

**Affected controls or tasks:**

- Workflow specification, sections 8 and 8.1: the three sentences above do not hold for the 196 imported commits. Their text is unchanged.
- The Stage 0 plan (`stage-0-foundation`): tasks T-100 (audit record), T-111 (import and reference-integrity step) and T-112 (licence inventory and notices).
- The Windows checks `pr-checks.yml` and `main-checks.yml`: the reference-integrity step.
- The validator of the workflow, when it is built: it accepts the imported commits and the integration commit on the basis of this record.

**New approach (for an unblock):** not applicable.

**Owner approval:** approved for drafting by the owner on 2026-12-12. Draft accepted in principle by the owner on 2026-12-12. The source commit's 40-character form and the audit evidence were filled in and verified at step 10 (T-100, `docs/licences/PCBSIM-AUDIT.md`). The owner's import go/no-go is tracked under AC12 in T-100; this document itself grants no import authorization. Approval label: to be applied by the owner on the governance pull request that brings this record alone to `main` (workflow section 12, rule 2; expected GitHub #4); not yet applied.
