# 报告模板

默认同时生成 Markdown 主稿与 HTML 浏览版。Markdown 负责即时阅读与转发，HTML 负责长内容浏览与快速定位。本模板仅用于昨日（`T-1`）财经大V直播内容。

## 标准日报 Markdown 模板

```md
# 昨日财经大V直播日报 | {{date}}

更新时间：{{generated_at}}  
样本概况：共整理 {{summary_count}} 条观点，失败 {{failed_count}} 条，处理中 {{processing_count}} 条，排队中 {{queued_count}} 条。  
状态提示：{{status_hint}}

## 一句话总览

{{one_line_summary}}

## 市场态度速览

| 大V | 场景 | 类型 | 市场态度 | 核心观点 |
| --- | --- | --- | --- | --- |
{{market_table_rows}}

## 重点观点展开

### {{group_title_1}}

#### {{influencer_name}}｜{{source_scene}}

**核心观点**  
{{core_view}}

**逻辑依据**  
{{core_logic}}

**关注方向**  
{{bullish_sectors_or_stocks}}

**操作提示**  
{{suggestion_or_none}}

**关键价位**  
{{price_ref_or_none}}

### {{group_title_2}}

{{more_cards}}

## 共识与分歧

**共识点**  
{{consensus}}

**分歧点**  
{{differences}}

---

以上内容为昨日财经大V直播观点整理，不构成投资建议。
```

