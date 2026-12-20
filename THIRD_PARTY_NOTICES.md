# Third-party notices

This file carries the copyright and licence notices for third-party wording in
the documents of this repository, with the evidence for each attribution. It is
a record of sources and notices. It is not legal advice.

Sections 1 to 5 are the record of task T-063 and cover that wording. Section 6,
added by task T-112, carries the entry of PCBSim and one entry for each
component that PCBSim bundles. Section 6.2 carries the Open CASCADE notice for
the WebAssembly binary of occt-import-js 0.0.23.

## 1. What this file covers

`dev/WORKFLOW.md`, section 2, says: "adapted MIT text carries its copyright
notice in `THIRD_PARTY_NOTICES.md`."

Wording from four public repositories stands in `dev/WORKFLOW.md` (workflow
revision 4). Section 3 gives the notice of each source. Section 4 gives the
evidence, row by row. The same wording also stands in two other places, and the
notices of section 3 cover them too:

- `AGENTS.md`, section 3, quotes the sentence of workflow section 9.2 (row D9).
- `dev/changes/stage-0-foundation/design.md` and section 4 of this file quote
  the source texts as evidence.

## 2. Method and its limit

On 2026-12-12 the four documents that existed then were compared with 727
public source files of the nine repositories named in workflow section 2,
looking for runs of five or more identical words. The four documents are
`docs/architecture/ARCHITECTURE.md`, `dev/WORKFLOW.md`, DR-0001 and DR-0002.
The method finds shared wording. It does not find paraphrase.

- `docs/architecture/ARCHITECTURE.md`, DR-0001 and DR-0002 contain nothing from
  these sources.
- `dev/WORKFLOW.md` contains the wording listed in section 4.
- Nothing was found from the two repositories without a licence
  (`chris-hester/agentic-workflow-template`, all 27 text files;
  `Kaiohz/ai-driven`, all 327 text files), nor from `JetBrains/thinkrail`,
  `github/spec-kit` and `Fission-AI/OpenSpec` in the files named in workflow
  section 2.
- The comparison was not repeated for the documents written after it: DR-0003,
  the plan files, `AGENTS.md` and this file. For `AGENTS.md` the wording of
  rows A1 to D9 was looked for on 2026-12-14: only the wording of row D9 is in
  it, inside its quotation of workflow section 9.2.

On 2026-12-14 the four licence files and the eight source files were read again
at the commits named in section 3. Each licence file has the SHA-256 given in
section 3, which is the value recorded on 2026-12-12. Each source text of
section 4 was found in its source file.

## 3. The four sources and their notices

Each block below holds the licence file of its source, whole and unchanged,
between the two fence lines. The licence files of sources A and B have no final
line end. There one line end follows the last byte of the file, because the
closing fence needs a line of its own.

### Source A: shinpr/agentic-code

- Repository: `https://github.com/shinpr/agentic-code`
- Commit: `11500fd6c72641fe6bf9830cc4a1c00ed7c89d3a`
- Licence: MIT
- Licence file: `LICENSE` at that commit, SHA-256
  `d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c`
- Copyright line, exactly as in that file:
  `Copyright (c) 2025 Shinsuke Kagawa`
- Wording taken: rows A1 and A2 of section 4

The licence file, whole (1071 bytes):

```
MIT License

Copyright (c) 2025 Shinsuke Kagawa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Source B: shinpr/claude-code-workflows

- Repository: `https://github.com/shinpr/claude-code-workflows`
- Commit: `4448ab19c7f1296bceb866066f515434b854f0fc`
- Licence: MIT
- Licence file: `LICENSE` at that commit, SHA-256
  `d015480e60d1dfcee8bc5ca7fae0e6930f56fbfb5f7cc7461be523c93a1b445c`
- Copyright line, exactly as in that file:
  `Copyright (c) 2025 Shinsuke Kagawa`
- Wording taken: row B1 of section 4

The licence file, whole (1071 bytes):

