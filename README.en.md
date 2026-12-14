[中文](README.md) | English

# algo-research

A Claude Code skill: give it a computer vision (CV) research direction and your deployment needs, and it searches surveys, top-venue papers, and open-source implementations, then writes a research report **with verifiable citations**: how the field evolved, the de facto engineering baselines, datasets, 2–3 candidate routes to production, and a first-week validation plan.

The report itself is written in Chinese, and the interview questions appear in Chinese. Option labels are shown below in Chinese with English glosses so you can match what you see.

## Who it's for

**Good fit**

- You are new to a vision direction and want to know quickly which approaches exist, what engineers use by default, and where to start
- You are choosing between approaches and need the trade-offs in quality, latency, data, and licensing side by side
- You need open-source implementations, pretrained weights, and common datasets for a direction

**Not a fit**

- Non-vision topics: computer vision only. For NLP / LLM, speech, recommendation, and similar topics it says so and stops
- Writing code or training models: it produces a validation plan, not an implementation
- Exhaustive literature reviews: coverage is not guaranteed; the appendix states what was and was not covered

## Install

```bash
git clone https://github.com/XiaoW89/algo-research-skill.git ~/.claude/skills/algo-research
```

The target directory must be named `algo-research`. The repository is called `algo-research-skill`, so a plain clone would create a directory with the wrong name.

- **Update**: `git -C ~/.claude/skills/algo-research pull`
- **Use in one project only**: clone into that project's `.claude/skills/algo-research`
- **Check it loaded**: start a new Claude Code session and type `/algo-research`

## Requirements

- Claude Code, in an interactive session (it asks you questions while it runs)
- Internet access to arXiv, OpenAlex, Crossref, GitHub, Hugging Face, and similar sources
- No API keys. It never applies for a key on your behalf and never sends your email or other personal details to third parties
- ≥1GB free on the partition that holds the output directory
- Optional: `pdftotext` (poppler-utils) for PDF text extraction; without it, `pypdf` is installed with `pip` into the output root's `.work/pylibs`

## Usage

Explicit call: `/algo-research <direction> [constraints] [depth]`

```text
/algo-research 美学抠图
/algo-research 行人检测 移动端 30fps、无标注数据
/algo-research 美学抠图 深挖
/algo-research 美学抠图 --out-root /data/algo-reports
```

`--out-root <path>` sets the output root and takes precedence over the default `~/algo-reports`.

(`美学抠图` = aesthetic matting, `行人检测` = pedestrian detection, `移动端 30fps、无标注数据` = mobile, 30 fps, no labeled data, `深挖` = deep dive.)

It also triggers on natural-language requests such as "survey how to deploy real-time semantic segmentation", "how did monocular depth estimation evolve", or "what open-source implementations and datasets exist for image super-resolution".

| Depth | Scope | Time |
|---|---|---|
| 快速摸底 Quick scan (default) | 2–5 surveys + 10–15 key papers, abstract / method level | target 30–60 minutes |
| 深挖 Deep dive | another 20–30 representative papers, method details and metrics, comparison matrix | longer |
| 分支跟进 Branch follow-up | reads the earlier report and ledger, adds one branch only, appends without rewriting | depends on the branch |

A quick-scan report ends its TL;DR with suggested deep-dive branches; pick one and continue with a branch follow-up.

## What it will ask you

Before searching it asks you questions in three rounds:

1. **First round** (up to 4 questions):
   - **Seed papers** (optional): paste titles or links of papers you are reading, or pick 暂无 (none). If your initial request already contained paper links, it lists them and asks 就用这些 (use these) or 还有补充 (add more). Seeds are verified first; unverified ones are treated as leads only and never enter the references.
   - **Reference repos** (optional): paste GitHub links. They are used to extract terms, to locate the repo's paper, and as engineering baseline candidates. Verified against README / LICENSE the same way; an unreachable repo is marked unverified.
   - **Method / paradigm preference** (multi-select): 专用模型 (task-specific models) / 通用底座 (foundation models) / 生成式模型 (generative models) / 不限（都看） (no preference). Preferences only change ranking; required surveys and a contrasting route are never dropped.
   - If needed, other dimensions that affect the choice: task form, hardware, data, deployment.
