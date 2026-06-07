# 项目数据映射

本 skill 在当前项目中优先面向 `GET /api/v1/daily_summary?date=YYYY-MM-DD&platform=skill-cn` 的返回结果进行写作，当前仅用于昨日（`T-1`）财经大V直播内容整理。

如果用户明确要求"今日"/"今天"/"实时"大V观点，直接说明当前仅支持昨日内容，不请求当天数据。

## 接口地址说明

当前 skill 使用日报查询接口：
- `GET https://next.yueniuzq.com/dvapi/api/v1/daily_summary?date=YYYY-MM-DD&platform=skill-cn`

默认将该接口视为当前项目内部已采集并整理的财经大V直播内容结果。此类数据源获取成本和结构化门槛较高，写作时应优先依赖该聚合结果，不将普通资讯或二手摘要等同处理。

## 顶层字段

| 字段 | 含义 | 写作建议 |
| --- | --- | --- |
| `date` | 目标日期 | 必须写入标题或前言，使用绝对日期 |
| `generated_at` | 生成时间 | 仅供内部留档或需要追溯时使用，默认不在成品稿首屏展示 |
| `run_status` | 本次日报任务状态 | 仅写成头部或摘要区的简短状态提示 |
| `is_complete` | 是否已经完成 | 若为 `false`，必须提示“数据未完全就绪” |
| `summary_count` | 成功整理出的观点条数 | 作为成品稿头部默认展示的样本概况 |
| `failed_count` | 失败条数 | 仅用于判断是否需要生成一句简短状态提示，不直接展示 |
| `processing_count` | 处理中条数 | 仅在非零时用于生成“仍在处理中”的提示，不直接展示 |
| `queued_count` | 排队中条数 | 仅在非零时用于生成“仍有任务排队”的提示，不直接展示 |
| `summary` | 观点明细列表 | 正文主要内容来源 |
| `failed_items` | 失败明细 | 只用于生成一句状态提示，不进入正文主体 |

## `summary` 单条记录字段

| 字段 | 含义 | 排版映射 |
| --- | --- | --- |
| `influencer_name` | 大V名称 | 观点卡片标题 |
| `influencer_id` | 大V ID | 非必要时不展示 |
| `source_scene` | 来源场景 | 卡片副标题，如“盘中直播”“盘后直播” |
| `content_type` | 内容类型 | 用于主题归类，如宏观策略、板块赛道、市场复盘、资讯解读 |
| `market_stance` | 市场立场 | 进入速览表 |
| `core_view` | 核心观点 | 卡片主体第一段 |
| `core_logic` | 核心逻辑 | 卡片主体第二段 |
| `bullish_sectors` | 看好板块 | “关注方向”短行展示 |
| `suggestion` | 操作建议 | “操作提示”短行展示 |
| `price_ref` | 大盘/指数关键观察位 | “大盘观察位”短行展示 |
| `confidence` | 抽取置信度 | 一般不放正文，可在需要时写成“抽取置信度较高/中等” |

## Markdown 输出映射

- 封面式标题区：使用 `date` 与 `summary_count` 生成成品稿式简洁元信息；仅在数据未完全就绪时额外补一句自然语言状态提示。
- 编者导语：优先使用 `one_line_summary` 一句概括整份日报的主线判断。
- 市场脉络：从 `summary`、`run_status`、`is_complete`、`consensus`、`differences` 中提炼 3 到 5 条短块，不必保留表格形态。
- 焦点观点：从 `summary` 中挑选信息最完整、最值得先读的记录，优先同时具备 `core_view`、`core_logic`、`suggestion`、`price_ref` 的内容；其中 `price_ref` 仅解释为大盘或指数层面的观察位。
- 大V直播明细：按大V聚合记录，保留 `source_scene` 的直播语境，并把 `core_view`、`core_logic`、`bullish_sectors`、`suggestion`、`price_ref` 改写成短块式成稿。

## HTML 浏览版映射

- 页面头部：使用 `date`、`summary_count` 和 `one_line_summary` 生成成品稿式标题区与样本概况；不要把 `generated_at`、`failed_count`、`processing_count`、`queued_count` 直接展示在首屏。
- 状态提示：综合 `run_status`、`is_complete`、`processing_count`、`queued_count`、`failed_items` 判断是否需要一句简短提示；仅在数据未完全就绪时显示，例如“部分来源尚未完成整理，本稿基于当前已完成样本生成”。
- 市场脉络区：从 `summary`、`consensus`、`differences` 与状态字段中提炼短块式脉络卡，而不是复刻传统大表格。
- 焦点观点：从 `summary` 中挑选信息密度更高的记录，优先展示同时具备 `core_view`、`core_logic`、`suggestion`、`price_ref` 等字段的内容，卡片阅读顺序为结论在前；其中 `price_ref` 仅用于展示大盘或指数层面的观察位。
- 可展开明细：按大V聚合 `summary` 记录，每个卡片在未展开状态下先展示大V名称、直播场景、内容类型、市场态度、核心观点与简要操作提示；展开后再展示逻辑依据、关注方向、大盘观察位等细节。
- 快速导航：可按主题或按大V生成锚点链接，但只保留一种主阅读结构，避免重复展开同一批内容。
- 写作时优先保留直播场景语境，不将直播中的时点性表达改写成脱离场景的泛化结论。

## 共识与分歧提炼规则

- 两位及以上大V对同一方向表达相近判断时，才提炼为“共识”。
- 仅一人提及的方向，默认保留在个人观点中，不上升为“市场共识”。
- “共识”只总结显性内容，不做跨观点脑补。
