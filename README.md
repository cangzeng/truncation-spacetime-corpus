# truncation-spacetime-corpus — 截断层级与时空系列语料仓 / Corpus and anchor material

**导航框 / Navigation frame**: this repository is CITATION MATERIAL for the two registers
[`agent-math-ledger`](https://github.com/cangzeng/agent-math-ledger) and
[`agent-physics-ledger`](https://github.com/cangzeng/agent-physics-ledger), not a claim board.
Every status lives in one of those two registers; this corpus never carries a status of its own.
One-way dependency: register rows cite INTO this corpus
(`attachments/<file>@<commit-sha>:"<quote-prefix>"`); this corpus never points back.

**收录 / Contents**: the Truncation Levels and Spacetime series, volumes A–E
(Zhou Changzheng, Zhou Ziqing; English translations, each volume's remark notes
DeepSeek-assisted translation/modelling/literature review). Five PDFs in `attachments/`,
byte-for-byte copies of the files under
`F:\投稿\101\物理\555\0截断层级与时空RG0-D-R-F`.

## What is here

| file | what it is |
|---|---|
| `QUESTIONS.md` | ten open items mined from the volumes' own Open Problems / boundary sections, with a math/physics classification |
| `AGENT-FACING.md` | the same ten as receipt/inventory cells TQ-01..TQ-10 |
| `ANCHORING.md` | citation format for both registers |
| `MANIFEST.txt` | sha256 of the five attached PDFs |

## Court split

The ten cells are split before registration, not after:

- **7 mathematical** — formal structure, decidability, chain combinatorics, truncation-type completeness, analytic remainder, intrinsic computation of `d_k`. They enter `agent-math-ledger` row ids `ROW-2026-0143..0149`.
- **3 physical** — causal-set continuum limit, Jacobson `η` freedom, Bekenstein-bound interpretive dependence. They enter `agent-physics-ledger` row ids `PHY-0004..0006` as **open-problem inventory**, not as sealable-fragment closure candidates.

The physics three are marked `SUSPENDED` and carry explicit "不涉及" four-field declarations
because no frozen quantitative candidate exists yet. The physics court's S1/S4 admission line
for closure rows is not weakened; this is an inventory annex, recorded in
`agent-physics-ledger/docs/OPEN-PROBLEM-INTAKE-2026-12-06.md`.

## The series' own honesty, preserved

- A proves a **negative boundary**: information conservation + program-level computability alone do not imply a nonempty legal truncation set.
- A's saturation theorem is **conditional** on strong generation, injectivity, and a finite carrier; it does not use physical entropy bounds.
- B's main theorem is conditional on at least one of G/A/U and carries a three-corollary boundary ledger.
- C is a **language/redescription** layer: projective limits, quotient maps, inverse systems. It does not claim new physical theorems.
- D says explicitly that the four-dimensional Kakeya problem remains open and makes no dimension/volume claim.
- E's no-go theorem is scoped by encoding faithfulness and program-level computability; its 8 boundary items include 5 open problems.

This corpus registers questions and anchors, not settlements.

## What is deliberately not here

- **Any claim that an open problem has been solved.**
- **A second copy of either register's status.**
- **Page-number anchors.** PDFs are attached by file and sha256; page numbers can shift.

## Citation

See `ANCHORING.md`. Short form:

```text
truncation-spacetime-corpus/QUESTIONS.md@<40-hex-commit-sha>:"TQ-1"
```

Cross-volume references carry the volume letter: `A:TQ-1`, `B:TQ-4`, `C:TQ-8`, `D:TQ-6`, `E:TQ-7`.
