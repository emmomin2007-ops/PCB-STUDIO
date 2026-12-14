# PCBStudio AI Development Workflow Specification v1

| Field | Value |
|---|---|
| Status | **Final specification, revision 4 (2026-12-12). Design complete and ready for adoption.** The owner approved the overall design. Revision 1 incorporated his five operational refinements. Revision 2 (2026-12-11) resolves his four technical review points (repair-attempt accuracy, ledger security, governance verification, post-merge failures) and records the GitHub cost assumption. Revision 3 adds five focused amendments approved by the owner on 2026-12-12: behavioural test evidence (section 9.2), the test-integrity check (section 9.3), the reuse procedure with characterization tests and origin records (section 8.1), the technical assumptions table (section 7.1) and falsifiable review findings (section 11). No earlier decision is changed. Revision 4 (2026-12-12) aligns the specification with the owner's Stage 0 decisions and clarifications of that day: the licence separation rule (sections 2 and 4, decision record DR-0001); TOML file names; rules 7 and 8 and the chat protocol (sections 1, 7 and 14); the PCBSim import decision (sections 8.1 and 19); the licence check in tier 1 (section 9); the first push and the merge method (section 13); the Stage 0 set-up (section 18); and the light adoption of Stage 0 (new section 20, decision record DR-0002). |
| Adoption | During PCBStudio **Stage 0**, in the light form of section 20. **Nothing in this document is installed or implemented yet.** |
| Companion | `PCBStudio_FOUNDATIONAL_ARCHITECTURE_v1.md` (what is built). This document governs how it is built. |
| Closed | The workflow design is complete. Later changes go through section 12 (governance). Revision 3 was approved by the owner directly, before adoption; from Stage 0 on, every change follows section 12. Revision 4 was approved by the owner directly as well (2026-12-12): it is the first task of Stage 0 and was written before the repository held any file. Every later change to this specification follows section 12. |
| Changed in revision 3 | Sections 2, 4, 5, 6, 7 (new 7.1), 8 (new 8.1), 9 (new 9.2 and 9.3), 10.1, 10.3, 10.4, 11, 12, 14, 15, 16, 17, 18 and 19. Everything else is as in revision 2. |
| Changed in revision 4 | The title block; sections 1 (consequence 4), 2 (licence rule), 4 (file names and the `LICENSE` line), 7 (file name; rule 7), 8.1 and 19 (PCBSim import decision), 9 (tier 1 row), 9.2 and 9.3 (file name only), 10.4 (file name only), 12 (file names only), 13 (first push and merge method), 14 (rule 8, chat protocol, start and end of a chat), 18 (Stage 0 set-up) and the new section 20 (light adoption). Sections 10.3 to 10.5 keep their wording; the only change inside them is the file name `dev/policy.toml`. Everything else is as in revision 3. |
| GitHub facts | Statements about how GitHub behaves were read from GitHub's documentation on 2026-12-11 (sources in section 18); the two statements that revision 4 introduces ("Require linear history" in section 13, protected branches in public repositories in section 18) were read on 2026-12-12. None has been tested in a repository yet; section 18 lists what Stage 0 must confirm. |

---

## 1. Operating reality (what this workflow can rely on)

Verified on 2026-12-11 in the Vector environment and on the owner's PC:

| Available | Not available |
|---|---|
| Reading and writing files, running short commands and Python | Sub-agents or any parallel agent process |
| Git 2.56.1 with branches, worktrees and stored credentials | Hooks, slash commands, automatic loading of instruction files (unverified) |
| Pushing to GitHub (worked in 3 of 5 tries; name resolution fails intermittently) | Memory across chats other than files |
| Reading public GitHub check results without a login | Opening, labelling or merging pull requests (no `gh`; the stored git credential is used for git transfer only) |
| Python 3.14 and 3.10, Node 24 already on the PC | Other coding agents on the PC (none found) |

Consequences that shape everything below:

1. **Roles are sequential passes or separate chats, never parallel agents.**
2. **Instruction files are followed by discipline.** Mechanical enforcement exists only where a script, git or GitHub applies it.
3. **All state lives in files** on GitHub; the owner's PC keeps only `SESSION_NOTES.md`.
4. Every chat starts with the owner's starting instruction (section 14); nothing loads by itself.
5. **The assistant pushes with the owner's own rights.** The stored git credential carries the owner's full access to the repository. The assistant uses it only to transfer commits with git, never for GitHub's programming interface or settings; that is a rule, not a mechanical barrier. The controls below therefore guard against mistakes and silent drift and make circumvention visible. They do not make it impossible (section 16).

## 2. Selected mechanisms, sources and licence strategy

| Mechanism | Source (file inspected) | Use |
|---|---|---|
| Entry file with routing; sizing work by outcomes; "fewest executable tasks, real dependency order, executable verification"; evidence-first implementation steps; load-only-what-is-needed map; drift checkpoints | shinpr/agentic-code — `AGENTS.md`, `.agents/tasks/task-analysis.md`, `work-planning.md`, `implementation.md`, `context-maps/task-skills-matrix.yaml`, `skills/metacognition/SKILL.md` | **Adapt the text** (MIT; notice kept) |
| Execute → check → commit, commit only after the quality check; evidence → verified cause → fix; one task file per plan task with dependencies unchanged; outcome and exclusions before design; reviewer in an independent context | shinpr/claude-code-workflows — `recipe-build`, `recipe-diagnose`, `agents/investigator.md`, `verifier.md`, `solver.md`, `task-decomposer.md`, `code-reviewer.md`, `requirement-convergence` | **Adapt the text** into four role files (MIT; notice kept) |
| Hard cap of three fix rounds, then block; read-only reviewer without history; memory of recurring issues; "next / stale / brief" queries | chris-hester/agentic-workflow-template — `workflows/task-pipeline.js`, `agents/reviewer.md`, `tasks/cli.js` | **Concept only**, written independently (repository has no licence) |
| A trace proving each mandatory step ran; review gate that waits for CI | Kaiohz/ai-driven — `skills/_shared/verify-step.sh`, `loop-implementation-review` | **Concept only** (no licence) |
| "Execution finished, verification result and user acceptance are three independent facts" | Tencent/LoopForge — `docs/bot-sop-controls.md` | Concept (MIT) |
| Per-module spec files with `parent` / `depends-on`; read context proportionally | JetBrains/thinkrail — `packages/server/src/spec/SPEC.md`, `AGENTS.md` | Concept (Apache-2.0) |
| Read-only consistency pass across spec, plan and tasks; versioned principles; "converge" pass | github/spec-kit — `templates/commands/analyze.md`, `constitution-template.md`, `converge.md` | Concept (MIT) |
| One folder per change with proposal, design, tasks; archive when done | Fission-AI/OpenSpec — `openspec/changes/`, `schemas/spec-driven/schema.yaml` | Layout adapted (MIT) |
| A failing-first proof replayed on the starting state; a scan for removed, disabled or weakened tests; characterization tests with findings recorded and not fixed; assumptions about the current system checked as holds, conflicts or unknown; review findings as falsifiable claims with a proof bar | Jeffallan/claude-skills at commit `06f89ec` — `plugin/commands/ticket/execute.md`, `ticket/complete.md`, `plugin/skills/ticket-guard/`, `runtime/ticket_guard/boundary.py`, `plugin/references/intake/findings.md`, `intake/rules.md`, `specs/assumptions.md`, `review/verifier.md` | **Concept only**, written independently (MIT). Its plugin, commands, agents, hooks, guard program and skill pack are not used |
| — | MetaGPT | Not used |

Licence rule: adapted MIT text carries its copyright notice in `THIRD_PARTY_NOTICES.md`. Nothing is copied from the two unlicensed repositories.

**Licences are separate** (owner, 2026-12-12; decision record DR-0001). PCBStudio is its own project. Its top-level licence is not selected and is deliberately deferred; it is never derived from PCBSim, and the two licences are neither merged nor inherited. PCBStudio is intended to be free and open-source, but its own licence is pending selection, so its currently unlicensed files must not be called open-source. The root README must say exactly this. PCBSim retains its own licence and notices; its applicable obligations follow the code imported or reused from it. Licences of other bundled components, dependencies and assets are respected. When the PCBStudio licence is eventually selected, the licences of PCBSim and of the other planned source components are considered first. Not legal advice.

## 3. Units of work

| Unit | Meaning | Human approval |
|---|---|---|
| **Change** | One feature or coherent piece of work, in its own folder | Outcome and exclusions; then the plan |
| **Slice** | A coherent, **independently verifiable** group of related tasks that leaves `main` working. **One branch, one pull request, one merge per slice.** | The merge |
| **Task** | The smallest executable step, with its own record, scope, acceptance criteria and verification. Tasks are **not** separate pull requests. | None routinely |

A dependent task never starts while the checks of the task it depends on are failing. A slice is merged whole or not at all, and a slice containing blocked work is not merged (section 10.4).

## 4. Repository structure

`[G]` marks a governance path (section 12).

