# T-111: PCBSim reference import

```
id: T-111   slice: S-03   status: DRAFT   depends_on: [T-100]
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
