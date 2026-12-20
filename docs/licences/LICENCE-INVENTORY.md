# Licence inventory

**Status: started, not reviewed.**

Record of task T-112, Stage 0 step 11, started on 2026-12-20. It lists the
third-party items of this repository, each with its own licence as it was
read. It is a record, not legal advice. It selects no licence for PCBStudio
and names none as PCBStudio's (section 2). It merges no licence with another,
and nothing in it says that PCBStudio inherits one.

## 1. What this inventory is for

It serves the licence and distribution gate of architecture section 15
(`docs/architecture/ARCHITECTURE.md`): "Before PCBStudio is distributed as an
application or installer, and before any commercial model is decided, a
reviewed inventory must exist of all inherited and third-party licences, their
obligations and any compatibility concerns." The Stage 0 row of that section
asks that the inventory is started.

This inventory does not pass that gate. It is started. It is not reviewed and
not complete: nobody has reviewed it, the compatibility of the licences with
each other is not assessed, and the open points of section 6 are open. No
distribution and no commercial decision can rest on it. DR-0001 says how the
word "inherited" of the gate is read.

## 2. PCBStudio's own licence

PCBStudio's own licence is not selected. DR-0001
(`docs/architecture/decisions/DR-0001-licence-clarification.md`) says:
"PCBStudio's own licence is independently pending. It is not selected and is
deliberately deferred. It is never derived from PCBSim." This inventory names
no licence as PCBStudio's. The selection is the owner's decision only. Every
licence below belongs to the item of its row and to nothing else.

## 3. What the rows of PCBSim describe

