# 报告模板

默认同时生成 Markdown 主稿与 HTML 浏览版。Markdown 负责对话内即时阅读与转发，HTML 负责专题化浏览与快速定位。本模板仅用于昨日（`T-1`）财经大V直播内容，视觉方向应接近**财经媒体专题页**，而不是后台面板或字段清单。

## 标准日报 Markdown 模板

```md
# 昨日财经大V直播日报 | {{date}}

`更新时间 {{generated_at}}` · `样本 {{summary_count}} 条` · `失败 {{failed_count}}` · `处理中 {{processing_count}}` · `排队 {{queued_count}}`

> **状态提示**
> {{status_hint}}

## 编者导语

{{one_line_summary}}

## 市场脉络

{{market_pulse_blocks}}

## 焦点观点

{{top_highlight_blocks}}

## 大V直播明细

{{detail_sections}}

## 共识与分歧

**共识点**
{{consensus}}

**分歧点**
{{differences}}

---

以上内容为昨日财经大V直播观点整理，不构成投资建议。
```

### Markdown 组织骨架

- `{{market_pulse_blocks}}` 建议使用 3 到 5 条短块，概括市场主线、交易偏好、分歧方向与状态提示，不再用大表格作为主视觉。
- `{{top_highlight_blocks}}` 建议优先展示 2 到 4 条最具信息密度的焦点观点，每条使用“标题 + 结论 + 依据 + 操作提示”四段式短块。
- `{{detail_sections}}` 默认按大V分组，每位大V用一个紧凑小节展示；小节内优先保留直播场景标签、核心结论、逻辑依据、关注方向与关键价位。

推荐写法：

