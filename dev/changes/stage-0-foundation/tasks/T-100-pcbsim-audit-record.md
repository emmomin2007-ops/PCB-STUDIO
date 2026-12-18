# T-100: PCBSim audit record

```
id: T-100   slice: S-03   status: IN_PROGRESS   depends_on: [T-090]
arch_refs: [section 1 rows 4, 5 and 9, section 13 R7, section 15 licence and distribution gate]
allowed_paths: [docs/licences/PCBSIM-AUDIT.md, docs/licences/PCBSIM-SHA256.txt,
                docs/architecture/decisions/DR-0004-pcbsim-reference-import.md,
                dev/changes/stage-0-foundation/design.md,
                records: dev/changes/stage-0-foundation/tasks/T-100-pcbsim-audit-record.md, dev/changes/stage-0-foundation/slices/S-03-pcbsim-reference.md,
                acceptance records of S-02: dev/changes/stage-0-foundation/slices/S-02-repository-validation.md,
                dev/changes/stage-0-foundation/tasks/T-071-placeholder-notes.md, dev/changes/stage-0-foundation/tasks/T-072-repository-validation-check.md]
class: docs-only
```

Locked step 10. Class reason: records and a decision record; no code and no
test. The Windows check compares against values written in the workflow files
and reads none of these files. `depends_on` holds T-090 because the locked
sequence puts step 9 before step 10.

As the first task of pull request 3, this task also writes the acceptance
record of slice S-02, in a commit of `Kind: status` (design, "Data and state").

This task settles assumptions A20 to A25 of the design. It is the origin
record that workflow section 8.1, step 1, asks for before any code is taken.

**Preconditions:** T-090 is accepted; the owner gave his explicit start. The
task reads the public fork. It changes nothing there.

## Outcome

The audit record states PCBSim's licence and the licences of what it bundles,
its origin and the integrity method. The owner sees it, with the final text of
DR-0004, before any import.

## The approved source (owner, 2026-12-11; DR-0004)

- repository: `https://github.com/emmomin2007-ops/pcb-tester`
- branch: `windows-port`
- commit: `a297f92`
- tree: `9bb700b53f94c33268f50d468aaa13fbb38029b1`
- history: 196 commits

The audit verifies this source. It does not choose one.

## Out of scope

Any import. Any run, build or test of PCBSim. Any change to the fork or the
Windows port. Any statement about PCBStudio's own licence. Legal advice.

## Acceptance criteria

- **AC1.** The source is verified: the commit exists in the fork, its
  40-character form begins with `a297f92` and is recorded; its tree is
  `9bb700b53f94c33268f50d468aaa13fbb38029b1`; 196 commits are reachable from
  it. If any value differs: stop and ask. If the branch has moved past this
  commit, the commit stays the source.
- **AC2.** PCBSim's licence is recorded as read in the source at that commit:
  the file path, the name of the licence and the date read.
- **AC3.** The licences of what PCBSim bundles are listed, each with its path
  and where it was read. Open points are listed as open, not guessed.
- **AC4.** The source tree contains PCBSim's own licence file and notices;
  their paths are recorded (locked step 11). If they are missing: stop and
  ask, because nothing may be added inside the copy.
- **AC5.** Private-address check, mandatory. Every distinct author and
  committer identity of the 196 commits is shown to the owner in the chat. He
  confirms that his private address is not among them; the date is recorded.
  The addresses are not copied into the audit record. If his private address
  is found: stop and ask before importing.
- **AC6.** Completeness: submodule links and large-file pointers are listed,
  or "none"; the total size and the largest files are recorded; anything that
  GitHub would refuse is named.
- **AC7.** `docs/licences/PCBSIM-SHA256.txt` lists the SHA-256 of every file
  at the source commit, computed from the Git objects, one line per file,
  sorted by path. Its number of lines equals the number of files in the tree.
- **AC8.** The integrity method is stated: points (a) to (e) of DR-0004 with
  the exact commands.
- **AC9.** The licence check of workflow section 9 is recorded as done by
  hand: "nothing from outside the repository is merged before its licence has
  been read at the source, found suitable and recorded in the origin record".
  The record says whether the licence permits keeping and publishing an
  unchanged copy with its notices. If that is in doubt: stop and ask.
- **AC10.** The final text of DR-0004 carries the 40-character commit and no
  open field.
- **AC11.** The design is updated: the origin row is complete, and A21 to A25
  have their verdict and source.
- **AC12.** The audit record and DR-0004 are shown to the owner before any
  import, and his go is recorded.

## Behaviour tests

Not applicable (class `docs-only`).

## Test changes

None. No test exists.

## Verification commands and tier

By hand, in a temporary read-only copy of the fork that is deleted at the end
of the session:

```
git rev-parse <commit>                      git rev-parse <commit>^{tree}
git rev-list --count <commit>               git ls-tree -r <commit>
git log --format='%an <%ae> | %cn <%ce>' <commit> | sort -u       (shown to the owner only)
git cat-file blob <commit>:<path>           (SHA-256 of these bytes, for every file)
```

The review pass of S-03 repeats AC1 and AC7 from the public source. The
Windows checks do not examine these files.

## Attempt log

None.

## Rejected approaches

- A simple list instead of an audit: replaced by the owner's Stage 0 decision
  3.
- Importing first and auditing afterwards: the locked sequence puts the audit
  first.
- Copying the list of commit identities into the repository: it would repeat
  personal addresses without need.

## Evidence

```
Source commit (40 characters):
Tree:                              Commits reachable:
Licence as read (path, name, date):
Private-address check (owner's confirmation, date):
Shown to the owner (date); his go for the import (date):
Implemented (commit):
Checks passed (run link):
Accepted: written by the later change stage-0-archive
```