```
MIT License

Copyright (c) 2025 Shinsuke Kagawa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Source C: Tencent/LoopForge

- Repository: `https://github.com/Tencent/LoopForge`
- Commit: `d648d89a97225a319d6bc458a2bf252781ef7201`
- Licence: its licence file says: "LoopForge is licensed under MIT, except for
  the third-party components listed below"
- Licence file: `LICENSE` at that commit, SHA-256
  `0ef2788f38c5da571d5493eaa944745929d3814d9c56a22389ac418e310ba89f`
- Copyright line, exactly as in that file:
  `Copyright (C) 2026 Tencent. All rights reserved.`
- Wording taken: row C1 of section 4, one sentence in translation

The licence file, whole (3517 bytes), with its list of third-party components:

```
Tencent is pleased to support the open source community by making LoopForge available.

Copyright (C) 2026 Tencent. All rights reserved.

LoopForge is licensed under MIT, except for the third-party components listed below, which remain licensed under their respective original terms. LoopForge does not impose any additional restrictions beyond those specified in the original licenses of these third-party components. Users are required to comply with all applicable terms and conditions of the original licenses.

In case you believe there have been errors in the attribution below, you may submit the concerns to us for review and correction.

Terms of the MIT License:
--------------------------------------------------------------------
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice (including the next paragraph) shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


Dependencies and Licenses:

The below software in this distribution may have been modified by Tencent ("Tencent Modifications"). All Tencent Modifications are Copyright (C) Tencent.


Open Source Software Licensed under the MIT:
--------------------------------------------------------------------
1. superpowers
Copyright (c) 2025 Jesse Vincent
Please note this software has been modified by  Tencent in this distribution.
You may find the original code here: https://github.com/obra/superpowers
Terms of the MIT:
--------------------------------------------------------------------
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

==================================================
End of the Attribution Notice of this project.
```

### Source D: Jeffallan/claude-skills

- Repository: `https://github.com/Jeffallan/claude-skills`
- Commit: `06f89ecb6b66044e720cc2d8c082546ee1c1e038`
- Licence: MIT
- Licence file: `LICENSE` at that commit, SHA-256
  `06dcddbb6908a0c6dd4a9e8ec822eea41d5a460a53089fecccc8a68049e99241`
- Copyright line, exactly as in that file:
  `Copyright (c) 2025`
- The file names no copyright holder.
- Wording taken: rows D1 to D9 of section 4

The licence file, whole (1056 bytes):

