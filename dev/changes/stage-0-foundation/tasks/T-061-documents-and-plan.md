# T-061: documents and plan

```
id: T-061   slice: S-01   status: ACCEPTED   depends_on: [T-040]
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
Implemented (commit): 385d5b195c1246d084e216725e1c907531d86796 (C1, the five documents) and 3dafdd518612f7bd10581193b482161d5c6d1bc3 (C2, the 16 plan files), both made on 2026-12-14
Checks passed: none exists; hand verification: recorded below on 2026-12-14 (done by hand; not a check run). AC1, AC2 and AC3 are met; AC6 is met for C1 and C2; AC4 and AC5 are met except for one sentence each, and these two sentences are DUE, not MET (owner's ruling of 2026-12-14)
Accepted (merge commit of pull request 1): 7dd824b2edc50d5a1dc4fd4f3d87e1cdd7272115, the owner's merge of 2026-12-14 at 13:38:38 UTC, after his label owner-approved at 13:32:44 UTC; the evidence of the label and of the merge commit stands in the slice file of S-01. The two sentences recorded above as DUE were satisfied on 2026-12-14, before the review of S-01 was complete: the last sentence of AC4 at 10:40 UTC, by section 4 of the text of pull request 1; the second sentence of AC5 with the review commit e4f92b580753a66c5dadabe8007e1edeb813679e (C8), verified from GitHub at 12:23 UTC under the four conditions of the owner's ruling of 2026-12-14
```

Hand verification record (DR-0003: done by hand; this is not a check run).
Date: 2026-12-14. All times are UTC.

