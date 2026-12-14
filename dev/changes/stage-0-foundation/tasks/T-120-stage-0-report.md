# T-120: Stage 0 report

```
id: T-120   slice: none (no merge in Stage 0)   status: DRAFT   depends_on: [T-090, T-111, T-112]
arch_refs: [section 15 Stage 0 row]
allowed_paths: [this file, at its local path on the owner's PC:
                PCB_STUDIO\stage-0-foundation\tasks\T-120-stage-0-report.md]
class: docs-only
```

Locked step 12. Class reason: a record; no code, no test, and no file that a
program in the repository takes as input.

**Preconditions:** pull request 3 is merged and `repository-validation-main`
is green on that merge; T-090 is accepted; the owner gave his explicit start.

## Outcome

The Stage 0 report is written into this file and accepted by the owner. It
makes two separate statements: repository foundation complete, with evidence;
application bootstrap criterion deferred, not run, not passed.

## Out of scope

Any push. Any pull request. The archival of this change: it is the separate
later change `stage-0-archive` (design, "Step 12: recording and archival of the
Stage 0 report").

## Acceptance criteria

- **AC1.** The report is written into this file, starting from the file's
  version on `main`, and saved at its local path.
- **AC2.** Statement 1, repository foundation complete, with evidence for
  each outcome O1 to O10 of the proposal: the root commit; pull requests 1, 2
  and 3 with their merge commits; the runs on `main`; the settings and the
  proof of protection; the audit record; the reference-integrity check; the
  started licence inventory; the notices.
- **AC3.** Statement 2, kept apart from statement 1: the architecture's exit
  condition "Empty app builds and its tests run on GitHub's Windows machines."
  is deferred, not run and not passed (DR-0002).
- **AC4.** The deferral of DR-0003 is stated separately, with its evidence.
- **AC5.** No Stage 0 check is described as an application build or test
  result. Nothing is claimed that was not run.
- **AC6.** The report lists what stays open after Stage 0: PCBStudio's
  licence; the application stack; the description of `claude-skills` in
  workflow section 2; the items of workflow section 18 that wait for a
  deferred part; the open risks of the design.
- **AC7.** The owner reads the full report in the chat. His acceptance date
  is written into this file. The SHA-256 of the file is written into the
  notes.
- **AC8.** Nothing is pushed.

## Behaviour tests

Not applicable (class `docs-only`).

## Test changes

None. No test exists.

## Verification commands and tier

By hand: every evidence link of the report is opened and read before the
report is shown. VERIFIED means: the report is written and shown in full.
ACCEPTED means: the owner accepts it; the date is recorded.

## Attempt log

None.

## Rejected approaches

- Leaving the report in the chat only: rejected by the owner.
- A fourth pull request inside Stage 0 for the report: it would add a step to
  the locked sequence.
- Writing the report into pull request 3: it could not truthfully state that
  the foundation is complete before that pull request is merged.

## Report

(Written at step 12.)

## Evidence

```
Written (date):
Shown to the owner in full (date):
Accepted by the owner (date):
SHA-256 of this file after acceptance:
```
