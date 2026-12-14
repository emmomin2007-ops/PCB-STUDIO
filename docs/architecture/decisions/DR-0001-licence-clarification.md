# DR-0001: Licence clarification

**DR-0001   Type:** governance change

**What changes and why:**

Scope: a licence clarification. No substantive architecture text is edited. The separately approved status-table updates record this clarification; sections 1–16 remain unchanged.

The owner ruled on 2026-12-12 that licences are separate: PCBStudio is its own project, and its licence is not taken from PCBSim. The frozen architecture document (`PCBStudio_FOUNDATIONAL_ARCHITECTURE_v1.md`, revision 2) contains three statements that say otherwise. This record supersedes them by name. It does not reinterpret them.

Superseded statements, quoted exactly:

1. Section 13, risk R7: "PCBStudio inherits AGPL from PCBSim's code". The rest of R7 stands.
2. Section 15, Stage 0 row: "(public; AGPL licence and credits kept from the first commit)".
3. Section 15, licence and distribution gate: "Publishing source in the public repository keeps the inherited licence and credits from the first commit."

What holds instead:

1. PCBStudio's own licence is independently pending. It is not selected and is deliberately deferred. It is never derived from PCBSim.
2. PCBSim retains its own licence and notices.
3. PCBSim's applicable obligations follow the code imported or reused from it.
4. The two licences are neither merged nor inherited.

The rest of the owner's separation rule:

- PCBStudio is intended to be free and open-source, but its own licence is pending selection, so its currently unlicensed files must not be called open-source. The root README must say exactly this.
- Licences of other bundled components, dependencies and assets are respected.
- When the PCBStudio licence is eventually selected, the licences of PCBSim and of the other planned source components are considered first.

On superseded statement 2: the repository stays public; its visibility is not in question. PCBSim's licence file and notices arrive with its import, inside its own subfolder.

Licence obligations (owner, 2026-12-12):

1. PCBSim's licence obligations apply to applicable PCBSim-origin code that is imported or reused.
2. Other third-party components, dependencies and assets retain their respective licence obligations.
3. These obligations do not automatically determine PCBStudio's own top-level licence.

How the remaining architecture phrases are read. Their text is not edited.

- Section 15, licence and distribution gate, "all inherited and third-party licences": the word "inherited" falls under point 1 and does not cover PCBStudio-authored material as a whole. The "third-party licences" fall under point 2 and are not limited to PCBSim.
- Section 13, risk R7, "the wish to earn money under this licence is undecided": "this licence" falls under point 1 and does not cover PCBStudio-authored material as a whole.

Noted, not edited:

- Master research document (`PCBStudio_MASTER_RESEARCH_AND_DECISIONS.md`), section 3, row "Baseline licence": "PCBSim is AGPL-3.0-or-later because it contains OrcaSlicer (AGPL-3.0) interface code **[REC]**. Anything built on it inherits that unless that code is replaced."
- Master research document, section 20, open question 18: "Licence and income: PCBStudio inherits AGPL-3.0-or-later from PCBSim; how the owner intends to earn money under that licence is undecided."
- These two lines match the superseded statements. The master research document stays unchanged by the owner's decision.
- Workflow specification (`PCBStudio_AI_DEVELOPMENT_WORKFLOW_v1.md`), revision 3, section 2: "PCBStudio itself stays under the licence inherited from PCBSim." Revision 4 replaces this sentence with the owner's separation rule and cites this record.

This record does not state what PCBSim's licence is, or what the licences of its bundled parts are. The PCBSim audit record establishes that before any import. This record is not legal advice.

**Affected controls or tasks:**

- Architecture document: the three statements above are superseded. A new row in its status table points to this record. The text of sections 1 to 16 is unchanged.
- Workflow specification, revision 4: section 2 (licence rule) and section 4 (the root `LICENSE` file is added when the owner selects PCBStudio's licence).
- The root README of the first commit.
- The PCBSim audit record and the PCBSim import.
- The licence inventory and the licence and distribution gate of architecture section 15. The gate stands, apart from the superseded sentence.
- Open, by the owner's decision only: the selection of PCBStudio's licence.

**New approach (for an unblock):** not applicable.

**Owner approval:** content approved by the owner on 2026-12-12. Written text accepted by the owner on 2026-12-12. Approval label: to be applied by the owner on pull request 1; not yet applied.
