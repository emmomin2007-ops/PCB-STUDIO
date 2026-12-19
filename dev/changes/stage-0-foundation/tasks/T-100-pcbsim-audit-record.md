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

The run must count as evidence (workflow section 10.2, rule 5). Because
DR-0004 is in the governance set, it counts only on a commit of this branch
that has taken `main` in after DR-0004 reached `main` alone (slice S-03,
owner's decision of 2026-12-19).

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
Source commit (40 characters): a297f9282ab2bb21078d57fa4ffb954c3ac32449, in https://github.com/emmomin2007-ops/pcb-tester, branch windows-port; read anonymously on 2026-12-18 (docs/licences/PCBSIM-AUDIT.md, section 1)
Tree: 9bb700b53f94c33268f50d468aaa13fbb38029b1        Commits reachable: 196
Licence as read (path, name, date): LICENSE, the text of the GNU Affero General Public License, version 3, and pyproject.toml, license = "AGPL-3.0-or-later"; AGPL-3.0-or-later; read on 2026-12-18 (section 2)
Private-address check (owner's confirmation, date): every distinct author and committer identity of the 196 commits, and the email addresses found in commit messages and files, were shown to the owner in the chat only on 2026-12-18 and are written into no file; he compared them privately with his private address, which was neither asked for nor recorded; his confirmation of 2026-12-18: No match. A24 holds
Licence check by hand (AC9): result per component; the owner's final ruling (date): the reading per component is in docs/licences/PCBSIM-AUDIT.md, section 8; the owner's final ruling of 2026-12-18 stands word for word below and in that section: a limited approval of keeping and publishing the exact, unchanged PCBSim snapshot at a297f9282ab2bb21078d57fa4ffb954c3ac32449 as a separate, read-only archival and reference component, with its licence files, notices and the supplementary corresponding-source material; its five limitations stay unresolved and are not waived; it authorizes no reuse of PCBSim code in PCBStudio, is not legal advice and selects no licence for PCBStudio
Supplementary licence documents and corresponding source (AC13; SHA-256 in the audit record), commits: 7b4b06dad17a2167cff18763c5c162b1b98171cd (8 licence and NOTICE files and the 2 archives), 6a88c3135b70ddc467dc213cbaebbb8b8cd49787 (the corresponding-source record and the QEMU MIT notice) and c2d4aeb4a97047cadf3113923cafe46873f4c285 (the Open CASCADE notice in the corresponding-source record, added by the owner's decision of 2026-12-18 before the branch was first pushed); 12 files, each with its bytes, SHA-256 and commit in docs/licences/PCBSIM-AUDIT.md, section 10; the archives entered one commit before their record, a deviation that the owner accepted on 2026-12-18 and that is recorded there
Shown to the owner (date); his go for the import (date): the audit record and DR-0004 as committed in 46d8ea08bb89d0058c2b009b3fb686c787f49dfe, reviewed by the owner on 2026-12-18; his go (AC12) of 2026-12-18: GO, word for word below, with one condition: the prominent Open CASCADE attribution notice required by T-112 AC4 must be present no later than the introduction of the binary through T-111, and the binary must not become publicly available without that notice and its corresponding-source materials. How the owner accounted for the condition, by his decisions of 2026-12-18: in step 11, T-112, depending on T-100 only, comes before T-111, which depends on T-100 and T-112, a plan change that is the first activity of step 11; and because the occt-import-js archive holds the same binary, commit c2d4aeb4a97047cadf3113923cafe46873f4c285 added an Open CASCADE notice for it to the corresponding-source record before the branch was first pushed. The go does not start T-111: it needs the owner's separate, explicit authorization
Implemented (commit): c2d4aeb4a97047cadf3113923cafe46873f4c285, made on 2026-12-18, the last commit that brings files of this task; its other commits are 3149886d72e09afe420f3bf77bdb5d47d0bb5b0b (Kind: status, with the acceptance records of S-02), 7b4b06dad17a2167cff18763c5c162b1b98171cd, 6a88c3135b70ddc467dc213cbaebbb8b8cd49787 and 46d8ea08bb89d0058c2b009b3fb686c787f49dfe; the plan change c00dee9a469e72df42ee771e2c095c2e7212585d (Task: none) widened the task; the commit that writes this line records the owner's decisions and the evidence and changes no supplementary file
Checks passed (run link): https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50288659656 (event push of 2026-12-18, created 11:46:15 UTC; event commit, GITHUB_SHA, c2d4aeb4a97047cadf3113923cafe46873f4c285; job repository-validation 155112943927 on windows-latest; check run of GitHub Actions, app 15368, 0 annotations), success: 4 of 4 rules passed, 0 failed, 0 not evaluated, read by the owner on the job page on 2026-12-18 (page lines 158 to 162) and accepted by him that day; the push started exactly this one run. DUE, not MET: the run of repository-validation on the commit that writes this line, after its push. T-100 becomes VERIFIED only when that run is green; the status line VERIFIED is then written by a commit of Kind: status that changes status and evidence lines only. These runs are repository validation, not an application build or test (DR-0002)
Accepted: written by the later change stage-0-archive
```

### Record of AC1 to AC13

```
AC1: MET. The source is verified and recorded (docs/licences/PCBSIM-AUDIT.md, section 1): commit a297f9282ab2bb21078d57fa4ffb954c3ac32449, which begins with a297f92; tree 9bb700b53f94c33268f50d468aaa13fbb38029b1; 196 commits reachable. No value differed.
AC2: MET. LICENSE and pyproject.toml at the commit; AGPL-3.0-or-later; read on 2026-12-18 (section 2).
AC3: MET. The bundled components are listed with their paths and where each licence was read; open points are listed as open (section 4).
AC4: MET. PCBSim's licence file LICENSE and its notices are in the source tree, and their paths are recorded (section 3).
AC5: MET. The identities and addresses were shown to the owner in the chat only, on 2026-12-18, and copied into no file; his confirmation of 2026-12-18: No match (section 9).
AC6: MET. No submodule link, symbolic link or large-file pointer; 264 files, 13,628,620 bytes; the largest files; nothing that GitHub would refuse (section 5).
AC7: MET. docs/licences/PCBSIM-SHA256.txt has 264 lines for 264 files, computed from the Git objects and sorted by path; SHA-256 6b62669588c4e137739481cd09dc460eb74453c740e7d16c96ffd9979dbb78bd (section 6).
AC8: MET. Points (a) to (e) of DR-0004 are stated with the exact commands and the subtree-merge sequence; they run against the integration commit after the import (T-111) and have not been run (section 7).
AC9: MET by the owner's final ruling of 2026-12-18, recorded word for word below and in section 8. It is a limited approval of keeping and publishing the unchanged copy with its notices, as a separate, read-only archival and reference component. It does not declare every licensing or provenance question resolved; its five limitations stay unresolved and are not waived. Nothing is described as compliant.
AC10: MET. DR-0004 carries the 40-character commit and no open field (46d8ea08bb89d0058c2b009b3fb686c787f49dfe).
AC11: MET. The design has the complete origin row of PCBSim and the verdicts and sources of A21 to A25; A24 holds since the owner's AC5 confirmation of 2026-12-18, recorded by the commit that writes this record.
AC12: MET. The audit record and DR-0004 as committed in 46d8ea08bb89d0058c2b009b3fb686c787f49dfe were shown to the owner before any import; his GO of 2026-12-18 is recorded word for word below and in section 12, with its condition. It does not start T-111.
AC13: MET. The 10 verbatim files (8 licence and NOTICE files and 2 archives) match their authoritative source bytes; the 2 authored files match the bytes that the owner approved; the SHA-256 of all 12 is in section 10; nothing is inside reference/pcbsim/; each component has its own folder and its own licence.
Status: IN_PROGRESS. AC1 to AC13 are met and recorded, with the owner's AC5 confirmation, his final AC9 ruling and his AC12 approval of 2026-12-18. repository-validation is green on c2d4aeb4a97047cadf3113923cafe46873f4c285 (run 50288659656). It is not yet green on the commit that writes this record, which holds the task's complete work; T-100 is not VERIFIED until it is. T-111 starts only on the owner's separate, explicit authorization.
```

### Owner decisions for this record (word for word)

The private-address confirmation (AC5), 2026-12-18: No match. The owner
reported only whether a match existed.

The final licence ruling (AC9), 2026-12-18:

```text
**AC9 ruling (2026-12-18):**

I approve keeping and publishing the exact, unchanged PCBSim source snapshot at commit `a297f9282ab2bb21078d57fa4ffb954c3ac32449` as a separate, read-only archival/reference component within the PCB-STUDIO repository, with its original licence files, notices and supplementary corresponding-source materials.

This is a limited approval for that archival/reference purpose, subject to the five explicitly recorded limitations below. It does not declare every licensing or provenance question conclusively resolved.

**Separation of PCBStudio and PCBSim:**

PCBSim and PCBStudio are separate and independent projects.

PCBSim's AGPL-3.0-or-later licence applies to the PCBSim covered work and applicable derivative works. The respective third-party licences apply to their corresponding components and applicable derivative works.

Including the unchanged PCBSim snapshot as a separate and independent work in the same Git repository does not, by itself, cause PCBSim's AGPL licence to apply to PCBStudio's independently developed files, provided the works remain separate and are not combined to form a larger program.

PCBStudio does not inherit PCBSim's licence or the licences of its bundled components merely because their separate reference copies are present in the repository. PCBStudio's own licence remains undecided under DR-0001.

**The following limitations remain unresolved:**

1. Whether the corresponding source in `reference/corresponding-source/` satisfies LGPL-2.1 Sections 4 and 6 and the prominent-notice condition of the Open CASCADE Exception.
2. Whether Apache-2.0 Section 4(d) applies to the Chevrotain copy. Its NOTICE is retained as a precaution.
3. The licence applicable to the PCBSim author's modifications to the two MIT-licensed QEMU files.
4. The licence treatment of `.claude/settings.json`.
5. The upstream provenance of three.js, the OrcaSlicer-derived files and the example board was not independently compared. Their origins are recorded as PCBSim's own records state them.

These limitations are not waived. All applicable licence conditions and notices must be preserved. The corresponding-source materials and prominent Open CASCADE notice must accompany the reference material as required.

This ruling does not authorize incorporating, modifying, linking or reusing PCBSim code in PCBStudio. Any future reuse requires its own licence and provenance review under workflow section 8.1.

This ruling is not legal advice and does not select a licence for PCBStudio.
```

The decision on the audit record and DR-0004 (AC12), 2026-12-18:

```text
**AC12 decision (2026-12-18): GO.**

I have reviewed and approve the committed `docs/licences/PCBSIM-AUDIT.md` and `docs/architecture/decisions/DR-0004-pcbsim-reference-import.md` at N5 commit `46d8ea08bb89d0058c2b009b3fb686c787f49dfe`.

The records accurately reflect the approved PCBSim audit, supplementary licence evidence, my AC5 result and my limited AC9 ruling.

I give a **GO for the PCBSim reference import to proceed to its separately authorized execution stage**, subject to the existing approved plan and all acceptance conditions.

One condition must be preserved from my AC9 ruling:

The prominent Open CASCADE attribution notice required by T-112 AC4 must be present no later than the introduction of the corresponding PCBSim binary through T-111. The binary must not become publicly available without that notice and its corresponding-source materials.

Please account for this timing in the existing Step 11 execution sequence. If the approved dependencies prevent satisfying it, stop and present the specific conflict for my decision.

This AC12 decision:
- Approves the two reviewed records.
- Does not mean that unresolved licence questions are resolved.
- Does not authorize Push 1, Push 2 or any GitHub operation.
- Does not itself authorize execution of T-111. T-111 requires my separate explicit start authorization.

Preserve the existing Stage 0 sequence and workflow. Record this decision through the authorized N6 process, after presenting its exact bytes for review.
```