```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 4. Attribution evidence

The table of `dev/changes/stage-0-foundation/design.md`, rows A1 to D9,
unchanged. "Kind" says how the workflow uses the source text.

| # | Source file | Source text | Text in workflow revision 4 | Kind |
|---|---|---|---|---|
| A1 | `.agents/tasks/work-planning.md` | "Create the fewest executable implementation tasks that preserve the design's scope, real dependency order, and observable proof." | Section 2: "fewest executable tasks, real dependency order, executable verification"; section 7, step 5: "the fewest executable tasks per slice, with real dependency order" | adapted |
| A2 | `.agents/tasks/code-review.md` | The result names `approved`, `needs_revision`, `blocked` | Sections 11 and 15: the verdict names approved, needs revision, blocked | adapted |
| B1 | `README.md` | "It agrees on the outcome and exclusions before design" | Section 2: "outcome and exclusions before design" | five words verbatim |
| C1 | `docs/bot-sop-controls.md` | "节点执行结束、验证结果和用户验收是三个独立事实。" | Section 2: "Execution finished, verification result and user acceptance are three independent facts"; section 5 uses the idea | translated |
| D1 | `plugin/references/intake/findings.md` | "A finding without evidence is not a finding." | Section 8.1, step 3: "A finding without evidence is not a finding." | verbatim |
| D2 | `plugin/references/intake/findings.md` | "names the command whose output proves the finding" | Section 8.1, step 3: "A finding that no test can express names the command whose output proves it." | adapted |
| D3 | `plugin/references/review/verifier.md` | "A run of the exact scenario, or a cited guard that makes it unreachable" | Section 11: "a run of the exact scenario that passes, or a cited guard that makes the scenario impossible" | adapted |
| D4 | `plugin/references/review/verifier.md` | "unless the cited lines fully decide the claim" | Section 11: "A read alone confirms a behavioural claim only when the cited lines decide it completely." | adapted |
| D5 | `plugin/references/review/verifier.md` | "Structural: missing check, wrong API, no test for a criterion, hardcoded secret" | Section 11: "a missing check, no test for a criterion, a boundary or scope violation" | adapted |
| D6 | `plugin/references/specs/assumptions.md` | "Every sentence that says how the system works now is an assumption, wherever it sits" | Section 7.1: "is an assumption wherever it stands in the proposal or design." | adapted |
| D7 | `plugin/references/specs/assumptions.md` | "the source that settles it, and the spec that rests on it" | Section 7.1: "the source that settles it; the tasks that rely on it." | adapted |
| D8 | `plugin/references/specs/assumptions.md` | "the assumptions a spec makes about the system as it stands" | Section 7.1: "A design rests on beliefs about the system as it is today." | adapted |
| D9 | `plugin/commands/ticket/execute.md` | "Import the symbol under test **inside the test body**, not at the top of the file" | Section 9.2: "a behaviour test obtains the symbol under test inside its own body" | adapted |

## 5. Open governance issue

`dev/WORKFLOW.md`, section 2, describes source D as "**Concept only**, written
independently (MIT)." Rows D1 to D9 show wording that was taken or adapted.
Workflow revision 4 is frozen and is not edited. The issue is unresolved. The
decision is the owner's.

## 6. PCBSim and the components it bundles

Added by task T-112 on 2026-12-20 (Stage 0, step 11). This section carries the
entry of PCBSim and one entry for each component that PCBSim bundles, each with
its own licence. No entry merges two licences, and none says that PCBStudio
inherits one. PCBStudio's own licence is not selected (DR-0001), and this file
names none. This section is a record of sources and notices. It is not legal
advice.

The entries describe the audited PCBSim source snapshot, as
`docs/licences/PCBSIM-AUDIT.md` records it. Each licence is given in the
wording of that record, as read on 2026-12-18. This section does not claim that
the snapshot is imported: when it was written, `reference/pcbsim/` did not
exist. A path inside PCBSim is therefore given relative to the snapshot. A
future destination is named separately, in the form
`reference/pcbsim/<source-relative-path>`; it does not exist until task T-111
imports the snapshot. The paths under `docs/licences/` and
`reference/corresponding-source/` exist in this repository.

The licence inventory, `docs/licences/LICENCE-INVENTORY.md`, has a row for each
entry, gives every supplementary file with its SHA-256 and lists the open
points. The owner's AC9 ruling of 2026-12-18 (`docs/licences/PCBSIM-AUDIT.md`,
section 8) approves keeping and publishing the unchanged snapshot as a
separate, read-only reference, with five limitations that stay unresolved and
are not waived.

### 6.1 PCBSim

- Repository: `https://github.com/emmomin2007-ops/pcb-tester`, branch
  `windows-port`; a fork of
  `https://github.com/rafaelandresmaio2005-ui/pcb-tester`
- Commit: `a297f9282ab2bb21078d57fa4ffb954c3ac32449`, tree
  `9bb700b53f94c33268f50d468aaa13fbb38029b1`
- Licence: AGPL-3.0-or-later
- Licence file, relative to the snapshot: `LICENSE`, the text of the GNU Affero
  General Public License, version 3 (19 November 2007); 34,520 bytes, SHA-256
  `57c8ff33c9c0cfc3ef00e650a1cc910d7ee479a8bc509f6c9209a7c2a11399d6`
- Future destination of that file: `reference/pcbsim/LICENSE`. It does not
  exist until T-111 imports the snapshot.

The notice. PCBSim states its licence in its own files; the import (T-111)
keeps them unchanged. In the snapshot, `pyproject.toml` says
`license = "AGPL-3.0-or-later"` and `license-files = ["LICENSE"]`, and
`README.md`, lines 439 to 441, says, exactly as written there:

```text
O pcbsim é software livre sob a **GNU Affero General Public License v3.0 ou
posterior** ([LICENSE](LICENSE)), porque inclui código do OrcaSlicer (AGPL-3.0). As
exceções estão em [Código de terceiros](#código-de-terceiros).
```

