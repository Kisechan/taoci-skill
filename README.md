# taoci-skill

Kisechan 自用的研究生申请套磁信生成 skill，用于根据申请人的简历、目标导师主页、招生信息和代表性论文，生成礼貌、具体、可修改的 Markdown 套磁信。

## Skill

`graduate-outreach-email`

适用场景：

- 研究生申请套磁信
- 硕士或博士导师联系邮件
- 基于 CV、导师主页、招生信息、论文列表生成申请文本
- 需要把申请人经历和导师研究方向做匹配的邮件草稿

## 工作原理

这个 skill 会引导 Codex 按以下流程完成写作：

1. 解析申请人材料，优先处理 PDF 简历，提取姓名、学校、专业、GPA、排名、英文水平、科研项目、荣誉和技能。
2. 检索目标导师信息，包括官方主页、实验室页面、招生信息和论文列表。
3. 获取并阅读 1-2 篇代表性论文，提炼论文的问题、方法、贡献和研究方向。
4. 将申请人的科研经历、技能和荣誉映射到导师研究方向。
5. 输出 Markdown 套磁信，包含主题、邮件正文和可选来源链接。

## 输出效果

生成的套磁信默认包含：

- 申请人自我介绍：姓名、学校、专业、GPA/排名、英文水平、申请硕士或博士。
- 过去科研项目和荣誉：突出方法、角色、成果和相关性。
- 导师研究兴趣匹配：点名 1-2 篇代表性论文，并简要说明论文内容。
- 研究生阶段计划：简短、礼貌、现实。
- 礼貌结尾：询问招生名额、研究匹配或进一步沟通机会。

输出文件为 `.md`，便于继续修改、复制到邮件客户端或版本管理。

## 安装方式

把 skill 目录复制到本机 Codex skills 目录：

```bash
cp -R graduate-outreach-email ~/.codex/skills/graduate-outreach-email
```

安装后可在新对话中显式调用：

```text
Use $graduate-outreach-email to draft a Markdown outreach email from my CV and a target professor profile.
```

也可以用中文描述：

```text
使用 $graduate-outreach-email，根据我的 PDF 简历和目标导师主页，帮我写一封博士申请套磁信。
```

## 文件结构

```text
graduate-outreach-email/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── outreach-template.md
```

## 注意事项

- 论文内容需要真实检索和阅读，优先使用导师主页、学校页面、arXiv、Google Scholar、DBLP、ORCID、PubMed、IEEE、ACM 或出版商页面。
- 简历信息以用户提供材料为准，缺失信息使用明确占位符。
- 邮件语气保持礼貌、具体、克制，避免夸大经历和泛泛赞美。
- 默认使用英文写作，用户指定中文时输出中文版本。
