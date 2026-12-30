<p align="center">
  <img src="plugins/meridian-40/assets/meridian.svg" width="72" alt="Paper Meridian 40">
</p>
<h1 align="center">Paper Meridian 40</h1>
<p align="center">A manuscript benchmark against ten close peers from your target journal.</p>
<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="examples/nature-report-en.pdf">English report</a> ·
  <a href="examples/nature-report-zh.pdf">中文报告</a> ·
  <a href="LICENSE">MIT</a>
</p>
<p align="center">
  <a href="examples/nature-report-en.pdf"><img src="examples/report-preview-en.png" width="630" alt="Nature benchmark report first page, with a score of 85 and rank 6 out of 11"></a>
</p>

## Install in Codex

```sh
codex plugin marketplace add Uderwood-TZ/paper-meridian-40
codex plugin add meridian-40@meridian40
```

Choose **@Paper Meridian 40** in a new chat. Provide a manuscript and the exact target journal. You can also provide peer PDFs or DOIs.

> Benchmark draft.pdf for Nature, find ten strongly related papers, and produce an English and a Simplified Chinese report.

PDF rendering requires Python 3.10+ and XeLaTeX with TikZ, XeCJK and a Chinese font for the Chinese edition. The scoring prompt can be submitted via a fresh Codex conversation or copied into a separate review session.

## Workflow

| Step | Output |
| --- | --- |
| Screen ten peers | Verify journal and DOI, then assess research object, question, approach and outcome comparability. |
| Extract evidence | Record background, question, design, conclusions and evidentiary limits for all eleven papers. |
| Score in context isolation | Send shuffled records without author names, paper titles, journal, DOI or candidate assignment. |
| Render the comparison | Show position, a 100-point score, itemized rationales, a relevance audit, concrete next checks and DOI links. |

The weights are question and stakes (15), originality (30), design (20), evidence and robustness (25), and conclusions and scope (10). Strictly applying top 40% yields places 1–4 in an eleven-paper group. A tie crossing places 4 and 5 is flagged. The comparison describes a selected cohort and has no acceptance calibration.

## Nature demonstration

The benchmark covers eleven original *Nature* articles on interface and integration losses in perovskite multijunction photovoltaics. A bilayer-passivation paper served as the retrospective candidate. The independent evaluation gave it **85/100**, **6th of 11**. It used public abstracts and selected excerpts. The audit flags two related multijunction architectures where absolute efficiencies cannot serve as direct comparisons.

- [English PDF](examples/nature-report-en.pdf) · [Simplified Chinese PDF](examples/nature-report-zh.pdf)
- [Evidence records and DOIs](examples/nature-cohort.json) · [Independent scores](examples/nature-scores.json)

Recreate the English PDF:

```sh
python plugins/meridian-40/skills/meridian-40/scripts/meridian.py render examples/nature-cohort.json examples/nature-key.json examples/nature-scores.json nature-report.pdf --evaluator "Fresh Codex thread with shuffled evidence records."
```

For a new cohort, use the same script's `prepare <cohort.json> <new-run-directory>` command. Read the [skill](plugins/meridian-40/skills/meridian-40/SKILL.md) for the input fields and full workflow.

## Credit

The same-field and identity-masked peer comparison draws on [P-Accept](https://github.com/mikutyan4/P-Accept). Paper Meridian 40 uses its own journal relevance screen, two-stage workflow and 100-point rubric.
