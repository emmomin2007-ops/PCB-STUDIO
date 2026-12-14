# T-061: documents and plan

```
id: T-061   slice: S-01   status: IN_PROGRESS   depends_on: [T-040]
arch_refs: [status table, sections 1 to 16 (unchanged)]
allowed_paths: [docs/architecture/ARCHITECTURE.md, docs/architecture/decisions/DR-0001-licence-clarification.md,
                docs/architecture/decisions/DR-0002-application-bootstrap-deferred.md,
                docs/architecture/decisions/DR-0003-stage-0-test-rule-deferred.md, dev/WORKFLOW.md,
                dev/changes/stage-0-foundation/**]
class: docs-only
```

Locked step 6. Class reason: documentation and records; no code, no test, and
no file that a program in the repository takes as input.

## Outcome

The accepted documents and the approved plan are in the repository at the paths
of workflow section 4, unchanged.

| Local file in `PCB_STUDIO\` | Repository path | SHA-256 |
|---|---|---|
| `PCBStudio_FOUNDATIONAL_ARCHITECTURE_v1.md` | `docs/architecture/ARCHITECTURE.md` | `f3aa608d01f356ee92ec3fe6746aea9d3950c813522d6dd2292c7faf3eb3d409` |
| `PCBStudio_AI_DEVELOPMENT_WORKFLOW_v1.md` | `dev/WORKFLOW.md` | `d0343114058f4190c3a299571488f95961993beac88a6df66b9cd7f768667a7c` |
| `DR-0001-licence-clarification.md` | `docs/architecture/decisions/DR-0001-licence-clarification.md` | `fc7ad9dc0c9c1ea1a1a12cb98908da0cfa77983f2694871e0ec53b899d792ddf` |
| `DR-0002-application-bootstrap-deferred.md` | `docs/architecture/decisions/DR-0002-application-bootstrap-deferred.md` | `0fb02af10204f3b0c49e003a53f6ffa3bd1e5dedd509ef52ed414b4a03bba929` |
| `DR-0003-stage-0-test-rule-deferred.md` | `docs/architecture/decisions/DR-0003-stage-0-test-rule-deferred.md` | `964f98d7dd7b4996e2fe65b14c705535d8114175f63c3ca6d806ca21d8de7113` (accepted 2026-12-12) |
| `stage-0-foundation\` (16 files) | `dev/changes/stage-0-foundation/` | recorded in `SESSION_NOTES.md`, "TASK 2 RESULT", at the approval of 2026-12-12 |

## Out of scope

Any edit of these documents. `AGENTS.md` (T-062). The notices file (T-063). Any
file that workflow section 20 excludes from Stage 0.

## Acceptance criteria

- **AC1.** Each of the four accepted documents in the branch has the SHA-256
  of the table above.
- **AC2.** The file names of the decision records are unchanged, because the
  architecture status table names two of them by file name.
- **AC3.** DR-0003 in the branch is byte-identical to the text the owner
  accepted.
- **AC4.** The plan files in the branch are the files the owner approved. They
  differ only in status and evidence lines and in the records of T-040, OA-03
  and OA-05. Every such difference is listed in the pull request text.
- **AC5.** This task adds only files inside its allowed paths. When the slice
  is complete, the changed files against `main` equal the file list of the
  design, "Pull request 1".
- **AC6.** Every commit carries its trailers and the noreply identity.

## Behaviour tests

Not applicable (class `docs-only`).

## Test changes

None. No test exists.

## Verification commands and tier

Tier: none exists before pull request 2. The task is verified by hand
(DR-0003), and the review pass repeats it from GitHub:

```
git diff --name-status <root commit>..<branch head>
git cat-file blob <branch head>:<path>           (SHA-256 of these bytes, for each document)
git log --format=fuller <root commit>..<branch head>
```

## Attempt log

None.

## Rejected approaches

- Keeping the local file names in the repository: workflow section 4 names
  `ARCHITECTURE.md` and `WORKFLOW.md`.
- Rewriting the workflow into a second, "operational" version: not in the
  locked plan.
- Editing a document so that its inner references match the new paths: the
  documents are frozen; `AGENTS.md` carries a name map instead (T-062).

## Evidence

```
Implemented (commit):
Checks passed: none exists; hand verification:
Accepted (merge commit of pull request 1):
```
