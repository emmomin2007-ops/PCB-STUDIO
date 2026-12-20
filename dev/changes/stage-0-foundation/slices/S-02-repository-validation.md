# Slice S-02: repository validation

```
id: S-02   change: stage-0-foundation   status: ACCEPTED   branch: slice/stage-0-foundation-S-02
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
Label applied (time, after commit): owner-approved, applied by the owner (emmomin2007-ops) on 2026-12-16 at 09:04:16 UTC (GitHub's event "labeled", id 39554097996), after the latest commit 2a6b8cb22e83c8012d49093aef5c8775822a2b26 (K6, the review commit: committed at 06:09:13 UTC, pushed at 06:37:05 UTC); after the label nothing was committed or pushed to the branch
Accepted (merge commit, tier 2 run): merge commit: 0653b5f3f4ba462da3857b5a1f9388e37a2038fc, made by GitHub when the owner merged pull request 2 on 2026-12-16 at 09:13:34 UTC with "Create a merge commit" (GitHub's event "merged", id 39555173957); first parent 7dd824b2edc50d5a1dc4fd4f3d87e1cdd7272115 (the merge commit of pull request 1), second parent 2a6b8cb22e83c8012d49093aef5c8775822a2b26 (K6), tree abba1063ad5a2583f36c3fc440ad1f3cf0a12eb4 (the tree of K6); author emmomin2007-ops with the account's noreply address, committer GitHub <noreply@github.com>, GitHub's signature (verified), GitHub's default message, unchanged, without trailers; read from GitHub on 2026-12-16, equal to the owner's ruling 4 of 2026-12-14 in every point        run of repository-validation-main: https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/49761465737 (event push to main; event commit and displayed result: the merge commit; check run 153297166465), green, 4 of 4 rules passed, 0 failed, 0 not evaluated. The items recorded above as DUE were met before the merge: the runs on the fifth commit of the branch, be65400e73a01477d39bd5b4d5d3af0adc8ea995 (K5), https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/49540947680 (event push) and https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/49540957034 (event pull_request, event commit baad5a0ff4628dd2c3bd4de55b6fbc7ba0de16cd), both green on 2026-12-15; the runs on the review commit 2a6b8cb22e83c8012d49093aef5c8775822a2b26 (K6), https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/49736424739 (event push) and https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/49736433322 (event pull_request, event commit 8bdf27814339ecab89f3e8a433b8a70eef2ef827), both green on 2026-12-16, so tier 1 was green on the final commit and the review of S-02 was complete; the run caused by applying the approval label, https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/49759754280 (event pull_request, event commit 8bdf27814339ecab89f3e8a433b8a70eef2ef827), green; every run on the final commit is green (49736424739, 49736433322 and 49759754280, all displayed on K6). Recorded by T-100 in the plan's pull request 3 (expected GitHub #4), under workflow section 5 and the owner's decision 4.1 of 2026-12-17; T-071 stays VERIFIED until the owner's separate decision (2026-12-18). These runs are repository validation, not an application build or test (DR-0002)
```
