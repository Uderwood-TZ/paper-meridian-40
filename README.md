<p align="center">
  <img src="plugins/meridian-40/assets/meridian.svg" width="72" alt="Paper Meridian 40">
</p>
<h1 align="center">Paper Meridian 40</h1>
<p align="center">把稿件放进目标期刊的同领域论文队列，看到它的贡献度和组内位置。</p>
<p align="center">
  <a href="README.en.md">English</a> ·
  <a href="examples/nature-report-zh.pdf">中文报告示例</a> ·
  <a href="examples/nature-report-en.pdf">English report</a> ·
  <a href="LICENSE">MIT</a>
</p>
<p align="center">
  <a href="examples/nature-report-zh.pdf"><img src="examples/report-preview-zh.png" width="630" alt="Nature 对标报告首页，综合得分 85 分，11 篇中排名第 6"></a>
</p>

## 安装到 Codex

```sh
codex plugin marketplace add Uderwood-TZ/paper-meridian-40
codex plugin add meridian-40@meridian40
```

在新对话中选择 **@Paper Meridian 40**，给出稿件和目标期刊。可以提供你已选好的参照 PDF 或 DOI。

> 用 Paper Meridian 40 对标 draft.pdf，目标期刊为 Nature，找十篇强相关文章，生成中英两份报告。

生成 PDF 需要 Python 3.10+ 和 XeLaTeX（含 TikZ、XeCJK 及中文字体）。评审在新的 Codex 对话中进行。也可以把生成的匿名评分提示复制到一个新对话，再保存其评分 JSON。

## 评分流程

| 步骤 | 输出 |
| --- | --- |
| 选十篇强相关论文 | 核对同一期刊与 DOI，按研究对象、科学问题、方法证据和结果可比性筛选。 |
| 逐篇提取证据 | 记录背景、问题导入、研究设计、结论及证据边界。 |
| 新对话独立评分 | 只发送乱序的匿名证据卡片。评分与映射由两个阶段处理。 |
| 生成对照报告 | 总分、名次图、分项对照、入选依据、逐篇评分理由、下一项验证和 DOI。 |

贡献度满分 100，包括问题及意义 15 分、原创贡献 30 分、研究设计 20 分、证据与稳健性 25 分、结论与范围 10 分。十一篇中第 1 至 4 名属于前 40%。并列跨过第 4、5 名时标为边界。分数描述所选论文组内的相对位置，随参照集和证据覆盖变化。

## Nature 实测

选取 11 篇 *Nature* 正刊原创研究，主题为钙钛矿多结光伏的界面与集成损失。双层钝化论文作为模拟候选稿，独立评分为 **85/100，第 6/11 名**。这是回顾性测试，输入为公开摘要和部分正文证据。其中两篇采用相近的多结架构，报告逐项标注了可比较的机制和差异。

- [中文 PDF](examples/nature-report-zh.pdf) · [English PDF](examples/nature-report-en.pdf)
- [证据卡片与 DOI](examples/nature-cohort.json) · [独立评分](examples/nature-scores.json)

用示例数据重建中文版：

```sh
python plugins/meridian-40/skills/meridian-40/scripts/meridian.py render examples/nature-cohort.json examples/nature-key.json examples/nature-scores.json nature-report.pdf --evaluator "Fresh Codex thread" --translation examples/nature-zh.json
```

换稿件时用同一脚本的 `prepare <cohort.json> <new-run-directory>` 命令。字段和完整流程见 [插件说明](plugins/meridian-40/skills/meridian-40/SKILL.md)。

## 致谢

同领域参照筛选与论文匿名对照借鉴了 [P-Accept](https://github.com/mikutyan4/P-Accept)。Paper Meridian 40 使用独立的期刊相关性规则、两阶段流程和贡献度百分制。
