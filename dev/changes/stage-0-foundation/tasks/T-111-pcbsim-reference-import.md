# T-111: PCBSim reference import

```
id: T-111   slice: S-03   status: VERIFIED   depends_on: [T-100, T-112]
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
Owner's go for the import (date): his AC12 go of 2026-12-18 (T-100; docs/licences/PCBSIM-AUDIT.md, section 12), with its condition on the Open CASCADE notice; his separate, explicit start of this task on 2026-12-20, in his consolidated authorization for step 11, effective once T-112 was VERIFIED and its notice was publicly available. T-112 is VERIFIED in 5d643abdb6a5704fbf92c838cfb8a622dd433088 (its run that counts: 50594351872 on 5684b96f5bfe03c756424ab5df1bfddc525f0b3e). The notice was read anonymously from the public branch on 2026-12-20 at 07:04 and at 07:07 UTC, in THIRD_PARTY_NOTICES.md, section 6.2, equal to the committed bytes, while the branch held no reference/pcbsim/. The source commit was fetched once, on 2026-12-20, from the bare audit clone on the owner's PC (refs/heads/windows-port, without tags and without the network); FETCH_HEAD was a297f9282ab2bb21078d57fa4ffb954c3ac32449
Integration commit: 1178b64ca0e665dbf09c4bfd491201cda399323a, made on 2026-12-20 with git merge -s ours --no-commit --allow-unrelated-histories a297f9282ab2bb21078d57fa4ffb954c3ac32449, git read-tree --prefix=reference/pcbsim/ -u a297f9282ab2bb21078d57fa4ffb954c3ac32449 and git commit; it carries the four trailers and Origin: https://github.com/emmomin2007-ops/pcb-tester@a297f9282ab2bb21078d57fa4ffb954c3ac32449:/; against its first parent it adds the 264 files under reference/pcbsim/ and changes nothing else                parents: ef8070ae23e7399810286eab3a9d2ad286dd8076 (the head of the branch, which records this task as IN_PROGRESS) and a297f9282ab2bb21078d57fa4ffb954c3ac32449 (the source commit)
Tree of reference/pcbsim: 9bb700b53f94c33268f50d468aaa13fbb38029b1 (git rev-parse 1178b64ca0e665dbf09c4bfd491201cda399323a:reference/pcbsim), equal to the tree of the source commit          Ancestor check: git merge-base --is-ancestor a297f9282ab2bb21078d57fa4ffb954c3ac32449 1178b64ca0e665dbf09c4bfd491201cda399323a ended with 0          Commit count: 196 (git rev-list --count a297f9282ab2bb21078d57fa4ffb954c3ac32449; 1 root, 64 merges)
SHA-256 list compared (result): equal, line for line. The list computed from the Git objects of 1178b64ca0e665dbf09c4bfd491201cda399323a (git ls-tree -r, git cat-file blob; 264 files, 13,628,620 bytes; one line per file, sorted by path) has 25,686 bytes and the SHA-256 6b62669588c4e137739481cd09dc460eb74453c740e7d16c96ffd9979dbb78bd, the values of docs/licences/PCBSIM-SHA256.txt. The 264 files checked out in the working copy gave the same list. The file modes are kept: 3 executable files
Hand checks (a) to (d) of DR-0004: all passed on 2026-12-20 at 07:10 UTC on 1178b64ca0e665dbf09c4bfd491201cda399323a, before its push. Read again from GitHub's public interface, anonymously, at 07:11 UTC: the tree of reference/pcbsim at that commit is 9bb700b53f94c33268f50d468aaa13fbb38029b1; its parents are ef8070ae23e7399810286eab3a9d2ad286dd8076 and a297f9282ab2bb21078d57fa4ffb954c3ac32449; the comparison of the source commit with it gives behind_by 0 and the source commit as the merge base
Implemented (commit): 15b2727306c67d0a89c2652343d4a3f689214c86, made on 2026-12-20: the reference-integrity step, rule (e), in both workflow files (.github/workflows/pr-checks.yml, 13,701 bytes, SHA-256 eb61a5d4a329661a58215d6dea2df4b39e2f20c72fb2476030aa08c04fe2d174; .github/workflows/main-checks.yml, 13,517 bytes, SHA-256 de8c2acc038d31403743b058b1b47507b5688e0542eab204a77def7d3e535c36; the two run: blocks identical, 12,991 bytes, SHA-256 66b2e265f6a69a608e3f25219e80007a0be991a06f5b5e83e2ad16c476421310), the bytes that the owner approved by hash on 2026-12-20; the task's earlier commits are ef8070ae23e7399810286eab3a9d2ad286dd8076 (Kind: status, IN_PROGRESS) and 1178b64ca0e665dbf09c4bfd491201cda399323a (the integration commit); the plan change 2962583cd98fd330f877501a728bfc1ed5fb6351 (Task: none) put this task after T-112; the commit that writes this line changes status and evidence lines only
Checks passed (run link): by the owner's ruling of 2026-12-20 (D1), for this task and S-03 only, word for word below. (1) The run that counts: https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50595002322 (event push of 2026-12-20, created 07:11:03 UTC; event commit, GITHUB_SHA, 1178b64ca0e665dbf09c4bfd491201cda399323a, the integration commit; job repository-validation 156116974943 on windows-latest; check run of GitHub Actions, app 15368, 0 annotations), success: 4 of 4 rules passed, 0 failed, 0 not evaluated, each result line found once in the job log, read through the App PCBStudio Fable, read-only. It counts as evidence (workflow section 10.2, rule 5): the governance set of 1178b64ca0e665dbf09c4bfd491201cda399323a, 9 entries, is identical to the one on main at 6056cd256cb4f444c36225bb834605bad7eb3611. It holds no reference-integrity step; the integrity of the copy on that commit is shown by the hand checks. (2) A run under unverified definitions, evidence for the owner and not a run that counts: https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50595156758 (event push of 2026-12-20, created 07:12:46 UTC; event commit 15b2727306c67d0a89c2652343d4a3f689214c86, the step commit; job repository-validation 156117456720 on windows-latest; check run of GitHub Actions, app 15368, 0 annotations), success: 5 of 5 rules passed, 0 failed, 0 not evaluated. The line "rule (e), path reference/pcbsim/: PASSED, its tree is 9bb700b53f94c33268f50d468aaa13fbb38029b1 and the source commit a297f9282ab2bb21078d57fa4ffb954c3ac32449 is an ancestor of the commit of the event" and the five other result lines were each found once in the job log (lines 284 to 289 of 290). The governance set of 15b2727306c67d0a89c2652343d4a3f689214c86 differs from the one on main in the two workflow files. This is the first run of rule (e) on GitHub's runner; the history that the fetch gave there was complete (design, A31). (3) DUE: the run on the commit that writes this record, the run that the opening of pull request 3 starts, the runs of the review-record commit and the label-triggered run. Each is a run under unverified definitions. The first run that counts for the changed definitions is the run of repository-validation-main on the merge commit of pull request 3
Accepted: written by the later change stage-0-archive
```

