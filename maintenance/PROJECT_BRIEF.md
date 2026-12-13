# Project brief: Survey of Multimodal Time Series Models

- Local folder: `/workspace/survey-multimodal-ts` · GitHub repo: `lihuirui/awesome-multimodal-time-series-survey`
- Working title: "Multimodal Time Series Models: A Survey and Outlook"
- Scope: models and methods that jointly use time series with other modalities (text, images/vision, video, audio, tables,
  graphs, knowledge, events/news), 2021–present. Includes: text-guided forecasting and anomaly detection, time series as
  images / vision-language models for time series, time series–language alignment and captioning, time series QA and
  reasoning with LLMs/MLLMs, multimodal time series foundation models, agents over time series, multimodal datasets and
  benchmarks. Exclude pure single-modality time series models unless they are baselines discussed for context.
- Suggested RQs: How are modalities fused (early/late/cross-attention/tokenisation/prompting)? Which tasks and domains
  benefit? What alignment/pretraining objectives exist? What datasets/benchmarks and evaluation practices are used? What
  are the failure modes and open problems?
- Taxonomy seeds (refine from data): by modality pairing; by role of the non-TS modality (context, supervision, output,
  interface); by fusion/alignment method; by task; by application domain.
- Extra figures: modality-pair × task heatmap; fusion-strategy evolution timeline; dataset landscape (size vs. modalities).
- Must cover representative lines of work (verify each via API; do not include if unverifiable): Time-LLM, GPT4TS,
  Time-MMD, TimeOmni, ChatTS, Time-VLM, VisionTS, TRACE, Sonar-TS, and newer multimodal TSFMs and reasoning models.


## ★ 时序相关性门槛（TIME-SERIES RELEVANCE GATE）对本仓的要求（2026-12-13 新增）
- 本仓所有收录必须先通过 maintenance/COMMON_METHOD.md 开头的"时序相关性门槛"（G1 时序测试 + G2 本仓范围测试）。门槛优先于本 brief 中的任何范围描述和旧的"Iteration focus"。
- 本仓范围测试：论文必须同时涉及 **time series + 至少另一种模态**（text/image/audio/video/graph/table 等）；纯单模态时序模型（Chronos、MOMENT、Timer、TTM、CSDI 等）不收录。brief 中 "events/news" 指作为文本/事件模态与时序结合的输入，不包括事件相机（event cameras）。
- 下文 "Iteration 2 focus" 仅为历史记录，**不再作为每轮的重点方向**；每轮只深化核心时序主题（见 COMMON_METHOD G4），不得向外扩展到门槛拒绝清单中的方向。

## Iteration 2 focus (read docs/STATE.md first)
Prioritize the Top-3 backlog in `docs/STATE.md`. Persistent weakness: **Depth of Analysis** and quantitative tables.
1. Build an empirical benchmark meta-table (MSE/MAE etc. only when stated in papers) for Time-MMD / Weather / Monash-style results into Section 5.
2. Expand audio-TS and physics-informed spatio-temporal coverage via verified search + snowballing.
3. Forward-snowball Time-LLM, VisionTS, Time-MMD via Semantic Scholar; add at most ~15 new verified papers.
Stay within ~90 minutes; pass `make check`; commit and push; print Chinese report.
