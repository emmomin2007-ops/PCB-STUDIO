# T-112: licence inventory and notices

```
id: T-112   slice: S-03   status: DRAFT   depends_on: [T-100, T-111]
arch_refs: [section 13 R7, section 15 Stage 0 row, section 15 licence and distribution gate]
allowed_paths: [docs/licences/LICENCE-INVENTORY.md, THIRD_PARTY_NOTICES.md,
                records: dev/changes/stage-0-foundation/tasks/T-112-licence-inventory-and-notices.md, dev/changes/stage-0-foundation/slices/S-03-pcbsim-reference.md]
class: docs-only
```

Locked step 11: "the licence inventory started". Class reason: documentation;
no code, no test, and no file that a program in the repository takes as input.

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
  not reviewed". It has one row for each third-party item in the repository:
  the PCBSim reference copy; each bundled component that the audit found; the
  four sources of adapted wording (T-063). Columns: item, where it sits, source
  and commit, licence as read, date read, obligations noted, open points.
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
  file inside `reference/pcbsim/`. It also gains one entry per bundled
  component, naming its licence and the path of its supplementary licence
  documents under `docs/licences/third-party/`; the entry of the WebAssembly
  binary names its corresponding source and carries a prominent Open
  CASCADE attribution. An attribution kept as a precaution, not as a
  confirmed obligation, is marked as such.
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
