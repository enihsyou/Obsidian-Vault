---
创建时间: 2026-09-27T15:06:37+08:00
修改时间: 2026-12-30T20:42:14+08:00
---
AI agent 工作须知。

## AI 撰写内容

AI Agent 撰写的笔记或章节，须在对应内容处添加 `#AIGC` 标签。

撰写或修改中文内容时，参考 `/humanizer-zh` Skill。

## Markdown 写作

撰写或修改仓库内的 Markdown 笔记时，遵循 [md-writing Skill](.agents/skills/md-writing/SKILL.md)，按其中的规则维护 `修改时间`；日记另参考 [diary-writing Skill](.agents/skills/diary-writing/SKILL.md)。

## 排错与技术日记

- 按可直接分享给读者的详略来写，避免写成流水账：保留亲身折腾的过程与发现，说清为什么这么做、遇到什么问题、怎么解决；开发过程中的人机分工和 Git 管理琐事不写进正文。
- 按「现象 → 原因 → 改动」写，用自然段，省去加粗和三级标题。
- 写明配置文件路径，用 `diff` 展示改动位置。正文只解释原因和顺序，脚本或 diff 里已有的步骤不用复述。
- 分享前删掉或脱敏真实公网 IP / IPv6 地址（可用 `2001:db8::/32` 替代）、公钥指纹、私人设备别名和备份路径，普通用户名可保留。
- 省去无关参数、复测命令和例行验证结果，只留影响判断的证据。

## Markdown 修复

修复 Markdown lint 问题时，先阅读并遵循仓库内的 [markdownlint 修复 Skill](.agents/skills/markdownlint-fix/SKILL.md)。