In English, translated for this file: pcbsim is free software under the GNU
Affero General Public License v3.0 or later, because it includes code of
OrcaSlicer (AGPL-3.0); the exceptions are in its section on third-party code.

The licence text is the file `LICENSE` named above; its sections 15 and 16 are
the disclaimer of warranty and the limitation of liability. No line of the
snapshot names a copyright holder for PCBSim's own files
(`docs/licences/LICENCE-INVENTORY.md`, section 6, point 9). This entry
therefore carries no copyright line of PCBSim: none is invented, and the
identities of PCBSim's history are not reproduced (T-100, AC5).

### 6.2 occt-import-js 0.0.23, the WebAssembly binary

**Open CASCADE notice: the WebAssembly binary `occt-import-js.wasm` of
occt-import-js 0.0.23 makes use of or is based on facilities provided by the
Open CASCADE Technology software, version 7.6.1.**

- The binary in this repository: `package/dist/occt-import-js.wasm` inside the
  archive `reference/corresponding-source/occt-import-js-0.0.23.tgz`; 7,604,031
  bytes, SHA-256
  `33391fc9d94ea5c869a6718488bf0a9a464222bac9bdc764dfe1690cef281952`.
- The binary in the snapshot of PCBSim, the same bytes:
  `src/pcbsim/ui/vendor/occt-import-js.wasm`, with `occt-import-js.js` and
  `OCCT-IMPORT-JS-LICENSE.txt` in the same folder. Its future destination is
  `reference/pcbsim/src/pcbsim/ui/vendor/occt-import-js.wasm`, which does not
  exist until T-111 imports the snapshot. The notice above applies to every
  copy of the binary.
- Source: The npm package 0.0.23, published from
  `https://github.com/kovacsv/occt-import-js` at
  `c2148e54b456b571238d35cac037d304053d64b2`. These files and
  `OCCT-LICENSE.txt` are byte-identical to the package's files in `dist/`.
- Licence: LGPL-2.1: the package metadata and the package's `LICENSE.md`.
- Corresponding source, in this repository:
  `reference/corresponding-source/occt-import-js-0.0.23.tgz`, the package of
  occt-import-js 0.0.23 with its C++ source and build scripts, and
  `reference/corresponding-source/OCCT-V7_6_1.tar.gz`, the source of Open
  CASCADE Technology 7.6.1 (entry 6.3). Their origins, sizes, SHA-256 values
  and verification are recorded in
  `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md`, which carries this notice
  too.
- Supplementary licence documents under `docs/licences/third-party/`: none of
  its own. Its licence text is `package/LICENSE.md` inside the package archive.
- The notice above is an attribution. It does not decide whether the conditions
  of LGPL-2.1 and of the Open CASCADE Exception are met: that is limitation 1
  of the owner's AC9 ruling, and it stays unresolved.

### 6.3 Open CASCADE Technology 7.6.1, inside that binary

- In the snapshot: inside the binary of entry 6.2; its licence text is
  `src/pcbsim/ui/vendor/OCCT-LICENSE.txt`.
- Source: `https://git.dev.opencascade.org/repos/occt.git` at
  `d2abb6d844231cb8f29be6894440874a4700e4a5`, the submodule commit of
  occt-import-js 0.0.23; the tag `V7_6_1` on the GitHub mirror points to it.
- Licence: LGPL-2.1 with the Open CASCADE Exception 1.0: `LICENSE_LGPL_21.txt`
  and `OCCT_LGPL_EXCEPTION.txt` at that commit.
- Supplementary licence document:
  `docs/licences/third-party/open-cascade-7.6.1/OCCT_LGPL_EXCEPTION.txt`. The
  LGPL-2.1 text is
  `OCCT-d2abb6d844231cb8f29be6894440874a4700e4a5/LICENSE_LGPL_21.txt` inside
  the source archive.
- Corresponding source, in this repository:
  `reference/corresponding-source/OCCT-V7_6_1.tar.gz`.
