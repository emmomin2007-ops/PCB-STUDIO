# T-071: placeholder notes

```
id: T-071   slice: S-02   status: VERIFIED   depends_on: [T-061]
arch_refs: [section 15 Stage 0 row (exit condition deferred by DR-0002)]
allowed_paths: [src/pcbstudio/README.md, tests/README.md,
                records: dev/changes/stage-0-foundation/tasks/T-071-placeholder-notes.md, dev/changes/stage-0-foundation/slices/S-02-repository-validation.md,
                acceptance records of S-01: dev/changes/stage-0-foundation/slices/S-01-documents.md,
                dev/changes/stage-0-foundation/tasks/T-061-documents-and-plan.md, dev/changes/stage-0-foundation/tasks/T-062-agents-entry-file.md,
                dev/changes/stage-0-foundation/tasks/T-063-third-party-notices.md]
class: behaviour-change
```

Locked step 7. **Class:** Fallback classification for an unclear class (workflow sections 8 and 9.2: "A missing or unclear class counts as `behaviour-change`."). It is not a claim that product behaviour changes. No class of section 9.2 fits this task.
Reason for "unclear": the two files are notes, so the task changes no code and
no test (DR-0002). But the commands of T-072 take exactly these two files as
input: each must exist and be the only file in its folder. The third condition
of `docs-only`, "no file that a program reads", is therefore not clearly met.

As the first task of pull request 2, this task also writes the acceptance
record of slice S-01, in a commit of `Kind: status` (design, "Data and state").

## Outcome

`src/pcbstudio/` and `tests/` exist, each with exactly one placeholder note.
They are placeholders, not a buildable application.

## Out of scope

Any code, build file, test framework or dependency. Any other file in these
folders. Any name of a language, framework or tool.

## Acceptance criteria

- **AC1.** `src/pcbstudio/README.md` exists. It is the only file under `src/`.
- **AC2.** `tests/README.md` exists. It is the only file under `tests/`.
- **AC3.** Each note says what DR-0002 says: "They are placeholders, not a
  buildable application." It says that the folder holds "no code, no build
  file, no test framework, no dependency", and that the first implementation
  slice selects the application stack. It names no language, framework or tool.
- **AC4.** The task adds no other file.

## Behaviour tests

None. Workflow section 9.2 applies to tasks of implementation slices. Stage 0 has no implementation slice (owner's decision of 2026-12-12). No RED and no GREEN is claimed.

## Test changes

None. No test exists.

## Verification commands and tier

Tier 1: `repository-validation` is green on the final commit of pull request 2.
Its placeholder rule requires AC1 and AC2. It is a repository check, not a
test of an application. By hand: the reviewer reads both notes against AC3.

```
git ls-tree -r --name-only <branch head> -- src/ tests/
```

## Attempt log

(chain, attempt, repair commit, original failed run, diagnosis file, checking run, result)

None.

## Rejected approaches

- An empty application package with a build file: withdrawn; DR-0002.
- Placeholder files of another kind (for example an empty source file): a
  source file is code.

## Evidence

```
Implemented (commit): 7cb95fb7a2686db1e90c20fecf842b39207b129f (K1, the acceptance evidence of S-01) and f0245a8736791947d94a7dc4c802a655b45c3d21 (K2, the two placeholder notes), both made on 2026-12-15
Checks passed (run link): none exists at this commit: the check enters the branch with T-072. Hand verification on 2026-12-15 (done by hand; this is not a check run): AC1 and AC2 are met: "git ls-tree -r --name-only f0245a8736791947d94a7dc4c802a655b45c3d21 -- src/ tests/" prints exactly src/pcbstudio/README.md and tests/README.md. AC3 is met: each note holds the sentence "They are placeholders, not a buildable application." and the words "no code, no build file, no test framework, no dependency", says that the first implementation slice selects the application stack, and names no language, framework or tool; SHA-256 of src/pcbstudio/README.md: e330019b9072d8198fcafdbcad6b45d8f7c55daa09b7b47bbf7de31a014ec456; SHA-256 of tests/README.md: 87e113f0822987aba56283605cf5d924605df7bc8b81ae5e6f466a1380c9fb6e. AC4 is met: K1 adds no file, K2 adds exactly these two files, and the commit that writes this line adds none. DUE, not MET: "repository-validation" green on the final commit of pull request 2. By the owner's ruling for T-071 (his heading: "T-071 verification ruling (2026-12-14)"; given in the chat on 2026-12-15) this is an obligation of the completion of slice S-02, and it must be satisfied before the review of S-02 is considered complete. The ruling is recorded in SESSION_NOTES.md and quoted word for word in the text of pull request 2
Accepted (merge commit of pull request 2; run of repository-validation-main):
```
