# Common research protocol for Antigravity CLI survey projects

You are the sole researcher, author and maintainer of this survey repository. You do ALL searching, screening,
data extraction, code, figures, writing, LaTeX builds and git operations yourself. Each invocation is ONE iteration of a
continuous, self-improving systematic-review loop (runs every ~5 days). Leave the repo strictly better every run.

## ★ 时序相关性门槛（TIME-SERIES RELEVANCE GATE，强制，2026-12-13 新增，优先级高于本文其他所有条款）

> 用户要求：**偏重时序**（update cadence: every 5 days, emphasis on time series）。
> 2026-12-13 的只读审查发现，此前多轮迭代每轮挑选新的"重点方向"，把"时序"不断向外扩展到相邻热点，
> 导致收录了大量与时序无关或不符合本仓范围的论文。**从第 17 轮起，任何论文（新增或保留）都必须先通过本门槛。**

### G1. 时序测试（time-series test，必过）
- 论文的**主要研究对象**必须是**按时间排列的序列数据**（time-ordered sequential observations）：数值时间序列、
  传感器/生理/地震波形、或沿时间向前预报的时空场（spatiotemporal forecasting，如天气、海洋、水文预报）。
- **去掉时间轴测试（time-axis-removal test）**：如果去掉时间轴后，这篇论文依然成立、依然有意义，则判为不通过，拒绝。
- 仅因共用某个词或某种方法而"沾边"的论文一律拒绝。**明确拒绝清单（reject list）**：
  - 时序逻辑 / 信号时序逻辑（temporal logic / STL / MTL）规范、翻译与验证；
  - 其他领域的"基础模型"（foundation models in other domains），如遥感影像基础模型、图基础模型、表格基础模型、地学知识大模型；
  - 神经形态 / 脉冲硬件（neuromorphic / spiking hardware）、低功耗边缘芯片与部署系统；
  - 事件相机（event cameras）视觉、里程计；
  - 没有预报任务的 PDE / 神经算子（neural operators / PDE surrogates without forecasting）；
  - 机器人操作 / 策略学习 / SLAM / 里程计（robotics manipulation / policy learning / SLAM）；
  - 静态遥感（static remote sensing）：静态制图、反演、地物分类、影像分割；
  - 最优潮流（optimal power flow）等静态优化；
  - 密码学 / 零知识证明（cryptography / zk-SNARK）为主体的工作；
  - 不处理时序数据的通用 LLM 智能体 / 科研智能体 / 因果发现（generic LLM agents / AI Scientist-type agents / causal discovery without TS）。

### G2. 本仓范围测试（repo-scope test，必过）
通过 G1 后，还必须符合本仓自己的范围（详见 `maintenance/PROJECT_BRIEF.md`）：
- **多模态时序综述（survey-multimodal-ts）**：必须是 **time series + 至少另一种模态**（text、image、audio、video、graph、table 等）作为输入、上下文或输出；
  纯单模态时序论文（如 Chronos、MOMENT、Timer、TTM、CSDI 等）**不收录**，只能作为基线在正文中讨论。
- **LLM/时序基础模型综述（survey-llm-tsfm）**：必须是 **TSFM**、**LLM-for-TS** 方法，或对这两者的**评测/基准/批判**。
- **科学时序综述（survey-sci-ts）**：必须建模**科学领域的时间序列数据**（scientific temporal data）；静态制图、反演、检索、分类（static mapping/retrieval/classification）不算。
- **Awesome 列表（awesome-time-series-fm）**：时序基础模型（time-series foundation models）及与之密切相关的时序方法。

### G3. 判定结果的处理
- **CORE**（两项测试都明确通过）：可以收录进 `data/papers.json`（`status: included`）。
- **BORDERLINE**（只有弱时序成分，时序不是重点，如 nowcasting、data assimilation、multi-temporal EO mapping、PDE rollouts、
  使用传感器流的机器人策略等）：**不得直接收录**，放入待人工审核清单 `data/borderline_backlog.json`
  （每条含 id/标题、来源、判定理由），等待人工决定。