- The exception asks for "prominent notice in supporting documentation to this
  code that it makes use of or is based on facilities provided by the Open
  CASCADE Technology software". The notice of entry 6.2 is given for that
  purpose. Whether it meets the condition is part of limitation 1 of the
  owner's AC9 ruling.

### 6.4 Chevrotain 9.0.1

- In the snapshot: `src/pcbsim/ui/vendor/chevrotain.module.min.js`; its first
  line names `chevrotain - v9.0.1`.
- Source: Byte-identical to `examples/jsm/libs/chevrotain.module.min.js` of
  three.js r170; Chevrotain's tag `v9.0.1` is commit
  `81f0fed9812bb817aff61cbab7a67ef0216c98ff`.
- Licence: Apache-2.0: `LICENSE.txt` and `NOTICE.txt` at that commit.
- Supplementary licence documents:
  `docs/licences/third-party/chevrotain-9.0.1/LICENSE.txt` and
  `docs/licences/third-party/chevrotain-9.0.1/NOTICE.txt`.
- The NOTICE, whole:
  `Copyright (c) 2015-2019 SAP SE or an SAP affiliate company.`
- The NOTICE is kept as a precaution, not as a confirmed obligation: whether
  Apache-2.0 section 4(d) applies to the Chevrotain copy is limitation 2 of the
  owner's AC9 ruling.

### 6.5 QEMU patch: its 13 files under GPL-2.0-or-later

- In the snapshot: `src/pcbsim/qemu_patches/entradas-gpio.patch`, for the 6 new
  files and 7 of the 9 changed files.
- Source: `https://github.com/espressif/qemu`, signed tag
  `esp-develop-9.2.2-20261109`, commit
  `7411393a2f61e6f0b05af00276d30780769e0839`. For each of the 9 existing files
  that the patch changes, the Git blob ID before the change equals the file at
  this commit.
- Licence: 13 files GPL-2.0-or-later: the 6 new files by their SPDX lines, the
  7 other changed files by their headers or, without one, by QEMU's `LICENSE`.
- Supplementary licence document:
  `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/COPYING`.

### 6.6 QEMU patch: its 2 files that are MIT upstream

- In the snapshot: the patch file of entry 6.5, for its changes to
  `accel/tcg/tcg-accel-ops-icount.c` and `accel/tcg/tcg-accel-ops-rr.c`.
- Source: as in entry 6.5.
- Licence: 2 files MIT by their headers: `accel/tcg/tcg-accel-ops-icount.c` and
  `accel/tcg/tcg-accel-ops-rr.c`. This is the licence of the two files
  upstream.
- Supplementary licence document:
  `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/accel-tcg-MIT-NOTICE.txt`.
  It carries the copyright lines and the permission notice of both files.
