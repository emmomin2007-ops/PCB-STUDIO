# Stage 0, repository foundation: design

Change `stage-0-foundation`. Written on 2026-12-12 in Task 2. The paths below
are repository paths. `CH/` stands for `dev/changes/stage-0-foundation/`.

## Approach

- One change. Three slices, one for each pull request of the locked sequence.
  The root commit (step 4), the proof of protection (step 9) and the Stage 0
  report (step 12) are tasks outside slices, because workflow section 3 defines
  a slice as "One branch, one pull request, one merge per slice."
- All work is done in a temporary copy of the repository on the owner's PC. The
  copy is made with `core.autocrlf=false`, so that files are committed byte for
  byte, and with the commit identity of OA-03. It is deleted at the end of the
  session (workflow sections 13 and 14). Where the copy sits is proposed at
  step 4, as the notes say.
- Stage 0 adopts the workflow in the light form of its section 20. No ledger,
  guard, script or policy file exists. Workflow section 20: "the step is done
  by hand and recorded in the task file or the pull request. The rule itself
  stays in force."
- Every commit of ours carries the trailers `Change:`, `Slice:`, `Task:` and
  `Kind:` (workflow section 8). A task outside slices writes `Slice: none`.
- Before every merge the review pass runs in a fresh read-only chat (workflow
  section 11). Its only write is `CH/reviews/S-NN.md`, in its own commit. Then
  the owner applies `owner-approved` after the latest commit and merges with a
  merge commit. For S-03 the review chat writes nothing to the repository: it
  returns its verdict, and the execution session records it in
  `CH/reviews/S-03.md`, in its own commit (owner's decision of 2026-12-20).
- The evidence that a slice was accepted can only be written after its merge.
  The next pull request writes it. For S-03 the later change `stage-0-archive`
  writes it.
- Workflow sections 10.3 to 10.5 apply from day one and are followed as
  written. This plan does not restate them.

## Modules and interfaces touched

None. Stage 0 creates no application module. It creates repository paths:

| Path | Content | Governance set |
|---|---|---|
| `README.md` | The owner's licence statement | no |
| `AGENTS.md` | Entry rules, name map, routing | yes |
| `THIRD_PARTY_NOTICES.md` | Notices and attribution evidence | no |
| `docs/architecture/ARCHITECTURE.md` | The frozen architecture, unchanged | yes |
| `docs/architecture/decisions/` | DR-0001 to DR-0004 | yes |
| `docs/licences/` | PCBSim audit record, SHA-256 list, licence inventory, record of the corresponding source; in `third-party/`, the supplementary licence documents, one folder per bundled component | no |
| `dev/WORKFLOW.md` | Workflow revision 4, unchanged | yes |
| `dev/changes/stage-0-foundation/` | This plan and its records | no |
| `.github/workflows/` | `pr-checks.yml`, `main-checks.yml` | yes |
| `src/pcbstudio/`, `tests/` | One placeholder note each | no |
| `reference/pcbsim/` | PCBSim, unchanged, read-only reference | no |
| `reference/corresponding-source/` | The corresponding source of the WebAssembly binary that PCBSim bundles: two archives, unchanged | no |

`docs/licences/`, `reference/pcbsim/` and `reference/corresponding-source/` are
not named in workflow section 4. The locked sequence requires what the first
two hold; the owner's decisions of 2026-12-18 add `docs/licences/third-party/`
and `reference/corresponding-source/`. This plan gives them a path. No path
that section 4 names is changed.

"this specification in operational form" (workflow section 4, `dev/WORKFLOW.md`)
is read as the specification itself, unchanged. No second version is written.

## Data and state

| Record | Where it is kept |
|---|---|
| Status and evidence of a task | Its task file in `CH/tasks/` |
| Status and evidence of a slice | Its slice file in `CH/slices/` |
| OA-03 (noreply address) | T-040 |
| OA-05 (settings, first protection step, label) | The slice file of S-01 |
| OA-08 (required check, branch up to date) | T-090 |
| Review verdict of a slice | `CH/reviews/S-NN.md`, written by the review chat; for S-03, recorded by the execution session from the verdict that the review chat returns (owner's decision of 2026-12-20) |
| Diagnosis of a failed run | `CH/diagnosis/T-NNN-C<k>-A<n>.md` (workflow 10.1) |
| Repair attempts | The attempt log of the task file |
| Proof of protection | The unmerged proof pull request, and T-090 |
| PCBSim origin | `docs/licences/PCBSIM-AUDIT.md`, `docs/licences/PCBSIM-SHA256.txt`, DR-0004, the origin row below |
| Supplementary licence documents of the bundled components | `docs/licences/third-party/`, one folder per component; the SHA-256 of each file in the audit record |
| Corresponding source of the bundled WebAssembly binary | `reference/corresponding-source/`; its record, `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md`; the origin rows below |
| Stage 0 report | T-120 |
| State between chats | `SESSION_NOTES.md` on the owner's PC |

Record lines. A task may change the status and evidence lines of its own task
file and of its slice file; these paths stand in its `allowed_paths` under
"records". The acceptance of a slice is known only after its merge, so the
first task of the next pull request writes it, in a commit of `Kind: status`:
T-071 writes it for S-01, T-100 writes it for S-02, and the later change
`stage-0-archive` writes it for S-03. The review file of a slice is written by
the review chat and by no task; for S-03 the execution session records it, in
a commit of no task, from the verdict that the review chat returns (owner's
decision of 2026-12-20).

After pull request 1 is merged, the repository copy of every plan file is the
authority. The local folder on the owner's PC is then a copy as of pull request
1 and is not updated, with one exception: at step 12 the report is written into
the local file of T-120 (owner's decision 6).

## Failure modes

| What can happen | What is done |
|---|---|
| A push fails | Up to three tries; the copy is kept; the notes record it; work stops (workflow section 13) |
| The remote is not empty at T-040 | Stop and ask |
| A run is red on the branch of S-02 or S-03 | Handled under workflow sections 10.1 to 10.5 as written, from the first red run. The owner's rule 2: "At most three repair attempts for the same failure, then stop, mark BLOCKED, keep the evidence and ask the owner." |
| `repository-validation-main` is red after a merge | Workflow 9.1: "A red `main` stops the line." A repair or a revert would be a pull request outside the locked three, so the owner decides |
| The first run of the proof pull request is green, or red for another reason | Stop and report; no further commit on that branch |
| The run after repair attempt A1 is red | Stop and report; no second attempt without the owner's approval |
| GitHub accepts the direct push of T-090 | Stop and report; nothing is forced back |
| The audit finds a source mismatch, the owner's private address, a missing licence file, an unsuitable licence or content GitHub refuses | Stop and ask before any import |
| A supplementary licence document or source archive differs from its authoritative source, or an archive is larger than 100 MiB | Stop and ask before its commit; nothing is put in its place (T-100, AC13; assumption A30) |
| An accepted document no longer has its fingerprint | Stop and ask |
| The fetched commit is not the commit of the event (the branch moved during the run) | The job fails with that message. Rule: no push to a branch while its run is in progress |
| The review verdict is "needs revision" or "blocked" | No label and no merge; the findings are handled under workflow section 11 |
| A setting differs from OA-05 or OA-08 | Found at the merge box or at T-090; the owner corrects it |
| The merge box stays blocked although every result of the commit is green | Stop and ask. See assumption A29 |

## Test strategy by tier

Stage 0 contains no behaviour test and no application test. Application tests
are deferred under DR-0002. No Stage 0 check is an application build or test
result.

| Tier of the workflow | In Stage 0 |
|---|---|
| Before any check exists (root commit, pull request 1) | Hand verification, recorded; DR-0003 |
| 1, pull requests | `.github/workflows/pr-checks.yml`, job `repository-validation` |
| 2, `main` after every merge | `.github/workflows/main-checks.yml`, job `repository-validation-main` |
| 3 and 4 | Not built |

Tier 1 runs on the occasions that workflow section 9 names: "Every push to a slice branch; every pull request when it is opened, updated or its labels change".
In GitHub's terms, in `pr-checks.yml`:

| Occasion in workflow section 9 | Trigger |
|---|---|
| Every push to a slice branch | `push`, branch filter `slice/**` |
| Every pull request when it is opened | `pull_request`, activity types `opened` and `reopened` |
| ... updated | `pull_request`, activity type `synchronize` |
| ... or its labels change | `pull_request`, activity types `labeled` and `unlabeled` |

The pull-request trigger has no base-branch filter, because section 9 says
every pull request. `main-checks.yml` runs on `push` to `main`.

What follows from these triggers:

- A push to a slice branch starts a run before any pull request exists.
- A commit of a slice branch with an open pull request gets two results named
  `repository-validation`, one from the push and one from the pull request.
  How GitHub treats that is to-confirm item 3 of workflow section 18. It is
  observed at pull requests 2 and 3 (assumption A29).
- Applying or removing a label starts one more run. The owner merges when it
  is green.
- The proof branch of T-090 is not a slice branch, so pushing it starts no
  run.

## Technical assumptions

Sources marked [G1] to [K5] are listed under "Sources read on 2026-12-12".

| ID | Assumption | Kind | Verdict | Source | Relied on by |
|---|---|---|---|---|---|
| A1 | The repository `emmomin2007-ops/PCB-STUDIO` is public, not a fork, not archived and empty; GitHub reports the default-branch name `main` and no branch exists | component | holds | Read-only verification of 2026-12-12, 08:04 UTC (notes). Read again by T-040 immediately before the push | T-040 |
| A2 | The accepted local copies of the architecture, workflow revision 4, DR-0001 and DR-0002 have the SHA-256 values listed in T-061, use LF line endings and have no byte-order mark | document | holds | Computed in the Task 2 chat on 2026-12-12; equal to "TASK 1 RESULT" in the notes | T-061 |
| A3 | Git on the owner's PC can transfer commits to GitHub with the stored credential; a push can fail from name resolution and is retried | component | holds | Workflow section 1 (verified 2026-12-11) | Every pushing task |
| A4 | The assistant cannot open, label or merge pull requests and changes no setting; the owner does this in the browser | interface | holds | Workflow section 1 | S-01, S-02, S-03, T-090 |
| A5 | Protected branches are available in public repositories with GitHub Free | behaviour | holds | [G1]: "Protected branches are available in public repositories with GitHub Free and GitHub Free for organizations." Confirmed on the repository by OA-05 and T-090 | OA-05, T-090 |
| A6 | "Require linear history" forces squash or rebase merges | behaviour | holds | [G1]: "This means that any pull requests merged into the protected branch must use a squash merge or a rebase merge." | OA-05, OA-08 |
| A7 | A required status check also passes when it is skipped | behaviour | holds | [G1]: "Required status checks must have a successful, skipped, or neutral status" | T-072 |
| A8 | Job names should be unique across workflows when a status check is required | behaviour | holds | [G1]: "make sure that job names are unique across all workflows." | T-072 |
| A9 | A pull request needs no approving review unless "Require approvals" is selected | behaviour | holds | [G2]: "Optionally, to require approvals before a pull request can be merged, select Require approvals." | OA-05 |
| A10 | Only the enabled merge methods are offered | behaviour | holds | [G3]: "You can enforce one type of merge method, such as commit squashing or rebasing, by only enabling the desired method for your repository." Observed by the owner at T-090 on 2026-12-17: while merge, squash and rebase were all allowed, all three were offered; after he turned squash and rebase off (09:25 to 09:27 UTC), only "Create a merge commit" was offered | OA-05, T-090 |
| A11 | A workflow run uses the workflow files of the commit of its event, so a workflow file added by a pull request runs on that pull request | behaviour | holds | [G4]: "Each workflow run will use the version of the workflow that is present in the associated commit SHA or Git ref of the event." | T-072, T-090, T-111 |
| A12 | For a pull request, `GITHUB_REF` is the merge branch `refs/pull/<number>/merge` and `GITHUB_SHA` is its merge commit | behaviour | holds | [G5]: "GITHUB_SHA is the SHA of the merge commit on the merge branch" | T-072 |
| A13 | Workflows do not run for a pull request that has a merge conflict | behaviour | holds | [G5]: "Workflows will not run on pull_request activity if the pull request has a merge conflict." | T-072, T-090, T-111 |
| A14 | GitHub's standard Windows machines carry the label `windows-latest`, are free for public repositories and use PowerShell as their default shell | component | holds | [G7]: "Use of the standard GitHub-hosted runners is free and unlimited on public repositories." [G6]: "This is the default shell used on Windows." | T-072 |
| A15 | `git` is available on these machines | component | holds | [G6]: "When specifying a bash shell on Windows, the bash shell included with Git for Windows is used." | T-072 |
| A16 | A check must have reported once before GitHub offers it for selection as a required check | behaviour | holds | Workflow section 18; [G9]: "A required status check must have completed successfully in the chosen repository during the past seven days." | OA-08 |
| A17 | The id of a Git tree depends only on its entries, so the tree of `reference/pcbsim/` equals the source tree exactly when every name, mode and content is identical | behaviour | holds | [K5]: "A single tree object contains one or more entries, each of which is the SHA-1 hash of a blob or subtree with its associated mode, type, and filename." | T-111 |
| A18 | Git's subtree-merge sequence joins an unrelated history with one merge commit and reads the other tree under a prefix | behaviour | holds | [K4], the command sequence; [K1]: "Keep the current index contents, and read the contents of the named tree-ish under the directory at <prefix>." | T-111 |
| A19 | `git merge-base --is-ancestor` reports by its exit status whether one commit is an ancestor of another | behaviour | holds | [K3]: "Check if the first <commit> is an ancestor of the second <commit>, and exit with status 0 if true, or with status 1 if not." | T-111 |
| A20 | The approved PCBSim source is the fork `https://github.com/emmomin2007-ops/pcb-tester`, branch `windows-port`, commit `a297f92`, tree `9bb700b53f94c33268f50d468aaa13fbb38029b1`, 196 commits | data | holds | Master research document, section 6, and the notes: read from the local working copy on 2026-12-11. Verified against the source by T-100 on 2026-12-18 (`git ls-remote`, a bare clone, the tree and the history; `docs/licences/PCBSIM-AUDIT.md`) | T-100 |
| A21 | The 40-character form of commit `a297f92` | data | holds | `a297f9282ab2bb21078d57fa4ffb954c3ac32449`, read from the source by T-100 on 2026-12-18 | T-111, T-112 |
| A22 | PCBSim's licence at the source commit, and the licences of what it bundles | document | holds | Read at the source by T-100 on 2026-12-18 and recorded in `docs/licences/PCBSIM-AUDIT.md`: PCBSim is AGPL-3.0-or-later; the bundled components are listed there. Whether each licence permits the copy is the owner's AC9 ruling | T-111, T-112 |
| A23 | The source tree contains PCBSim's own licence file and notices | data | holds | `LICENSE` at the root and the notices listed in `docs/licences/PCBSIM-AUDIT.md` (T-100, 2026-12-18) | T-111 |
| A24 | No author or committer address in the 196 commits is the owner's private address | data | holds | The owner's confirmation of 2026-12-18: no match. Every distinct author and committer identity of the 196 commits, and the email addresses found in commit messages and files, were shown to him in the chat only on 2026-12-18; he compared them privately with his private address. No identity or address is written into any file (T-100, AC5) | T-111 |
| A25 | The source history has no submodule link, no large-file pointer and no file that GitHub refuses | data | holds | T-100 on 2026-12-18: no submodule link and no large-file pointer in the 196 commits; the largest of the 959 blobs has 7,604,031 bytes | T-111 |
| A26 | The owner's noreply address is `365931684+emmomin2007-ops@users.noreply.github.com` | data | unknown | Settled by the owner's statement at OA-03 | T-040 |
| A27 | The failure details of a red run can be read without a login | behaviour | holds | Workflow section 18, to-confirm item 8. Observed at T-090 on 2026-12-17: the failing rule and its message can be read without a login through the check run's annotations, in the public API and on the public run and job pages; the job log cannot (the API answered 403, and both pages say "Sign in to view logs") | none: if they cannot be read, the owner reads the log in the browser |
| A28 | The branch filter `slice/**` matches every slice branch name, and pull requests have the activity types `opened`, `reopened`, `synchronize`, `labeled` and `unlabeled` | behaviour | holds | [G6]: "Matches zero or more of any character."; [G5] lists these activity types | T-072 |
| A29 | When one commit has two results named `repository-validation`, one from the push and one from the pull request, the required check is satisfied when both are green | behaviour | unknown | Workflow section 18, to-confirm item 3. Observed at pull request 2, before the check is required, and at pull request 3 | none: a merge is made only when the merge box allows it; if the box stays blocked while every result is green, work stops and the owner is asked |
| A30 | The source archive of Open CASCADE 7.6.1, tag `V7_6_1`, commit `d2abb6d844231cb8f29be6894440874a4700e4a5`, is one file of at most 100 MiB, so GitHub accepts it | data | holds | GitHub blocks files larger than 100 MiB (its documentation on large files, read by T-100 on 2026-12-18). Measured by T-100 on 2026-12-18 from the fetched file, before commit `7b4b06dad17a2167cff18763c5c162b1b98171cd`: 48,218,968 bytes (45.99 MiB) | T-100 |
| A31 | The Windows job uses no checkout action. It fetches the ref of the event with `git fetch`, without a depth limit and without a filter, so the runner's repository is not shallow and holds every commit that is reachable from the commit of the event | behaviour | holds | `.github/workflows/pr-checks.yml` and `.github/workflows/main-checks.yml` at `93db3f2420d5db2fbd2f576b357cbbc113c640d6`, the `run:` block: `git init --quiet .`, `git remote add origin`, `git -c credential.helper= fetch --quiet --no-tags origin $eventRef`; the word `uses:` and the options `--depth` and `--filter` do not occur. Git's documentation of `git fetch`, read on 2026-12-20: it fetches refs "along with the objects necessary to complete their histories", and `--depth` is the option that limits this: "Limit fetching to the specified number of commits from the tip of each remote branch history." The reference-integrity step does not rely on this silently: it is NOT EVALUATED unless `git rev-parse --is-shallow-repository` prints `false`. On GitHub it is first observed by the run after the step is pushed | T-111 |
| A32 | Git reports what the reference-integrity step asks for by its exit status or its output: whether the repository is shallow, whether an object exists and what its type is, and whether one commit is an ancestor of another | behaviour | holds | Git's documentation, read on 2026-12-20. `git rev-parse --is-shallow-repository` prints `true` for a shallow repository and `false` otherwise. `git cat-file -e` exits with zero status if the object exists, and `git cat-file -t` shows the type of the object. `git merge-base --is-ancestor`: "Errors are signaled by a non-zero status that is not 1." Tried read-only with Git 2.56.1 on the owner's PC on 2026-12-20: `cat-file -e` ended with 0 for an existing object and with 1 for a missing one; `cat-file -t` ended with 128 for a missing one; `merge-base --is-ancestor` ended with 0, 1 and 128 | T-111 |

No assumption has the verdict `conflicts`. Every `unknown` is settled by a task
that its dependents name in `depends_on` (A21 to A25: T-100), or by the owner's
statement before the task can start (A26). Nothing relies on A27 and A29: both
are observed on the repository, each with a stop rule. A30 is settled by T-100
itself before the commit that relies on it. A31 and A32 were added on
2026-12-20, with their sources, before T-111 relies on them.

## Reused code and origin

| Piece | Source repository and commit | Paths and symbols | Licence and date checked | Form | SHA-256 of each file | Receiving module |
|---|---|---|---|---|---|---|
| PCBSim, complete | `https://github.com/emmomin2007-ops/pcb-tester`, branch `windows-port`, commit `a297f9282ab2bb21078d57fa4ffb954c3ac32449` | The whole tree `9bb700b53f94c33268f50d468aaa13fbb38029b1` and the 196 commits that lead to it | AGPL-3.0-or-later, read by T-100 at that commit on 2026-12-18: `LICENSE`, the text of the GNU AGPL version 3, and `pyproject.toml`. The licences of what it bundles are in `docs/licences/PCBSIM-AUDIT.md`. The owner's AC9 ruling of 2026-12-18, recorded word for word in `docs/licences/PCBSIM-AUDIT.md`, section 8, approves keeping and publishing the unchanged copy as a separate, read-only reference, with five limitations that stay unresolved | Copied unchanged, as a read-only reference | Listed by T-100 in `docs/licences/PCBSIM-SHA256.txt`: 264 files | None. `reference/pcbsim/` is not a module (DR-0004) |
| occt-import-js 0.0.23, the npm package of the WebAssembly binary that PCBSim bundles, kept as its corresponding source | `https://registry.npmjs.org/occt-import-js/-/occt-import-js-0.0.23.tgz`; its `gitHead` is commit `c2148e54b456b571238d35cac037d304053d64b2` of `https://github.com/kovacsv/occt-import-js`, tag `0.0.23` | The whole package file, as `reference/corresponding-source/occt-import-js-0.0.23.tgz` | LGPL-2.1, the `license` field of the package metadata of version 0.0.23, read on 2026-12-18. The owner's AC9 ruling of 2026-12-18 (T-100; `docs/licences/PCBSIM-AUDIT.md`, section 8) leaves unresolved, as its limitation 1, whether the corresponding source in `reference/corresponding-source/` satisfies LGPL-2.1 sections 4 and 6 and the prominent-notice condition of the Open CASCADE Exception | Copied unchanged, as one archive; not unpacked, built or run | Recorded by T-100 in `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` in or before the commit that brings the file in; the file also matches npm's SHA-512 integrity value for the package | None. Not a module; nothing is built from it |
| Open CASCADE Technology 7.6.1, the library inside that binary, kept as its corresponding source | `https://git.dev.opencascade.org/repos/occt.git`, commit `d2abb6d844231cb8f29be6894440874a4700e4a5`, the submodule commit of occt-import-js at `c2148e54b456b571238d35cac037d304053d64b2`; on the mirror `https://github.com/Open-Cascade-SAS/OCCT`, tag `V7_6_1` points to that commit | A source archive of that commit, as `reference/corresponding-source/OCCT-V7_6_1.tar.gz` | LGPL-2.1 with the Open CASCADE Exception 1.0: `LICENSE_LGPL_21.txt` and `OCCT_LGPL_EXCEPTION.txt` at that commit, read on 2026-12-18. The owner's AC9 ruling of 2026-12-18 (T-100; `docs/licences/PCBSIM-AUDIT.md`, section 8) leaves unresolved, as its limitation 1, whether the corresponding source in `reference/corresponding-source/` satisfies LGPL-2.1 sections 4 and 6 and the prominent-notice condition of the Open CASCADE Exception | Copied unchanged, as one archive; not unpacked, built or run | Recorded by T-100 in `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` in or before the commit that brings the file in | None. Not a module; nothing is built from it |

Deliberate differences from the original, each with its test: none.

Findings: none. The import characterizes nothing; steps 2 to 6 of workflow
section 8.1 begin when a piece is taken from the reference copy into a module
(DR-0004).

T-100 completes the row of PCBSim before any code is taken (workflow 8.1,
step 1). The rows of the two archives are written by the plan change of
2026-12-18, before either archive is committed; the commit that brings an
archive in carries `Origin:` (workflow 8.1, step 6). T-111 depends on T-100
and, by the owner's decision of 2026-12-18 (Option A), on T-112.

## Third-party text in the documents of pull request 1

Workflow section 2: "adapted MIT text carries its copyright notice in
`THIRD_PARTY_NOTICES.md`." On 2026-12-12 the four existing documents of pull
request 1 were compared with 727 public source files of the nine repositories
named in workflow section 2, looking for runs of five or more identical words.
The method finds shared wording, not paraphrase. The architecture, DR-0001 and
DR-0002 contain nothing from these sources. Workflow revision 4 contains the
wording below. T-063 puts this evidence into `THIRD_PARTY_NOTICES.md`.

Sources and commits read:

- **A:** `https://github.com/shinpr/agentic-code` at `11500fd6c72641fe6bf9830cc4a1c00ed7c89d3a`
- **B:** `https://github.com/shinpr/claude-code-workflows` at `4448ab19c7f1296bceb866066f515434b854f0fc`
- **C:** `https://github.com/Tencent/LoopForge` at `d648d89a97225a319d6bc458a2bf252781ef7201`
- **D:** `https://github.com/Jeffallan/claude-skills` at `06f89ecb6b66044e720cc2d8c082546ee1c1e038`

| # | Source file | Source text | Text in workflow revision 4 | Kind |
|---|---|---|---|---|
| A1 | `.agents/tasks/work-planning.md` | "Create the fewest executable implementation tasks that preserve the design's scope, real dependency order, and observable proof." | Section 2: "fewest executable tasks, real dependency order, executable verification"; section 7, step 5: "the fewest executable tasks per slice, with real dependency order" | adapted |
| A2 | `.agents/tasks/code-review.md` | The result names `approved`, `needs_revision`, `blocked` | Sections 11 and 15: the verdict names approved, needs revision, blocked | adapted |
| B1 | `README.md` | "It agrees on the outcome and exclusions before design" | Section 2: "outcome and exclusions before design" | five words verbatim |
| C1 | `docs/bot-sop-controls.md` | "节点执行结束、验证结果和用户验收是三个独立事实。" | Section 2: "Execution finished, verification result and user acceptance are three independent facts"; section 5 uses the idea | translated |
| D1 | `plugin/references/intake/findings.md` | "A finding without evidence is not a finding." | Section 8.1, step 3: "A finding without evidence is not a finding." | verbatim |
| D2 | `plugin/references/intake/findings.md` | "names the command whose output proves the finding" | Section 8.1, step 3: "A finding that no test can express names the command whose output proves it." | adapted |
| D3 | `plugin/references/review/verifier.md` | "A run of the exact scenario, or a cited guard that makes it unreachable" | Section 11: "a run of the exact scenario that passes, or a cited guard that makes the scenario impossible" | adapted |
| D4 | `plugin/references/review/verifier.md` | "unless the cited lines fully decide the claim" | Section 11: "A read alone confirms a behavioural claim only when the cited lines decide it completely." | adapted |
| D5 | `plugin/references/review/verifier.md` | "Structural: missing check, wrong API, no test for a criterion, hardcoded secret" | Section 11: "a missing check, no test for a criterion, a boundary or scope violation" | adapted |
| D6 | `plugin/references/specs/assumptions.md` | "Every sentence that says how the system works now is an assumption, wherever it sits" | Section 7.1: "is an assumption wherever it stands in the proposal or design." | adapted |
| D7 | `plugin/references/specs/assumptions.md` | "the source that settles it, and the spec that rests on it" | Section 7.1: "the source that settles it; the tasks that rely on it." | adapted |
| D8 | `plugin/references/specs/assumptions.md` | "the assumptions a spec makes about the system as it stands" | Section 7.1: "A design rests on beliefs about the system as it is today." | adapted |
| D9 | `plugin/commands/ticket/execute.md` | "Import the symbol under test **inside the test body**, not at the top of the file" | Section 9.2: "a behaviour test obtains the symbol under test inside its own body" | adapted |

Licences and notices, as read in each source's `LICENSE` file at the commit above:

| Source | Licence | Copyright line to carry |
|---|---|---|
| A, B | MIT | "Copyright (c) 2025 Shinsuke Kagawa", with the MIT permission notice |
| C | Its licence file says: "LoopForge is licensed under MIT, except for the third-party components listed below" | "Copyright (C) 2026 Tencent. All rights reserved.", with its MIT terms |
| D | MIT | "Copyright (c) 2025" (the file names no holder), with the MIT permission notice |

SHA-256 of each `LICENSE` file as read on 2026-12-12 at the commit above:

| Source | SHA-256 |
|---|---|
| A | `d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c` |
| B | `d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c` |
| C | `0ef2788f38c5da571d5493eaa944745929d3814d9c56a22389ac418e310ba89f` |
| D | `06dcddbb6908a0c6dd4a9e8ec822eea41d5a460a53089fecccc8a68049e99241` |

Nothing was found from the two repositories without a licence
(`chris-hester/agentic-workflow-template`, all 27 text files;
`Kaiohz/ai-driven`, all 327 text files), nor from `JetBrains/thinkrail`,
`github/spec-kit` and `Fission-AI/OpenSpec` in the files named in workflow
section 2. This is not legal advice.

**Unresolved future governance issue.** Workflow section 2 describes source D as
"**Concept only**, written independently (MIT)." Rows D1 to D9 show wording that
was taken or adapted. Workflow revision 4 is frozen and is not edited. The
issue stays open for the owner. It is recorded here, in
`THIRD_PARTY_NOTICES.md` (T-063) and in the notes.

## Open risks

| ID | Risk | Handling |
|---|---|---|
| R-1 | GitHub's behaviour is taken from documentation and is not yet tested on this repository | Each item is seen on the repository at its first use: OA-05, pull request 2, OA-08, T-090 |
| R-2 | `main-checks.yml` runs for the first time only after the merge of pull request 2 | Its commands are the commands that just ran green on the pull request; a red `main` stops the line and the owner decides |
| R-3 | The proof of T-090 needs a real direct push that GitHub must refuse | Done only after GitHub shows `main` as protected and the owner confirms OA-08; one empty commit; stop rule in T-090 |
| R-4 | PCBSim's licence, bundled licences, commit identities and size are unknown until the audit | T-100 settles them before any import; five stop conditions |
| R-5 | Workflow section 2 describes `claude-skills` as concept only | Open governance issue for the owner; the workflow is not edited |
| R-6 | Two copies of the job's commands can drift apart | T-072 and T-111 require the two blocks to be identical; the reviewer compares them |
| R-7 | `windows-latest` is a moving label | The commands use only `git` and PowerShell; a change of the label's image is found by the next run |
| R-8 | The review chat is the same assistant in a fresh context | Workflow section 16 states this limit; the owner reads the pull request before he labels it |
| R-9 | Local plan files and repository plan files can differ after pull request 1 | The repository is the authority from then on; only T-120 is written locally again, at step 12 |
| R-10 | Outside Stage 0, the workflow's `docs-only` tasks also arrive without tests, while architecture section 15 asks for tests with every task | Named here. DR-0003 covers Stage 0 only and does not resolve it (owner's decision 7) |
| R-11 | A commit of a slice branch with an open pull request gets two results with one name | Observed at pull request 2 before the check is required, and at pull request 3; stop rule in assumption A29 |

## The Windows job

Two workflow files, with the names of workflow section 4:

| File | Runs on | Job name |
|---|---|---|
| `.github/workflows/pr-checks.yml` | Every push to a slice branch; every pull request when it is opened, reopened, updated or its labels change | `repository-validation` |
| `.github/workflows/main-checks.yml` | Every push to `main`, that is, after every merge | `repository-validation-main` |

Each file holds exactly one job on GitHub's standard Windows machine
(`windows-latest`). The two jobs hold equivalent inline commands: their `run:`
blocks are identical. Every command stands inside the workflow file. There is
no `.py`, `.ps1`, `.sh` or other script file, no reusable workflow, no
composite action and no outside action. The job has read permission for
repository contents only, uses no secret, and has no path filter and no `if:`.

What the commands do:

1. **Fetch.** Start an empty Git repository, add the public repository as its
   remote and fetch the ref of the event (`GITHUB_REF`). The fetched commit must
   be the commit of the event (`GITHUB_SHA`). Nothing is checked out. The rules
   below read the committed tree with `git`, so line endings and Windows path
   limits play no part.
2. **Placeholders** (DR-0002, workflow section 20). The files under `src/` must
   be exactly `src/pcbstudio/README.md`. The files under `tests/` must be
   exactly `tests/README.md`.
3. **No root licence file** (DR-0001, workflow section 4). The root of the
   repository must hold no file whose name begins with `LICENSE`, `LICENCE` or
   `COPYING`, in any letter case.
4. **Reference integrity**, added by T-111 (locked step 11, DR-0004). The tree
   of `reference/pcbsim/` must equal the source tree hash written in the file.
   The source commit written in the file must be an ancestor of the checked
   commit.

All rules are evaluated. Each failed rule prints one error annotation that
names the rule and the path. If any rule failed, the job fails.

The job never builds or tests an application, and nothing in the two files is
named build or test (DR-0002). The check holds no list of required documents:
such a list would make every document an input of a program and would resemble
the deferred guard.

Operating rule: no commit is pushed to a branch while a run on that branch is
in progress.

## Exact file lists

### Root commit (step 4, T-040)

- `README.md` (new)

Nothing else.

### Pull request 1 (step 6, slice S-01), all new

- `AGENTS.md`
- `THIRD_PARTY_NOTICES.md`
- `docs/architecture/ARCHITECTURE.md`
- `docs/architecture/decisions/DR-0001-licence-clarification.md`
- `docs/architecture/decisions/DR-0002-application-bootstrap-deferred.md`
- `docs/architecture/decisions/DR-0003-stage-0-test-rule-deferred.md`
- `dev/WORKFLOW.md`
- `dev/changes/stage-0-foundation/proposal.md`
- `dev/changes/stage-0-foundation/design.md`
- `dev/changes/stage-0-foundation/slices/S-01-documents.md`
- `dev/changes/stage-0-foundation/slices/S-02-repository-validation.md`
- `dev/changes/stage-0-foundation/slices/S-03-pcbsim-reference.md`
- `dev/changes/stage-0-foundation/tasks/T-040-root-commit.md`
- `dev/changes/stage-0-foundation/tasks/T-061-documents-and-plan.md`
- `dev/changes/stage-0-foundation/tasks/T-062-agents-entry-file.md`
- `dev/changes/stage-0-foundation/tasks/T-063-third-party-notices.md`
- `dev/changes/stage-0-foundation/tasks/T-071-placeholder-notes.md`
- `dev/changes/stage-0-foundation/tasks/T-072-repository-validation-check.md`
- `dev/changes/stage-0-foundation/tasks/T-090-proof-of-protection.md`
- `dev/changes/stage-0-foundation/tasks/T-100-pcbsim-audit-record.md`
- `dev/changes/stage-0-foundation/tasks/T-111-pcbsim-reference-import.md`
- `dev/changes/stage-0-foundation/tasks/T-112-licence-inventory-and-notices.md`
- `dev/changes/stage-0-foundation/tasks/T-120-stage-0-report.md`
- `dev/changes/stage-0-foundation/reviews/S-01.md`

### Pull request 2 (step 7, slice S-02)

New:

- `.github/workflows/pr-checks.yml`
- `.github/workflows/main-checks.yml`
- `src/pcbstudio/README.md`
- `tests/README.md`
- `dev/changes/stage-0-foundation/reviews/S-02.md`

Changed (status and evidence lines only):

- `dev/changes/stage-0-foundation/slices/S-01-documents.md`
- `dev/changes/stage-0-foundation/tasks/T-061-documents-and-plan.md`
- `dev/changes/stage-0-foundation/tasks/T-062-agents-entry-file.md`
- `dev/changes/stage-0-foundation/tasks/T-063-third-party-notices.md`
- `dev/changes/stage-0-foundation/slices/S-02-repository-validation.md`
- `dev/changes/stage-0-foundation/tasks/T-071-placeholder-notes.md`
- `dev/changes/stage-0-foundation/tasks/T-072-repository-validation-check.md`

### Governance pull request of DR-0004 (step 10, slice S-03)

Owner's decision of 2026-12-19 (CP-27). From the branch
`governance/stage-0-foundation-DR-0004`, cut from `main`; expected GitHub #4.

New:

- `docs/architecture/decisions/DR-0004-pcbsim-reference-import.md`

Expected changed paths against `main`: 1. Any other path stops the work.

### Pull request 3 (step 11, slice S-03)

New:

- `reference/pcbsim/` : the tree `9bb700b53f94c33268f50d468aaa13fbb38029b1`
  of the source commit, nothing added, nothing removed. The audit record lists
  the number of files.
- `docs/licences/PCBSIM-AUDIT.md`
- `docs/licences/PCBSIM-SHA256.txt`
- `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md`
- `docs/licences/LICENCE-INVENTORY.md`
- `docs/licences/third-party/open-cascade-7.6.1/OCCT_LGPL_EXCEPTION.txt`
- `docs/licences/third-party/chevrotain-9.0.1/LICENSE.txt`
- `docs/licences/third-party/chevrotain-9.0.1/NOTICE.txt`
- `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/COPYING`
- `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/accel-tcg-MIT-NOTICE.txt`
- `docs/licences/third-party/graphify-0.9.124/LICENSE`
- `docs/licences/third-party/graphify-0.9.124/NOTICE`
- `docs/licences/third-party/graphify-0.9.124/LICENSE-MIT`
- `docs/licences/third-party/jquery-3.6.0/LICENSE.txt`
- `reference/corresponding-source/occt-import-js-0.0.23.tgz`
- `reference/corresponding-source/OCCT-V7_6_1.tar.gz`
- `dev/changes/stage-0-foundation/diagnosis/T-090-C1-A1.md`
- `dev/changes/stage-0-foundation/reviews/S-03.md`

Changed:

- `.github/workflows/pr-checks.yml` (reference-integrity step)
- `.github/workflows/main-checks.yml` (the same step)
- `THIRD_PARTY_NOTICES.md` (PCBSim's entry; one entry per bundled component)
- `dev/changes/stage-0-foundation/proposal.md` (the plan changes of 2026-12-18
  and 2026-12-19, and the plan change for step 11)
- `dev/changes/stage-0-foundation/design.md` (the plan changes of 2026-12-18
  and 2026-12-19; then the origin row of PCBSim, A20 to A25, A27, A10 and the
  verdict of A30; then the plan change for step 11)
- `dev/changes/stage-0-foundation/slices/S-02-repository-validation.md`
- `dev/changes/stage-0-foundation/tasks/T-072-repository-validation-check.md`
- `dev/changes/stage-0-foundation/tasks/T-090-proof-of-protection.md`
- `dev/changes/stage-0-foundation/slices/S-03-pcbsim-reference.md`
- `dev/changes/stage-0-foundation/tasks/T-100-pcbsim-audit-record.md`
- `dev/changes/stage-0-foundation/tasks/T-111-pcbsim-reference-import.md`
- `dev/changes/stage-0-foundation/tasks/T-112-licence-inventory-and-notices.md`

Changed only if the owner accepts T-071 separately; until then it stays
VERIFIED and unchanged (owner's decision of 2026-12-18):

- `dev/changes/stage-0-foundation/tasks/T-071-placeholder-notes.md`

Expected changed paths against `main`, compared with
`git diff --name-status main...<head>` and with the pull request's file list
read through the API: 293, that is the 264 files of `reference/pcbsim/`, 17
other new files and 12 changed files; 294 if T-071 is accepted separately.
DR-0004 is not among them: it reaches `main` first, alone (owner's decision of
2026-12-19). Pull request 3 is expected as GitHub #5. Any other path stops the
work.

Commits: the 196 source commits, unchanged; one integration commit of ours; our
own commits.

### In any pull request, only if a run fails

- `dev/changes/stage-0-foundation/diagnosis/T-NNN-C<k>-A<n>.md` (workflow 10.1)

### Not in any Stage 0 pull request

- The proof branch `proof/stage-0-foundation-T-090` and its pull request: never
  merged; kept as evidence.
- The Stage 0 report: written into the local file of T-120 at step 12; it
  enters the repository with the later change `stage-0-archive`.

## Workflow section 18: what Stage 0 covers

Section 18: "The Stage 0 plan names the items Stage 0 itself covers."

| Item of section 18 | Stage 0 |
|---|---|
| To do 1: create the files of section 4 | Partly. See the two lists below the table |
| To do 2: git identity | Covered: OA-03, T-040 |
| To do 3: merge methods | Covered: OA-05 |
| To do 4: protect `main` in two steps | Covered: OA-05 and OA-08, with the one check `repository-validation`. Deferred inside this item: the guard's verdict as a required check |
| To do 5: protect `dev-ledger` | Deferred: the ledger |
| To do 6: read-only token; workflows cannot create or approve pull requests | Covered: OA-05 |
| To do 7: approval label | Covered: OA-05, `owner-approved` |
| To do 8, first half: definitions in `dev/policy.toml` | Deferred: the policy file; and no test runner exists (DR-0002) |
| To do 8, second half: the behaviour-test convention in `AGENTS.md` | Covered: T-062 |
| To confirm 1: `workflow_run` uses the definition on `main` | Deferred: the ledger and the guard |
| To confirm 2: the verdict as a commit status; an unreported required check blocks the merge | Deferred: the guard. T-090 shows a failing check, which is a different case |
| To confirm 3: two results with the same name; the source tied to GitHub Actions | First half observed in Stage 0 for one case: a push and a pull request give one commit two results named `repository-validation`; recorded in T-072 and at pull request 3. The case of the guard's verdict stays deferred. Second half covered at OA-08 and recorded in T-090 |
| To confirm 4: the ledger job's token | Deferred: the ledger |
| To confirm 5: queued concurrency | Deferred: the ledger |
| To confirm 6: the guard reads who applied a label and when | Deferred: the guard. By hand, the label time is compared with the latest commit before each merge |
| To confirm 7: verified signature of ledger commits | Deferred: the ledger |
| To confirm 8: failure details readable without a login | Covered at T-090 |
| Also to confirm 1: the test runner reports per test | Deferred: no test runner exists (DR-0002) |
| Also to confirm 2: the baseline replay runs in acceptable time | Deferred: the automated replay |
| Also to confirm 3: the test-integrity patterns | Deferred: the policy file and the script |
| Eligibility | Covered: protected branches at OA-05 and T-090; required checks at OA-08 and T-090; standard Windows machines at the first run. "At no cost" needs the owner's look at his billing page |

Files of section 4 that Stage 0 creates: `AGENTS.md`; `THIRD_PARTY_NOTICES.md`;
`docs/architecture/ARCHITECTURE.md`; the decision records; `dev/WORKFLOW.md`;
the change folder; `.github/workflows/pr-checks.yml`;
`.github/workflows/main-checks.yml`.

Files of section 4 that Stage 0 does not create:

- `LICENSE`: added when the owner selects PCBStudio's licence (DR-0001).
- `docs/architecture/INDEX.toml`, `dev/policy.toml`, `dev/context-map.toml`,
  `dev/roles/`, `dev/templates/`, `tools/devflow.py`, `tests/workflow/`:
  workflow section 20 says Stage 0 creates none of them.
- `dev/LESSONS.md`: workflow section 20 lists what Stage 0 builds, and this
  file is not in that list.
- `ledger.yml`, `governance-guard.yml`, the `dev-ledger` branch,
  `milestone-gate.yml`, `release-gate.yml`: the ledger, the guard and the
  advanced workflow infrastructure are deferred.
- Module `SPEC.md` files and the test folders: no application exists (DR-0002).

## Step 12: recording and archival of the Stage 0 report

Recording, inside Stage 0, nothing pushed:

1. Pull request 3 is merged and `repository-validation-main` is green on that
   merge.
2. The chat of step 12 takes T-120 as it is on `main`, writes the report into
   it and saves it at its local path on the owner's PC:
   `PCB_STUDIO\stage-0-foundation\tasks\T-120-stage-0-report.md`.
3. The report makes the two separate statements of locked step 12, each with
   its evidence links, and states the DR-0003 deferral separately.
4. The owner reads it in the chat. His acceptance date is written into the
   file. The SHA-256 of the file is written into the notes.

Archival, after Stage 0, not part of the locked sequence:

- It is the separate change `stage-0-archive`: after the owner accepted the
  report, before any implementation work, with its own plan and its own
  explicit start.
- One pull request. Its scope, all under `dev/changes/`:
  1. `CH/tasks/T-120-stage-0-report.md` replaced by the accepted local file,
     byte-identical;
  2. the final evidence lines of `CH/slices/S-03-pcbsim-reference.md` and of
     T-100, T-111 and T-112;
  3. every file of `CH/` moved unchanged to
     `dev/changes/archive/<date>-stage-0-foundation/` (workflow sections 4 and 5);
  4. the record files of `stage-0-archive` itself.
- It contains no governance path, no check file and no product file. The
  Windows checks name no file inside `CH/`, so the move changes no check.
- Checks: the Windows checks are green on the pull request.
- Review: one pass in a fresh read-only chat (workflow section 11). It confirms
  that T-120 equals the accepted file by SHA-256, that every moved file is
  unchanged apart from point 2, and that nothing outside `dev/changes/` is
  touched.
- Approval: the owner's label after the latest commit, and his merge.

## Sources read on 2026-12-12

GitHub documentation:

- [G1] `https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches`
- [G2] `https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule`
- [G3] `https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github`
- [G4] `https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows`
- [G5] `https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows`
- [G6] `https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax`
- [G7] `https://docs.github.com/en/actions/reference/runners/github-hosted-runners`
- [G8] `https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands`
- [G9] `https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks`

Git documentation:

- [K1] `https://git-scm.com/docs/git-read-tree`
- [K2] `https://git-scm.com/docs/git-merge`
- [K3] `https://git-scm.com/docs/git-merge-base`
- [K4] `https://www.kernel.org/pub/software/scm/git/docs/howto/using-merge-subtree.html`
- [K5] `https://git-scm.com/book/en/v2/Git-Internals-Git-Objects`

The third-party sources A to D are listed above with their commits.

## Consistency pass

Run on 2026-12-12 against the architecture (status table, section 1, risk R7,
section 15), workflow revision 4 (all sections), DR-0001, DR-0002, the locked
12-step sequence and the owner's decisions of 2026-12-12 (workflow section 7,
step 6). Read-only.

### Result

No blocking contradiction was found. No material licence, provenance or
data-integrity issue was found in planning; the audit of T-100 has five stop
conditions for what is still unknown.

### What was checked mechanically

| Check | Result |
|---|---|
| Every outcome maps to a task; every task serves an outcome | 10 outcomes, 11 tasks: complete |
| Every locked step is mapped | Steps 1 to 12: complete |
| Every listed file is owned by a task of its unit | Root commit 1 file; pull request 1: 24 new; pull request 2: 5 new, 7 changed; pull request 3: 7 new, 12 changed. All owned; the three review files are written by the review chat |
| Every allowed path appears in a file list | Complete. Two declared exceptions: the proof branch of T-090 and the local file of T-120 |
| Dependencies point to earlier tasks only | Complete |
| Classes equal the owner's decision | 4 fallback, 7 `docs-only`; each fallback task carries the two statements |
| Every technical assumption has a verdict and a source; none is `conflicts` | 29 rows: 21 `holds`, 8 `unknown`. Every `unknown` is settled by a task its dependents depend on, by the owner, or by observation with a stop rule |
| Every quotation of 25 or more characters is word for word in its source | 96 quotations in the plan and the two decision records: all found |
| The plan states no licence for PCBSim and names no application language or stack | Nothing found |
| Acceptance criteria | 89, in 11 tasks |

A behaviour-changing task would need declared behaviour tests. Stage 0 has no
such task: see CP-1.

### Findings

| ID | Finding | Basis | Handling in the plan |
|---|---|---|---|
| CP-1 | Four tasks carry `behaviour-change` as a fallback label. No behaviour test is declared anywhere | Workflow 9.2: "It applies to tasks of implementation slices; governance changes are judged under section 12 as before."; workflow section 20; DR-0002; owner's decisions 2 and 3 | Each fallback task says that the label is not a claim of changed product behaviour and that no RED and no GREEN is claimed |
| CP-2 | Three testing obligations of architecture section 15 cannot be met in Stage 0 | Architecture section 15, rules for every stage | DR-0003, draft. Its written text must be accepted by the owner before T-040 starts |
| CP-3 | The Stage 0 row of architecture section 15 lists "test pipeline on GitHub". Stage 0 builds the pipeline; no test runs in it | Architecture section 15; DR-0002 | One paragraph in DR-0003 states this. It was added after the draft the owner saw; he accepts or strikes it |
| CP-4 | Three sentences of workflow sections 8 and 8.1 cannot hold for the 196 imported commits | Workflow sections 8 and 8.1 | DR-0004, draft; its final text is shown at step 10 |
| CP-5 | Workflow section 2 describes `claude-skills` as concept only; nine rows show taken or adapted wording | Workflow section 2; the attribution evidence | Unresolved future governance issue. The workflow is not edited. Recorded here, in the notices file and in the notes |
| CP-6 | Workflow section 9 names the occasions of tier 1: "Every push to a slice branch; every pull request when it is opened, updated or its labels change". The first version of this plan followed locked step 7 only | Workflow section 9; locked step 7; the owner's correction at plan approval on 2026-12-12 | `pr-checks.yml` carries every occasion of section 9; `main-checks.yml` handles pushes to `main`. A commit of a slice branch with an open pull request gets two results with one name; this is observed at pull requests 2 and 3 (assumption A29) |
| CP-7 | Pull requests 2 and 3 change the governance set, so their own runs are made under the definitions of the candidate | Workflow section 10.2, rule 5; section 12, rule 4; section 20 | The run is evidence for the owner. The verdict is his label after the latest commit and his merge |
| CP-8 | The lifecycle words assume a check run and a merge for every task | Workflow section 5; section 20 | The proposal defines VERIFIED and ACCEPTED for T-040, the tasks of S-01, T-090 and T-120. Hand verification is never called a check run |
| CP-9 | Workflow 10.3, item 1, starts from a green state. The branch of S-02 has a parent without any check result | Workflow 10.3; the owner's rule 2 | A red run is handled from the first one |
| CP-10 | Step 9 opens a failure chain, and it attempts a direct push although the root commit is "the only direct push ever" | Workflow 10.3, items 1 and 4; section 13; locked step 9; owner's decision 4 | One authorized repair attempt A1 closes the chain. The direct push must be refused; if GitHub accepted it, work stops |
| CP-11 | The plan uses paths and one branch that workflow section 4 does not name: `README.md`, `docs/licences/`, `reference/pcbsim/`, and the branch `proof/stage-0-foundation-T-090` | Workflow section 4; locked steps 4, 9, 10 and 11 | The locked sequence requires what they hold. No path that section 4 names is changed |
| CP-12 | "One slice branch from the latest green `main`": the branch of S-01 starts from the root commit, which has no check result | Workflow section 8 | Covered by DR-0003: no check exists before pull request 2 |
| CP-13 | Tier 1 of the workflow holds style checks, tests and the trusted verdict. In Stage 0 it holds repository validation only | Workflow sections 9 and 20 | The licence check of tier 1 is done by hand in T-063 and T-100 |
| CP-14 | Pull request 1 holds more than locked step 6 lists: DR-0003, the notices file and the review file | Locked step 6; workflow sections 2 and 11 | Owner's decisions 7, 9 and 10 |
| CP-15 | Locked step 7 says "one Windows job"; the plan has two workflow files with one job each | Workflow section 4; owner's decision 11 | Equivalent inline commands; distinct job names; T-072 AC3 |
| CP-16 | Pull request 3 holds more than locked step 11 lists: DR-0004, the audit files, the SHA-256 list and the proof record of step 9 | Locked steps 9 to 11; workflow 8.1, step 1 | Owner's decisions 5 and 8 |
| CP-17 | The architecture status table names DR-0001 and DR-0002 only | Architecture status table | Not edited. `AGENTS.md` names the records and points to their folder (owner's decision 12) |
| CP-18 | The owner's PC should hold only short notes and a temporary copy. The plan files are local until pull request 1, and the report is local at step 12 | Architecture section 1, row 2; workflow section 1 | Locked step 2 and owner's decision 6. Hand verification uses `git` and hash commands only; nothing is built or tested on the PC |
| CP-19 | The session procedure names `devflow.py status` and `brief` | Workflow section 14 | Done by hand (workflow section 20) |
| CP-20 | DR-0001 and DR-0002 end with "not yet applied" | The two records | They enter byte-identical, so the line stays. The label is recorded in the slice file of S-01 |
| CP-21 | A red `main` after pull request 2 or 3 would need a pull request outside the locked three | Workflow 9.1; the locked sequence | Work stops and the owner decides |
| CP-22 | Outside Stage 0 the workflow's `docs-only` tasks arrive without tests | Architecture section 15; workflow 9.2 | Named as open risk R-10. Not resolved here (owner's decision 7) |
| CP-23 | Workflow sections 10.3 to 10.5 must be quoted, never paraphrased | The owner's limit | The plan quotes them or points to them. The mechanical quotation check found every quotation word for word |

### Approval

The owner accepted the written text of DR-0003 and the draft of DR-0004 and
approved this plan on 2026-12-12, with one correction: finding CP-6. The
correction is incorporated in this file, in the proposal, in the slice files
of S-02 and S-03 and in T-072, T-090 and T-111. Approval of the plan is not
permission to carry it out.

### Plan change of 2026-12-18

The owner's decisions of 2026-12-18 (proposal, "Owner decisions of 2026-12-18
that change this plan") change T-100, T-112, the proposal, this design and the
slice file of S-03. The mechanical checks were run again on 2026-12-18 on the
changed plan, read-only. The tables above keep the result of 2026-12-12.

| Check | Result on 2026-12-18 |
|---|---|
| Every outcome maps to a task; every task serves an outcome | 10 outcomes, 11 tasks: complete. O7 is extended and stays with T-100 |
| Every listed file is owned by a task of its unit | Pull request 3: the 264 files of `reference/pcbsim/`, 18 other new files and 12 changed files. The 12 new files of the supplementary licence documents and the corresponding source belong to T-100. `proposal.md` changes only in the plan-change commit (`Task: none`, `Kind: plan`), which also changes the plan text of T-100, T-112, S-03 and this design |
| Every allowed path appears in a file list | Complete. T-071 stays in the allowed paths of T-100; its file changes only if the owner accepts T-071 separately |
| Dependencies point to earlier tasks only | Complete; no dependency changed |
| Classes equal the owner's decision | 5 fallback (T-071, T-072, T-090, T-100, T-111), 6 `docs-only`; each fallback task carries the two statements of CP-1 |
| Every technical assumption has a verdict and a source; none is `conflicts` | 30 rows: 21 `holds`, 9 `unknown`. A30 is new; T-100 settles it before the commit that relies on it |
| Every quotation of 25 or more characters is word for word in its source | The quotations added on 2026-12-18: all found |
| The plan states no licence for PCBSim and names no application language or stack | Nothing found. Licences of bundled components are named where the owner's decisions of 2026-12-18 name them. The WebAssembly binary and the npm package are named only as a bundled component of PCBSim and its source, not as PCBStudio's stack |
| Acceptance criteria | 91, in 11 tasks: AC13 of T-100 and AC7 of T-112 are new |
| Changed paths of pull request 3 against `main` | 294 expected; 295 if T-071 is accepted separately |

Findings of this pass:

| ID | Finding | Basis | Handling in the plan |
|---|---|---|---|
| CP-24 | O10 says that the repository holds no application code, build file, test framework or dependency. `reference/pcbsim/` holds PCBSim's code, and the two archives hold third-party code in packed form | O10; locked step 11; the owner's decisions of 2026-12-18 | O10 is not changed. It is read as PCBStudio's own application: the copy and the archives are third-party material, kept unchanged and never built, run or used as a dependency |
| CP-25 | `docs/licences/third-party/` and `reference/corresponding-source/` are not named in workflow section 4, and five of the new files have names that begin with `LICENSE` or `COPYING` | Workflow section 4; rule (d) of the Windows job | As CP-11: no path that section 4 names is changed. Rule (d) reads only the repository root, so these files below the root do not trip it |
| CP-26 | The commit that brings an archive in carries `Origin:`, and workflow 8.1 asks for a matching row "in the design and in the module's `SPEC.md`". No module receives the archives, so no `SPEC.md` exists; DR-0004 covers this case only for the PCBSim import | Workflow 8.1, step 6 and "Mechanical"; DR-0004 | As for the reference copy (DR-0004: "The reference copy is not a module."), the two origin rows in this design and `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` are the origin record. The workflow and DR-0004 are not edited |

The owner approved the exact text of this change before it was committed.
Approval of the change is not permission to carry it out.

### Plan change of 2026-12-19

The owner's decision of 2026-12-19, after the finding that runs on the branch
of S-03 cannot make T-100 VERIFIED while DR-0004 is missing from `main`. It
changes the proposal, this design, the slice file of S-03 and the plan text of
T-100. No task is added, and no step of the locked sequence is added or moved:
the governance pull request belongs to step 10.

| Check | Result |
|---|---|
| Changed paths of the governance pull request against `main` | 1: DR-0004 |
| Changed paths of the branch of S-03 against `main` after it takes `main` in | 23 |
| Changed paths of pull request 3 against `main` | 293 expected; 294 if T-071 is accepted separately |
| Merged pull requests of Stage 0 | Four: GitHub #1 (pull request 1) and GitHub #2 (pull request 2), merged; GitHub #4 (the governance pull request of DR-0004) and GitHub #5 (pull request 3), both expected. GitHub #3, the proof pull request of step 9, was closed unmerged |
| Earlier records | Records written before 2026-12-19 that name pull request 3 "expected GitHub #4" keep their wording |

Findings of this pass:

| ID | Finding | Basis | Handling in the plan |
|---|---|---|---|
| CP-27 | DR-0004 is in the governance set and is not on `main`. No run on the branch of S-03 counts as evidence, so T-100 cannot become VERIFIED; runs 50288659656 and 50294227409 do not count | Workflow section 10.2, rule 5; section 5; section 12, rules 2, 4 and 7 | DR-0004 travels alone in a governance pull request before pull request 3. After its merge and a green `repository-validation-main`, the branch of S-03 takes `main` in, and the run on that commit counts. The workflow is not edited |
| CP-28 | Workflow section 20 lets Stage 0 pull requests carry governance files together with the other Stage 0 files; this pull request holds one governance file only | Workflow section 20; section 12, rules 2 and 4 | Read narrowly: section 20 permits pull requests that mix governance and other files; it does not prohibit a dedicated governance-only pull request that meets section 12, rule 2. This one holds only DR-0004, a decision record of the type governance change, and needs the owner's label after the latest commit and his merge, as section 20 requires. The workflow is not edited |
| CP-29 | The proposal excluded "A fourth merged pull request inside Stage 0" | Proposal, "Out of scope"; T-120, "Rejected approaches" | Narrowed by the owner on 2026-12-19: excluded is any merged pull request other than pull requests 1, 2 and 3 and this governance pull request. It belongs to step 10, so the locked sequence gains no step, and Stage 0 has four merged pull requests |
| CP-30 | The locked sequence asks for a review pass in a fresh read-only chat before every merge. Workflow section 11 writes one review per slice to `reviews/S-NN.md` in its own commit, and this pull request may hold only governance paths | The locked sequence; workflow section 11; section 12, rule 2; section 20 | The review pass runs in a fresh read-only chat before the merge. Its verdict is posted on the pull request as the owner's comment and recorded in T-100. Section 20: "Until automated enforcement exists, attempts and evidence are recorded in the task file or the pull request." No path is added to the pull request |

The owner approved the exact text of this change before it was committed.
Approval of the change is not permission to carry it out.

### Plan change for step 11 (owner's decisions of 2026-12-18 and 2026-12-20)

The owner's decision of 2026-12-18 on the order inside step 11 (Option A) and
his decisions of 2026-12-20 (proposal, "Owner decisions of 2026-12-18 and
2026-12-20 on the order inside step 11"). The change is the first activity of
step 11. It changes the proposal, this design, the slice file of S-03 and the
plan text of T-111 and T-112. No task is added and no new repository path is
created: the existing task file of T-111 becomes one more changed path, so the
comparison of the branch of S-03 with `main` goes from 23 to 24 paths. No step
of the locked sequence is added or moved. The mechanical checks were run again
on 2026-12-20 on the changed plan, read-only.

Step 11 has seven planned pushes, listed in the slice file of S-03. Pull
request 3 is this plan's name for the pull request of S-03; on GitHub it is
expected as #5, and GitHub #3 is the proof pull request of step 9, closed
unmerged. The owner opens pull request 3 after the sixth push. The review pass
runs in a fresh, separate, read-only chat against the open pull request and
the branch; that chat returns its verdict and writes nothing to the
repository. The execution session records the verdict in `CH/reviews/S-03.md`,
in its own commit, as the seventh push; that commit and the runs on it are
part of the final evidence. A red run halts forward progress while the failure
is diagnosed and is handled under workflow sections 10.1 to 10.5 as written
("Failure modes"). Nothing in this change replaces that procedure.

| Check | Result on 2026-12-20 |
|---|---|
| Dependencies point to earlier tasks only | Complete. The order in S-03 is T-100, T-112, T-111. T-112 depends on T-100; T-111 depends on T-100 and T-112; T-120 is unchanged |
| At most one task in progress per slice | Kept: T-112 is VERIFIED before T-111 starts |
| Governance set | This change touches no path of the governance set. At `93db3f2420d5db2fbd2f576b357cbbc113c640d6`, the commit before it, the governance set of the branch of S-03, 9 entries, is identical to the one on `main` at `6056cd256cb4f444c36225bb834605bad7eb3611` |
| Changed paths of the branch of S-03 against `main` after this change | 24: the 23 of 2026-12-19 and the task file of T-111, an existing path |
| Changed paths of pull request 3 against `main` | 293 expected; 294 if T-071 is accepted separately. Unchanged |
| Acceptance criteria | 91, in 11 tasks. AC1 and AC4 of T-112 are reworded; none is added or removed |
| Every technical assumption has a verdict and a source; none is `conflicts` | 32 rows: 30 `holds`, 2 `unknown` (A26 and A29, unchanged). A31 and A32 are new and settle what the reference-integrity step relies on |
| Every quotation of 25 or more characters is word for word in its source | The quotations added on 2026-12-20: all found |

Findings of this pass:

| ID | Finding | Basis | Handling in the plan |
|---|---|---|---|
| CP-31 | T-111 adds the reference-integrity step to both workflow files, which are in the governance set. From that commit no run of pull request 3 counts as evidence, so under rule 5 alone T-111 could not become VERIFIED and S-03 could not reach IN_REVIEW before the merge. Unlike DR-0004 (CP-27), the step cannot reach `main` alone and ahead of the import: without `reference/pcbsim/` it fails, so a pull request that held only the step could not pass its own required check | Workflow section 10.2, rule 5; section 5; section 12, rules 2 and 4; section 20; CP-7; assumption A11; T-111, AC6, AC7 and AC9; locked step 11 | T-112 is carried out first and becomes VERIFIED on a run that counts. The integration commit of T-111 is pushed before the step, and the run on it counts. Every run from the step on, the runs on the review-record commit among them, is recorded as a run under unverified definitions and as evidence for the owner. By the owner's ruling of 2026-12-20, for T-111 and S-03 only and word for word in T-111, T-111 may be recorded VERIFIED and S-03 may enter IN_REVIEW in pull request 3 once the non-run acceptance evidence is hand-verified. Two gates stay separate. Before his label, every run already started by the planned pushes, by the opening of pull request 3 and by the review commit is read and verified green, with every other gate that precedes the label. His label starts one more run, which is read and verified green before his merge and is not a condition for the label. The first run that counts for the changed definitions is the run of `repository-validation-main` on the merge commit of pull request 3. Rule 5 and the workflow are not edited, and the ruling is no general exception |
| CP-32 | With T-112 before T-111, the inventory and the notices are written while `reference/pcbsim/` does not exist. AC1 of T-112 listed the PCBSim reference copy as an item in the repository, and AC4 asked for the path of PCBSim's licence file inside `reference/pcbsim/` | The owner's decisions of 2026-12-18 (Option A) and 2026-12-20; T-112, AC1 and AC4 | Both files describe the audited PCBSim source snapshot by its approved source commit and the audit evidence. Paths are given relative to that snapshot. A future destination under `reference/pcbsim/` is stated separately, with the statement that it does not exist until T-111 imports the snapshot, and never as an existing path |
| CP-33 | This design said that the review chat writes `CH/reviews/S-NN.md` in its own commit and that the review file is written by the review chat and by no task | "Approach"; "Data and state"; workflow section 11; the owner's decision of 2026-12-20 | For S-03 the review chat returns its verdict and writes nothing to the repository; the execution session records the verdict in `CH/reviews/S-03.md`, in its own commit, as the seventh planned push. Workflow section 11 asks for one review per slice in a fresh chat, read-only, and for the verdict in `reviews/S-NN.md` in its own commit; both hold. The records of S-01 and S-02 are unchanged, and the workflow is not edited |
| CP-34 | The reference-integrity step needs the source commit and its history in the runner's repository. The Windows job uses no checkout action; it fetches the ref of the event itself | T-111, AC6; "The Windows job", item 1; assumptions A19, A31 and A32 | The fetch has no depth limit and no filter, so the history of the commit of the event is complete (A31). The step does not rely on that silently. It is NOT EVALUATED if git reports a shallow repository or ends with an error itself, and FAILED if the source commit is not in that history, is not a commit or is not an ancestor (A32). In every such case the job fails. On GitHub this is first observed by the run after the step is pushed |

The owner approved the exact text of this change before it was committed.
Approval of the change is not permission to carry it out.
