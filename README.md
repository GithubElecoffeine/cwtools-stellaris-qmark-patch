[English](README.md) | [中文](README_zh.md)
[README.md](https://github.com/user-attachments/files/36778764/README.md)
# cwtools Stellaris 4.6.2 `key? =` parser patch

A minimal parser patch for [cwtools/cwtools](https://github.com/cwtools/cwtools) so that Stellaris 4.6.2's optional-scope syntax `key? = { ... }` parses.

## Problem

Stellaris 4.6.2 (2026-12-09) vanilla scripts use `key? = { ... }` (question mark, space, equals), e.g.:

```
# common/ethics/00_ethics.txt
owner? = {
    blocks_ethic_attraction = { ETHIC = authoritarian }
}

# common/ascension_perks/00_ascension_perks.txt
ideology? = { is_spiritualist = yes }
```

About 375 files under vanilla `common/` use this syntax, including `00_ethics.txt`, `00_ascension_perks.txt`, `00_scripted_triggers.txt` and 21 trait files.

Upstream cwtools (tboby/cwtools-vscode 0.10.31, cwtools @ b377453) only recognizes `?=` (no space). `? =` fails to parse, so the file's type values (ethos, ascension_perk, traits...) and scripted triggers are never registered. References to perfectly old names then report as unknown:

- `Expected value of type ethos` / `Expected value of type ascension_perk` (CW240)
- `is_gestalt is unexpected in owner`, `is_wilderness_empire`, `industrial_jobs_are_catalytic_trigger` (CW262)
- vanilla's own `pop_group_effects.txt` also errors (`colony is unexpected in pop_amount_change_category`).

Rebuilding the vanilla cache does not help: the problem is parsing, not cache.

## Fix

Only two files changed, relative to upstream `cwtools/cwtools` commit `b377453dee803f9258be92cfc49896d09039702d`:

- `CWTools/Parser/Types.fs`: add `Operator.QuestionSpaceEqual = 8uy` and its string `"? ="`.
- `CWTools/Parser/SharedParsers.fs`: add `oppQSE` (`?` + spaces1 + `=`), add it to `operator` and `operatorLookahead`.

Contents:

- `cwtools-parser-qmark.patch` — unified diff (apply at cwtools repo root with `git apply cwtools-parser-qmark.patch`).
- `Types.fs`, `SharedParsers.fs` — the full patched files (drop-in replacement for `CWTools/Parser/`).

Not included (intentionally): the whole eddy fork (Aa728848/cwtools) changes 92 files in the engine (Game/RulesManager/ValidationManager/STLGame, new PdxShader*, rewritten CKParser); this patch only touches the `? =` parse gap.

## Verified

Built tboby's `cwtools-vscode` 0.10.31 server (net9.0 self-contained) against this patched cwtools and installed it into the VS Code extension; after regenerating the vanilla cache with the rebuilt server, Stellaris 4.6.2 vanilla types/triggers resolve again and the CW240/CW262 cascade is gone in the Ap-Tech mod workspace.