- Unresolved: the licence applicable to the PCBSim author's modifications to
  these two files (limitation 3 of the owner's AC9 ruling).

### 6.7 Graphify 0.9.124

- In the snapshot: `.claude/skills/graphify/SKILL.md` and the 8 files in
  `.claude/skills/graphify/references/`.
- Source: Byte-identical to `graphify/skill.md` and
  `graphify/skills/claude/references/` of `Graphify-Labs/graphify` at
  `d249de367088771edfe9acbc9613583899cafc89`, the tag `v0.9.124` of the
  `graphifyy` 0.9.124 release.
- Licence: Apache-2.0 with `NOTICE` since 2026-07-22, when the project
  relicensed from MIT (commit `ba7f9ea9d8c2c7c7807957010bec34543c20e20a`); by
  its `NOTICE`, earlier contributions remain available under MIT,
  `LICENSE-MIT`.
- Supplementary licence documents:
  `docs/licences/third-party/graphify-0.9.124/LICENSE`,
  `docs/licences/third-party/graphify-0.9.124/NOTICE` and
  `docs/licences/third-party/graphify-0.9.124/LICENSE-MIT`.

### 6.8 Three local files next to Graphify

- In the snapshot: `.claude/skills/graphify/.graphify_version`,
  `.claude/settings.json` and `.graphifyignore`.
- As the audit record classifies them: `.graphify_version`: the installer's
  version stamp. `.claude/settings.json`: modified Graphify installer output;
  the origin of its three wrappers is unestablished. `.graphifyignore`:
  PCBSim's own file.
- Licence: for `.claude/settings.json` the licence treatment is open
  (limitation 4 of the owner's AC9 ruling). The audit record states no licence
  of their own for the other two.
- Supplementary licence documents: none. No notice is carried for these three
  files.

### 6.9 jQuery 3.6.0

- In the snapshot: `src/pcbsim/ui/orca/jquery-3.6.0.min.js`; its first line
  carries its copyright notice and points to its licence.
- Source: Byte-identical to the npm package 3.6.0 and to
  `https://code.jquery.com/jquery-3.6.0.min.js`; the tag `3.6.0` is commit
  `0cc1ad64ab0f482c13d6edd2a5226f309dd00006`.
- Licence: MIT: `LICENSE.txt` at that commit.
- Supplementary licence document:
  `docs/licences/third-party/jquery-3.6.0/LICENSE.txt`.

### 6.10 three.js 0.170.0

- In the snapshot: `src/pcbsim/ui/vendor/three.module.min.js`,
  `OrbitControls.js`, `VRMLLoader.js`.
- Origin, as PCBSim states it: `src/pcbsim/ui/vendor/LEIA-ME.md`: unchanged,
  except the import path in `VRMLLoader.js`.
- Licence: MIT: `src/pcbsim/ui/vendor/THREE-LICENSE`, 1,081 bytes, SHA-256
  `4c40a1ef62450b857c3b2aaf294936304cd552d965fbcd9d32d4c5bcf4ba4454`.
- Supplementary licence documents under `docs/licences/third-party/`: none. The
  licence text is in the snapshot, at the path above.
- Not compared with the upstream source: limitation 5 of the owner's AC9
  ruling. The origin is recorded as PCBSim's own files state it.

### 6.11 OrcaSlicer-derived interface files

- In the snapshot: `src/pcbsim/ui/orca/`: `global.css`, `home.css`, `home.js`,
  `i18n.js`, three icons and two images. Derived outside it:
  `src/pcbsim/ui/inicio.html`, `barra.css` and `app.html`.
- Origin, as PCBSim states it: `src/pcbsim/ui/orca/ORIGEM.md`:
  `https://github.com/SoftFever/OrcaSlicer`, commit
  `77e5424215e16acd2ddee605e65001cd0a8078bf`; it lists which files were
  changed.
- Licence: AGPL-3.0: `src/pcbsim/ui/orca/LICENSE`, byte-identical to PCBSim's
  `LICENSE`.
- Supplementary licence documents under `docs/licences/third-party/`: none. The
  licence text is in the snapshot, at the path above.
- Not compared with the upstream source: limitation 5 of the owner's AC9
  ruling. The origin is recorded as PCBSim's own files state it.

### 6.12 ESP32 4 Channel Relays, an example board by Leo Manangka

- In the snapshot: `examples/reles-4-canais/`: the KiCad schematic and board,
  renamed, and three 3D models in `lib/3dmodel/`.
- Origin, as PCBSim states it: `examples/reles-4-canais/ORIGEM.md`:
  `https://github.com/leomanangka/esp32-4-channel-relays`, commit `3c7d3b1`.
  The firmware in `firmware/` was written for PCBSim.
- Licence: CERN-OHL-P-2.0: `examples/reles-4-canais/LICENSE`, 8,853 bytes,
  SHA-256 `7519475f9fa2a54246281e451545bee2da5d1d603495825514416376e5b7de40`.
- Supplementary licence documents under `docs/licences/third-party/`: none. The
  licence text is in the snapshot, at the path above.
- Not compared with the upstream source: limitation 5 of the owner's AC9
  ruling. The origin is recorded as PCBSim's own files state it.

### 6.13 Named by PCBSim, but not in its tree

`empacotar/windows/TERCEIROS.txt` of the snapshot lists the programs that
PCBSim's Windows build bundles: the QEMU binaries, ngspice, arduino-cli,
Python, PlatformIO and Python libraries. They are not part of the tree and are
not imported, so this file carries no entry for them.
