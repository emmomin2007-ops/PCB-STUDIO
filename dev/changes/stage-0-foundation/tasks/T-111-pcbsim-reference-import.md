# T-111: PCBSim reference import

```
id: T-111   slice: S-03   status: IN_PROGRESS   depends_on: [T-100, T-112]
arch_refs: [section 1 rows 4, 5 and 9, section 15 Stage 0 row]
allowed_paths: [reference/pcbsim/** (only through the integration commit),
                .github/workflows/pr-checks.yml, .github/workflows/main-checks.yml,
                records: dev/changes/stage-0-foundation/tasks/T-111-pcbsim-reference-import.md, dev/changes/stage-0-foundation/slices/S-03-pcbsim-reference.md]
class: behaviour-change
```

Locked step 11. **Class:** Fallback classification for an unclear class (workflow sections 8 and 9.2: "A missing or unclear class counts as `behaviour-change`."). It is not a claim that product behaviour changes. No class of section 9.2 fits this task.
Reason for "unclear": the task brings in a code tree and changes two files
that a program reads, so `docs-only` does not fit. Its check pins the content
of the copy, not behaviour, and nothing of PCBSim is run, so `characterization`
does not fit either.

**Preconditions:** T-100 is done; the owner has seen the audit record and
DR-0004 and has given his go; none of the stop conditions of T-100 applies.
T-112 is VERIFIED (owner's decision of 2026-12-18, Option A: T-112 comes
before this task). Its prominent Open CASCADE notice (T-112, AC4) is committed
and publicly available on GitHub before the integration commit of this task
is made, so that the binary this task introduces does not become publicly
available before that notice (the condition of the owner's AC12 go, recorded
in T-100).

## Outcome

`reference/pcbsim/` holds PCBSim exactly as it is at the approved source
commit, with all 196 commits of its history unchanged. The Windows check fails
if the copy ever differs from the source tree.

## Out of scope

Any change to an imported commit: no rewriting, no squashing, no filtering, no
added trailer. Any file added, removed or changed inside `reference/pcbsim/`.
Any run, build, test, cleaning or reuse of PCBSim. Any change to the fork or
the Windows port.

## Acceptance criteria

- **AC1.** One commit of ours joins the source history to the slice branch.
  Its parents are the head of the slice branch and the source commit. It is
  made with Git's documented sequence (DR-0004):

  ```
  git merge -s ours --no-commit --allow-unrelated-histories <source commit>
  git read-tree --prefix=reference/pcbsim/ -u <source commit>
  git commit
  ```

  It carries our trailers and
  `Origin: https://github.com/emmomin2007-ops/pcb-tester@<source commit>:/`.
- **AC2.** The tree of `reference/pcbsim/` in that commit is
  `9bb700b53f94c33268f50d468aaa13fbb38029b1`.
- **AC3.** The second parent of that commit is the source commit, with the
  40-character hash that the audit recorded. A commit's hash covers its whole
  history, so all 196 commits are then unchanged. 196 commits are reachable
  from the source commit.
- **AC4.** The SHA-256 list computed from `reference/pcbsim/` in the branch
  equals `docs/licences/PCBSIM-SHA256.txt` line for line.
- **AC5.** No later commit of the slice changes anything inside
  `reference/pcbsim/`.
- **AC6.** Both workflow files get the same reference-integrity step. It fails
  unless the tree of `reference/pcbsim/` in the checked commit equals the
  source tree hash written in the file, and the source commit written in the
  file is an ancestor of the checked commit. The two `run:` blocks stay
  identical.
- **AC7.** `repository-validation` is green on the final commit of pull
  request 3, with the reference-integrity step, in every run of that commit.
- **AC8.** Nothing of PCBSim is run, built or tested.
- **AC9.** Order of pushes: the reference-integrity step reaches the slice
  branch together with the integration commit or after it, never before it. A
  push to the slice branch starts a run at once.

## Lifecycle (owner's decisions of 2026-12-18 and 2026-12-20)

**Order.** T-112 comes before this task (the owner's decision of 2026-12-18,
Option A, word for word in the proposal). This task stays the final import
task, and AC7 is validated on the final commit of pull request 3. Pull request
3 is this plan's name for the pull request of S-03; on GitHub it is expected
as #5. GitHub #3 is the proof pull request of step 9, closed unmerged.

**Runs that count.** A check run counts as evidence only if the governance set
of the checked commit is identical to the one on `main` (workflow section
10.2, rule 5).

1. The integration commit changes no path of the governance set. It is pushed
   first; the reference-integrity step follows in a later push, which AC9
   permits. The run of `repository-validation` on the integration commit
   counts as evidence, as long as the governance set of `main` is unchanged.
   That run holds no reference-integrity step: the integrity of the copy is
   shown by the hand checks on that commit.
2. The reference-integrity step (AC6) changes both workflow files, and both
   are in the governance set. From the commit that adds the step, the
   governance set of this branch, and of the test merge commit that GitHub
   makes for pull request 3, is not identical to the one on `main`. Every run
   from then on is a run under unverified definitions: the runs of the later
   pushes, the push of the review record among them, the runs of the pull
   request and the run caused by applying the approval label. Each is recorded
   as such. It is evidence for the owner's review (workflow section 12, rule
   4, and section 20) and is never recorded as a run that counts under rule 5.
3. Unlike DR-0004, the step cannot reach `main` alone and ahead of the import.
   Without `reference/pcbsim/` it fails, so a pull request that held only the
   step could not pass its own required check. AC9 forbids the step before the
   integration commit, and locked step 11 puts the check into pull request 3.
