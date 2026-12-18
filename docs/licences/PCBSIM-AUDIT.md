# PCBSim audit record

Record of task T-100, Stage 0 step 10, written on 2026-12-18. It records
what was read about PCBSim, the source of `reference/pcbsim/`, before any
import. It is a record, not legal advice. It states no licence for
PCBStudio (DR-0001) and merges no licence with another. The author and
committer identities and the email addresses found in PCBSim's source
history are not reproduced in this record (T-100, AC5).

Status when written: the findings are complete. The owner's
private-address confirmation (AC5), his final licence ruling (AC9) and his
review and go or no-go for the import (AC12) are pending. They are
recorded in T-100 and in this file when he gives them. This record grants
no import authorization.

## 1. The source (AC1)

| Item | Value |
|---|---|
| Repository | `https://github.com/emmomin2007-ops/pcb-tester`, public, a fork of `https://github.com/rafaelandresmaio2005-ui/pcb-tester` |
| Branch | `windows-port` |
| Commit | `a297f9282ab2bb21078d57fa4ffb954c3ac32449`; it begins with `a297f92`, as approved |
| Tree | `9bb700b53f94c33268f50d468aaa13fbb38029b1` |
| History | 196 commits reachable from the commit: 1 root, `74d98677e25c052495fa73cb18f217733da0306c`, and 64 merges |
| Commit date | 2026-12-10T17:16:12+05:30 |

How it was read, on 2026-12-18, anonymously and without any credential:

- the repository's metadata, that it is public and a fork of the
  repository named above, through GitHub's public API;
- the position of the branch through `git ls-remote`: `windows-port`
  pointed to the commit above;
- the commit, its tree, its date, the history and the contents of every
  file from the Git objects of a bare clone of that one branch, made
  without tags, hooks, checkout or large-file filters.

The clone is kept on the owner's PC through step 11 and deleted only on
his word. The approved values matched, so no stop condition applied.

## 2. PCBSim's licence (AC2)

| Path at the commit | What it says |
|---|---|
| `LICENSE` | The text of the GNU Affero General Public License, version 3 (19 November 2007); 34,520 bytes, SHA-256 `57c8ff33c9c0cfc3ef00e650a1cc910d7ee479a8bc509f6c9209a7c2a11399d6` |
| `pyproject.toml` | `license = "AGPL-3.0-or-later"` and `license-files = ["LICENSE"]` |

Licence as read on 2026-12-18: AGPL-3.0-or-later.

## 3. PCBSim's own licence file and notices (AC4)

The licence file is `LICENSE` at the root. Notices in the tree:

- `README.md`: a licence badge that links to `LICENSE`.
- `src/pcbsim/ui/vendor/LEIA-ME.md`: names three.js 0.170.0, Chevrotain
  9.0.1 and occt-import-js 0.0.23, each with its licence.
- `src/pcbsim/ui/vendor/THREE-LICENSE`, `OCCT-IMPORT-JS-LICENSE.txt` and
  `OCCT-LICENSE.txt`: licence texts of bundled components.
- `src/pcbsim/ui/orca/LICENSE` and `ORIGEM.md`: the AGPL-3.0 text and the
  origin of the OrcaSlicer-derived files.
- `examples/reles-4-canais/LICENSE` and `ORIGEM.md`: the CERN-OHL-P-2.0
  text and the origin of the example board.
- `empacotar/windows/TERCEIROS.txt`: the programs that the Windows build
  bundles, with their licences.

The import keeps all of them unchanged inside `reference/pcbsim/`.

## 4. What PCBSim bundles (AC3)

### 4.1 Compared with their upstream sources on 2026-12-18

