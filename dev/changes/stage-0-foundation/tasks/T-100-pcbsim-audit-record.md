# T-100: PCBSim audit record, supplementary licence documents and corresponding source

```
id: T-100   slice: S-03   status: IN_PROGRESS   depends_on: [T-090]
arch_refs: [section 1 rows 4, 5 and 9, section 13 R7, section 15 licence and distribution gate]
allowed_paths: [docs/licences/PCBSIM-AUDIT.md, docs/licences/PCBSIM-SHA256.txt,
                docs/architecture/decisions/DR-0004-pcbsim-reference-import.md,
                docs/licences/PCBSIM-CORRESPONDING-SOURCE.md,
                docs/licences/third-party/open-cascade-7.6.1/OCCT_LGPL_EXCEPTION.txt,
                docs/licences/third-party/chevrotain-9.0.1/LICENSE.txt, docs/licences/third-party/chevrotain-9.0.1/NOTICE.txt,
                docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/COPYING,
                docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/accel-tcg-MIT-NOTICE.txt,
                docs/licences/third-party/graphify-0.9.124/LICENSE, docs/licences/third-party/graphify-0.9.124/NOTICE,
                docs/licences/third-party/graphify-0.9.124/LICENSE-MIT,
                docs/licences/third-party/jquery-3.6.0/LICENSE.txt,
                reference/corresponding-source/occt-import-js-0.0.23.tgz, reference/corresponding-source/OCCT-V7_6_1.tar.gz,
                dev/changes/stage-0-foundation/design.md,
                records: dev/changes/stage-0-foundation/tasks/T-100-pcbsim-audit-record.md, dev/changes/stage-0-foundation/slices/S-03-pcbsim-reference.md,
                acceptance records of S-02: dev/changes/stage-0-foundation/slices/S-02-repository-validation.md,
                dev/changes/stage-0-foundation/tasks/T-071-placeholder-notes.md, dev/changes/stage-0-foundation/tasks/T-072-repository-validation-check.md]
class: behaviour-change
```

Locked step 10. **Class:** Fallback classification for an unclear class (workflow sections 8 and 9.2: "A missing or unclear class counts as `behaviour-change`."). It is not a claim that PCBStudio product behaviour changes. No class of section 9.2 fits this task.
Reason for "unclear": besides records, a decision record and third-party
licence documents, the task brings third-party source archives into the
repository, so `docs-only` does not fit; nothing is run, built or tested, so
`characterization` does not fit. The class was `docs-only` until the owner
widened the scope on 2026-12-18. The Windows check compares against values
written in the workflow files and reads none of these files. `depends_on`
holds T-090 because the locked sequence puts step 9 before step 10.

As the first task of pull request 3, this task also writes the acceptance
record of slice S-02, in a commit of `Kind: status` (design, "Data and state").

This task settles assumptions A20 to A25 and A30 of the design. It is the
origin record that workflow section 8.1, step 1, asks for before any code is
taken.

