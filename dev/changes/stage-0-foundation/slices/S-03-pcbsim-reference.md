# Slice S-03: PCBSim reference

```
id: S-03   change: stage-0-foundation   status: IN_REVIEW   branch: slice/stage-0-foundation-S-03
type: normal
```

Locked steps 10 and 11: the PCBSim audit record, then pull request 3, the
PCBSim import.

**Independently verifiable result:** `reference/pcbsim/` holds PCBSim exactly
as it is at the approved source commit, with its complete history. The Windows
check fails if the copy differs from the source tree. The audit record, the
SHA-256 list, DR-0004, the started licence inventory and PCBSim's notice are in
the repository. The supplementary licence documents of the bundled components
and the corresponding source of the bundled WebAssembly binary are in the
repository too, outside the copy (T-100, AC13).

**Tasks in order:** T-100, T-112, T-111 (owner's decision of 2026-12-18,
Option A).

**Blocked tasks:** none (required before review and merge).

**Preconditions:**

- S-02 is accepted, and `repository-validation-main` is green on its merge.
- OA-08 is done, and T-090 is accepted.
- For T-112: T-100 is VERIFIED.
- For T-111: T-100 is VERIFIED, with the owner's AC5 confirmation, his final
  AC9 ruling and his AC12 approval; the owner has seen the audit record and
  DR-0004 and has given his go (locked step 10: "Shown to the owner before
  any import."); T-112 is VERIFIED, and its prominent Open CASCADE notice is
  committed and publicly available on GitHub before the integration commit of
  T-111 is made (owner's decisions of 2026-12-18); and he has given his
  separate, explicit start for T-111.

**Exact file list:** the design, "Pull request 3". It also carries the proof
record of step 9: `CH/tasks/T-090-proof-of-protection.md` (changed) and
`CH/diagnosis/T-090-C1-A1.md` (new). The design states the expected number of
changed paths against `main`; any other path stops the work.

**DR-0004 ahead of pull request 3** (owner's decision of 2026-12-19):
DR-0004 is in the governance set (workflow section 12). A check run counts as
evidence only if the governance set of the checked commit is identical to the
one on `main` (section 10.2, rule 5), so no run on this branch can make T-100
VERIFIED while DR-0004 is missing from `main`. DR-0004 therefore travels alone
(section 12, rule 2) in a governance pull request from
`governance/stage-0-foundation-DR-0004`, cut from `main`; it is expected as
GitHub #4, and pull request 3 is then expected as GitHub #5. Records written
before 2026-12-19 that name pull request 3 "expected GitHub #4" keep their
wording. After its review pass, the owner's label and his merge, and with
`repository-validation-main` green on that merge, this branch takes `main` in
(section 12, rule 7). The run of `repository-validation` on that commit is the
run that can make T-100 VERIFIED.

**Runs that count in step 11** (owner's decisions of 2026-12-18 and
2026-12-20; T-111, "Lifecycle"). T-112 changes no path of the governance set:
it becomes VERIFIED on a run that counts under section 10.2, rule 5, before
the reference-integrity step of T-111 reaches this branch. The integration
commit of T-111 is pushed before that step, and the run on it counts. The step
changes both workflow files, so every later run, on this branch and on pull
request 3, is a run under unverified definitions and is recorded as such, as
evidence for the owner's review. By the owner's ruling of 2026-12-20, for
T-111 and this slice only, T-111 may be recorded VERIFIED and this slice may
enter IN_REVIEW in pull request 3 once the non-run acceptance evidence is
hand-verified. Its condition "tier 1 green on the final commit" (workflow
section 5) stays DUE until the runs on the final commit are read and verified
green: no DUE item is recorded as MET merely because a commit was pushed or a
run exists. The gates stay separate. The review is considered complete only
when the run that the opening of pull request 3 starts and every run that the
push of the review record starts are read and verified green. Before the
owner applies `owner-approved`, every run already started by the planned
pushes, by the opening of pull request 3 and by the review commit is read and
verified green, and so is every other gate that precedes the label. Applying
the label starts one more run; that run is read and verified green before he
merges and is not a condition for applying the label. The first run that
counts for the changed definitions is the run of `repository-validation-main`
on the merge commit of pull request 3.

**Planned pushes of step 11**, in this order (owner's decisions of
2026-12-20): (1) the plan change for step 11; (2) the work of T-112; (3) T-112
VERIFIED; (4) the integration commit of T-111; (5) the reference-integrity
step; (6) T-111 VERIFIED and this slice IN_REVIEW; (7) the review record
`CH/reviews/S-03.md`, in its own commit. The run that each push starts is read
and verified green before the next step. A red run halts forward progress
while the failure is diagnosed; it is handled under workflow sections 10.1 to
10.5 as written (T-111, "Verification commands and tier").

**Pull request 3, the review and the review record** (owner's decisions of
2026-12-20). Pull request 3 is this plan's name for the pull request of this
slice; on GitHub it is expected as #5. GitHub #3 is the proof pull request of
step 9, closed unmerged. The owner opens pull request 3 after the sixth push.
The run that the opening starts is read and verified green before the review
is considered complete and before any later gated step. The review pass runs
in a fresh, separate, read-only chat against the open pull request and the
branch. That chat returns its verdict and writes nothing to the repository.
The execution session records the verdict in `CH/reviews/S-03.md`, in its own
commit, as the seventh push. The runs that this push starts are read and
verified green, with all other outstanding required runs, before the owner
applies `owner-approved`. That commit and the runs on it are part of the final
evidence of this slice; the later change `stage-0-archive` records them with
the label and the merge.

**Verification.**

1. `repository-validation` is green on the final commit, with the
   reference-integrity step, in every run of that commit: the run of the push
   and the runs of the pull request. It is a required check by then. The pull request
   changes files of the governance set, so the run is evidence for the owner;
   the verdict is his label and merge (workflow section 12, rule 4, and
   section 20). These runs are runs under unverified definitions (section
   10.2, rule 5; "Runs that count in step 11" above).
2. By hand, recorded in T-111: the tree of `reference/pcbsim/` equals the
   source tree; the source commit is an ancestor; 196 commits; the SHA-256 list
   computed from the branch equals `docs/licences/PCBSIM-SHA256.txt`.
3. The changed files against `main`, outside `reference/pcbsim/`, equal the
   file list. They are compared with `git diff --name-status main...<head>`
   and with the pull request's file list read through the API, not with the
   web page's diff view.
4. The review pass repeats points 2 and 3 from GitHub, and AC13 of T-100 from
   the public sources, and returns its verdict. It writes nothing to the
   repository: the execution session records the verdict in
   `CH/reviews/S-03.md`, in its own commit (owner's decision of 2026-12-20).
5. The owner applies `owner-approved` after the latest commit. The label
   change starts one more run. He merges with a merge commit when it is green.
6. After the merge, `repository-validation-main` runs on `main` and must be
   green before step 12.

Nothing of PCBSim is run, built or tested. The pull request shows the 196
source commits; they are not ours and are not changed.

```
Implemented (commit): T-100: the commits named in its record, the last of them 666a78caba69c22c27877f29c6289851b3c48e60; T-112: 5684b96f5bfe03c756424ab5df1bfddc525f0b3e (the licence inventory and the notices); T-111: 1178b64ca0e665dbf09c4bfd491201cda399323a (the integration commit) and 15b2727306c67d0a89c2652343d4a3f689214c86 (the reference-integrity step); the plan changes c00dee9a469e72df42ee771e2c095c2e7212585d, 59290e31abe08d509519acd88f785bc8f7da3100 and 2962583cd98fd330f877501a728bfc1ed5fb6351; all commits of step 11 were made on 2026-12-20; the commit that writes this line changes status and evidence lines only
Checks passed (run link): IN_REVIEW by the owner's ruling of 2026-12-20 (D1), for T-111 and this slice only, word for word in T-111, because T-100, T-112 and T-111 are VERIFIED. Runs of repository-validation on this branch on 2026-12-20, each read and verified green in its job log. Four runs that count (workflow section 10.2, rule 5), 4 of 4 rules passed: https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50592500349 on 2962583cd98fd330f877501a728bfc1ed5fb6351 (the plan change for step 11), https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50594351872 on 5684b96f5bfe03c756424ab5df1bfddc525f0b3e (the work of T-112), https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50594602877 on 5d643abdb6a5704fbf92c838cfb8a622dd433088 (T-112 VERIFIED) and https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50595002322 on 1178b64ca0e665dbf09c4bfd491201cda399323a (the integration commit of T-111). One run under unverified definitions, evidence for the owner and not a run that counts, 5 of 5 rules passed with rule (e): https://github.com/emmomin2007-ops/PCB-STUDIO/actions/runs/50595156758 on 15b2727306c67d0a89c2652343d4a3f689214c86 (the reference-integrity step). All are runs of the event push. DUE, not MET: the condition "tier 1 green on the final commit" (workflow section 5), until the runs on the final commit of pull request 3 are read and verified green: the run on the commit that writes this line, the run that the opening of pull request 3 starts, the runs of the review-record commit and the label-triggered run. Each is a run under unverified definitions. The review is complete only when the run of the opening and the runs of the review-record commit are read and verified green. The first run that counts for the changed definitions is the run of repository-validation-main on the merge commit of pull request 3. By hand, on 2026-12-20 (Verification, points 2 and 3): the checks of the copy are recorded in T-111; the changed files against main at 15b2727306c67d0a89c2652343d4a3f689214c86 are 292 paths, the 264 of reference/pcbsim/ and 28 others, equal to the design's list without CH/reviews/S-03.md, which the review-record commit adds as path 293
Label applied (time, after commit):
Accepted (merge commit, tier 2 run): written by the later change stage-0-archive
```
