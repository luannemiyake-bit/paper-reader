# Paper Reader · 科研论文阅读助手

**给 Codex 一篇论文，用中文读懂它解决了什么问题，哪张图最关键，以及数据能支持多强的结论。**

[下载最新版本](https://github.com/luannemiyake-bit/paper-reader/releases/latest/download/paper-reader.zip) · [查看版本说明](https://github.com/luannemiyake-bit/paper-reader/releases) · [速读模板](paper-reader/references/quick.md) · [精读模板](paper-reader/references/deep.md)

## 两句口令

提供论文 PDF、正文、可访问的链接或 DOI，然后选择一种读法。两种模式可以在同一段对话中切换。

| 口令 | 适合什么时候用 | 重点看什么 |
| --- | --- | --- |
| **快速阅读论文** | 面前有一叠文献，想决定先读哪篇 | 用 15 个问题梳理研究动机、关键数据和局限，给出推荐阅读的章节和图表 |
| **精读论文** | 准备组会，或想弄懂一条结论是怎么得出的 | 从方法、公式和关键图表追溯证据，分析其他可能解释，整理阅读笔记和自测题 |

默认先用通俗中文解释，重要术语保留英文。也可以直接告诉 Codex 你的研究方向或只想看的部分。

## 一篇论文可以这样读

**第一遍，挑出值得花时间的地方。**

> 快速阅读论文。我只有十分钟，应该先看哪两张图？每张图分别回答了什么问题？

**第二遍，检查证据。**

> 精读论文。重点讲清图 3 里各组的区别。哪些结论可以直接从图中看出来？哪些还需要其他证据？

**准备组会时，练习回答问题。**

> 请把最关键的结论、原文页码和支持它的图表整理成一张表，再提三个组会上可能被问到的问题。

## 安装到 Codex

### 方法一 · 让 Codex 安装

把下面这句话发给 Codex。

```text
$skill-installer 请从 GitHub 仓库 luannemiyake-bit/paper-reader 安装 paper-reader 子目录里的 Skill。
```

### 方法二 · 下载 ZIP

1. 下载 [paper-reader.zip](https://github.com/luannemiyake-bit/paper-reader/releases/latest/download/paper-reader.zip) 并解压。也可以从仓库首页选择 **Code → Download ZIP** 下载整个项目。
2. 找到直接包含 `SKILL.md`、`agents` 和 `references` 的 **`paper-reader`** 文件夹。
3. 将该文件夹整个复制到下表中的个人技能目录。若目录不存在，先创建它。

| 系统 | 个人技能目录 |
| --- | --- |
| Windows | 在文件资源管理器地址栏输入 `%USERPROFILE%\.agents\skills` |
| macOS / Linux | `~/.agents/skills/` |

### 确认安装成功

在新对话中附上论文，输入 `$paper-reader 快速阅读论文`。若找不到技能，检查目录末尾是否为 `skills/paper-reader/SKILL.md`，避免多套一层文件夹。必要时重启 Codex。详见 [OpenAI 的技能安装与调用说明](https://learn.chatgpt.com/docs/build-skills)。

## 如何核对结果

阅读模板要求区分**论文中的数据、作者的解释和模型的判断**。重要结论尽量附章节、页码或图表编号。只有摘要或看不清图表时，可核实的范围会缩小，建议补充全文或清晰的图页。

本项目包含[阅读规则](paper-reader/SKILL.md)、两份中文模板和界面配置，无需运行额外脚本。正式引用数据、公式或文献前，请回到原文核对。
