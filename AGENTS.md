# PCBStudio: entry file (AGENTS.md)

This is the entry file of the repository. It carries the owner's rules and his
chat protocol word for word, and it says where everything else is. Every rule
text in this file is a quotation with its source. The file adds no rule and
puts no rule into new words. "The owner" is the owner of this repository.

## 1. The owner's strict rules

Quoted word for word from `SESSION_NOTES.md` (section 4 says where that file
is). Rules 7 and 8 are also quoted in `dev/WORKFLOW.md`, sections 7 and 14.

```
STRICT RULES FROM THE OWNER (read first, every session)
Given 2026-12-11. They apply to all PCBStudio work. At Stage 0 they also go
into the repository's entry file (`AGENTS.md`).
1. PLAN FIRST. Every piece of work is planned with the approved workflow (the
   instructions adapted from the researched planning and agentic-coding
   repositories): outcome and exclusions, design, slices, small tasks with
   acceptance criteria and tests, consistency check against the
   architecture. No coding before the plan exists.
2. NO ERROR LOOPS. Work only inside that workflow. Find and verify the cause
   before any fix. No guess-and-retry. At most three repair attempts for the
   same failure, then stop, mark BLOCKED, keep the evidence and ask the
   owner. Never hide a failure or claim success without test evidence.
3. SENIOR DEVELOPER MINDSET. Think before writing; the smallest change that
   does the job; every task with its tests; read existing code before
   touching it; clean, readable code; no shortcut that weakens a check;
   report honestly what is done, what is not and what is unverified.
4. PCBSIM IS REFERENCE ONLY. Its copy sits in its own subfolder. Nothing from
   it is mixed into PCBStudio's own code automatically. Only the piece a
   stage really needs is taken: read it, clean it, test it, record its
   origin. Its old window, storage and clutter do not come in.
5. OTHER RESEARCHED PROJECTS, SAME STRATEGY. Big engines stay separate
   programs behind adapters. Small code: only the needed piece, after a
   licence check, cleaned and tested. Ideas only where no code is taken.
   Each comes in only when its stage arrives. Never everything at once.
6. DO NOTHING WITHOUT THE OWNER'S GO. Planning permission is not
   implementation permission. When he says "do nothing", nothing is touched.
7. SETTLE, THEN PERMISSION, THEN ACT (owner, 2026-12-12). No direct start,
   in any chat and at any step. First settle: read the context, say where
   the work stands and exactly what is proposed next. Then wait for the
   owner's explicit permission. Only then act, and only as agreed.
   "Step" is read as: every chat start and every new task or slice.
8. FULL HANDOFF, NOT ONE LINE (owner, 2026-12-12). Every chat ends with a
   complete starting instruction for the next chat: what to read and in
   which order, where the work stands, the job of that chat, its limits,
   and rule 7. The latest one is kept under "Next step" below.
```

## 2. The owner's chat protocol

Quoted word for word from `SESSION_NOTES.md`. The same text stands in
`dev/WORKFLOW.md`, section 14.

```
CHAT PROTOCOL (owner, 2026-12-12; the same in every chat)
START of a chat. Fable settles first and answers in this form, then waits:
  1. Where the work stands (two or three lines).
  2. What this chat will do (the tasks, in order).
  3. What is needed from the owner (approvals, browser actions, questions).
  Nothing is changed before the owner's "start".
DURING a chat. Before each new task: what will be done and which files it
  touches, then wait for the owner's go. After each task: the result, the
  evidence, and what comes next.
END of a chat. Fable says when, and closes in this form:
  1. Done in this chat, with evidence (commits, links, files).
  2. Not done or still open.
  3. What the owner must do in the browser, if anything.
  4. Confirmation that this file was updated.
  5. The complete starting instruction for the next chat (rule 8).
  6. The sentence: "This chat is finished. Please close it."
A chat ends when: its job is done; a slice waits for review or merge; the
  chat has become long; work is blocked on an owner decision; or the owner
  stops for the day. The owner never has to guess: Fable says it.
```

How the quotations of sections 1 and 2 are read (`dev/WORKFLOW.md`, section
14):

> In the quotations "Fable" is the assistant, and "below" and "this file" mean
> `SESSION_NOTES.md`.

## 3. Further rule text, quoted with its source

The behaviour-test convention (`dev/WORKFLOW.md`, section 9.2):

