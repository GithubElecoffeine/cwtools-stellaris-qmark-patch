[README.md](https://github.com/user-attachments/files/36779472/README.md)
[English](README.md) | [中文](README_zh.md)
# cwtools Stellaris 4.6.2 `key? =` fix patch

A small patch for [cwtools/cwtools](https://github.com/cwtools/cwtools) that lets it recognize `key? = { ... }`, so vanilla content no longer fails to parse.

## Problem

Stellaris 4.6.2 (update of 2026-12-09) vanilla scripts contain keys with a question mark: `key? = { ... }` (question mark, space, equals), for example:

```
# common/ethics/00_ethics.txt
owner? = {
    blocks_ethic_attraction = { ETHIC = authoritarian }
}

# common/ascension_perks/00_ascension_perks.txt
ideology? = { is_spiritualist = yes }
```

A large number of files under vanilla `common/` use `key? = { ... }`, including `00_ethics.txt`, `00_ascension_perks.txt`, `00_scripted_triggers.txt`, and so on.

The latest upstream cwtools (tboby/cwtools-vscode 0.10.31, cwtools @ b377453) recognizes only `?=`, not `? =`. When `? =` fails to parse, the type values (ethos, ascension_perk, traits, etc.) and scripted triggers in that file are never registered, so errors appear, which is quite annoying.
