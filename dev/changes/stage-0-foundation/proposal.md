# Stage 0, repository foundation: proposal

```
Change: stage-0-foundation   Title: Stage 0, repository foundation   Size: large
```

Written on 2026-12-12 in Task 2, which is step 2 of the locked Stage 0 sequence.
This plan follows the locked sequence. It adds, drops and reorders no step.
Approving this plan is not permission to carry it out. Every task starts only on
the owner's explicit "start" (rule 7).

## Outcome (observable)

At the end of Stage 0 the public repository `emmomin2007-ops/PCB-STUDIO` shows:

- **O1.** `main` exists. It was created by one direct push of one commit that
  holds only `README.md` with the owner's licence statement. (Step 4.)
- **O2.** Every commit of ours carries the name `emmomin2007-ops` and the
  account's noreply address. The owner's private address is in none of them.
  (Steps 3 and 4.)
- **O3.** Repository settings: merge commits only; read-only workflow token;
  workflows cannot create or approve pull requests; `main` protected in two
  steps; the label `owner-approved` exists. (Steps 5 and 8.)
- **O4.** `AGENTS.md`, the frozen architecture, workflow revision 4, DR-0001,
  DR-0002, DR-0003, `THIRD_PARTY_NOTICES.md` and this plan are on `main` at their
  repository paths. The four accepted documents are byte-identical to the
  accepted local files. (Step 6.)
- **O5.** One Windows job checks every push to a slice branch, every pull
  request, and `main` after every merge. The two placeholder notes exist.
  (Step 7.)
- **O6.** Protection is proven: a direct push is refused; a pull request with a
  failing check cannot merge; only "Create a merge commit" is offered. (Step 9.)
