# T-063: third-party notices

```
id: T-063   slice: S-01   status: ACCEPTED   depends_on: [T-061]
arch_refs: [section 15 licence and distribution gate]
allowed_paths: [THIRD_PARTY_NOTICES.md,
                records: dev/changes/stage-0-foundation/tasks/T-063-third-party-notices.md, dev/changes/stage-0-foundation/slices/S-01-documents.md]
class: docs-only
```

Locked step 6, by the owner's decision 9. Class reason: documentation; no code,
no test, and no file that a program in the repository takes as input.

Basis: workflow section 2: "adapted MIT text carries its copyright notice in
`THIRD_PARTY_NOTICES.md`." The evidence is in the design, "Third-party text in
the documents of pull request 1".

## Outcome

`THIRD_PARTY_NOTICES.md` exists at the root. It carries the notices for the
third-party wording found in `dev/WORKFLOW.md`, with the attribution evidence.

## Out of scope

PCBSim's entry (T-112). Any statement about PCBStudio's own licence. Any edit
of the workflow.

## Acceptance criteria

- **AC1.** One entry for each of the four sources A, B, C and D of the design:
  repository address, commit, licence, the copyright line exactly as in the
  source's `LICENSE` file, and the licence's permission notice.
- **AC2.** The attribution evidence table of the design, rows A1 to D9, is
  included: source file, source text, the text in the workflow with its
  section, and the kind (verbatim, adapted, translated).
- **AC3.** When the task runs, each `LICENSE` file is read again at the source
  at the recorded commit. The notice text in our file is compared with it byte
  for byte; the SHA-256 of each source licence file is recorded here.
- **AC4.** The file states the method and its limit: runs of five or more
  identical words; 727 source files; paraphrase is not found by it. It states
  that nothing was found from the two repositories without a licence.
- **AC5.** The file records the unresolved governance issue: workflow section
  2 describes source D as "**Concept only**, written independently (MIT)", and
  rows D1 to D9 show wording that was taken or adapted. The workflow is not
  edited. The decision is the owner's.
- **AC6.** The file says that it is not legal advice.

## Behaviour tests

Not applicable (class `docs-only`).

## Test changes

None. No test exists.

## Verification commands and tier

Tier: none exists before pull request 2. By hand (DR-0003): the licence files
are fetched read-only from the four public repositories at the recorded
commits and compared; the rows of the evidence table are checked against the
source files and against `dev/WORKFLOW.md`. The review pass repeats this from
the public sources.

## Attempt log

None.

## Rejected approaches

- No notices file because the amounts are small: the workflow's own rule asks
  for the notice.
- Correcting the description of source D in workflow section 2: the workflow
  is frozen; a correction is a later governance change, if the owner wants it.

## Evidence

```
SHA-256 of each source LICENSE file as read (A, B, C, D): d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c (A), d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c (B), 0ef2788f38c5da571d5493eaa944745929d3814d9c56a22389ac418e310ba89f (C), 06dcddbb6908a0c6dd4a9e8ec822eea41d5a460a53089fecccc8a68049e99241 (D); read on 2026-12-14 at the recorded commits; each equals the value recorded in the design on 2026-12-12
Implemented (commit): b0c259ea4b0cb6339c40ede057ce538d8733400c (C6, THIRD_PARTY_NOTICES.md), made on 2026-12-14
Checks passed: none exists; hand verification: recorded below on 2026-12-14 (done by hand; not a check run). AC1 to AC6 are met
Accepted (merge commit of pull request 1): 7dd824b2edc50d5a1dc4fd4f3d87e1cdd7272115, the owner's merge of 2026-12-14 at 13:38:38 UTC, after his label owner-approved at 13:32:44 UTC; the evidence of the label and of the merge commit stands in the slice file of S-01
```

Hand verification record (DR-0003: done by hand; this is not a check run).
Date: 2026-12-14. All times are UTC.