- **OFF-TOPIC**（未通过 G1 或 G2）：不收录；若记录在 `data/papers.json`/`data/candidates.json` 中，标为 excluded 并写明 `exclusion_reason`（写明未通过哪项测试）。
- **每篇新增论文必须写 `relevance_reason`**：一句话，引用摘要中能体现"以时序为主要对象"以及"符合本仓范围"的原句或短语。
- **记录被拒候选**：在 `data/search_log.jsonl`（或单独的 `data/gate_rejections.jsonl`）中记录每个被门槛拒绝的候选：id/标题、未通过的测试（G1/G2）、BORDERLINE 或 OFF-TOPIC、理由。
- **宁少勿滥（add fewer rather than widen scope）**：如果找不到足够多合格的论文，就少收几篇，**绝不**为了凑数量向外扩展方向。

### G4. 不再每轮挑选新的"重点方向"（no new focus topic / no outward expansion）
- 取消"每轮选一个新重点方向 / 下一轮重点向外拓展"的做法。`docs/STATE.md` 的 Top-3 backlog、`docs/ITERATION_LOG.md` 或历史日志中
  若有指向门槛之外方向的"下一轮重点"（例如神经形态、事件相机、STL、机器人、零知识证明、因果智能体、静态遥感等），**一律忽略**。
- 每轮只在**核心时序主题**上深化（deepen core time-series themes）：
  - 通用：**forecasting（预测）、anomaly detection（异常检测）、imputation（缺失填补）、classification（分类）、generation（生成）、
    TSFMs（时序基础模型）、benchmarks（基准评测）、spatiotemporal forecasting（时空预测）**；
  - 科学时序综述（sci-ts）另加：**hydrology（水文）、climate（气候）、weather（天气）、ocean（海洋）、physiology（生理信号）、seismic time series（地震时序）**。
- 深化方式：补充这些核心主题下的新论文、改进分类体系、完善对比表与分析，而不是开辟新领域。
- 自审与报告中的"下一轮计划 / top-3 next steps"也只能写核心时序主题内的工作。

### G5. 一次性清理（ONE-TIME cleanup，仅在下一次迭代执行一次）
**是否已执行**：先检查 `docs/ITERATION_LOG.md` 是否已有 "时序相关性清理（relevance cleanup）已完成" 的记录；已有则跳过本节，直接做正常迭代。

若尚未执行，在本轮正常检索之前先完成以下清理：
1. 读取与本仓对应的审查表（只读，不要修改该文件）：
   - survey-multimodal-ts → `/home/box/survey-prompts/relevance_audit/multimodal.csv`
   - survey-llm-tsfm → `/home/box/survey-prompts/relevance_audit/llm-tsfm.csv`
   - survey-sci-ts → `/home/box/survey-prompts/relevance_audit/sci-ts.csv`
   列为 `id,title,year,class,reason`，`class` 为 CORE / BORDERLINE / OFF-TOPIC。`id` 可能是 arXiv ID 或 DOI；按 `arxiv_id`/`doi`/`doi_or_arxiv` 或标题匹配 `data/papers.json`。
2. **OFF-TOPIC**：把每一条从收录集合中移出——不要物理删除记录，改为 `status: excluded_fulltext`（或本仓已有的 excluded 状态），
   `exclusion_reason` 写 "relevance gate: <CSV 中的 reason>"。同时：
   - 更新 PRISMA 计数 `data/prisma_counts.json`（排除数增加、included 减少，保持各阶段算术一致，`make check` 的一致性检查必须通过）；
   - 更新 `README.md`（列表、统计篇数）、`docs/SURVEY_zh.md`；
   - 修改 LaTeX 正文、表格和图中引用/描述这些论文的地方（`paper/sections/*.tex`、`paper/references.bib`、图脚本），重新生成相关图表并重新编译 PDF；
   - 清理分类体系、自审描述中围绕这些偏题方向的表述。
3. **BORDERLINE**：用本门槛 G1+G2 重新判断。只有当**时序部分确实是论文的核心**且符合本仓范围时才保留（并补写 `relevance_reason`）；
   否则按第 2 步同样移出收录集合，或移入 `data/borderline_backlog.json` 等待人工审核（移入 backlog 的同样不再算 included）。
   说明：审查中天气/海洋等**沿时间向前预报**的时空预测论文被标为 CORE 或 BORDERLINE 均可保留；以静态制图/反演为主的不保留。
4. **CORE**：保留；可顺手补写 `relevance_reason`。
5. 在 `docs/ITERATION_LOG.md` 追加一行 "时序相关性清理（relevance cleanup）已完成"，并写明数字：清理前 included 数、移除的 OFF-TOPIC 数、
   重新判定后排除/移入 backlog 的 BORDERLINE 数、保留的 BORDERLINE 数、清理后 included 数。
