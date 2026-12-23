[English](README.md) | [中文](README_zh.md)
# cwtools Stellaris 4.6.2 `key? =` 修复布丁

[English](README.md) | 中文

给 [cwtools/cwtools](https://github.com/cwtools/cwtools) 的小补丁，使其能够识别 `key? = { ... }`，从而避免对原版内容的解析失败。

## 问题

Stellaris 4.6.2（2026-12-09 更新）的原版脚本里出现了带问号的键：`key? = { ... }`（问号、空格、等号），例如：

```
# common/ethics/00_ethics.txt
owner? = {
    blocks_ethic_attraction = { ETHIC = authoritarian }
}

# common/ascension_perks/00_ascension_perks.txt
ideology? = { is_spiritualist = yes }
```

原版 `common/` 下大量文件在使用`key? = { ... }`这种写法，包括 `00_ethics.txt`、`00_ascension_perks.txt`、`00_scripted_triggers.txt` 等等。
上游 cwtools（tboby/cwtools-vscode 0.10.31，cwtools @ b377453）的最新版只能识别 `?=`，不能识别 `? =`。`? =` 解析失败后，该文件里的类型取值（ethos、ascension_perk、traits 等）和脚本触发器都不会被登记，于是报错，看上去很烦人。
