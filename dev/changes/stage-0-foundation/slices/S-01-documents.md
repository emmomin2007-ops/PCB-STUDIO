# Slice S-01: documents

```
id: S-01   change: stage-0-foundation   status: ACCEPTED   branch: slice/stage-0-foundation-S-01
type: normal
```

Locked step 6: pull request 1, documents only.

**Independently verifiable result:** `main` holds the entry rules, the frozen
architecture, workflow revision 4, DR-0001, DR-0002, DR-0003, the notices file
and this plan at their repository paths. The four accepted documents are
byte-identical to the accepted local files.

**Tasks in order:** T-061, T-062, T-063.

**Blocked tasks:** none (required before review and merge).

**Preconditions:**

- T-040 is accepted: `main` exists.
- OA-05 is done by the owner: merge commits only; read-only workflow token;
  first protection step of `main`; the label `owner-approved` exists.
- DR-0003 is accepted by the owner in its written form.

**Exact file list:** the design, "Pull request 1". 24 new files, no changed file.

**Verification.** No check exists before pull request 2 (DR-0003). The slice is
verified by hand and the result is recorded in the task files and in the pull
request:

1. The changed files against `main` equal the file list.
2. The four accepted documents have their recorded SHA-256 values.
3. Every commit carries its trailers and the noreply identity.
4. The review pass repeats points 1 and 2 from GitHub and writes
   `CH/reviews/S-01.md` in its own commit.
5. The owner applies `owner-approved` after the latest commit and merges with a
   merge commit.

This is hand verification. It is not called a check run.

**Record of OA-05** (filled in when the owner has done it):

| Item | Owner's statement and date | What GitHub shows publicly |
|---|---|---|
| Merge commits on; squash off; rebase off | 2026-12-12, in the chat: the owner stated that he set the three boxes in the browser ("Allow merge commits" selected; "Allow squash merging" and "Allow rebase merging" not selected). | Not shown publicly. Read without a login on 2026-12-12 at 16:02 UTC: the repository answer holds no merge-method field. GitHub's documentation ("Get a repository", read 2026-12-12): "To view merge-related settings, you must have the contents:read and contents:write permissions." |
| Workflow token read-only; workflows cannot create or approve pull requests | 2026-12-12, in the chat: the owner approved the values (workflow permissions read-only for `contents` and `packages`; "Allow GitHub Actions to create and approve pull requests" off) and answered the guided browser step with "ok". He did not say whether he changed them or found them already set. 2026-12-14, in the chat, the owner confirmed in one sentence, word for word: OA-05 Actions settings are confirmed: workflow permissions are read-only, and "Allow GitHub Actions to create and approve pull requests" is OFF. | Not shown publicly: the interface "Get default workflow permissions for a repository" asks for the "Administration" repository permission. GitHub's documentation (read 2026-12-12) says of a new repository in a personal account: "`GITHUB_TOKEN` only has read access for the `contents` and `packages` scopes" and "workflows are not allowed to create or approve pull requests." |
| `main`: pull request required; no required approvals; no bypass; no forced push; no deletion; linear history not required | 2026-12-12, in the chat: the owner stated that he created a classic branch protection rule for `main` as guided ("Require a pull request before merging" selected; "Require approvals" not selected; "Do not allow bypassing the above settings" selected; nothing else selected, so "Require status checks to pass before merging", "Require linear history", "Allow force pushes" and "Allow deletions" stay off). After GitHub's e-mail verification the page showed "Name already protected: main". Asked to check the rule on its "Edit" page, he answered "done". | Read without a login on 2026-12-12 at 16:02 UTC ("Get a branch"): `main` at eb81b8b1131e380cad819b72a48dba84e721ac66; protected: true; protection enabled: true; required status checks: enforcement level "off", no contexts, no checks. No ruleset exists and no ruleset rule applies to `main`. At 13:41 UTC the same day the same read showed protected: false. The other details of the rule are not shown publicly ("Get branch protection" asks for the "Administration" repository permission). |
| Label `owner-approved` exists | 2026-12-12, in the chat: the owner created the label with a blank description and answered "done". | Read without a login on 2026-12-12 at 16:03 UTC ("Get a label"): name `owner-approved`; description empty; colour dcb823; not a default label. At 13:41 UTC the same day GitHub answered 404 for it. |

```
Implemented (commit): 385d5b195c1246d084e216725e1c907531d86796 (C1), 3dafdd518612f7bd10581193b482161d5c6d1bc3 (C2), da6fc31f68ff10a157ab13d3f434f05dbea511da (C3), efd08d5dfca85e9887311bb443c9443be227ac8a (C4), 261f1959b0ab043d4e6d2f76cea9d8e02b883baf (C5), b0c259ea4b0cb6339c40ede057ce538d8733400c (C6); all made on 2026-12-14; the seventh commit of the branch writes this line and is named in the text of pull request 1
Checks passed (run link): none exists before pull request 2; hand verification recorded in T-061, T-062, T-063
Label applied (time, after commit): owner-approved, applied by the owner (emmomin2007-ops) on 2026-12-14 at 13:32:44 UTC (GitHub's event "labeled", id 39303343785), after the latest commit e4f92b580753a66c5dadabe8007e1edeb813679e (C8, the review commit: committed at 12:13:02 UTC, pushed at 12:21:55 UTC); after the label nothing was committed or pushed to the branch
Accepted (merge commit, tier 2 run): merge commit: 7dd824b2edc50d5a1dc4fd4f3d87e1cdd7272115, made by GitHub when the owner merged pull request 1 on 2026-12-14 at 13:38:38 UTC with "Create a merge commit" (GitHub's event "merged", id 39304034652); first parent eb81b8b1131e380cad819b72a48dba84e721ac66 (the root commit), second parent e4f92b580753a66c5dadabe8007e1edeb813679e (C8), tree 2403db3c71b9817eb7dc11e6cff02e1d2c87b570 (the tree of C8); author emmomin2007-ops with the account's noreply address, committer GitHub <noreply@github.com>, GitHub's signature (verified), GitHub's default message, unchanged, without trailers; the owner's ruling 4 of 2026-12-14 accepts this form for the GitHub-generated merge commits of the Stage 0 pull requests 1, 2 and 3 (the ruling is recorded in SESSION_NOTES.md and quoted word for word in the text of pull request 2); read from GitHub without a login on 2026-12-14 and on 2026-12-15, no difference from the ruling        tier 2 run: none exists for this merge, because no workflow file existed before pull request 2 (DR-0003)
```