Scope (owner's decisions of 2026-12-18): the task is no longer records only.
It also places the separately preserved third-party licence documents of the
components that PCBSim bundles in `docs/licences/third-party/`, one folder per
component, and the corresponding source of the bundled WebAssembly binary in
`reference/corresponding-source/`, with its record. Nothing is added inside
`reference/pcbsim/`, and nothing of PCBSim is run, built or tested. The record
of T-071 is not changed unless the owner accepts T-071 separately. This
paragraph is the reason for the widened allowed paths (workflow section 8:
"Widening a task's paths is a visible edit of the task file with a reason.").

**Preconditions:** T-090 is accepted; the owner gave his explicit start. The
task reads the public fork. It changes nothing there.

## Outcome

The audit record states PCBSim's licence and the licences of what it bundles,
its origin and the integrity method. The supplementary licence documents and
the corresponding source of the bundled WebAssembly binary are in the
repository, outside `reference/pcbsim/`, each component and its licence kept
separate. The owner sees the audit record, with the final text of DR-0004,
before any import.

## The approved source (owner, 2026-12-11; DR-0004)

- repository: `https://github.com/emmomin2007-ops/pcb-tester`
- branch: `windows-port`
- commit: `a297f92`
- tree: `9bb700b53f94c33268f50d468aaa13fbb38029b1`
- history: 196 commits

The audit verifies this source. It does not choose one.

## Out of scope

Any import. Any run, build or test of PCBSim. Any change to the fork or the
Windows port. Any statement about PCBStudio's own licence. Legal advice. Any
file inside `reference/pcbsim/`. Any claim that the WebAssembly binary can be
rebuilt from its source: no rebuild is done. A compliance verdict without the
owner's final AC9 ruling.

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
- **AC13.** Every verbatim third-party licence, NOTICE and source archive
  matches its authoritative source bytes. Every authored record or attribution
  matches its exact owner-approved content. The SHA-256 of every supplementary
  file is recorded. Nothing is added inside `reference/pcbsim/`. Each
  third-party component and its licence remain separate.

## Lifecycle (owner's decisions of 2026-12-18)

Four separate stages:

1. The audit is complete and its findings are recorded (AC1 to AC4, AC6 to
   AC8, AC10, AC11, AC13), including the licence check by hand, repeated with
   the supplementary documents and the corresponding source in place, with
   every doubt and limitation.
2. The owner gives his final AC9 ruling. It is recorded word for word with its
   date in the audit record, with any limitation that remains.
3. The owner reviews the committed audit record and DR-0004 and gives his
   approval and his go (AC12). The go permits the import to follow; it does
   not start it.
4. T-111 starts only on the owner's separate, explicit authorization.

T-100 becomes VERIFIED only when AC1 to AC13 are met and recorded, including
the owner's AC5 confirmation, his final AC9 ruling and his AC12 approval, and
`repository-validation` is green on the commit that holds this task's work. It
is never VERIFIED while AC9 is open. If an item stays in doubt and the owner
does not clear it, the work stops: nothing is described as compliant, T-100
does not become VERIFIED and T-111 does not start.

## Behaviour tests

None. Workflow section 9.2 applies to tasks of implementation slices. Stage 0 has no implementation slice (owner's decision of 2026-12-12). No RED and no GREEN is claimed.

## Test changes

None. No test exists.

## Verification commands and tier

By hand, in a temporary read-only bare copy of the fork, kept through step 11
by the owner's decision of 2026-12-18 and deleted only on his word:

```
git rev-parse <commit>                      git rev-parse <commit>^{tree}
git rev-list --count <commit>               git ls-tree -r <commit>
git log --format='%an <%ae> | %cn <%ce>' <commit> | sort -u       (shown to the owner only)
git cat-file blob <commit>:<path>           (SHA-256 of these bytes, for every file)
```

For AC13: the SHA-256 of every supplementary file, compared with its
authoritative source (npm's SHA-512 integrity value for the occt-import-js
package; the SHA-256 recorded when the Open CASCADE archive is fetched; the
recorded SHA-256 of each licence and NOTICE file) and, after the commit, with
the Git objects of that commit.

The review pass of S-03 repeats AC1, AC7 and AC13 from the public sources.
The Windows checks do not examine these files.

## Attempt log

None.

## Rejected approaches

- A simple list instead of an audit: replaced by the owner's Stage 0 decision
  3.
- Importing first and auditing afterwards: the locked sequence puts the audit
  first.
- Copying the list of commit identities into the repository: it would repeat
  personal addresses without need.
- A separate task T-110 for the supplementary documents and the corresponding
  source: rejected by the owner on 2026-12-18. Only one task may be in
  progress in a slice, and the final AC9 ruling would have come before the
  remediation it depends on.
- A link to the upstream source in place of the corresponding source itself:
  the owner's decisions of 2026-12-18 keep the source in the same repository
  as the binary; a link is recorded as well.

## Evidence

```
Source commit (40 characters):
Tree:                              Commits reachable:
Licence as read (path, name, date):
Private-address check (owner's confirmation, date):
Licence check by hand (AC9): result per component; the owner's final ruling (date):
Supplementary licence documents and corresponding source (AC13; SHA-256 in the audit record), commits:
Shown to the owner (date); his go for the import (date):
Implemented (commit):
Checks passed (run link):
Accepted: written by the later change stage-0-archive
```