2. **Keyword confirmation** (always asked, cannot be skipped): it first looks for surveys following seeds → repos → your own core terms (an older paper is followed forward through the works that cite it, then the full term list is checked once more), and shows the search term list; choose 全部确认 (confirm all), 增删 (add / remove), or 重新生成 (regenerate).
3. **State summary**: asked once, separately, after keyword confirmation. It prints the full state of the run — scope, depth, verification levels of seeds and repos, preferences, the complete term list, default assumptions, identified hard constraints, and the output directory — then you either confirm and it starts searching, or you add notes in the input box. Adding or removing terms applies directly; changing the sub-field triggers one more keyword confirmation.

If you just want a quick look, leave seeds, repos and preferences empty; keywords still need confirming, and other dimensions fall back to default assumptions that are stated prominently in the report header.

## Output

The chat shows a one-screen TL;DR and the report path. Files go to `~/algo-reports/` by default:

```text
~/algo-reports/
├── .work/                 # root-level temp files and pip cache
└── <slug>/                # one directory per direction; slug is the English term, e.g. aesthetic-matting
    ├── report.md          # the research report (in Chinese)
    ├── history/           # earlier versions (appears only after revisions)
    └── .work/
        ├── papers.md      # paper ledger: IDs, search queries, verification level, evidence depth
        ├── terms.txt      # confirmed search terms
        ├── sources.md     # channel probe results for this run
        └── repos.json     # repository search results, for de-duplication
```

The output root is the first directory that is writable with ≥1GB free, in this priority order: a path given in the task → `--out-root` → `~/algo-reports` → `/home/$USER/algo-reports` → `/tmp/algo-reports`. The path actually used is written in the report header, with the reason if the default was not used. If the default is unusable, point `--out-root` at a writable path.

`report.md` always has 11 sections: TL;DR and recommended route, glossary, timeline, taxonomy of approaches, datasets and evaluation, engineering baselines, requirements mapping and candidate routes, validation plan, risks, references, appendix.

## Reading the report

- **Header**: scope, depth, seed papers, reference repos, method preference, your additions, and default assumptions. Without constraints from you, conclusions rest on those assumptions.
- **Source tags**:

  | Tag | Meaning |
  |---|---|
  | `[文献 n]` | paper, venue page, or survey; `n` matches the reference list |
  | `[仓库]` | first-hand engineering material: README, LICENSE, weights page |
  | `[社区线索]` | blogs and forums; hints only, never the basis for numbers or licenses |
  | `[分析]` | the report's own judgment (why the field shifted, recommended route, risks) |
  | `[待核实]` | a number, license, or latency with no reliable source found this run |

- **Numbers**: every metric names its dataset and metric. Numbers from different papers on different datasets are not directly comparable; when a paper and its README disagree on the same number, both values are shown.
- **§6 Engineering baselines**: marks the de facto standard implementation (like YOLO for detection); code and weight licenses are listed separately: code licenses from the repository LICENSE, weight licenses from the weights page or README.
- **§8 Validation plan**: every pass criterion states its source: 用户约束 (your constraint) / 默认假设 (default assumption) / 建议值 (proposed value). Proposed values are suggestions you should confirm before starting.
- **§11 Appendix**: search queries, coverage and gaps, channels that worked or failed this run, and ledger counts by evidence depth (full text / abstract / metadata).

## Known limitations

- Computer vision only.
- It relies on free academic sources reachable at run time. The Semantic Scholar API, DBLP, and Google Scholar are often unavailable, so it probes channels before every run; if arXiv, OpenAlex, and Crossref all fail, it stops instead of writing from memory.
- Unauthenticated GitHub access is rate-limited, so repository search may fall back to the HTML search page or links found in papers; if that also fails, the appendix says repository signals are missing for this run.
- A quick scan reads mostly at abstract level, and "close reading" counts only papers whose full text was read; for paywalled papers it looks for an arXiv or author copy first, otherwise only the abstract or metadata is available.
- Recommended routes, effort estimates, and risks are tagged `[分析]`: they are judgments made before any experiment, to be checked with the §8 validation plan.

## Repository layout

```text
SKILL.md                              # workflow (Phase 0 to Phase 6), depth tiers, completion checklist
references/requirements-interview.md  # interview, keyword confirmation, default assumptions
references/sources.md                 # search channels, probes, rate limits, fallbacks
references/report-template.md         # 11-section report template and writing rules
references/integrity-rules.md         # citation integrity, evidence depth, number conventions
```

## License

Apache-2.0. See [LICENSE](LICENSE).
