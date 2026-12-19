# Slice S-03: PCBSim reference

```
id: S-03   change: stage-0-foundation   status: IN_PROGRESS   branch: slice/stage-0-foundation-S-03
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

**Tasks in order:** T-100, T-111, T-112.

**Blocked tasks:** none (required before review and merge).

**Preconditions:**

- S-02 is accepted, and `repository-validation-main` is green on its merge.
- OA-08 is done, and T-090 is accepted.
- For T-111: T-100 is VERIFIED, with the owner's AC5 confirmation, his final
  AC9 ruling and his AC12 approval; the owner has seen the audit record and
  DR-0004 and has given his go (locked step 10: "Shown to the owner before
  any import."); and he has given his separate, explicit start for T-111.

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

**Verification.**

1. `repository-validation` is green on the final commit, with the
   reference-integrity step, in every run of that commit: the run of the push
   and the runs of the pull request. It is a required check by then. The pull request
   changes files of the governance set, so the run is evidence for the owner;
   the verdict is his label and merge (workflow section 12, rule 4, and
   section 20).
2. By hand, recorded in T-111: the tree of `reference/pcbsim/` equals the
   source tree; the source commit is an ancestor; 196 commits; the SHA-256 list
   computed from the branch equals `docs/licences/PCBSIM-SHA256.txt`.
3. The changed files against `main`, outside `reference/pcbsim/`, equal the
   file list. They are compared with `git diff --name-status main...<head>`
   and with the pull request's file list read through the API, not with the
   web page's diff view.
4. The review pass repeats points 2 and 3 from GitHub, and AC13 of T-100 from
   the public sources, and writes `CH/reviews/S-03.md` in its own commit.
5. The owner applies `owner-approved` after the latest commit. The label
   change starts one more run. He merges with a merge commit when it is green.
6. After the merge, `repository-validation-main` runs on `main` and must be
   green before step 12.

Nothing of PCBSim is run, built or tested. The pull request shows the 196
source commits; they are not ours and are not changed.

```
Implemented (commit):
Checks passed (run link):
Label applied (time, after commit):
Accepted (merge commit, tier 2 run): written by the later change stage-0-archive
```