```md
### 焦点 01｜{{influencer_name}} · {{source_scene}}

**结论**
{{core_view}}

**依据**
{{core_logic}}

**操作提示**
{{suggestion_or_none}}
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
    <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;600;700&family=Noto+Sans+SC:wght@400;500;600;700&display=swap" rel="stylesheet" />
    <style>
      :root {
        --page-bg: #f2eee6;
        --paper: #fbf8f3;
        --paper-strong: #f5f0e8;
        --ink: #161411;
        --ink-soft: #59534b;
        --ink-muted: #8b8378;
        --line: rgba(37, 28, 18, 0.12);
        --line-strong: rgba(37, 28, 18, 0.22);
        --accent: #8b2e1d;
        --accent-strong: #b2412c;
        --accent-soft: rgba(139, 46, 29, 0.09);
        --navy: #203248;
        --navy-soft: rgba(32, 50, 72, 0.08);
        --gold: #b68b4c;
        --gold-soft: rgba(182, 139, 76, 0.14);
        --bull: #0f6a45;
        --bull-soft: rgba(15, 106, 69, 0.12);
        --bear: #8e2f2f;
        --bear-soft: rgba(142, 47, 47, 0.12);
        --neutral: #42566a;
        --neutral-soft: rgba(66, 86, 106, 0.12);
        --shadow-sm: 0 10px 30px rgba(27, 22, 16, 0.05);
        --shadow-md: 0 18px 50px rgba(27, 22, 16, 0.08);
        --shadow-lg: 0 28px 70px rgba(27, 22, 16, 0.12);
        --radius-sm: 12px;
        --radius-md: 20px;
        --radius-lg: 28px;
      }

      *, *::before, *::after { box-sizing: border-box; }

      html { scroll-behavior: smooth; }

      body {
        margin: 0;
        font-family: "Noto Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif;
        font-size: 15px;
        line-height: 1.72;
        color: var(--ink);
        background:
          radial-gradient(circle at top left, rgba(182, 139, 76, 0.12), transparent 26%),
          radial-gradient(circle at top right, rgba(32, 50, 72, 0.12), transparent 30%),
          linear-gradient(180deg, #ede7dc 0%, var(--page-bg) 26%, #f5f1ea 100%);
        -webkit-font-smoothing: antialiased;
      }

      body::before {
        content: "";
        position: fixed;
        inset: 0;
        pointer-events: none;
        opacity: 0.35;
        background-image:
          linear-gradient(rgba(22,20,17,0.025) 1px, transparent 1px),
          linear-gradient(90deg, rgba(22,20,17,0.02) 1px, transparent 1px);
        background-size: 24px 24px;
        mask-image: linear-gradient(180deg, rgba(0,0,0,0.75), transparent 92%);
      }

      a { color: inherit; }

      .page {
        max-width: 1160px;
        margin: 0 auto;
        padding: 32px 20px 88px;
        position: relative;
      }

      .hero {
        position: relative;
        overflow: hidden;
        background:
          linear-gradient(135deg, rgba(32, 50, 72, 0.96), rgba(23, 30, 43, 0.96)),
          linear-gradient(180deg, rgba(182, 139, 76, 0.16), transparent);
        color: #f6f1e8;
        border-radius: 32px;
        box-shadow: var(--shadow-lg);
        padding: 34px 34px 28px;
        margin-bottom: 22px;
      }

      .hero::before,
      .hero::after {
        content: "";
        position: absolute;
        border-radius: 50%;
        pointer-events: none;
      }

      .hero::before {
        width: 320px;
        height: 320px;
        right: -110px;
        top: -120px;
        background: radial-gradient(circle, rgba(182, 139, 76, 0.26), transparent 68%);
      }

      .hero::after {
        width: 220px;
        height: 220px;
        left: -70px;
        bottom: -120px;
        background: radial-gradient(circle, rgba(255, 255, 255, 0.08), transparent 70%);
      }

      .hero-top {
        position: relative;
        z-index: 1;
        display: flex;
        align-items: flex-start;
        justify-content: space-between;
        gap: 24px;
      }

      .hero-kicker {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        padding: 7px 14px;
        margin-bottom: 16px;
        border-radius: 999px;
        background: rgba(255, 255, 255, 0.08);
        border: 1px solid rgba(255, 255, 255, 0.14);
        font-size: 11px;
        letter-spacing: 0.14em;
        text-transform: uppercase;
        color: rgba(246, 241, 232, 0.86);
      }

      .hero-kicker::before {
        content: "";
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background: linear-gradient(180deg, #f3d39a 0%, #bd8c49 100%);
        box-shadow: 0 0 0 4px rgba(243, 211, 154, 0.12);
      }

      .hero h1 {
        margin: 0;
        max-width: 700px;
        font-family: "Noto Serif SC", serif;
        font-size: 38px;
        line-height: 1.18;
        letter-spacing: -0.02em;
      }

      .hero-subtitle {
        max-width: 720px;
        margin: 16px 0 0;
        font-size: 15px;
        line-height: 1.85;
        color: rgba(246, 241, 232, 0.78);
      }

      .hero-side {
        width: min(280px, 100%);
        padding: 18px;
        border-radius: 22px;
        background: rgba(255, 255, 255, 0.08);
        border: 1px solid rgba(255, 255, 255, 0.12);
        box-shadow: inset 0 1px 0 rgba(255,255,255,0.06);
        backdrop-filter: blur(6px);
      }

      .hero-side-label {
        font-size: 11px;
        letter-spacing: 0.12em;
        text-transform: uppercase;
        color: rgba(246, 241, 232, 0.65);
      }

      .hero-side-value {
        margin-top: 8px;
        font-family: "Noto Serif SC", serif;
        font-size: 18px;
        line-height: 1.4;
        color: #fff8ef;
      }

      .hero-meta {
        position: relative;
        z-index: 1;
        display: flex;
        flex-wrap: wrap;
        gap: 10px;
        margin-top: 22px;
      }

      .hero-meta span {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        padding: 9px 14px;
        border-radius: 999px;
        font-size: 12px;
        color: rgba(246, 241, 232, 0.88);
        background: rgba(255,255,255,0.06);
        border: 1px solid rgba(255,255,255,0.12);
      }

      .hero-actions {
        position: relative;
        z-index: 1;
        margin-top: 20px;
        display: flex;
        gap: 12px;
        flex-wrap: wrap;
      }

      .download-btn,
      .jump-btn {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        text-decoration: none;
        padding: 11px 16px;
        border-radius: 999px;
        font-size: 13px;
        font-weight: 600;
        transition: transform 0.18s ease, background 0.18s ease, border-color 0.18s ease;
      }

      .download-btn {
        color: #1f1a16;
        background: linear-gradient(180deg, #f4deba 0%, #e4c18b 100%);
        border: 1px solid rgba(255,255,255,0.18);
        box-shadow: 0 8px 18px rgba(16, 12, 8, 0.18);
      }

      .jump-btn {
        color: rgba(246, 241, 232, 0.92);
        background: rgba(255,255,255,0.04);
        border: 1px solid rgba(255,255,255,0.14);
      }

      .download-btn:hover,
      .jump-btn:hover {
        transform: translateY(-1px);
      }

      .section {
        position: relative;
        background: rgba(251, 248, 243, 0.88);
        border: 1px solid var(--line);
        border-radius: 28px;
        box-shadow: var(--shadow-md);
        padding: 26px 26px 28px;
        margin-bottom: 18px;
        overflow: hidden;
      }

      .section::before {
        content: "";
        position: absolute;
        inset: 0 auto auto 0;
        width: 100%;
        height: 1px;
        background: linear-gradient(90deg, transparent, rgba(182,139,76,0.45), transparent);
      }

      .section-head {
        display: flex;
        align-items: flex-end;
        justify-content: space-between;
        gap: 16px;
        margin-bottom: 18px;
        padding-bottom: 12px;
        border-bottom: 1px solid var(--line);
      }

      .section-eyebrow {
        display: block;
        margin-bottom: 5px;
        font-size: 11px;
        font-weight: 700;
        letter-spacing: 0.12em;
        text-transform: uppercase;
        color: var(--accent);
      }

      .section-title {
        margin: 0;
        font-family: "Noto Serif SC", serif;
        font-size: 24px;
        line-height: 1.22;
        color: var(--ink);
      }

      .section-note {
        max-width: 340px;
        font-size: 13px;
        line-height: 1.7;
        color: var(--ink-muted);
        text-align: right;
      }

      .lead-grid {
        display: grid;
        grid-template-columns: minmax(0, 1.35fr) minmax(280px, 0.9fr);
        gap: 16px;
      }

      .lead-card,
      .lead-side {
        border-radius: 24px;
        padding: 22px;
        background: linear-gradient(180deg, rgba(255,255,255,0.72), rgba(245, 240, 232, 0.92));
        border: 1px solid rgba(37, 28, 18, 0.08);
      }

      .lead-card p {
        margin: 0;
        font-family: "Noto Serif SC", serif;
        font-size: 20px;
        line-height: 1.8;
        color: var(--ink);
      }

      .lead-side-title {
        font-size: 11px;
        font-weight: 700;
        letter-spacing: 0.12em;
        text-transform: uppercase;
        color: var(--accent);
      }

      .lead-side-body {
        margin-top: 10px;
        font-size: 14px;
        color: var(--ink-soft);
      }

      .pulse-grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 14px;
      }

      .pulse-card {
        position: relative;
        min-height: 180px;
        padding: 18px 18px 16px;
        border-radius: 22px;
        background: linear-gradient(180deg, rgba(255,255,255,0.82), rgba(244, 239, 231, 0.94));
        border: 1px solid rgba(37, 28, 18, 0.08);
        box-shadow: var(--shadow-sm);
      }

      .pulse-card::after {
        content: "";
        position: absolute;
        left: 18px;
        top: 18px;
        width: 38px;
        height: 2px;
        background: linear-gradient(90deg, var(--accent), transparent);
      }

      .pulse-card h3 {
        margin: 18px 0 8px;
        font-size: 16px;
        line-height: 1.4;
      }

      .pulse-card p {
        margin: 0;
        font-size: 14px;
        color: var(--ink-soft);
      }

      .pulse-meta {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        margin-top: 16px;
        font-size: 12px;
        color: var(--ink-muted);
      }

      .spotlight-grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 16px;
      }

      .spotlight-card {
        position: relative;
        overflow: hidden;
        padding: 22px 22px 20px;
        border-radius: 24px;
        border: 1px solid rgba(37, 28, 18, 0.09);
        background:
          linear-gradient(180deg, rgba(255,255,255,0.82), rgba(244, 239, 231, 0.96)),
          linear-gradient(120deg, rgba(182,139,76,0.08), transparent 55%);
        box-shadow: var(--shadow-sm);
      }

      .spotlight-card::before {
        content: "";
        position: absolute;
        inset: 0 0 auto 0;
        height: 4px;
        background: linear-gradient(90deg, var(--accent), var(--gold));
      }

      .spotlight-top {
        display: flex;
        align-items: flex-start;
        justify-content: space-between;
        gap: 14px;
        margin-bottom: 14px;
      }

      .spotlight-eyebrow {
        font-size: 12px;
        color: var(--ink-muted);
      }

      .spotlight-name {
        margin-top: 6px;
        font-family: "Noto Serif SC", serif;
        font-size: 22px;
        line-height: 1.3;
      }

      .spotlight-view {
        margin: 0 0 14px;
        font-size: 16px;
        line-height: 1.78;
        color: var(--ink);
      }

      .spotlight-block {
        padding-top: 10px;
        margin-top: 10px;
        border-top: 1px dashed rgba(37, 28, 18, 0.12);
      }

      .spotlight-label {
        display: inline-block;
        margin-bottom: 4px;
        font-size: 11px;
        font-weight: 700;
        letter-spacing: 0.1em;
        text-transform: uppercase;
        color: var(--accent);
      }

      .spotlight-text {
        font-size: 14px;
        color: var(--ink-soft);
      }

      .nav-wrap {
        display: flex;
        flex-wrap: wrap;
        gap: 10px;
      }

      .nav-wrap a {
        text-decoration: none;
        padding: 8px 14px;
        border-radius: 999px;
        border: 1px solid rgba(37, 28, 18, 0.09);
        background: rgba(255,255,255,0.72);
        font-size: 13px;
        color: var(--ink-soft);
        transition: transform 0.16s ease, border-color 0.16s ease, color 0.16s ease;
      }

      .nav-wrap a:hover {
        transform: translateY(-1px);
        color: var(--accent);
        border-color: rgba(139, 46, 29, 0.22);
      }

      .dossier-list {
        display: flex;
        flex-direction: column;
        gap: 14px;
      }

      details.dossier {
        background: linear-gradient(180deg, rgba(255,255,255,0.84), rgba(245, 240, 232, 0.98));
        border: 1px solid rgba(37, 28, 18, 0.08);
        border-radius: 24px;
        box-shadow: var(--shadow-sm);
        overflow: hidden;
      }

      details.dossier[open] {
        box-shadow: var(--shadow-md);
      }

      details.dossier summary {
        list-style: none;
        cursor: pointer;
        display: grid;
        grid-template-columns: minmax(0, 1.2fr) minmax(260px, 0.9fr) auto;
        gap: 18px;
        align-items: start;
        padding: 20px 22px;
      }

      details.dossier summary::-webkit-details-marker { display: none; }

      .dossier-left {
        min-width: 0;
      }

      .dossier-name {
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: 8px 10px;
        margin-bottom: 10px;
      }

      .dossier-name strong {
        font-family: "Noto Serif SC", serif;
        font-size: 24px;
        line-height: 1.25;
      }

      .scene-chip,
      .type-chip {
        display: inline-flex;
        align-items: center;
        padding: 5px 10px;
        border-radius: 999px;
        font-size: 11px;
        color: var(--ink-soft);
        background: rgba(32, 50, 72, 0.06);
        border: 1px solid rgba(32, 50, 72, 0.08);
      }

      .dossier-summary {
        font-size: 15px;
        line-height: 1.75;
        color: var(--ink);
      }

      .dossier-quick {
        display: grid;
        gap: 8px;
        padding: 2px 0;
      }

      .quick-row {
        display: grid;
        grid-template-columns: 72px minmax(0, 1fr);
        gap: 10px;
        font-size: 13px;
        line-height: 1.65;
      }

      .quick-label {
        color: var(--ink-muted);
      }

      .quick-value {
        color: var(--ink-soft);
      }

      .summary-right {
        display: flex;
        align-items: center;
        gap: 12px;
      }

      .toggle-icon {
        width: 34px;
        height: 34px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        border-radius: 50%;
        border: 1px solid rgba(37, 28, 18, 0.1);
        background: rgba(255,255,255,0.82);
        color: var(--accent);
        transition: transform 0.2s ease, background 0.2s ease;
        flex-shrink: 0;
      }

      .toggle-icon svg {
        width: 14px;
        height: 14px;
        transition: transform 0.2s ease;
      }

      details.dossier[open] .toggle-icon svg {
        transform: rotate(180deg);
      }

      .stance {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        min-width: 52px;
        padding: 6px 10px;
        border-radius: 999px;
        font-size: 11px;
        font-weight: 700;
        letter-spacing: 0.04em;
      }

      .stance-bull {
        color: var(--bull);
        background: var(--bull-soft);
        border: 1px solid rgba(15,106,69,0.16);
      }

      .stance-bear {
        color: var(--bear);
        background: var(--bear-soft);
        border: 1px solid rgba(142,47,47,0.14);
      }

      .stance-neutral {
        color: var(--neutral);
        background: var(--neutral-soft);
        border: 1px solid rgba(66,86,106,0.14);
      }

      .detail-body {
        padding: 0 22px 22px;
        border-top: 1px solid rgba(37, 28, 18, 0.08);
      }

      .detail-grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 14px;
        padding-top: 18px;
      }

      .detail-card {
        padding: 16px 16px 14px;
        border-radius: 18px;
        background: rgba(255,255,255,0.72);
        border: 1px solid rgba(37, 28, 18, 0.07);
      }

      .detail-card.wide {
        grid-column: 1 / -1;
      }

      .field-label {
        display: inline-block;
        margin-bottom: 6px;
        font-size: 11px;
        font-weight: 700;
        letter-spacing: 0.1em;
        text-transform: uppercase;
        color: var(--accent);
      }

      .field-value {
        font-size: 14px;
        color: var(--ink-soft);
        line-height: 1.72;
      }

      .consensus-grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 16px;
      }

      .consensus-card {
        border-radius: 22px;
        padding: 20px;
        background: linear-gradient(180deg, rgba(255,255,255,0.78), rgba(244,239,231,0.94));
        border: 1px solid rgba(37, 28, 18, 0.08);
      }

      .consensus-card h3 {
        margin: 0 0 8px;
        font-family: "Noto Serif SC", serif;
        font-size: 22px;
      }

      .consensus-card p {
        margin: 0;
        color: var(--ink-soft);
      }

      .disclaimer {
        margin-top: 18px;
        padding-top: 16px;
        border-top: 1px solid var(--line);
        font-size: 12px;
        color: var(--ink-muted);
        text-align: center;
      }

      @media (max-width: 980px) {
        .page { padding: 24px 16px 72px; }
        .lead-grid,
        .pulse-grid,
        .spotlight-grid,
        .consensus-grid,
        .detail-grid {
          grid-template-columns: 1fr;
        }
        details.dossier summary {
          grid-template-columns: 1fr;
        }
        .section-head {
          align-items: flex-start;
          flex-direction: column;
        }
        .section-note { text-align: left; }
      }

      @media (max-width: 720px) {
        .hero {
          padding: 24px 20px 22px;
          border-radius: 26px;
        }
        .hero-top {
          flex-direction: column;
        }
        .hero h1 {
          font-size: 30px;
        }
        .hero-side {
          width: 100%;
        }
        .hero-meta {
          gap: 8px;
        }
        .hero-meta span {
          width: 100%;
          justify-content: space-between;
        }
        .section {
          padding: 22px 18px 22px;
          border-radius: 24px;
        }
        .section-title {
          font-size: 22px;
        }
        .lead-card p {
          font-size: 18px;
        }
        .spotlight-name {
          font-size: 20px;
        }
        .dossier-name strong {
          font-size: 22px;
        }
        .quick-row {
          grid-template-columns: 1fr;
          gap: 2px;
        }
        .detail-body {
          padding: 0 18px 18px;
        }
      }
    </style>
  </head>
  <body>
    <main class="page">
      <section class="hero" id="top">
        <div class="hero-top">
          <div>
            <div class="hero-kicker">Live Intelligence Digest</div>
            <h1>昨日财经大V直播日报｜{{date}}</h1>
            <p class="hero-subtitle">
              围绕昨日盘前、盘中、盘后与晚间直播内容，提炼最值得先看的市场脉络、焦点观点与人物明细。
            </p>
          </div>
          <aside class="hero-side">
            <div class="hero-side-label">编者导语</div>
            <div class="hero-side-value">{{one_line_summary}}</div>
          </aside>
        </div>

        <div class="hero-meta">
          <span>更新时间：{{generated_at}}</span>
          <span>样本：{{summary_count}} 条</span>
          <span>失败：{{failed_count}}</span>
          <span>处理中：{{processing_count}}</span>
          <span>排队：{{queued_count}}</span>
          <span>{{status_hint}}</span>
        </div>

        <div class="hero-actions">
          <a class="download-btn" href="#" onclick="downloadCurrentHtml(event)">
            <svg width="14" height="14" viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M7 1v8M4 6l3 3 3-3M1 10v1.5A1.5 1.5 0 0 0 2.5 13h9A1.5 1.5 0 0 0 13 11.5V10"/>
            </svg>
            下载 HTML
          </a>
          <a class="jump-btn" href="#spotlight">先看焦点观点</a>
          <a class="jump-btn" href="#dossiers">查看大V明细</a>
        </div>
      </section>

      <section class="section" id="lead">
        <div class="section-head">
          <div>
            <span class="section-eyebrow">Opening Note</span>
            <h2 class="section-title">先看市场主线，再看人物分歧</h2>
          </div>
          <div class="section-note">用更像专题稿的方式组织内容，首屏先给出主线、摘要和焦点，而不是字段堆叠。</div>
        </div>
        <div class="lead-grid">
          <article class="lead-card">
            <p>{{one_line_summary}}</p>
          </article>
          <aside class="lead-side">
            <div class="lead-side-title">状态提示</div>
            <div class="lead-side-body">{{status_hint}}</div>
          </aside>
        </div>
      </section>

      <section class="section" id="pulse">
        <div class="section-head">
          <div>
            <span class="section-eyebrow">Market Pulse</span>
            <h2 class="section-title">市场脉络</h2>
          </div>
          <div class="section-note">建议用 3 到 5 张短卡提炼市场主线、交易偏好、关注赛道与当前分歧。</div>
        </div>
        <div class="pulse-grid">
          {{pulse_cards}}
        </div>
      </section>

      <section class="section" id="spotlight">
        <div class="section-head">
          <div>
            <span class="section-eyebrow">Spotlight</span>
            <h2 class="section-title">焦点观点</h2>
          </div>
          <div class="section-note">优先展示信息最完整、最值得先读的 2 到 4 条观点卡。</div>
        </div>
        <div class="spotlight-grid">
          {{top_highlight_cards}}
        </div>
      </section>

      <section class="section" id="quick-nav">
        <div class="section-head">
          <div>
            <span class="section-eyebrow">Navigation</span>
            <h2 class="section-title">快速定位</h2>
          </div>
          <div class="section-note">导航只保留一层主阅读结构，避免重复展开同一批内容。</div>
        </div>
        <nav class="nav-wrap">
          {{topic_anchor_links}}
          {{influencer_anchor_links}}
        </nav>
      </section>

      <section class="section" id="dossiers">
        <div class="section-head">
          <div>
            <span class="section-eyebrow">Dossiers</span>
            <h2 class="section-title">大V直播明细</h2>
          </div>
          <div class="section-note">未展开状态先给人物摘要，展开后再查看逻辑、关注方向、操作提示与价位细节。</div>
        </div>
        <div class="dossier-list">
          {{detail_cards}}
        </div>
      </section>

      <section class="section" id="consensus">
        <div class="section-head">
          <div>
            <span class="section-eyebrow">Consensus</span>
            <h2 class="section-title">共识与分歧</h2>
          </div>
          <div class="section-note">只有在确有价值时输出，不机械制造“共识”。</div>
        </div>
        <div class="consensus-grid">
          <article class="consensus-card">
            <h3>共识点</h3>
            <p>{{consensus}}</p>
          </article>
          <article class="consensus-card">
            <h3>分歧点</h3>
            <p>{{differences}}</p>
          </article>
        </div>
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

`{{pulse_cards}}` 按下面骨架生成，建议控制在 3 到 5 张：

```html
<article class="pulse-card">
  <h3>{{pulse_title}}</h3>
  <p>{{pulse_body}}</p>
  <div class="pulse-meta">{{pulse_meta}}</div>
