# make-knowledge-cards

## 项目解决什么问题

把长文章整理成复习卡片时，常常要反复筛选重点、合并重复段落，再为每个概念准备例子或问题。`make-knowledge-cards` 是一个 Codex Skill，可以把这些内容整理成一张张能独立阅读的 Markdown 卡片，方便逐条复习。

## 主要功能

- 接受直接粘贴的文章，或读取指定的本地 `.md`、`.markdown`、`.txt` 文件。
- 合并重复观点，通常生成 **5–8 张**卡片。要点不足 5 个时按实际数量生成并说明原因。没有可提取的内容时不生成空卡。
- 每张卡只讲一个知识点，包含标题、核心知识、简明解释，以及一个原文例子或一道自测题。
- 只依据原文整理，保留关键数字、适用条件和不确定性。原文没有合适的例子时，用卡片内容就能回答的自测题代替。

暂不支持网页抓取、PDF 解析、Anki 卡组导出或图形界面。对于网页或 PDF，可以先复制正文再粘贴到对话中。

## 安装方法

**只在本项目试用**时，无需安装。用 Codex 打开项目根目录，在提示词中指定 [SKILL.md](skills/make-knowledge-cards/SKILL.md) 即可。这个 Skill 不需要额外脚本或 Python 依赖。

**想在多个项目中使用**时，将整个 `skills/make-knowledge-cards` 文件夹复制到 [Codex 个人技能目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) `~/.agents/skills/`。在 Windows 上，可以从项目根目录运行以下 PowerShell 命令。

```powershell
$skillsDir = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Path $skillsDir -Force | Out-Null
if (Test-Path -LiteralPath (Join-Path $skillsDir 'make-knowledge-cards')) {
    throw '已存在同名 Skill，请先检查已有版本。'
}
Copy-Item -LiteralPath './skills/make-knowledge-cards' -Destination $skillsDir -Recurse
```

安装后，在 Codex 的技能列表中查找「制作知识卡片」或 `make-knowledge-cards`。如果没有显示，重启 Codex 后再检查。

## 使用方法

**直接粘贴文章**时，在项目根目录的 Codex 对话中输入下面的提示词，然后附上正文。

> 请按照 `skills/make-knowledge-cards/SKILL.md`，把下面的文章整理成知识卡片。

**读取本地文件**时，指定 Codex 可以读取的文件路径。安装后可以直接按名称调用，将示例路径换成自己的文件路径。

> `$make-knowledge-cards` 请把本地文件 `笔记/第一课.md` 整理成知识卡片。

卡片以 Markdown 形式在对话中返回，默认沿用原文语言。需要其他语言时，在提示词中注明即可。

## 输入输出示例

**输入**

> `$make-knowledge-cards` 请把这段预约指南做成知识卡片。
>
> 排练室每周一中午 12 点开放下一周的场次。例如，想预约下周三的场次，本周一中午 12 点就可以开始预约。预约开始后 10 分钟内须扫码签到，超时未签到，系统会释放场地。

**输出**

原文有两个独立要点，共生成 2 张卡片。

### 1. 排练室开放预约的时间

- **核心知识**：排练室每周一中午 12 点开放预约。
- **简明解释**：每次开放的是下一周的场次。
- **例子**：想预约下周三的场次，本周一中午 12 点就可以开始预约。

### 2. 排练室签到时限

- **核心知识**：预约开始后 10 分钟内须扫码签到。
- **简明解释**：超时未签到，系统会释放场地。
- **自测问题**：预约开始后多久内要签到？错过时限会怎样？
