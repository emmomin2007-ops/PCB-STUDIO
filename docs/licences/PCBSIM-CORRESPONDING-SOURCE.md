# PCBSim: corresponding source of the bundled WebAssembly binary

## Open CASCADE notice

**The WebAssembly binary `occt-import-js.wasm` described in this
document makes use of or is based on facilities provided by the Open
CASCADE Technology software, version 7.6.1.**

- In this repository the binary is `package/dist/occt-import-js.wasm`
  inside the archive
  `reference/corresponding-source/occt-import-js-0.0.23.tgz`: 7,604,031
  bytes, SHA-256
  `33391fc9d94ea5c869a6718488bf0a9a464222bac9bdc764dfe1690cef281952`.
- PCBSim, commit `a297f9282ab2bb21078d57fa4ffb954c3ac32449`, bundles the
  same binary, byte for byte, as
  `src/pcbsim/ui/vendor/occt-import-js.wasm`. After the import (T-111)
  that copy sits at
  `reference/pcbsim/src/pcbsim/ui/vendor/occt-import-js.wasm`. This
  notice applies to both copies.
- Open CASCADE Technology 7.6.1 is licensed under the GNU Lesser General
  Public License, version 2.1 (LGPL-2.1), with the Open CASCADE
  Exception, version 1.0. The exception text is
  `docs/licences/third-party/open-cascade-7.6.1/OCCT_LGPL_EXCEPTION.txt`.
  The LGPL-2.1 text is
  `OCCT-d2abb6d844231cb8f29be6894440874a4700e4a5/LICENSE_LGPL_21.txt`
  inside the Open CASCADE archive and `package/dist/license.occt.txt`
  inside the occt-import-js archive.
- The corresponding source is in this repository:
  `reference/corresponding-source/OCCT-V7_6_1.tar.gz`, the source of
  Open CASCADE Technology 7.6.1, and
  `reference/corresponding-source/occt-import-js-0.0.23.tgz`, the
  package of occt-import-js 0.0.23 with its C++ source and build
  scripts. The sections below describe both archives.
- occt-import-js 0.0.23 has its own licence, given below; the two
  licences stay separate.
- This notice is an attribution. It does not decide whether the
  conditions of LGPL-2.1 and of the Open CASCADE Exception are met.

---

Record of task T-100 (Stage 0, step 10), written on 2026-12-18. It is a
record, not legal advice. It states no licence for PCBStudio (DR-0001),
merges no licence with another and is not the owner's licence ruling:
AC9 of T-100 is open.

## The binary in PCBSim

PCBSim, commit `a297f9282ab2bb21078d57fa4ffb954c3ac32449`, bundles
occt-import-js 0.0.23, a reader of STEP, IGES and BREP files that is
built on Open CASCADE Technology and compiled to WebAssembly. PCBSim's
own note `src/pcbsim/ui/vendor/LEIA-ME.md` names it with its version and
licence.

| File in PCBSim | Bytes | SHA-256 | Same bytes in the npm package below |
|---|---|---|---|
| `src/pcbsim/ui/vendor/occt-import-js.wasm` | 7,604,031 | `33391fc9d94ea5c869a6718488bf0a9a464222bac9bdc764dfe1690cef281952` | `dist/occt-import-js.wasm` |
| `src/pcbsim/ui/vendor/occt-import-js.js` | 96,871 | `3fb44ce11d00611f9b3f3c5775d520ebab48930c1f08279b7b1316f05f0d3379` | `dist/occt-import-js.js` |
| `src/pcbsim/ui/vendor/OCCT-IMPORT-JS-LICENSE.txt` | 27,030 | `7ffe1954587c77dfba1cf8eb9b2ea743671fa6e63f9e7a2f258119d42e14eefe` | `dist/license.occt-import-js.txt` and `LICENSE.md` |
| `src/pcbsim/ui/vendor/OCCT-LICENSE.txt` | 26,936 | `090f8eb6ba63e72887c1f89b009fb1656cfda02d83b6e9805b20468520a5d77f` | `dist/license.occt.txt` |

`OCCT-LICENSE.txt` is Open CASCADE's `LICENSE_LGPL_21.txt` at the commit
below, with CRLF line endings. After the import (T-111) these four files
sit unchanged under `reference/pcbsim/`.

## The corresponding source in this repository

| File | Bytes | SHA-256 |
|---|---|---|
| `reference/corresponding-source/occt-import-js-0.0.23.tgz` | 4,382,337 | `eaab9ca7bf02799360d8fc70468dc8bf78eb2073c3fafb1ff982006e558fc1f3` |
| `reference/corresponding-source/OCCT-V7_6_1.tar.gz` | 48,218,968 | `2715d89a1bc44dfd34dab88f729c445ea93f6b57d6539b0c89614a80ae144a6c` |