```
PCB-STUDIO/
├─ AGENTS.md                            [G] entry rules, session start, routing
├─ LICENSE                              added when the owner selects PCBStudio's licence (DR-0001)
├─ THIRD_PARTY_NOTICES.md               notices, including adapted MIT text
├─ docs/
│  └─ architecture/                     [G]
│     ├─ ARCHITECTURE.md                the frozen Foundational Architecture
│     ├─ INDEX.toml                     section IDs -> modules, invariants, tests
│     └─ decisions/DR-NNNN-<slug>.md    decision records (changes, unblocks)
├─ src/pcbstudio/<module>/
│  ├─ SPEC.md                           interface, depends-on, governing sections,
│  │                                    origin of reused code, open findings
│  └─ ...
├─ tests/
│  ├─ <module>/                         unit, contract and characterization tests (fast)
│  ├─ architecture/                     boundary tests (fast)
│  ├─ integration/                      slow tests (milestone tier)
│  └─ workflow/                         [G] tests of the workflow script
├─ dev/
│  ├─ WORKFLOW.md                       [G] this specification in operational form
│  ├─ policy.toml                       [G] limits, tiers, governance paths, test patterns
│  ├─ context-map.toml                  [G] kind of work -> what to read
│  ├─ roles/planner.md                  [G]
│  ├─ roles/developer.md                [G]
│  ├─ roles/investigator.md             [G]
│  ├─ roles/reviewer.md                 [G]
│  ├─ templates/                        [G] proposal, design, slice, task,
│  │                                        diagnosis, review, decision, unblock
│  ├─ LESSONS.md                        patterns seen at least twice
│  └─ changes/
│     ├─ <change-id>/
│     │  ├─ proposal.md
│     │  ├─ design.md
│     │  ├─ slices/S-NN-<slug>.md
│     │  ├─ tasks/T-NNN-<slug>.md
│     │  ├─ diagnosis/T-NNN-C<k>-A<n>.md
│     │  └─ reviews/S-NN.md
│     └─ archive/<date>-<change-id>/
├─ tools/devflow.py                     [G] validator (incl. test evidence and
│                                           test integrity), status, brief
└─ .github/workflows/                   [G]
   ├─ pr-checks.yml                     tier 1, Windows; read-only, no secrets;
   │                                    the only workflow that runs candidate code
   ├─ ledger.yml                        writes dev-ledger; main's definition only;
   │                                    never checks out candidate code
   ├─ governance-guard.yml              trusted verdict; main's rules only;
   │                                    never checks out candidate code
   ├─ main-checks.yml                   tier 2, after every merge
   ├─ milestone-gate.yml                tier 3, started by hand
   └─ release-gate.yml                  tier 4, started by hand

Branches:  main (protected)
           slice/<change-id>-S-NN       one per slice
           dev-ledger                   run and failure ledger, written by ledger.yml
Owner's PC: PCB_STUDIO\SESSION_NOTES.md (pointer only)
```

There is no hand-edited progress file. Progress is computed from the task and slice files and the ledger by `devflow.py status`; the ledger workflow publishes a rendered copy on the `dev-ledger` branch.

## 5. Lifecycle and status model

**Task:** `DRAFT → READY → IN_PROGRESS → VERIFIED → ACCEPTED`, with side states `BLOCKED` and `CANCELLED`.

| Status | Entry condition |
|---|---|
| READY | Task file valid, with its task class set (section 9.2); every `depends_on` task is VERIFIED (same slice) or ACCEPTED (earlier slice) |
| IN_PROGRESS | At most one task in progress per slice |
| VERIFIED | Tier 1 green at a commit recorded in the ledger, on a run that counts as evidence (section 10.2). Tier 1 includes the behavioural test evidence that the task's class requires and the test-integrity check (sections 9.2 and 9.3) |
| ACCEPTED | Its slice was merged by the owner and tier 2 passed on that merge. Until then the merge is unconfirmed (section 9.1). |
| BLOCKED | Repair limit reached, or progress needs a decision only the owner can give. Evidence preserved. A stop state, never a pass state: the work stays unverified and cannot be merged (section 10.4). |

**Slice:** `PLANNED → IN_PROGRESS → IN_REVIEW → ACCEPTED`, or `BLOCKED`. `IN_REVIEW` requires every task VERIFIED and tier 1 green on the final commit. **A slice that contains a BLOCKED task cannot reach IN_REVIEW and cannot be merged.** It stops. The planner may propose a re-planned slice of the verified tasks if that is still coherent and independently verifiable: a new branch from `main` that does not contain the blocked task's changes, passes all checks on its own and is reviewed again, with the owner's approval of the changed plan. Otherwise the slice waits for the owner. The blocked branch is kept, unmerged, as evidence.

**Change:** open until all slices are ACCEPTED and a converge pass finds no unbuilt work; then archived.

Every task and slice records **three separate facts**, never merged into one "done": implemented (commit), checks passed (run link), accepted (merge commit, confirmed by its tier 2 run). A merge that is later reverted withdraws the third fact; the record keeps both events.

## 6. Roles (sequential passes)

| Role | Does | Never does |
|---|---|---|
| **Planner** | Sizes the request; inspects architecture index, module specs and code; writes proposal, design, slices and tasks; checks the design's technical assumptions against the code; sets each task's class; runs the consistency pass | Writes product code |
| **Developer** | Implements one task at a time inside its allowed paths, with its tests; for a behaviour change states the expected baseline failure of each behaviour test in the commit that adds it; records evidence; makes each repair attempt one commit, pushed before the next begins | Touches governance paths; continues past a failing check; leaves a repair attempt unrecorded; removes, disables or weakens a test to obtain a green result |
| **Investigator** | Collects evidence for a failure, verifies the cause, only then lists fix options; writes the diagnosis file | Edits code before the cause is verified |
| **Reviewer** | In a fresh chat, read-only: judges a slice from task files, the change, the governing sections and check results; writes each finding as a falsifiable claim with its evidence; rules on every test-integrity flag; writes the verdict | Changes code; reviews work from the same chat that wrote it; raises a must-fix finding without evidence |

The reviewer is the same assistant in a fresh context, not an independent party. The deterministic checks are the independent judge; the owner's merge is the acceptance.

## 7. Planning procedure

1. **Size** the request by outcomes and design decisions, not file count: small (direct), medium or large (full procedure).
2. **Architecture inspection:** find the governing sections through `INDEX.toml` and the module `SPEC.md` files; read only those.
3. **Proposal:** outcome, exclusions, governing sections, product questions for the owner. Technical choices are not asked. *Owner confirms outcome and exclusions.*
4. **Design** (medium/large): approach, interfaces touched, data, failure modes, test strategy, the **technical assumptions table** (section 7.1) and, when existing code is brought in, the reuse plan with its origin record (section 8.1).
5. **Decomposition:** slices first (each independently verifiable), then the fewest executable tasks per slice, with real dependency order, allowed paths, acceptance criteria and verification commands. Every task gets its **task class**, and a behaviour-changing task names the tests that prove its criteria (section 9.2).
6. **Consistency pass** (read-only): every acceptance criterion maps to a task; every task maps to a criterion; every criterion of a behaviour-changing task maps to at least one declared behaviour test; every technical assumption has a verdict and a source, and none is `conflicts`; no task leaves its module; nothing contradicts a frozen section. A conflict stops planning and becomes a draft decision record for the owner.
7. *Owner approves the plan once.* Execution then proceeds without routine technical questions and stops only for: a change to outcome or exclusions, an irreversible external action, a governance change, a BLOCKED task, or a red `main`.

**Rule 7 and the plan approval.** The owner's rule 7, in its exact wording:

> 7. SETTLE, THEN PERMISSION, THEN ACT (owner, 2026-12-12). No direct start, in any chat and at any step. First settle: read the context, say where the work stands and exactly what is proposed next. Then wait for the owner's explicit permission. Only then act, and only as agreed. "Step" is read as: every chat start and every new task or slice.

Plan approval settles the content; rule 7 settles the timing (settle and wait at every chat start and before every task or slice). Where they differ, rule 7 wins. Every approval gate of this workflow stays unchanged.

Decomposition is rolling: stages and milestones for the whole project, slices for the next stage, detailed tasks only for the current one.

### 7.1 Technical assumptions

A design rests on beliefs about the system as it is today. Every belief that the change does not itself create goes into the design's assumptions table and is checked before decomposition (step 5).