| Component | Paths in PCBSim | Upstream and version | Licence as read, and where | Supplementary files |
|---|---|---|---|---|
| occt-import-js 0.0.23 | `src/pcbsim/ui/vendor/occt-import-js.wasm`, `occt-import-js.js`, `OCCT-IMPORT-JS-LICENSE.txt` | The npm package 0.0.23, published from `https://github.com/kovacsv/occt-import-js` at `c2148e54b456b571238d35cac037d304053d64b2`. These files and `OCCT-LICENSE.txt` are byte-identical to the package's files in `dist/` | LGPL-2.1: the package metadata and the package's `LICENSE.md` | `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` and the two archives it records |
| Open CASCADE Technology 7.6.1, inside that binary | `src/pcbsim/ui/vendor/OCCT-LICENSE.txt` | `https://git.dev.opencascade.org/repos/occt.git` at `d2abb6d844231cb8f29be6894440874a4700e4a5`, the submodule commit of occt-import-js 0.0.23; the tag `V7_6_1` on the GitHub mirror points to it | LGPL-2.1 with the Open CASCADE Exception 1.0: `LICENSE_LGPL_21.txt` and `OCCT_LGPL_EXCEPTION.txt` at that commit | `docs/licences/third-party/open-cascade-7.6.1/OCCT_LGPL_EXCEPTION.txt`; the source archive |
| Chevrotain 9.0.1 | `src/pcbsim/ui/vendor/chevrotain.module.min.js`; its first line names `chevrotain - v9.0.1` | Byte-identical to `examples/jsm/libs/chevrotain.module.min.js` of three.js r170; Chevrotain's tag `v9.0.1` is commit `81f0fed9812bb817aff61cbab7a67ef0216c98ff` | Apache-2.0: `LICENSE.txt` and `NOTICE.txt` at that commit | `docs/licences/third-party/chevrotain-9.0.1/LICENSE.txt` and `NOTICE.txt` |
| QEMU patch | `src/pcbsim/qemu_patches/entradas-gpio.patch` | `https://github.com/espressif/qemu`, signed tag `esp-develop-9.2.2-20261109`, commit `7411393a2f61e6f0b05af00276d30780769e0839`. For each of the 9 existing files that the patch changes, the Git blob ID before the change equals the file at this commit | 13 files GPL-2.0-or-later: the 6 new files by their SPDX lines, the 7 other changed files by their headers or, without one, by QEMU's `LICENSE`. 2 files MIT by their headers: `accel/tcg/tcg-accel-ops-icount.c` and `accel/tcg/tcg-accel-ops-rr.c` | `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/COPYING` and `accel-tcg-MIT-NOTICE.txt` |
| Graphify 0.9.124 | `.claude/skills/graphify/SKILL.md` and the 8 files in `.claude/skills/graphify/references/` | Byte-identical to `graphify/skill.md` and `graphify/skills/claude/references/` of `Graphify-Labs/graphify` at `d249de367088771edfe9acbc9613583899cafc89`, the tag `v0.9.124` of the `graphifyy` 0.9.124 release | Apache-2.0 with `NOTICE` since 2026-07-22, when the project relicensed from MIT (commit `ba7f9ea9d8c2c7c7807957010bec34543c20e20a`); by its `NOTICE`, earlier contributions remain available under MIT, `LICENSE-MIT` | `docs/licences/third-party/graphify-0.9.124/LICENSE`, `NOTICE` and `LICENSE-MIT` |
| Three local files next to Graphify | `.claude/skills/graphify/.graphify_version`, `.claude/settings.json`, `.graphifyignore` | `.graphify_version`: the installer's version stamp. `.claude/settings.json`: modified Graphify installer output; the origin of its three wrappers is unestablished. `.graphifyignore`: PCBSim's own file | For `.claude/settings.json` the licence treatment is open | none |
| jQuery 3.6.0 | `src/pcbsim/ui/orca/jquery-3.6.0.min.js`; its first line carries its copyright notice and points to its licence | Byte-identical to the npm package 3.6.0 and to `https://code.jquery.com/jquery-3.6.0.min.js`; the tag `3.6.0` is commit `0cc1ad64ab0f482c13d6edd2a5226f309dd00006` | MIT: `LICENSE.txt` at that commit | `docs/licences/third-party/jquery-3.6.0/LICENSE.txt` |

