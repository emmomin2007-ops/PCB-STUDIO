# T-040: root commit

```
id: T-040   slice: none (direct push, workflow section 13)   status: ACCEPTED   depends_on: []
arch_refs: [section 1 row 1, section 13 R7, section 15 Stage 0 row]   allowed_paths: [README.md]
class: docs-only
```

Locked step 4. Class reason: `README.md` is documentation; the task changes no
code, no test and no file that a program in the repository takes as input.

**Preconditions:** the plan is approved (done, 2026-12-12); DR-0003 is accepted
by the owner (done, 2026-12-12); OA-03 is done (the owner sent his noreply
address); the owner gave his explicit start for this task. READY means only
that no other task has to come first.

## Outcome

`main` exists on GitHub. It was created by one direct push of one commit that
holds exactly one file, `README.md`. This is the only direct push ever
(workflow section 13).

## Out of scope

Any other file. A `LICENSE` file. Any repository setting. Any second push to
`main`.

## Acceptance criteria

- **AC1.** Immediately before the push the remote is read again. It shows no
  branch, no tag and no commit, and GitHub shows the repository as public, not
  a fork and not archived. Otherwise: stop and ask.
- **AC2.** The owner has seen the exact README text in the chat and approved it
  before the push. The SHA-256 of that text is recorded here.
- **AC3.** The README says what locked step 4 requires: "PCBStudio is intended
  to be free and open-source; its own licence is not yet selected, so its files
  here are not yet open-source and no licence is granted for them; third-party
  material keeps its own licence and notices." It names no licence for
  PCBStudio and does not call PCBStudio's files open-source (workflow section
  2, DR-0001).
- **AC4.** The commit holds exactly one file, `README.md`. Author and committer
  are `emmomin2007-ops` with the noreply address of OA-03. The owner's private
  address appears nowhere. The commit carries `Change: stage-0-foundation`,
  `Slice: none`, `Task: T-040`, `Kind: docs`.
- **AC5.** The SHA-256 of `README.md` in the commit equals the value of AC2.
- **AC6.** The push creates exactly the branch `main`. Afterwards the remote
  shows one ref, `refs/heads/main`, at that commit.
- **AC7.** GitHub holds the commit before the temporary copy is deleted
  (workflow section 13).

## Behaviour tests

Not applicable (class `docs-only`).

## Test changes

None. No test exists.

## Verification commands and tier

Tier: none exists. The task is verified by hand (DR-0003). Commands, run in the
temporary copy, with their output recorded under "Evidence":

```
git ls-remote https://github.com/emmomin2007-ops/PCB-STUDIO.git      (before and after the push)
git show --stat --format=fuller <commit>
git cat-file blob <commit>:README.md                                  (SHA-256 of these bytes)
```

VERIFIED means: AC1 to AC7 are recorded with this output. ACCEPTED means: the
owner accepts the result in the chat; the date is recorded here. The record
enters `main` with pull request 1.

## Attempt log

(chain, attempt, repair commit, original failed run, diagnosis file, checking run, result)

None.

## Rejected approaches

- A root commit with more than the README: the locked step names one README.
- Taking PCBStudio's licence from PCBSim or from the architecture's Stage 0 row:
  withdrawn; superseded by DR-0001.

## Evidence

```
OA-03 (owner's noreply address, as sent, with date): 365931684+emmomin2007-ops@users.noreply.github.com (sent by the owner in the chat on 2026-12-12)
README text approved by the owner (date, SHA-256): 2026-12-12, d5ad47aa989c360721478596ddf7779826149aa4e56d986ca30648daf4f63ed2
Implemented (commit): eb81b8b1131e380cad819b72a48dba84e721ac66 (made on 2026-12-12; pushed to main on 2026-12-12, 12:14:46 UTC, by the one direct push)
Checks passed: none exists; hand verification: AC1 to AC7 recorded below on 2026-12-12 (done by hand; not a check run)
Accepted (owner, date): accepted by the owner in the chat on 2026-12-12
```

Hand verification record (DR-0003: done by hand; this is not a check run).
Date: 2026-12-12. All times are UTC.