- **O7.** The PCBSim audit record exists and was shown to the owner before any
  import. The supplementary licence documents of the components that PCBSim
  bundles and the corresponding source of its WebAssembly binary are in the
  repository, outside `reference/pcbsim/`, each component kept separate
  (owner's decisions of 2026-12-18). (Step 10.)
- **O8.** PCBSim is in `reference/pcbsim/` with its complete history,
  unchanged, pinned by the reference-integrity check. The licence inventory is
  started. The notices file carries PCBSim's entry. (Step 11.)
- **O9.** The Stage 0 report makes two separate statements: repository
  foundation complete, with evidence; application bootstrap criterion deferred,
  not run, not passed. (Step 12.)
- **O10.** The repository holds no application code, build file, test framework
  or dependency; no PCBStudio licence is selected; no file of a deferred part
  exists. (All steps.)

## Out of scope

- Any application language, stack, code, build file, test framework or
  dependency. None is selected and none may be selected in Stage 0.
- PCBStudio's own licence. No root `LICENSE` file. (DR-0001.)
- Role files, a template folder, a policy file, a context map, an index and any
  script. (Workflow section 20.)
- The ledger, the automated tamper guard and the advanced workflow
  infrastructure. (Deferred by the owner.)
- Any PCBSim work beyond the audit and the unchanged import: nothing of PCBSim
  is run, built, tested, cleaned or reused.
- Any change to the PCBSim fork, the Windows port or the master research
  document.
- Any edit of workflow revision 4, the architecture, DR-0001 or DR-0002.
- Linux and macOS machines.
- Any product feature.
- A merged pull request inside Stage 0 other than pull requests 1, 2 and 3
  and the governance pull request of DR-0004. Until the owner's decision of
  2026-12-19 this read: "A fourth merged pull request inside Stage 0."
- The archival of this change. It is the separate later change
  `stage-0-archive` (see the design).
- The session-efficiency redesign. It is a separate closing activity.

## Governing architecture sections

- The status table: frozen baseline, revision 2; the "Decision records" row.
- Section 1, rows 1, 2, 4, 5 and 9.
- Section 13, risk R7, in part superseded by DR-0001.
- Section 15: the rules for every stage, the Stage 0 row and the licence and
  distribution gate, in part superseded or deferred by DR-0001, DR-0002 and
  DR-0003.

Other governing texts:

- Workflow revision 4, all sections; section 20 for the light form of Stage 0.
- DR-0001 and DR-0002 (accepted). DR-0003 and DR-0004 (drafts, see below).
- The locked 12-step sequence and the owner's clarifications of 2026-12-12
  (`SESSION_NOTES.md`).
- The owner's decisions on this plan of 2026-12-12 (below).

## Questions for the owner (product only)

None. Stage 0 has no product content.

## Owner confirmation

- Outcome and exclusions: confirmed on 2026-12-12 with the explicit START for
  Task 2.
- Plan approval: approved by the owner on 2026-12-12, with one correction
  (finding CP-6 of the consistency pass), which is incorporated.
- The approval does not authorize Stage 0 execution, repository contact, the
  root commit, changes of browser settings or any later task. Each still
  needs its own explicit start.
- Plan change of 2026-12-18: see "Owner decisions of 2026-12-18 that change
  this plan" below. The owner approved its exact text before it was
  committed.
- Plan change of 2026-12-19: see "Owner decision of 2026-12-19 that changes
  this plan" below. The owner approved its exact text before it was
  committed.
- Plan change for step 11: see "Owner decisions of 2026-12-18 and 2026-12-20
  on the order inside step 11" below. The owner approved its exact text
  before it was committed.

## The locked sequence, word for word

Copied from `SESSION_NOTES.md`, "STAGE 0 FINAL LOCKED PLAN". Step 1 was Task 1.
Step 2 is this plan.

```
THE LOCKED 12-STEP SEQUENCE ([OWNER] = only the owner, in the browser)
One task at a time; settle and wait before each (rule 7). Before every
merge: the review pass in a fresh read-only chat, then the owner's approval
label and merge.
 1. DONE on 2026-12-12, accepted by the owner. Documents, local files
    only: TASK 1, details below; result in "TASK 1 RESULT".
 2. Stage 0 plan in the workflow's form (outcome and exclusions, short
    design with assumptions, slices, task files with acceptance criteria
    and checks), with the exact file list. The owner approves it once.
 3. [OWNER] Switch on "Keep my email addresses private" and send Fable the
    noreply address.
 4. Root commit pushed directly to `main`, the only direct push ever. First
    re-verify the remote; show the owner the exact README text before
    pushing. One README that says: PCBStudio is intended to be free and
    open-source; its own licence is not yet selected, so its files here are
    not yet open-source and no licence is granted for them; third-party
    material keeps its own licence and notices.
 5. [OWNER] Repository settings: merge commits on, squash off, rebase off,
    "Require linear history" not enabled; Actions token read-only, and
    Actions not allowed to create or approve pull requests; protect `main`,
    first step (pull request required, no bypass, no forced push, no
    deletion); create the approval label.
 6. Pull request 1, documents only: `AGENTS.md`, the frozen architecture,
    workflow revision 4, both decision records, the Stage 0 plan and task
    files. [OWNER] open, label, merge.
 7. Pull request 2, repository validation: one Windows job on every pull
    request and again on `main` after every merge, plus the two placeholder
    notes in `src/pcbstudio/` and `tests/`. No code, no build file, no test
    framework. [OWNER] open, label, merge when green.
 8. [OWNER] Protect `main`, second step: make the check required and
    require the branch to be up to date. Linear history stays off.
 9. Proof of protection: a direct push is refused; a pull request with a
    failing check cannot merge; only "Create a merge commit" is offered.
    [OWNER] look at the blocked merge box.
10. PCBSim audit record: its licence and those of what it bundles, its
    origin, the integrity method. Shown to the owner before any import.
11. Pull request 3, PCBSim import: complete history in its own subfolder,
    its licence file and notices inside it, the reference-integrity check
    added, the licence inventory started. [OWNER] open, label, merge.
12. Stage 0 report with two separate statements: repository foundation
    complete, with evidence; application bootstrap criterion deferred, not
    run, not passed.
Open after Stage 0, by the owner's decision only: PCBStudio's licence
(selected with the licences of PCBSim and the other planned components in
front of him); the application stack (selected by the first implementation
slice).
```

## How the locked steps map to this plan

| Step | Unit in this plan | Who acts |
|---|---|---|
| 1 | Done and accepted on 2026-12-12 (Task 1) | - |
| 2 | This plan | Assistant writes; owner approves once |
| 3 | Owner action OA-03 | Owner |
| 4 | Task T-040, no slice | Assistant; owner sees the README text first |
| 5 | Owner action OA-05 | Owner |
| 6 | Slice S-01: tasks T-061, T-062, T-063 | Assistant prepares; review chat; owner opens, labels, merges |
| 7 | Slice S-02: tasks T-071, T-072 | Assistant prepares; review chat; owner opens, labels, merges when green |
| 8 | Owner action OA-08 | Owner |
| 9 | Task T-090, no slice | Assistant and owner |
| 10 | Task T-100, first task of slice S-03, with the supplementary licence documents and the corresponding source; DR-0004 reaches `main` alone in a governance pull request | Assistant; shown to the owner before any import; for the governance pull request: review chat; owner opens, labels, merges |
| 11 | Slice S-03: tasks T-112, T-111, with the record of T-100 | Assistant prepares; review chat; owner opens, labels, merges |
| 12 | Task T-120, no slice | Assistant writes; owner accepts |

The first two digits of a task number are the step of the locked sequence.

## Outcome and task mapping

| Outcome | Covered by |
|---|---|
| O1 | T-040 |
| O2 | OA-03, T-040, and the trailer and identity criterion of every task |
| O3 | OA-05, OA-08, proven by T-090 |
| O4 | T-061, T-062, T-063 |
| O5 | T-071, T-072 |
| O6 | T-090 |
| O7 | T-100 |
| O8 | T-111, T-112 |
| O9 | T-120 |
| O10 | T-071, T-072 (the check), and the review pass of every slice |

## Owner actions

Only the owner can do these, in the browser. The chat of each step first reads
GitHub's documentation for the current names of the settings and gives the
owner the list click by click. The assistant changes no setting.

**OA-03 (step 3).** Switch on "Keep my email addresses private" and send the
noreply address shown on the settings page. Expected from the notes:
`365931684+emmomin2007-ops@users.noreply.github.com`. Recorded in T-040: the
address exactly as the owner sent it, and the date.

**OA-05 (step 5).** Before pull request 1 is opened:

1. Merge methods: merge commits on; squash merging off; rebase merging off.
2. Actions: default workflow token read-only; workflows not allowed to create
   or approve pull requests.
3. Protect `main`, first step: a pull request is required before merging;
   required approvals: none, because the owner works alone (GitHub's
   documentation calls approvals optional); "Do not allow bypassing the above
   settings" on; forced pushes not allowed; deletion not allowed; "Require
   linear history" not enabled.
4. Create the label `owner-approved`.

Recorded in the slice file of S-01: the owner's statement for each item with
its date, and what GitHub shows publicly about `main`.

**OA-08 (step 8).** After pull request 2 is merged and the job
`repository-validation-main` is green on that merge: make the check
`repository-validation` required, with GitHub Actions as its source, and
require the branch to be up to date before merging. "Require linear history"
stays off. Recorded in T-090.

**At every pull request (steps 6, 7, 10, 11).** Open it with the title and text the
chat provides. For pull requests 2 and 3, wait for the green run. After the
review verdict is committed, apply `owner-approved` after the latest commit.
For pull requests 2 and 3 the label change starts one more run; wait until it
is green. Then merge with "Create a merge commit". The governance pull request
of DR-0004 (step 10) is handled like pull request 2, except that its review
verdict is posted on it as a comment by the owner and recorded in T-100,
because the pull request holds only DR-0004.

## Owner decisions of 2026-12-12 that this plan applies

These are settled. They are not reopened.

1. The approval label is `owner-approved`.
2. Task classes: `behaviour-change` as the workflow's fallback for an unclear
   class for T-071, T-072, T-090 and T-111; `docs-only` for all other tasks.
   The fallback classification does not claim that product behaviour changes.
3. Workflow section 9.2 applies to tasks of implementation slices, not to
   Stage 0. No DR-0005.
4. T-090: the first run of the proof pull request is red and opens a failure
   chain. Exactly one repair attempt, A1, is authorized: diagnosis first, one
   commit that restores `tests/README.md`, rerun. If green, the chain closes and
   the proof pull request is closed unmerged. If red, stop and report. The
   exception of section 9.2 is not used.
5. Step 9 evidence: the unmerged proof pull request is the primary evidence.
   T-090 is updated with it in pull request 3.
6. Step 12: the report is written into T-120 at its local path. Its archival is
   the separate later change `stage-0-archive`, after Stage 0 acceptance and
   before implementation work, with its own explicit start.
7. DR-0003 is approved for drafting: the complete testing obligations of
   architecture section 15, Stage 0 deferral only.
8. DR-0004 is approved for drafting: the approved `windows-port` source is
   kept; commit identity and tree are verified at step 10; the private-address
   check before the import is mandatory.
9. `THIRD_PARTY_NOTICES.md` and T-063 are part of pull request 1, with the
   attribution evidence. The `claude-skills` discrepancy in workflow section 2
   stays visible as an unresolved future governance issue.
10. The review files required by workflow section 11 stay.
11. Two workflow files, `pr-checks.yml` and `main-checks.yml`, with equivalent
    inline commands and distinct job names. No script file.
12. `AGENTS.md` may map all decision records. The architecture status table is
    not edited.
13. The check that prevents an unintended root `LICENSE` file stays.
14. The session-efficiency redesign is separate and comes after Task 2.
15. Correction at plan approval (finding CP-6): `pr-checks.yml` carries the
    triggers of workflow section 9, that is, pushes to slice branches, and
    pull requests when they are opened, updated or their labels change.
    `main-checks.yml` handles pushes to `main`.

## Owner decisions of 2026-12-18 that change this plan

Decided by the owner on 2026-12-18 in the step 10 chat. They change T-100,
T-112, this proposal, the design and the slice file of S-03. The locked
sequence is unchanged, and no task is added.

1. T-100 is "PCBSim audit record, supplementary licence documents and
   corresponding source". Besides the audit record it places the separately
   preserved third-party licence documents of the components that PCBSim
   bundles in `docs/licences/third-party/`, one folder per component, and the
   corresponding source of the bundled WebAssembly binary in
   `reference/corresponding-source/`, with its record. Nothing is added
   inside `reference/pcbsim/`.
2. T-100's class is the `behaviour-change` fallback for an unclear class. It
   does not claim that PCBStudio product behaviour changes. For T-100 this
   replaces `docs-only` of decision 2 of 2026-12-12.
3. T-100 gains AC13 and four separate stages: its findings recorded; the
   owner's final AC9 ruling; his AC12 approval and go; his separate start of
   T-111. T-100 is never VERIFIED while AC9 is open.
4. T-071 stays VERIFIED and untouched until the owner decides separately.
5. Each third-party component and its licence stay separate. No licence is
   merged, and nothing says that PCBStudio inherits one (DR-0001).
6. T-112 names each bundled component in the licence inventory and in the
   notices file, each with its own licence, and every supplementary file of
   T-100 with its path and SHA-256 (its AC1 and AC4 extended, AC7 new). Its
   dependencies and allowed paths are unchanged.
7. Pull request 3 is expected to change 294 paths against `main`, or 295 if
   the owner accepts T-071 separately (design, "Exact file lists"). Any
   other path stops the work.

## Owner decision of 2026-12-19 that changes this plan

Decided by the owner on 2026-12-19 in the step 10 chat, after the finding that
no run on the branch of S-03 can make T-100 VERIFIED while DR-0004 is missing
from `main` (workflow section 10.2, rule 5; design, CP-27). It changes this
proposal, the design, the slice file of S-03 and the plan text of T-100. No
task is added; the locked sequence is unchanged.

1. DR-0004 travels alone (workflow section 12, rules 2 and 4) in a governance
   pull request from `governance/stage-0-foundation-DR-0004`, cut from `main`,
   before pull request 3. It holds only DR-0004 and belongs to step 10. Before
   its merge: the review pass in a fresh read-only chat, its verdict posted on
   the pull request as the owner's comment and recorded in T-100 (design,
   CP-30); then the owner's label after the latest commit and his merge with
   "Create a merge commit". The owner's ruling 4 of 2026-12-14 (I-1 with
   Message A) is extended to the GitHub-generated merge commit of this pull
   request only; all six of its conditions apply unchanged.
