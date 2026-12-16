# T-062: AGENTS.md, the entry file

```
id: T-062   slice: S-01   status: ACCEPTED   depends_on: [T-061]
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
Implemented (commit): efd08d5dfca85e9887311bb443c9443be227ac8a (C4, AGENTS.md), made on 2026-12-14
Checks passed: none exists; hand verification: recorded below on 2026-12-14 (done by hand; not a check run). AC1 to AC9 are met; AC10 is met in its first clause, and its second clause is DUE, not MET (owner's ruling of 2026-12-14)
Accepted (merge commit of pull request 1): 7dd824b2edc50d5a1dc4fd4f3d87e1cdd7272115, the owner's merge of 2026-12-14 at 13:38:38 UTC, after his label owner-approved at 13:32:44 UTC; the evidence of the label and of the merge commit stands in the slice file of S-01. The second clause of AC10, recorded above as DUE, was satisfied on 2026-12-14 with 8e8201bc437ed1c1872207da13a1d5c7b7675eb2 (C7), when T-063 became VERIFIED; it is recorded in the record of T-063, part G
```

Hand verification record (DR-0003: done by hand; this is not a check run).
Date: 2026-12-14. All times are UTC.

```
C4 and C5 are the fourth and fifth commit of the branch
slice/stage-0-foundation-S-01, counted from the root commit
eb81b8b1131e380cad819b72a48dba84e721ac66.
C4 = efd08d5dfca85e9887311bb443c9443be227ac8a   (Kind: docs)
C5 = the status commit that adds this record. A file cannot hold the id
     of the commit that contains it, so C5 is named in the text of pull
     request 1 and not here.

A. BASIS OF THE STATUS WORD "VERIFIED"
The proposal of this plan ("Units without a merge or without a check")
ties VERIFIED for the tasks of S-01 to the review verdict. The owner
ruled otherwise. The proposal is not edited.
Ruling 1 (2026-12-12, as recorded in the session notes), word for word:
  "(P1) T-061, T-062 and T-063 are executed one after the other. Only
  one task may be IN_PROGRESS at a time. Each task is marked VERIFIED
  when its own acceptance criteria and hand-verification evidence are
  complete; then the next READY task starts. After all three are
  VERIFIED, the independent S-01 review runs. T-071 records the
  acceptance of S-01 after the merge of pull request 1, as planned."
Ruling of 2026-12-14 for this task (the owner's choice A, given in the
chat before the task was started), word for word, between the two lines
of dashes:
  ----
  For T-062 AC10, its second clause ("THIRD_PARTY_NOTICES.md covers
  those") is an S-01 slice-completion obligation dependent on T-063.

  T-062 may be marked VERIFIED at C5 when all its other acceptance
  criteria and hand-verification evidence are complete.

  The second clause must remain explicitly DUE, not MET, until T-063 is
  VERIFIED and THIRD_PARTY_NOTICES.md has been verified to cover the
  relevant third-party wording. It must be satisfied before the S-01
  review is considered complete.

  This is a narrow clarification for T-062 only. It does not change the
  acceptance criteria or verification rules for other tasks.
  ----
He ordered this ruling to be recorded word for word in this record. No
architecture or workflow document was edited.

B. THE TEXT AND THE OWNER'S APPROVAL
The complete text of AGENTS.md was shown to the owner in the chat before
anything was written, with its size and its SHA-256:
  8713 bytes
  0bced18ca71857d7f78d0f8a592dc148a26fe12a0a0b63c24f094620e50b1742
He answered: "I approve the proposed AGENTS.md exactly as shown." and
gave the start for this task.
09:20:39  AGENTS.md was written in the temporary copy from these bytes.
          SHA-256 of the working file, before the commit: the value
          above. SHA-256 of the staged file: the value above. The blob
          id in the index equals the id computed independently from the
          approved bytes. The status word of this file went from READY
          to IN_PROGRESS in the same commit.
$ git cat-file blob efd08d5dfca85e9887311bb443c9443be227ac8a:AGENTS.md      (SHA-256 of these 8713 bytes)
0bced18ca71857d7f78d0f8a592dc148a26fe12a0a0b63c24f094620e50b1742
$ git ls-tree efd08d5dfca85e9887311bb443c9443be227ac8a -- AGENTS.md
100644 blob cfbb4c7d1d114e5730554e969d3d5f85317643fe	AGENTS.md

C. THE COMMIT C4
$ git show --stat --format=fuller efd08d5dfca85e9887311bb443c9443be227ac8a
commit efd08d5dfca85e9887311bb443c9443be227ac8a
Author:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
AuthorDate: Mon Dec 14 14:50:48 2026 +0530
Commit:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
CommitDate: Mon Dec 14 14:50:48 2026 +0530

    Add AGENTS.md, the entry file
    
    It carries the owner's rules 1 to 8 and the chat protocol word for
    word, the behaviour-test convention of workflow section 9.2 as a
    quotation, the name map, the decision records and the routing. T-062
    is IN_PROGRESS.
    
    Change: stage-0-foundation
    Slice: S-01
    Task: T-062
    Kind: docs

 AGENTS.md                                          | 169 +++++++++++++++++++++
 .../tasks/T-062-agents-entry-file.md               |   2 +-
 2 files changed, 170 insertions(+), 1 deletion(-)
Checked on the commit object: author and committer are
emmomin2007-ops with the noreply address of OA-03; the commit holds no
other address; one parent, da6fc31f68ff10a157ab13d3f434f05dbea511da;
no signature; the message equals the text the owner approved, byte for
byte; git reads exactly the four trailers.
$ git diff --name-status da6fc31f68ff10a157ab13d3f434f05dbea511da..efd08d5dfca85e9887311bb443c9443be227ac8a
A	AGENTS.md
M	dev/changes/stage-0-foundation/tasks/T-062-agents-entry-file.md
Both paths lie inside the allowed paths of this task. The commit adds no
role file, no context map and no index.

D. COMPARISON OF THE QUOTED BLOCKS (09:21:17), ON THE BYTES OF C4
Method of this task file: each quoted block is compared, character by
character after joining wrapped lines, with its source. The repository
documents were read from C4. SESSION_NOTES.md was read on the owner's PC;
it is not in the repository.
 1  equal  Section 1 of the file, the rules (35 lines)
           <-> SESSION_NOTES.md, "STRICT RULES FROM THE OWNER": line for
           line; only the "## " in front of the heading is dropped
 2  equal  Section 1, rule 7
           <-> dev/WORKFLOW.md, section 7 (the quotation of rule 7)
 3  equal  Section 1, rule 8
           <-> dev/WORKFLOW.md, section 14 (the quotation of rule 8)
 4  equal  Section 2, the chat protocol (19 lines)
           <-> SESSION_NOTES.md, "CHAT PROTOCOL": line for line; only
           the "## " is dropped
 5  equal  Section 2, the chat protocol (19 lines)
           <-> dev/WORKFLOW.md, section 14, the fenced block: line for
           line
 6  equal  Section 2, how the quotations are read
           <-> dev/WORKFLOW.md, section 14
 7  equal  Section 3, the behaviour-test convention
           <-> dev/WORKFLOW.md, section 9.2
 8  equal  Section 3, the licence of PCBStudio
           <-> dev/WORKFLOW.md, section 2
 9  equal  Section 3, the application language and stack
           <-> dev/WORKFLOW.md, section 18
10  equal  Section 3, the checks of Stage 0
           <-> dev/WORKFLOW.md, section 20
11  equal  Section 5, the owner's decision on the status table
           <-> dev/changes/stage-0-foundation/proposal.md, "Owner
           decisions of 2026-12-12 that this plan applies", item 12
12  equal  Section 5, the owner's sentence on the architecture
           <-> SESSION_NOTES.md, the owner's clarification 8 of
           2026-12-12
13  equal  Section 3, the licence of PCBStudio
           <->
           docs/architecture/decisions/DR-0001-licence-clarification.md
14  equal  Section 3, the checks of Stage 0
           <->
           docs/architecture/decisions/DR-0002-application-bootstrap-deferred.md
15  equal  Section 3, the behaviour-test convention
           <-> this task file, AC3
16  equal  Section 5, the owner's sentence on the architecture
           <-> this task file, AC7

E. OTHER CHECKS ON THE BYTES OF C4
- The text of the file outside its two fenced blocks and its seven
  block quotations was read line by line. It holds labels, pointers to
  documents and sections, the name map, the list of the decision
  records and statements about the file itself. It states no rule. This
  is a reading. As an aid: the only runs of five words that this text
  shares with dev/WORKFLOW.md are a section title used as a routing
  label ("Bringing in existing code (PCBSim and other sources)") and a
  source citation.
- The file shares no run of five words with sections 10.3 to 10.5 of
  dev/WORKFLOW.md.
- The file names no programming language, no application stack and no
  licence.
- Of the evidence rows A1 to D9 of the design, only the wording of row
  D9 is in the file. It stands inside the quotation of section 9.2.
- At C4, docs/architecture/decisions/ holds exactly DR-0001, DR-0002 and
  DR-0003. docs/architecture/ARCHITECTURE.md has the SHA-256 recorded
  in T-061: the status table is not edited. The master research
  document is not in the tree.
- The changed files against main at C4: 22, all added.

RESULT, CRITERION BY CRITERION (at C4, before C5 was made)
AC1 met: part D, row 1.
AC2 met: part D, rows 4 and 5.
AC3 met: part D, rows 7 and 15.
AC4 met: section 4 of the file, rows 1 to 3. Both repository paths
         exist at C4.
AC5 met: section 5 of the file; part D, row 11; part E.
AC6 met: section 6 of the file, rows 1 to 3; part E.
AC7 met: part D, rows 12 and 16.
AC8 met: part D (every quotation equals its named source) and part E
         (the reading of the text outside the quotations).
AC9 met: part E; the three quotations of section 3 (part D, rows 8 to
         10).
AC10, first clause, met: part E.
AC10, second clause: DUE, NOT MET. See part F.
The trailers and the noreply identity of C4: part C. C5 cannot be
described by a record that it contains. It is checked in the same way
immediately after it is made; the result is shown to the owner in the
chat and stated in the text of pull request 1.

F. DUE: NOT MET AT C5
AC10 reads: "Wording of third parties reaches it only through quotations
of the workflow; `THIRD_PARTY_NOTICES.md` covers those (T-063)."
Its second clause is not met at C5: THIRD_PARTY_NOTICES.md does not
exist. T-063 writes it.
By the owner's ruling of 2026-12-14 (part A) this clause is an
obligation of the completion of slice S-01 that depends on T-063. It is
DUE, not MET, until T-063 is VERIFIED and THIRD_PARTY_NOTICES.md has
been verified to cover the relevant third-party wording. For AGENTS.md
that wording is the sentence of workflow section 9.2 quoted in its
section 3 (row D9 of the design). The clause must be satisfied before
the review of S-01 is considered complete.
Where its fulfilment is recorded: in the record of T-063 and in the
text of pull request 1. T-063 may not change this file.
```
