# DR-0002: Application bootstrap criterion deferred

**DR-0002   Type:** governance change

**What changes and why:**

Scope: one Stage 0 exit criterion is deferred. The original Stage 0 exit criterion remains unchanged in section 15. No substantive architecture text is edited; the separately approved status-table updates record this deferral.

The architecture document (`PCBStudio_FOUNDATIONAL_ARCHITECTURE_v1.md`, revision 2) gives Stage 0 this exit condition in section 15, Stage 0 row:

"Empty app builds and its tests run on GitHub's Windows machines."

By the owner's decisions of 2026-12-12, no application language or stack is selected, and none may be selected in Stage 0. Stage 0 is repository foundation only. No application exists that could be built or tested, so this condition cannot be met in Stage 0.

This record names the condition and records it as **deferred: not met and not passed**. It stays deferred until the first implementation slice selects the application stack and creates a real package with tests. The statement is not reinterpreted.

What follows:

- Stage 0 closes as repository foundation only.
- The Stage 0 report makes two separate statements: repository foundation complete, with evidence; application bootstrap criterion deferred, not run, not passed.
- Stage 0's Windows checks are repository/workflow validation and, after the import, PCBSim reference-integrity checks. They are never described as application build or test results.
- `src/pcbstudio/` and `tests/` get one placeholder note each: no code, no build file, no test framework, no dependency. They are placeholders, not a buildable application.
- No application build or test criterion is ever claimed as passed when none was run.

**Affected controls or tasks:**

- Architecture document, section 15, Stage 0 row: the exit condition is deferred. Its text is unchanged. A new row in the status table points to this record.
- Workflow specification, revision 4: section 20 (light adoption in Stage 0).
- The Stage 0 plan, the repository-validation checks and the Stage 0 report.
- The first implementation slice, which selects the application stack and creates a real package with tests. The criterion stays deferred until then.

**New approach (for an unblock):** not applicable.

**Owner approval:** content approved by the owner on 2026-12-12. Written text accepted by the owner on 2026-12-12. Approval label: to be applied by the owner on pull request 1; not yet applied.
