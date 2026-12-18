# T-090: proof of protection

```
id: T-090   slice: none (no merge)   status: ACCEPTED   depends_on: [T-072]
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

C1, 1, 6b0217e2b9874c5153821171812dfae08b74e86e, 50016524700, dev/changes/stage-0-foundation/diagnosis/T-090-C1-A1.md, 50026730248, green (chain C1 closed; the one authorized attempt was used)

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
OA-08 (owner's statement, date; check shown with GitHub Actions as its source): the owner set the second protection step of main in the browser on 2026-12-17 (saved between about 07:48 and 08:01 UTC) and confirmed it on 2026-12-17: "I confirm OA-08 is complete. The required `repository-validation` check from GitHub Actions is configured on main, and the branch must be up to date before merging. This was verified on 17 December 2026."; the check repository-validation is shown with the source GitHub Actions (app 15368), the branch must be up to date, "Require linear history" stays off; read through the App on 2026-12-17 at about 08:14 UTC, 38 of 38 comparisons equal; B1 to B3 are recorded in SESSION_NOTES.md as procedural deviations
GitHub's protection state of main (date): read through the App on 2026-12-17 at 08:47:59 to 08:48:03 UTC, before anything was pushed, 45 of 45 comparisons equal: main at 0653b5f3f4ba462da3857b5a1f9388e37a2038fc; the required check repository-validation from GitHub Actions (app 15368), strict (branch up to date); a pull request required, 0 approvals; rules applied to administrators; no bypass; linear history, forced pushes and deletions off; no ruleset
Proof pull request (number, address): GitHub #3, https://github.com/emmomin2007-ops/PCB-STUDIO/pull/3, opened by the owner on 2026-12-17 at 09:04:25 UTC; title and description as approved (62 and 267 bytes); head the proof commit, base main at 0653b5f3f4ba462da3857b5a1f9388e37a2038fc; 1 commit, 1 file
Proof commit: e4047f8dc9c0c8d1fc6539f1774e9da6b9af0eb8 (P; Kind: implement, a T-090 proof artifact, not PCBStudio feature implementation; it deletes tests/README.md and nothing else; pushed on 2026-12-17 at 08:56:21 to 08:56:25 UTC, no run started)        Run (link, result, failing rule, message): https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50016524700 (event pull_request, 09:04:29 UTC, event commit 5f014ce85cfdcd3c786d0ee17dff17b5a81cc496, GitHub's test merge commit refs/pull/3/merge; check run 154178948080, app 15368), failure, exactly as predicted: rule (c) FAILED with "the files under tests/ must be exactly tests/README.md; found 0 file(s)"; rules (a), (b) and (d) PASSED; "3 of 4 rules passed, 1 failed, 0 not evaluated"; exit code 1
Merge box as the owner saw it (date): AC4 (2026-12-17): the check shown as required and failed; merging blocked for the owner (admin), no bypass option; merge methods as found: all three offered (merge, squash and rebase allowed, differing from OA-05); corrected by the owner at 09:25–09:27 UTC (squash and rebase off, merge commits on); afterwards only 'Create a merge commit' offered.
Direct push (GitHub's answer): none. AC5 is NOT MET — not performed by owner's decision (2026-12-17). No commit E was created and no push at main was made. The authenticated protection reads establish the configured requirement only; no runtime rejection of a direct push was demonstrated
Failure details readable without a login (what could be read): the failing rule and its message, through the check run's annotations in the public API and on the public run and job pages; not the job log: the API answered 403 "Must have admin rights to Repository." and both pages say "Sign in to view logs" (read on 2026-12-17)
Repair commit: 6b0217e2b9874c5153821171812dfae08b74e86e (A1; Kind: repair, Chain: C1, Attempt: 1, Failed-Run: 50016524700, Diagnosis: dev/changes/stage-0-foundation/diagnosis/T-090-C1-A1.md; parent the proof commit; it restores tests/README.md with its bytes on main, blob ca57c91b260346bee374468a302be781ab2f0da1, and adds the diagnosis file, nothing else; pushed on 2026-12-17 at 10:00:57 to 10:01:15 UTC, no force)        Run (link, result): https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50026730248 (event pull_request, 10:01:20 UTC, event commit 7806418894ec41f2c73793f7eee7cf797178c63e; job 154213753638), success: 4 of 4 rules passed, 0 failed, 0 not evaluated; the check run on A1 from app 15368 with 0 annotations
Chain C1 closed (date): 2026-12-17, green, by run 50026730248 on the repair commit A1; A1 changes no file of the governance set, so the run counts as evidence; one repair attempt was used, the only one authorized
Proof pull request closed unmerged (date); branch kept: closed by the owner on 2026-12-17 at 10:13:16 UTC (GitHub's event "closed", id 39701079452), unmerged, without a comment or a label; the branch proof/stage-0-foundation-T-090 is kept at 6b0217e2b9874c5153821171812dfae08b74e86e; main unchanged; no further run
Accepted (owner, date): 2026-12-17, by the owner in the step 9 chat, under Reading A and his AC5 exception of 2026-12-17; AC5 remains NOT MET — not performed by owner's decision (2026-12-17); recorded on 2026-12-18 in the plan's pull request 3 (expected GitHub #4) as the formal recording of an acceptance already given, not a new decision
```

