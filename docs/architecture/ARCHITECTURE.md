# PCBStudio Foundational Architecture v1

| Field | Value |
|---|---|
| Status | **Frozen baseline, revision 2. Frozen by the owner on 2026-12-12; open items stay explicitly open.** Consolidates the decisions frozen in the planning discussion of 2026-12-11 and incorporates the owner's six review corrections of the same day. Frozen decisions were not reopened. CI wording aligned on 2026-12-11 with the owner's Windows-only initial CI policy (section 1 rule 2 and two places in section 15); no decision and no product-platform direction changed. |
| Implemented | **Nothing.** Stage 0 is authorized in its approved light form. Execution begins only upon the owner's explicit start and proceeds one task at a time, each with explicit authorization. Deep research is paused. |
| Companion | `PCBStudio_MASTER_RESEARCH_AND_DECISIONS.md` (research record, written before these decisions; section 16 lists what this document supersedes there). |
| Decision records | `DR-0001-licence-clarification.md` supersedes three licence statements by name (section 13, risk R7; section 15, Stage 0 row; section 15, licence and distribution gate) and clarifies two remaining licence phrases (section 13, risk R7; section 15, licence and distribution gate). `DR-0002-application-bootstrap-deferred.md` records the Stage 0 exit condition of section 15 as deferred. The text of sections 1 to 16 is unchanged. |

Labels: **FROZEN** = approved and frozen by the owner with his refinements. **CONFIRMED** = agreed in discussion. **UNCONFIRMED** = proposed by the assistant, not explicitly approved.

---

## 1. Product frame and working rules

| # | Decision | Label |
|---|---|---|
| 1 | Product name PCBStudio. Its software lives in a **new** GitHub repository named `PCB-STUDIO` (not created yet), separate from the `pcb-tester` fork. | CONFIRMED |
| 2 | GitHub-first development: code lives on GitHub; building, testing and packaging run on GitHub's Windows machines (Windows-only CI at the start; Linux and Mac machines are added when cross-platform support becomes an actual requirement). On the owner's PC: short notes, plus a temporary text copy of the repository only while a work session runs. No other scratch files. Real tests during development run on GitHub's Windows machines; the owner's PC is for a final look at milestones. | CONFIRMED |
| 3 | KiCad stays the editor for schematics and boards. PCBStudio does everything around it; small in-app edits come later. No own editor from scratch. | CONFIRMED |
| 4 | PCBStudio gets its **own new interface and app structure**. Proven parts are reused instead of rewritten: from PCBSim the simulation logic, workflow, 3D viewer approach, firmware simulation and other core functions; from other researched projects the best piece for each job. | CONFIRMED |
| 5 | Nothing is copied blindly and nothing is rewritten blindly: first read how a piece works (how it is launched, where its data comes from, what it can show, what it costs), then adopt, adapt or replace. Copy core working code where it fits, not whole apps. | CONFIRMED |
| 6 | Every PCBStudio function is **one tool with three doors**: a button, a command and MCP. Same checks for a person and an AI. AI is read-only by default; design changes need the owner's approval. | CONFIRMED |
| 7 | **One shared 3D view.** Engines never open their own window or renderer; they hand over data and the one view shows it as layers. PCBSim's viewer is adapted (rebuilt cleanly with a layer interface). The interface is web-based inside a native window. | CONFIRMED |
| 8 | A "Connect an AI assistant" screen (late stage): copy-paste setup and a starter prompt per assistant; links to official downloads only; one connection (our MCP covers the KiCad side). | CONFIRMED |
| 9 | Reuse rules: big engines stay separate programs; good modules come in whole with their origin recorded; every piece is wrapped as a tool, tested and licence-checked before it touches the interface. | UNCONFIRMED |
| 10 | Main layout: 3D view in the centre; steps with status lights on the left; the current step's panel and optional AI chat on the right; jobs and log at the bottom. | UNCONFIRMED |

## 2. System shape

```
IN  ->  UNDERSTAND  ->  ANALYSE  <->  CHANGE  ->  JUDGE  ->  OUT
----------------------------------------------------------------
   SHOW            RUN            ASSIST            RECORD
```