2. After that merge, with `repository-validation-main` green on it, the branch
   of S-03 takes `main` in with a merge commit (workflow section 12, rule 7).
   The run of `repository-validation` on that commit is the run that can make
   T-100 VERIFIED.
3. Stage 0 then has four merged pull requests: GitHub #1 (pull request 1) and
   GitHub #2 (pull request 2), merged; GitHub #4 (this governance pull
   request) and GitHub #5 (pull request 3), both expected. GitHub #3, the
   proof pull request of step 9, was closed unmerged. Records written before
   2026-12-19 that name pull request 3 "expected GitHub #4" keep their
   wording.
4. Pull request 3 is then expected to change 293 paths against `main`, or 294
   if the owner accepts T-071 separately (design, "Exact file lists"). This
   replaces the numbers of decision 7 of 2026-12-18.
5. The exclusion "A fourth merged pull request inside Stage 0" is narrowed:
   excluded is any merged pull request other than pull requests 1, 2 and 3
   and this governance pull request ("Out of scope"; design, CP-29).
6. Workflow section 20 is read narrowly: it permits Stage 0 pull requests that
   carry governance files together with the other Stage 0 files; it does not
   prohibit a dedicated governance-only pull request that meets section 12,
   rule 2 (design, CP-28). The workflow is not edited.