### 4.2 Licence text in the tree, origin as PCBSim's own records state it

For these three the licence was read in PCBSim's tree. Their origin is
reported as PCBSim's own files state it. No comparison with their
upstream sources was performed (owner's decision of 2026-12-18).

| Component | Paths in PCBSim | Origin, as PCBSim states it | Licence as read in the tree |
|---|---|---|---|
| three.js 0.170.0 | `src/pcbsim/ui/vendor/three.module.min.js`, `OrbitControls.js`, `VRMLLoader.js` | `src/pcbsim/ui/vendor/LEIA-ME.md`: unchanged, except the import path in `VRMLLoader.js` | MIT: `src/pcbsim/ui/vendor/THREE-LICENSE`, 1,081 bytes, SHA-256 `4c40a1ef62450b857c3b2aaf294936304cd552d965fbcd9d32d4c5bcf4ba4454` |
| OrcaSlicer-derived interface files | `src/pcbsim/ui/orca/`: `global.css`, `home.css`, `home.js`, `i18n.js`, three icons and two images. Derived outside it: `src/pcbsim/ui/inicio.html`, `barra.css` and `app.html` | `src/pcbsim/ui/orca/ORIGEM.md`: `https://github.com/SoftFever/OrcaSlicer`, commit `77e5424215e16acd2ddee605e65001cd0a8078bf`; it lists which files were changed | AGPL-3.0: `src/pcbsim/ui/orca/LICENSE`, byte-identical to PCBSim's `LICENSE` |
| ESP32 4 Channel Relays, an example board by Leo Manangka | `examples/reles-4-canais/`: the KiCad schematic and board, renamed, and three 3D models in `lib/3dmodel/` | `examples/reles-4-canais/ORIGEM.md`: `https://github.com/leomanangka/esp32-4-channel-relays`, commit `3c7d3b1`. The firmware in `firmware/` was written for PCBSim | CERN-OHL-P-2.0: `examples/reles-4-canais/LICENSE`, 8,853 bytes, SHA-256 `7519475f9fa2a54246281e451545bee2da5d1d603495825514416376e5b7de40` |

### 4.3 Named, but not in the tree

`empacotar/windows/TERCEIROS.txt` lists the programs that PCBSim's
Windows build bundles: the QEMU binaries, ngspice, arduino-cli, Python,
PlatformIO and Python libraries. They are not part of the tree and are
not imported.

### 4.4 One observation

`src/pcbsim/ponte/ponte_spice.c`, a file of PCBSim, restates structure
declarations of libngspice's interface (`sharedspice.h`), as its comment
says. libngspice itself is not in the tree.

## 5. Completeness (AC6)

| Check | Result |
|---|---|
| Submodule links | None: no entry of mode 160000 in the 742 trees of the history, and no `.gitmodules` at the commit |
| Symbolic links | None: no entry of mode 120000 in the history |
| Large-file pointers | None: no `.gitattributes` at the commit, and no blob of the history is a Git LFS pointer |
| Files at the commit | 264 files, 13,628,620 bytes; 3 of them executable: `empacotar/mac/construir.sh`, `scripts/instalar-mac.sh` and `scripts/teste-renode/teste_renode.py` |
| Largest files, in bytes | `src/pcbsim/ui/vendor/occt-import-js.wasm` 7,604,031; `docs/imagens/vista-3d.png` 734,220; `src/pcbsim/ui/vendor/three.module.min.js` 691,648; `examples/reles-4-canais/reles-4-canais.kicad_pcb` 527,339; `docs/imagens/simular-multimetro.png` 378,609 |
| History | 196 commits, 742 trees and 959 blobs; the blobs hold 28,176,024 bytes; the largest has 7,604,031 bytes |
| What GitHub would refuse | Nothing: no file reaches GitHub's warning at 50 MiB or its limit at 100 MiB |
| Windows paths | No reserved name, no character that Windows forbids and no two paths that differ only in case. The longest path, `examples/reles-4-canais/lib/3dmodel/HRO-TYPE-C-31-M-12.step`, has 59 characters in PCBSim's tree and 76 with the prefix `reference/pcbsim/`. As an absolute Windows path in the owner's temporary working copy it has 134 characters: 75 up to and including `reference\pcbsim\`, then the 59. The absolute length depends on where the repository is checked out; 134 is well below the classic Windows limit of 260 (MAX_PATH) |

## 6. The SHA-256 list (AC7)

`docs/licences/PCBSIM-SHA256.txt` lists the SHA-256 of every file at the
commit: 264 lines, one per file, each `<SHA-256>  <path>`, sorted by the
bytes of the path, with LF line endings. Each value is computed from the
bytes of the file's Git object (`git cat-file blob`). The list was
computed twice on 2026-12-18 with equal results. It has 25,686 bytes and
the SHA-256 `6b62669588c4e137739481cd09dc460eb74453c740e7d16c96ffd9979dbb78bd`.

## 7. The integrity method (AC8)

The import (T-111) joins the source history to the S-03 branch with one
integration commit, made by Git's subtree-merge sequence (DR-0004; T-111,
AC1):

```
git merge -s ours --no-commit --allow-unrelated-histories a297f9282ab2bb21078d57fa4ffb954c3ac32449
git read-tree --prefix=reference/pcbsim/ -u a297f9282ab2bb21078d57fa4ffb954c3ac32449
git commit
```

The integration commit has two parents: the head of the S-03 branch and
the source commit. The source commit and the 196 commits behind it thus
become its ancestors, which check (b) requires; a copy of the files
alone would not make them ancestors. Before the merge, the source commit
must be present in the repository's object database; obtaining it is
part of T-111.

The checks (a) to (e) of DR-0004 below run against that integration
commit after the import, and (e) also against every later commit. They
cannot run against the branch before the import. On the source side,
the values they rely on were verified on the bare clone on 2026-12-18:
the tree `9bb700b53f94c33268f50d468aaa13fbb38029b1`, the 196 commits
and the SHA-256 list. None of the checks has been run on the repository,
and nothing of T-111 has been prepared or run.

```
# (a) the tree of reference/pcbsim/ in the integration commit equals the source tree
git rev-parse <integration commit>:reference/pcbsim
#     expected: 9bb700b53f94c33268f50d468aaa13fbb38029b1
# (b) the source commit is an ancestor of the integration commit
git merge-base --is-ancestor a297f9282ab2bb21078d57fa4ffb954c3ac32449 <integration commit>
#     expected: exit status 0
# (c) 196 commits are reachable from the source commit
git rev-list --count a297f9282ab2bb21078d57fa4ffb954c3ac32449
#     expected: 196
# (d) the SHA-256 list computed from the integration commit equals PCBSIM-SHA256.txt
git ls-tree -r <integration commit> -- reference/pcbsim/
git cat-file blob <blob id>
#     the SHA-256 of each blob's bytes and the path without the prefix reference/pcbsim/,
#     one line "<SHA-256>  <path>" per file, sorted by path, compared line for line
# (e) the Windows checks repeat (a) and (b) on every pull request and on main:
#     the reference-integrity step that T-111 adds to both workflow files
```

## 8. The licence check by hand (AC9)

Workflow section 9: "nothing from outside the repository is merged before
its licence has been read at the source, found suitable and recorded in
the origin record". The licences were read at the source (sections 2 and
4). Below is T-100's reading of whether each licence permits keeping and
publishing an unchanged copy with its notices. It is not legal advice and
not the owner's ruling.

| Licence | Applies to | Reading by T-100 |
|---|---|---|
| AGPL-3.0-or-later; AGPL-3.0 | PCBSim; the OrcaSlicer-derived files | Permits it. Section 4: "You may convey verbatim copies of the Program's source code as you receive it", with the notices kept and a copy of the licence given. The copy keeps `LICENSE` and every notice |
| LGPL-2.1, with the Open CASCADE Exception 1.0 | occt-import-js; Open CASCADE inside the binary | For source, section 1: "You may copy and distribute verbatim copies of the Library's complete source code as you receive it". The binary is object code; its corresponding source is kept in this repository (`docs/licences/PCBSIM-CORRESPONDING-SOURCE.md`). Open: whether this arrangement meets the object-code conditions of LGPL-2.1, its sections 4 and 6, and the notice condition of the exception |
| Apache-2.0 | Chevrotain; Graphify | Permits it. Section 4: "You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium", with a copy of the licence and, where section 4(d) applies, the NOTICE text. Both are kept in `docs/licences/third-party/`. Open: whether section 4(d) applies to the Chevrotain copy; its NOTICE is kept as a precaution |
| GPL-2.0-or-later | 13 files of the QEMU patch | Permits it. Section 1: "You may copy and distribute verbatim copies of the Program's source code as you receive it", with the notices kept and a copy of the licence: `COPYING` |
| MIT | 2 files of the QEMU patch; Graphify's earlier contributions; jQuery; three.js | Permits it: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software." The notices are kept. Open: under which licence the PCBSim author's changes to the two QEMU files stand |
| CERN-OHL-P-2.0 | The example board | Permits it. Section 3.1: "You may copy and Convey verbatim copies of Covered Source, in any medium, provided You retain all Notices." |

Other open points: the licence treatment of `.claude/settings.json`; the
three components of section 4.2 were not compared with their upstream
sources.

The owner's final ruling: pending. It is recorded here word for word,
with its date, when he gives it.

## 9. The private-address check (AC5)

Every distinct author and committer identity of the 196 commits, and the
email addresses found in commit messages and files, were shown to the
owner in the chat on 2026-12-18. None of these identities or email
addresses is reproduced here. The owner's confirmation that his private
address is not among them: pending. It is recorded with its date in
T-100 and here.

## 10. The supplementary licence documents and the corresponding source (AC13)

| Path | Bytes | SHA-256 | Kind | Source | Commit |
|---|---|---|---|---|---|
| `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` | 6,067 | `544dacee4acf27b86882d0d987392143425722bc24d0d1f457835e7e674871c2` | authored | - | `6a88c3135b70ddc467dc213cbaebbb8b8cd49787` |
| `docs/licences/third-party/chevrotain-9.0.1/LICENSE.txt` | 11,358 | `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30` | verbatim | Chevrotain `81f0fed9812bb817aff61cbab7a67ef0216c98ff` | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |
| `docs/licences/third-party/chevrotain-9.0.1/NOTICE.txt` | 60 | `97e05b20b001658cebc74920c269ee3a2da6eb80bc789b7c2399f77b04b72933` | verbatim | Chevrotain `81f0fed9812bb817aff61cbab7a67ef0216c98ff` | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |
| `docs/licences/third-party/graphify-0.9.124/LICENSE` | 11,358 | `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30` | verbatim | Graphify `d249de367088771edfe9acbc9613583899cafc89` | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |
| `docs/licences/third-party/graphify-0.9.124/LICENSE-MIT` | 1,068 | `36ecff6bbb97aca1be64e95f42538cf796adde5864edac583e620643c096931a` | verbatim | Graphify `d249de367088771edfe9acbc9613583899cafc89` | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |
| `docs/licences/third-party/graphify-0.9.124/NOTICE` | 335 | `3448ea175bba09f6fed8a743000139fb4c7112de83f164355b5540b158576621` | verbatim | Graphify `d249de367088771edfe9acbc9613583899cafc89` | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |
| `docs/licences/third-party/jquery-3.6.0/LICENSE.txt` | 1,097 | `d4db9ebe6f29f5168eac45ad713f055623ac5d0dcd5ba92da23d650ae012020d` | verbatim | jQuery `0cc1ad64ab0f482c13d6edd2a5226f309dd00006` | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |
| `docs/licences/third-party/open-cascade-7.6.1/OCCT_LGPL_EXCEPTION.txt` | 663 | `04580a884ea6cea294402649ff7b5cbb167d47462d1340a4ed33e550db10a81b` | verbatim | Open CASCADE `d2abb6d844231cb8f29be6894440874a4700e4a5` | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |
| `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/COPYING` | 17,992 | `6f04ae8364d0079a192b14635f4b1da294ce18724c034c39a6a41d1b09df6100` | verbatim | QEMU `7411393a2f61e6f0b05af00276d30780769e0839` | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |
| `docs/licences/third-party/qemu-esp-develop-9.2.2-20261109/accel-tcg-MIT-NOTICE.txt` | 4,246 | `67eedd095f213694908b800e72d0a26a225a1f03cadba3f854a3d6f12d31b85a` | authored | - | `6a88c3135b70ddc467dc213cbaebbb8b8cd49787` |
| `reference/corresponding-source/OCCT-V7_6_1.tar.gz` | 48,218,968 | `2715d89a1bc44dfd34dab88f729c445ea93f6b57d6539b0c89614a80ae144a6c` | verbatim archive | GitHub's export of Open CASCADE `d2abb6d844231cb8f29be6894440874a4700e4a5` | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |
| `reference/corresponding-source/occt-import-js-0.0.23.tgz` | 4,382,337 | `eaab9ca7bf02799360d8fc70468dc8bf78eb2073c3fafb1ff982006e558fc1f3` | verbatim archive | npm, occt-import-js 0.0.23 | `7b4b06dad17a2167cff18763c5c162b1b98171cd` |

Each verbatim file holds the exact bytes of its pinned public source,
retrieved anonymously on 2026-12-18 and checked by SHA-256. The two
Apache-2.0 files are also byte-identical to
`https://www.apache.org/licenses/LICENSE-2.0.txt`. The occt-import-js
archive matches npm's integrity value. The Open CASCADE archive matches
the tree of its commit, apart from the CRLF line endings that the
project's own `.gitattributes` sets for 136 files; the details are in
`docs/licences/PCBSIM-CORRESPONDING-SOURCE.md`. The two authored files
are the bytes that the owner approved. In each commit the Git objects
equal the values above. Nothing is inside `reference/pcbsim/`, and each
component has its own folder and its own licence.

### The order of the commits

The design's origin rows say that the SHA-256 of each archive is recorded
in `docs/licences/PCBSIM-CORRESPONDING-SOURCE.md` "in or before the commit
that brings the file in". The archives entered in commit
`7b4b06dad17a2167cff18763c5c162b1b98171cd`; that record followed in the next
commit, `6a88c3135b70ddc467dc213cbaebbb8b8cd49787`. So that order was not kept.
The values had been shown to the owner and approved by him before the
first of these commits, and they equal its Git objects. On 2026-12-18
the owner accepted this deviation and decided to record it here and in
the corresponding-source record, without changing the design or the
history.

## 11. Reads

All on 2026-12-18, anonymous, with no App, token or stored credential:
GitHub's public API for the fork's metadata and for tags and commits of
the upstream sources named above; `git ls-remote` and the bare clone of
the fork; GitHub's documentation on file sizes; and the public files of
the upstream sources at their pinned commits or versions, from GitHub
(raw.githubusercontent.com and codeload.github.com), the npm registry,
PyPI and files.pythonhosted.org, code.jquery.com, www.apache.org and
www.gnu.org. Nothing of PCBSim was run, built or tested.

## 12. Shown to the owner (AC12)

Pending. The owner reviews this committed record and DR-0004 and gives
his go or no-go for the import; it is recorded in T-100.
