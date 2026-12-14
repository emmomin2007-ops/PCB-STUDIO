# T-090: proof of protection

```
id: T-090   slice: none (no merge)   status: DRAFT   depends_on: [T-072]
arch_refs: [section 1 row 2]
allowed_paths: [on the proof branch: tests/README.md, dev/changes/stage-0-foundation/diagnosis/T-090-C1-A1.md;
                through pull request 3: dev/changes/stage-0-foundation/tasks/T-090-proof-of-protection.md,
                dev/changes/stage-0-foundation/diagnosis/T-090-C1-A1.md]
class: behaviour-change
```

Locked step 9. **Class:** Fallback classification for an unclear class (workflow sections 8 and 9.2: "A missing or unclear class counts as `behaviour-change`."). It is not a claim that product behaviour changes. No class of section 9.2 fits this task.
Reason for "unclear": the task is not records only. Its proof commit removes a
file that the check takes as input.

**Preconditions:** S-02 is accepted and `repository-validation-main` is green
on its merge; OA-08 is done; the owner gave his explicit start for this task.

## Outcome

It is shown on the repository itself that a direct push to `main` is refused,
that a pull request with a failing check cannot merge, and that only "Create a
merge commit" is offered.

## Prediction, recorded before anything is pushed

The first `repository-validation` run of the proof pull request is red. The
rule that fails is the placeholder rule for `tests/`: the files under `tests/`
are not exactly `tests/README.md`. No other rule fails.

## The failure chain

The parent of the proof commit is the head of `main`, which has a green
result. The proof commit is red. Workflow section 10.3, item 1: "A failure
chain opens when a task's branch goes from green to red. The run that turned
it red is the chain's original failed run." The chain of this task is called
C1. Item 4: "A chain closes only when the task's required checks are green
again, on a run that counts as evidence."

The owner authorized exactly one repair attempt, A1, on 2026-12-12. The
exception of workflow section 9.2 is not used.

## Steps, in this order

1. Confirm that GitHub shows `main` as protected and that the owner confirms
   OA-08.
2. Cut the branch `proof/stage-0-foundation-T-090` from the head of `main`.
   Make one commit that deletes `tests/README.md`. Push the branch. No run
   starts: the proof branch is not a slice branch, and `pr-checks.yml` runs on
   pushes to slice branches and on pull requests.
3. The owner opens the proof pull request with the title the chat provides.
4. The run is red as predicted. Chain C1 is open.
5. The owner looks at the merge box and reports what he sees.
6. One empty commit is pushed at `main`. GitHub must refuse it.
7. The diagnosis file `CH/diagnosis/T-090-C1-A1.md` is written (workflow 10.1:
   "A failed check requires a diagnosis file before any code change").
8. Repair attempt A1: one commit restores `tests/README.md` and carries the
   diagnosis file.
9. The run on that commit is green. Chain C1 closes.
10. The owner closes the proof pull request unmerged. The branch is kept.

## Acceptance criteria

- **AC1.** Step 1 is recorded before anything is pushed.
- **AC2.** When the proof pull request is opened, the proof branch holds
  exactly one commit on top of the head of `main`, and that commit only
  deletes `tests/README.md`.
- **AC3.** The first run of the proof pull request is red, in the predicted
  rule and for the predicted reason.
- **AC4.** While the run is red, the pull request cannot be merged. The owner
  reports: the check is shown as required and failed; merging is blocked for
  him as well; which merge methods are offered (expected: only "Create a merge
  commit").
- **AC5.** The direct push of one empty commit to `main` is refused. GitHub's
  answer is recorded. The empty commit never reaches GitHub.
- **AC6.** What could be read of the red run without a login is recorded
  (workflow section 18, to-confirm item 8).
- **AC7.** The diagnosis file exists before the repair commit and names the
  run that opened the chain, the verified cause (the proof commit) and how it
  was verified (the failing rule; the file list of the proof commit).
- **AC8.** Repair attempt A1 is one commit. It restores `tests/README.md` to
  its content on `main` and carries `Chain: C1`, `Attempt: 1`, `Failed-Run:`
  and `Diagnosis:`.
- **AC9.** The run on the repair commit is green, and chain C1 is closed.
- **AC10.** The proof pull request is closed unmerged, and its branch still
  exists.
- **AC11.** This file records: the pull request number and address; the SHA
  of the proof commit and of the repair commit; both runs with their results,
  the failing rule and its message; the required-check status as the page
  showed it; GitHub's answer to the direct push; GitHub's protection state of
  `main`; the owner's observations with their date; the attempt log.

## Stop rules

- The first run is green: the check does not see the deletion. Stop and
  report. No further commit on that branch.
- The first run is red for another reason: stop and report before any change.
- The run after A1 is red: stop and report. No second attempt without the
  owner's approval.
- GitHub accepts the direct push: stop and report. Nothing is forced back.

## Out of scope

Any merge. Any change to `main`. Any change of a setting. A second repair
attempt.

## Behaviour tests

None. Workflow section 9.2 applies to tasks of implementation slices. Stage 0 has no implementation slice (owner's decision of 2026-12-12). No RED and no GREEN is claimed.

## Test changes

None. No test exists. The check itself is not changed by this task.

## Verification commands and tier

The runs of `repository-validation` on the proof pull request are the
evidence. The proof branch does not change the governance set, so they count
as evidence. By hand, in the temporary copy:

```
git show --stat --format=fuller <proof commit>
git show --stat --format=fuller <repair commit>
git push origin <empty commit>:main                 (must be refused)
```

VERIFIED means: AC1 to AC11 are recorded. ACCEPTED means: the owner accepts
the proof in the chat; the date is recorded here. The record enters `main`
with pull request 3.

## Attempt log

(chain, attempt, repair commit, original failed run, diagnosis file, checking run, result)

To be filled: C1, 1, ...

## Rejected approaches

- Treating the first red run as no chain because no earlier run was started
  on the branch: corrected by the owner on 2026-12-12. Section 10.3 is applied
  to the actual states of the parent commit and the head commit.
- Treating the red run as the expected baseline failure of section 9.2: that
  exception belongs to the behavioural-evidence job only.
- Leaving the chain open on an abandoned branch: see section 10.3, item 4,
  quoted above.
- Deleting or adding a licence file as the deliberate break: a licence file
  must never appear, not even on a proof branch.

## Evidence

```
OA-08 (owner's statement, date; check shown with GitHub Actions as its source):
GitHub's protection state of main (date):
Proof pull request (number, address):
Proof commit:                         Run (link, result, failing rule, message):
Merge box as the owner saw it (date):
Direct push (GitHub's answer):
Failure details readable without a login (what could be read):
Repair commit:                        Run (link, result):
Chain C1 closed (date):
Proof pull request closed unmerged (date); branch kept:
Accepted (owner, date):
```
