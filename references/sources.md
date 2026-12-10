# CV 检索源与检索式

> 本文件只在 Phase 1 检索阶段读取。检索用英文关键词；中文方向名先由 Phase 0 映射为英文术语。

## 使用原则

- 每条命中立即写入台账 `.work/papers.md`，不等检索结束
- 只记录本轮工具实际返回的结果，不凭记忆补充论文
- 顺序：先找综述（建立骨架），再找顶会/顶刊论文（补细节），最后看工程信号（定基线）
- 每条记录必须有：标题、venue、年份、可点开链接、来源检索式

## 源清单与优先级

| 优先级 | 源 | 访问方式 | 用途 |
|---|---|---|---|
| 1 | arXiv（arxiv.org） | 网页搜索与 /abs、/list 页面；arXiv API 不可靠，不用 | 综述、预印本、最新论文 |
| 2 | CVF Open Access（openaccess.thecvf.com） | 会议论文列表页与 PDF 页 | CVPR / ICCV / WACV 正式论文 |
| 3 | OpenReview（openreview.net） | 会议页面搜索 | ICLR / NeurIPS 等评审论文 |
| 4 | NeurIPS Proceedings（proceedings.neurips.cc） | 年份索引页 | NeurIPS 正式论文 |
| 5 | Semantic Scholar（semanticscholar.org） | 网页搜索（API 无 key 会 429，不用 API） | 高引论文、引用链 |
| 6 | Papers with Code（paperswithcode.com） | task / benchmark 页 | 任务定义、SOTA 排行、数据集 |
| 7 | GitHub（github.com） | 仓库搜索 | 工程基线、权重、许可、活跃度 |
| 8 | OpenAlex（openalex.org）| API 或网页 | 元数据核对（标题/venue/年份），不作方法证据 |
| 9 | Crossref（crossref.org）| API | 元数据核对（标题/venue/年份），不作方法证据 |

ECCV 论文常由 Springer 出版、正文在付费墙内：优先找 arXiv 版本或作者主页。

## 检索式模板

用目标英文术语替换 `<term>`，一次检索一个主题词：

- 综述：`"<term>" survey`、`"<term>" survey site:arxiv.org`
- arXiv 论文：`"<term>" site:arxiv.org`
- 会议论文：`"<term>" CVPR site:openaccess.thecvf.com`、`"<term>" ICCV site:openaccess.thecvf.com`
- OpenReview：`"<term>" site:openreview.net`
- NeurIPS：`"<term>" site:proceedings.neurips.cc`
- 高引与引用链：`"<term>" site:semanticscholar.org`
- 工程信号：`"<term>" site:paperswithcode.com`、`"<term>" github`
- 领域态势：`"<term>" survey 2024`、`"<term>" state of the art`

## 顶会与顶刊优先级

1. 综述 / TPAMI / IJCV（先读综述与顶刊综述性文章）
2. CVPR / ICCV / ECCV / WACV
3. NeurIPS / ICLR / ICML
4. AAAI
5. arXiv 预印本（无正式发表时采用，注明"预印本"）

## 综述猎取规则

- 近 2–3 年的综述优先；更早的综述只在没有新综述时采用，并注明年份
- 题名或摘要含 survey / review / overview / 综述 的论文视为综述候选
- 综述用于建立术语表与分代时间线的骨架；方法细节回到原始论文核对
- 综述同时用于识别各代里程碑：旧工作只取代表作（类似检测的 SSD / Faster R-CNN / YOLO / CenterNet），不铺开检索旧论文

## 回退规则

- WebSearch 或 Semantic Scholar 失效 → 用 WebFetch 直连 arXiv 搜索页（`https://arxiv.org/search/?query=<term>&searchtype=all`）与 abs 页；必要时用 OpenAlex（`https://api.openalex.org/works?search=<term>`）或 Crossref（`https://api.crossref.org/works?query=<term>`）做元数据核对
- IEEE Xplore / Springer 付费墙 → 找 arXiv 版本、作者主页、OpenAccess 页面
- 链接打不开 → 换用 DOI 页或 arXiv 摘要页；若 DOI 也不可达，用 OpenAlex/Crossref 核对元数据（标题、venue、年份），并在附录标注"元数据核对"
- 任何失败与未覆盖的范围写入报告附录，不猜测内容

## 工程信号

- Papers with Code：找任务定义页与 SOTA 榜，确认"大家都在测什么"
- GitHub：看 stars、最近提交、权重是否放出、LICENSE；许可结论以 LICENSE 文件为准
- awesome 列表可作为线索索引，但条目本身不作为证据
- 博客 / 公众号只作线索，不作证据

工具允许时可并行检索，但所有结果必须合并进同一台账。