> To make a missing symbol fail inside the test and not while the file is
> loaded, a behaviour test obtains the symbol under test inside its own body.

On the licence of PCBStudio (`dev/WORKFLOW.md`, section 2; decision record
DR-0001):

> PCBStudio is intended to be free and open-source, but its own licence is
> pending selection, so its currently unlicensed files must not be called
> open-source.

On the application language and stack (`dev/WORKFLOW.md`, section 18):

> No application language or stack is selected, and none may be selected in
> Stage 0.

On the checks of Stage 0 (`dev/WORKFLOW.md`, section 20; decision record
DR-0002):

> Stage 0's Windows checks are repository/workflow validation and, after the
> import, PCBSim reference-integrity checks. They are never described as
> application build or test results.

## 4. Name map

The architecture, the workflow and the decision records entered the repository
unchanged. Inside them, files are still called by the names they had before the
repository existed. This map gives the place of each name.

| Name used inside the documents | Where it is |
|---|---|
| `PCBStudio_FOUNDATIONAL_ARCHITECTURE_v1.md` | `docs/architecture/ARCHITECTURE.md` |
| `PCBStudio_AI_DEVELOPMENT_WORKFLOW_v1.md` | `dev/WORKFLOW.md` |
| `PCBStudio_MASTER_RESEARCH_AND_DECISIONS.md` | Not in the repository. It stays unchanged on the owner's PC. |
| `SESSION_NOTES.md` | Not in the repository. It is the notes file on the owner's PC (`dev/WORKFLOW.md`, section 4). |
| `DR-0001-licence-clarification.md` and `DR-0002-application-bootstrap-deferred.md`, as the status table of the architecture names them | `docs/architecture/decisions/`, under the same file names |

## 5. Decision records

The decision records are in `docs/architecture/decisions/`. That folder is the
complete list. These records entered the repository together with this file:

| Record | Path |
|---|---|
| DR-0001: Licence clarification | `docs/architecture/decisions/DR-0001-licence-clarification.md` |
| DR-0002: Application bootstrap criterion deferred | `docs/architecture/decisions/DR-0002-application-bootstrap-deferred.md` |
| DR-0003: Stage 0 test rule deferred | `docs/architecture/decisions/DR-0003-stage-0-test-rule-deferred.md` |

The status table of the architecture names DR-0001 and DR-0002 only. The
owner's decision of 2026-12-12 (`dev/changes/stage-0-foundation/proposal.md`,
"Owner decisions of 2026-12-12 that this plan applies", item 12):

> `AGENTS.md` may map all decision records. The architecture status table is
> not edited.

How a decision record stands to the architecture, in the owner's words
(2026-12-12; his clarification 8 in `SESSION_NOTES.md`):

> Explicit architecture statements are never reinterpreted: a decision record
> supersedes or defers them by name.

## 6. Routing

| For | Read |
|---|---|
| Every procedure | `dev/WORKFLOW.md` |
| The light form of Stage 0 | `dev/WORKFLOW.md`, section 20 |
| The three-attempt rule | `dev/WORKFLOW.md`, sections 10.3 to 10.5. This file does not restate them. |
| Session procedures | `dev/WORKFLOW.md`, section 14 |
| The status words of tasks and slices | `dev/WORKFLOW.md`, section 5 |
| Bringing in existing code (PCBSim and other sources) | `dev/WORKFLOW.md`, section 8.1 |
| Independent review | `dev/WORKFLOW.md`, section 11 |
| Governance protection (it covers this file) | `dev/WORKFLOW.md`, sections 12 and 20 |
| Git, checkpoints and recovery | `dev/WORKFLOW.md`, section 13 |
| The identity that commits carry | `dev/WORKFLOW.md`, section 18 |
| What is built | `docs/architecture/ARCHITECTURE.md`, with the decision records of section 5 |
| The plan of a change: proposal, design, slices, tasks and their records | `dev/changes/<change-id>/` and `dev/changes/archive/` (`dev/WORKFLOW.md`, section 4). The change of Stage 0 is `stage-0-foundation`. |
| The licence status of PCBStudio | `README.md` and DR-0001 |
| Notices for third-party wording | `THIRD_PARTY_NOTICES.md` |

Third-party wording reaches this file only through its quotations of
`dev/WORKFLOW.md`. `THIRD_PARTY_NOTICES.md` carries the notices for that
wording.