## HTML 浏览版模板

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>昨日财经大V直播日报 | {{date}}</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;600;700&family=Noto+Sans+SC:wght@400;500;600&display=swap" rel="stylesheet" />
    <style>
      :root {
        --bg:          #f4f1eb;
        --surface:     #fdfcf9;
        --surface-2:   #f7f4ee;
        --border:      #e2ddd4;
        --border-soft: #ede9e0;
        --text:        #1a1a18;
        --text-2:      #4a4740;
        --text-3:      #8a8680;
        --accent:      #8b2500;
        --accent-2:    #c43b00;
        --accent-bg:   #fdf0eb;
        --bull:        #145c30;
        --bull-bg:     #edf7f1;
        --bear:        #7a1a1a;
        --bear-bg:     #fdf0f0;
        --neutral:     #3a4a5c;
        --neutral-bg:  #f0f4f8;
        --shadow-sm:   0 1px 3px rgba(26,26,24,0.06), 0 1px 2px rgba(26,26,24,0.04);
        --shadow-md:   0 4px 12px rgba(26,26,24,0.08), 0 2px 4px rgba(26,26,24,0.04);
        --shadow-lg:   0 12px 32px rgba(26,26,24,0.10), 0 4px 8px rgba(26,26,24,0.06);
        --radius-sm:   8px;
        --radius-md:   14px;
        --radius-lg:   20px;
      }

      *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

      body {
        font-family: "Noto Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif;
        font-size: 15px;
        line-height: 1.7;
        background: var(--bg);
        color: var(--text);
        -webkit-font-smoothing: antialiased;
      }

      /* ── Layout ── */
      .page {
        max-width: 980px;
        margin: 0 auto;
        padding: 40px 24px 80px;
      }

      /* ── Hero ── */
      .hero {
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: var(--radius-lg);
        box-shadow: var(--shadow-lg);
        padding: 32px 36px 28px;
        margin-bottom: 20px;
        position: relative;
        overflow: hidden;
      }
      .hero::before {
        content: "";
        position: absolute;
        top: 0; left: 0; right: 0;
        height: 3px;
        background: linear-gradient(90deg, var(--accent) 0%, var(--accent-2) 100%);
      }
      .hero-top {
        display: flex;
        align-items: flex-start;
        justify-content: space-between;
        gap: 16px;
      }
      .hero-label {
        display: inline-block;
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.12em;
        text-transform: uppercase;
        color: var(--accent);
        background: var(--accent-bg);
        border: 1px solid rgba(139,37,0,0.15);
        border-radius: 999px;
        padding: 4px 12px;
        margin-bottom: 10px;
      }
      .hero h1 {
        font-family: "Noto Serif SC", serif;
        font-size: 28px;
        font-weight: 700;
        letter-spacing: -0.01em;
        line-height: 1.25;
        color: var(--text);
      }
      .hero-meta {
        display: flex;
        flex-wrap: wrap;
        gap: 6px 16px;
        margin-top: 14px;
        padding-top: 14px;
        border-top: 1px solid var(--border-soft);
        font-size: 13px;
        color: var(--text-3);
      }
      .hero-meta span { display: flex; align-items: center; gap: 5px; }

      /* download button */
      .download-btn {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        padding: 8px 16px;
        border: 1px solid var(--border);
        border-radius: 999px;
        background: var(--surface);
        color: var(--text-2);
        text-decoration: none;
        font-size: 13px;
        font-weight: 500;
        white-space: nowrap;
        box-shadow: var(--shadow-sm);
        transition: background 0.15s, border-color 0.15s, color 0.15s;
        flex-shrink: 0;
      }
      .download-btn:hover {
        background: var(--accent-bg);
        border-color: rgba(139,37,0,0.25);
        color: var(--accent);
      }
      .download-btn svg { opacity: 0.6; }

      /* ── Panel ── */
      .panel {
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: var(--radius-lg);
        box-shadow: var(--shadow-md);
        padding: 24px 28px;
        margin-bottom: 16px;
      }
      .panel-title {
        font-size: 13px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: var(--text-3);
        margin-bottom: 16px;
        padding-bottom: 12px;
        border-bottom: 1px solid var(--border-soft);
      }

      /* ── Summary row ── */
      .summary-row {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 20px;
      }
      .summary-item-label {
        font-size: 12px;
        font-weight: 600;
        color: var(--text-3);
        text-transform: uppercase;
        letter-spacing: 0.06em;
        margin-bottom: 6px;
      }
      .summary-item-value {
        font-size: 14px;
        line-height: 1.65;
        color: var(--text-2);
      }
      .one-line-summary {
        font-family: "Noto Serif SC", serif;
        font-size: 16px;
        line-height: 1.65;
        color: var(--text);
        margin-bottom: 20px;
      }

      /* ── Nav ── */
      .nav-wrap {
        display: flex;
        flex-wrap: wrap;
        gap: 8px;
      }
      .nav-wrap a {
        display: inline-block;
        text-decoration: none;
        font-size: 13px;
        font-weight: 500;
        color: var(--text-2);
        background: var(--surface-2);
        border: 1px solid var(--border);
        border-radius: 999px;
        padding: 5px 14px;
        transition: background 0.12s, color 0.12s, border-color 0.12s;
      }
      .nav-wrap a:hover {
        background: var(--accent-bg);
        color: var(--accent);
        border-color: rgba(139,37,0,0.2);
      }

      /* ── Top picks grid ── */
      .top-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
        gap: 14px;
      }
      .top-card {
        background: var(--surface-2);
        border: 1px solid var(--border);
        border-radius: var(--radius-md);
        padding: 18px 20px;
        box-shadow: var(--shadow-sm);
      }
      .top-card-eyebrow {
        font-size: 12px;
        color: var(--text-3);
        margin-bottom: 6px;
      }
      .top-card-name {
        font-size: 15px;
        font-weight: 600;
        color: var(--text);
        margin-bottom: 10px;
      }
      .top-card-view {
        font-size: 14px;
        line-height: 1.65;
        color: var(--text-2);
        margin-bottom: 10px;
      }
      .field-row {
        display: flex;
        flex-direction: column;
        gap: 2px;
        margin-top: 8px;
      }
      .field-label {
        font-size: 11px;
        font-weight: 600;
        color: var(--text-3);
        text-transform: uppercase;
        letter-spacing: 0.06em;
      }
      .field-value {
        font-size: 13px;
        color: var(--text-2);
        line-height: 1.55;
      }

      /* stance badge */
      .stance {
        display: inline-block;
        font-size: 11px;
        font-weight: 600;
        border-radius: 4px;
        padding: 2px 8px;
        letter-spacing: 0.04em;
      }
      .stance-bull   { background: var(--bull-bg);    color: var(--bull);    border: 1px solid rgba(20,92,48,0.18);  }
      .stance-bear   { background: var(--bear-bg);    color: var(--bear);    border: 1px solid rgba(122,26,26,0.18); }
      .stance-neutral{ background: var(--neutral-bg); color: var(--neutral); border: 1px solid rgba(58,74,92,0.18);  }

      /* ── Detail cards (details/summary) ── */
      details {
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: var(--radius-md);
        margin-bottom: 10px;
        box-shadow: var(--shadow-sm);
        overflow: hidden;
        transition: box-shadow 0.15s;
      }
      details[open] {
        box-shadow: var(--shadow-md);
      }
      details summary {
        list-style: none;
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        padding: 16px 20px;
        user-select: none;
        transition: background 0.12s;
      }
      details summary:hover { background: var(--surface-2); }
      details summary::-webkit-details-marker { display: none; }

      .summary-main { display: flex; flex-direction: column; gap: 4px; }
      .summary-name {
        font-size: 15px;
        font-weight: 600;
        color: var(--text);
      }
      .summary-sub {
        font-size: 12px;
        color: var(--text-3);
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: 6px;
      }
      .summary-right {
        display: flex;
        align-items: center;
        gap: 10px;
        flex-shrink: 0;
      }

      /* arrow toggle */
      .toggle-icon {
        width: 22px;
        height: 22px;
        border-radius: 50%;
        background: var(--surface-2);
        border: 1px solid var(--border);
        display: inline-flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
        transition: background 0.12s, transform 0.2s ease;
      }
      .toggle-icon svg {
        width: 12px;
        height: 12px;
        color: var(--text-3);
        transition: transform 0.2s ease;
      }
      details[open] .toggle-icon svg {
        transform: rotate(180deg);
      }
      details[open] .toggle-icon {
        background: var(--accent-bg);
        border-color: rgba(139,37,0,0.2);
      }
      details[open] .toggle-icon svg { color: var(--accent); }

      /* detail body */
      .detail-body {
        padding: 4px 20px 20px;
        border-top: 1px solid var(--border-soft);
      }
      .detail-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 16px;
        margin-top: 16px;
      }

      /* ── Disclaimer ── */
      .disclaimer {
        font-size: 12px;
        color: var(--text-3);
        text-align: center;
        padding: 20px 0 0;
        border-top: 1px solid var(--border-soft);
        margin-top: 8px;
      }

      /* ── Responsive ── */
      @media (max-width: 720px) {
        .page { padding: 20px 16px 60px; }
        .hero { padding: 24px 20px 20px; border-radius: var(--radius-md); }
        .hero h1 { font-size: 22px; }
        .hero-top { flex-direction: column; }
        .panel { padding: 18px 16px; border-radius: var(--radius-md); }
        .summary-row { grid-template-columns: 1fr; gap: 14px; }
        .top-grid { grid-template-columns: 1fr; }
        details summary { padding: 14px 16px; }
        .detail-body { padding: 4px 16px 16px; }
        .detail-grid { grid-template-columns: 1fr; }
      }
    </style>
  </head>
  <body>
    <main class="page">

      <!-- Hero -->
      <section class="hero" id="top">
        <div class="hero-top">
          <div>
            <div class="hero-label">昨日财经大V直播日报</div>
            <h1>{{date}}</h1>
          </div>
          <a class="download-btn" href="#" onclick="downloadCurrentHtml(event)">
            <svg width="14" height="14" viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M7 1v8M4 6l3 3 3-3M1 10v1.5A1.5 1.5 0 0 0 2.5 13h9A1.5 1.5 0 0 0 13 11.5V10"/>
            </svg>
            下载 HTML
          </a>
        </div>
        <div class="hero-meta">
          <span>更新时间：{{generated_at}}</span>
          <span>共 {{summary_count}} 条观点</span>
          <span>失败 {{failed_count}} 条</span>
          <span>处理中 {{processing_count}} 条</span>
          <span>排队 {{queued_count}} 条</span>
          <span>{{status_hint}}</span>
        </div>
      </section>

      <!-- 总览 -->
      <section class="panel">
        <div class="panel-title">总览</div>
        <p class="one-line-summary">{{one_line_summary}}</p>
        <div class="summary-row">
          <div>
            <div class="summary-item-label">共识点</div>
            <div class="summary-item-value">{{consensus}}</div>
          </div>
          <div>
            <div class="summary-item-label">分歧点</div>
            <div class="summary-item-value">{{differences}}</div>
          </div>
        </div>
      </section>

      <!-- 快速导航 -->
      <section class="panel">
        <div class="panel-title">快速导航</div>
        <nav class="nav-wrap">
          {{topic_anchor_links}}
          {{influencer_anchor_links}}
        </nav>
      </section>

      <!-- Top 观点 -->
      <section class="panel" id="top-picks">
        <div class="panel-title">Top 观点</div>
        <div class="top-grid">
          {{top_highlight_cards}}
        </div>
      </section>

      <!-- 大V明细 -->
      <section class="panel" id="details">
        <div class="panel-title">大V明细</div>
        {{detail_cards}}
        <p class="disclaimer">以上内容为昨日财经大V直播观点整理，不构成投资建议。</p>
      </section>

    </main>
    <script>
      function downloadCurrentHtml(event) {
        event.preventDefault();
        var html = "<!doctype html>\n" + document.documentElement.outerHTML;
        var blob = new Blob([html], { type: "text/html;charset=utf-8" });
        var url = URL.createObjectURL(blob);
        var link = document.createElement("a");
        link.href = url;
        link.download = "daily_report_{{date}}.html";
        document.body.appendChild(link);
        link.click();
        link.remove();
        URL.revokeObjectURL(url);
      }
    </script>
  </body>