```
A. PROCEDURE AGREED WITH THE OWNER IN THE CHAT (2026-12-12)
- AC1: the remote is read twice: before the temporary copy is made, and
  again, completely, immediately before the push.
- AC6: HEAD is GitHub's symbolic default-branch pointer, not a second
  branch. "git ls-remote --refs" must show exactly one ref,
  refs/heads/main.
- The owner's login and account id are verified from the repository
  metadata. The noreply address is verified from the address the owner
  sent, then from the author and committer fields of the local commit,
  then from the same fields in GitHub's commit response.
- A 409 answer of the commits interface counts as "no commit" only with
  GitHub's empty-repository message, together with a successful
  "git ls-remote" without refs and valid public repository metadata.
- The owner's "start" covers the preparation and the local commit. The
  push needs his separate "push". The temporary copy is deleted only
  after his final acceptance.
- The temporary copy is made with "git init --initial-branch=main" (the
  remote is empty, so there is nothing to clone), core.autocrlf=false
  and user.useConfigOnly=true. Git reads the remote without the stored
  credential; GitHub's public interface is read without a login.

B. REMOTE READ BEFORE THE TEMPORARY COPY WAS MADE (AC1, first of two reads)
12:08:35  First try. "git ls-remote" failed three times, exit code 128:
          fatal: unable to access 'https://github.com/emmomin2007-ops/PCB-STUDIO.git/': Could not resolve host: github.com
          A read; nothing was changed. This try was not counted: without
          a successful ls-remote the 409 answer proves nothing.
12:09:39  Name lookup of github.com on the PC: five of five succeeded.
12:10:11  Repeated, complete read:
$ git -c credential.helper= ls-remote https://github.com/emmomin2007-ops/PCB-STUDIO.git
  exit code 0; no output line (no ref)
GET https://api.github.com/repos/emmomin2007-ops/PCB-STUDIO
  HTTP 200; full_name emmomin2007-ops/PCB-STUDIO; owner.login emmomin2007-ops;
  owner.id 365931684; owner.type User; private false;
  visibility public; fork false; archived false;
  disabled false; default_branch main; size 0
GET .../branches   HTTP 200; []
GET .../tags       HTTP 200; []
GET .../commits    HTTP 409; message "Git Repository is empty."
  GitHub's documentation lists 409 for this interface only as
  "Conflict". It is counted as "no commit" only together with the
  results above.
Result: no branch, no tag, no commit; public, not a fork, not archived.

C. THE LOCAL COMMIT (AC2 to AC5), made at 12:11:00 in the temporary copy
$ git show --stat --format=fuller eb81b8b1131e380cad819b72a48dba84e721ac66
commit eb81b8b1131e380cad819b72a48dba84e721ac66
Author:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
AuthorDate: Sat Dec 12 17:41:00 2026 +0530
Commit:     emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>
CommitDate: Sat Dec 12 17:41:00 2026 +0530

    Add root README with the licence statement
    
    The root commit of this repository. It holds exactly one file,
    README.md, and its direct push creates the branch main.
    
    Change: stage-0-foundation
    Slice: none
    Task: T-040
    Kind: docs

 README.md | 8 ++++++++
 1 file changed, 8 insertions(+)
$ git cat-file -p eb81b8b1131e380cad819b72a48dba84e721ac66
tree 340d28912f7aa8c47862a4722fad5f66001bd416
author emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com> 1797077460 +0530
committer emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com> 1797077460 +0530

Add root README with the licence statement

The root commit of this repository. It holds exactly one file,
README.md, and its direct push creates the branch main.

Change: stage-0-foundation
Slice: none
Task: T-040
Kind: docs
$ git ls-tree -r eb81b8b1131e380cad819b72a48dba84e721ac66
100644 blob a9d58ba3b583652cc638df8540484bac83e3d506	README.md
$ git cat-file blob eb81b8b1131e380cad819b72a48dba84e721ac66:README.md      (SHA-256 of these 253 bytes)
d5ad47aa989c360721478596ddf7779826149aa4e56d986ca30648daf4f63ed2
  This equals the value approved by the owner (AC2, AC5).
$ git for-each-ref
eb81b8b1131e380cad819b72a48dba84e721ac66 commit	refs/heads/main
Checked on the commit object: author and committer are emmomin2007-ops
with the address of OA-03; it holds no other address; no parent; no
signature; the message equals the approved text byte for byte; git reads
exactly the four trailers of AC4; the tree holds exactly one entry.

D. COMPLETE REMOTE READ IMMEDIATELY BEFORE THE PUSH (AC1, second read)
The owner gave his "push" in the chat on 2026-12-12, after he had seen
the commit of part C. The local commit was then read again from the
copy: unchanged (same commit id, one ref, clean working copy).
12:14:40  Read started.
$ git -c credential.helper= ls-remote https://github.com/emmomin2007-ops/PCB-STUDIO.git
  exit code 0; no output line (no ref)
GET https://api.github.com/repos/emmomin2007-ops/PCB-STUDIO
  HTTP 200; full_name emmomin2007-ops/PCB-STUDIO; owner.login emmomin2007-ops;
  owner.id 365931684; owner.type User; private false;
  visibility public; fork false; archived false;
  disabled false; default_branch main; size 0
GET .../branches   HTTP 200; []
GET .../tags       HTTP 200; []
GET .../commits    HTTP 409; message "Git Repository is empty."
12:14:43  Read finished. Result: no branch, no tag, no commit; public,
          not a fork, not archived.

E. THE PUSH (the only direct push; one try)
12:14:43  $ git push origin refs/heads/main:refs/heads/main
12:14:46  exit code 0; output:
To https://github.com/emmomin2007-ops/PCB-STUDIO.git
 * [new branch]      main -> main

F. AFTER THE PUSH (AC6, AC7), read from 12:14:58 to 12:15:27
$ git -c credential.helper= ls-remote https://github.com/emmomin2007-ops/PCB-STUDIO.git
eb81b8b1131e380cad819b72a48dba84e721ac66	HEAD
eb81b8b1131e380cad819b72a48dba84e721ac66	refs/heads/main
$ git -c credential.helper= ls-remote --refs https://github.com/emmomin2007-ops/PCB-STUDIO.git
eb81b8b1131e380cad819b72a48dba84e721ac66	refs/heads/main
$ git -c credential.helper= ls-remote --symref https://github.com/emmomin2007-ops/PCB-STUDIO.git
ref: refs/heads/main	HEAD
eb81b8b1131e380cad819b72a48dba84e721ac66	HEAD
eb81b8b1131e380cad819b72a48dba84e721ac66	refs/heads/main
GET https://api.github.com/repos/emmomin2007-ops/PCB-STUDIO/commits/eb81b8b1131e380cad819b72a48dba84e721ac66
  HTTP 200; sha eb81b8b1131e380cad819b72a48dba84e721ac66; parents: none;
  tree 340d28912f7aa8c47862a4722fad5f66001bd416
  commit.author:    emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>, 2026-12-12T12:11:00Z
  commit.committer: emmomin2007-ops <365931684+emmomin2007-ops@users.noreply.github.com>, 2026-12-12T12:11:00Z
  commit.message: equal to the approved text
  author.login emmomin2007-ops, author.id 365931684; committer.login emmomin2007-ops, committer.id 365931684
  (the account that GitHub links the address to)
  verification: verified=False, reason=unsigned
  files: README.md, added, blob a9d58ba3b583652cc638df8540484bac83e3d506, 8 additions, 0 deletions
GET .../branches   HTTP 200; one branch: main at eb81b8b1131e380cad819b72a48dba84e721ac66,
                   protected false
GET .../tags       HTTP 200; []
GET .../contents/README.md?ref=eb81b8b1131e380cad819b72a48dba84e721ac66   (raw bytes)
  HTTP 200; 253 bytes; SHA-256 d5ad47aa989c360721478596ddf7779826149aa4e56d986ca30648daf4f63ed2
  This equals the value approved by the owner.
GET https://api.github.com/repos/emmomin2007-ops/PCB-STUDIO
  HTTP 200; private false; visibility public; fork false;
  archived false; default_branch main; pushed_at 2026-12-12T12:14:47Z;
  license null

RESULT, CRITERION BY CRITERION
AC1 met: parts B and D.
AC2 met: the owner saw the exact README text in the chat and approved it
         before the push; its SHA-256 is in the line above this record.
AC3 met: the README is the approved text. It holds the sentence of locked
         step 4 word for word, names no licence and does not call
         PCBStudio's files open-source.
AC4 met: parts C and F (one file; name and address; four trailers).
AC5 met: parts C and F (the same SHA-256 locally and from GitHub).
AC6 met: parts E and F ("--refs" shows one ref, refs/heads/main; HEAD is
         the symbolic pointer to it).
AC7 met: part F. GitHub held the commit while the temporary copy existed.

G. ACCEPTANCE AND THE TEMPORARY COPY
The owner accepted the result in the chat on 2026-12-12: "Final acceptance
granted for T-040." He had reviewed the public repository and the root
commit himself.
12:20:13  Last read before the deletion:
$ git -c credential.helper= ls-remote --refs https://github.com/emmomin2007-ops/PCB-STUDIO.git
eb81b8b1131e380cad819b72a48dba84e721ac66	refs/heads/main
12:20:32  The temporary copy had been checked (the approved path; it held
          only .git and README.md; no link led outside it) and deleted.
          Checked afterwards: the folder is gone, and no other file or
          folder was touched.
No second push was made. The root commit and README.md were not changed
after the push.
```
