# ANCHORING.md — citation format for truncation-spacetime-corpus

This repository is citation material for two registers:

- `cangzeng/agent-math-ledger` — seven mathematical cells;
- `cangzeng/agent-physics-ledger` — three physical open-problem inventory cells.

A register row cites INTO this corpus; this corpus never points back. Status lives in the
register, never here.

## Citation shape

```text
truncation-spacetime-corpus/QUESTIONS.md@<40-hex-commit-sha>:"TQ-4"
```

Volume-level strengthening:

```text
truncation-spacetime-corpus/attachments/<volume file>@<40-hex-commit-sha>:"<quote-prefix>"
```

Adding a volume-level anchor is allowed; silently dropping the question anchor is not.

## Cross-volume anchors

Cross-volume locators MUST carry the volume letter:

```text
A:TQ-1
B:TQ-4
C:TQ-8
D:TQ-6
E:TQ-7
```

A bare `TQ-4` is ambiguous across volumes and is rejected as an anchor.

## Court separation

- Mathematical cells cite into `agent-math-ledger`.
- Physical cells cite into `agent-physics-ledger`.
- The same object is not registered in both courts. The three physical cells are inventory,
  not sealable-fragment claims; their physics rows declare this explicitly.

## Discipline

- Readings are registered, never promoted.
- "Not detected" is never written as "nonexistent".
- A receipt closes a cell; it does not settle the surrounding paper.
- The volume's own claim ceilings travel with the row.

## Known weakness, stated

An anchor into `QUESTIONS.md` proves the question is filed here. It does not prove the question
is the volume's own open item; that rests on the mining pass and is recorded as
`translation_debt` in each row. PDFs are attached by file and sha256, not by page: the
quote-prefix is the locator.