Both entered the repository unchanged in commit
`7b4b06dad17a2167cff18763c5c162b1b98171cd`. They are not unpacked, built
or run here.

### occt-import-js 0.0.23

- Source: `https://registry.npmjs.org/occt-import-js/-/occt-import-js-0.0.23.tgz`,
  retrieved anonymously on 2026-12-18.
- It matches npm's integrity value
  `sha512-RFfYQXYFX5C1mB1Aywm0ShcUKzXOr/VzTnlzhBSDJOR6YCAPt1HYCzeXWg1vwwjn/cUxwqRNhhtf1dlewoZYCQ==`
  and npm's SHA-1 `1916aacd5b228e92da5de631ae048ca152281778`.
- Published from commit `c2148e54b456b571238d35cac037d304053d64b2` of
  `https://github.com/kovacsv/occt-import-js`, the registry's `gitHead`.
  The tag `0.0.23` points to the same commit.
- Contents, 123 files: the importer's C++ source (`occt-import-js/src/`,
  14 files), `CMakeLists.txt`, six build scripts in `tools/`, the built
  files in `dist/`, examples, tests, GitHub workflow files, and
  `.gitmodules`, which names Open CASCADE as a submodule at
  `https://git.dev.opencascade.org/repos/occt.git`.
- Licence as read on 2026-12-18: LGPL-2.1, the `license` field of the
  package metadata. The package carries the LGPL-2.1 text as `LICENSE.md`.

### Open CASCADE Technology 7.6.1

- Source: `https://github.com/Open-Cascade-SAS/OCCT/archive/d2abb6d844231cb8f29be6894440874a4700e4a5.tar.gz`,
  served by `https://codeload.github.com/Open-Cascade-SAS/OCCT/tar.gz/d2abb6d844231cb8f29be6894440874a4700e4a5`,
  retrieved anonymously on 2026-12-18.
- Commit `d2abb6d844231cb8f29be6894440874a4700e4a5`, the submodule commit
  of occt-import-js at `c2148e54b456b571238d35cac037d304053d64b2`. On the
  mirror `https://github.com/Open-Cascade-SAS/OCCT`, the tag `V7_6_1`
  points to it. `src/Standard/Standard_Version.hxx` in the archive gives
  version 7.6.1.
- Verified against that commit: the archive's header names the commit,
  and the Git tree rebuilt from its 35,508 files equals the commit's tree
  `9b99f09603f644c01333fa15232164d14d369354` once one conversion is
  undone. 136 files carry CRLF line endings, because the project's own
  `.gitattributes` sets `eol=crlf` for them and GitHub's export applies it.
- Licence as read on 2026-12-18: LGPL-2.1 with the Open CASCADE Exception
  1.0, in `LICENSE_LGPL_21.txt` (26,434 bytes, SHA-256
  `e237fa56668030e928551ddd60f05df5fe957f75eab874bbd017e085ed722e7c`) and
  `OCCT_LGPL_EXCEPTION.txt` at that commit. The exception is also at
  `docs/licences/third-party/open-cascade-7.6.1/OCCT_LGPL_EXCEPTION.txt`.

## The build, as the sources describe it

- The release notes of occt-import-js 0.0.23, published on 2024-12-03,
  say: "Update Emscripten to version 3.1.69." and "Revert OCCT to version
  7.6.1 to fix a regression with triangulation of conical surfaces."
- In the package, `tools/setup_emscripten_win.bat` installs and activates
  emsdk 3.1.69 and mingw-7.1.0-64bit; `tools/build_wasm_win.bat`
  configures and builds with CMake through Emscripten;
  `tools/build_wasm_win_dist.bat` copies the built `occt-import-js.js` and
  `occt-import-js.wasm` into `dist/`, with `occt/LICENSE_LGPL_21.txt` as
  `dist/license.occt.txt` and `LICENSE.md` as
  `dist/license.occt-import-js.txt`.
- No build was run for this record. Nothing here claims that the binary
  can be rebuilt byte for byte from these sources.

## Where the source is available

After the import (T-111), the binary and its corresponding source are in
the same public repository, `https://github.com/emmomin2007-ops/PCB-STUDIO`:
the binary under `reference/pcbsim/src/pcbsim/ui/vendor/`, the source
under `reference/corresponding-source/`. The upstream addresses are
recorded above as well. Whether this meets the conditions of LGPL-2.1
and of the Open CASCADE Exception is part of the owner's AC9 ruling,
which is open.

## Order of the commits

The design's origin rows say that the SHA-256 of each archive is recorded
here "in or before the commit that brings the file in". The archives
entered in commit `7b4b06dad17a2167cff18763c5c162b1b98171cd`, one commit
before this record, so that order was not kept. The values above were
shown to the owner and approved by him before that commit, and they are
equal to the Git objects of that commit.
