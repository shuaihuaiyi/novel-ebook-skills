# Novel & Ebook Skills

面向中文小说校对与「多看阅读」风格精排 EPUB 电子书制作的 Agent Skills 合集（适配 Claude Code 等支持 `SKILL.md` 规范的 Agent 工具）。

## 包含的 Skills

| 目录 | 名称 | 功能简介 |
| --- | --- | --- |
| [`novel-proofread/`](./novel-proofread/) | 中文网络小说校对 | 一站式扫描并校对中文小说 `.txt` 书稿，覆盖基础清理（广告、屏蔽字、乱码、章节结构、重复段落）、标点与换行（漏标点、硬回车、异常断行）以及错别字检测。采用「脚本机械定位 → 模型逐条判定 → 对话确认存疑项 → 代码生成精确 diff」的可控闭环流程。 |
| [`duokan-epub/`](./duokan-epub/) | 多看风格 EPUB 电子书制作 | 将 `.txt` / `.docx` / `.pdf` / `.md` / `.zip` 书稿制作成适配「多看阅读」及主流 EPUB3 阅读器的精排电子书，支持全屏封面、章首题图、弹出式注释、交互插图、字体子集化与 `epubcheck` 校验，并自动渲染手机端日间/夜间模式预览拼图。 |

## 安装与使用

将对应目录复制到你的 Skills 目录即可（以 Claude Code 为例）：

```bash
git clone https://github.com/shuaihuaiyi/novel-ebook-skills.git
mkdir -p ~/.claude/skills
cp -R novel-ebook-skills/novel-proofread ~/.claude/skills/
cp -R novel-ebook-skills/duokan-epub ~/.claude/skills/
```

推荐工作流：
1. 先使用 **`novel-proofread`** 对原始 `.txt` 书稿进行校对与清洗，修复错别字、断行、漏标点与章节序号问题。
2. 再使用 **`duokan-epub`** 将校对后的书稿抽取为中间稿、构建精排 EPUB，并通过日间/夜间预览拼图完成版式核验。

各 Skill 的环境依赖、脚本参数与详细规范请参阅各自目录下的 `SKILL.md` 及 `references/` 文档：
- [`novel-proofread/SKILL.md`](./novel-proofread/SKILL.md)
- [`duokan-epub/SKILL.md`](./duokan-epub/SKILL.md)