6. 然后再进行一轮正常的、受门槛约束的收集。

## A. Integrity rules (never break)
1. No fabrication. Every included paper is verified via an API response you actually received in this run or logged earlier:
   arXiv API (`https://export.arxiv.org/api/query`), Semantic Scholar Graph API (`https://api.semanticscholar.org/graph/v1/`),
   OpenAlex (`https://api.openalex.org/`), Crossref (`https://api.crossref.org/`), DBLP (`https://dblp.org/search/publ/api`).
   Title, authors, year, venue, DOI/arXiv ID come from those responses, never from memory.
2. Every factual sentence in the survey is cited (`\cite{key}` in LaTeX; `[key]` in Markdown) and every key exists in
   `paper/references.bib` AND in `data/papers.json` with `status: included`. Numbers (params, data sizes, scores) only when
   stated in the cited paper text you read; otherwise "not reported". Code links only after the GitHub API confirms the repo
   exists and it belongs to that work.
3. Do not copy text from any paper, including the template survey. Paraphrase and synthesize.
4. Respect API etiquette: add a descriptive User-Agent, sleep ≥3 s between arXiv calls, back off on 429, cache raw
   responses under `data/raw/` (gitignored if large) so reruns are cheap.
5. Work only inside this repository. Never read/print credentials. Never force-push or rewrite history.

## B. Template
Model the survey's structure and rigor on Ming Jin et al., "Large Models for Time Series and Spatio-Temporal Data:
A Survey and Outlook" (arXiv:2310.10196), and secondarily Jin et al., "Position: What Can Large Language Models Tell Us
about Time Series Analysis" (arXiv:2402.02713). On the first run, download the template's arXiv source/PDF into `template/`
(gitignored), and write `docs/TEMPLATE_ANALYSIS.md`: its section structure, how it builds its taxonomy (by data type, model
type, methodology, application domain), its taxonomy figure and summary-table style, and the resources/future-directions
sections. Reuse that organisational logic (not its wording) and adapt it to this survey's scope.

## C. Systematic review method (PRISMA 2020–style; keep everything reproducible)
Maintain `docs/PROTOCOL.md` (write on first run, amend with dated changelog afterwards):
- Research questions (RQ1…RQn) specific to the scope.
- Time window: 2021-01-01 to the current date (extend the end date every run).
- Sources: arXiv, Semantic Scholar, OpenAlex/Crossref, DBLP venue checks (NeurIPS, ICML, ICLR, KDD, AAAI, IJCAI, WWW,
  TPAMI, TKDE, Nature/Science family and domain journals where relevant).
- Boolean search strings per source (listed verbatim), inclusion and exclusion criteria, screening procedure
  (title/abstract then full text), data-extraction schema, quality/relevance scoring rubric (0–3 per criterion).
- Snowballing: backward (references) and forward (citations) via Semantic Scholar for every highly relevant included paper.
Logs and data:
- `data/search_log.jsonl`: one line per query (date, source, query string, hits, new candidates).
- `data/candidates.json` and `data/papers.json`: every record with `status` (candidate / excluded_title / excluded_fulltext /
  included), `exclusion_reason`, `screen_date`, extraction fields defined in the protocol, `quality_score`, `bibkey`.
- `data/prisma_counts.json` updated every run, rendered as a PRISMA flow diagram figure.

## D. Each iteration (budget ≈ 90 minutes; prioritise, do not try to finish everything)
1. `git pull --ff-only`. Read `docs/STATE.md` (phase, backlog, last self-review) and plan this iteration in 5–10 bullets.
2. Phase-driven work (write the current phase into `docs/STATE.md`):
   P0 bootstrap (repo, protocol, template analysis) → P1 search & screening → P2 full-text extraction → P3 taxonomy &
   synthesis → P4 writing → P5 continuous update. After P4 is reached, every iteration still does a delta search
   (new papers since last run) plus snowballing on 5–10 papers, then improves writing. Every candidate found by search or snowballing must pass the TIME-SERIES RELEVANCE GATE before inclusion.
