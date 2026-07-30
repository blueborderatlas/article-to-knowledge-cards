# make-knowledge-cards

`make-knowledge-cards` 是一个 Codex Skill，用于把用户粘贴的文章或本地 Markdown/TXT 文件转换成结构化知识卡片。

## 项目解决什么问题

很多文章信息密度高、重复内容多，直接阅读后不容易沉淀成可复习的知识点。本项目提供一个轻量 Skill，让 Codex 在阅读原文后提取真正重要的内容，生成 5-8 张知识卡片，帮助用户快速复习、整理和二次创作。

当原文信息不足时，Skill 会输出少于 5 张卡片，而不是强行凑数量。

## 主要功能

- 将粘贴文章转换为知识卡片
- 读取本地 `.md`、`.markdown`、`.txt` 文件并生成知识卡片
- 每张卡片只讲一个知识点
- 自动合并重复或近似重复内容
- 删除背景、填充、轶事和低价值重复信息
- 避免编造原文没有的信息
- 在原文没有足够例子时，使用自测问题代替虚构例子

每张卡片包含：

- 标题
- 核心知识
- 简明解释
- 例子或自测问题

不支持：

- 网页抓取或 URL 抓取
- PDF 处理
- Anki 卡包生成
- 图形界面

## 安装方法

将本项目中的 Skill 文件夹复制到 Codex 的 skills 目录：

```bash
cp -R skills/make-knowledge-cards ~/.codex/skills/
```

项目结构应类似：

```text
~/.codex/skills/make-knowledge-cards/
├── SKILL.md
└── agents/
    └── openai.yaml
```

安装后，在新的 Codex 对话中可以通过 `$make-knowledge-cards` 调用该 Skill。

## 使用方法

使用粘贴文章：

```text
Use $make-knowledge-cards to convert this article into knowledge cards:

<paste article here>
```

使用本地文件：

```text
Use $make-knowledge-cards on /path/to/article.md
```

也可以用中文调用：

```text
请使用 $make-knowledge-cards，把这篇文章转换成知识卡片：

<粘贴文章内容>
```

## 输入输出示例

输入：

```text
Sleep helps memory by allowing the brain to consolidate newly learned information.
Deep sleep is especially associated with stabilizing factual memories, while REM sleep is often linked with emotional processing and creative association.
Lack of sleep can make later recall less accurate.
```

输出：

| # | 标题 | 核心知识 | 简明解释 | 例子或自测问题 |
|---|---|---|---|---|
| 1 | Sleep Consolidates Memory | Sleep helps the brain consolidate newly learned information. | After learning, the brain continues organizing and stabilizing memories during sleep. | Self-test: What role does sleep play after learning new information? |
| 2 | Deep Sleep Supports Facts | Deep sleep is associated with stabilizing factual memories. | Factual learning benefits from the deeper stages of sleep described in the source. | Self-test: Which kind of memory is deep sleep associated with stabilizing? |
| 3 | REM And Emotional Processing | REM sleep is linked with emotional processing and creative association. | The source connects REM sleep with emotional and associative mental work. | Self-test: Which sleep stage is linked with creative association? |
| 4 | Sleep Loss Hurts Recall | Lack of sleep can make later recall less accurate. | Poor sleep may reduce how reliably someone remembers learned material. | Self-test: What can happen to recall after insufficient sleep? |