Rows L1 to L14 describe the audited PCBSim source snapshot: the approved
source commit `a297f9282ab2bb21078d57fa4ffb954c3ac32449` of
`https://github.com/emmomin2007-ops/pcb-tester`, and the audit evidence in
this repository, `docs/licences/PCBSIM-AUDIT.md` and
`docs/licences/PCBSIM-SHA256.txt`. This inventory does not claim that
`reference/pcbsim/` is imported (owner's decision of 2026-12-18): when it was
written, that folder did not exist.

Each licence and each component inside PCBSim is identified by its path
relative to that snapshot. In section 4 such paths follow the word
"Snapshot:". Their future destination is
`reference/pcbsim/<source-relative-path>`. That destination does not exist
until task T-111 imports the snapshot, and no future import path is described
here as an existing path (owner's decision of 2026-12-20). Paths that follow
the word "Repository:" exist in this repository.

## 4. The inventory

One row for each third-party item. L1 is PCBSim. L2 to L11 follow section 4.1
of the audit record, whose components were compared with their upstream
sources. L12 to L14 follow its section 4.2: the licence was read in PCBSim's
tree, and the origin is reported as PCBSim's own files state it. L15 to L18 are
the four sources of adapted wording (T-063). Each licence is given in the
wording of its record: the audit record for L1 to L14, `THIRD_PARTY_NOTICES.md`
for L15 to L18.

| Item | Where it sits | Source and commit | Licence as read | Date read | Obligations noted | Open points |
|---|---|---|---|---|---|---|
| L1. PCBSim, the audited source snapshot that T-111 imports | Not in this repository when this inventory was written. Future destination: `reference/pcbsim/`, which does not exist until T-111 imports the snapshot. The audit evidence is in this repository: `docs/licences/PCBSIM-AUDIT.md` and `docs/licences/PCBSIM-SHA256.txt`, 264 files | `https://github.com/emmomin2007-ops/pcb-tester`, public, a fork of `https://github.com/rafaelandresmaio2005-ui/pcb-tester`; branch `windows-port`; commit `a297f9282ab2bb21078d57fa4ffb954c3ac32449`; tree `9bb700b53f94c33268f50d468aaa13fbb38029b1`; 196 commits | AGPL-3.0-or-later: `LICENSE`, the text of the GNU Affero General Public License, version 3 (19 November 2007), and `pyproject.toml`, which says `license = "AGPL-3.0-or-later"`. Both paths are relative to the snapshot | 2026-12-18 | T-100's reading (audit record, section 8): Permits it. Section 4: "You may convey verbatim copies of the Program's source code as you receive it", with the notices kept and a copy of the licence given. The copy keeps `LICENSE` and every notice. Nothing is added inside the copy (DR-0004). Any reuse of PCBSim code in PCBStudio needs its own licence and provenance review (the owner's AC9 ruling; workflow section 8.1) | The owner's AC9 ruling of 2026-12-18 is a limited approval; its five limitations are not waived (section 6). `src/pcbsim/ponte/ponte_spice.c` restates structure declarations of libngspice's interface; libngspice itself is not in the tree (audit record, 4.4). Found by T-112 on 2026-12-20: no line of the snapshot names a copyright holder for PCBSim's own files (section 6, point 9) |
| L2. occt-import-js 0.0.23, a bundled component of PCBSim; it holds the WebAssembly binary | Snapshot: `src/pcbsim/ui/vendor/occt-import-js.wasm`, `occt-import-js.js`, `OCCT-IMPORT-JS-LICENSE.txt`. Repository: its corresponding source, `reference/corresponding-source/occt-import-js-0.0.23.tgz`, which holds the same binary as `package/dist/occt-import-js.wasm`; recorded in `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` | The npm package 0.0.23, published from `https://github.com/kovacsv/occt-import-js` at `c2148e54b456b571238d35cac037d304053d64b2`. These files and `OCCT-LICENSE.txt` are byte-identical to the package's files in `dist/` | LGPL-2.1: the package metadata and the package's `LICENSE.md` | 2026-12-18 | T-100's reading (audit record, section 8): For source, section 1: "You may copy and distribute verbatim copies of the Library's complete source code as you receive it". The binary is object code. Its corresponding source archives are kept under `reference/corresponding-source/`, with their origins and verification documented in `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` | Limitation 1 of the AC9 ruling. T-100's reading leaves open whether this arrangement meets the object-code conditions of LGPL-2.1, its sections 4 and 6, and the notice condition of the exception |
| L3. Open CASCADE Technology 7.6.1, inside that binary | Snapshot: inside the binary of L2; its licence text is `src/pcbsim/ui/vendor/OCCT-LICENSE.txt`. Repository: its corresponding source, `reference/corresponding-source/OCCT-V7_6_1.tar.gz`, and the exception text, `docs/licences/third-party/open-cascade-7.6.1/OCCT_LGPL_EXCEPTION.txt` | `https://git.dev.opencascade.org/repos/occt.git` at `d2abb6d844231cb8f29be6894440874a4700e4a5`, the submodule commit of occt-import-js 0.0.23; the tag `V7_6_1` on the GitHub mirror points to it | LGPL-2.1 with the Open CASCADE Exception 1.0: `LICENSE_LGPL_21.txt` and `OCCT_LGPL_EXCEPTION.txt` at that commit | 2026-12-18 | T-100's reading (audit record, section 8): as in L2. The exception names a prominent notice in supporting documentation. The Open CASCADE notice is carried in `THIRD_PARTY_NOTICES.md`, section 6.2, and in `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md`. It is an attribution and decides nothing | Limitation 1 of the AC9 ruling, as in L2 |
| L4. Chevrotain 9.0.1, a bundled component of PCBSim | Snapshot: `src/pcbsim/ui/vendor/chevrotain.module.min.js`; its first line names `chevrotain - v9.0.1`. Repository: `docs/licences/third-party/chevrotain-9.0.1/` | Byte-identical to `examples/jsm/libs/chevrotain.module.min.js` of three.js r170; Chevrotain's tag `v9.0.1` is commit `81f0fed9812bb817aff61cbab7a67ef0216c98ff` | Apache-2.0: `LICENSE.txt` and `NOTICE.txt` at that commit | 2026-12-18 | T-100's reading (audit record, section 8): Permits it. Section 4: "You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium", with a copy of the licence and, where section 4(d) applies, the NOTICE text. Both are kept in `docs/licences/third-party/` | Limitation 2 of the AC9 ruling: whether section 4(d) applies to the Chevrotain copy; its NOTICE is kept as a precaution |
| L5. QEMU patch, its 13 files under GPL-2.0-or-later | Snapshot: `src/pcbsim/qemu_patches/entradas-gpio.patch`, for the 6 new files and 7 of the 9 changed files. Repository: `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/COPYING` | `https://github.com/espressif/qemu`, signed tag `esp-develop-9.2.2-20261109`, commit `7411393a2f61e6f0b05af00276d30780769e0839`. For each of the 9 existing files that the patch changes, the Git blob ID before the change equals the file at this commit | 13 files GPL-2.0-or-later: the 6 new files by their SPDX lines, the 7 other changed files by their headers or, without one, by QEMU's `LICENSE` | 2026-12-18 | T-100's reading (audit record, section 8): Permits it. Section 1: "You may copy and distribute verbatim copies of the Program's source code as you receive it", with the notices kept and a copy of the licence: `COPYING` | None recorded |
| L6. QEMU patch, its 2 files that are MIT upstream | Snapshot: `src/pcbsim/qemu_patches/entradas-gpio.patch`, for the changes to `accel/tcg/tcg-accel-ops-icount.c` and `accel/tcg/tcg-accel-ops-rr.c`. Repository: `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/accel-tcg-MIT-NOTICE.txt` | `https://github.com/espressif/qemu`, signed tag `esp-develop-9.2.2-20261109`, commit `7411393a2f61e6f0b05af00276d30780769e0839`. For each of the 9 existing files that the patch changes, the Git blob ID before the change equals the file at this commit | 2 files MIT by their headers: `accel/tcg/tcg-accel-ops-icount.c` and `accel/tcg/tcg-accel-ops-rr.c`. This is the licence of the two files upstream | 2026-12-18 | T-100's reading (audit record, section 8): Permits it: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software." The notices are kept | Limitation 3 of the AC9 ruling: under which licence the PCBSim author's changes to the two QEMU files stand. It is unresolved |
| L7. Graphify 0.9.124, its 9 upstream files | Snapshot: `.claude/skills/graphify/SKILL.md` and the 8 files in `.claude/skills/graphify/references/`. Repository: `docs/licences/third-party/graphify-0.9.124/` | Byte-identical to `graphify/skill.md` and `graphify/skills/claude/references/` of `Graphify-Labs/graphify` at `d249de367088771edfe9acbc9613583899cafc89`, the tag `v0.9.124` of the `graphifyy` 0.9.124 release | Apache-2.0 with `NOTICE` since 2026-07-22, when the project relicensed from MIT (commit `ba7f9ea9d8c2c7c7807957010bec34543c20e20a`); by its `NOTICE`, earlier contributions remain available under MIT, `LICENSE-MIT` | 2026-12-18 | T-100's reading (audit record, section 8): Permits it. Section 4: "You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium", with a copy of the licence and, where section 4(d) applies, the NOTICE text. Both are kept in `docs/licences/third-party/`. For the earlier contributions under MIT: Permits it: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software." The notices are kept | None recorded |
| L8. `.graphify_version`, a local file next to Graphify | Snapshot: `.claude/skills/graphify/.graphify_version` | The audit record classifies it as "the installer's version stamp" (4.1) | None is stated for it in the audit record | 2026-12-18 | None noted | None recorded |
| L9. `.claude/settings.json`, a local file next to Graphify | Snapshot: `.claude/settings.json` | The audit record classifies it as "modified Graphify installer output; the origin of its three wrappers is unestablished" (4.1) | Open. The audit record: "For `.claude/settings.json` the licence treatment is open" | 2026-12-18 | None noted: the licence treatment is open | Limitation 4 of the AC9 ruling. The origin of its three wrappers is unestablished |
| L10. `.graphifyignore`, a local file next to Graphify | Snapshot: `.graphifyignore` | The audit record classifies it as "PCBSim's own file" (4.1) | None is stated for it in the audit record. As PCBSim's own file it belongs to L1 | 2026-12-18 | As L1 | None recorded |
| L11. jQuery 3.6.0, a bundled component of PCBSim | Snapshot: `src/pcbsim/ui/orca/jquery-3.6.0.min.js`; its first line carries its copyright notice and points to its licence. Repository: `docs/licences/third-party/jquery-3.6.0/LICENSE.txt` | Byte-identical to the npm package 3.6.0 and to `https://code.jquery.com/jquery-3.6.0.min.js`; the tag `3.6.0` is commit `0cc1ad64ab0f482c13d6edd2a5226f309dd00006` | MIT: `LICENSE.txt` at that commit | 2026-12-18 | T-100's reading (audit record, section 8): Permits it: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software." The notices are kept | None recorded |
| L12. three.js 0.170.0, a bundled component of PCBSim | Snapshot: `src/pcbsim/ui/vendor/three.module.min.js`, `OrbitControls.js`, `VRMLLoader.js` | As PCBSim states it. `src/pcbsim/ui/vendor/LEIA-ME.md`: unchanged, except the import path in `VRMLLoader.js` | MIT: `src/pcbsim/ui/vendor/THREE-LICENSE`, 1,081 bytes, SHA-256 `4c40a1ef62450b857c3b2aaf294936304cd552d965fbcd9d32d4c5bcf4ba4454` | 2026-12-18 | T-100's reading (audit record, section 8): Permits it: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software." The notices are kept | Limitation 5 of the AC9 ruling: not compared with its upstream source |
| L13. OrcaSlicer-derived interface files, bundled in PCBSim | Snapshot: `src/pcbsim/ui/orca/`: `global.css`, `home.css`, `home.js`, `i18n.js`, three icons and two images. Derived outside it: `src/pcbsim/ui/inicio.html`, `barra.css` and `app.html` | As PCBSim states it. `src/pcbsim/ui/orca/ORIGEM.md`: `https://github.com/SoftFever/OrcaSlicer`, commit `77e5424215e16acd2ddee605e65001cd0a8078bf`; it lists which files were changed | AGPL-3.0: `src/pcbsim/ui/orca/LICENSE`, byte-identical to PCBSim's `LICENSE` | 2026-12-18 | T-100's reading (audit record, section 8): Permits it. Section 4: "You may convey verbatim copies of the Program's source code as you receive it", with the notices kept and a copy of the licence given. The copy keeps `LICENSE` and every notice | Limitation 5 of the AC9 ruling: not compared with their upstream source |
| L14. ESP32 4 Channel Relays, an example board by Leo Manangka, bundled in PCBSim | Snapshot: `examples/reles-4-canais/`: the KiCad schematic and board, renamed, and three 3D models in `lib/3dmodel/` | As PCBSim states it. `examples/reles-4-canais/ORIGEM.md`: `https://github.com/leomanangka/esp32-4-channel-relays`, commit `3c7d3b1`. The firmware in `firmware/` was written for PCBSim | CERN-OHL-P-2.0: `examples/reles-4-canais/LICENSE`, 8,853 bytes, SHA-256 `7519475f9fa2a54246281e451545bee2da5d1d603495825514416376e5b7de40` | 2026-12-18 | T-100's reading (audit record, section 8): Permits it. Section 3.1: "You may copy and Convey verbatim copies of Covered Source, in any medium, provided You retain all Notices." | Limitation 5 of the AC9 ruling: not compared with its upstream source |
| L15. Source A of the adapted wording (T-063): shinpr/agentic-code | Repository: wording in `dev/WORKFLOW.md`, rows A1 and A2 of `THIRD_PARTY_NOTICES.md`, section 4. The source texts are also quoted as evidence in `dev/changes/stage-0-foundation/design.md` and in `THIRD_PARTY_NOTICES.md` | `https://github.com/shinpr/agentic-code`, commit `11500fd6c72641fe6bf9830cc4a1c00ed7c89d3a` | MIT: `LICENSE` at that commit, SHA-256 `d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c` | 2026-12-12; read again on 2026-12-14 | The licence file says: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software." It is carried whole in `THIRD_PARTY_NOTICES.md`, section 3 | None recorded for this source. For all four sources: section 6, point 7 |
| L16. Source B of the adapted wording (T-063): shinpr/claude-code-workflows | Repository: wording in `dev/WORKFLOW.md`, row B1 of `THIRD_PARTY_NOTICES.md`, section 4; quoted as evidence as in L15 | `https://github.com/shinpr/claude-code-workflows`, commit `4448ab19c7f1296bceb866066f515434b854f0fc` | MIT: `LICENSE` at that commit, SHA-256 `d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c` | 2026-12-12; read again on 2026-12-14 | As L15. Its licence file is carried whole in `THIRD_PARTY_NOTICES.md`, section 3 | None recorded for this source |
| L17. Source C of the adapted wording (T-063): Tencent/LoopForge | Repository: wording in `dev/WORKFLOW.md`, row C1 of `THIRD_PARTY_NOTICES.md`, section 4, one sentence in translation; quoted as evidence as in L15 | `https://github.com/Tencent/LoopForge`, commit `d648d89a97225a319d6bc458a2bf252781ef7201` | Its licence file says: "LoopForge is licensed under MIT, except for the third-party components listed below". `LICENSE` at that commit, SHA-256 `0ef2788f38c5da571d5493eaa944745929d3814d9c56a22389ac418e310ba89f` | 2026-12-12; read again on 2026-12-14 | Its licence file is carried whole, with its list of third-party components, in `THIRD_PARTY_NOTICES.md`, section 3 | None recorded for this source |
| L18. Source D of the adapted wording (T-063): Jeffallan/claude-skills | Repository: wording in `dev/WORKFLOW.md`, rows D1 to D9 of `THIRD_PARTY_NOTICES.md`, section 4; `AGENTS.md`, section 3, quotes the sentence of row D9; quoted as evidence as in L15 | `https://github.com/Jeffallan/claude-skills`, commit `06f89ecb6b66044e720cc2d8c082546ee1c1e038` | MIT: `LICENSE` at that commit, SHA-256 `06dcddbb6908a0c6dd4a9e8ec822eea41d5a460a53089fecccc8a68049e99241`. The file names no copyright holder | 2026-12-12; read again on 2026-12-14 | As L15. Its licence file is carried whole in `THIRD_PARTY_NOTICES.md`, section 3 | The unresolved governance issue of `THIRD_PARTY_NOTICES.md`, section 5 (section 6, point 8) |

The column "Obligations noted" gives T-100's reading from the audit record,
section 8, for L1 to L14. That reading is not legal advice and not the owner's
ruling, and it does not say that an obligation is met.

## 5. The supplementary files of T-100

Every supplementary file of T-100 (its AC13), under its own component. The
values are those of the audit record, section 10. On 2026-12-20 each was
computed again from the Git objects of this branch, with the same result.

| Component | Path | Bytes | SHA-256 | Kind |
|---|---|---|---|---|
| L2, occt-import-js 0.0.23 | `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` | 7,850 | `60f4aa50c230a94f0a4979e08a433313f39dee2cea614f68d2424f2472c90342` | authored |
| L2, occt-import-js 0.0.23 | `reference/corresponding-source/occt-import-js-0.0.23.tgz` | 4,382,337 | `eaab9ca7bf02799360d8fc70468dc8bf78eb2073c3fafb1ff982006e558fc1f3` | verbatim archive |
| L3, Open CASCADE Technology 7.6.1 | `docs/licences/third-party/open-cascade-7.6.1/OCCT_LGPL_EXCEPTION.txt` | 663 | `04580a884ea6cea294402649ff7b5cbb167d47462d1340a4ed33e550db10a81b` | verbatim |
| L3, Open CASCADE Technology 7.6.1 | `reference/corresponding-source/OCCT-V7_6_1.tar.gz` | 48,218,968 | `2715d89a1bc44dfd34dab88f729c445ea93f6b57d6539b0c89614a80ae144a6c` | verbatim archive |
| L4, Chevrotain 9.0.1 | `docs/licences/third-party/chevrotain-9.0.1/LICENSE.txt` | 11,358 | `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30` | verbatim |
| L4, Chevrotain 9.0.1 | `docs/licences/third-party/chevrotain-9.0.1/NOTICE.txt` | 60 | `97e05b20b001658cebc74920c269ee3a2da6eb80bc789b7c2399f77b04b72933` | verbatim |
| L5, QEMU patch, 13 files under GPL-2.0-or-later | `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/COPYING` | 17,992 | `6f04ae8364d0079a192b14635f4b1da294ce18724c034c39a6a41d1b09df6100` | verbatim |
| L6, QEMU patch, 2 files that are MIT upstream | `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/accel-tcg-MIT-NOTICE.txt` | 4,246 | `67eedd095f213694908b800e72d0a26a225a1f03cadba3f854a3d6f12d31b85a` | authored |
| L7, Graphify 0.9.124 | `docs/licences/third-party/graphify-0.9.124/LICENSE` | 11,358 | `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30` | verbatim |
| L7, Graphify 0.9.124 | `docs/licences/third-party/graphify-0.9.124/LICENSE-MIT` | 1,068 | `36ecff6bbb97aca1be64e95f42538cf796adde5864edac583e620643c096931a` | verbatim |
| L7, Graphify 0.9.124 | `docs/licences/third-party/graphify-0.9.124/NOTICE` | 335 | `3448ea175bba09f6fed8a743000139fb4c7112de83f164355b5540b158576621` | verbatim |
| L11, jQuery 3.6.0 | `docs/licences/third-party/jquery-3.6.0/LICENSE.txt` | 1,097 | `d4db9ebe6f29f5168eac45ad713f055623ac5d0dcd5ba92da23d650ae012020d` | verbatim |

`docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` is the record of the
corresponding source of the WebAssembly binary. It also describes the archive
of L3 and carries the Open CASCADE notice. The licence files of L4 and L7 are
the same Apache-2.0 text, so they have the same SHA-256; each stays in the
folder of its own component.

## 6. Open points

Open means open: nothing here is guessed or settled.

Points 1 to 5 are the limitations of the owner's AC9 ruling of 2026-12-18,
word for word from the audit record, section 8. They are not waived.

```text
1. Whether the corresponding source in `reference/corresponding-source/` satisfies LGPL-2.1 Sections 4 and 6 and the prominent-notice condition of the Open CASCADE Exception.
2. Whether Apache-2.0 Section 4(d) applies to the Chevrotain copy. Its NOTICE is retained as a precaution.
3. The licence applicable to the PCBSim author's modifications to the two MIT-licensed QEMU files.
4. The licence treatment of `.claude/settings.json`.
5. The upstream provenance of three.js, the OrcaSlicer-derived files and the example board was not independently compared. Their origins are recorded as PCBSim's own records state them.
```

Further open points:

6. This inventory is not reviewed. The compatibility of the licences with each
   other, and with any future licence of PCBStudio, is not assessed.
7. The word comparison of 2026-12-12 behind L15 to L18 finds shared wording,
   not paraphrase, and was not repeated for the documents written after it
   (`THIRD_PARTY_NOTICES.md`, section 2).
8. Source D (L18): workflow section 2 describes it as concept only, while rows
   D1 to D9 show wording that was taken or adapted. The issue is unresolved,
   and the decision is the owner's (`THIRD_PARTY_NOTICES.md`, section 5).
9. Found by T-112 on 2026-12-20, read-only, in the Git objects of the
   snapshot: no line names a copyright holder for PCBSim's own files. The
   word "copyright" occurs in 10 of the 264 files: the licence texts
   `LICENSE`, `src/pcbsim/ui/orca/LICENSE` and
   `examples/reles-4-canais/LICENSE`; in `src/pcbsim/ui/vendor/`, the files
   `OCCT-IMPORT-JS-LICENSE.txt`, `OCCT-LICENSE.txt`, `THREE-LICENSE` and
   `three.module.min.js`; `src/pcbsim/ui/orca/ORIGEM.md`;
   `src/pcbsim/qemu_patches/entradas-gpio.patch`, in a line of an existing
   QEMU file; and `empacotar/windows/PCBSim.rc`, whose `LegalCopyright`
   value is `AGPL-3.0-or-later`. Nothing is added to the copy, and no holder
   is named here: the identities of PCBSim's history are not reproduced
   (T-100, AC5).

## 7. Not in this inventory

- The programs that `empacotar/windows/TERCEIROS.txt` of the snapshot names
  for PCBSim's Windows build: the QEMU binaries, ngspice, arduino-cli, Python,
  PlatformIO and Python libraries. They are not part of the snapshot's tree
  and are not imported (audit record, 4.3).
- PCBStudio's own files. They have no licence yet (section 2).
- Dependencies of a PCBStudio application. None exists: no application
  language or stack is selected in Stage 0 (`dev/WORKFLOW.md`, section 18).

## 8. How this inventory was written

Rows L1 to L14 take every licence, commit and path from the audit record
(`docs/licences/PCBSIM-AUDIT.md`, sections 1, 2, 4 and 8), which T-100 wrote
on 2026-12-18 from the sources named there. Rows L15 to L18 take theirs from
`THIRD_PARTY_NOTICES.md`, sections 2 to 5.

On 2026-12-20 T-112 read the snapshot's Git objects again, in the bare audit
clone on the owner's PC, for three things only: the bytes of `LICENSE`, the
licence statements of `README.md` and `pyproject.toml`, and the word search
of section 6, point 9. It read no upstream source again. Nothing of PCBSim
was run, built or tested.