</html>
```

`{{detail_cards}}` 按下面骨架生成，每张卡片必须严格按此结构输出：

```html
<details id="{{anchor_id}}">
  <summary>
    <div class="summary-main">
      <span class="summary-name">{{influencer_name}}</span>
      <div class="summary-sub">
        <span>{{source_scene}}</span>
        <span>{{content_type}}</span>
        <span class="stance stance-bull">看多</span>
        <!-- 根据 market_stance 选 stance-bull / stance-bear / stance-neutral -->
      </div>
    </div>
    <div class="summary-right">
      <span class="toggle-icon">
        <svg viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M2 4l4 4 4-4"/>
        </svg>
      </span>
    </div>
  </summary>
  <div class="detail-body">
    <div class="detail-grid">
      <div>
        <div class="field-label">核心观点</div>
        <div class="field-value">{{core_view}}</div>
      </div>
      <div>
        <div class="field-label">逻辑依据</div>
        <div class="field-value">{{core_logic}}</div>
      </div>
      <div>
        <div class="field-label">关注方向</div>
        <div class="field-value">{{bullish_sectors_or_stocks}}</div>
      </div>
      <div>
        <div class="field-label">操作提示</div>
        <div class="field-value">{{suggestion_or_none}}</div>
      </div>
      <div>
        <div class="field-label">关键价位</div>
        <div class="field-value">{{price_ref_or_none}}</div>
      </div>
    </div>
  </div>