### Record of AC1 to AC11

```
AC1: MET. Step 1 was recorded before anything was pushed: the protection read through the App at 08:47:59 to 08:48:03 UTC on 2026-12-17 (45 of 45 equal) and the owner's confirmation of OA-08.
AC2: MET. When the proof pull request was opened, the proof branch held exactly one commit on top of the head of main, e4047f8dc9c0c8d1fc6539f1774e9da6b9af0eb8, and that commit only deletes tests/README.md (1 commit ahead, 0 behind, one file removed).
AC3: MET. The first run of the proof pull request, 50016524700, is red in the predicted rule (c) for the predicted reason; no other rule failed.
AC4: MET, in the wording the owner accepted (the line "Merge box as the owner saw it" above), including the three-method discrepancy and his correction.
AC5: NOT MET — not performed by owner's decision (2026-12-17). No direct push to main was attempted; the authenticated protection reads establish the configured requirement only, not a runtime rejection.
AC6: MET. What could be read of the red run without a login is recorded above.
AC7: MET. The diagnosis file dev/changes/stage-0-foundation/diagnosis/T-090-C1-A1.md (5180 bytes, SHA-256 9db51fc73fedee35ca65669dfa50f8fbe0f67d6a07f6d94eeeedfe1c9f55da1d) was shown in full and approved by the owner before the repair commit, which carries it (step 8); it names the run that opened the chain, the verified cause (the proof commit) and how it was verified (the failing rule; the file list of the proof commit).
AC8: MET. Repair attempt A1 is one commit; it restores tests/README.md to its content on main and carries Chain: C1, Attempt: 1, Failed-Run: and Diagnosis:.
AC9: MET. The run on the repair commit, 50026730248, is green, and chain C1 is closed.
AC10: MET. The proof pull request was closed unmerged on 2026-12-17 at 10:13:16 UTC, and its branch still exists.
AC11: Recorded in this file. The item "GitHub's answer to the direct push" is recorded as not performed (AC5).
Outcome: two of the three intended protection outcomes are demonstrated on the repository: a pull request with a failing required check cannot merge, and only "Create a merge commit" is offered (after the owner's correction). The rejection of a direct push remains unverified.
Status: VERIFIED under Reading A: the criterion results and evidence are recorded, and chain C1 is closed green. It does not mean that every acceptance criterion was met. O6 is not waived: T-120 must report the direct-push rejection as not demonstrated, separately from the verified protection configuration.
```

### Owner decisions for this record (word for word; also in SESSION_NOTES.md)

The AC5 exception (2026-12-17):