- **What counts:** any statement about existing code, an interface, a data format, the behaviour of an engine or of KiCad, a document, or another change landing first. A sentence with "today", "currently", "already" or "existing" is an assumption wherever it stands in the proposal or design.
- **Each row has:** an ID (`A1`, `A2`, ...); the assumption as one checkable statement; its kind (component, interface, data, behaviour, document, order); a verdict; the source that settles it; the tasks that rely on it.
- **Verdict:** `holds`, `conflicts` or `unknown`, and nothing else. `unknown` is an honest answer; a guess is not.
- **Source:** code cited as `path::symbol` at a named commit; a test and the run that passed it; an architecture section; a dated external document; or the owner's statement with its date. "It is usually so" is not a source.
- **`conflicts` stops planning.** The design is reworked, or the conflict becomes a draft decision record when it touches a frozen section.
- **`unknown` is settled before anything relies on it.** An investigation task settles it, and every task that relies on the assumption names that task in `depends_on`, so the READY rule of section 5 holds it back.
- **During implementation,** an assumption found false is corrected in the table together with the commit or run that showed it, and the affected tasks are re-planned before work continues. If outcome or exclusions change, the owner decides (step 7).

The table makes beliefs visible and checkable. It cannot show that every assumption was listed; that stays the reviewer's question (section 11).

## 8. Implementation procedure

- One slice branch from the latest green `main`; one task in progress at a time. The branch must contain the current head of `main` before it can merge.
- Every commit carries trailers: `Change:`, `Slice:`, `Task:`, `Kind: plan | implement | test | repair | status | docs`. A repair commit also carries `Chain:`, `Attempt:`, `Failed-Run:` and `Diagnosis:` (section 10.4). A commit that copies code from outside the repository also carries `Origin:` (section 8.1).
- **Scope guard:** files changed by a commit must lie inside that task's `allowed_paths`. Widening a task's paths is a visible edit of the task file with a reason.
- Conventions come from `AGENTS.md` and the module `SPEC.md`; unrelated edits are out of scope by definition.
- Worktrees are used only when two branches must be open at once; with temporary copies a branch is normally enough.
- **Task class.** Every task has one: `behaviour-change`, `refactor`, `characterization` or `docs-only`. It decides which test evidence tier 1 demands (section 9.2). A missing or unclear class counts as `behaviour-change`.
- **A test is never removed, disabled or weakened to obtain a green result** (section 9.3).

### 8.1 Bringing in existing code (PCBSim and other sources)

This is the owner's reuse rule as a procedure: take only the piece a stage needs; read it first; check its licence; pin what it does; clean it; record where it came from. It settles **how** a piece comes in. **Whether** PCBSim arrives as one block was decided by the owner on 2026-12-12 (Stage 0 decision 3): PCBSim is imported with its full Git history into a separate subfolder of `PCB-STUDIO`; the licence, provenance and migration-integrity checks are completed first; the original fork and the Windows port stay untouched; and the imported copy is at first a read-only reference, not an automatic refactoring target. Large engines stay separate programs behind adapters and are not copied.

Reuse is planned in the design ("Reused code and origin") and carried out as ordinary tasks of a slice, in this order:

1. **Origin record first.** Before any code is taken, the design names: the source repository and the exact commit; the paths and symbols taken; the licence as read in the source at that commit, and the date it was checked; the form of reuse (copied unchanged, adapted, idea only); the receiving module; and the SHA-256 of every file taken, as it is in the source. Code whose licence is missing or unsuitable is not taken (section 2).
2. **Characterize before changing** (a `characterization` task). Tests pin what the piece does **today**, at the boundary where PCBStudio will call it, for chosen reference inputs. They run on GitHub's Windows machines against the **unmodified original at the recorded commit** and must pass there. Normally the piece is first copied unchanged onto the slice branch, or run from a reference copy kept in the repository. When it cannot run on its own, the design states how the original is run for the tests and why; the rule is only that the code under test is the unmodified original. Apart from that unchanged copy, the task touches only tests and test data.
3. **Record findings; do not fix them here.** Behaviour that looks wrong is not corrected during intake. It gets a finding ID (`F-001`, ...) with: what happens; what was expected and why; the effect on PCBStudio; and its evidence, which is the passing test that pins the current behaviour and carries the ID. A finding that no test can express names the command whose output proves it. A finding without evidence is not a finding.
4. **Clean and adapt under the same tests** (`refactor` tasks). The characterization tests stay unchanged and pass before and after. A slice is merged whole, so the tree of `main` receives the cleaned piece together with its tests, never the raw copy alone.
5. **Deliberate differences and fixes are behaviour changes** (`behaviour-change` tasks, section 9.2). To fix finding `F-NNN`, the test that pinned the old behaviour is changed to assert the intended one. That test is the task's behaviour test: it fails on the baseline with `assertion` and passes afterwards. The change is declared under "Test changes" with the finding ID as its reason (section 9.3). Every deliberate difference from the original is listed in the origin record with the test that shows it.
6. **Keep the record.** The receiving module's `SPEC.md` keeps the origin table and the findings with their status (open, fixed in a named commit, accepted by the owner). `THIRD_PARTY_NOTICES.md` carries the notice the licence requires. Every commit that copies outside code carries `Origin: <repository>@<commit>:<path>`. These records feed the licence inventory that the architecture requires before any distribution.

A separate engine behind an adapter is not copied. Its name, version, source, licence and the way it was obtained are recorded in the same table, and characterization tests pin what the adapter receives from that pinned version for the reference inputs.

A finding with security impact is recorded by ID and one line only. Its reproduction detail, and any test that would demonstrate it, go to the owner and are not committed until he decides, because the repository is public.

**Mechanical:** a commit with an `Origin:` trailer needs a matching, complete row in the design and in the module's `SPEC.md`; files copied unchanged must match the recorded SHA-256 in the commit that brings them in; a `characterization` task may touch only the unchanged copy, tests and test data. **Not mechanical:** that the recorded hash equals the file in the source repository, that the licence was read correctly, and that the tests pin the behaviour that matters. The reviewer checks these, and they remain judgement (section 16).

## 9. Tiered verification (Windows only)

CI runs on GitHub's **Windows** machines only. Linux and macOS are added when cross-platform support becomes an actual requirement, by a governance change.

| Tier | When | Contents | Effect of failure |
|---|---|---|---|
| **1. PR checks** | Every push to a slice branch; every pull request when it is opened, updated or its labels change | Style and static checks; architecture-boundary tests; unit and contract tests of the touched modules **and their direct dependents**; **behavioural test evidence** for every task whose class requires it (section 9.2); the **test-integrity check** (section 9.3); the **licence check**: nothing from outside the repository is merged before its licence has been read at the source, found suitable and recorded in the origin record (section 8.1; architecture section 15: "licence check before any code is brought in"). These run with a read-only token and no secrets (section 10.2). In addition the **trusted verdict** from `main`'s rules: record validity, scope, dependency order, repair limit, blocked work and governance (sections 10 and 12). | Blocks the merge; blocks dependent tasks |
| **2. Main checks** | Automatically after every merge | The complete fast suite | **Found after the merge, which tier 2 can neither prevent nor undo.** The line stops until `main` is green again (section 9.1). |
| **3. Milestone gate** | Before a milestone tag; started by hand | Full regression plus slow integration tests (emulator, KiCad tool round trips, fault-injection suites when they exist, reference boards); audit of the ledger against GitHub's run history | No milestone tag |
| **4. Release gate** | Before any distribution | Tier 3 plus packaging, install and uninstall test, licence inventory check, planned measurements on the owner's laptop | No release |

Correctness rules:

- Test selection in tier 1 is conservative: if the affected modules cannot be determined, the whole fast suite runs. It also runs in full on any pull request that repairs or reverts a red `main`.
- A slice branch must contain the current head of `main` before it can merge, so the state that is merged is the state tier 1 checked.
- Tier 2 runs the complete fast suite on `main` after every merge. A regression outside tier 1's selection is therefore found **after** it has been merged, not before.
- Each test is assigned to a tier explicitly. **Moving a test to a slower tier, or removing it, is a governance change.**
- A milestone tag may only point at a commit on which tier 3 passed.

### 9.1 When `main` is red

Tier 2 detects a failure on `main` after the merge has happened. It cannot prevent that merge and cannot take it back. These rules keep the damage to one merge and restore a green `main` before anything else continues.

1. **One unconfirmed merge at a time.** After a merge, no other pull request can merge until tier 2 has finished green on the new head of `main`. Still running counts as not green.
2. **A red `main` stops the line.** No merges and no other development until `main` is green again. Restoring `main` is the only permitted work.
3. **Two ways to restore it,** each as its own pull request that runs the complete fast suite and is merged by the owner:
   - **Revert** the failing merge. This is the default whenever the cause is not verified quickly, and the required step when a repair reaches the attempt limit. Because the line stopped at the first red result, a revert returns `main` to the last state that passed tier 2, and the guard accepts as a revert only a pull request whose result is identical to that state.
   - **Repair** with a verified cause, as a task of the change that broke `main`, under section 10: diagnosis first, at most three recorded attempts, with the failing tier 2 run as the original failed run. Its slice record is marked as a main repair and names that run; the guard accepts it only while that run is the current red result on `main`.
