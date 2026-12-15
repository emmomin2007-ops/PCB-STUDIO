# T-072: repository-validation check

```
id: T-072   slice: S-02   status: IN_PROGRESS   depends_on: [T-071]
arch_refs: [section 1 row 2, section 15 Stage 0 row]
allowed_paths: [.github/workflows/pr-checks.yml, .github/workflows/main-checks.yml,
                records: dev/changes/stage-0-foundation/tasks/T-072-repository-validation-check.md, dev/changes/stage-0-foundation/slices/S-02-repository-validation.md]
class: behaviour-change
```

Locked step 7. **Class:** Fallback classification for an unclear class (workflow sections 8 and 9.2: "A missing or unclear class counts as `behaviour-change`."). It is not a claim that product behaviour changes. No class of section 9.2 fits this task.
Reason for "unclear": a workflow file is "a file that a program reads", so
`docs-only` does not fit; the task changes no structure, pins no behaviour of
reused code and changes no product behaviour.

Both files are in the governance set. Stage 0 sets up the governance set
itself (workflow section 20).

## Outcome

Every push to a slice branch, every pull request and every push to `main` runs
one Windows job that validates the repository as the design describes ("The
Windows job").

## Out of scope

Any script file. Any reusable workflow, composite action or outside action.
Any build or test of an application. A list of required documents. The
reference-integrity step (T-111). The ledger and the guard.

## Acceptance criteria

- **AC1.** Exactly two files exist under `.github/`:
  `.github/workflows/pr-checks.yml` and `.github/workflows/main-checks.yml`.
  `pr-checks.yml` runs on the occasions of workflow section 9, tier 1: "Every push to a slice branch; every pull request when it is opened, updated or its labels change".
  Its triggers are: `push` with the branch filter `slice/**`; and
  `pull_request` with the activity types `opened`, `reopened`, `synchronize`,
  `labeled` and `unlabeled`, without a base-branch filter.
  `main-checks.yml` runs on `push` to `main`.
- **AC2.** Each file holds exactly one job, on `windows-latest`. The job names
  are `repository-validation` and `repository-validation-main`. Nothing in
  either file is named build or test.
- **AC3.** The commands of the two jobs are equivalent: their `run:` blocks are
  identical. This is compared by hand and by the reviewer.
- **AC4.** Every command is inline in the two files. The word `uses:` does not
  occur. No script file exists anywhere in the repository.
- **AC5.** The workflow asks for read permission on repository contents only.
  It references no secret and stores no credential.
- **AC6.** Neither file has a path filter or an `if:`.
- **AC7.** The job fails unless all of this holds:
  (a) the fetched commit is the commit of the event;
  (b) the files under `src/` are exactly `src/pcbstudio/README.md`;
  (c) the files under `tests/` are exactly `tests/README.md`;
  (d) the repository root holds no file whose name begins with `LICENSE`,
  `LICENCE` or `COPYING`, in any letter case.
- **AC8.** Each failed rule prints one error annotation that names the rule
  and the path. All rules are evaluated before the job ends.
- **AC9.** The job `repository-validation` runs on the pushes of the slice
  branch, on pull request 2 and on its label change. Every run on the final
  commit is green.
- **AC10.** What GitHub shows for a commit with two results named
  `repository-validation`, one from the push and one from the pull request, is
  recorded here (workflow section 18, to-confirm item 3; assumption A29).

Order of pushes: the two workflow files are pushed together with the notes of
T-071 or after them, never before them. A push to the slice branch starts a
run at once.

After the merge, `repository-validation-main` must be green on `main`. That is
the acceptance of the slice, not a criterion that can be shown before the
merge.

## Behaviour tests

None. Workflow section 9.2 applies to tasks of implementation slices. Stage 0 has no implementation slice (owner's decision of 2026-12-12). No RED and no GREEN is claimed.

That the check can fail is shown later and separately by T-090. That proof is
not this task's RED.

## Test changes

None. No test exists.

## Verification commands and tier

Tier 1: the runs of `repository-validation` on the slice branch and on pull
request 2. This pull request changes the governance set, so the runs are
evidence for the owner; the verdict is his label and merge (workflow section
12, rule 4, and section 20). By hand:

```
git diff --name-status main...<branch head>
git ls-tree -r --name-only <branch head> -- .github/
```

and a comparison of the two `run:` blocks. The reviewer reads every command
against AC4 to AC8.

A red run is handled under workflow sections 10.1 to 10.5 as written, from
the first red run; the owner's rule 2 says: "At most three repair attempts for the same failure, then stop, mark BLOCKED, keep the evidence and ask the owner."

## Attempt log

(chain, attempt, repair commit, original failed run, diagnosis file, checking run, result)

None.

## Rejected approaches

- One file named `repository-validation.yml`: workflow section 4 names
  `pr-checks.yml` and `main-checks.yml` for these two occasions.
- `main-checks.yml` calling `pr-checks.yml`: the owner decided two separate
  files with equivalent inline commands.
- An outside checkout action: the repository is public, plain `git` needs no
  credential, and no outside code runs in the job.
- A list of required documents: it would make documents an input of a program
  and would resemble the deferred guard.
- Pull requests and `main` only, without the push trigger and the label
  trigger of workflow section 9: corrected by the owner at plan approval on
  2026-12-12.

## Evidence

```
Implemented (commit):
Checks passed (run link):
Accepted (merge commit of pull request 2; run of repository-validation-main):
```
