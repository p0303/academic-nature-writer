# academic-nature-writer

An AI Agent Skill for drafting, restructuring, and polishing Chinese or English academic papers, literature reviews, research reports, and manuscript sections in rigorous Nature-style continuous academic prose.

一个面向中英文学术论文、文献综述、课程研究报告及学位论文章节的写作与润色 Skill，融合 Nature 风格的论点—证据链组织方式与严谨的连续学术散文规范。

## Features / 核心特性

- **Claim-Evidence Spine（论点—证据绑定）**：每项事实陈述、机理解释或方法评价均绑定可核查文献或具体量化指标，严格保留原始数值与结论边界。
- **Structured Literature Review（三段式综述框架）**：按“历史与概念演进 → 主流学派/方法范式横向对比 → 共性瓶颈引出研究动机”组织背景与相关工作。
- **Continuous Academic Prose（去列表化连续叙事）**：消除正文中的无序列表与非结构化加粗，以“主题句—机理解释—证据支撑—段间衔接”构建顶刊风格段落。
- **Equations & Three-Line Tables（公式与三线表融合）**：将数学公式推导与 `booktabs` 三线表嵌入正文叙事，并配合物理/科学意义解读。
- **Markdown & LaTeX Ready（双格式输出）**：默认输出规范 Markdown（GB/T 7714 或 Nature/作者-年份引用）；中文课程报告与论文可输出适配 XeLaTeX 编译的 `ctexart` 模板。

## Repository Structure / 目录结构

```text
academic-nature-writer/
├── README.md
└── skills/
    └── academic-nature-writer/
        └── SKILL.md