| Block | Role |
|---|---|
| IN | Project intake: KiCad project, firmware, part data |
| UNDERSTAND | Board Model and parts knowledge |
| ANALYSE | Checks, simulation, firmware run. **Never changes the design.** |
| CHANGE | Routing first; later placement, small edits, design from a description, case design. **The only blocks that write**, and only through the controlled-change workflow. |
| JUDGE | Findings, review, approvals |
| OUT | Release: manufacturing files, reports, firmware image |
| SHOW | The one 3D view and the panels |
| RUN | Tool layer, job runner, engine manager |
| ASSIST | Optional AI connection and agents |
| RECORD | Project Record: history, revisions, results, dependencies, approvals, releases |

Every CHANGE marks the affected results out of date; they must pass JUDGE again before OUT. **FROZEN** (block logic and the four services).

## 3. Authority and synchronisation — FROZEN

1. **KiCad files** are the authority for native design content.
2. The **Board Model** is a read-only, version-specific derived representation.
3. The **Project Record** is the authority for engineering history, revisions, results, dependencies, approvals and releases.
4. **RECORD** is the fourth foundational service beside SHOW, RUN and ASSIST.
5. Robust project-level fingerprinting and snapshot consistency checks.
6. Before any write-back, verify that the source KiCad revision has not changed externally. If it has: **stop and reconcile, never overwrite.**
7. Every controlled change: preserve the original revision → produce a candidate → validate → obtain approval → safely write back → rebuild the Board Model → invalidate affected results.
8. Unsupported or lossy KiCad conversions are explicitly rejected or flagged. **No silent data loss.**

## 4. Dependency architecture — FROZEN

1. **Project fingerprint**: identifies the exact revision; the write-back guard.
2. **Aspect fingerprints** for selective invalidation: netlist; part data; placement; copper per layer; stackup and rules; and
3. a separate **board-geometry** aspect: outline, cutouts, keepouts, mounting holes and other relevant mechanical constraints.
4. **External dependencies** (SPICE models, thermal models, library assets, firmware toolchains, datasets) are tracked by version or content hash.
5. **Firmware fingerprints** cover firmware source and relevant build configuration. Firmware is not part of the Board Model.
6. Aspect fingerprints are **deterministic** and based on normalised engineering content, not file ordering or formatting.
7. Every result keeps a **dependency manifest**: exact input fingerprints, settings, engine version, relevant external model/data versions.
8. Conservative rule: **false invalidation is acceptable; false validity is not.** Unknown or unprovable dependencies invalidate at project level.
9. No per-net or per-region tracking yet. It is added only when a specific expensive engine shows a measurable benefit and the finer logic can be validated.

## 5. Unified engine contract — FROZEN

1. Two categories: **analysis engines** produce engineering results; **change engines** produce candidate revisions. Neither can directly modify the live authoritative project.
2. Before execution every engine declares its input aspects, external dependencies, settings, engine version and output evidence classification.
3. Declared inputs are **enforced** through controlled, immutable input snapshots or an equivalent capability-limited interface. Declaration alone is not proof of dependency isolation.
4. No undeclared project-file access and no unrestricted external file or network access by default. Engines that need native KiCad files receive the complete immutable project snapshot and use project-level dependency tracking.
5. External models, libraries and datasets are supplied as declared, versioned inputs.
6. All engines run through the same job contract. Heavy engines may run in separate processes; lightweight engines may run inside the application where execution stays safely constrained.
7. The **contract layer** generates and stores the dependency manifest.
8. Structured output metadata is required: schema, units, assumptions, warnings, completion status and applicable convergence/validation information. A completed process is not automatically a valid engineering result.
9. Failed or cancelled jobs never modify the authoritative project, replace valid results or introduce engineering changes. RECORD may keep job status, error details and diagnostic logs, clearly separated from accepted engineering results.
10. Analysis outputs and change candidates are staged and validated before being published through the Project Record or the controlled-change workflow.

### 5.1 Application rule added in review (correction 2)

Adapters provide immutable, **aspect-scoped** inputs to engines wherever that is technically possible. An engine that needs the complete native KiCad snapshot keeps conservative project-level dependency tracking. **Correctness is never weakened to gain performance.** This limitation is recorded for each such engine, and its real cost (how often its results are invalidated and what re-running costs) is benchmarked before an expensive engine is adopted.