## Owner decisions of 2026-12-18 and 2026-12-20 on the order inside step 11

Decided by the owner on 2026-12-18 in the step 10 chat (Option A) and on
2026-12-20 in the step 11 chat. They change T-111, T-112, this proposal, the
design and the slice file of S-03. No task is added and no new repository path
is created: the existing task file of T-111 becomes one more changed path of
the branch of S-03, 24 instead of 23 against `main`. The locked sequence is
unchanged. His decision of 2026-12-18, word for word:

```text
Decision: **Option A approved.**

I approve reordering the internal Step 11 tasks to:

1. T-112: licence inventory and notices.
2. T-111: PCBSim reference import.

Dependencies:
- T-112 depends on T-100 only.
- T-111 depends on T-100 and T-112.

**Timing:** Make this plan change as the first activity of Step 11 in the next fresh chat, before any T-111 work begins. Do not make this change in the current chat, which must first finish Step 10.

For T-112 AC1, clarify that its inventory describes the audited PCBSim source snapshot using the approved source commit and audit evidence. It must not claim that `reference/pcbsim/` has already been imported.

Preserve these conditions:
- T-112's Open CASCADE prominent notice must be committed and publicly available before T-111 introduces the corresponding binary.
- T-111 remains the final import task and its AC7 validation must run on the final commit of pull request 3.
- No binary becomes publicly available before the required notice.
- The original locked 12-step Stage 0 sequence remains unchanged.

Do not execute the plan change now. No T-111 authorization is given.
```

