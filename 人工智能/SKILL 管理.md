---
创建时间: 2026-06-17T13:58:25+08:00
修改时间: 2026-12-18T04:14:43+08:00
tags:
  - AIGC
---

我在多台设备上用 Claude Code 和 Codex。两个客户端都要读飞书文档、处理表格，也都用得上我自己写的操作指南。为了让同一个 Skill 只维护一份，我用 **Git 保存版本，Skillshare 分发到各个客户端，再由客户端按需读取。**

## 多个客户端共用一份技能库

我把自己写的 Skill 和从上游引入的 Skill 放在同一个 Git 仓库里。这样既能在不同设备间同步，也能看清每次改了什么，必要时还可以回到之前的版本。

在每台设备上，我用 [Skillshare](https://skillshare.runkids.cc/) 管理哪些 Skill 对客户端可见。它把选中的技能逐个链接到客户端能发现的目录。这样，Claude Code 和 Codex 可以共用同一份内容，各自目录里原有的其他技能也能保留。

## 一个产品的多个 Skill，合成一个入口

[飞书官方技能库](https://github.com/larksuite/cli/tree/ed1250820a5838b150a94488a8ecde50a0bdf009/skills)把文档、消息、电子表格、日历等功能拆成了 25 个 Skill。这个划分方便查阅，但对我来说，日常只需要让 Agent 知道一件事——遇到飞书任务，先找 `lark`。

所以我只注册一个 `lark`。入口的描述告诉 Agent 什么时候使用它，正文用一张简短的表把具体任务指向对应的指南。以文档和表格为例，目录大致是这样：

```text
lark/
├── SKILL.md                     # 唯一入口
└── references/
    ├── lark-shared/guide.md     # 身份与权限
    ├── lark-doc/
    │   ├── guide.md             # 文档操作
    │   └── references/
    │       └── lark-doc-fetch.md
    └── lark-sheets/
        ├── guide.md             # 表格操作
        └── scripts/
```

子目录里的指南统一叫 `guide.md`。我用的 Codex CLI 会递归发现子目录里的 `SKILL.md`，即使放在 `references/` 下也会把它列为独立技能。改名后，两个客户端都只会发现最外层的入口。

比如我发来一个飞书文档链接，请 Agent 总结内容。它先读 `lark` 入口，再读公共权限说明和文档指南，最后根据需要查看读取正文的具体用法，调用本机已授权的 `lark-cli` 获取文档。表格、日历和审批的操作细节都留在磁盘上。

这就是我用的[渐进式披露](https://agentskills.io/specification#progressive-disclosure)。平时技能列表里只有一个飞书入口，真正用到某项功能时，Agent 才去读相关细节。对于用途独立、内容简短的 Skill，我仍然保留单独的入口。

## Skill 和 MCP 各管什么

我把可以跨客户端复用的操作方法写进 Skill，把多台设备共用的远程工具接入 MCPHub。比如做股票分析时，分析步骤、需要核对的指标和报告格式可以写在 Skill 里。最新报价则由 Agent 通过 MCPHub 调用富途行情工具获取。

这样，改分析方法只需改一份指南。更换行情服务或更新上游凭据时，在网关统一处理，客户端继续使用各自的网关凭据。