</details>
```

`{{top_highlight_cards}}` 按下面骨架生成：

```html
<div class="top-card">
  <div class="top-card-eyebrow">{{source_scene}}｜{{content_type}}</div>
  <div class="top-card-name">{{influencer_name}}</div>
  <div class="top-card-view">{{core_view}}</div>
  <div class="field-row">
    <div class="field-label">逻辑依据</div>
    <div class="field-value">{{core_logic}}</div>
  </div>
  <div class="field-row">
    <div class="field-label">操作提示</div>
    <div class="field-value">{{suggestion_or_none}}</div>
  </div>
  <div class="field-row">
    <div class="field-label">关键价位</div>
    <div class="field-value">{{price_ref_or_none}}</div>
  </div>
</div>
```

## 排版细节

- 表格列不要过多，防止移动端换行过度。
- 单个观点卡片尽量控制在 8 行以内。
- "核心观点"和"逻辑依据"分开写，避免一段话过长。
- 样本量很小时，收紧章节和卡片长度，优先保证信息完整与扫读效率。
- HTML 顶部摘要区保持紧凑，优先让用户先看到结论、共识与重点观点。
- HTML 明细区默认折叠，每位大V使用一个可展开卡片，避免长内容平铺。
- 可展开卡片必须使用上方骨架中的 `.toggle-icon` 结构，展开后箭头自动旋转 180°。
- 页面头部必须保留"下载 HTML"按钮。
- `market_stance` 为"看多"用 `stance-bull`，"看空"用 `stance-bear`，其余用 `stance-neutral`。
- 所有异常状态只允许出现在头部或摘要区的简短提示中，不单列"数据缺口"或"失败项明细"章节。