1. Inside step 11 the order is T-112, then T-111. T-112 depends on T-100 only;
   T-111 depends on T-100 and T-112.
2. The order keeps the condition of the owner's AC12 go (T-100): the
   prominent Open CASCADE notice of T-112, AC4, is committed and publicly
   available before T-111 introduces the binary.
3. T-112 describes the audited PCBSim source snapshot, by its approved source
   commit and the audit evidence, and claims no import. Paths are given
   relative to that snapshot. A future destination under `reference/pcbsim/`
   is stated separately, with the statement that it does not exist until T-111
   imports the snapshot, and never as an existing path (T-112, AC1 and AC4;
   the decision of 2026-12-20 is word for word in T-112).
4. Runs that count (workflow section 10.2, rule 5; design, CP-31). T-112
   changes no path of the governance set and becomes VERIFIED on a run that
   counts, before the reference-integrity step of T-111 reaches the branch.
   The integration commit of T-111 is pushed before that step, and the run on
   it counts. The step changes both workflow files, which are in the
   governance set: from that commit every run of pull request 3 is a run under
   unverified definitions. Unlike DR-0004, the step cannot reach `main` alone
   and ahead of the import.
5. The owner's ruling of 2026-12-20, for T-111 and S-03 only (word for word in
   T-111): T-111 may be recorded VERIFIED and S-03 may enter IN_REVIEW in pull
   request 3 once the non-run acceptance evidence is hand-verified. The runs
   from the step on are identified as runs under unverified definitions and
   are evidence for his review. No DUE item is recorded as MET merely because
   a commit was pushed or a run exists. Two gates stay separate. Before he
   applies `owner-approved`, every run already started by the planned pushes,
   by the opening of pull request 3 and by the review commit is read and
   verified green, and so is every other gate that precedes the label. His
   label starts one more run; that run is read and verified green before he
   merges and is not a condition for the label. The first run that counts for
   the changed definitions is the run of `repository-validation-main` on the
   merge commit of pull request 3. Rule 5 and the workflow are unchanged; the
   ruling is no general exception.
