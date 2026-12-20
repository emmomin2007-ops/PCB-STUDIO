# T-112: licence inventory and notices

```
id: T-112   slice: S-03   status: VERIFIED   depends_on: [T-100]
arch_refs: [section 13 R7, section 15 Stage 0 row, section 15 licence and distribution gate]
allowed_paths: [docs/licences/LICENCE-INVENTORY.md, THIRD_PARTY_NOTICES.md,
                records: dev/changes/stage-0-foundation/tasks/T-112-licence-inventory-and-notices.md, dev/changes/stage-0-foundation/slices/S-03-pcbsim-reference.md]
class: docs-only
```

Locked step 11: "the licence inventory started". Class reason: documentation;
no code, no test, and no file that a program in the repository takes as input.

**Order in step 11** (owner's decision of 2026-12-18, Option A): this task
comes before T-111 and depends on T-100 only; T-111 depends on T-100 and on
this task. While this task is carried out, `reference/pcbsim/` does not exist.
The prominent Open CASCADE notice of AC4 is committed and publicly available
on GitHub before T-111 introduces the binary (the condition of the owner's
AC12 go, recorded in T-100).

## Outcome

The licence inventory that the architecture requires before any distribution
is started. The notices file carries PCBSim's entry and one entry for each
component that PCBSim bundles, each with its own licence.

## Out of scope

A reviewed or complete inventory. Passing the licence and distribution gate.
Any distribution or commercial decision. PCBStudio's own licence. Legal
advice.

## Acceptance criteria

- **AC1.** `docs/licences/LICENCE-INVENTORY.md` exists and is marked "started,
  not reviewed". It has one row for each third-party item: PCBSim, as the
  audited source snapshot that T-111 imports; each bundled component that the
  audit found; the four sources of adapted wording (T-063). Columns: item,
  where it sits, source and commit, licence as read, date read, obligations
  noted, open points.
  The inventory describes the audited PCBSim source snapshot: the approved
  source commit `a297f9282ab2bb21078d57fa4ffb954c3ac32449` and the audit
  evidence, `docs/licences/PCBSIM-AUDIT.md` and
  `docs/licences/PCBSIM-SHA256.txt`. It does not claim that
  `reference/pcbsim/` is imported (owner's decision of 2026-12-18, Option A).
  Each licence and each component inside PCBSim is identified by its path
  relative to that snapshot. Where it is useful, the future destination is
  stated separately as `reference/pcbsim/<source-relative-path>`, with the
  statement that this destination does not exist until T-111 imports the
  snapshot. No future import path is described as an existing path (owner's
  decision of 2026-12-20).
  Among the bundled components (owner's decisions of 2026-12-18):
  occt-import-js 0.0.23 and Open CASCADE 7.6.1 are separate rows, with the
  location of the corresponding source; the QEMU patch has one row for its 13
  files under GPL-2.0-or-later and one for its 2 files that are MIT upstream,
  where the licence of the PCBSim author's changes stays unresolved; Graphify
  0.9.124 has one row for its 9 upstream files and one row each for
  `.graphify_version`, `.claude/settings.json` and `.graphifyignore`, each
  classified as the audit record classifies it. `.claude/settings.json` is
  modified Graphify installer output; the origin of its three wrappers is
  unestablished and its licence treatment is open.
- **AC2.** It says what it is for: the licence and distribution gate of
  architecture section 15. It says that this inventory does not pass the gate.
- **AC3.** It says that PCBStudio's own licence is not selected (DR-0001) and
  names no licence as PCBStudio's.
- **AC4.** `THIRD_PARTY_NOTICES.md` gains PCBSim's entry: repository, commit,
  licence, the notice that its licence requires, and the path of its licence
  file relative to the audited source snapshot, `LICENSE`. The future
  destination of that file, `reference/pcbsim/LICENSE`, is stated separately,
  with the statement that it does not exist until T-111 imports the snapshot.
  It also gains one entry per bundled component, naming its licence and the
  path of its supplementary licence documents under
  `docs/licences/third-party/`; the entry of the WebAssembly binary names its
  corresponding source and carries a prominent Open CASCADE attribution. An
  attribution kept as a precaution, not as a confirmed obligation, is marked
  as such. A path inside PCBSim is given in every entry as AC1 says: relative
  to the snapshot, and never as an existing path under `reference/pcbsim/`
  (owner's decision of 2026-12-20).
- **AC5.** Both files agree with the audit record: the same commit and the
  same wording for each licence.
- **AC6.** Both files say that they are not legal advice.
- **AC7.** Every supplementary file of T-100 (AC13) is named in the inventory
  with its path and SHA-256, under its own component. No entry merges two
  licences or says that PCBStudio inherits one.

## Behaviour tests

Not applicable (class `docs-only`).

## Test changes

None. No test exists.

## Verification commands and tier

By hand: each row is compared with `docs/licences/PCBSIM-AUDIT.md` and with
`THIRD_PARTY_NOTICES.md`, and each named supplementary file with its SHA-256;
the review pass repeats it. The Windows checks run
on the pull request and do not examine these files.

The run that makes this task VERIFIED must count as evidence (workflow section
10.2, rule 5): `repository-validation` green on a commit of this branch that
holds this task's work and whose governance set is identical to the one on
`main`. This task changes no path of the governance set. Such a run is
therefore possible until the reference-integrity step of T-111 reaches the
branch, as long as the governance set of `main` is unchanged; if it changes,
the branch takes `main` in first (section 12, rule 7).

## Attempt log

None.

## Rejected approaches

- Calling the inventory complete: the architecture asks for a reviewed
  inventory before distribution; Stage 0 only starts it.

## Evidence

```
Implemented (commit): 5684b96f5bfe03c756424ab5df1bfddc525f0b3e, made on 2026-12-20: docs/licences/LICENCE-INVENTORY.md (new; 24,407 bytes, SHA-256 81ebcd97b2f8ebea66ee58985dc016ff3ac9db8507b92aac3db8dc430f267263) and THIRD_PARTY_NOTICES.md (28,269 bytes, SHA-256 bd7723372fc9b4d1ef4ab3342e56a78bb3bc0237d5fe30402c7cbe50bdd55726; sections 1 to 5 keep their bytes, one paragraph is added to the opening and section 6 is new); the task's other commit is fbbcf3846dd3acfa42c3e4be4d16d24d54cd3caa (Kind: status, IN_PROGRESS); the plan change 2962583cd98fd330f877501a728bfc1ed5fb6351 (Task: none) reworded AC1 and AC4 before the work
Checks passed (run link): https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50594351872 (event push of 2026-12-20, created 07:03:41 UTC; event commit, GITHUB_SHA, 5684b96f5bfe03c756424ab5df1bfddc525f0b3e; job repository-validation 156114944701 on windows-latest; check run of GitHub Actions, app 15368, 0 annotations), success: 4 of 4 rules passed, 0 failed, 0 not evaluated; the four rule lines and the result line were each found once in the job log (lines 189 to 193 of 194), read through the App PCBStudio Fable, read-only, on 2026-12-20. This run counts as evidence (workflow section 10.2, rule 5): the governance set of 5684b96f5bfe03c756424ab5df1bfddc525f0b3e, 9 entries, is identical to the one on main at 6056cd256cb4f444c36225bb834605bad7eb3611. The run on the plan change, https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50592500349 on 2962583cd98fd330f877501a728bfc1ed5fb6351, is green too (4 of 4) and counts for the same reason
Open CASCADE notice public (the condition of the owner's AC12 go, T-100): THIRD_PARTY_NOTICES.md, section 6.2, read anonymously from GitHub on 2026-12-20 at 07:04 UTC, at 5684b96f5bfe03c756424ab5df1bfddc525f0b3e and at the branch name: 28,269 bytes, SHA-256 bd7723372fc9b4d1ef4ab3342e56a78bb3bc0237d5fe30402c7cbe50bdd55726, equal to the committed bytes, with the notice in it; docs/licences/PCBSIM-CORRESPONDING-SOURCE.md, which carries the notice too, was read the same way. At that time the branch held no reference/pcbsim/, and T-111 was DRAFT
Accepted: written by the later change stage-0-archive
```

### Record of AC1 to AC7

```
AC1: MET. docs/licences/LICENCE-INVENTORY.md exists and is marked "started, not reviewed". It has 18 rows with the seven columns: L1, PCBSim as the audited source snapshot that T-111 imports; L2 to L14, the bundled components that the audit found; L15 to L18, the four sources of adapted wording (T-063). occt-import-js 0.0.23 (L2) and Open CASCADE 7.6.1 (L3) are separate rows, each with the location of its corresponding source. The QEMU patch has L5 for its 13 files under GPL-2.0-or-later and L6 for its 2 files that are MIT upstream, where the licence of the PCBSim author's changes stays unresolved. Graphify 0.9.124 has L7 for its 9 upstream files and L8, L9 and L10 for .graphify_version, .claude/settings.json and .graphifyignore, each classified in the audit record's words. Section 3 says that the rows describe the snapshot by its source commit and the audit evidence and claim no import; paths inside PCBSim are relative to the snapshot, and reference/pcbsim/ is named only as a future destination that does not exist until T-111 imports the snapshot.
AC2: MET. Section 1 of the inventory names the licence and distribution gate of architecture section 15 and says that the inventory does not pass it.
AC3: MET. Section 2 of the inventory says that PCBStudio's own licence is not selected (DR-0001). Neither file names a licence as PCBStudio's.
AC4: MET. THIRD_PARTY_NOTICES.md, section 6.1, is PCBSim's entry: repository, commit, licence, the notice as PCBSim's own files give it, and the licence file LICENSE relative to the snapshot; reference/pcbsim/LICENSE is stated separately as a future destination that does not exist until T-111 imports the snapshot. Sections 6.2 to 6.12 are one entry per bundled component; each names its licence and its supplementary licence documents under docs/licences/third-party/, or says that it has none. Section 6.2, the entry of the WebAssembly binary, names its corresponding source and carries the prominent Open CASCADE notice. The Chevrotain NOTICE is marked as kept as a precaution, not as a confirmed obligation. No path inside PCBSim is given as an existing path under reference/pcbsim/.
AC5: MET. Compared on 2026-12-20 with docs/licences/PCBSIM-AUDIT.md: the source commit and tree, the upstream commit of occt-import-js, Open CASCADE, Chevrotain, QEMU, Graphify, jQuery and OrcaSlicer, and the wording of each of the 12 licence statements (PCBSim; occt-import-js; Open CASCADE; Chevrotain; the 13 and the 2 files of the QEMU patch; Graphify; .claude/settings.json; jQuery; three.js; the OrcaSlicer-derived files; the example board) are the same in both files as in the audit record. The rows and entries take these cells from the audit record unchanged.
AC6: MET. Both files say that they are not legal advice: the inventory in its opening paragraph, the notices file in its opening paragraph and in section 6.
AC7: MET. Section 5 of the inventory names all 12 supplementary files of T-100 (AC13) with path, bytes and SHA-256, each under its own component. Each value was computed again from the Git objects of 5684b96f5bfe03c756424ab5df1bfddc525f0b3e and equals the audit record, section 10. No entry merges two licences or says that PCBStudio inherits one.
Status: VERIFIED. AC1 to AC7 are met and recorded. repository-validation is green on 5684b96f5bfe03c756424ab5df1bfddc525f0b3e (run 50594351872), a run that counts as evidence (workflow section 10.2, rule 5). The inventory is started, not reviewed, and does not pass the licence and distribution gate. One open point was found by this task and is listed in the inventory, section 6, point 9: no line of the snapshot names a copyright holder for PCBSim's own files. The prominent Open CASCADE notice is public on GitHub before T-111 introduces the binary.
```

### Owner decision for this task (word for word)

The question put to the owner on 2026-12-19: whether the wording that claims
no import, which he decided for AC1 on 2026-12-18, also applies to AC4 and to
the paths of bundled components. His decision of 2026-12-20:

```text
**D2: Yes.**

Apply the not-yet-imported wording to T-112 AC4 and to every bundled-component path in the inventory.

Identify each licence and component using its path relative to the audited PCBSim source snapshot at commit `a297f928…`. Where useful, state its future destination separately as `reference/pcbsim/<source-relative-path>`, making clear that this destination does not exist until T-111 imports the snapshot. Do not describe a future import path as an existing path during T-112.
```