## 6. Publication gate — FROZEN

**Analysis results (staged → published)**

1. Contract check: output matches its declared schema and units; manifest complete.
2. Engine validity must be **independently verifiable**. The engine's own success status is never trusted alone; adapters inspect available evidence such as convergence, solver logs, residuals, stability and applicable numerical checks.
3. Plausibility check: generic sanity bounds; it flags, it does not fail.
4. Status: **valid**, **valid-with-warnings** or **invalid**. Invalid results are diagnostic-only. Previous valid results remain available until replaced by a newly validated result.

**Change candidates (staged → offered → written)**

1. Scope check: only the kinds of object the engine declared may differ from the original revision; any other difference rejects the candidate.
2. Native KiCad checks compare the candidate against the **original baseline** and distinguish pre-existing, new, worsened and resolved violations. A candidate is not rejected merely because the original already had violations.
3. Rebuild check: the Board Model builds from the candidate and only the expected aspect fingerprints changed.
4. Approval clearly presents the **exact candidate** being approved.
5. Write-back behind the fingerprint guard.
6. **Post-write round-trip verification**: reread the actual KiCad files, rebuild the Board Model, compare fingerprints and content with the approved candidate. Unexpected differences trigger failure and a safe recovery path.
7. States: **accepted**, **rejected**, **parked**. The original revision is always preserved. A parked candidate cannot be committed against a different source revision without revalidation.

## 7. RECORD storage and recovery — FROZEN