6. Step 11 has seven planned pushes, in the order of the slice file of S-03.
   Pull request 3 is this plan's name for the pull request of S-03; on GitHub
   it is expected as #5, and GitHub #3 is the proof pull request of step 9,
   closed unmerged. The owner opens pull request 3 after the sixth push. The
   review pass runs in a fresh, separate, read-only chat against the open pull
   request and the branch; that chat returns its verdict and writes nothing to
   the repository. The execution session records the verdict in
   `CH/reviews/S-03.md`, in its own commit, as the seventh push (design,
   CP-33). That commit and the runs on it are part of the final evidence. A
   red run halts forward progress while the failure is diagnosed and is
   handled under workflow sections 10.1 to 10.5 as written.
7. Pull request 3 is still expected to change 293 paths against `main`, or 294
   if the owner accepts T-071 separately.

## Units without a merge or without a check

The workflow's lifecycle assumes a check run and a merge for every task. Some
Stage 0 units have neither. Workflow section 20 says such steps are done by
hand and recorded. This plan states for each what the status words mean. Hand
verification is never called a check run.

| Unit | VERIFIED means | ACCEPTED means |
|---|---|---|
| T-040 (root commit) | Its criteria are recorded with command output | The owner accepts it in the chat; date recorded |
| S-01 tasks (pull request 1) | Hand verification recorded; review verdict "approved" | The owner's merge of pull request 1. No check exists yet |
| S-02 and S-03 tasks | Criteria recorded; `repository-validation` green on the final commit | The owner's merge, and `repository-validation-main` green on that merge |
| T-090 (proof) | Its criteria are recorded; chain C1 closed green | The owner accepts it in the chat; date recorded |
| T-120 (report) | The report is written and shown in full | The owner accepts the report; date recorded |

Pull requests 2 and 3 change files of the governance set. Workflow section 12,
rule 4, says of such runs: "They remain required and must be green, but they
are evidence for the owner, not the verdict." In Stage 0 the verdict is the
owner's label after the latest commit and his merge (workflow section 20).
