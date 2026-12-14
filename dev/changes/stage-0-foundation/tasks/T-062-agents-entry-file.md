# T-062: AGENTS.md, the entry file

```
id: T-062   slice: S-01   status: IN_PROGRESS   depends_on: [T-061]
arch_refs: [status table]
allowed_paths: [AGENTS.md,
                records: dev/changes/stage-0-foundation/tasks/T-062-agents-entry-file.md, dev/changes/stage-0-foundation/slices/S-01-documents.md]
class: docs-only
```

Locked step 6. Class reason: documentation of rules; no code and no test. No
program in the repository takes it as input: workflow section 1 says "nothing
loads by itself", and instruction files are followed by discipline.

## Outcome

`AGENTS.md` is the entry file of the repository. It carries the owner's rules
word for word and tells a reader where everything else is.

## Out of scope

Role files, a context map, an index. Any rule text in new words. Any text taken
from the entry files of other projects.

## Acceptance criteria

- **AC1.** It carries the owner's strict rules 1 to 8 word for word, as they
  stand in `SESSION_NOTES.md`.
- **AC2.** It carries the chat protocol word for word.
- **AC3.** It carries the behaviour-test convention of workflow section 9.2 as
  a quotation: "To make a missing symbol fail inside the test and not while the
  file is loaded, a behaviour test obtains the symbol under test inside its own
  body."
- **AC4.** Name map. It says that `PCBStudio_FOUNDATIONAL_ARCHITECTURE_v1.md`
  is `docs/architecture/ARCHITECTURE.md`, that
  `PCBStudio_AI_DEVELOPMENT_WORKFLOW_v1.md` is `dev/WORKFLOW.md`, and that
  `PCBStudio_MASTER_RESEARCH_AND_DECISIONS.md` is not in the repository and
  stays unchanged on the owner's PC.
- **AC5.** Decision records. It names DR-0001, DR-0002 and DR-0003 with their
  paths and says that `docs/architecture/decisions/` is the complete list. The
  architecture status table is not edited (owner's decision 12).
- **AC6.** Routing. It points to `dev/WORKFLOW.md` for every procedure, to its
  section 20 for the light form of Stage 0, and to its sections 10.3 to 10.5
  for the three-attempt rule. It does not restate sections 10.3 to 10.5 in its
  own words.
- **AC7.** It quotes the owner's sentence: "Explicit architecture statements
  are never reinterpreted: a decision record supersedes or defers them by
  name."
- **AC8.** Any further rule text is a quotation with its source. Nothing is
  paraphrased.
- **AC9.** It selects no application language, stack or licence. It says that
  PCBStudio's licence is pending (DR-0001) and that Stage 0's checks are not
  application build or test results (DR-0002), by quotation or pointer.
- **AC10.** Wording of third parties reaches it only through quotations of the
  workflow; `THIRD_PARTY_NOTICES.md` covers those (T-063).

## Behaviour tests

Not applicable (class `docs-only`).

## Test changes

None. No test exists.

## Verification commands and tier

Tier: none exists before pull request 2. By hand (DR-0003): each quoted block
is compared, character by character after joining wrapped lines, with
`SESSION_NOTES.md` or `dev/WORKFLOW.md`; the result is recorded. The review
pass repeats the comparison.

## Attempt log

None.

## Rejected approaches

- A longer entry file with summaries of the workflow: a summary is a second
  wording of a rule.
- Adapting the `AGENTS.md` of another project: not needed, and it would add
  third-party text.

## Evidence

```
Implemented (commit):
Checks passed: none exists; hand verification:
Accepted (merge commit of pull request 1):
```