4. The first run that counts for the changed definitions is the run of
   `repository-validation-main` on the merge commit of pull request 3. The
   later change `stage-0-archive` records it with the acceptance.

A red run halts forward progress while the failure is diagnosed. It is handled
under workflow sections 10.1 to 10.5 as written ("Verification commands and
tier" below) and is never repaired silently or bypassed.

**The owner's ruling of 2026-12-20**, for this task and S-03 only, stands word
for word below ("Owner decision for this task"). Under it:

- This task may be recorded VERIFIED in pull request 3 once its non-run
  acceptance evidence is hand-verified, and S-03 may then enter IN_REVIEW.
- The record names each criterion as MET or DUE. It gives the run evidence of
  AC6, AC7 and AC9 and its status precisely: which run, on which commit, for
  which event, whether it counts under rule 5 or ran under unverified
  definitions, and its result. No DUE item is recorded as MET merely because a
  commit was pushed or a run exists.
- Condition 4 of the ruling names separate gates. The review is considered
  complete only when the run that the opening of pull request 3 starts and
  every run that the push of the review record starts are read and verified
  green. Before the owner applies `owner-approved`, every run already started
  by the planned pushes of step 11 (slice file of S-03), by the opening of
  pull request 3 and by the review commit is read and verified green, and so
  is every other gate that precedes the label. Applying `owner-approved`
  starts one more run. That label-triggered run is read and verified green
  before he merges; it is not a condition for applying the label.
- Rule 5 and the workflow are unchanged. The ruling is no general exception
  and extends no earlier ruling.

## Behaviour tests

None. Workflow section 9.2 applies to tasks of implementation slices. Stage 0 has no implementation slice (owner's decision of 2026-12-12). No RED and no GREEN is claimed.

## Test changes

None. No test exists. The existing rules of the check are not changed; one
step is added.

## Verification commands and tier

Tier 1: the run of `repository-validation` on pull request 3. The pull request
changes the governance set, so the run is evidence for the owner; the verdict
is his label and merge (workflow section 12, rule 4, and section 20). By hand,
recorded here:

```
git rev-parse <integration commit>:reference/pcbsim
git rev-parse <integration commit>^1 <integration commit>^2
git merge-base --is-ancestor <source commit> <integration commit>
git rev-list --count <source commit>
git cat-file blob <integration commit>:reference/pcbsim/<path>     (SHA-256, for every file)
```

A red run is handled under workflow sections 10.1 to 10.5 as written;
the owner's rule 2 says: "At most three repair attempts for the same failure, then stop, mark BLOCKED, keep the evidence and ask the owner." A repair never changes an imported commit or a file
inside `reference/pcbsim/`.

## Attempt log

(chain, attempt, repair commit, original failed run, diagnosis file, checking run, result)

None.

## Rejected approaches

- Copying the files without their history: the owner's Stage 0 decision 3
  asks for the full Git history.
- Rewriting the history to add our trailers or to move the files under the
  subfolder: every commit hash would change, and the copy could no longer be
  compared with the fork (DR-0004).
- Classifying the task as `characterization`: its check pins content, not
  behaviour.

## Evidence

```
Owner's go for the import (date):
Integration commit:                parents:
Tree of reference/pcbsim:          Ancestor check:          Commit count:
SHA-256 list compared (result):
Implemented (commit):
Checks passed (run link):
Accepted: written by the later change stage-0-archive
```

### Owner decision for this task (word for word)

Two options were put to the owner on 2026-12-19, because no run of pull
request 3 counts under rule 5 once the reference-integrity step is on the
branch. Option 1: a narrow ruling for that step only; its runs are recorded as
runs under unverified definitions and as evidence for him, this task is
recorded VERIFIED and S-03 IN_REVIEW in pull request 3, and the run on the
merge commit is recorded later as the first run that counts. Option 2: this
task and S-03 stay IN_PROGRESS in pull request 3; this task is recorded
VERIFIED and ACCEPTED, and S-03 ACCEPTED, only after the run on the merge
commit. His ruling of 2026-12-20:

```text
**D1: Option 1.**

I approve the narrow, task-specific ruling for T-111 and S-03.

The basis is the existing T-072/S-02 treatment under the owner's U2 ruling and the governance-change route in workflow sections 12 and 20. This is an analogous ruling for T-111/S-03 only. It does not extend U2 automatically, amend the frozen workflow, or create a general exception to Rule 5.

Apply these conditions:

1. T-111 may be recorded `VERIFIED` and S-03 may enter `IN_REVIEW` in pull request 3 under this specific ruling, once the non-run acceptance evidence is hand-verified.
2. Runs produced after the governance check-step change, while that changed governance set is not identical to `main`, must be explicitly identified as **runs under unverified definitions**. They are evidence for my review, not Rule-5-counting runs.
3. Record the relevant AC6, AC7 and AC9 run evidence and its status precisely. Do not mark a `DUE` item `MET` merely because a commit was pushed or a run exists.
4. All outstanding required runs and slice-completion gates must be read and verified green before the review is considered complete, before I apply `owner-approved`, and before I merge.
5. The first Rule-5-counting run for the changed governance definitions remains the `repository-validation-main` run on the pull request 3 merge commit.
6. This ruling applies only to T-111 and S-03. Preserve Rule 5 and the frozen workflow unchanged.
```