1. RECORD lives inside the project folder in its own subfolder, never mixed with KiCad's files. One PCBStudio writer per project (lock).
2. Snapshots are immutable, stored by fingerprint (content-addressed) with deduplication; the fingerprint is re-checked on read.
3. The record is append-only; "current" is a pointer; superseding never deletes.
4. **Integrity classification:** (a) *known revision*: files match a recorded fingerprint; (b) *external divergence*: files differ from the current revision but remain readable; (c) *unknown integrity failure*: corrupted, incomplete or not confidently reconcilable. A mismatch is never assumed to be an external edit. Observed files are preserved; reconciliation is required when the cause is uncertain.
5. **Write-back** uses a persistent write-ahead transaction journal that records every phase: source preservation, candidate staging, verification, each individual file replacement, round-trip verification and final commit. Originals are preserved before any write-back and their integrity is verified.
6. Recovery is idempotent and crash-safe. Because replacing several files is not atomic, enough originals are kept to restore the complete previous revision. Recovery never overwrites unexpected external changes.
7. **External editor protection:** the project lock does not stop KiCad. External modifications are detected throughout write-back; any source divergence stops the transaction and triggers reconciliation.
8. **Safe initial policy** (defined by the assistant at the owner's request; open to correction): no write-back while the project is open in KiCad (detected where reliable, otherwise the user confirms it is closed); no automatic merging; in reconciliation the user either adopts the external version as a new revision (pending candidates then need revalidation) or restores the recorded revision (the external files are preserved first).
9. **Retention:** accepted revisions, approvals and releases are permanent. Diagnostics and bulky raw outputs may be pruned by policy; their manifests remain and explicitly state that the artefact was pruned.
10. Recovery status is visible to the user. A recovery failure is never silently treated as a successful commit.
11. Storage technology is an implementation detail for later.

## 8. Findings model and release gate — FROZEN

1. **Four separate dimensions per finding** (severity and evidence are never mixed):
   - Severity: blocker, error, warning, informational.
   - Evidence classification: measured, checked, calculated, simulated, estimated, unverified assumption.
   - Freshness: current, stale, superseded.
   - Lifecycle: open, resolved, waived.
2. Findings from every source keep their origin, a stable object reference where available, the exact result/source identifier, the dependency manifest and the revision context. **Manual-review findings** are supported without an engine result.
3. When a source result becomes stale, its findings are preserved and marked stale. They are never treated as current, nor as proof that the issue was resolved.
4. **Waivers** are human-only, with a written reason, approver identity, timestamp, exact revision and relevant aspect fingerprints. They never transfer automatically to a new revision; re-evaluation is required when the revision or relevant dependencies change. **Deterministic safety-critical blockers are non-waivable by default.**
5. **Required analyses** follow from project requirements, project type and applicable design features. An analysis that is genuinely not applicable is recorded explicitly with its justification, never silently omitted.
6. Warnings and waivers stay visible in release review. The configured release policy governs acknowledgement and approval.
7. **A release requires:**
   - a known, integrity-verified revision;
   - every applicable required analysis present and valid;
   - no current open hard blockers;
   - required warnings acknowledged according to policy;
   - approvals bound to the exact release revision;
   - no parked candidates or unfinished transactions;
   - no unresolved project integrity or synchronisation problems.
8. Every release is **immutable** and preserves its generated output files, file hashes, the exact project fingerprint, the selected results and manifests, waivers, approvals, applicable tool versions and the release report.
9. The release report distinguishes calculated, simulated, checked, estimated and physically measured/verified evidence. Physical verification is never claimed without recorded supporting evidence.

## 9. PCBSim storage reconciliation and migration (review correction 1)

What PCBSim keeps today, according to its own documentation: a workspace list (`~/.pcbsim/espaco.json`) and project folders under Documents (`pcbsim-placas/<id>/`) holding the `.pcb_sim` file and builds; user-level libraries and indexes under `~/.pcbsim/` (part sheets, peripherals, thermal sheets, 3D-model associations, component index, datasheets, model cache); a project-level library folder (`pcbsim-biblioteca/`); caches keyed by file hashes (for example the thermal grid) and build folders. It keeps **no revision history**.

Rule: **one project, one folder, one RECORD.** After import there is exactly one live engineering state. PCBSim's formats become import, export and engine-interchange formats only. There are never two project histories or two sources of engineering truth.

| PCBSim store | Treatment in PCBStudio |
|---|---|
| `.pcb_sim` project file | Read once by an import adapter and converted into PCBStudio project settings (bench set-ups, externals, start states), which RECORD versions as declared inputs. The original file is preserved as an imported artefact. PCBStudio never treats a `.pcb_sim` as live state afterwards. An export adapter may write one for use with PCBSim; it is marked as an export. |
| The input structure the reused PCBSim core expects | Built by the engine adapter from the project settings, inside the job's immutable input package. The core runs as an engine under the contract; it never reads or writes project authority. |
| Workspace list and `pcbsim-placas` folders | Not used. PCBStudio keeps only a recent-projects list of pointers (path and last seen fingerprint) with no engineering content. An "import from PCBSim" action reads PCBSim's workspace without modifying it. |
| Project-level library (`pcbsim-biblioteca/`) | Imported as declared, versioned project inputs. |
| User-level libraries, component index, datasheets, 3D-model associations | External dependencies under section 4: referenced by content hash in manifests and supplied as declared, versioned inputs. Imported once into PCBStudio's own library with their origin recorded. No live sharing of PCBSim's folders. |
| Hash-keyed caches (thermal grid and similar) | Replaced by published results with manifests. Any remaining internal cache is disposable, confined to job working areas, and never a source of truth. |
| Firmware build folders, compiled helpers, installed tools | Job scratch or engine installations. What was actually used is recorded by hash or version in the manifest. |

Consequences: an import never modifies or deletes PCBSim's data; the import is recorded in RECORD (source, time, fingerprints); nothing is synchronised back automatically; PCBSim can still open the same KiCad project independently, and nothing it stores is treated as PCBStudio truth.

## 10. Approval identity, non-waivable blockers and default release policy — initial definitions (review correction 4)

These are initial definitions for the single-user Windows application. They implement sections 6 and 8; they do not change them.

### 10.1 Approver identity and approval provenance

- The approver is identified by a display name entered once in PCBStudio's settings, together with the Windows account name and the computer name under which PCBStudio runs.
- Every approval or waiver records: those three items, the local and UTC time, the PCBStudio version, the door through which it was requested, the exact revision fingerprint, the relevant aspect fingerprints, and the identifiers of the exact candidate, result or finding.
- An approval or waiver can only be **granted** by an interactive confirmation in the PCBStudio window. The command and MCP doors can request one; they cannot grant it.
- **Limits, stated plainly:** this is attribution, not authentication. Version 1 does not verify who the person is, has no passwords and no signatures, and cannot stop software running with the user's own rights from imitating the user. The record detects accidental corruption; it is not proof against deliberate tampering by someone with access to the files. Team identities and signed approvals are outside version 1.

### 10.2 Initial non-waivable blocker registry

An entry qualifies only if it is a deterministic check (evidence class "checked") and its failure can cause a hazard or immediate destruction, or breaks the integrity of the project or of a release.

| ID | Blocker |
|---|---|
| INT-1 | Unknown integrity failure, or an external divergence still awaiting reconciliation |
| INT-2 | An unfinished or failed write-back transaction, or an incomplete recovery |
| INT-3 | Release content that does not match the approved revision fingerprint |
| SAF-1 | A copper short between different nets, including supply to ground |
| SAF-2 | An absolute-maximum rating exceeded, or a reversed supply, on a part according to its part data |
| SAF-3 (reserved) | Creepage or clearance violation on nets declared as hazardous voltage. Active only once a deterministic check for it exists. |

A blocker raised by wrong input data is cleared by correcting that data, which is a recorded change, not by a waiver. Changing the registry itself is a recorded policy change, not a waiver.

### 10.3 Default release policy (initial)

- **Required when applicable:** KiCad's own electrical and design rule checks with their baseline; copper against schematic; the supply check (rail voltages, source and regulator limits, absolute maxima) when a supply is recognised; firmware build and emulated start-up when the project declares firmware for a supported chip. Anything not applicable is recorded with its justification.
- **Other analyses** are optional by default. If one was not run, the release report says so.
- **Blockers:** none open. Registry blockers must be resolved. Other blockers may be waived with a written reason.
- **Errors:** resolved or waived. An open, unwaived error stops the release.
- **Warnings:** acknowledged before release; the acknowledgement is recorded.
- **Informational findings:** shown; no action required.
- **Approval:** one release approval bound to the exact revision fingerprint. In a single-user set-up the same person may approve both the design and the release; the record shows this and claims no separation of duties.
- **Physical evidence:** reported only when a measurement record is attached (files, description, who and when). Otherwise the report states that nothing was physically verified.
- The policy is versioned, and each release stores the policy version it used.

## 11. How the parts act together

| Event | What happens |
|---|---|
| Open a project | IN reads the files; RECORD classifies integrity (known / external divergence / unknown failure); UNDERSTAND builds the Board Model for that revision and its aspect fingerprints; SHOW draws it. |
| Run an analysis | RUN checks the declaration, hands the engine only its declared inputs, runs the job; the contract layer writes the manifest; the output is staged; the publication gate sets valid / valid-with-warnings / invalid; findings are created; SHOW adds layers. |
| The user edits in KiCad | The changed project fingerprint is detected; a new revision is recorded; results whose aspect fingerprints changed become stale, with their findings. |
| A change engine runs | It works on a snapshot and returns a candidate; scope check, baseline-compared KiCad checks and rebuild check run; the exact candidate is shown for approval; the journaled write-back and round-trip verification follow; the Board Model is rebuilt and affected results invalidated. |
| Something fails midway | The journal identifies the unfinished transaction; the preserved original is restored without overwriting unexpected external changes; the user sees the recovery status. |
| Release | JUDGE applies the release requirements; OUT generates the files; RECORD stores the immutable release with its evidence. |

## 12. Contradictions and tensions found

| # | Tension | Position |
|---|---|---|
| C1 | The master document records "preserve and extend PCBSim" as final; decision 4 builds a new shell and reuses PCBSim's core. | Not a reversal: the core is preserved, the app shell is new. The master document must be updated. |
| C2 | PCBSim's rule "never write into the KiCad or firmware folder", and its separate workspace under Documents, conflict with controlled write-back into KiCad files and with RECORD living inside the project folder. | **Reconciled in section 9.** One project, one folder, one RECORD; PCBSim's stores become import, export and interchange formats. Adapting the reused core is real work, not a rename. |
| C3 | The engine contract forbids undeclared file and network access "by default", but third-party engines are ordinary Windows programs. Strict isolation needs an operating-system sandbox; staging inputs only limits what an engine is *given*, not what it *can reach*. | Unresolved. Version 1 must state which enforcement level it actually achieves. |
| C4 | "No network by default" conflicts with tools that download by design: PlatformIO (toolchains, libraries), datasheet retrieval, KiCad's 3D-model library. | Needs network access as an explicit, declared and logged capability, with content pinned by hash where possible. |
| C5 | Engines that read native KiCad files are tracked at project level, so any edit invalidates their results. That is exactly the expensive group (routers, KiCad's own checks) on a low-end PC. | Section 5.1: aspect-scoped inputs wherever technically possible; native-snapshot engines keep project-level tracking; correctness is not weakened. The limitation is recorded per engine and its real cost benchmarked before an expensive engine is adopted. |
| C6 | "No write-back while KiCad is open" protects data but rules out a live link to a running KiCad, which was mentioned earlier as a way to make the two feel closer. | The initial policy stands. A live link would need its own policy later. |
| C7 | KiCad is the editor, so "external divergence" is the **normal** daily event, yet the vocabulary (divergence, reconciliation) describes it like a fault. | The everyday path must be defined: a clean KiCad save with nothing pending should become a new revision without friction. |
| C8 | Release requires "no open hard blockers" and acknowledged warnings, but severity also has "error". | Addressed by the default release policy (section 10.3): errors must be resolved or waived. |

## 13. Major unresolved risks

| # | Risk | Why it matters |
|---|---|---|
| R1 | **Lossless change handling of KiCad files.** PCBSim has a reader, not a writer. The scope check needs a structural comparison of KiCad files that preserves everything it does not understand. | The whole CHANGE path depends on it. Candidates written by a router itself reduce the need for an own writer, but not for the comparison. |
| R2 | **Crash-safe multi-file write-back on Windows**, written by AI-assisted coding. | Journals and recovery are easy to get subtly wrong. **Stage 4 is not complete without fault-injection tests at every transaction phase** (see the Stage 4 exit condition). |
| R3 | **Infrastructure before features.** Fingerprints, manifests, gates, journal and record could take a long time before anything visible exists. | A solo project can stall. **Controlled by the Stage 1 scope rule:** only the minimum for one vertical slice; no generic frameworks, agent infrastructure or speculative abstractions. |
| R4 | **Normalised fingerprints of content we do not parse.** Aspects cover only what the Board Model understands. | Unmodelled content must fall under the project fingerprint, or false validity becomes possible. |
| R5 | **Low-end hardware.** The window engine alone used about 660 MB on the owner's laptop; routers and the field solver are unmeasured there. | Performance claims need planned measurements on that machine, including the cost of project-level invalidation for native-file engines (section 5.1). |
| R6 | **Unverified assumptions** carried into the design: reliable detection of "open in KiCad"; KiCad 10 behaviour of the candidate tools; whether Vector accepts an outside MCP server. | Each needs a check when its stage arrives. |
| R7 | **Licences.** PCBStudio inherits AGPL from PCBSim's code; every reused engine adds terms; the wish to earn money under this licence is undecided. | Affects what can be bundled and how the project can be funded. **Licence and distribution gate** (section 15): no distribution and no commercial decision before a reviewed licence inventory. Commercial and legal conclusions stay unresolved until then. |
| R8 | **Identity, blocker registry and release policy exist only as initial definitions** (section 10). Identity is attribution only, with no authentication. | The definitions need the owner's review and will need revisiting with real projects. Nothing in the product may suggest stronger identity guarantees than these. |
| R9 | **Single-maintainer and young upstream projects** among the engines to reuse. | Mitigated by the adapter design; still a maintenance load. |

## 14. Not yet confirmed or defined

These are inputs the blueprint needs, not new architectural decisions:

- Confirmation of rows 9 and 10 of section 1 (reuse rules, main layout).
- How the `PCB-STUDIO` repository starts: from the Windows-port history or as a plain copy of files.
- Language of new code and documentation (PCBSim is in Portuguese).
- The enforcement level for engine isolation in version 1 (C3, C4).
- The everyday "edited in KiCad" path (C7).
- The owner's review of the initial definitions written by the assistant: the external-editing policy (section 7, item 8), the PCBSim migration strategy (section 9), and approver identity, blocker registry and default release policy (section 10).

## 15. Development blueprint (for review)

Rules for every stage: small tasks; every task arrives with its tests; nothing is merged unless the tests pass on GitHub's Windows machines (Windows-only CI at the start; Linux and Mac machines are added when cross-platform support becomes an actual requirement); architectural rules are themselves tested (for example, an analysis tool that tries to write must fail a test); licence check before any code is brought in; the owner's PC is used only for planned looks and measurements.

| Stage | Content | Exit condition |
|---|---|---|
| 0. Setup | Create `PCB-STUDIO` (public; AGPL licence and credits kept from the first commit); test pipeline on GitHub; **licence inventory started**; bring in PCBSim's core as one block with its origin recorded. No product features. | Empty app builds and its tests run on GitHub's Windows machines. |
| 1. One vertical slice | **Only the minimum infrastructure needed to show one complete slice through all four services** (review correction 5): the one tool reachable through its doors and a minimal job contract (RUN); project fingerprint, snapshot, append-only record and integrity classification (RECORD); a Board Model with only the aspect fingerprints this slice needs (UNDERSTAND); the new window with the one 3D view showing board and parts (SHOW). One existing, cheap analysis (copper against schematic) goes through the contract and the publication gate. **Excluded:** generic plugin or engine frameworks, the engine manager, write-back and its journal, retention and pruning, a release-policy engine, agent infrastructure, and any abstraction no current feature requires. | Open a KiCad project, see it in 3D, run the check, get a published finding with its manifest; edit in KiCad; the new revision is detected and the result goes stale. |
| 2. Analysis set 1 | PCBSim's existing engines under the contract: DC and power, heat, circuit simulation, firmware build and emulation; KiCad's own rule checks with baseline comparison; the full findings model and the review list (JUDGE). | Every result carries a manifest and a validity status; stale marking works per aspect. |
| 3. Release | Release gate, release policy, manufacturing files through KiCad's own tools, immutable release record and honest report (OUT). | First version useful to others: check, simulate, review and release a KiCad board. **The licence and distribution gate must be passed before it is distributed.** |
| 4. Controlled change | Candidate staging, scope check, baseline-compared checks, approval view, journaled write-back, round-trip verification and recovery, proven first with one simple change engine. | **Fault-injection tests at every write-back transaction phase** (review correction 3), covering forced process termination, partial multi-file replacement, disk-full conditions, file-lock conflicts and restart recovery. They must verify idempotent recovery, preservation of the original revision, and that no incomplete transaction is ever reported as committed. The stage is not complete without them. |
| 5. Heavy engines | Engine manager; routing backends chosen by our own benchmark; copper analysis; signal integrity fast tier, then the openEMS tier. | Each engine measured on the owner's laptop before it is offered. For native-snapshot engines the benchmark includes the real cost of project-level invalidation (section 5.1). |
| 6. Firmware extension | Project generation, more chips, flashing. | — |
| 7. Assistants | "Connect an AI assistant" screen; agents acting only through tools and gates. | Every function still works with AI switched off. |
| 8. Design from a description, then case design | Spec, parts, schematic with AI; enclosure. | — |

**Licence and distribution gate (review correction 6).** Before PCBStudio is distributed as an application or installer, and before any commercial model is decided, a reviewed inventory must exist of all inherited and third-party licences, their obligations and any compatibility concerns. Publishing source in the public repository keeps the inherited licence and credits from the first commit. Commercial and legal conclusions are explicitly unresolved until that review; nothing in this document is legal advice.

Order logic: prove the architecture end to end with the cheapest real function first; deliver a useful read-only product (stages 1 to 3) before building the write path; add expensive engines only after the contract, gates and record exist.

## 16. Relation to the master research document

That document was written before these decisions and has not been changed. When the owner asks, update there: the "existing foundation" decision (now: reuse the core in a new shell); open questions 1 to 3 (source of truth, editing, data model: answered here); the repository location (new `PCB-STUDIO` repository); and the roadmap (replaced by section 15).
