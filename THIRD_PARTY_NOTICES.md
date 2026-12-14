# Third-party notices

This file carries the copyright and licence notices for third-party wording in
the documents of this repository, with the evidence for each attribution. It is
a record of sources and notices. It is not legal advice.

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