```
C1, C2 and C3 are the first, second and third commit of the branch
slice/stage-0-foundation-S-01, counted from the root commit
eb81b8b1131e380cad819b72a48dba84e721ac66.
C1 = 385d5b195c1246d084e216725e1c907531d86796   (Kind: docs)
C2 = 3dafdd518612f7bd10581193b482161d5c6d1bc3   (Kind: plan)
C3 = the status commit that adds this record. A file cannot hold the id
     of the commit that contains it, so C3 is named in the text of pull
     request 1 and not here.

A. BASIS OF THE STATUS WORD "VERIFIED"
The proposal of this plan ("Units without a merge or without a check")
ties VERIFIED for the tasks of S-01 to the review verdict. The owner
ruled otherwise. The proposal is not edited. His two rulings, word for
word:
Ruling 1 (2026-12-12, as recorded in the session notes):
  "(P1) T-061, T-062 and T-063 are executed one after the other. Only
  one task may be IN_PROGRESS at a time. Each task is marked VERIFIED
  when its own acceptance criteria and hand-verification evidence are
  complete; then the next READY task starts. After all three are
  VERIFIED, the independent S-01 review runs. T-071 records the
  acceptance of S-01 after the merge of pull request 1, as planned."
Ruling of 2026-12-14 (given in the chat). The work had stopped after C2:
ruling 1 alone did not clearly authorize the status word while two
sentences of AC4 and AC5 were due. The owner then ruled:
  "For T-061 only, the last sentence of AC4 and the second sentence of
  AC5 are treated as S-01 slice-completion obligations, not blockers to
  T-061's task-level verification.

  T-061 may be marked VERIFIED at C3 once all its other acceptance
  criteria and hand-verification evidence are complete. The two deferred
  obligations must remain explicitly recorded as DUE, not MET, and must
  be satisfied by the end of S-01 before its review is considered
  complete.

  This is a narrow clarification of ruling 1. It does not change the
  VERIFIED requirements for T-062, T-063 or any other task."
He ordered this ruling to be recorded here and in the text of pull
request 1, alongside ruling 1. No architecture or workflow document was
edited.

B. REMOTE READ BEFORE THE TEMPORARY COPY WAS MADE (08:52:30 to 08:52:48)
Git read the remote without the stored credential. GitHub's public
interface was read without a login.
$ git -c credential.helper= ls-remote --symref https://github.com/emmomin2007-ops/PCB-STUDIO.git
ref: refs/heads/main	HEAD
eb81b8b1131e380cad819b72a48dba84e721ac66	HEAD
eb81b8b1131e380cad819b72a48dba84e721ac66	refs/heads/main
$ git -c credential.helper= ls-remote --refs https://github.com/emmomin2007-ops/PCB-STUDIO.git
eb81b8b1131e380cad819b72a48dba84e721ac66	refs/heads/main
GET https://api.github.com/repos/emmomin2007-ops/PCB-STUDIO
  HTTP 200; full_name emmomin2007-ops/PCB-STUDIO; owner.login emmomin2007-ops;
  owner.id 365931684; owner.type User; private false; visibility public;
  fork false; archived false; disabled false; default_branch main;
  pushed_at 2026-12-12T12:14:47Z; license null
GET .../branches/main
  HTTP 200; commit eb81b8b1131e380cad819b72a48dba84e721ac66;
  protected true; protection enabled true; required status checks:
  enforcement level "off", no contexts, no checks
GET .../rulesets                 HTTP 200; []
GET .../rules/branches/main      HTTP 200; []
GET .../labels/owner-approved    HTTP 200; name owner-approved; description
                                 empty; colour dcb823; not a default label
GET .../branches                 HTTP 200; one branch: main at the root
                                 commit, protected true
GET .../tags                     HTTP 200; []
GET .../pulls?state=all          HTTP 200; []
Result: equal to the record of OA-05 in the slice file of S-01. main
exists at the root commit and is protected; the label exists; no pull
request exists.

C. THE TEMPORARY COPY AND THE TWO COMMITS (AC6)
08:53:26  Record lines written in the local plan files (part E): the
          status word of this file and of the slice file, and the
          owner's sentence of 2026-12-14 in the record of OA-05.
08:53:33  The temporary copy was made by a clone, without the stored
          credential, with core.autocrlf=false, user.name, user.email
          and user.useConfigOnly=true set at clone time. Checked
          against the root commit: HEAD and origin/main at the root
          commit; one commit; tree
          340d28912f7aa8c47862a4722fad5f66001bd416; one file,
          README.md, blob a9d58ba3b583652cc638df8540484bac83e3d506;
          the SHA-256 of README.md in the commit and of the working
          file is the value recorded in T-040; clean status.
$ git switch --create slice/stage-0-foundation-S-01 eb81b8b1131e380cad819b72a48dba84e721ac66
Each of the 21 files was copied byte for byte from its local file in
PCB_STUDIO\. For each one the SHA-256 of the local file, of the working
file and of the staged file are equal, and the blob id in the index
equals the blob id computed independently from the local bytes.
$ git log --format=fuller eb81b8b1131e380cad819b72a48dba84e721ac66..3dafdd518612f7bd10581193b482161d5c6d1bc3
commit 3dafdd518612f7bd10581193b482161d5c6d1bc3
Author:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
AuthorDate: Mon Dec 14 14:24:46 2026 +0530
Commit:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
CommitDate: Mon Dec 14 14:24:46 2026 +0530

    Add the Stage 0 plan
    
    The 16 plan files of the change stage-0-foundation: the proposal, the
    design, three slice files and eleven task files, as the owner approved
    them on 2026-12-12. Only record lines differ: status and evidence
    lines, and the records of T-040, OA-03 and OA-05. T-061 and the slice
    S-01 are IN_PROGRESS.
    
    Change: stage-0-foundation
    Slice: S-01
    Task: T-061
    Kind: plan

commit 385d5b195c1246d084e216725e1c907531d86796
Author:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
AuthorDate: Mon Dec 14 14:24:30 2026 +0530
Commit:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
CommitDate: Mon Dec 14 14:24:30 2026 +0530

    Add the architecture, workflow revision 4 and DR-0001 to DR-0003
    
    The frozen architecture, workflow revision 4 and the decision records
    DR-0001, DR-0002 and DR-0003 enter the repository at the paths of
    workflow section 4. Each file is byte-identical to the accepted local
    file.
    
    Change: stage-0-foundation
    Slice: S-01
    Task: T-061
    Kind: docs
Checked on both commit objects: author and committer are
emmomin2007-ops with the noreply address of OA-03; the commit holds no
other address; one parent (C1: the root commit; C2: C1); no signature;
the message equals the text the owner approved, byte for byte; git
reads exactly the four trailers.

D. THE COMMANDS OF THIS TASK FILE, RUN AT C2 (08:55:16)
$ git diff --name-status eb81b8b1131e380cad819b72a48dba84e721ac66..3dafdd518612f7bd10581193b482161d5c6d1bc3
A	dev/WORKFLOW.md
A	dev/changes/stage-0-foundation/design.md
A	dev/changes/stage-0-foundation/proposal.md
A	dev/changes/stage-0-foundation/slices/S-01-documents.md
A	dev/changes/stage-0-foundation/slices/S-02-repository-validation.md
A	dev/changes/stage-0-foundation/slices/S-03-pcbsim-reference.md
A	dev/changes/stage-0-foundation/tasks/T-040-root-commit.md
A	dev/changes/stage-0-foundation/tasks/T-061-documents-and-plan.md
A	dev/changes/stage-0-foundation/tasks/T-062-agents-entry-file.md
A	dev/changes/stage-0-foundation/tasks/T-063-third-party-notices.md
A	dev/changes/stage-0-foundation/tasks/T-071-placeholder-notes.md
A	dev/changes/stage-0-foundation/tasks/T-072-repository-validation-check.md
A	dev/changes/stage-0-foundation/tasks/T-090-proof-of-protection.md
A	dev/changes/stage-0-foundation/tasks/T-100-pcbsim-audit-record.md
A	dev/changes/stage-0-foundation/tasks/T-111-pcbsim-reference-import.md
A	dev/changes/stage-0-foundation/tasks/T-112-licence-inventory-and-notices.md
A	dev/changes/stage-0-foundation/tasks/T-120-stage-0-report.md
A	docs/architecture/ARCHITECTURE.md
A	docs/architecture/decisions/DR-0001-licence-clarification.md
A	docs/architecture/decisions/DR-0002-application-bootstrap-deferred.md
A	docs/architecture/decisions/DR-0003-stage-0-test-rule-deferred.md
$ git cat-file blob 3dafdd518612f7bd10581193b482161d5c6d1bc3:<path>      (SHA-256 of these bytes)
The five documents:
d0343114058f4190c3a299571488f95961993beac88a6df66b9cd7f768667a7c  dev/WORKFLOW.md
f3aa608d01f356ee92ec3fe6746aea9d3950c813522d6dd2292c7faf3eb3d409  docs/architecture/ARCHITECTURE.md
fc7ad9dc0c9c1ea1a1a12cb98908da0cfa77983f2694871e0ec53b899d792ddf  docs/architecture/decisions/DR-0001-licence-clarification.md
0fb02af10204f3b0c49e003a53f6ffa3bd1e5dedd509ef52ed414b4a03bba929  docs/architecture/decisions/DR-0002-application-bootstrap-deferred.md
964f98d7dd7b4996e2fe65b14c705535d8114175f63c3ca6d806ca21d8de7113  docs/architecture/decisions/DR-0003-stage-0-test-rule-deferred.md
Each value equals the table of this file. DR-0003 in the commit also
equals the accepted local file byte for byte.
The 16 plan files (paths below dev/changes/):
3d82b91c3dd654123dfb851c0c3ce3ca77b7cc0685ca972184fa839e13501097  stage-0-foundation/design.md  identical to the approved file
7f386a9cdea28f2bb8dabba19065fb2710cc8c6604657bf01c966cb62b1650ae  stage-0-foundation/proposal.md  identical to the approved file
bfe4fb3eb41fed0de152188bf70683f8955361fe636586007c4e680cee39cea7  stage-0-foundation/slices/S-01-documents.md  differs, part E (approved: c0cf039328313991)
01ddc5243ba53293ada87b974a47060d3e0d16f504e66a4407d2c36a08fa6702  stage-0-foundation/slices/S-02-repository-validation.md  identical to the approved file
3ca2660c8490b96c1934a3972e78930c60f18e564e73de402ae73b03ee4b3cbd  stage-0-foundation/slices/S-03-pcbsim-reference.md  identical to the approved file
8a933d996d20ae4cd113b38934ce60242e76c7018a383514bb7bed910b34d8ea  stage-0-foundation/tasks/T-040-root-commit.md  differs, part E (approved: 5bf25c860d7102e4)
d691a219a06e53458025d2ca9d8c50ee35e27c97160774e9742a5b4d325a0f69  stage-0-foundation/tasks/T-061-documents-and-plan.md  differs, part E (approved: 8761288fd59ba938)
16c02b847cc18ffd0c37d0fecf663c4408eb20d4d6e62fb7eb170f4dd33f4131  stage-0-foundation/tasks/T-062-agents-entry-file.md  identical to the approved file
a053752c0f9d3132ef077b0ded11056cc08ff955f1b05aebd22e2290d8ab00db  stage-0-foundation/tasks/T-063-third-party-notices.md  identical to the approved file
3375db1cb756b2ccbf02b16b8c4dabf2d532103cb5fcf3a96bf745a9a435b0a9  stage-0-foundation/tasks/T-071-placeholder-notes.md  identical to the approved file
80be33272694f27a4ced77a7b164544b7e9f2a4c53c2bdee55d8da102bf767d6  stage-0-foundation/tasks/T-072-repository-validation-check.md  identical to the approved file
53e4cd07435d59e45556f1bbba5914d17202cbee491ee3990b4751669b0f771b  stage-0-foundation/tasks/T-090-proof-of-protection.md  identical to the approved file
b66330dbec0e4c2f1e60f831fd218d792d7d9ee24e780a9ecfa4c0502837eb36  stage-0-foundation/tasks/T-100-pcbsim-audit-record.md  identical to the approved file
52897326d201eda740038a5dff468a40c5ceb41263d0b08f54b1e884300fa608  stage-0-foundation/tasks/T-111-pcbsim-reference-import.md  identical to the approved file
580ff4ca7dbe066d1346a9b217e05d90fd9a55f3570f6027559eeaab3a74aff6  stage-0-foundation/tasks/T-112-licence-inventory-and-notices.md  identical to the approved file
62861e072ab23b882aefb456af471fcbef5e8c31599c72e51559a6c69968466f  stage-0-foundation/tasks/T-120-stage-0-report.md  identical to the approved file

E. THE PLAN FILES AGAINST THE APPROVED FILES (AC4, sentences 1 and 2)
The owner approved the 16 plan files on 2026-12-12. Their fingerprint
at that approval:
  d381806816f829d4d7bb7346158dfef346c68dacfa9e50764e5eae677fd8c2a2
Method: SHA-256 over one line per file, "<SHA-256 of the file>  <path>",
the path written as stage-0-foundation/... with forward slashes, the
lines sorted by path, each ending with LF.
In C2, 13 of the 16 files are identical to the approved files (part D).
Three differ, in record lines only:
1. tasks/T-040-root-commit.md (the records of T-040 and OA-03):
   - the status word, READY to ACCEPTED;
   - the five lines of its evidence block are filled in (the first of
     them is the record of OA-03);
   - the hand verification record, parts A to G, is added below the
     evidence block.
2. slices/S-01-documents.md (the record of OA-05):
   - the status word, PLANNED to IN_PROGRESS;
   - the four rows of the table "Record of OA-05" are filled in, both
     record columns. The second row also holds the owner's sentence of
     2026-12-14 on the Actions settings.
3. tasks/T-061-documents-and-plan.md (this file):
   - the status word, DRAFT to IN_PROGRESS.
Proof by taking these differences back (done in memory at 08:55:16 on
the bytes of C2; nothing was written):
   - T-040: the status word set back to READY; in its evidence block
     everything after each of the five labels removed (the labels end
     with "with date):", "(date, SHA-256):", "Implemented (commit):",
     "hand verification:" and "Accepted (owner, date):"); everything
     below the closing fence of the evidence block removed.
   - S-01: the status word set back to PLANNED; in each of the four
     rows both record cells emptied, so that the row reads
     "| <item> | | |".
   - T-061: the status word set back to DRAFT.
Each of the three files then has its approved SHA-256 (part D gives
its first 16 characters), and the 16 files together give
  d381806816f829d4d7bb7346158dfef346c68dacfa9e50764e5eae677fd8c2a2
which is the fingerprint of the approval.
The 16 files as they are in C2 give together:
  1e35cca9241e5644843db75ff5df957bd9d3430f7577d0b1891e6b16165b10f3
C3 changes record lines again, in three files:
   - this file: the status word, IN_PROGRESS to VERIFIED; the first two
     lines of its evidence block filled in; this record added below
     the evidence block;
   - tasks/T-062-agents-entry-file.md and
     tasks/T-063-third-party-notices.md: the status word, DRAFT to
     READY, because the task they depend on is VERIFIED (workflow
     section 5). Neither task is started by this.
Taken back in the same way (this file: the status word set back to
DRAFT, everything after "Implemented (commit):" and after "hand
verification:" removed, everything below the closing fence of the
evidence block removed; the two other files: the status word set back
to DRAFT), the 16 files of C3 give the fingerprint of the approval
again. This was tested in memory before C3 was made. No file can hold
its own fingerprint, so the values for C3 are given in the text of
pull request 1.

RESULT, CRITERION BY CRITERION (at C2, before C3 was made)
AC1 met: part D. Each of the four accepted documents in the commit has
         the SHA-256 of the table of this file.
AC2 met: part D. The three decision records keep their file names.
AC3 met: part D. DR-0003 in the commit has the SHA-256 of the text the
         owner accepted and equals the local file byte for byte.
AC4, first and second sentence, met: part E.
AC4, last sentence: DUE, NOT MET. See part F.
AC5, first sentence, met: part D. C1 and C2 add 21 files and change or
         delete none; every path lies inside the allowed paths. C3
         changes three files below dev/changes/stage-0-foundation/.
AC5, second sentence: DUE, NOT MET. See part F.
AC6 met for C1 and C2: part C. C3 cannot be described by a record that
         it contains. It is checked in the same way immediately after
         it is made; the result is shown to the owner in the chat and
         stated in the text of pull request 1.

F. DUE AT THE END OF THE SLICE: NOT MET AT C3
By the owner's ruling of 2026-12-14 (part A) the two sentences below
are obligations of the completion of slice S-01. They are DUE, not MET.
They must be satisfied by the end of S-01, before its review is
considered complete.
1. AC4, last sentence: "Every such difference is listed in the pull
   request text."
   Not met at C3: no pull request text exists yet. Every difference
   known at C3 is listed in part E. The later status commits of this
   slice change record lines again (T-062, T-063, S-01). The complete
   list goes into the text of pull request 1.
2. AC5, second sentence: "When the slice is complete, the changed files
   against `main` equal the file list of the design, "Pull request 1"."
   Not met at C3: the slice is not complete. At C3 the branch holds 21
   of the 24 files of that list. Missing are AGENTS.md (T-062),
   THIRD_PARTY_NOTICES.md (T-063) and
   dev/changes/stage-0-foundation/reviews/S-01.md, which the review
   chat writes in its own commit (the owner's decision of 2026-12-12).
Where their fulfilment is recorded: in the text of pull request 1 (the
slice file of S-01 says: "the result is recorded in the task files and
in the pull request"). The review pass repeats both from GitHub.
```
