# Awesome Skills

持续更新一些有用的SKILL。

| 目录 | 技能 | 介绍 | 本地入口 | 上游仓库 | 固定提交 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| `dialog/` | Caveman | 让 Agent 先给结论，压缩寒暄和重复说明，保留技术细节。 | `dialog/caveman/skills/caveman/SKILL.md` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `41d4d9afb04a62a4ced3285326998b44895493b1` | 仓库还包含 Ultracave、Megacave 等配套技能。 |
| `dialog/` | I Have ADHD | 让回答易于浏览和执行。先给下一步，多步任务编号，跨轮对话简要说明当前进度。 | `dialog/i-have-adhd/skills/i-have-adhd/SKILL.md` | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | `08ef2113990e2578f5f3097763211f0d53dc0f87` | 上游用 `/i-have-adhd` 手动启用。 |
| `dialog/` | Grounded Citations | 给研究回答和报告中的外部事实加上编号引用，生成来源列表，并校验引文和证据。 | `dialog/grounded-citations/SKILL.md` | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | `fe1a9214e75b161928833c87f5582286c504837d` | Hermes Agent 的 `skills/research/grounded-citations/` 子目录。`dialog/` 下的入口是符号链接。 |

> 初始化子模块

```bash
git submodule update --init --recursive
```

> 检查上游更新

以 Grounded Citations 为例，只查看 Hermes 中该技能目录的新提交。检查其他子模块时，换成对应仓库路径，省略最后的目录筛选。

```bash
git -C upstream/hermes-agent fetch origin main &&
git -C upstream/hermes-agent log --oneline HEAD..origin/main -- skills/research/grounded-citations
```

确认要更新后，在子模块内检出选定的提交，再把子模块路径和 README 中的新 SHA 一起提交到主仓库。