### Record of AC1 to AC9

```
AC1: MET. One commit of ours, 1178b64ca0e665dbf09c4bfd491201cda399323a, joins the source history to the slice branch. Its parents are the head of the slice branch, ef8070ae23e7399810286eab3a9d2ad286dd8076, and the source commit, a297f9282ab2bb21078d57fa4ffb954c3ac32449. It was made with the documented sequence of DR-0004 and carries our four trailers and Origin: https://github.com/emmomin2007-ops/pcb-tester@a297f9282ab2bb21078d57fa4ffb954c3ac32449:/.
AC2: MET. The tree of reference/pcbsim/ in that commit is 9bb700b53f94c33268f50d468aaa13fbb38029b1.
AC3: MET. The second parent of that commit is the source commit, with the 40-character hash that the audit recorded. 196 commits are reachable from it.
AC4: MET. The SHA-256 list computed from reference/pcbsim/ in the branch equals docs/licences/PCBSIM-SHA256.txt line for line (264 lines; SHA-256 6b62669588c4e137739481cd09dc460eb74453c740e7d16c96ffd9979dbb78bd).
AC5: DUE. It holds up to the commit that writes this record: 15b2727306c67d0a89c2652343d4a3f689214c86 changes only the two workflow files, and this commit changes only status and evidence lines; the tree of reference/pcbsim/ is still 9bb700b53f94c33268f50d468aaa13fbb38029b1. It is DUE for the later commits of the slice and is checked again on the final commit of pull request 3.
AC6: MET. Since 15b2727306c67d0a89c2652343d4a3f689214c86 both workflow files carry the same reference-integrity step, rule (e): the job fails unless the entry reference/pcbsim of the checked commit is a folder whose tree is the source tree written in the file and the source commit written in the file is an ancestor of the checked commit. The two run: blocks are identical. Run evidence: the passing path ran on GitHub in run 50595156758 (5 of 5), a run under unverified definitions. The failing paths did not run on GitHub: no red run was provoked. They are shown by the text of the rule and by read-only runs of that text on the owner's PC on 2026-12-20 (Windows PowerShell 5.1, Git 2.56.1): 17 cases in the audit clone with substituted constants, 2 PASSED, 7 FAILED and 8 NOT EVALUATED, each as expected, and the committed text with its own constants on 15b2727306c67d0a89c2652343d4a3f689214c86, PASSED.
AC7: DUE. The final commit of pull request 3 does not exist yet. Run evidence so far: run 50595156758 on 15b2727306c67d0a89c2652343d4a3f689214c86 (event push), green with the reference-integrity step, 5 of 5, under unverified definitions. Not MET until every run on the final commit of pull request 3 is read and verified green.
AC8: MET up to this record. Nothing of PCBSim was run, built or tested: the import used Git only, and the checks read Git objects and compared SHA-256 values.
AC9: MET. Order of pushes on 2026-12-20: the push of the integration commit 1178b64ca0e665dbf09c4bfd491201cda399323a ran from 07:10:55 to 07:11:00 UTC, and its run 50595002322 was created at 07:11:03 UTC; the push of the step commit 15b2727306c67d0a89c2652343d4a3f689214c86 ran from 07:12:42 to 07:12:44 UTC, and its run 50595156758 was created at 07:12:46 UTC. The step reached the slice branch after the integration commit, never before it. Each push started one run at once.
Status: VERIFIED under the owner's ruling of 2026-12-20 (D1), for this task and S-03 only: the non-run acceptance evidence is hand-verified. AC1 to AC4, AC6, AC8 and AC9 are MET. DUE, not MET: AC5 for the later commits, and AC7. The runs from 15b2727306c67d0a89c2652343d4a3f689214c86 on are runs under unverified definitions: evidence for the owner's review, not runs that count under rule 5. All outstanding runs and gates are read and verified green before the review is considered complete, before the owner's label and before his merge. Rule 5 and the workflow are unchanged.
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