```
C6 and C7 are the sixth and seventh commit of the branch
slice/stage-0-foundation-S-01, counted from the root commit
eb81b8b1131e380cad819b72a48dba84e721ac66.
C6 = b0c259ea4b0cb6339c40ede057ce538d8733400c   (Kind: docs)
C7 = the status commit that adds this record. A file cannot hold the id
     of the commit that contains it, so C7 is named in the text of pull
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
Ruling 1 applies to this task as it stands. No criterion of this task
is deferred: AC1 to AC6 were complete at C6.

B. THE OWNER'S DECISIONS FOR THIS TASK (2026-12-14, in the chat)
On the licence file of source C, word for word:
  "Source C decision: Option 2. Include the complete LICENSE file,
  byte-identical to the recorded source commit. Do not omit the
  third-party components section."
On the line end that follows the licence files of sources A and B
(part D), word for word:
  "I accept the disclosed Markdown line-ending exception for sources A
  and B under the ruling above. Preserve the original licence bytes and
  their SHA-256 evidence accurately."
The complete file was shown to him in the chat, with its size and its
SHA-256, before it was staged. He answered: "COMMIT AUTHORIZED: C6."

C. THE TWELVE SOURCE FILES AS READ (09:45:28 to 09:45:32)
Read over HTTPS from raw.githubusercontent.com, without a login, at the
full commit ids of the design. No redirect was followed. Each file
answered with HTTP 200 on the first try. The bytes were held in memory
only. Nothing else was read from these repositories.
A = https://github.com/shinpr/agentic-code
    at 11500fd6c72641fe6bf9830cc4a1c00ed7c89d3a
B = https://github.com/shinpr/claude-code-workflows
    at 4448ab19c7f1296bceb866066f515434b854f0fc
C = https://github.com/Tencent/LoopForge
    at d648d89a97225a319d6bc458a2bf252781ef7201
D = https://github.com/Jeffallan/claude-skills
    at 06f89ecb6b66044e720cc2d8c082546ee1c1e038
SHA-256 of the file as read, its size in bytes, source and path:
d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c   1071  A  LICENSE
c577e3d4a818412e37ad431db106cb510096936ac088dcdc12a2691ff793ce6a   2705  A  .agents/tasks/work-planning.md
b3f5a5335f302780c69aad8646189a7a347664cde7a9a3dc8d268451ce82dbe6   2458  A  .agents/tasks/code-review.md
d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c   1071  B  LICENSE
ed2894af7f1823034bf3dd9a12ed8b0847ef5bb09e0241c58cd462686305815f  17523  B  README.md
0ef2788f38c5da571d5493eaa944745929d3814d9c56a22389ac418e310ba89f   3517  C  LICENSE
58c29cde6a4ee0deb732f9f1ecf52f1ca983c3bad5d18080aaca58f1eaeba8f1   2297  C  docs/bot-sop-controls.md
06dcddbb6908a0c6dd4a9e8ec822eea41d5a460a53089fecccc8a68049e99241   1056  D  LICENSE
156134feea3a1cc0ec83c866de9b8fcacf80fec3b74e5651ba83937f2704d6f2  13117  D  plugin/references/intake/findings.md
f7532bc7b04ae0dda571f870f1ef3e672d844b451ec4bb8f1882ce3bd0703e39  12468  D  plugin/references/review/verifier.md
07b1c3d63f1200b269c01e33d67ece416640893cbdd3642199162c884686cd38  12675  D  plugin/references/specs/assumptions.md
e8521fa282f4417847dbf8786b7be101054060847461a4f630eda8575b5068ad  16631  D  plugin/commands/ticket/execute.md
The four LICENSE values equal the values that the design recorded on
2026-12-12.

D. THE NOTICE BLOCKS AGAINST THE LICENCE FILES (AC1, AC3)
Each block was taken again from the bytes of C6 (the bytes between its
two fence lines) and compared with the licence file as read.
A  file 1071 bytes; block 1072 bytes: the file byte for byte, followed
   by one line end. The file has no final line end, and the closing
   fence needs a line of its own. The file says so in its section 3.
B  the same. The licence files of A and B are the same bytes.
C  file 3517 bytes; block 3517 bytes: identical byte for byte, with its
   list of third-party components.
D  file 1056 bytes; block 1056 bytes: identical byte for byte.
For each source the SHA-256 of the file part of the block is the value
of part C. Each copyright line stands in its licence file as a whole
line, exactly as the entry gives it:
A, B  Copyright (c) 2025 Shinsuke Kagawa
C     Copyright (C) 2026 Tencent. All rights reserved.
D     Copyright (c) 2025          (the file names no holder)
The licence file of source C holds the sentence that its entry quotes.

E. THE EVIDENCE ROWS (AC2)
- The 13 rows of section 4 of the file equal the rows A1 to D9 of the
  design at C6, line for line.
- Each source text was found in its source file at the recorded commit,
  word for word and within one line (rows A1, B1, C1 and D1 to D9). Row
  A2 names three results; the three names stand in its file.
- Each workflow text stands in dev/WORKFLOW.md at C6 in the stated
  section: A1 in sections 2 and 7; A2 in sections 11 and 15; B1 and C1
  in section 2; D1 and D2 in section 8.1; D3 to D5 in section 11; D6 to
  D8 in section 7.1; D9 in section 9.2.

F. THE FILE AND THE COMMIT C6
THIRD_PARTY_NOTICES.md: 14726 bytes, SHA-256
  74278468787056876b6e53edde57d4b07ebacbfc8de3bf23f3ed36fe1532fd1f
The same value for the working file before it was staged, for the
staged file and for the file in C6.
$ git show --stat --format=fuller b0c259ea4b0cb6339c40ede057ce538d8733400c
commit b0c259ea4b0cb6339c40ede057ce538d8733400c
Author:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
AuthorDate: Mon Dec 14 15:23:19 2026 +0530
Commit:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
CommitDate: Mon Dec 14 15:23:19 2026 +0530

    Add THIRD_PARTY_NOTICES.md
    
    It carries the notices for the third-party wording found in
    dev/WORKFLOW.md, one entry for each of the four sources, with the
    attribution evidence. It copies notices, not code. T-063 is
    IN_PROGRESS.
    
    Change: stage-0-foundation
    Slice: S-01
    Task: T-063
    Kind: docs

 THIRD_PARTY_NOTICES.md                             | 261 +++++++++++++++++++++
 .../tasks/T-063-third-party-notices.md             |   2 +-
 2 files changed, 262 insertions(+), 1 deletion(-)
Checked on the commit object: author and committer are
emmomin2007-ops with the noreply address of OA-03; the commit holds no
other address; one parent, 261f1959b0ab043d4e6d2f76cea9d8e02b883baf;
no signature; the message equals the text the owner approved, byte for
byte; git reads exactly the four trailers. There is no Origin trailer:
the commit copies notices, not code (the owner's decision of
2026-12-12).
$ git diff --name-status 261f1959b0ab043d4e6d2f76cea9d8e02b883baf..b0c259ea4b0cb6339c40ede057ce538d8733400c
A	THIRD_PARTY_NOTICES.md
M	dev/changes/stage-0-foundation/tasks/T-063-third-party-notices.md
Both paths lie inside the allowed paths of this task. The file makes no
statement about the licence of PCBStudio and holds no entry for PCBSim.
dev/WORKFLOW.md at C6 has the SHA-256 recorded in T-061: the workflow is
not edited.

G. T-062, AC10, SECOND CLAUSE
The record of T-062 holds that clause as DUE, with the owner's ruling of
2026-12-14 for it. Checked on the bytes of C6:
- AGENTS.md holds third-party wording of row D9 only, inside its
  quotation of workflow section 9.2.
- Section 1 of THIRD_PARTY_NOTICES.md names AGENTS.md, section 3, and
  says that the notices of section 3 cover it.
- Row D9 gives the source file, the source text and the workflow text.
- The entry of source D carries the repository, the commit, the
  copyright line and the whole licence file.
THIRD_PARTY_NOTICES.md covers the relevant third-party wording. With C7
this task is VERIFIED. Both conditions of that ruling then hold, and the
clause is satisfied. T-063 may not change the file of T-062, so this is
recorded here and in the text of pull request 1.

RESULT, CRITERION BY CRITERION (at C6, before C7 was made)
AC1 met: parts C and D; the four entries of section 3 of the file.
AC2 met: part E.
AC3 met: parts C and D. The four values stand in the first line of the
         evidence block of this file.
AC4 met: section 2 of the file.
AC5 met: section 5 of the file; part F (the workflow is not edited).
AC6 met: the first paragraph of the file.
The trailers and the noreply identity of C6: part F. C7 cannot be
described by a record that it contains. It is checked in the same way
immediately after it is made; the result is shown to the owner in the
chat and stated in the text of pull request 1.

H. THE SLICE S-01 AT C7
- At C6 the changed files against main are 23, all added. They are the
  24 files of the design's list "Pull request 1" without
  dev/changes/stage-0-foundation/reviews/S-01.md, which the review chat
  writes in its own commit. C7 changes two of these files and adds
  none.
- C7 writes two lines of the slice file of S-01: the status word,
  IN_PROGRESS to IN_REVIEW, because every task of the slice is
  VERIFIED; and "Implemented (commit)", with C1 to C6.
- Still DUE after C7, before the review of S-01 is considered complete:
  the two sentences in part F of the record of T-061 (the last sentence
  of its AC4 and the second sentence of its AC5).
- Taken back as the record of T-061 describes it, the 16 plan files of
  C7 give the fingerprint of the approval,
    d381806816f829d4d7bb7346158dfef346c68dacfa9e50764e5eae677fd8c2a2
  For this file: the status word set back to DRAFT; everything after
  the labels "(A, B, C, D):", "Implemented (commit):" and "hand
  verification:" removed; everything below the closing fence of the
  evidence block removed. For the slice file: the status word set back
  to PLANNED; the four rows of the record of OA-05 emptied; everything
  after "Implemented (commit):" removed. This was tested in memory
  before C7 was made.
```
