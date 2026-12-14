# T-063: third-party notices

```
id: T-063   slice: S-01   status: IN_PROGRESS   depends_on: [T-061]
arch_refs: [section 15 licence and distribution gate]
allowed_paths: [THIRD_PARTY_NOTICES.md,
                records: dev/changes/stage-0-foundation/tasks/T-063-third-party-notices.md, dev/changes/stage-0-foundation/slices/S-01-documents.md]
class: docs-only
```

Locked step 6, by the owner's decision 9. Class reason: documentation; no code,
no test, and no file that a program in the repository takes as input.

Basis: workflow section 2: "adapted MIT text carries its copyright notice in
`THIRD_PARTY_NOTICES.md`." The evidence is in the design, "Third-party text in
the documents of pull request 1".

## Outcome

`THIRD_PARTY_NOTICES.md` exists at the root. It carries the notices for the
third-party wording found in `dev/WORKFLOW.md`, with the attribution evidence.

## Out of scope

PCBSim's entry (T-112). Any statement about PCBStudio's own licence. Any edit
of the workflow.

## Acceptance criteria

- **AC1.** One entry for each of the four sources A, B, C and D of the design:
  repository address, commit, licence, the copyright line exactly as in the
  source's `LICENSE` file, and the licence's permission notice.
- **AC2.** The attribution evidence table of the design, rows A1 to D9, is
  included: source file, source text, the text in the workflow with its
  section, and the kind (verbatim, adapted, translated).
- **AC3.** When the task runs, each `LICENSE` file is read again at the source
  at the recorded commit. The notice text in our file is compared with it byte
  for byte; the SHA-256 of each source licence file is recorded here.
- **AC4.** The file states the method and its limit: runs of five or more
  identical words; 727 source files; paraphrase is not found by it. It states
  that nothing was found from the two repositories without a licence.
- **AC5.** The file records the unresolved governance issue: workflow section
  2 describes source D as "**Concept only**, written independently (MIT)", and
  rows D1 to D9 show wording that was taken or adapted. The workflow is not
  edited. The decision is the owner's.
- **AC6.** The file says that it is not legal advice.

## Behaviour tests

Not applicable (class `docs-only`).

## Test changes

None. No test exists.

## Verification commands and tier

Tier: none exists before pull request 2. By hand (DR-0003): the licence files
are fetched read-only from the four public repositories at the recorded
commits and compared; the rows of the evidence table are checked against the
source files and against `dev/WORKFLOW.md`. The review pass repeats this from
the public sources.

## Attempt log

None.

## Rejected approaches

- No notices file because the amounts are small: the workflow's own rule asks
  for the notice.
- Correcting the description of source D in workflow section 2: the workflow
  is frozen; a correction is a later governance change, if the owner wants it.

## Evidence

```
SHA-256 of each source LICENSE file as read (A, B, C, D):
Implemented (commit):
Checks passed: none exists; hand verification:
Accepted (merge commit of pull request 1):
```
