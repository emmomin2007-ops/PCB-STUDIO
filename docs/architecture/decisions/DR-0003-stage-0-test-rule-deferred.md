# DR-0003: Stage 0 test rule deferred

**DR-0003   Type:** governance change

**What changes and why:**

Scope: three testing obligations of one architecture sentence are deferred for Stage 0. Nothing else. The sentence remains unchanged in section 15. No architecture text is edited; sections 1–16 and the status table remain unchanged.

The architecture document (`PCBStudio_FOUNDATIONAL_ARCHITECTURE_v1.md`, revision 2) gives rules for every stage in section 15. Three of them are testing obligations:

1. "every task arrives with its tests"
2. "nothing is merged unless the tests pass on GitHub's Windows machines"
3. "architectural rules are themselves tested (for example, an analysis tool that tries to write must fail a test)"

By the owner's decisions of 2026-12-12, no application language or stack is selected, and none may be selected in Stage 0. Stage 0 is repository foundation only (DR-0002). It contains no application, no behaviour test and no application test, and it implements no part of the architecture. The three obligations cannot be met in Stage 0.

This record names them and records them as **deferred for Stage 0: not met, and not claimed as met**. They are not reinterpreted. They apply as written from the first implementation slice, which selects the application stack and creates a real package with tests.

What Stage 0 has instead, unit by unit:

| Unit of the locked sequence | Windows run before it enters `main` | What verifies it |
|---|---|---|
| Root commit (step 4) | None exists | Manual verification |
| Pull request 1 (step 6) | None exists | Manual verification; review pass |
| Pull request 2 (step 7) | The repository-validation check | That check; manual verification; review pass |
| Pull request 3 (step 11) | The repository-validation check with the PCBSim reference-integrity step | Those checks; manual verification; review pass |

Obligation by obligation:

1. No Stage 0 task arrives with tests.
2. The root commit and pull request 1 enter `main` before any Windows run exists. Pull requests 2 and 3 are merged only after their Windows checks have passed. These checks are repository validation and PCBSim reference integrity. They are not behaviour tests and not application tests, and they are not counted as "the tests" of this obligation.
3. Stage 0 implements no part of the architecture, so no architectural rule exists in code that a test could check.

The Stage 0 row of section 15 also lists "test pipeline on GitHub" as Stage 0 content. Stage 0 builds this pipeline as two Windows workflows, `pr-checks.yml` and `main-checks.yml`. During Stage 0 it runs repository validation and PCBSim reference integrity only. No test runs in it, because none exists, and it is not described as a test result.

Manual verification. Anyone can repeat each step from the public repository.

- Root commit: the remote shows no branch, tag or commit before the push; the commit holds exactly one file, `README.md`, under the name `emmomin2007-ops` and the account's noreply address; the SHA-256 of `README.md` equals that of the text the owner approved; after the push the remote shows exactly one branch, `main`, at that commit.
- Pull request 1: the changed files equal the file list of the approved Stage 0 plan; the SHA-256 of the architecture, the workflow specification, DR-0001 and DR-0002 equals the values recorded at the owner's acceptance; every commit carries its trailers and the noreply identity; the review pass repeats these points from GitHub; the owner applies the approval label after the latest commit and merges with a merge commit.
- Pull requests 2 and 3: the Windows checks are green on the final commit; the hand checks named in the task files are recorded; review pass, approval label and merge as for pull request 1.

Evidence: the commands and their output are recorded in the task files and in the pull requests; the time of the label and the merge commit are recorded in the slice files.

What this record does not do:

- It allows no merge with a failing or missing Windows check once the check exists.
- It describes no Stage 0 check as an application build or test result (DR-0002).
- It defers nothing outside Stage 0.

The Stage 0 report states this deferral separately and links the evidence.

**Affected controls or tasks:**

- Architecture document, section 15, rules for every stage: three obligations are deferred for Stage 0. Their text is unchanged. The status table is not edited; `AGENTS.md` lists this record.
- The Stage 0 plan (`stage-0-foundation`): tasks T-040, T-061, T-062 and T-063 are verified by hand; tasks T-071, T-072, T-100, T-111 and T-112 are merged behind the repository-validation check; the Stage 0 report (T-120) states the deferral.
- DR-0002 is unchanged. It defers the Stage 0 exit condition; this record defers the three obligations above.
- The first implementation slice: from there the three obligations apply as written.

**New approach (for an unblock):** not applicable.

**Owner approval:** approved for drafting by the owner on 2026-12-12. Written text accepted by the owner on 2026-12-12. Approval label: to be applied by the owner on pull request 1; not yet applied.