</article>
```

`{{top_highlight_cards}}` 按下面骨架生成，突出“结论 → 依据 → 操作提示”的阅读顺序：

```html
<article class="spotlight-card">
  <div class="spotlight-top">
    <div>
      <div class="spotlight-eyebrow">{{source_scene}}｜{{content_type}}</div>
      <div class="spotlight-name">{{influencer_name}}</div>
    </div>
    <span class="stance stance-bull">看多</span>
    <!-- 根据 market_stance 选 stance-bull / stance-bear / stance-neutral -->
  </div>

  <p class="spotlight-view">{{core_view}}</p>

  <div class="spotlight-block">
    <span class="spotlight-label">逻辑依据</span>
    <div class="spotlight-text">{{core_logic}}</div>
  </div>

  <div class="spotlight-block">
    <span class="spotlight-label">操作提示</span>
    <div class="spotlight-text">{{suggestion_or_none}}</div>
  </div>

  <div class="spotlight-block">
    <span class="spotlight-label">关键价位</span>
    <div class="spotlight-text">{{price_ref_or_none}}</div>
  </div>
</article>
```

`{{detail_cards}}` 按下面骨架生成，每张卡片在未展开时就必须具备摘要价值：

```html
<details class="dossier" id="{{anchor_id}}">
  <summary>
    <div class="dossier-left">
      <div class="dossier-name">
        <strong>{{influencer_name}}</strong>
        <span class="scene-chip">{{source_scene}}</span>
        <span class="type-chip">{{content_type}}</span>
      </div>
      <div class="dossier-summary">{{core_view}}</div>
    </div>

    <div class="dossier-quick">
      <div class="quick-row">
        <span class="quick-label">逻辑</span>
        <span class="quick-value">{{core_logic}}</span>
      </div>
      <div class="quick-row">
        <span class="quick-label">操作</span>
        <span class="quick-value">{{suggestion_or_none}}</span>
      </div>
    </div>

    <div class="summary-right">
      <span class="stance stance-bull">看多</span>
      <!-- 根据 market_stance 选 stance-bull / stance-bear / stance-neutral -->
      <span class="toggle-icon">
        <svg viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M2 4l4 4 4-4"/>
        </svg>
      </span>
    </div>
  </summary>

  <div class="detail-body">
    <div class="detail-grid">
      <div class="detail-card wide">
        <div class="field-label">核心观点</div>
        <div class="field-value">{{core_view}}</div>
      </div>
      <div class="detail-card">
        <div class="field-label">逻辑依据</div>
        <div class="field-value">{{core_logic}}</div>
      </div>
      <div class="detail-card">
        <div class="field-label">关注方向</div>
        <div class="field-value">{{bullish_sectors_or_stocks}}</div>
      </div>
      <div class="detail-card">
        <div class="field-label">操作提示</div>
        <div class="field-value">{{suggestion_or_none}}</div>
      </div>
      <div class="detail-card">
        <div class="field-label">关键价位</div>
        <div class="field-value">{{price_ref_or_none}}</div>
      </div>
    </div>
  </div>
</details>
```

## 排版细节

- Markdown 默认按“导语 → 市场脉络 → 焦点观点 → 大V明细 → 共识与分歧”的顺序组织，不再让大表格成为主视觉。
- HTML 首屏必须先看到标题、导语、样本信息和市场脉络，不要把大V明细直接顶到最前。
- 焦点观点卡优先突出结论，其次才是逻辑与操作提示，避免把所有字段做成均质信息块。
- 大V明细卡在收起状态下也要能读出“人物是谁、当前怎么看、为什么这么看”，不能只剩名字和箭头。
- 页面必须保留“下载 HTML”按钮、响应式布局和 `market_stance` 的三态标签语义。
- 样本量很小时，收紧市场脉络卡数量和焦点观点卡数量，优先保证信息完整与节奏紧凑。
- 所有异常状态只允许出现在头部摘要区或导语侧栏，不单列“失败项明细”或“数据缺口”章节。
