---
name: md-writing
description: 在本 Obsidian Vault 中撰写或修改 Markdown 笔记，维护 YAML frontmatter 的修改时间并遵守仓库写作约定。
---

# Markdown 写作

#AIGC

## 适用范围

适用于本仓库的 Markdown 笔记，不限于 `Journal/`。日记的行文和格式另见 [diary-writing](../diary-writing/SKILL.md)；修复 Markdown lint 问题时遵循 [markdownlint-fix](../markdownlint-fix/SKILL.md)。

撰写或修改中文内容时参考 `/humanizer-zh` Skill。AI 新起草的笔记或章节，在对应内容处添加 `#AIGC`。修改已有内容（包括润色、改写和调整结构）时，无需新增 `#AIGC`，保留已有标签。

## 代码块标题

代码块有标题时，在起始围栏的语言标记后写 `title="标题"`。展示文件内容或补丁时，用文件路径作标题，例如 `` ```shell title="~/.zshenv" `` 或 `` ```diff title="~/.codex/config.toml" ``。正文可以说明为什么改，不再单独写一行文件名。保留补丁本身的文件头、行号和增删标记。没有明确标题的命令或输出不用硬加。

## 修改时间

正文写完或修改后，更新 YAML frontmatter 中的 `修改时间`，使用实际本地时间及 ISO 8601 格式，保留原 `创建时间` 和其他属性。新笔记按已有笔记的约定设置 `创建时间` 和 `修改时间`；Skill 等有专用 frontmatter schema 的配置文件保留其 schema，不强加笔记时间字段。

运行本 Skill 的 `scripts/update_modified_time.py` 设置 `修改时间`，不要用 shell 字符串替换或占位符替换时间字段。从 Vault 根目录运行时：

```powershell
python .agents/skills/md-writing/scripts/update_modified_time.py "目录/笔记.md"
```

脚本只在 YAML frontmatter 中新增或替换 `修改时间`，保留其他属性、正文、换行风格和 UTF-8 BOM。缺少该属性时，优先插入唯一的 `创建时间` 后面，否则插入 frontmatter 结束分隔符前。

脚本要求目标为 UTF-8 Markdown 文件，且以完整的 YAML frontmatter 开头；重复的 `修改时间` 属性会导致报错。遇到缺少或未闭合的 frontmatter 等问题时，先说明原因并处理文件结构，不反复尝试替换。

脚本默认会扫描 frontmatter 之后的正文是否包含 `#AIGC` 标签；缺失时会直接报错（退出码 `1`）且不写入文件，提示 AI 补上 `#AIGC`。若本次仅为修改、润色已有的人工撰写笔记而不需要新增 `#AIGC`，可显式传入 `--allow-missing-aigc` 跳过该检查。