4. **Green again means tier 2 has passed on the new head of `main`.** Nothing else reopens the line. A red tier 2 run that passes when re-run without any change is recorded as flaky and reopens the line; the flaky test becomes a task.
5. **After a revert** the slice is no longer ACCEPTED. Its work returns on a new slice branch that re-applies and repairs it, because merging the old branch again would silently leave the reverted changes out. The failure and the revert stay in the ledger.
6. **If `main` is still red after the revert,** the cause lies outside the reverted change, for example a changed machine image at GitHub. The line stays stopped and the owner decides the next step.

What is mechanical: while `main` is not green, the trusted verdict refuses every pull request except the repair or revert. What is discipline: not starting other work. `devflow.py status` reports a red `main` first, and the session procedure makes restoring it the only work.

### 9.2 Behavioural test evidence (RED and GREEN)

A test that has never failed proves nothing about the code it claims to check. For every task that changes behaviour, tier 1 therefore shows two things in one run: the task's tests **fail on the state before the task, for the reason the task predicted** (RED), and **pass on the checked commit** (GREEN). It applies to tasks of implementation slices; governance changes are judged under section 12 as before.

**Which tasks.** The planner sets one class per task, and the owner sees it in the plan.

| Class | Use for | What tier 1 requires |
|---|---|---|
| `behaviour-change` | New behaviour, changed behaviour, a defect fix | RED and GREEN for every declared behaviour test |
| `refactor` | A change of structure with no change of behaviour | No RED. The existing tests of the touched modules and their direct dependents pass on the checked commit, and any change to an existing test is a flag under section 9.3 |
| `characterization` | Tests that pin behaviour which already exists (section 8.1) | No RED. The new tests pass on the unchanged code, and the task changes no product code |
| `docs-only` | Documentation, comments and records | Nothing beyond the ordinary checks. The task changes no code, no test and no file that a program reads |

A missing or unclear class counts as `behaviour-change`. The validator rejects a class that the changed paths contradict: code or tests changed under `docs-only`, product code changed under `characterization`. Whether a `refactor` really leaves behaviour unchanged cannot be decided by a script: the unchanged tests are the evidence and the reviewer checks it.

**Declared in the task file,** in the commit that adds the tests or earlier: each behaviour test by its identifier, the acceptance criterion it proves, and its **expected baseline failure**:

- `assertion`: the test runs and one of its assertions about the behaviour fails. This is the default.
- `missing <name>`: the test fails because a symbol that this task creates does not exist yet. The name is given.
- `raises <error>`: the existing code raises the named error where the new behaviour must not.

Every acceptance criterion of a behaviour-changing task has at least one behaviour test. Nothing runs on the owner's PC, so the first result exists only after the push that carries the prediction.

**RED, by replay.** RED is obtained by replay, not by pushing a failing commit. Inside one job, tier 1 takes the parent of the task's first commit that changes code or tests (the **baseline**), places on it only the task's new and changed test files and test data, as they stand at the task's last commit, and runs those files there. The run counts as RED only if all of this holds:

1. the runner collected every test in those files and ended with its normal "tests failed" result, not with an error, a crash or a timeout;
2. every declared test failed **in its own body**, with the failure the task file predicted: the assertion, the missing name or the named error;
3. nothing failed while a test file was collected or loaded, or in a fixture, set-up or tear-down;
4. no declared test was skipped, deselected or marked as an expected failure;
5. every test in those files that is not declared passed. These tests are the control: they show that the files load and that the environment works on the baseline. A new test that needs the new behaviour must therefore be declared.

Any other failure is **not RED**. It means that the test or its environment is broken, not that the behaviour is missing, and the job fails and says which condition was not met. The same holds for a declared test that passes on the baseline: it cannot detect the change it claims to prove.

**GREEN.** On the checked commit every declared behaviour test ran and passed in the ordinary tier 1 test run: not skipped, not deselected, not an expected failure.

**Rules that tie this to the rest of the workflow:**

- The expected baseline failure happens inside a job that **passes** when the failure is the predicted one. It is not a failed check and opens no failure chain (section 10.3).
- When the job itself fails (no valid RED, or no GREEN), that is an ordinary tier 1 failure. It blocks the task, opens a failure chain and is handled under section 10.
- The replay is repeated on every tier 1 run for every behaviour-changing task of the slice. A later commit that empties a test of its meaning is therefore caught: the test would pass on the baseline.
- A defect fix declares the test that reproduces the defect. For the repair of a red `main` (section 9.1) the declared tests may be the tests that failed in the tier 2 run, with the head of `main` as the baseline. A revert needs no behavioural evidence; it is judged by identity with the last green state.
- A repair attempt needs no new declaration. If it adds or changes a behaviour test, the task file is updated in the same commit and the replay covers it.
- A declared behaviour test that a later task of the same slice changes is declared again by that later task, and the earlier entry is marked superseded.
- To make a missing symbol fail inside the test and not while the file is loaded, a behaviour test obtains the symbol under test inside its own body. This convention is written into `AGENTS.md` at Stage 0.
- How a test runner's report maps to "failed in its own body", "assertion", "missing name" and "named error" is defined per runner in `dev/policy.toml`. A result that cannot be classified is not RED. A language or runner without such a mapping cannot make a `behaviour-change` task VERIFIED until the mapping is added by a governance change.

### 9.3 Test-integrity check

A green result is worth only as much as the tests behind it. On every tier 1 run a static check compares, for each task of the slice, the tests at the task's baseline with the tests at its last commit. It reads test files as text and syntax and does not run them. An **existing test** is any test present at the task's baseline, whether it came from `main` or from an earlier task of the same slice.

| What the check finds | Treatment |
|---|---|
| An existing test is **removed**: deleted, no longer collected, moved out of the test paths or to a slower tier | Not allowed in an implementation slice. Removing a test is a governance change (sections 9 and 12). A test moved or renamed with an unchanged body is a rename and must be declared |
| An existing test is **disabled**: a skip or expected-failure marker, a conditional skip, an early exit, commenting out, a deselection in the runner's configuration | Treated as removal |
| An existing test is **changed**: fewer assertions, a changed expected value or expected-result file, a wider tolerance, or any other change to its body | Allowed only when the task file declares it and names the acceptance criterion or finding that requires it. Listed for the reviewer, who rules on each. To change what a test expects, the test is changed; it is not deleted and written anew |
| A **new test arrives disabled**, has **no assertion**, or asserts only that a stand-in was called | Fails unless the task file declares it with the reason; the reviewer rules on it |
| The runner's configuration or the test-file patterns change so that fewer tests are collected or fewer failures count | Governance change (the patterns live in `dev/policy.toml`) |

Rules:

- **Every flag is answered in the task file** under "Test changes": the test, the flag, the reason, the criterion. An unanswered flag fails the check. An answered flag does not pass silently: it is copied into the review file and the reviewer rules on it (section 11).
- **Inside an open failure chain** the comparison is also made against the commit that the chain's original failed run checked. Any test changed since then is flagged "during repair", the task's own new tests included. The diagnosis must show why the test, and not the code, was wrong. A repair never removes or disables a test. A change to the test whose failure opened the chain is named first in the review verdict, so that the owner sees it before merging.
- The check is conservative: where it cannot tell whether a test was weakened, it reports a change.
- What counts as a test file, a skip marker, an expected-failure marker and an assertion is defined per language in `dev/policy.toml`.

The check sees the form of a test, not its meaning. It reports every change to an existing test, but it cannot judge whether a changed expectation is right, and it does not see a test weakened indirectly through a shared helper, a fixture or a stand-in. Those remain review and judgement (section 16).

## 10. Failure diagnosis and repair-attempt enforcement

### 10.1 Diagnosis before repair

A failed check requires a diagnosis file before any code change: symptom, evidence (run link, log excerpt), the verified cause and how it was verified, the single planned fix, any test the fix will change with the reason the test and not the code was wrong (section 9.3), and approaches already rejected. The file names the failed run that opened the chain and the run it responds to, and it is committed no later than the repair commit it justifies.

### 10.2 The ledger and who may write it

The ledger is the record of check runs, failure chains and repair attempts. It lives on the **`dev-ledger`** branch as `ledger/runs.jsonl`, outside every slice branch and keyed by **task ID**, not by branch, so it survives new chats, restarts, and abandoned or recreated branches.

**Checking a candidate and writing the ledger are separate workflows with separate rights:**

| Zone | Workflow | Its definition and scripts come from | Runs candidate code | Rights |
|---|---|---|---|---|
| Validation | `pr-checks.yml` | The candidate branch | Yes | Read-only token; no secrets; the token is not left where the code under test can use it |
| Ledger writing | `ledger.yml` | `main` only | Never | Permission to write repository contents, used only to add records to `dev-ledger` |
| Trusted verdict | `governance-guard.yml` | `main` only | Never | Read-only, plus permission to publish its verdict as a commit status |

Rules:

1. **No write permission and no secret ever reaches a job that runs candidate code.** Validation reports only through the outcome of its own jobs and an optional small results file.
2. **The two trusted workflows are started by GitHub's `workflow_run` event** after a validation run or a tier 2 run finishes. GitHub takes the definition of such a workflow from the default branch, so a candidate cannot change it. The ledger workflow runs first and the guard follows it, so the verdict reads a current ledger. **`pull_request_target` is not used.**
3. **The trusted workflows never check out, build, import or run anything from the candidate.** They use the scripts and policy on `main` and read the candidate only as data through GitHub's interface: run ID, commit, job results, changed paths, labels, commit messages and record files.
4. **That data is untrusted.** It is size-limited, parsed by the trusted script, never executed and never placed into a command line. Chain decisions rest only on facts GitHub records itself (which commit, which jobs passed or failed) and on the commit history; the results file only adds detail for the reader.
5. **A check run counts as evidence only if the governance set of the checked commit is identical to the one on `main`.** Then the definitions that ran were the trusted ones. Otherwise the run is recorded as run under unverified definitions and cannot make a task VERIFIED.
6. **Ledger updates are serialised.** One ledger job runs at a time (a single queued concurrency group; a running job is never cancelled). Each job records every finished run that is not yet in the ledger, following the commit order of the branch and not the order in which runs happened to finish, so a cancelled, failed or reordered job loses nothing. The branch is only ever extended; if it moved in the meantime, the job reads it again and retries. No forced update.
7. **No stored secrets.** The only credentials are the per-job tokens GitHub issues. GitHub cannot narrow the ledger job's write permission to one branch; the trusted script writes only to `dev-ledger`, and `main` is protected against direct pushes.

**Records.** One record per finished check run: sequence number, hash of the previous record, run ID, change, slice, task, checked commit, whether it counts as evidence, the result of each required check, the failing test identifiers and a failure signature. One record per repair attempt (section 10.4), and one per chain event: opened, closed green, closed flaky, blocked, unblocked.

**Tamper-evident, not immutable and not tamper-proof.** By design only the ledger workflow writes the ledger. But anyone with push rights to the repository, including the assistant acting with the owner's stored credential, can push to `dev-ledger`, and the owner can lift its protection. What makes such a change detectable:

- each record carries the hash of the previous one, so an edited or removed record breaks the chain;
- each record names a GitHub run ID that can be compared with GitHub's own run history;
- GitHub's activity view lists every push to the branch with the account that made it;
- the branch is protected against forced updates and deletion.

Detection needs someone to compare. The guard verifies the hash chain on every run; the comparison with GitHub's run history is part of the milestone gate.

### 10.3 What counts as the same failure

Counting is based on **observed state, not on labels or assigned IDs**:

1. A **failure chain** opens when a task's branch goes from green to red. The run that turned it red is the chain's **original failed run**.
2. While a chain is open, **every commit that changes code or tests counts as one repair attempt**, whatever it is called and whether it is pushed alone or together with others. If it is unclear whether a commit changes code or tests, it counts.
3. A failure that first appears on a repair attempt **belongs to the same chain**, even if a different test fails. A new signature does not open a new chain.
4. A chain closes only when the task's required checks are green again, on a run that counts as evidence.
5. A **genuinely new failure** is one that appears when the task was green, or belongs to a different task.
6. A re-run with no code change that passes closes the chain as *flaky*; it consumes no attempt but is recorded, and a test that is flaky twice becomes its own task.
7. Grouping is deliberately conservative: treating two failures as one is acceptable; treating one failure as new is not.
8. An expected baseline failure inside the behavioural-evidence job (section 9.2) is not a red result and opens no chain. A failure of that job, or of the test-integrity check (section 9.3), is a red result like any other.

### 10.4 Recording attempts and the limit

