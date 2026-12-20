# T-112: licence inventory and notices

```
id: T-112   slice: S-03   status: IN_PROGRESS   depends_on: [T-100]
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
Implemented (commit):
Checks passed (run link):
Accepted: written by the later change stage-0-archive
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
