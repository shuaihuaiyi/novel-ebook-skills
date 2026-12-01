# Novel & Ebook Skills

面向中文小说校对与「多看阅读」风格精排 EPUB 电子书制作的 Agent Skills 合集。

## 安装

在自己喜欢的 Agent / Harness 内发送本仓库的 Git 地址（`https://github.com/shuaihuaiyi/novel-ebook-skills`），告诉它「**帮我安装这两个 skill**」就可以了。

<details>
<summary>手动安装（可选）</summary>

```bash
git clone https://github.com/shuaihuaiyi/novel-ebook-skills.git
mkdir -p ~/.claude/skills
cp -R novel-ebook-skills/novel-proofread ~/.claude/skills/
cp -R novel-ebook-skills/duokan-epub ~/.claude/skills/
```

</details>

## 使用

- **校对**：发送校对前的 `.txt`，告诉模型「**帮我校对一下这本小说**」。
- **制作 EPUB**：发送校对好的 `.txt`，告诉模型「**帮我制作成多看版 EPUB**」即可。只要有文本就能做书，不需要提供图片/艺术字，模型会按照书籍风格自己生成图片、特殊排版等格式。当然如果你有更合适的图片，也可一同上传并要求模型使用你上传的图。

如有特殊需求，直接用自然语言说明。发送对话后模型可能请示你一些待确认的细节，自行用自然语言回复即可。

全程无需学习校对软件、PS、CSS 等技术；当然如果你对技术细节感兴趣，也可以问你的模型。

## 包含的 Skills

| 目录 | 名称 | 功能简介 |
| --- | --- | --- |
| [`novel-proofread/`](./novel-proofread/) | 中文网络小说校对 | 一站式扫描并校对中文小说 `.txt` 书稿，覆盖基础清理（广告、屏蔽字、乱码、章节结构、重复段落）、标点与换行（漏标点、硬回车、异常断行）以及错别字检测。采用「脚本机械定位 → 模型逐条判定 → 对话确认存疑项 → 代码生成精确 diff」的可控闭环流程。 |
| [`duokan-epub/`](./duokan-epub/) | 多看风格 EPUB 电子书制作 | 将 `.txt` / `.docx` / `.pdf` / `.md` / `.zip` 书稿制作成适配「多看阅读」及主流 EPUB3 阅读器的精排电子书，支持全屏封面、章首题图、弹出式注释、交互插图、字体子集化与 `epubcheck` 校验，并自动渲染手机端日间/夜间模式预览拼图。 |

各 Skill 的详细流程与规范见对应目录：
- [`novel-proofread/SKILL.md`](./novel-proofread/SKILL.md)
- [`duokan-epub/SKILL.md`](./duokan-epub/SKILL.md)