- **One attempt, one commit.** A repair attempt is a single commit holding the fix and any test changes that belong to it, pushed before the next attempt begins.
- **Test changes in a repair are flagged.** A repair commit that changes a test is marked "during repair" by the test-integrity check and must be justified in the diagnosis; a repair never removes or disables a test (section 9.3).
- **Each attempt is linked.** A repair commit carries the trailers `Chain:`, `Attempt:`, `Failed-Run:` (the chain's original failed run) and `Diagnosis:` (the path of its diagnosis file). For each attempt the ledger records the chain and attempt number, the repair commit, the original failed run, the diagnosis file with its content hash, and the run that checked the attempt with its result. The ledger derives the chain, the attempt number and the original failed run from its own records; the trailers must agree with them.
- **A missing or wrong link does not hide an attempt.** A code-changing commit in an open chain without valid links still counts, and the slice cannot merge until a record-only commit supplies the diagnosis and the link in the task's attempt log. The ledger marks such an attempt as linked late.
- **Three repair attempts per chain** (`repair_attempt_limit` in `dev/policy.toml`).
- **When the third attempt has failed,** the only commit the validator accepts on that task changes no code or tests and sets the task to BLOCKED with links to its evidence. Any further code-changing commit is rejected as beyond the limit, and a green result reached by such a commit does not close the chain.
- **BLOCKED is a stop state, never a pass state.** Accepting the BLOCKED record means only that it is not counted as another attempt. It changes no code, so the failed checks stay failed and the implementation stays unverified. The trusted verdict refuses the merge of any slice that contains a blocked task, an open chain or an attempt beyond the limit, whatever the other checks show, and it reads this from the ledger, not from the status written in the branch.
- **A slice containing blocked work cannot be merged.** Verified tasks of such a slice reach `main` only through a re-planned slice (section 5) that does not contain the blocked task's changes.
- The chain is closed as *blocked* in the ledger. A new branch does not reset it.
- **Only the owner unblocks,** through an unblock record on `main` (a governance path) stating the new approach. It opens a new chain generation; the old history stays.
- A BLOCKED task cannot be cancelled or replaced by a new task without that record.

### 10.5 What the limit cannot see

GitHub's machines observe only what is committed and pushed. The limit is therefore **mechanically enforceable only for recorded, pushed work.**

- Experiments tried in a working copy and never pushed are invisible to CI and are not counted. The same holds for several experiments squashed into one commit before pushing.
- What limits this in practice is the owner's standing rule that nothing is built or tested on his PC: a repair can only be checked by pushing it. That is a working rule, not a mechanical barrier.
- The developer role requires each attempt to be committed and pushed before the next begins, and the reviewer compares the attempt log with the commit history. Both are discipline.
- Re-creating the same work under a new task with different tests cannot be blocked mechanically. It is visible in the plan history, and the reviewer checks for it.

## 11. Independent review

- One review per slice, in a fresh chat, read-only, before the pull request is offered for merge.
- Inputs: the slice and task files, the change against `main`, the governing sections, the check results and the ledger entries, including the behavioural-evidence and test-integrity results, the design's assumptions table and any origin record.
- Checklist: delivers the agreed outcome; nothing outside scope; each acceptance criterion is proven by a test at the right boundary; no boundary or interface violated; repair history is complete and linked (every attempt has its original failed run and diagnosis; the attempt log matches the commit history); no governance path touched; each behaviour test really proves its criterion and each task's class fits what the task changed; every test-integrity flag is ruled on; the technical assumptions still hold for the reviewed commit; reused code agrees with its origin record.
- Verdict: **approved**, **needs revision** or **blocked**, written to `reviews/S-NN.md` in its own commit. A second AI or the owner may review the public pull request in addition.

**Findings are falsifiable and carry their evidence.**

- **One finding, one claim.** Each finding has: an ID (`RF-1`, ...); its location as `path::symbol`, or path and line, at the reviewed commit; the claim, stated so that it can be shown true or false; the quoted code or check result it rests on; the failure scenario (which input or state leads to which wrong result); the kind of evidence (`read`, `run` or `judgement`); and its weight (`must fix`, `should fix`, `note`). A suggested fix, if any, is kept apart from the claim.
- **Proof required.** A structural claim (a missing check, no test for a criterion, a boundary or scope violation, a broken rule of `AGENTS.md`) is confirmed by a cited read. A behavioural claim (a wrong result, a regression, a wrong state) needs a run: a check result that already exists, or a reproduction test. A read alone confirms a behavioural claim only when the cited lines decide it completely.
- **Reproduction.** The reviewer is read-only and nothing runs on the owner's PC. The reviewer therefore specifies the reproduction (input, expected result, predicted result) and the finding stays `unconfirmed`. The developer pushes the reproduction test on its own. If it fails, the finding is confirmed: that run opens a failure chain on the task (section 10.3) and the fix is a repair with its diagnosis. If it passes, the finding is rejected with that run as its evidence, and the test stays.
- **`unconfirmed` is not `rejected`.** A finding is rejected only by evidence of equal strength: a run of the exact scenario that passes, or a cited guard that makes the scenario impossible. A reproduction that could not be built leaves the finding unconfirmed.
- **Opinion is labelled.** A view on design or readability is `judgement`. It is `must fix` only when a named rule requires it: an architecture section, a module `SPEC.md` or `AGENTS.md`.
- **Verdict rule.** `approved` requires that no `must fix` finding is open and that no unconfirmed finding would be `must fix` if true. Otherwise the verdict is `needs revision`. In the next round every finding gets its state with evidence: fixed (commit and test), rejected (the evidence), or accepted by the owner (his note).

## 12. Governance protection

**Governance set:** `docs/architecture/**`, `AGENTS.md`, `dev/WORKFLOW.md`, `dev/policy.toml`, `dev/context-map.toml`, `dev/roles/**`, `dev/templates/**`, `tools/devflow.py`, `tests/workflow/**`, `.github/**`, the test-tier assignments, unblock records and the `dev-ledger` branch.

Rules:

1. **An implementation slice may not touch the governance set.** The guard fails any slice pull request that does.
2. **Governance changes travel alone:** a separate pull request containing only governance paths plus a decision record explaining what changes and why.
3. **Judged by trusted rules from `main`.** The guard's workflow definition, the validator script and the policy file it applies are always the versions on `main`. GitHub starts the guard through an event that takes the definition from the default branch (section 10.2), and the guard never checks out or runs anything from the pull request. A change to the guard, the validator, the policy or any workflow therefore takes no part in judging itself.
4. **A governance change is not validated by its own definitions.** GitHub runs the ordinary pull-request checks with the workflow files of the pull request, so on a governance change they run under the candidate's own definitions. They remain required and must be green, but they are evidence for the owner, not the verdict. The trusted verdict for a governance change is: only governance paths changed, a decision record is included, and the owner's approval label was applied after the latest commit.
5. **Explicit human approval.** The owner applies the approval label in GitHub and performs the merge. A label applied before the latest commit does not count.
6. **Required status checks are preserved.** The tier 1 checks and the guard's verdict are named in the branch protection of `main`. A pull request that removes or renames one leaves it unreported, which blocks the merge. The list of required checks is a repository setting that only the owner changes.
7. **A merged governance change applies to everything after it.** Open slice branches must take `main` in before their checks count as evidence (section 10.2).
8. Limits, tier assignments, the test-file patterns and the per-runner rules of sections 9.2 and 9.3 live in `dev/policy.toml`, which is itself in the governance set.
9. **Removing or disabling an existing test is a governance change** (sections 9 and 9.3), although test files are not in the governance set. It travels in its own pull request, which contains only that removal and its decision record, and the trusted verdict requires the owner's approval label as for any other governance change.

## 13. Git, checkpoints and recovery

- One direct push creates `main` (the root commit). It is the only direct push ever. After it `main` accepts only pull requests with green required checks, merged by the owner.
- **Merge commits only.** Squash merging and rebase merging are switched off, and "Require linear history" is not enabled, because it would force squash or rebase merges.
- Verified checkpoints: every merge on `main` once tier 2 has passed on it; milestone tags after tier 3.
- **Never:** hard reset, forced push, deleting an unmerged branch, rewriting `main`.
- Undo is a revert pull request; recovery from a checkpoint is a new branch from the tag. Reverted work returns on a new branch that re-applies it (section 9.1).
- **While `main` is red:** the only work is its repair or revert (section 9.1).
- **Session end:** commit, push with up to three tries, confirm that GitHub holds the commit, and only then delete the temporary copy.
- **If the push fails:** the temporary copy is kept, its location and the unpushed commit are written to `SESSION_NOTES.md`, and work stops.

## 14. Session procedures

Every chat follows the owner's rule 7 (quoted in section 7), his rule 8 and his chat protocol. Rule 8 and the chat protocol are quoted here word for word (owner, 2026-12-12). In the quotations "Fable" is the assistant, and "below" and "this file" mean `SESSION_NOTES.md`.

> 8. FULL HANDOFF, NOT ONE LINE (owner, 2026-12-12). Every chat ends with a complete starting instruction for the next chat: what to read and in which order, where the work stands, the job of that chat, its limits, and rule 7. The latest one is kept under "Next step" below.

```
CHAT PROTOCOL (owner, 2026-12-12; the same in every chat)
START of a chat. Fable settles first and answers in this form, then waits:
  1. Where the work stands (two or three lines).
  2. What this chat will do (the tasks, in order).
  3. What is needed from the owner (approvals, browser actions, questions).
  Nothing is changed before the owner's "start".
DURING a chat. Before each new task: what will be done and which files it
  touches, then wait for the owner's go. After each task: the result, the
  evidence, and what comes next.
END of a chat. Fable says when, and closes in this form:
  1. Done in this chat, with evidence (commits, links, files).
  2. Not done or still open.
  3. What the owner must do in the browser, if anything.
  4. Confirmation that this file was updated.
  5. The complete starting instruction for the next chat (rule 8).
  6. The sentence: "This chat is finished. Please close it."
A chat ends when: its job is done; a slice waits for review or merge; the
  chat has become long; work is blocked on an owner decision; or the owner
  stops for the day. The owner never has to guess: Fable says it.
```

**Start (every chat):**

1. The owner gives the complete starting instruction handed over by the previous chat (rule 8). "PCBStudio session start" alone remains the fallback if that instruction is lost.
2. Read `SESSION_NOTES.md` and what the starting instruction names. If the notes record unpushed work, resolving it is the first thing proposed.
3. Settle in the form of the chat protocol, then wait for the owner's explicit permission (rule 7). Nothing is changed before it.
4. Make the temporary copy (with retries); read `AGENTS.md`.
5. Run `devflow.py status`: state of `main`, slice in progress, blocked tasks, next ready task. If `main` is red, restoring it is the session's only work (section 9.1).
6. Run `devflow.py brief <task>` and read only what it lists: the task and slice files, the cited architecture sections, the module specs, the technical assumptions the task relies on, earlier diagnosis files.
7. Work as agreed. Before each new task or slice, settle and wait again (rule 7).

**End:** update the task file (status, evidence links), push and confirm (section 13), update `SESSION_NOTES.md` with the state of the work and the complete starting instruction for the next chat (rule 8), delete the temporary copy, and close in the form of the chat protocol.

**A new feature request** goes to the planner pass (section 7) before any code.

## 15. Templates

**Proposal**
```
Change: <id>   Title:   Size: small | medium | large
Outcome (observable):
Out of scope:
Governing architecture sections:
Questions for the owner (product only):
Owner confirmation: <date>
```

**Design**
```
Approach:
Modules and interfaces touched:
Data and state:
Failure modes:
Test strategy by tier:
Technical assumptions:  (section 7.1; one row each, or "none")
                         ID | assumption | kind | holds / conflicts / unknown | source | relied on by
Reused code and origin: (section 8.1; one row per piece, or "none")
                         piece | source repository and commit | paths and symbols |
                         licence and date checked | copied unchanged / adapted / idea only |
                         SHA-256 of each file | receiving module
                         Deliberate differences from the original, each with its test:
                         Findings: ID | what happens | what was expected and why | effect | evidence
Open risks:
```

**Slice**
```
id: S-NN   change:   status:   branch: slice/<change>-S-NN
type: normal | main repair (failing tier 2 run: )
Independently verifiable result:
Tasks in order:
Blocked tasks: none     (required before review and merge)
Implemented (commit):   Checks passed (run link):   Accepted (merge commit, tier 2 run):
```

**Task**
```
id: T-NNN   slice:   status:   depends_on: []
arch_refs: []   allowed_paths: []
class: behaviour-change | refactor | characterization | docs-only
Outcome:
Out of scope:
Acceptance criteria:    (numbered AC1, AC2, ...)
Behaviour tests:        (class behaviour-change: test id, criterion it proves, expected
                         baseline failure: assertion | missing <name> | raises <error>)
Test changes:           (every flag of section 9.3: test, flag, reason, criterion or
                         finding; otherwise "none")
Verification commands and tier:
Attempt log:            (chain, attempt, repair commit, original failed run,
                         diagnosis file, checking run, result)
Rejected approaches:
Evidence:               implemented / checks passed / accepted
```

**Diagnosis**
```
Task:   Chain:   Attempt: n of 3
Original failed run (opened the chain):
Run this attempt responds to:
Symptom:
Evidence (run link, excerpt):
Verified cause and how it was verified:
Planned fix (one):
Tests this attempt changes (none, or which test and why the test was wrong):
Repair commit:
Result (checking run, outcome):
```

**Review**
```
Slice:   Reviewed commit:   Reviewer context: fresh chat, read-only
Checklist results:
Test-integrity flags:   (flag, the task's reason, ruling: justified | finding RF-n)
Findings, one entry each:
  RF-n   weight: must fix | should fix | note   kind: read | run | judgement
         location (path::symbol at the reviewed commit):
         claim (one statement that can be shown true or false):
         evidence (quoted code, or check run):
         failure scenario (input or state -> wrong result):
         state: confirmed | unconfirmed | rejected | fixed | accepted by owner
Verdict: approved | needs revision | blocked
```

**Decision / unblock record**
```
DR-NNNN   Type: governance change | architecture change | unblock
What changes and why:
Affected controls or tasks:
New approach (for an unblock):
Owner approval: <date, label applied>
```

## 16. Enforcement boundaries

Nothing here is tamper-proof. The assistant pushes with the owner's own rights (section 1), so the controls guard against mistakes and silent drift and make circumvention visible; they do not make it impossible. The table states what each control really does.

| Control | Enforced by | Real boundary |
|---|---|---|
| Green-only merges to `main` | GitHub branch protection with required checks, applied to administrators as well | The owner can change repository settings. The assistant holds the owner's stored git credential; using it for anything but git transfer is forbidden by rule, not blocked by a mechanism. |
| Required status checks | Named in the branch protection; an unreported check blocks the merge | GitHub matches checks by name, and anyone with write access can set a commit status. A candidate that altered workflow files could publish a look-alike result. Such a candidate has changed `.github/**`: the trusted guard reports it and the owner sees it in the file list before merging. Not prevented mechanically. |
| No write rights for code under test | Separate workflows: read-only validation; ledger writing and verdict only from `main`'s definitions, never checking out the candidate | GitHub does not stop a branch in the same repository from rewriting a workflow file to ask for more rights; whoever can push such a branch already has write access. It is caught as a governance violation, not prevented. |
| Scope guard, dependency order, record validity | `main`'s validator in the trusted verdict | Only as correct as the script and the record files it reads. A task's allowed paths can be widened by a visible edit. |
| Three-attempt limit | Per-commit counting from the ledger; trusted verdict | **Mechanical only for recorded, pushed commits.** Unpushed experiments and attempts squashed before pushing are invisible (section 10.5). Re-creating the same work under a new task cannot be blocked, only seen. |
| Blocked work never merges | Trusted verdict, read from the ledger | Depends on an intact ledger and on the verdict staying a required check. |
| Ledger integrity | Hash chain; run IDs comparable with GitHub's run history; GitHub's list of pushes; no forced updates or deletion of the branch | **Tamper-evident, not immutable and not tamper-proof.** Anyone with push rights can add records and the owner can lift the protection. This can be found, not prevented, and only when someone compares. GitHub documents limiting who may push to a branch for organisation-owned repositories only. |
| Governance protection | Trusted guard from `main`; required checks by name; the owner's label after the latest commit; the owner's merge | Check results on a governance change come from the candidate's own definitions and are evidence only. If the owner approves without reading, the control is void. If the assistant is ever given `gh` or a token for GitHub's programming interface, "cannot label or merge" weakens and must be revisited. |
| Post-merge failures | Tier 2; the trusted verdict refuses merges while `main` is not green | **Detection after the merge, not prevention.** One bad merge can reach `main` before the line stops. Not starting other work is discipline. |
| Independent review | Fresh chat, read-only | Same assistant, so limited independence. |
| Diagnosis before repair | The diagnosis file must exist, be linked and precede the repair commit | Existence and order are checked; the quality of a root-cause analysis is engineering judgement. |
| Behavioural test evidence | A tier 1 job replays the declared tests on the task's baseline and compares each failure with the one the task file predicted; GREEN comes from the ordinary test run | Shows that each declared test fails without the task's code and passes with it. It does not show that the tests cover the criterion or that the assertions are strong: RED by a missing name shows only that the test depends on the new code. A behaviour change labelled `refactor` or `docs-only` escapes RED unless the changed paths contradict the label; otherwise the reviewer must catch it. The classification rests on the per-runner mapping, which is untested until Stage 0. |
| Test integrity | Static comparison of each task's tests with its baseline; an unanswered flag fails tier 1; removal and disabling are governance changes | Sees form, not meaning. Every change to an existing test is reported, but whether a changed expectation is right is the reviewer's ruling and the owner's merge. Weakening through a shared helper, fixture or stand-in can go unseen. A language without patterns in the policy is not covered. |
| Origin of reused code | Validator: complete origin record for every `Origin:` trailer, hashes of unchanged copies, paths touched by a `characterization` task | That the recorded hash equals the source, that the licence was read correctly and that the tests pin the behaviour that matters are reviewer checks and judgement. Code copied without declaring it cannot be detected by a script. |
| Technical assumptions | Design template; an investigation task in `depends_on` holds dependent tasks back through the READY rule | Presence, verdict and source of each row can be checked. Whether a row is true, and whether every assumption was listed, is judgement and review. |
| Falsifiable review findings | Review template and verdict rule | Followed by discipline and read by the owner; no script judges a finding. Same assistant in a fresh chat, so limited independence. |
| Windows-only CI | Policy | Problems specific to Linux or macOS go undetected until those systems are added. |
| GitHub's behaviour | GitHub's documentation, read 2026-12-11 | Not yet tested in a repository, and GitHub can change it. Stage 0 confirms each item (section 18). |

## 17. Expected benefits and limits

| Problem | Mechanism | Effect |
|---|---|---|
| Owner's planning workload | Planner pass; approvals limited to outcome, plan, merges, governance, unblocks | Reduced; product decisions stay with the owner |
| Repeated explanations and context loss | Task files, brief, ledger | Prevented for what is written down |
| Unrelated edits | Scope guard in the trusted verdict | Prevented mechanically within the script's limits |
| Speculative fixes | Diagnosis first; per-commit limit counted from the ledger | The count is enforced for recorded, pushed work; analysis quality is judgement |
| Failed work slipping in | BLOCKED is never mergeable; the verdict reads the ledger | Prevented within the boundaries of section 16 |
| Integration failures | Tier 1 on dependents before the merge; tier 2 after every merge | Detected: partly before the merge, the rest after it, and then the line stops |
| Forgotten dependencies | READY rule | Prevented mechanically |
| Unverified commits | Protected `main`, required checks, trusted verdict | Prevented for what tier 1 covers |
| Silently weakened controls | Governance protection judged from `main`; the owner's label and merge | Blocked for slices; a governance change needs explicit approval |
| Duplicated or unfinished work | Computed status; converge pass | Detected |
| Review and merge overhead | One pull request per slice, not per task | Reduced |
| Tests that cannot fail | Baseline replay with a predicted failure (section 9.2) | Prevented for declared behaviour tests, within the limits of section 16 |
| Tests removed, disabled or weakened to get a green result | Test-integrity check; removal and disabling are governance changes (section 9.3) | Removal and disabling blocked for slices; every other change to an existing test is made visible and ruled on |
| Reused code of unknown origin or unknown behaviour | Origin record, characterization tests before cleaning, findings recorded and not fixed (section 8.1) | Origin recorded and partly checked; behaviour pinned for the chosen reference inputs |
| Plans built on a wrong belief about existing code | Technical assumptions checked before decomposition (section 7.1) | Detected for what is listed |
| Review remarks that cannot be acted on | Falsifiable findings with evidence and a proof bar (section 11) | Reduced; an unproven behavioural claim stays visible as unconfirmed |

## 18. Resources and Stage 0 setup

- **Local:** git, the Python already installed, a temporary copy of tens of megabytes, no background programs. The script runs for about a second.
- **GitHub:** a public repository with Actions on GitHub's standard Windows machines.
- **Language:** documentation is written in English.
- **Development-workflow scripts:** Python 3.11 or later, standard library only; policy files are TOML. This applies to development-workflow scripts only. No application language or stack is selected, and none may be selected in Stage 0.
- **AI:** no paid AI subscription is required.
- **Eligibility:** GitHub's documentation (read 2026-12-12) says that protected branches are available in public repositories with GitHub Free. Whether this repository and account may use what the workflow relies on (standard hosted machines at no cost, protected branches, required checks) is verified on the repository itself before the workflow relies on it. Documentation alone is not proof.

**Cost assumption** (GitHub's billing documentation, read 2026-12-11; prices and allowances are GitHub's and can change):

- Standard GitHub-hosted machines are **free for public repositories** and do not draw on any plan allowance. `PCB-STUDIO` is planned as a public repository, so all four tiers are expected to cost nothing.
- Larger machines are billed even in public repositories. The workflow does not use them.
- **A private repository would be different:** its usage draws on the monthly allowance of the account's plan. For GitHub Free that is 12 USD of machine time per month and 500 MB of artifact storage (caches have a separate allowance of 10 GB per repository). A standard Windows machine is priced at 0.010 USD per minute, so the allowance covers about 1,200 Windows minutes a month (calculated: 12 / 0.010), with each job rounded up to a whole minute. Beyond the allowance GitHub charges for the extra usage unless a budget is set to stop it.
- If the repository's visibility is ever changed, this assumption must be checked again first.

Items in the lists below that belong to a deferred part (section 20) are done and confirmed when that part is built. The Stage 0 plan names the items Stage 0 itself covers.

**To do at Stage 0 (not now):**

- create the files of section 4;
- set the git identity for commits: the name `emmomin2007-ops` and the account's GitHub noreply address, as the owner confirms it from his settings page; his private address is never used;
- set the merge methods: merge commits on, squash merging off, rebase merging off;
- protect `main` in two steps. First: pull requests only; no bypass (rules applied to administrators as well); no forced pushes, no deletion; "Require linear history" not enabled. Second, once the checks have reported: required checks (the tier 1 checks and the guard's verdict, with GitHub Actions as their source; each must have reported once before GitHub offers it for selection); branch up to date before merging;
- protect `dev-ledger` against forced pushes and deletion;
- set the default workflow token to read-only and do not allow workflows to create or approve pull requests;
- create the approval label;
- define in `dev/policy.toml` the test-file patterns, the markers and assertions that the test-integrity check recognises, and the mapping of the test runner's report to the failure kinds of section 9.2; write the behaviour-test convention of section 9.2 into `AGENTS.md`.

**To confirm at Stage 0** (documented by GitHub, not yet tested here):

1. a workflow started by `workflow_run` runs the definition on `main` after checks on slice branches and pull requests, including pull requests that changed workflow files;
2. its verdict, published as a commit status on the head commit, satisfies a required check, and an unreported required check blocks the merge;
3. how GitHub treats two results with the same name, and that the required status can be tied to GitHub Actions as its source;
4. the ledger job's token can extend `dev-ledger` while forced updates and deletion stay blocked, and such a push starts no further workflow run;
5. queued concurrency behaves as documented;
6. the guard can read who applied a label and when;
7. whether ledger commits created through GitHub's interface carry GitHub's verified signature, which would add to the tamper evidence;
8. that failure details can be read without a login (fallback: CI publishes a report file, as in the PCBSim port).

**Also to confirm at Stage 0** (introduced by revision 3; designed, not yet tested):

1. that the test runner in use reports, for every test, whether it failed in its own body and with which error, so that section 9.2 can tell the predicted failure from a collection, set-up or environment error;
2. that the baseline replay (a second working copy at an earlier commit with the task's test files placed on it) runs within tier 1 on GitHub's Windows machines in acceptable time;
3. that the test-integrity patterns flag a removed, skipped and assertion-free test in a trial slice and stay silent on an unchanged one.

GitHub's documentation also describes a default policy that blocks `pull_request_target` in public repositories, with enforcement dated 2 December 2026. This design does not use that event, so no exception is needed.

**Sources** (GitHub documentation, read 2026-12-11):

- Billing: <https://docs.github.com/en/billing/concepts/product-billing/github-actions>, <https://docs.github.com/en/billing/reference/product-usage-included>, <https://docs.github.com/en/billing/reference/actions-runner-pricing>
- Workflow events (`pull_request`, `pull_request_target`, `workflow_run`): <https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows>
- Risks of `pull_request_target` and its default policy: <https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target>
- Untrusted code and privilege separation: <https://docs.github.com/en/actions/reference/security/secure-use>
- Concurrency and queuing: <https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency>
- Workflow token: <https://docs.github.com/en/actions/concepts/security/github_token>
- Required status checks: <https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks>
- Protected branches: <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches>
- Signatures on commits made by bots: <https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification>
- Activity view: <https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/using-the-activity-view-to-see-changes-to-a-repository>

**Source for revision 3** (read 2026-12-12; concepts only, see section 2): <https://github.com/Jeffallan/claude-skills> at commit `06f89ecb6b66044e720cc2d8c082546ee1c1e038` (MIT).

**Optional later:** the free `gh` tool would let the assistant open pull requests; see the boundary in section 16 before adding it.

## 19. Relation to the architecture document

`PCBStudio_FOUNDATIONAL_ARCHITECTURE_v1.md` was aligned on 2026-12-11 with the Windows-only initial CI policy of this specification. Its three references to GitHub's Windows, Linux and Mac machines (working rule 2 in section 1; the rules for every stage and the Stage 0 result in section 15) now name GitHub's Windows machines, with other systems added when cross-platform support becomes an actual requirement. The product's platform direction is unchanged, and no frozen architectural decision is affected.

Revision 3 (2026-12-12) changes no architectural decision and the architecture document was not edited. Section 8.1 turns the reuse rule (architecture section 1, row 9, and the owner's reuse rules of 2026-12-11) into a procedure. The confirmation of that row remains open exactly as before. The question whether PCBSim's core arrives as one block was decided by the owner on 2026-12-12 (Stage 0 decision 3, section 8.1).

## 20. Light adoption in Stage 0

Sections 1 to 19 describe the complete workflow. Stage 0 adopts it in a light form, decided and bounded by the owner on 2026-12-12. This section records that form. It cancels no rule: all approved rules stay in force from day one.

**What Stage 0 builds.** Stage 0 is repository foundation only. Stage 0 builds only: repository setup, protected `main`, the repository-validation checks and task files; then the PCBSim audit and import, last. Stage 0 creates no role files, no template folder, no policy file, no context map, no index and no script; each would need its own task and the owner's go.

**What is deferred, in the owner's words.** "The elaborate ledger, the automated tamper guard and the advanced workflow infrastructure are DEFERRED until the first vertical slice has shown that they are needed." Only these are deferred.

**The owner's conditions, in his words:**

- "Approved governance and engineering rules are NOT cancelled."
- "The three-repair-attempt limit applies from day one."
- "Until automated enforcement exists, attempts and evidence are recorded in the task file or the pull request."
- "A light Stage 0 is NOT permission to discard approved safeguards."

**The three-attempt rule.** Sections 10.3 to 10.5 stay whole. Quoted here from them, word for word: section 10.3 in full, the three bullets of section 10.4 that define the attempt and the limit, and the opening of section 10.5.

> **10.3 What counts as the same failure**
>
> Counting is based on **observed state, not on labels or assigned IDs**:
>
> 1. A **failure chain** opens when a task's branch goes from green to red. The run that turned it red is the chain's **original failed run**.
> 2. While a chain is open, **every commit that changes code or tests counts as one repair attempt**, whatever it is called and whether it is pushed alone or together with others. If it is unclear whether a commit changes code or tests, it counts.
> 3. A failure that first appears on a repair attempt **belongs to the same chain**, even if a different test fails. A new signature does not open a new chain.
> 4. A chain closes only when the task's required checks are green again, on a run that counts as evidence.
> 5. A **genuinely new failure** is one that appears when the task was green, or belongs to a different task.
> 6. A re-run with no code change that passes closes the chain as *flaky*; it consumes no attempt but is recorded, and a test that is flaky twice becomes its own task.
> 7. Grouping is deliberately conservative: treating two failures as one is acceptable; treating one failure as new is not.
> 8. An expected baseline failure inside the behavioural-evidence job (section 9.2) is not a red result and opens no chain. A failure of that job, or of the test-integrity check (section 9.3), is a red result like any other.
>
> **10.4 Recording attempts and the limit**
>
> - **One attempt, one commit.** A repair attempt is a single commit holding the fix and any test changes that belong to it, pushed before the next attempt begins.
> - **Three repair attempts per chain** (`repair_attempt_limit` in `dev/policy.toml`).
> - **When the third attempt has failed,** the only commit the validator accepts on that task changes no code or tests and sets the task to BLOCKED with links to its evidence. Any further code-changing commit is rejected as beyond the limit, and a green result reached by such a commit does not close the chain.
>
> **10.5 What the limit cannot see**
>
> GitHub's machines observe only what is committed and pushed. The limit is therefore **mechanically enforceable only for recorded, pushed work.**
>
> - Experiments tried in a working copy and never pushed are invisible to CI and are not counted. The same holds for several experiments squashed into one commit before pushing.

The limit of three applies from day one, although the policy file named in the quotation is not created in Stage 0.

**Evidence, in the owner's words:**

- Workflow sections 9.2, 9.3 and 10 keep their rule text.
- The expected baseline RED is evidence: not a red result, no chain, no repair attempt.
- Manual, reproducible baseline RED and post-implementation GREEN evidence is accepted until automation is justified; a separate automated replay tool is not a prerequisite for behaviour-changing work; no intentionally failing intermediate commit has to be pushed in a pull request.
- Test-first and test-integrity reviews are mandatory from day one.
- Until automated enforcement exists, attempts and evidence are recorded in the task file or the pull request.

**Parts that are not built yet.** Where a section of this specification relies on a part that is not built yet (the ledger, the guard, the script, the policy file, the automated replay), the step is done by hand and recorded in the task file or the pull request. The rule itself stays in force.

**Stage 0's checks.** Stage 0's Windows checks are repository/workflow validation and, after the import, PCBSim reference-integrity checks. They are never described as application build or test results.

**Application bootstrap criterion: deferred (decision record DR-0002).** The architecture's Stage 0 exit condition "Empty app builds and its tests run on GitHub's Windows machines." is recorded as deferred (not met, not passed) until the first implementation slice selects the application stack and creates a real package with tests. `src/pcbstudio/` and `tests/` get one placeholder note each: no code, no build file, no test framework, no dependency. They are placeholders, not a buildable application. The Stage 0 report states repository-foundation completion and the deferred application bootstrap criterion separately. No application build or test criterion is ever claimed as passed when none was run.

**Stage 0 pull requests and section 12.** Stage 0 sets up the governance set itself. Its pull requests therefore carry governance files together with the other Stage 0 files; each needs the owner's approval label, applied after the latest commit, and his merge. From the first implementation slice on, section 12 applies as written.