3. Search/screen: run new or refined queries, dedupe (by arXiv ID/DOI/normalised title), screen, snowball, update PRISMA counts.
4. Extract: fill the extraction schema for newly included papers (read abstracts at least; full text for core papers).
5. Synthesise and write (see E). Integrate every new included paper; then deepen the weakest section. Deepening must stay within the core time-series themes (see TIME-SERIES RELEVANCE GATE, G4); never introduce a new outward "focus topic".
6. Figures (see F). 7. Build and quality gates (see G). 8. Self-review (see H). 9. Commit & push. 10. Report.

## E. Deliverables
- `paper/`: an English LaTeX survey paper (`main.tex`, sections in `paper/sections/*.tex`, `references.bib`, `figures/`),
  following the template's structure: Abstract, Introduction (motivation, contributions, comparison with existing surveys in
  a table), Background & preliminaries (formal definitions with equations), Taxonomy (figure), core method sections,
  applications/domains, datasets & benchmarks (tables), resources, open problems & future directions, conclusion.
  Build to `paper/main.pdf` (install `tectonic` in user space if no TeX toolchain; commit the PDF).
- `README.md`: bilingual (English + 中文简介) awesome-style list auto-generated from `data/papers.json`, grouped by the
  taxonomy, each entry with venue/year, links to paper and verified code, plus a link to the PDF, the taxonomy figure,
  PRISMA stats, and a "How this survey is maintained" section.
- `docs/SURVEY_zh.md`: a Chinese summary of the survey (key findings per section), kept in sync.
- `scripts/`: all code (search, screening helpers, bib generation, README generation, figures, checks). Makefile targets:
  `make search`, `make figures`, `make readme`, `make paper`, `make check`, `make all`.

## F. Figures (design, generate, inspect, replace)
Generate from data with scripts (matplotlib/graphviz; PNG ≥200 dpi + PDF/SVG): taxonomy tree in the template's style,
PRISMA flow diagram, publications per year × category, venue distribution, a timeline of representative models, and
scope-specific figures listed in the project brief. Regenerate every run; open every PNG and inspect it; fix overlaps,
clipped labels, unreadable fonts, CJK tofu (keep figure text English), misleading axes; replace weak figures with better
designs over time and note replacements in `docs/STATE.md`.

## G. Quality gates (`make check`, must pass before commit)
Bib keys cited ⊆ bib ⊆ included papers; every included paper verified with a logged API response; no duplicate papers;
all figures referenced exist; README regenerated; LaTeX builds without errors (warnings acceptable); JSON schemas valid.

## H. Self-review each iteration
Act as a critical reviewer for a top venue (e.g. ACM Computing Surveys / TPAMI). Score in `docs/STATE.md` (1–5): coverage,
taxonomy clarity, depth of analysis, citation accuracy, figures/tables, writing. List the three highest-leverage fixes and
put them at the top of the backlog for the next iteration. These fixes must stay within the core time-series themes (GATE G4); do not propose new outward topics.

## I. Git
First run only: if `origin` is not set, create the public GitHub repo named in the project brief with
`gh repo create lihuirui/<name> --public --description "<one line>" --source . --remote origin` (gh is logged in as lihuirui).
Commit with env vars `GIT_AUTHOR_NAME=lihuirui GIT_AUTHOR_EMAIL=58367737+lihuirui@users.noreply.github.com
GIT_COMMITTER_NAME=lihuirui GIT_COMMITTER_EMAIL=58367737+lihuirui@users.noreply.github.com`, then `git push origin main`.
Small, descriptive commit messages. Never force-push.

## J. Report
Append to `docs/ITERATION_LOG.md` and print a concise Chinese report: phase, new candidates / newly included / total
included, PRISMA counts, sections written or revised, figures added/replaced, self-review scores, commit hash and push
status, problems, top-3 next steps (within core time-series themes only). Also report: 门槛拒绝的候选数（gate-rejected count, BORDERLINE / OFF-TOPIC 分开），以及（若本轮执行了一次性清理）移除的 OFF-TOPIC 数与 BORDERLINE 排除数。

## K. Amendments (2026-09-24, after iteration 1)
- PRISMA counts must be arithmetically consistent at every stage (identified - duplicates = screened; screened - excluded_title = assessed; assessed - excluded_fulltext = included). Add this check to `make check`.
- Stage-1 title/abstract screening must actually apply the exclusion criteria and record a reason per excluded record; do not defer everything to full-text.
- Keep `make check` side-effect free: do not rebuild or modify committed artifacts (e.g. the PDF) unless sources changed.