```text
**OWNER DECISION — T-090 AC5 EXCEPTION (2026-12-17)**

1. I confirm that commit E must not be created and no direct push to `main` is authorized. The existing no-direct-push-to-main rule remains unchanged.

2. AC5 remains **NOT MET — not performed by owner's decision**. The authenticated protection configuration reads are supporting evidence of the configured requirement only. They must not be represented as proof of an actual runtime push rejection.

3. I authorize an explicit owner exception for T-090: after all remaining applicable criteria and evidence are completed, I may accept T-090 despite AC5 not being demonstrated. This is an exception to the acceptance outcome, not a change to the original acceptance criteria.

4. Do not describe the original T-090 outcome as fully demonstrated. Record that two of the three intended protection outcomes were demonstrated, while direct-push rejection remains unverified.

5. For downstream dependencies T-100, S-03 and T-120, this owner-approved exception may satisfy the requirement that T-090 be accepted. It does not automatically satisfy or waive O6. T-120 must explicitly report that direct-push rejection was not demonstrated and distinguish it from the verified configuration evidence.

6. Preserve the original AC5 wording, all locked criteria, task order and workflow. Do not invent a new status or mark the original criteria fully VERIFIED if the workflow's strict definition does not permit it. If the existing status model cannot represent this owner-approved exception, stop and report the exact conflict rather than silently changing the workflow.

7. Record this owner decision in the existing SESSION_NOTES.md and T-090 record in PR #3. Do not create a new decision record or modify unrelated files.

After recording the decision, report the exact resulting T-090 status and downstream dependency treatment. Do not begin the remaining execution steps until I authorize them separately.
```

The status interpretation (Reading A) and the meaning of "PR #3" (2026-12-17):

```text
**OWNER CLARIFICATION AND EXECUTION AUTHORIZATION — T-090**

**1. Status interpretation: Reading A approved.**

Use the existing written definition of VERIFIED: AC1 through AC11 are recorded, and the required C1 chain is closed green.

AC5 must remain explicitly recorded as:

**NOT MET — not performed by owner's decision (2026-12-17).**

VERIFIED must not be described as meaning that every acceptance criterion passed. It means the criterion results and evidence have been recorded according to the task's written definition.

T-090 may proceed to VERIFIED under this interpretation once all applicable remaining work and records are complete. Do not mark it ACCEPTED automatically. Report the completed evidence and wait for my separate final acceptance.

The owner-approved exception remains applicable to T-100, S-03 and T-120 only after T-090 is formally ACCEPTED. O6's direct-push-rejection requirement remains unproven and must be reported as such.

**2. Clarification of "PR #3".**

I meant the existing plan's internal **Pull Request 3 for S-03**, not the current GitHub proof PR #3.

Preserve the internal task and PR references. The S-03 import will likely use GitHub PR #4.

Do not add the T-090 task record to the current GitHub proof PR #3. Preserve that PR's existing proof-only scope. The owner decision is already recorded in SESSION_NOTES.md; its T-090 task record belongs with the planned S-03 import PR.
```

The owner's final acceptance of 2026-12-17 is recorded with the status ACCEPTED.

The final acceptance (2026-12-17):

```text
**FINAL OWNER DECISION — T-090 ACCEPTANCE**

I approve **T-090 for final acceptance under the previously approved Reading A interpretation and owner exception dated 2026-12-17.**

The following conditions must remain explicit in the formal record:

1. AC5 remains **NOT MET — not performed by owner's decision (2026-12-17)**. No actual runtime rejection of a direct push to `main` was demonstrated.
2. The authenticated protection reads establish the configured protection requirement only.
3. T-090's VERIFIED meaning follows Reading A: the acceptance-criterion results and evidence are recorded, and chain C1 is closed green. It does not mean every acceptance criterion was met.
4. T-090 may be recorded VERIFIED after AC11 and the required formal record are completed. Then record it ACCEPTED with this owner acceptance date: 2026-12-17.
5. My previously approved exception allows the accepted T-090 dependency to satisfy the acceptance preconditions of T-100, S-03 and T-120.
6. O6 is not waived. T-120 must explicitly report direct-push rejection as not demonstrated, separately from the verified protection configuration.

Preserve all original acceptance criteria, workflow definitions, task order and the no-direct-push-to-main rule.

This is my final acceptance decision. Do not modify unrelated files or repository state.
```

The acceptance date, item 1 of the owner's message that authorized the step 9 notes update (2026-12-17):

```text
**1. Acceptance-date interpretation confirmed.**

Your Reading A interpretation is correct.

T-090 was accepted by me in this chat on **2026-12-17**, according to its written definition: the owner accepts the proof in chat, and the date is recorded in the task record.

The later entry of the VERIFIED and ACCEPTED status lines in the plan's internal Pull Request 3 (S-03 import, expected GitHub PR #4) is the formal recording of an acceptance already given. It is not a prerequisite that must happen before acceptance.

Therefore, T-100's precondition requiring T-090 to be accepted is satisfied as of 2026-12-17. This does not authorize T-100 execution yet.
```
