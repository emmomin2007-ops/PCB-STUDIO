# Slice S-02: repository validation

```
id: S-02   change: stage-0-foundation   status: IN_REVIEW   branch: slice/stage-0-foundation-S-02
type: normal
```

Locked step 7: pull request 2, repository validation.

**Independently verifiable result:** every push to a slice branch, every pull
request and every push to `main` runs one Windows job that validates the
repository. The two
placeholder notes exist. Nothing in the slice is an application build or test.

**Tasks in order:** T-071, T-072.

**Blocked tasks:** none (required before review and merge).

**Preconditions:** S-01 is accepted (pull request 1 is merged).

**Exact file list:** the design, "Pull request 2". 5 new files, 7 changed files.

**Verification.**

1. `repository-validation` runs on every push to the slice branch and on the
   pull request. Every run on the final commit is green. The pull request
   changes files of the governance set, so these runs are evidence for the
   owner; the verdict is his label and merge (workflow section 12, rule 4, and
   section 20).
2. The changed files against `main` equal the file list.
3. The `run:` blocks of the two workflow files are identical.
4. The review pass reads every command against the criteria of T-072 and
   writes `CH/reviews/S-02.md` in its own commit. The run is green on that
   commit as well.
5. The owner applies `owner-approved` after the latest commit. The label
   change starts one more run. He merges when it is green. At this moment the
   check is not yet a required check in GitHub; OA-08 makes it one after the
   merge.
6. After the merge, `repository-validation-main` runs on `main`. Nothing else
   starts until it is green (workflow 9.1, rule 1).

A red run on this branch is handled under workflow sections 10.1 to 10.5 as
written, from the first red run. The parent of this branch has no check
result, because no check existed. The plan does not treat that as a gap:
the owner's rule 2 says: "At most three repair attempts for the same failure, then stop, mark BLOCKED, keep the evidence and ask the owner."

```
Implemented (commit): 7cb95fb7a2686db1e90c20fecf842b39207b129f (K1, T-071), f0245a8736791947d94a7dc4c802a655b45c3d21 (K2, T-071), 5df94b22acd07d38401a7108f7272e041a1120a4 (K3, T-071), 57a378c2b78a0aaedc9f23832a783dd8e07142ff (K4, T-072); all made on 2026-12-15; the fifth commit of the branch writes this line; by the owner's decisions of 2026-12-15, its id and its runs go into SESSION_NOTES.md and into one supplemental comment on pull request 2 after the review, and its runs into this file through T-100 in pull request 3; the text of pull request 2 is not rewritten
Checks passed (run link): IN_REVIEW by the owner's ruling A on point U2 of 2026-12-15 (for T-072 and S-02 only), because T-071 and T-072 are VERIFIED; the ruling is recorded in SESSION_NOTES.md and quoted word for word in the text of pull request 2. Two runs of repository-validation on K4, read and verified on 2026-12-15, both green, 4 of 4 rules passed: https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/49526401512 (event push, event commit K4) and https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/49533817418 (event pull_request, event commit 498187a68fc1650ec59391064a41bab6c817a94b, GitHub's test merge commit of pull request 2); both results are displayed on K4 (the owner's clarification of 2026-12-15; details in T-072). DUE, not MET: the tier-1-green condition of IN_REVIEW, until the runs on the review commit are green; the runs on the fifth commit of the branch and on the review commit, which must be green before the review of S-02 is considered complete; the run caused by applying the approval label, which must be green before the merge; "Every run on the final commit is green" (verification, point 1), until all runs on the final commit have been checked. These runs are repository validation, not an application build or test (DR-0002)
Label applied (time, after commit):
Accepted (merge commit, tier 2 run): merge commit:        run of repository-validation-main:
```
