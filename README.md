
<!DOCTYPE html>
<html lang="ar" dir="rtl" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>رُشد الأكاديمية | مبادئ المحاسبة المالية I — العينة المجانية</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #f5f5f7;
      --bg-elevated: #ffffff;
      --bg-subtle: #fbfbfd;
      --bg-muted: #ededf0;
      --bg-glass: rgba(255, 255, 255, 0.86);
      --text: #1d1d1f;
      --text-secondary: #424245;
      --text-muted: #6e6e73;
      --border: rgba(0, 0, 0, 0.08);
      --border-strong: rgba(0, 0, 0, 0.14);
      --accent: #0071e3;
      --accent-hover: #0077ed;
      --accent-soft: rgba(0, 113, 227, 0.09);
      --green: #1d8f46;
      --green-dot: #34c759;
      --green-soft: rgba(52, 199, 89, 0.12);
      --red: #d70015;
      --red-soft: rgba(215, 0, 21, 0.08);
      --amber: #b25e00;
      --amber-soft: rgba(255, 159, 10, 0.13);
      --shadow-sm: 0 2px 10px rgba(0, 0, 0, 0.04);
      --shadow-md: 0 8px 30px rgba(0, 0, 0, 0.06);
      --shadow-lg: 0 22px 60px rgba(0, 0, 0, 0.14);
      --radius-sm: 12px;
      --radius-md: 18px;
      --radius-lg: 24px;
      --radius-pill: 999px;
      --svg-bg: #fbfbfd;
      --svg-node: #ffffff;
      --svg-stroke: #d2d2d7;
      --svg-accent-fill: #eaf3ff;
      --svg-accent-stroke: #0071e3;
      --svg-green-fill: #eaf8ee;
      --svg-green-stroke: #248a3d;
      --svg-amber-fill: #fff6e6;
      --svg-amber-stroke: #b25e00;
      --svg-red-fill: #ffecee;
      --svg-red-stroke: #d70015;
    }

    [data-theme="dark"] {
      --bg: #000000;
      --bg-elevated: #141416;
      --bg-subtle: #1c1c1e;
      --bg-muted: #242428;
      --bg-glass: rgba(20, 20, 22, 0.88);
      --text: #f5f5f7;
      --text-secondary: #d1d1d6;
      --text-muted: #98989d;
      --border: rgba(255, 255, 255, 0.1);
      --border-strong: rgba(255, 255, 255, 0.18);
      --accent: #0a84ff;
      --accent-hover: #409cff;
      --accent-soft: rgba(10, 132, 255, 0.16);
      --green: #30d158;
      --green-dot: #30d158;
      --green-soft: rgba(48, 209, 88, 0.15);
      --red: #ff453a;
      --red-soft: rgba(255, 69, 58, 0.15);
      --amber: #ff9f0a;
      --amber-soft: rgba(255, 159, 10, 0.16);
      --shadow-sm: 0 2px 12px rgba(0, 0, 0, 0.35);
      --shadow-md: 0 10px 30px rgba(0, 0, 0, 0.45);
      --shadow-lg: 0 24px 64px rgba(0, 0, 0, 0.72);
      --svg-bg: #121214;
      --svg-node: #1c1c1f;
      --svg-stroke: #3a3a3c;
      --svg-accent-fill: #0f243d;
      --svg-accent-stroke: #0a84ff;
      --svg-green-fill: #0f2a1a;
      --svg-green-stroke: #30d158;
      --svg-amber-fill: #2f210b;
      --svg-amber-stroke: #ff9f0a;
      --svg-red-fill: #331315;
      --svg-red-stroke: #ff453a;
    }

    *, *::before, *::after { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: "IBM Plex Sans Arabic", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.85;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    a { color: inherit; text-decoration: none; }
    button { font-family: inherit; cursor: pointer; }

    /* Top Announcement Bar */
    .top-strip {
      background: var(--bg-subtle);
      border-bottom: 1px solid var(--border);
      padding: 9px 16px;
      text-align: center;
      font-size: 0.84rem;
      color: var(--text-secondary);
    }
    .top-strip strong { color: var(--text); font-weight: 600; }
    .top-strip-btn {
      background: none;
      border: none;
      padding: 0;
      color: var(--accent);
      font-weight: 600;
      font-size: 0.84rem;
      margin-right: 8px;
      white-space: nowrap;
    }
    .top-strip-btn:hover { text-decoration: underline; }

    /* Sticky Frosted Glass Header */
    .site-header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--bg-glass);
      backdrop-filter: saturate(180%) blur(20px);
      -webkit-backdrop-filter: saturate(180%) blur(20px);
      border-bottom: 1px solid var(--border);
    }
    .header-inner {
      max-width: 1120px;
      margin: 0 auto;
      padding: 11px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      flex-shrink: 0;
      background: none;
      border: none;
      padding: 0;
      text-align: right;
    }
    .brand-icon { width: 40px; height: 40px; border-radius: 11px; display: block; box-shadow: var(--shadow-sm); }
    .brand-text { display: flex; flex-direction: column; line-height: 1.15; }
    .brand-ar { font-size: 1.12rem; font-weight: 700; color: var(--text); letter-spacing: -0.01em; }
    .brand-en { font-size: 0.64rem; font-weight: 600; letter-spacing: 0.14em; color: var(--text-muted); text-transform: uppercase; }
    .nav-links { display: flex; align-items: center; gap: 4px; overflow-x: auto; scrollbar-width: none; }
    .nav-links::-webkit-scrollbar { display: none; }
    .nav-link {
      padding: 7px 13px; border-radius: var(--radius-pill); border: none; background: transparent;
      font-size: 0.85rem; font-weight: 500; color: var(--text-secondary); white-space: nowrap;
      transition: background 0.2s, color 0.2s;
    }
    .nav-link:hover { background: var(--bg-muted); color: var(--text); }
    .nav-link.active { background: var(--text); color: var(--bg); font-weight: 600; }
    .header-actions { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
    .icon-btn {
      height: 36px; padding: 0 14px; border-radius: var(--radius-pill); border: 1px solid var(--border);
      background: var(--bg-elevated); color: var(--text); display: inline-flex; align-items: center;
      gap: 6px; font-size: 0.83rem; font-weight: 500; transition: border-color 0.2s, background 0.2s;
    }
    .icon-btn:hover { border-color: var(--border-strong); background: var(--bg-muted); }
    .btn-dark-pill {
      height: 36px; padding: 0 16px; border-radius: var(--radius-pill); border: none;
      background: var(--text); color: var(--bg); font-size: 0.83rem; font-weight: 600;
      display: inline-flex; align-items: center; justify-content: center; white-space: nowrap;
    }
    .btn-dark-pill:hover { opacity: 0.88; }

    .mobile-nav-bar {
      display: none; border-top: 1px solid var(--border); padding: 8px 14px;
      gap: 6px; overflow-x: auto; scrollbar-width: none; background: var(--bg-glass);
    }
    .mobile-nav-bar::-webkit-scrollbar { display: none; }

    /* Main Container & Views */
    .container { max-width: 1060px; margin: 0 auto; padding: 0 20px; }
    .app-view { display: none; padding-top: 28px; padding-bottom: 42px; animation: viewFade 0.24s ease; }
    .app-view.active { display: block; }
    @keyframes viewFade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

    .view-bar {
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between;
      gap: 12px; margin-bottom: 22px; padding-bottom: 14px; border-bottom: 1px solid var(--border);
    }
    .back-btn {
      padding: 8px 16px; border-radius: var(--radius-pill); border: 1px solid var(--border-strong);
      background: var(--bg-elevated); color: var(--text); font-size: 0.85rem; font-weight: 600;
      display: inline-flex; align-items: center; gap: 6px;
    }
    .back-btn:hover { background: var(--bg-muted); border-color: var(--accent); }

    /* Hero */
    .hero { padding: 24px 0 30px; text-align: center; }
    .hero-logo-wrap { display: inline-flex; justify-content: center; margin-bottom: 16px; }
    .hero-logo { width: 68px; height: 68px; border-radius: 18px; box-shadow: var(--shadow-md); }
    .status-pill {
      display: inline-flex; align-items: center; gap: 8px; padding: 7px 16px;
      border-radius: var(--radius-pill); background: var(--bg-elevated); border: 1px solid var(--border);
      box-shadow: var(--shadow-sm); font-size: 0.83rem; font-weight: 500; color: var(--text-secondary); margin-bottom: 18px;
    }
    .status-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--green-dot); box-shadow: 0 0 0 4px var(--green-soft); }
    .hero h1 {
      margin: 0 auto 14px; max-width: 780px; font-size: clamp(2rem, 4.6vw, 3.2rem);
      font-weight: 700; line-height: 1.24; letter-spacing: -0.02em; color: var(--text);
    }
    .hero h1 span { color: var(--text-muted); display: block; font-weight: 600; margin-top: 4px; }
    .hero-desc { max-width: 660px; margin: 0 auto 26px; font-size: 1.02rem; color: var(--text-secondary); line-height: 1.85; }
    .hero-actions { display: flex; flex-wrap: wrap; justify-content: center; gap: 12px; margin-bottom: 32px; }
    .btn-primary {
      padding: 13px 28px; border-radius: var(--radius-pill); border: none; background: var(--accent);
      color: #ffffff; font-size: 0.95rem; font-weight: 600; display: inline-flex; align-items: center;
      justify-content: center; gap: 8px; box-shadow: 0 6px 20px rgba(0, 113, 227, 0.25);
      transition: background 0.2s, transform 0.15s;
    }
    .btn-primary:hover { background: var(--accent-hover); transform: translateY(-1px); }
    .btn-secondary {
      padding: 13px 26px; border-radius: var(--radius-pill); border: 1px solid var(--border-strong);
      background: var(--bg-elevated); color: var(--text); font-size: 0.95rem; font-weight: 600;
      display: inline-flex; align-items: center; justify-content: center; gap: 8px;
    }
    .btn-secondary:hover { background: var(--bg-muted); }

    /* Dashboard Grid */
    .dash-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-bottom: 28px; text-align: right; }
    .card {
      background: var(--bg-elevated); border: 1px solid var(--border);
      border-radius: var(--radius-lg); padding: 24px; box-shadow: var(--shadow-sm);
    }
    .card-label { font-size: 0.78rem; font-weight: 600; color: var(--text-muted); margin-bottom: 10px; display: flex; align-items: center; justify-content: space-between; }
    .countdown-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin: 14px 0 12px; }
    .cd-box { background: var(--bg); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 10px 6px; text-align: center; }
    .cd-num { font-size: 1.45rem; font-weight: 700; color: var(--text); line-height: 1.1; font-variant-numeric: tabular-nums; }
    .cd-lbl { font-size: 0.72rem; color: var(--text-muted); margin-top: 3px; }

    .readiness-wrap { display: flex; align-items: center; gap: 16px; margin-top: 8px; }
    .ring-wrap { position: relative; width: 84px; height: 84px; flex-shrink: 0; }
    .ring-wrap svg { width: 84px; height: 84px; transform: rotate(-90deg); }
    .ring-pct { position: absolute; inset: 0; display: flex; align-items: center; justify-content: center; font-size: 1.12rem; font-weight: 700; color: var(--text); }
    .readiness-stats { flex: 1; display: flex; flex-direction: column; gap: 6px; font-size: 0.84rem; color: var(--text-secondary); }
    .stat-row { display: flex; justify-content: space-between; align-items: center; }
    .stat-row strong { color: var(--text); }

    .exam-list { list-style: none; padding: 0; margin: 8px 0 0; display: flex; flex-direction: column; gap: 8px; font-size: 0.85rem; color: var(--text-secondary); }
    .exam-list li { display: flex; align-items: flex-start; gap: 8px; line-height: 1.55; }
    .exam-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--accent); margin-top: 9px; flex-shrink: 0; }

    /* Section Headings */
    .section-block { margin-bottom: 34px; }
    .section-head { display: flex; flex-wrap: wrap; align-items: flex-end; justify-content: space-between; gap: 12px; margin-bottom: 18px; }
    .section-kicker { font-size: 0.8rem; font-weight: 600; color: var(--accent); margin-bottom: 4px; }
    .section-title { margin: 0; font-size: clamp(1.35rem, 2.6vw, 1.8rem); font-weight: 700; letter-spacing: -0.015em; color: var(--text); }
    .section-sub { margin: 6px 0 0; font-size: 0.92rem; color: var(--text-muted); max-width: 720px; }

    /* Chapters Grid */
    .chapters-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 12px; }
    .ch-card {
      background: var(--bg-elevated); border: 1px solid var(--border); border-radius: var(--radius-md);
      padding: 20px 16px; display: flex; flex-direction: column; justify-content: space-between;
      gap: 14px; text-align: right; width: 100%; transition: transform 0.2s, border-color 0.2s, box-shadow 0.2s;
    }
    .ch-card:hover { transform: translateY(-2px); }
    .ch-card.open { border-color: var(--accent); box-shadow: 0 8px 26px rgba(0, 113, 227, 0.12); }
    .ch-card.locked { background: var(--bg-subtle); border-style: dashed; border-color: var(--border-strong); }
    .ch-card-top { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
    .ch-badge { display: inline-flex; align-items: center; gap: 5px; padding: 4px 10px; border-radius: var(--radius-pill); font-size: 0.72rem; font-weight: 700; }
    .ch-badge.free { background: var(--green-soft); color: var(--green); }
    .ch-badge.lock { background: var(--bg-muted); color: var(--text-muted); }
    .lock-circle { width: 30px; height: 30px; border-radius: 50%; background: var(--bg-muted); color: var(--text-muted); display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
    .open-circle { width: 30px; height: 30px; border-radius: 50%; background: var(--accent-soft); color: var(--accent); display: flex; align-items: center; justify-content: center; flex-shrink: 0; font-weight: 700; font-size: 0.9rem; }
    .ch-title { font-size: 0.95rem; font-weight: 700; color: var(--text); line-height: 1.45; margin: 10px 0 0; }
    .ch-meta { font-size: 0.78rem; color: var(--text-muted); line-height: 1.5; }
    .ch-cta { font-size: 0.8rem; font-weight: 700; color: var(--accent); margin-top: 4px; }
    .ch-card.locked .ch-cta { color: var(--text-muted); font-weight: 600; }

    .modules-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
    .mod-card {
      background: var(--bg-elevated); border: 1px solid var(--border); border-radius: var(--radius-md);
      padding: 22px 20px; text-align: right; display: flex; flex-direction: column; justify-content: space-between;
      gap: 12px; width: 100%; transition: transform 0.2s, border-color 0.2s, box-shadow 0.2s;
    }
    .mod-card:hover { transform: translateY(-2px); border-color: var(--accent); box-shadow: var(--shadow-md); }
    .mod-title { margin: 8px 0 4px; font-size: 1.05rem; font-weight: 700; color: var(--text); }
    .mod-desc { margin: 0; font-size: 0.86rem; color: var(--text-secondary); line-height: 1.65; }

    /* Personal Use Honor Charter */
    .pledge-banner { background: var(--red-soft); border: 1px solid rgba(215, 0, 21, 0.24); border-radius: var(--radius-md); padding: 16px 20px; display: flex; align-items: flex-start; gap: 14px; }
    .pledge-icon { width: 34px; height: 34px; border-radius: 10px; background: var(--red); color: #ffffff; display: flex; align-items: center; justify-content: center; flex-shrink: 0; font-weight: 700; font-size: 1rem; }
    .pledge-banner h3 { margin: 0 0 4px; font-size: 0.95rem; color: var(--red); font-weight: 700; }
    .pledge-banner p { margin: 0; font-size: 0.86rem; color: var(--text-secondary); line-height: 1.7; }

    /* ================================================= */
    /* WORLD-CLASS LESSON STEPPER & SEPARATED LESSONS    */
    /* ================================================= */
    .lesson-stepper {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 8px;
      margin-bottom: 24px;
    }
    .lesson-tab {
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 12px 10px;
      text-align: right;
      display: flex;
      flex-direction: column;
      gap: 4px;
      transition: all 0.2s;
    }
    .lesson-tab:hover { border-color: var(--accent); }
    .lesson-tab.active {
      background: var(--text);
      border-color: var(--text);
      color: var(--bg);
      box-shadow: var(--shadow-md);
    }
    .lesson-tab.done:not(.active) { border-color: var(--green); }
    .lt-top { display: flex; align-items: center; justify-content: space-between; font-size: 0.72rem; font-weight: 700; opacity: 0.78; }
    .lt-check { color: var(--green); font-weight: 700; }
    .lesson-tab.active .lt-check { color: var(--green-dot); }
    .lt-name { font-size: 0.82rem; font-weight: 700; line-height: 1.35; }

    .lesson-stage { display: none; animation: viewFade 0.25s ease; }
    .lesson-stage.active { display: block; }

    .lesson-hero-card {
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 26px 28px;
      margin-bottom: 18px;
      box-shadow: var(--shadow-sm);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }
    .lesson-num {
      display: inline-block; padding: 4px 12px; border-radius: var(--radius-pill);
      background: var(--accent-soft); color: var(--accent); font-size: 0.78rem; font-weight: 700; margin-bottom: 8px;
    }
    .lesson-hero-card h2 { margin: 0 0 6px; font-size: 1.5rem; font-weight: 700; color: var(--text); }
    .lesson-slides { font-size: 0.85rem; color: var(--text-muted); margin: 0; }
    .complete-btn {
      padding: 10px 18px; border-radius: var(--radius-pill); border: 1px solid var(--border-strong);
      background: var(--bg-subtle); color: var(--text); font-size: 0.85rem; font-weight: 600;
      display: inline-flex; align-items: center; gap: 6px; transition: all 0.2s;
    }
    .complete-btn.is-done { background: var(--green-soft); border-color: var(--green); color: var(--green); }

    /* Concept Teaching Cards (Separated, Airy, Brilliant-Style) */
    .concept-card {
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 26px 28px;
      margin-bottom: 16px;
      box-shadow: var(--shadow-sm);
    }
    .concept-head {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 14px;
    }
    .concept-idx {
      width: 32px;
      height: 32px;
      border-radius: 10px;
      background: var(--accent-soft);
      color: var(--accent);
      font-weight: 700;
      font-size: 0.9rem;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }
    .concept-card h3 { margin: 0; font-size: 1.15rem; font-weight: 700; color: var(--text); }
    .concept-card p { margin: 0 0 12px; color: var(--text-secondary); font-size: 0.96rem; }
    .concept-card p:last-child { margin-bottom: 0; }
    .concept-card ul, .concept-card ol { margin: 0 0 14px; padding-right: 22px; color: var(--text-secondary); font-size: 0.95rem; }
    .concept-card li { margin-bottom: 8px; }
    .concept-card strong { color: var(--text); font-weight: 600; }

    .why-box {
      background: var(--accent-soft);
      border-right: 3px solid var(--accent);
      border-radius: var(--radius-sm);
      padding: 14px 18px;
      margin: 14px 0;
      font-size: 0.92rem;
      color: var(--text);
    }
    .why-box strong { color: var(--accent); display: block; margin-bottom: 4px; }

    .example-box {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 16px 18px;
      margin: 14px 0;
      font-size: 0.92rem;
      color: var(--text-secondary);
    }
    .example-box .ex-title {
      font-size: 0.84rem;
      font-weight: 700;
      color: var(--green);
      margin-bottom: 6px;
      display: block;
    }

    .info-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 12px; margin: 14px 0; }
    .info-box { background: var(--bg); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 16px; }
    .info-box h5 { margin: 0 0 6px; font-size: 0.95rem; font-weight: 700; color: var(--text); }
    .info-box p { margin: 0; font-size: 0.88rem; color: var(--text-secondary); line-height: 1.7; }
    .en-tag {
      display: inline-block; direction: ltr; font-size: 0.79rem; font-weight: 600;
      color: var(--accent); background: var(--accent-soft); padding: 1px 8px; border-radius: 6px; margin-right: 4px;
    }
    .formula-box {
      background: var(--bg); border: 1px solid var(--border-strong); border-radius: var(--radius-md);
      padding: 18px 20px; margin: 16px 0; text-align: center; font-size: 1.05rem; font-weight: 700; color: var(--text);
    }
    .formula-box small { display: block; margin-top: 6px; font-size: 0.84rem; font-weight: 400; color: var(--text-muted); }

    /* Tables */
    .table-wrap { width: 100%; overflow-x: auto; margin: 14px 0; border-radius: var(--radius-sm); border: 1px solid var(--border); }
    table.acad-table { width: 100%; border-collapse: collapse; font-size: 0.89rem; background: var(--bg-elevated); min-width: 480px; }
    table.acad-table th { background: var(--bg); color: var(--text); font-weight: 700; text-align: right; padding: 12px 14px; border-bottom: 1px solid var(--border); }
    table.acad-table td { padding: 11px 14px; border-bottom: 1px solid var(--border); color: var(--text-secondary); vertical-align: top; }
    table.acad-table tr:last-child td { border-bottom: none; }

    /* Inline Quick-Check Inside Every Lesson */
    .quick-check {
      background: var(--bg-elevated);
      border: 1px solid var(--accent);
      border-radius: var(--radius-lg);
      padding: 22px 24px;
      margin-bottom: 16px;
    }
    .qc-kicker { font-size: 0.78rem; font-weight: 700; color: var(--accent); margin-bottom: 6px; }
    .qc-stem { font-size: 0.98rem; font-weight: 700; color: var(--text); margin: 0 0 12px; }

    /* Deepening Panels & Maps */
    .depth-bar {
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 20px 24px;
      margin-bottom: 18px;
    }
    .depth-controls { display: flex; flex-wrap: wrap; gap: 10px; }
    .depth-btn {
      padding: 10px 18px; border-radius: var(--radius-pill); border: 1px solid var(--border-strong);
      background: var(--bg); color: var(--text); font-size: 0.86rem; font-weight: 600;
      display: inline-flex; align-items: center; gap: 8px; transition: all 0.2s;
    }
    .depth-btn:hover { border-color: var(--accent); color: var(--accent); }
    .depth-btn.active { background: var(--accent); border-color: var(--accent); color: #ffffff; }
    .depth-panel {
      display: none; margin-top: 16px; padding: 20px 22px; border-radius: var(--radius-md);
      background: var(--bg); border: 1px solid var(--border); animation: viewFade 0.22s ease;
    }
    .depth-panel.open { display: block; }
    .depth-panel h5 { margin: 0 0 10px; font-size: 0.98rem; font-weight: 700; color: var(--text); }
    .trap-box {
      margin-top: 14px; padding: 14px 16px; border-radius: var(--radius-sm);
      background: var(--amber-soft); border: 1px solid rgba(178, 94, 0, 0.25); font-size: 0.89rem; color: var(--text);
    }
    .trap-box strong { color: var(--amber); display: block; margin-bottom: 4px; }
    .svg-map-wrap {
      width: 100%; overflow-x: auto; background: var(--svg-bg); border: 1px solid var(--border);
      border-radius: var(--radius-sm); padding: 12px; margin-top: 10px;
    }
    .svg-map-wrap svg { width: 100%; height: auto; min-width: 560px; display: block; }

    .lesson-footer-nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 22px;
      padding-top: 18px;
      border-top: 1px solid var(--border);
    }

    /* Interactive Labs */
    .lab-card { background: var(--bg-elevated); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 26px; margin-bottom: 22px; box-shadow: var(--shadow-sm); }
    .sim-toolbar { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 10px; margin-bottom: 18px; }
    .step-pills { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 16px; }
    .step-pill { width: 34px; height: 34px; border-radius: 10px; border: 1px solid var(--border); background: var(--bg); color: var(--text-secondary); font-size: 0.84rem; font-weight: 700; }
    .step-pill.active { background: var(--accent); border-color: var(--accent); color: #ffffff; }
    .step-pill.visited { background: var(--accent-soft); color: var(--accent); border-color: transparent; }
    .sim-desc { background: var(--bg); border: 1px solid var(--border); border-radius: var(--radius-md); padding: 16px 18px; margin-bottom: 18px; }
    .sim-desc-title { font-weight: 700; font-size: 0.98rem; color: var(--text); margin-bottom: 4px; }
    .sim-desc-text { font-size: 0.91rem; color: var(--text-secondary); margin: 0 0 8px; }
    .sim-impact { font-size: 0.85rem; font-weight: 600; color: var(--accent); }
    .eq-balance-bar { display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; gap: 12px; background: var(--bg); border: 1px solid var(--border); border-radius: var(--radius-md); padding: 16px; margin-bottom: 16px; }
    .eq-side { text-align: center; }
    .eq-side-lbl { font-size: 0.8rem; color: var(--text-muted); font-weight: 600; }
    .eq-side-val { font-size: 1.55rem; font-weight: 700; color: var(--text); font-variant-numeric: tabular-nums; }
    .eq-sign { width: 38px; height: 38px; border-radius: 50%; background: var(--green-soft); color: var(--green); display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 1.2rem; }
    .eq-columns { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 10px; }
    .eq-col { background: var(--bg); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 12px; text-align: center; }
    .eq-col.changed { border-color: var(--accent); background: var(--accent-soft); }
    .eq-col-cat { font-size: 0.72rem; color: var(--text-muted); margin-bottom: 2px; }
    .eq-col-name { font-size: 0.86rem; font-weight: 700; color: var(--text); margin-bottom: 6px; }
    .eq-col-val { font-size: 1.05rem; font-weight: 700; color: var(--text); font-variant-numeric: tabular-nums; }
    .eq-col-delta { font-size: 0.78rem; font-weight: 700; margin-top: 3px; min-height: 18px; }
    .delta-pos { color: var(--green); }
    .delta-neg { color: var(--red); }

    /* Classifier & Terms */
    .clf-box { background: var(--bg); border: 1px solid var(--border); border-radius: var(--radius-md); padding: 22px; }
    .clf-account-name { font-size: 1.35rem; font-weight: 700; color: var(--text); margin-bottom: 6px; }
    .clf-hint { font-size: 0.88rem; color: var(--text-muted); margin-bottom: 18px; }
    .clf-group-title { font-size: 0.84rem; font-weight: 700; color: var(--text-secondary); margin: 12px 0 8px; }
    .choice-pills { display: flex; flex-wrap: wrap; gap: 8px; }
    .choice-pill { padding: 9px 15px; border-radius: var(--radius-pill); border: 1px solid var(--border-strong); background: var(--bg-elevated); color: var(--text); font-size: 0.86rem; font-weight: 600; }
    .choice-pill.selected { background: var(--accent); border-color: var(--accent); color: #ffffff; }
    .feedback-box { margin-top: 16px; padding: 14px 16px; border-radius: var(--radius-sm); font-size: 0.9rem; display: none; }
    .feedback-box.show { display: block; }
    .feedback-box.ok { background: var(--green-soft); color: var(--text); border: 1px solid var(--green); }
    .feedback-box.err { background: var(--red-soft); color: var(--text); border: 1px solid var(--red); }

    .segmented { display: inline-flex; background: var(--bg-muted); padding: 4px; border-radius: var(--radius-pill); gap: 4px; flex-wrap: wrap; }
    .seg-btn { padding: 8px 16px; border-radius: var(--radius-pill); border: none; background: transparent; color: var(--text-secondary); font-size: 0.85rem; font-weight: 600; }
    .seg-btn.active { background: var(--bg-elevated); color: var(--text); box-shadow: var(--shadow-sm); }
    .search-input { width: 100%; max-width: 340px; padding: 10px 16px; border-radius: var(--radius-pill); border: 1px solid var(--border-strong); background: var(--bg-elevated); color: var(--text); font-family: inherit; font-size: 0.9rem; outline: none; }
    .search-input:focus { border-color: var(--accent); }
    .speak-btn { padding: 5px 10px; border-radius: 8px; border: 1px solid var(--border); background: var(--bg); color: var(--text); font-size: 0.78rem; font-weight: 600; }
    .speak-btn:hover { border-color: var(--accent); color: var(--accent); }

    .fc-stage { max-width: 560px; margin: 18px auto 0; text-align: center; }
    .fc-card { background: var(--bg); border: 1px solid var(--border-strong); border-radius: var(--radius-lg); padding: 44px 28px; min-height: 220px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 12px; cursor: pointer; user-select: none; }
    .fc-card:hover { border-color: var(--accent); }
    .fc-badge { font-size: 0.78rem; color: var(--text-muted); font-weight: 600; }
    .fc-main { font-size: 1.55rem; font-weight: 700; color: var(--text); line-height: 1.4; }
    .fc-sub { font-size: 0.9rem; color: var(--text-muted); }
    .fc-controls { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-top: 16px; }
    .locked-strip { margin-top: 20px; padding: 18px 20px; border-radius: var(--radius-md); background: var(--bg); border: 1px dashed var(--border-strong); display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px; }
    .locked-strip p { margin: 0; font-size: 0.9rem; color: var(--text-secondary); }

    /* Question Bank (35 Questions) */
    .filter-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 18px; }
    .filter-pill { padding: 7px 14px; border-radius: var(--radius-pill); border: 1px solid var(--border); background: var(--bg-elevated); color: var(--text-secondary); font-size: 0.82rem; font-weight: 600; }
    .filter-pill.active { background: var(--text); color: var(--bg); border-color: var(--text); }
    .q-item { background: var(--bg-elevated); border: 1px solid var(--border); border-radius: var(--radius-md); padding: 20px 22px; margin-bottom: 14px; }
    .q-meta { display: flex; justify-content: space-between; align-items: center; font-size: 0.78rem; color: var(--text-muted); margin-bottom: 8px; }
    .q-stem { font-size: 0.99rem; font-weight: 700; color: var(--text); margin: 0 0 14px; line-height: 1.7; }
    .q-options { display: grid; grid-template-columns: repeat(2, 1fr); gap: 9px; }
    .q-opt { text-align: right; padding: 11px 14px; border-radius: var(--radius-sm); border: 1px solid var(--border-strong); background: var(--bg); color: var(--text); font-size: 0.89rem; font-weight: 500; transition: all 0.15s; }
    .q-opt:hover:not(:disabled) { border-color: var(--accent); }
    .q-opt.correct { background: var(--green-soft); border-color: var(--green); font-weight: 700; }
    .q-opt.wrong { background: var(--red-soft); border-color: var(--red); }
    .q-rationale { display: none; margin-top: 12px; padding: 12px 14px; border-radius: var(--radius-sm); background: var(--bg); border-right: 3px solid var(--accent); font-size: 0.87rem; color: var(--text-secondary); }
    .q-rationale.show { display: block; }

    /* Upgrade Section */
    .upgrade-card { background: var(--bg-elevated); border: 1px solid var(--border-strong); border-radius: var(--radius-lg); padding: 36px 32px; box-shadow: var(--shadow-md); display: grid; grid-template-columns: 1.3fr 0.9fr; gap: 28px; align-items: center; }
    .upgrade-list { list-style: none; padding: 0; margin: 16px 0 0; display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px 16px; font-size: 0.9rem; color: var(--text-secondary); }
    .upgrade-list li { display: flex; align-items: flex-start; gap: 8px; }
    .check-mark { color: var(--green); font-weight: 700; }
    .price-panel { background: var(--bg); border: 1px solid var(--border); border-radius: var(--radius-md); padding: 26px 22px; text-align: center; }
    .price-amount { font-size: 2.6rem; font-weight: 700; color: var(--text); line-height: 1.1; margin: 8px 0 4px; }
    .price-amount span { font-size: 1.05rem; font-weight: 600; color: var(--text-muted); }
    .price-note { font-size: 0.84rem; color: var(--text-muted); margin-bottom: 18px; }
    .contact-stack { display: flex; flex-direction: column; gap: 10px; }
    .contact-stack a, .contact-stack button { width: 100%; justify-content: center; }
    .coordinator-box { margin-top: 14px; padding: 13px 14px; border-radius: var(--radius-sm); background: var(--bg-elevated); border: 1px solid var(--border); text-align: right; font-size: 0.84rem; color: var(--text-secondary); line-height: 1.65; }
    .coordinator-box strong { color: var(--text); display: block; margin-bottom: 3px; }

    /* Modal & Toast */
    .modal-overlay { position: fixed; inset: 0; z-index: 200; background: rgba(0, 0, 0, 0.52); backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px); display: none; align-items: center; justify-content: center; padding: 20px; }
    .modal-overlay.open { display: flex; }
    .modal-box { background: var(--bg-elevated); border: 1px solid var(--border-strong); border-radius: var(--radius-lg); max-width: 460px; width: 100%; padding: 28px 26px; box-shadow: var(--shadow-lg); text-align: center; animation: viewFade 0.2s ease; }
    .modal-lock-badge { width: 54px; height: 54px; border-radius: 16px; background: var(--bg-muted); color: var(--text); display: inline-flex; align-items: center; justify-content: center; margin-bottom: 14px; }
    .modal-box h3 { margin: 0 0 8px; font-size: 1.2rem; font-weight: 700; color: var(--text); }
    .modal-box p { margin: 0 0 18px; font-size: 0.91rem; color: var(--text-secondary); line-height: 1.7; }
    .modal-actions { display: flex; flex-direction: column; gap: 10px; }

    .toast { position: fixed; bottom: 22px; left: 50%; transform: translateX(-50%) translateY(16px); background: var(--text); color: var(--bg); padding: 10px 20px; border-radius: var(--radius-pill); font-size: 0.86rem; font-weight: 600; opacity: 0; pointer-events: none; transition: opacity 0.2s, transform 0.2s; z-index: 250; box-shadow: var(--shadow-md); }
    .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

    /* Footer */
    .site-footer { border-top: 1px solid var(--border); padding: 28px 20px 42px; text-align: center; color: var(--text-muted); font-size: 0.84rem; margin-top: 24px; }
    .footer-links { display: flex; justify-content: center; flex-wrap: wrap; gap: 18px; margin-top: 8px; }
    .footer-links a, .footer-links button { color: var(--accent); font-weight: 600; background: none; border: none; padding: 0; font-size: 0.84rem; }

    /* Responsive */
    @media (max-width: 960px) {
      .dash-grid, .modules-grid { grid-template-columns: 1fr; }
      .chapters-grid { grid-template-columns: repeat(2, 1fr); }
      .lesson-stepper { grid-template-columns: repeat(3, 1fr); }
      .upgrade-card { grid-template-columns: 1fr; }
    }
    @media (max-width: 740px) {
      .header-inner { padding: 10px 14px; }
      .nav-links { display: none; }
      .mobile-nav-bar { display: flex; }
      .concept-card, .lesson-hero-card, .lab-card, .card, .upgrade-card { padding: 20px 16px; }
      .lesson-stepper { grid-template-columns: repeat(2, 1fr); }
      .q-options { grid-template-columns: 1fr; }
      .upgrade-list { grid-template-columns: 1fr; }
      .chapters-grid { grid-template-columns: 1fr; }
      .eq-balance-bar { grid-template-columns: 1fr; text-align: center; }
      .eq-sign { margin: 0 auto; }
    }
  </style>
</head>
<body>

  <!-- Top Announcement Strip -->
  <div class="top-strip">
    <strong>منصة رُشد الأكاديمية</strong> — عينة مجانية متكاملة لمقرر مبادئ المحاسبة المالية I (الفصل الأول كاملاً + 15 مصطلحاً إنجليزياً).
    <button type="button" class="top-strip-btn" data-nav="upgrade">النسخة الكاملة 9 ريال ←</button>
  </div>

  <!-- Sticky Header -->
  <header class="site-header">
    <div class="header-inner">
      <button type="button" class="brand" data-nav="home" aria-label="العودة للواجهة الرئيسية">
        <svg class="brand-icon" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <rect width="64" height="64" rx="16" fill="#141416" />
          <path d="M22 30L28 24L34 30" stroke="#7A7A80" stroke-width="3.4" stroke-linecap="round" stroke-linejoin="round" />
          <path d="M22 42.5C31 41 39 33.5 41.5 21.5" stroke="#FFFFFF" stroke-width="5.2" stroke-linecap="round" />
          <path d="M23 49H41" stroke="#7A7A80" stroke-width="3.2" stroke-linecap="round" />
        </svg>
        <div class="brand-text">
          <span class="brand-ar">رُشد</span>
          <span class="brand-en">ROSHD ACADEMIC</span>
        </div>
      </button>

      <nav class="nav-links" aria-label="أقسام المنصة">
        <button type="button" class="nav-link active" data-nav="home">الرئيسية</button>
        <button type="button" class="nav-link" data-nav="chapter1">دروس الفصل الأول</button>
        <button type="button" class="nav-link" data-nav="labs">المختبرات</button>
        <button type="button" class="nav-link" data-nav="terms">المصطلحات (15)</button>
        <button type="button" class="nav-link" data-nav="quiz">بنك الأسئلة (35)</button>
      </nav>

      <div class="header-actions">
        <button id="themeToggle" class="icon-btn" type="button" aria-label="تبديل الوضع الليلي والنهاري">
          <span id="themeIcon" aria-hidden="true">☾</span>
          <span id="themeLabel">ليلي</span>
        </button>
        <button type="button" class="btn-dark-pill" data-nav="upgrade">النسخة الكاملة</button>
      </div>
    </div>

    <!-- Mobile Tab Bar -->
    <div class="mobile-nav-bar" aria-label="تنقل الجوال">
      <button type="button" class="nav-link active" data-nav="home">الرئيسية</button>
      <button type="button" class="nav-link" data-nav="chapter1">دروس الفصل 1</button>
      <button type="button" class="nav-link" data-nav="labs">المختبرات</button>
      <button type="button" class="nav-link" data-nav="terms">المصطلحات (15)</button>
      <button type="button" class="nav-link" data-nav="quiz">الأسئلة (35)</button>
      <button type="button" class="nav-link" data-nav="upgrade">النسخة الكاملة</button>
    </div>
  </header>

  <main class="container">

    <!-- ===================================================== -->
    <!-- VIEW 1: HOME / LANDING DASHBOARD                      -->
    <!-- ===================================================== -->
    <section id="view-home" class="app-view active">
      <div class="hero">
        <div class="hero-logo-wrap">
          <svg class="hero-logo" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <rect width="64" height="64" rx="16" fill="#141416" />
            <path d="M22 30L28 24L34 30" stroke="#7A7A80" stroke-width="3.4" stroke-linecap="round" stroke-linejoin="round" />
            <path d="M22 42.5C31 41 39 33.5 41.5 21.5" stroke="#FFFFFF" stroke-width="5.2" stroke-linecap="round" />
            <path d="M23 49H41" stroke="#7A7A80" stroke-width="3.2" stroke-linecap="round" />
          </svg>
        </div>

        <div>
          <span class="status-pill">
            <span class="status-dot"></span>
            مبادئ المحاسبة المالية I · نسخة المعاينة المجانية (الفصل الأول + 15 مصطلحاً)
          </span>
        </div>

        <h1>
          تعلّم المحاسبة بعمق.
          <span>واستعد للفاينل.</span>
        </h1>

        <p class="hero-desc">
          منصة أكاديمية تفاعلية مبنية على شرائح المقرر الرسمي؛ تقسّم الفصل إلى دروس مستقلة ومشروحة بأسلوب علمي عميق مع أمثلة واقعية، وخرائط مفاهيم بصرية، ومختبرات تطبيقية، ومعجم للمصطلحات الإنجليزية، وبنك أسئلة بتصحيح فوري.
        </p>

        <div class="hero-actions">
          <button type="button" class="btn-primary" data-nav="chapter1">ادخل إلى دروس الفصل الأول مجاناً</button>
          <button type="button" class="btn-secondary" data-nav="upgrade">احصل على المنهج كاملاً — 9 ريال</button>
        </div>

        <div class="dash-grid">
          <div class="card">
            <div class="card-label">
              <span>العدّاد التنازلي لاختبار الفاينل</span>
              <span>الأحد 27 ديسمبر · 1:00 ظهراً</span>
            </div>
            <div class="countdown-grid">
              <div class="cd-box"><div class="cd-num" id="cdDays">--</div><div class="cd-lbl">يوم</div></div>
              <div class="cd-box"><div class="cd-num" id="cdHours">--</div><div class="cd-lbl">ساعة</div></div>
              <div class="cd-box"><div class="cd-num" id="cdMins">--</div><div class="cd-lbl">دقيقة</div></div>
              <div class="cd-box"><div class="cd-num" id="cdSecs">--</div><div class="cd-lbl">ثانية</div></div>
            </div>
            <p style="margin:0;font-size:0.8rem;color:var(--text-muted);">
              موعد الاختبار: <strong>الأحد 27 ديسمبر 2026 الساعة 1:00 ظهراً</strong>. يُرجى تأكيد رقم القاعة عبر نظام <strong>أكاديميا</strong>.
            </p>
          </div>

          <div class="card">
            <div class="card-label">
              <span>مؤشّر الجاهزية للفصل الأول</span>
              <span id="readinessBadge">بداية المذاكرة</span>
            </div>
            <div class="readiness-wrap">
              <div class="ring-wrap">
                <svg viewBox="0 0 84 84" aria-hidden="true">
                  <circle cx="42" cy="42" r="35" fill="none" stroke="var(--bg-muted)" stroke-width="7" />
                  <circle id="readinessRing" cx="42" cy="42" r="35" fill="none" stroke="var(--accent)" stroke-width="7" stroke-linecap="round" stroke-dasharray="219.91" stroke-dashoffset="219.91" />
                </svg>
                <div class="ring-pct" id="readinessPct">0%</div>
              </div>
              <div class="readiness-stats">
                <div class="stat-row"><span>الدروس المستوعبة</span><strong id="statSections">0 / 6</strong></div>
                <div class="stat-row"><span>المصطلحات المتقنة</span><strong id="statTerms">0 / 15</strong></div>
                <div class="stat-row"><span>بنك الأسئلة الفوري</span><strong id="statQuiz">0 / 35</strong></div>
              </div>
            </div>
          </div>

          <div class="card">
            <div class="card-label">
              <span>تعليمات يوم الاختبار الرسمية</span>
              <span>توجيهات أستاذ المقرر</span>
            </div>
            <ul class="exam-list">
              <li><span class="exam-dot"></span><span><strong>نطاق الفاينل:</strong> الفصول من الأول حتى الخامس (ما تم شرحه) + المصطلحات الإنجليزية في بداية كل فصل.</span></li>
              <li><span class="exam-dot"></span><span><strong>المستلزمات المطلوبة:</strong> آلة حاسبة، إثبات الهوية، قلم رصاص، وقلم أزرق.</span></li>
              <li><span class="exam-dot"></span><span><strong>القاعة:</strong> الالتزام بالحضور في القاعة المحددة لكل طالب في أكاديميا.</span></li>
            </ul>
          </div>
        </div>
      </div>

      <!-- Course Chapters Hub -->
      <div class="section-block">
        <div class="section-head">
          <div>
            <div class="section-kicker">فصول المقرر المقرّرة للاختبار النهائي</div>
            <h2 class="section-title">اختر الفصل للبدء (233 شريحة · 85 مصطلحاً)</h2>
            <p class="section-sub">الفصل الأول مفتوح بالكامل في هذه العينة المجانية؛ اضغط على أي فصل مقفل لمعرفة تفاصيله ومحتويات النسخة الكاملة.</p>
          </div>
        </div>

        <div class="chapters-grid">
          <button type="button" class="ch-card open" data-nav="chapter1">
            <div>
              <div class="ch-card-top">
                <span class="ch-badge free">مفتوح مجاناً</span>
                <span class="open-circle" aria-hidden="true">←</span>
              </div>
              <h3 class="ch-title">الفصل الأول: المحاسبة في الأعمال</h3>
            </div>
            <div>
              <div class="ch-meta">6 دروس مستقلة · 62 شريحة · خرائط مفاهيم</div>
              <div class="ch-cta">افتح دروس الفصل الأول ←</div>
            </div>
          </button>

          <button type="button" class="ch-card locked" data-locked-ch="2">
            <div>
              <div class="ch-card-top">
                <span class="ch-badge lock">مقفل</span>
                <span class="lock-circle" aria-hidden="true">
                  <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
                </span>
              </div>
              <h3 class="ch-title">الفصل الثاني: تحليل وتسجيل العمليات المالية</h3>
            </div>
            <div>
              <div class="ch-meta">83 شريحة · 14 مصطلحاً · اليومية والأستاذ وميزان المراجعة</div>
              <div class="ch-cta">متاح في النسخة الكاملة (9 ريال)</div>
            </div>
          </button>

          <button type="button" class="ch-card locked" data-locked-ch="3">
            <div>
              <div class="ch-card-top">
                <span class="ch-badge lock">مقفل</span>
                <span class="lock-circle" aria-hidden="true">
                  <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
                </span>
              </div>
              <h3 class="ch-title">الفصل الثالث: القوائم المالية</h3>
            </div>
            <div>
              <div class="ch-meta">32 شريحة · 16 مصطلحاً · القائمة المبوبة والدخل الشامل</div>
              <div class="ch-cta">متاح في النسخة الكاملة (9 ريال)</div>
            </div>
          </button>

          <button type="button" class="ch-card locked" data-locked-ch="4">
            <div>
              <div class="ch-card-top">
                <span class="ch-badge lock">مقفل</span>
                <span class="lock-circle" aria-hidden="true">
                  <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
                </span>
              </div>
              <h3 class="ch-title">الفصل الرابع: المحاسبة على أساس الاستحقاق</h3>
            </div>
            <div>
              <div class="ch-meta">45 شريحة · 11 مصطلحاً · قيود التسويات والمقدمات والمستحقات</div>
              <div class="ch-cta">متاح في النسخة الكاملة (9 ريال)</div>
            </div>
          </button>

          <button type="button" class="ch-card locked" data-locked-ch="5">
            <div>
              <div class="ch-card-top">
                <span class="ch-badge lock">مقفل</span>
                <span class="lock-circle" aria-hidden="true">
                  <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
                </span>
              </div>
              <h3 class="ch-title">الفصل الخامس: ورقة العمل وإكمال الدورة المحاسبية</h3>
            </div>
            <div>
              <div class="ch-meta">11 شريحة · مصطلح واحد · قيود الإقفال وإكمال الدورة</div>
              <div class="ch-cta">متاح في النسخة الكاملة (9 ريال)</div>
            </div>
          </button>
        </div>
      </div>

      <!-- Quick Access Modules -->
      <div class="section-block">
        <div class="section-head">
          <div>
            <div class="section-kicker">أدوات التدريب التفاعلي المتاحة مجاناً</div>
            <h2 class="section-title">أقسام العينة المجانية</h2>
          </div>
        </div>

        <div class="modules-grid">
          <button type="button" class="mod-card" data-nav="terms">
            <div>
              <span class="ch-badge free">15 مصطلحاً مجانياً · 70 مقفلاً</span>
              <h3 class="mod-title">معجم المصطلحات الإنجليزية</h3>
              <p class="mod-desc">أول 15 مصطلحاً من المقرر حرفياً مع النطق الصوتي، وبطاقات الاستذكار التفاعلية، واختبار التثبيت.</p>
            </div>
            <div class="ch-cta">افتح معجم المصطلحات ←</div>
          </button>

          <button type="button" class="mod-card" data-nav="labs">
            <div>
              <span class="ch-badge free">مفتوح مجاناً · مختبران</span>
              <h3 class="mod-title">المختبرات التفاعلية</h3>
              <p class="mod-desc">محاكي معادلة المحاسبة الحي لعمليات منشأة محمد العشر + مدرّب تصنيف الحسابات وطبيعتها (مدين/دائن).</p>
            </div>
            <div class="ch-cta">افتح المختبرات التفاعلية ←</div>
          </button>

          <button type="button" class="mod-card" data-nav="quiz">
            <div>
              <span class="ch-badge free">مفتوح مجاناً · 35 سؤالاً فورياً</span>
              <h3 class="mod-title">بنك أسئلة الفصل الأول</h3>
              <p class="mod-desc">35 سؤالاً بنمط الفاينل (اختيار من متعدد وصح/خطأ) بإجابات فورية وتفسير أكاديمي ومراجعة الأخطاء.</p>
            </div>
            <div class="ch-cta">ابدأ بنك الأسئلة ←</div>
          </button>
        </div>
      </div>

      <div class="pledge-banner" role="note" aria-label="ميثاق الاستخدام الشخصي">
        <div class="pledge-icon" aria-hidden="true">!</div>
        <div>
          <h3>ميثاق الاستخدام الشخصي وحقوق منصة رُشد الأكاديمية</h3>
          <p>
            هذه المنصة ومحتواها التعليمي التفاعلي مُعدّان بعناية وجهد أكاديمي خاص. يُتاح لك تصفّح هذه العينة المجانية ومشاركتها للتعريف بالمنصة، أما النسخة الكاملة المدفوعة فتُخصّص <strong>للاستخدام الشخصي للمشترك فقط</strong>، ويُمنع منعاً باتاً نسخها أو إعادة نشرها أو مشاركتها مع الغير دون إذن مسبق من إدارة رُشد.
          </p>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- VIEW 2: CHAPTER 1 — 6 SEPARATE STANDALONE LESSONS     -->
    <!-- ===================================================== -->
    <section id="view-chapter1" class="app-view">
      <div class="view-bar">
        <button type="button" class="back-btn" data-nav="home">→ العودة للواجهة الرئيسية</button>
        <div style="font-size:0.85rem;color:var(--text-muted);font-weight:600;">الفصل الأول: المحاسبة في الأعمال (6 دروس مستقلة)</div>
      </div>

      <!-- 6-Lesson Stepper -->
      <div class="lesson-stepper" id="lessonStepper" role="tablist" aria-label="دروس الفصل الأول">
        <button type="button" class="lesson-tab active" data-lesson="1">
          <div class="lt-top"><span>الدرس 1</span><span class="lt-check" id="ltc-1"></span></div>
          <div class="lt-name">ماهية المحاسبة والمعايير</div>
        </button>
        <button type="button" class="lesson-tab" data-lesson="2">
          <div class="lt-top"><span>الدرس 2</span><span class="lt-check" id="ltc-2"></span></div>
          <div class="lt-name">المصطلحات الستة الأساسية</div>
        </button>
        <button type="button" class="lesson-tab" data-lesson="3">
          <div class="lt-top"><span>الدرس 3</span><span class="lt-check" id="ltc-3"></span></div>
          <div class="lt-name">الافتراضات والمبادئ</div>
        </button>
        <button type="button" class="lesson-tab" data-lesson="4">
          <div class="lt-top"><span>الدرس 4</span><span class="lt-check" id="ltc-4"></span></div>
          <div class="lt-name">معادلة المحاسبة وطبيعتها</div>
        </button>
        <button type="button" class="lesson-tab" data-lesson="5">
          <div class="lt-top"><span>الدرس 5</span><span class="lt-check" id="ltc-5"></span></div>
          <div class="lt-name">القوائم المالية الأربع</div>
        </button>
        <button type="button" class="lesson-tab" data-lesson="6">
          <div class="lt-top"><span>الدرس 6</span><span class="lt-check" id="ltc-6"></span></div>
          <div class="lt-name">جودة المعلومات (IFRS)</div>
        </button>
      </div>

      <!-- ================= LESSON 1 ================= -->
      <div id="lesson-stage-1" class="lesson-stage active">
        <div class="lesson-hero-card">
          <div>
            <span class="lesson-num">الدرس الأول من 6 · شرائح 1.3 إلى 1.19</span>
            <h2>ماهية المحاسبة، إمساك الدفاتر، والمعايير الدولية</h2>
            <p class="lesson-slides">الفهم العميق للمحاسبة كنظام معلومات، أهدافها، أشكال المنشآت، المستخدمين، والفرق الدقيق بين المحاسبة وإمساك الدفاتر، ثم رحلة المعايير السعودية والدولية.</p>
          </div>
          <button type="button" class="complete-btn" data-complete-section="1">أتممت استيعاب هذا الدرس</button>
        </div>

        <!-- Card 1.1 -->
        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">1</span><h3>لماذا وُجدت المحاسبة؟ وكيف تعمل كنظام معلومات؟</h3></div>
          <p>
            تخيّل أنك افتتحت شركة ناشئة وتجري فيها عشرات العمليات اليومية من بيع وشراء وسداد وتحصيل؛ بدون لغة منظمة تحوّل هذه الأرقام المتفرقة إلى صورة واضحة، لن تعرف هل مشروعك يربح أم يخسر، ولا كم تملك فعلياً، ولا كم عليك للآخرين. من هنا تأتي <strong>المحاسبة</strong> <span class="en-tag">Accounting</span> بوصفها <strong>نظاماً للمعلومات</strong> يقوم بثلاث وظائف متسلسلة: <strong>تحديد</strong> الأحداث المالية، ثم <strong>تسجيلها</strong>، ثم <strong>توصيل</strong> نتائجها للمستفيدين لاتخاذ قرارات رشيدة.
          </p>
          <div class="why-box">
            <strong>الفارق الجوهري بين «النظام العام» و«نظام المعلومات المحاسبي»:</strong>
            أي نظام يتكوّن من 4 عناصر (مدخلات ← تشغيل ← مخرجات ← تغذية عكسية). أما <strong>نظام المعلومات المحاسبي</strong> فيختص بـ <strong>البيانات المالية فقط</strong>؛ يُدخلها، ثم يُجري عليها أربع عمليات تشغيل محاسبي (التحليل، التسجيل، الفرز والترتيب، التلخيص) ليُخرج <strong>معلومات مالية</strong> جاهزة لمتخذي القرار.
          </div>
          <div class="svg-map-wrap">
            <svg viewBox="0 0 760 156" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="مخطط نظام المعلومات المحاسبي">
              <rect x="0" y="0" width="760" height="156" rx="12" fill="var(--svg-bg)" />
              <rect x="572" y="20" width="160" height="72" rx="12" fill="var(--svg-accent-fill)" stroke="var(--svg-accent-stroke)" stroke-width="1.6" />
              <text x="652" y="49" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">1. المدخلات</text>
              <text x="652" y="72" text-anchor="middle" fill="var(--text-secondary)" font-size="12">البيانات المالية فقط</text>
              <line x1="572" y1="56" x2="530" y2="56" stroke="var(--svg-accent-stroke)" stroke-width="2" />
              <polygon points="530,51 520,56 530,61" fill="var(--svg-accent-stroke)" />
              <rect x="292" y="12" width="226" height="88" rx="12" fill="var(--svg-node)" stroke="var(--svg-stroke)" stroke-width="1.6" />
              <text x="405" y="36" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">2. التشغيل المحاسبي</text>
              <text x="405" y="58" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">تحليل البيانات • تسجيل البيانات</text>
              <text x="405" y="78" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">فرز وترتيب البيانات • تلخيص البيانات</text>
              <line x1="292" y1="56" x2="250" y2="56" stroke="var(--svg-accent-stroke)" stroke-width="2" />
              <polygon points="250,51 240,56 250,61" fill="var(--svg-accent-stroke)" />
              <rect x="28" y="20" width="210" height="72" rx="12" fill="var(--svg-green-fill)" stroke="var(--svg-green-stroke)" stroke-width="1.6" />
              <text x="133" y="49" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">3. المخرجات</text>
              <text x="133" y="72" text-anchor="middle" fill="var(--text-secondary)" font-size="12">المعلومات والتقارير المالية</text>
              <path d="M133 92 L133 128 L652 128 L652 99" fill="none" stroke="var(--text-muted)" stroke-width="1.5" stroke-dasharray="5,4" />
              <polygon points="647,101 652,92 657,101" fill="var(--text-muted)" />
              <rect x="330" y="116" width="150" height="24" rx="12" fill="var(--svg-node)" stroke="var(--svg-stroke)" stroke-width="1.2" />
              <text x="405" y="132" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5" font-weight="600">4. التغذية العكسية</text>
            </svg>
          </div>
        </div>

        <!-- Card 1.2 -->
        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">2</span><h3>الأنشطة الثلاثة وأهداف المحاسبة <span class="en-tag">Accounting objective</span></h3></div>
          <p>لكي تتحول البيانات الخام إلى تقارير موثوقة، تمر المحاسبة بثلاث مراحل مترابطة:</p>
          <div class="info-grid">
            <div class="info-box">
              <h5>أولاً: تحديد الأحداث الاقتصادية</h5>
              <p>بوابة الدخول للنظام المحاسبي؛ نفرز فيها بين <strong>حدث مالي</strong> يُسجّل (بيع سلع، شراء معدات، تقديم خدمة) و<strong>حدث غير مالي</strong> يُتجاهل تماماً (مثل <strong>قرار تعيين موظف</strong> أو توقيع مذكرة تفاهم لم يترتب عليها أثر مالي بعد).</p>
            </div>
            <div class="info-box">
              <h5>ثانياً: التسجيل في الدفاتر</h5>
              <p>توثيق العمليات المالية باتباع الطرق العلمية السليمة؛ وهو يمثّل <strong>ذاكرة وتوثيقاً تاريخياً مستمراً</strong> لكل ما حدث في المنشأة.</p>
            </div>
            <div class="info-box">
              <h5>ثالثاً: توصيل المعلومات</h5>
              <p>عرض النتائج في <strong>تقارير وقوائم مالية</strong> منظمة تُسلَّم للمستفيدين ليبنوا عليها قراراتهم الاستثمارية والتمويلية والإدارية.</p>
            </div>
          </div>
          <div class="example-box">
            <span class="ex-title">الأهداف الأساسية للمحاسبة (احفظها بربطها المباشر بالقوائم المالية):</span>
            <strong>1. تحديد نتيجة النشاط</strong> (ربح أو خسارة) خلال فترة زمنية (عادةً سنة) ← تُجيب عنه <em>قائمة الدخل</em>.<br />
            <strong>2. تحديد المركز المالي</strong> (مصادر الأموال واستخداماتها) في تاريخ نهاية الفترة ← تُجيب عنه <em>قائمة المركز المالي</em>.<br />
            <strong>3. تحديد صافي التدفقات النقدية</strong> خلال نفس الفترة ← تُجيب عنه <em>قائمة التدفقات النقدية</em>.<br />
            <strong>أهداف إضافية:</strong> تسجيل جميع عمليات الوحدة الاقتصادية + توفير وسيلة للرقابة على العمليات المالية.
          </div>
        </div>

        <!-- Card 1.3 -->
        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">3</span><h3>أنواع الوحدات الاقتصادية (الشكل القانوني والنشاط والهدف)</h3></div>
          <p>تُصنّف المنشآت وفق ثلاثة زوايا مستقلة؛ أهمها في أسئلة الفاينل هو <strong>الشكل القانوني</strong> لأنه يحدد المسؤولية عن الديون:</p>
          <div class="table-wrap">
            <table class="acad-table">
              <thead>
                <tr>
                  <th>الشكل القانوني</th>
                  <th>الملكية والإدارة</th>
                  <th>الشخصية القانونية</th>
                  <th>المسؤولية عن الديون</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><strong>المنشآت الفردية</strong><br /><span class="en-tag">Proprietorship</span></td>
                  <td>شخص واحد هو المالك والمدير معاً (عادةً مشروعات صغيرة)</td>
                  <td>لا يوجد فاصل قانوني (لكنها <strong>مستقلة محاسبياً</strong> دائماً)</td>
                  <td>غير محدودة</td>
                </tr>
                <tr>
                  <td><strong>شركات الأشخاص</strong><br /><span class="en-tag">Partnership</span></td>
                  <td>أكثر من شخص بموجب عقد يحدد حصص رأس المال والأرباح</td>
                  <td>لا يوجد فاصل قانوني بين الشركة والشركاء</td>
                  <td><strong>غير محدودة</strong> (كل شريك مسؤول حتى في أمواله الخاصة)</td>
                </tr>
                <tr>
                  <td><strong>شركات الأموال (المساهمة)</strong><br /><span class="en-tag">Corporation</span></td>
                  <td>رأس مالها أسهم متساوية قابلة للتداول في البورصة</td>
                  <td><strong>شخصية قانونية مستقلة</strong> عن الملاك والمساهمين</td>
                  <td><strong>محدودة</strong> بقيمة أسهم المساهم فقط (الشركة تتحمل ديونها)</td>
                </tr>
              </tbody>
            </table>
          </div>
          <p>
            <strong>من حيث طبيعة النشاط:</strong> (1) <strong>خدمية</strong> تقدم خدمات مقابل نقد، (2) <strong>تجارية</strong> تشتري السلع وتبيعها مباشرة دون تغيير عليها، (3) <strong>صناعية</strong> تحوّل المواد الخام إلى سلع قابلة للاستعمال ثم تبيعها.<br />
            <strong>من حيث الهدف:</strong> <strong>هادفة للربح</strong> (لتحقيق أرباح للملاك) مقابل <strong>غير هادفة للربح</strong> (تقدم خدمات دون مقابل أو بمقابل رمزي لا يغطي التكلفة). <em>ويركّز هذا المقرر على المنشآت الفردية الخدمية أو التجارية الهادفة للربح.</em>
          </p>
        </div>

        <!-- Card 1.4 -->
        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">4</span><h3>المستخدمون وفروع المحاسبة (المالية مقابل الإدارية)</h3></div>
          <p>ينقسم مستخدمو المعلومات المحاسبية حسب موقعهم من المنشأة إلى فئتين، ولكل فئة فرع محاسبي مخصص يخدمها:</p>
          <div class="table-wrap">
            <table class="acad-table">
              <thead>
                <tr>
                  <th>وجه المقارنة</th>
                  <th>المحاسبة المالية <span class="en-tag">Financial Accounting</span></th>
                  <th>المحاسبة الإدارية <span class="en-tag">Managerial Accounting</span></th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><strong>الفئة المستفيدة</strong></td>
                  <td><strong>المستخدمون الخارجيون <span class="en-tag">External users</span>:</strong> المستثمرون والملاك (قرار الشراء/الاحتفاظ/البيع)، الدائنون كالبنوك والموردين (القدرة على السداد)، الأجهزة الحكومية كمصلحة الزكاة والدخل.</td>
                  <td><strong>المستخدمون الداخليون <span class="en-tag">Internal users</span>:</strong> المديرون بمستوياتهم المختلفة (مديرو الإنتاج، التسويق، الإدارة) لأغراض التخطيط والرقابة واتخاذ القرارات.</td>
                </tr>
                <tr>
                  <td><strong>نوع التقارير</strong></td>
                  <td>تقارير مالية ذات <strong>طبيعة عامة</strong> تلائم تعدد الجهات الخارجية.</td>
                  <td><strong>تقارير داخلية تفصيلية</strong> مصممة لقرارات الإدارة اليومية.</td>
                </tr>
              </tbody>
            </table>
          </div>
          <p><strong>الفروع الأخرى للمحاسبة:</strong> محاسبة التكاليف، المحاسبة الضريبية، المحاسبة الحكومية، المحاسبة القومية، المحاسبة الدولية، بالإضافة إلى <strong>المراجعة</strong>.</p>
        </div>

        <!-- Card 1.5 (Dedicated Deep Explanation for Bookkeeping vs Accounting!) -->
        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">5</span><h3>الفرق الدقيق بين المحاسبة وإمساك الدفاتر <span class="en-tag">Bookkeeping</span></h3></div>
          <p>
            يقع كثير من المبتدئين في خطأ شائع وهو الاعتقاد بأن المحاسب مجرد «كاتب يسجّل الفواتير في الدفاتر». في الحقيقة، <strong>إمساك الدفاتر</strong> ليس إلا الخطوة الإجرائية الأبسط داخل مظلة <strong>المحاسبة</strong> الشاملة.
          </p>
          <div class="svg-map-wrap">
            <svg viewBox="0 0 760 190" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="العلاقة بين المحاسبة وإمساك الدفاتر">
              <rect x="0" y="0" width="760" height="190" rx="12" fill="var(--svg-bg)" />
              <!-- Outer Circle/Pill: Accounting -->
              <rect x="40" y="20" width="680" height="150" rx="24" fill="var(--svg-accent-fill)" stroke="var(--svg-accent-stroke)" stroke-width="1.8" />
              <text x="560" y="54" text-anchor="middle" fill="var(--text)" font-size="16" font-weight="700">المحاسبة (Accounting) — الإطار الشامل</text>
              <text x="550" y="84" text-anchor="middle" fill="var(--text-secondary)" font-size="12.5">• تحديد الأحداث المالية وتمييزها</text>
              <text x="550" y="108" text-anchor="middle" fill="var(--text-secondary)" font-size="12.5">• تحليل البيانات وإعداد القوائم المالية</text>
              <text x="550" y="132" text-anchor="middle" fill="var(--text-secondary)" font-size="12.5">• الإفصاح وتوصيل المعلومات للمستفيدين</text>

              <!-- Inner Pill: Bookkeeping -->
              <rect x="68" y="48" width="295" height="96" rx="18" fill="var(--svg-node)" stroke="var(--svg-amber-stroke)" stroke-width="1.8" />
              <text x="215" y="84" text-anchor="middle" fill="var(--amber)" font-size="15" font-weight="700">إمساك الدفاتر (Bookkeeping)</text>
              <text x="215" y="110" text-anchor="middle" fill="var(--text-secondary)" font-size="12">جزء واحد فقط داخل المحاسبة:</text>
              <text x="215" y="130" text-anchor="middle" fill="var(--text)" font-size="12.5" font-weight="700">يقتصر على «تسجيل العمليات المالية فقط»</text>
            </svg>
          </div>
          <div class="why-box">
            <strong>الخلاصة التي تحسم السؤال في الاختبار:</strong>
            إمساك الدفاتر هو <strong>أبسط أجزاء إطار المعرفة المحاسبية</strong> ويقتصر على <strong>التسجيل فقط</strong>، بينما المحاسبة هي <strong>العملية الكلية</strong> (تحديد + تسجيل + إفصاح + توصيل).
          </div>
        </div>

        <!-- Card 1.6 (Dedicated Deep Explanation + Timeline for SOCPA / IFRS / IASB!) -->
        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">6</span><h3>معايير المحاسبة ورحلة التحوّل في المملكة (SOCPA · IFRS · IASB)</h3></div>
          <p>
            لو تركنا كل شركة تعد قوائمها المالية بأسلوبها الخاص، لأصبح من المستحيل على المستثمر أو البنك أن يقارن بين شركتين أو يثق في أرقام الأرباح. لذلك وُجدت <strong>معايير المحاسبة</strong> <span class="en-tag">Accounting Standards</span> كقواعد مهنية موحّدة تُنظم عمل المحاسبين وتصدرها جهات رسمية مختصة.
          </p>
          <div class="svg-map-wrap">
            <svg viewBox="0 0 760 175" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="الخط الزمني لمعايير المحاسبة في السعودية">
              <rect x="0" y="0" width="760" height="175" rx="12" fill="var(--svg-bg)" />
              <line x1="95" y1="66" x2="665" y2="66" stroke="var(--svg-accent-stroke)" stroke-width="3" />
              <!-- Step 1 (Right - RTL) -->
              <circle cx="620" cy="66" r="14" fill="var(--svg-node)" stroke="var(--svg-accent-stroke)" stroke-width="3" />
              <text x="620" y="36" text-anchor="middle" fill="var(--text)" font-size="13.5" font-weight="700">قبل عام 2012م</text>
              <rect x="520" y="92" width="200" height="64" rx="10" fill="var(--svg-node)" stroke="var(--svg-stroke)" stroke-width="1.3" />
              <text x="620" y="116" text-anchor="middle" fill="var(--text)" font-size="12.5" font-weight="700">معايير المحاسبة السعودية</text>
              <text x="620" y="138" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">كانت تصدرها هيئة SOCPA محلياً</text>

              <!-- Step 2 (Middle) -->
              <circle cx="380" cy="66" r="14" fill="var(--svg-accent-stroke)" />
              <text x="380" y="36" text-anchor="middle" fill="var(--accent)" font-size="14" font-weight="700">عام 2012م (قرار التبني)</text>
              <rect x="275" y="92" width="210" height="64" rx="10" fill="var(--svg-accent-fill)" stroke="var(--svg-accent-stroke)" stroke-width="1.5" />
              <text x="380" y="116" text-anchor="middle" fill="var(--text)" font-size="12.5" font-weight="700">تبني المعايير الدولية (IFRS)</text>
              <text x="380" y="138" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">الصادرة عن مجلس IASB الدولي</text>

              <!-- Step 3 (Left) -->
              <circle cx="140" cy="66" r="14" fill="var(--svg-green-stroke)" />
              <text x="140" y="36" text-anchor="middle" fill="var(--green)" font-size="14" font-weight="700">عام 2017م (بدء التطبيق)</text>
              <rect x="40" y="92" width="200" height="64" rx="10" fill="var(--svg-green-fill)" stroke="var(--svg-green-stroke)" stroke-width="1.5" />
              <text x="140" y="116" text-anchor="middle" fill="var(--text)" font-size="12.5" font-weight="700">التطبيق الفعلي لـ IFRS</text>
              <text x="140" y="138" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">اعتماد التقرير المالي الدولي بالمملكة</text>
            </svg>
          </div>
          <div class="info-grid" style="margin-top:14px;">
            <div class="info-box">
              <h5>الجهة المنظّمة في السعودية (SOCPA)</h5>
              <p><strong>الهيئة السعودية للمراجعين والمحاسبين</strong> — الجهة المسؤولة عن تنظيم مهنة المحاسبة في المملكة.</p>
            </div>
            <div class="info-box">
              <h5>الجهة المُصدِرة للمعايير الدولية (IASB)</h5>
              <p><strong>مجلس معايير المحاسبة الدولية</strong> — هو المجلس الذي يُصدر <strong>المعايير الدولية للتقرير المالي (IFRS)</strong>.</p>
            </div>
          </div>
        </div>

        <!-- Card 1.7 -->
        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">7</span><h3>مفهوم الوحدة المحاسبية <span class="en-tag">Accounting Entity</span></h3></div>
          <p>
            تُعامل المنشأة ككيان اقتصادي <strong>مستقل تماماً عن مالكها</strong>؛ فدفاترها تسجّل عمليات المنشأة فقط، وممتلكاتها والتزاماتها وإيراداتها ومصروفاتها تخصها وحدها. بل إن المحاسبة تتعامل مع المالك نفسه باعتباره <strong>طرفاً خارجياً</strong> يقدّم لها رأس المال عند التأسيس، وعندما يأخذ منها أموالاً لاستخدامه الشخصي تُسجَّل كتخفيض لحقوقه (مسحوبات) لا كمصروف على المنشأة.
          </p>
        </div>

        <!-- Quick Check Lesson 1 -->
        <div class="quick-check" data-qc="1">
          <div class="qc-kicker">تحقّق سريع من استيعابك للدرس الأول</div>
          <p class="qc-stem">في أي عام قررت الهيئة السعودية للمراجعين والمحاسبين (SOCPA) تبني معايير IFRS، ومتى بدأ التطبيق الفعلي؟</p>
          <div class="q-options">
            <button type="button" class="q-opt" data-qc-opt="0">التبني 2012م والتطبيق 2017م</button>
            <button type="button" class="q-opt" data-qc-opt="1">التبني 2015م والتطبيق 2019م</button>
          </div>
          <div class="q-rationale" id="qc-rat-1"></div>
        </div>

        <!-- Deepening & Traps -->
        <div class="depth-bar">
          <div class="depth-controls">
            <button type="button" class="depth-btn" data-toggle="l1-deep">توضيح إضافي: الاستقلال القانوني مقابل المحاسبي</button>
            <button type="button" class="depth-btn" data-toggle="l1-trap">مصائد اختبار الفاينل في الدرس الأول</button>
          </div>
          <div id="l1-deep" class="depth-panel">
            <h5>كيف تفرّق بذكاء بين «الاستقلال القانوني» و«الاستقلال المحاسبي»؟</h5>
            <p style="margin:0;color:var(--text-secondary);">
              في <strong>المنشأة الفردية</strong> و<strong>شركة الأشخاص</strong> لا يوجد فاصل قانوني بين المالك والمنشأة (فالدائن يستطيع مطالبة المالك من أمواله الخاصة)، لكن <strong>محاسبياً</strong> تُفصل دفاتر المنشأة تماماً عن المالك. أما في <strong>شركات الأموال (المساهمة)</strong> فالفصل موجود <strong>قانونياً ومحاسبياً معاً</strong>، ولذلك مسؤولية المساهم محدودة بقيمة أسهمه فقط.
            </p>
          </div>
          <div id="l1-trap" class="depth-panel">
            <div class="trap-box" style="margin-top:0;">
              <strong>مصائد الاختبار النهائي في الدرس الأول:</strong>
              1. <strong>المستثمرون والملاك</strong> يُصنّفون في شرائح المقرر ضمن <strong>المستخدمين الخارجيين</strong> (وليس الداخليين).<br />
              2. <strong>قرار تعيين موظف</strong> حدث غير مالي يُتجاهل محاسبياً حتى يؤدي عملاً ويستحق راتباً.<br />
              3. لا تخلط بين الجهة المُصدرة لـ IFRS (وهي <strong>IASB</strong>) والجهة المنظمة بالمملكة (وهي <strong>SOCPA</strong>).
            </div>
          </div>
        </div>

        <div class="lesson-footer-nav">
          <button type="button" class="btn-secondary" data-nav="home">→ الواجهة الرئيسية</button>
          <button type="button" class="btn-primary" data-goto-lesson="2">الدرس الثاني: المصطلحات الستة الأساسية ←</button>
        </div>
      </div>

      <!-- ================= LESSON 2 ================= -->
      <div id="lesson-stage-2" class="lesson-stage">
        <div class="lesson-hero-card">
          <div>
            <span class="lesson-num">الدرس الثاني من 6 · شرائح 1.20 إلى 1.25</span>
            <h2>المصطلحات المحاسبية الستة الأساسية ونتيجة النشاط</h2>
            <p class="lesson-slides">البنية الأساسية للغة المحاسبة: الأصول، الالتزامات، حقوق الملكية، الإيرادات، المصروفات، والمسحوبات، وكيفية التمييز الدقيق بينها.</p>
          </div>
          <button type="button" class="complete-btn" data-complete-section="2">أتممت استيعاب هذا الدرس</button>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">1</span><h3>الأصول <span class="en-tag">Assets</span> (الموجودات) — ما تملكه المنشأة</h3></div>
          <p>الأصل هو أحد <strong>ممتلكات الوحدة</strong> التي حُصل عليها في الماضي ويُتوقع أن تستفيد منها في المستقبل، ويشمل أيضاً <strong>حقوق الوحدة طرف الغير</strong> (مثل المدينين) المتوقع تحصيلها مستقبلاً.</p>
          <div class="info-grid">
            <div class="info-box">
              <h5>الأصول المتداولة (قصيرة الأجل)</h5>
              <p>النقدية والأصول التي تُحوَّل إلى نقدية خلال فترة النشاط العادي أو سنة مالية <strong>أيهما أطول</strong>، وتشمل السلع المشتراة بغرض <strong>إعادة البيع</strong>.</p>
            </div>
            <div class="info-box">
              <h5>الأصول الثابتة (طويلة الأجل)</h5>
              <p>أصول يُحصل عليها بغرض <strong>الاستخدام في النشاط</strong> لفترة طويلة وليس بغرض إعادة البيع (مثل شراء مبنى لمزاولة النشاط).</p>
            </div>
          </div>
          <div class="example-box">
            <span class="ex-title">مثال يرسّخ الفرق فوراً:</span>
            شراء «معرض سيارات» لـ 5 سيارات لعرضها وبيعها للزبائن ← <strong>أصل متداول (بضاعة)</strong>.<br />
            شراء «مكتب استشارات» لسيارة واحدة لتوصيل موظفيه ومعاملاته ← <strong>أصل ثابت</strong>. (الغرض من الشراء هو المعيار!).
          </div>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">2</span><h3>الالتزامات <span class="en-tag">Liabilities</span> وحقوق الملكية <span class="en-tag">Owner's Equity</span></h3></div>
          <div class="info-grid">
            <div class="info-box">
              <h5>الالتزامات (الخصوم / المطلوبات)</h5>
              <p>مبالغ مستحقة على المنشأة لصالح <strong>الغير</strong>:<br />
              • <strong>متداولة (قصيرة الأجل):</strong> تُسدد خلال <strong>سنة مالية أو أقل</strong> (مثل بضاعة بالأجل تُسدد بعد 3 أشهر).<br />
              • <strong>ثابتة (طويلة الأجل):</strong> تُسدد بعد فترة <strong>تزيد عن سنة مالية</strong> (مثل قروض تُسدد بعد 5 سنوات).</p>
            </div>
            <div class="info-box">
              <h5>حقوق الملكية</h5>
              <p>مبالغ مستحقة على المنشأة لصالح <strong>المالك</strong>، وتشمل:<br />
              • <strong>رأس المال:</strong> الأموال التي استثمرها المالك.<br />
              • <strong>الأرباح المحتجزة (المبقاة):</strong> الأرباح المحققة التي لم يسحبها المالك.</p>
            </div>
          </div>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">3</span><h3>العناصر الثلاثة المؤثرة في حقوق الملكية + معادلة نتيجة النشاط</h3></div>
          <div class="info-grid">
            <div class="info-box">
              <h5>الإيرادات <span class="en-tag">Revenues</span> (+)</h5>
              <p>مقابل ما باعته المنشأة من سلع (إيرادات مبيعات) أو قدّمته من خدمات (إيرادات خدمات). <strong>تزيد حقوق الملكية.</strong></p>
            </div>
            <div class="info-box">
              <h5>المصروفات <span class="en-tag">Expenses</span> (−)</h5>
              <p>مقابل ما تحصل عليه المنشأة من خدمات أو سلع لتوليد الإيرادات (إيجار، رواتب، كهرباء، هاتف). <strong>تنقص حقوق الملكية.</strong></p>
            </div>
            <div class="info-box">
              <h5>المسحوبات <span class="en-tag">Drawings</span> (−)</h5>
              <p>المبالغ <strong>النقدية أو العينية</strong> التي يسحبها المالك لاستخدامه الشخصي. <strong>تنقص حقوق الملكية</strong> ولا تُعد مصروفاً.</p>
            </div>
          </div>
          <div class="formula-box">
            نتيجة النشاط خلال فترة زمنية = الإيرادات − المصروفات
            <small>الإيرادات &gt; المصروفات ← <strong>ربح</strong> &nbsp;|&nbsp; الإيرادات &lt; المصروفات ← <strong>خسارة</strong> (لاحظ أن المسحوبات لا تدخل في هذه المعادلة)</small>
          </div>
        </div>

        <div class="quick-check" data-qc="2">
          <div class="qc-kicker">تحقّق سريع من استيعابك للدرس الثاني</div>
          <p class="qc-stem">إذا سحب المالك بضاعة أو مبلغاً نقدياً لاستخدامه الشخصي، فهل يؤثر ذلك على «صافي الربح» في قائمة الدخل؟</p>
          <div class="q-options">
            <button type="button" class="q-opt" data-qc-opt="0">نعم، يُخفض صافي الربح لأنه مصروف</button>
            <button type="button" class="q-opt" data-qc-opt="1">لا، لأن المسحوبات تخفّض حقوق الملكية ولا تُعد مصروفاً</button>
          </div>
          <div class="q-rationale" id="qc-rat-2"></div>
        </div>

        <div class="depth-bar">
          <div class="depth-controls">
            <button type="button" class="depth-btn" data-toggle="l2-map">خريطة المفاهيم البصرية ومصائد الاختبار</button>
          </div>
          <div id="l2-map" class="depth-panel">
            <div class="svg-map-wrap">
              <svg viewBox="0 0 760 245" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="خريطة العناصر الستة">
                <rect x="0" y="0" width="760" height="245" rx="12" fill="var(--svg-bg)" />
                <rect x="520" y="20" width="215" height="92" rx="12" fill="var(--svg-accent-fill)" stroke="var(--svg-accent-stroke)" stroke-width="1.6" />
                <text x="627" y="47" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">الأصول (الموجودات)</text>
                <text x="627" y="70" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">متداولة: نقدية / إعادة بيع / ≤ سنة</text>
                <text x="627" y="92" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">ثابتة: للاستخدام طويل الأجل</text>
                <rect x="272" y="20" width="215" height="92" rx="12" fill="var(--svg-amber-fill)" stroke="var(--svg-amber-stroke)" stroke-width="1.6" />
                <text x="380" y="47" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">الالتزامات (الخصوم)</text>
                <text x="380" y="70" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">متداولة: سداد ≤ سنة مالية</text>
                <text x="380" y="92" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">طويلة الأجل: سداد &gt; سنة مالية</text>
                <rect x="25" y="20" width="215" height="92" rx="12" fill="var(--svg-green-fill)" stroke="var(--svg-green-stroke)" stroke-width="1.6" />
                <text x="132" y="47" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">حقوق الملكية</text>
                <text x="132" y="70" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">رأس المال + الأرباح المبقاة</text>
                <text x="132" y="92" text-anchor="middle" fill="var(--green)" font-size="11.5" font-weight="600">حقوق المالك لدى المنشأة</text>
                <line x1="132" y1="112" x2="132" y2="145" stroke="var(--svg-green-stroke)" stroke-width="1.8" />
                <line x1="132" y1="145" x2="625" y2="145" stroke="var(--svg-stroke)" stroke-width="1.5" />
                <line x1="625" y1="145" x2="625" y2="165" stroke="var(--svg-green-stroke)" stroke-width="1.8" />
                <line x1="380" y1="145" x2="380" y2="165" stroke="var(--svg-red-stroke)" stroke-width="1.8" />
                <line x1="132" y1="145" x2="132" y2="165" stroke="var(--svg-red-stroke)" stroke-width="1.8" />
                <rect x="520" y="165" width="215" height="58" rx="10" fill="var(--svg-green-fill)" stroke="var(--svg-green-stroke)" stroke-width="1.5" />
                <text x="627" y="190" text-anchor="middle" fill="var(--text)" font-size="13" font-weight="700">الإيرادات (+)</text>
                <text x="627" y="210" text-anchor="middle" fill="var(--green)" font-size="11.5">تزيد حقوق الملكية</text>
                <rect x="272" y="165" width="215" height="58" rx="10" fill="var(--svg-red-fill)" stroke="var(--svg-red-stroke)" stroke-width="1.5" />
                <text x="380" y="190" text-anchor="middle" fill="var(--text)" font-size="13" font-weight="700">المصروفات (−)</text>
                <text x="380" y="210" text-anchor="middle" fill="var(--red)" font-size="11.5">تنقص حقوق الملكية</text>
                <rect x="25" y="165" width="215" height="58" rx="10" fill="var(--svg-red-fill)" stroke="var(--svg-red-stroke)" stroke-width="1.5" />
                <text x="132" y="190" text-anchor="middle" fill="var(--text)" font-size="13" font-weight="700">المسحوبات (−)</text>
                <text x="132" y="210" text-anchor="middle" fill="var(--red)" font-size="11.5">تنقص حقوق الملكية (لا تدخل قائمة الدخل)</text>
              </svg>
            </div>
            <div class="trap-box">
              <strong>مصيدة الفاينل:</strong> في تعريف الأصول المتداولة، احفظ بدقة عبارة <strong>«أيهما أطول»</strong> (فترة النشاط العادي أو سنة مالية أيهما أطول).
            </div>
          </div>
        </div>

        <div class="lesson-footer-nav">
          <button type="button" class="btn-secondary" data-goto-lesson="1">→ الدرس الأول</button>
          <button type="button" class="btn-primary" data-goto-lesson="3">الدرس الثالث: الافتراضات والمبادئ ←</button>
        </div>
      </div>

      <!-- ================= LESSON 3 ================= -->
      <div id="lesson-stage-3" class="lesson-stage">
        <div class="lesson-hero-card">
          <div>
            <span class="lesson-num">الدرس الثالث من 6 · شرائح 1.26 إلى 1.29</span>
            <h2>الافتراضات والمبادئ المحاسبية المتعارف عليها</h2>
            <p class="lesson-slides">القواعد الست التي تمثّل الدستور العام لإثبات العمليات وإعداد القوائم المالية، مع أمثلة تطبيقية مباشرة لكل قاعدة.</p>
          </div>
          <button type="button" class="complete-btn" data-complete-section="3">أتممت استيعاب هذا الدرس</button>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">1</span><h3>الافتراضات الأربعة الأساسية (كيف ننظر للمنشأة والزمن والنقد؟)</h3></div>
          <div class="info-grid">
            <div class="info-box">
              <h5>1. الوحدة المحاسبية <span class="en-tag">Business entity</span></h5>
              <p>فصل المنشأة ككيان اقتصادي مستقل تماماً عن المالك، فلا تُخلط مصروفاته الشخصية بعمليات المنشأة.</p>
            </div>
            <div class="info-box">
              <h5>2. الاستمرارية <span class="en-tag">Going concern</span></h5>
              <p>المنشأة مستمرة في أعمالها إلى <strong>وقت غير محدد</strong> ما لم تظهر إشارات عكس ذلك؛ ولذلك تظهر الأصول بتكلفة شرائها دون تعديلها بأسعار التصفية.</p>
            </div>
            <div class="info-box">
              <h5>3. ثبات وحدة القياس النقدي <span class="en-tag">Monetary Unit</span></h5>
              <p>قياس العمليات بالعملة النقدية (ريال/دولار) مع افتراض ثبات قيمتها عبر الزمن و<strong>تجاهل التضخم</strong>.</p>
            </div>
            <div class="info-box">
              <h5>4. الفترة المحاسبية <span class="en-tag">Accounting Period</span></h5>
              <p>تقسيم حياة المنشأة المستمرة إلى <strong>فترات مالية متساوية</strong> (شهر، ربع سنة، سنة) للتقرير الدوري للمستفيدين.</p>
            </div>
          </div>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">2</span><h3>المبدآن الحاكمان للتسجيل والتقرير (التكلفة التاريخية والإفصاح)</h3></div>
          <div class="info-grid">
            <div class="info-box">
              <h5>5. التكلفة التاريخية <span class="en-tag">Historical Cost</span></h5>
              <p>تسجيل الأصول <strong>بتكلفة الحصول عليها وقت الشراء</strong> وعدم تعديلها لاحقاً بغض النظر عن تغيّر أسعار السوق.</p>
            </div>
            <div class="info-box">
              <h5>6. الإفصاح <span class="en-tag">Disclosure</span></h5>
              <p>توصيل <strong>كافة البيانات والمعلومات الهامة والضرورية</strong> لمستخدمي القوائم المالية دون إخفاء ما يؤثر في قراراتهم.</p>
            </div>
          </div>
          <div class="example-box">
            <span class="ex-title">مثال تطبيقي متكرر في اختبارات الفاينل:</span>
            اشترت منشأة أرضاً عام 2021م بمبلغ <strong>400,000 ريال</strong>، وفي عام 2026م قدّر خبير عقاري قيمتها السوقية بـ <strong>750,000 ريال</strong>.<br />
            <strong>بأي مبلغ تُعرض الأرض في الدفاتر؟</strong> تبقى بـ <strong>400,000 ريال</strong> تطبيقاً لمبدأ <strong>التكلفة التاريخية</strong> المستند إلى افتراض <strong>الاستمرارية</strong>.
          </div>
        </div>

        <div class="quick-check" data-qc="3">
          <div class="qc-kicker">تحقّق سريع من استيعابك للدرس الثالث</div>
          <p class="qc-stem">أي افتراض محاسبي يبرر عدم تعديل الأرقام المحاسبية بأثر ارتفاع الأسعار (التضخم) عبر السنوات؟</p>
          <div class="q-options">
            <button type="button" class="q-opt" data-qc-opt="0">افتراض الفترة المحاسبية</button>
            <button type="button" class="q-opt" data-qc-opt="1">افتراض ثبات وحدة القياس النقدي</button>
          </div>
          <div class="q-rationale" id="qc-rat-3"></div>
        </div>

        <div class="depth-bar">
          <div class="depth-controls">
            <button type="button" class="depth-btn" data-toggle="l3-map">خريطة الترابط المنطقي بين الافتراضات والمبادئ</button>
          </div>
          <div id="l3-map" class="depth-panel">
            <div class="svg-map-wrap">
              <svg viewBox="0 0 760 225" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="خريطة الافتراضات والمبادئ">
                <rect x="0" y="0" width="760" height="225" rx="12" fill="var(--svg-bg)" />
                <rect x="240" y="16" width="280" height="44" rx="12" fill="var(--svg-accent-fill)" stroke="var(--svg-accent-stroke)" stroke-width="1.6" />
                <text x="380" y="43" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">الإطار العام للافتراضات والمبادئ</text>
                <rect x="520" y="88" width="215" height="54" rx="10" fill="var(--svg-node)" stroke="var(--svg-stroke)" stroke-width="1.4" />
                <text x="627" y="111" text-anchor="middle" fill="var(--text)" font-size="13" font-weight="700">الوحدة المحاسبية</text>
                <text x="627" y="130" text-anchor="middle" fill="var(--text-secondary)" font-size="11">فصل المنشأة عن المالك</text>
                <rect x="272" y="88" width="215" height="54" rx="10" fill="var(--svg-node)" stroke="var(--svg-accent-stroke)" stroke-width="1.4" />
                <text x="380" y="111" text-anchor="middle" fill="var(--text)" font-size="13" font-weight="700">الاستمرارية</text>
                <text x="380" y="130" text-anchor="middle" fill="var(--text-secondary)" font-size="11">تستمر لأجل غير محدد</text>
                <rect x="25" y="88" width="215" height="54" rx="10" fill="var(--svg-node)" stroke="var(--svg-stroke)" stroke-width="1.4" />
                <text x="132" y="111" text-anchor="middle" fill="var(--text)" font-size="13" font-weight="700">وحدة القياس النقدي</text>
                <text x="132" y="130" text-anchor="middle" fill="var(--text-secondary)" font-size="11">القياس بالنقد وتجاهل التضخم</text>
                <line x1="380" y1="142" x2="380" y2="160" stroke="var(--svg-accent-stroke)" stroke-width="1.6" />
                <line x1="132" y1="160" x2="627" y2="160" stroke="var(--svg-stroke)" stroke-width="1.2" />
                <rect x="520" y="160" width="215" height="50" rx="10" fill="var(--svg-green-fill)" stroke="var(--svg-green-stroke)" stroke-width="1.4" />
                <text x="627" y="182" text-anchor="middle" fill="var(--text)" font-size="13" font-weight="700">الفترة المحاسبية</text>
                <text x="627" y="200" text-anchor="middle" fill="var(--text-secondary)" font-size="11">تقسيم الحياة لفترات متساوية</text>
                <rect x="272" y="160" width="215" height="50" rx="10" fill="var(--svg-amber-fill)" stroke="var(--svg-amber-stroke)" stroke-width="1.4" />
                <text x="380" y="182" text-anchor="middle" fill="var(--text)" font-size="13" font-weight="700">التكلفة التاريخية</text>
                <text x="380" y="200" text-anchor="middle" fill="var(--text-secondary)" font-size="11">تثبيت الأصل بتكلفة شرائه</text>
                <rect x="25" y="160" width="215" height="50" rx="10" fill="var(--svg-node)" stroke="var(--svg-stroke)" stroke-width="1.4" />
                <text x="132" y="182" text-anchor="middle" fill="var(--text)" font-size="13" font-weight="700">الإفصاح</text>
                <text x="132" y="200" text-anchor="middle" fill="var(--text-secondary)" font-size="11">توصيل كل معلومة هامة للمستخدم</text>
              </svg>
            </div>
          </div>
        </div>

        <div class="lesson-footer-nav">
          <button type="button" class="btn-secondary" data-goto-lesson="2">→ الدرس الثاني</button>
          <button type="button" class="btn-primary" data-goto-lesson="4">الدرس الرابع: معادلة المحاسبة وطبيعة الحسابات ←</button>
        </div>
      </div>

      <!-- ================= LESSON 4 ================= -->
      <div id="lesson-stage-4" class="lesson-stage">
        <div class="lesson-hero-card">
          <div>
            <span class="lesson-num">الدرس الرابع من 6 · شرائح 1.30 إلى 1.50</span>
            <h2>معادلة المحاسبة وطبيعة الحسابات (مدين / دائن)</h2>
            <p class="lesson-slides">قلب المحاسبة بالكامل: كيف تتوازن المعادلة دائماً، وكيف نشتق منها قاعدة «المدين والدائن» التي ستبني عليها الفصل الثاني كله.</p>
          </div>
          <button type="button" class="complete-btn" data-complete-section="4">أتممت استيعاب هذا الدرس</button>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">1</span><h3>المعادلة الأساسية والموسّعة <span class="en-tag">The Accounting Equation</span></h3></div>
          <p>كل ريال تملكه المنشأة (أصل) لا بد أن يكون له مصدر تمويل: إما من الغير (التزام) أو من المالك (حقوق ملكية)، لذلك يتعادل الجانبان في كل لحظة:</p>
          <div class="formula-box">
            الأصول = الالتزامات + حقوق الملكية
            <small>تظهر <strong>الالتزامات قبل حقوق الملكية</strong> لأن <strong>أولوية السداد</strong> للالتزامات. مسمياتها: المعادلة المحاسبية · الأساسية · معادلة الميزانية · معادلة المركز المالي.</small>
          </div>
          <div class="formula-box">
            المعادلة الموسّعة: &nbsp; الأصول = الالتزامات + رأس المال + الإيرادات − المصروفات − المسحوبات
          </div>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">2</span><h3>السرّ الذي يفكّ عقدة «المدين والدائن» للأبد</h3></div>
          <p>
            انقل العنصرين السالبين (<strong>المصروفات والمسحوبات</strong>) إلى الجانب الأيمن فتصبح إشارتهما موجبة؛ عندها تنقسم كل حسابات المحاسبة إلى فريقين واضحين:
          </p>
          <div class="svg-map-wrap">
            <svg viewBox="0 0 760 220" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="خريطة طبيعة الحسابات">
              <rect x="0" y="0" width="760" height="220" rx="12" fill="var(--svg-bg)" />
              <rect x="400" y="20" width="335" height="180" rx="14" fill="var(--svg-accent-fill)" stroke="var(--svg-accent-stroke)" stroke-width="1.6" />
              <text x="567" y="48" text-anchor="middle" fill="var(--text)" font-size="15" font-weight="700">الجانب الأيمن: طبيعة مدينة (Debit)</text>
              <text x="567" y="76" text-anchor="middle" fill="var(--text)" font-size="13.5" font-weight="600">الأصول + المصروفات + المسحوبات</text>
              <rect x="424" y="96" width="287" height="84" rx="10" fill="var(--svg-node)" stroke="var(--svg-stroke)" stroke-width="1.2" />
              <line x1="567" y1="96" x2="567" y2="180" stroke="var(--svg-stroke)" stroke-width="1.2" />
              <text x="639" y="122" text-anchor="middle" fill="var(--green)" font-size="13" font-weight="700">مدين (يمين)</text>
              <text x="639" y="148" text-anchor="middle" fill="var(--text-secondary)" font-size="12.5">زيادة (+)</text>
              <text x="495" y="122" text-anchor="middle" fill="var(--red)" font-size="13" font-weight="700">دائن (يسار)</text>
              <text x="495" y="148" text-anchor="middle" fill="var(--text-secondary)" font-size="12.5">نقص (−)</text>
              <rect x="25" y="20" width="335" height="180" rx="14" fill="var(--svg-green-fill)" stroke="var(--svg-green-stroke)" stroke-width="1.6" />
              <text x="192" y="48" text-anchor="middle" fill="var(--text)" font-size="15" font-weight="700">الجانب الأيسر: طبيعة دائنة (Credit)</text>
              <text x="192" y="76" text-anchor="middle" fill="var(--text)" font-size="13.5" font-weight="600">الالتزامات + حقوق الملكية + الإيرادات</text>
              <rect x="49" y="96" width="287" height="84" rx="10" fill="var(--svg-node)" stroke="var(--svg-stroke)" stroke-width="1.2" />
              <line x1="192" y1="96" x2="192" y2="180" stroke="var(--svg-stroke)" stroke-width="1.2" />
              <text x="264" y="122" text-anchor="middle" fill="var(--red)" font-size="13" font-weight="700">مدين (يمين)</text>
              <text x="264" y="148" text-anchor="middle" fill="var(--text-secondary)" font-size="12.5">نقص (−)</text>
              <text x="120" y="122" text-anchor="middle" fill="var(--green)" font-size="13" font-weight="700">دائن (يسار)</text>
              <text x="120" y="148" text-anchor="middle" fill="var(--text-secondary)" font-size="12.5">زيادة (+)</text>
            </svg>
          </div>
          <div class="why-box">
            <strong>جرّب المعادلة بيدك الآن:</strong>
            في قسم <button type="button" class="top-strip-btn" data-nav="labs" style="margin:0;">المختبرات التفاعلية</button> ستجد محاكياً حياً لكل العمليات العشر لمنشأة محمد (من الشريحة 1.35 حتى التوازن النهائي 274,000 ريال) بالإضافة إلى مدرّب تصنيف الحسابات.
          </div>
        </div>

        <div class="quick-check" data-qc="4">
          <div class="qc-kicker">تحقّق سريع من استيعابك للدرس الرابع</div>
          <p class="qc-stem">عند سداد مبلغ 2,000 ريال للدائنين بشيك، ما الأثر الدقيق على معادلة المحاسبة؟</p>
          <div class="q-options">
            <button type="button" class="q-opt" data-qc-opt="0">تنقص الأصول (النقدية) وتنقص الالتزامات (الدائنون) دون أثر على حقوق الملكية</button>
            <button type="button" class="q-opt" data-qc-opt="1">تنقص الأصول وتنقص حقوق الملكية لأنه مصروف</button>
          </div>
          <div class="q-rationale" id="qc-rat-4"></div>
        </div>

        <div class="lesson-footer-nav">
          <button type="button" class="btn-secondary" data-goto-lesson="3">→ الدرس الثالث</button>
          <button type="button" class="btn-primary" data-goto-lesson="5">الدرس الخامس: القوائم المالية الأربع ←</button>
        </div>
      </div>

      <!-- ================= LESSON 5 ================= -->
      <div id="lesson-stage-5" class="lesson-stage">
        <div class="lesson-hero-card">
          <div>
            <span class="lesson-num">الدرس الخامس من 6 · شرائح 1.51 إلى 1.58</span>
            <h2>القوائم المالية الأربع وترابطها بالأرقام</h2>
            <p class="lesson-slides">لماذا تُعدّ القوائم بترتيب صارم؟ وكيف نصل من أرصدة منشأة محمد إلى التوازن النهائي 274,000 ريال؟</p>
          </div>
          <button type="button" class="complete-btn" data-complete-section="5">أتممت استيعاب هذا الدرس</button>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">1</span><h3>الترتيب الإلزامي للقوائم المالية (تدفّق الأرقام من قائمة لأخرى)</h3></div>
          <p>لا يمكن إعداد القوائم بعشوائية؛ لأن الرقم النهائي في كل قائمة هو مدخل أساسي للقائمة التي تليها، كما يظهر في تطبيق منشأة محمد (مثال 1–2 في 31/1/2023م):</p>
          <div class="svg-map-wrap">
            <svg viewBox="0 0 760 175" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="تسلسل القوائم المالية">
              <rect x="0" y="0" width="760" height="175" rx="12" fill="var(--svg-bg)" />
              <rect x="525" y="25" width="210" height="122" rx="12" fill="var(--svg-accent-fill)" stroke="var(--svg-accent-stroke)" stroke-width="1.6" />
              <text x="630" y="54" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">1. قائمة الدخل</text>
              <text x="630" y="76" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">(عن فترة زمنية)</text>
              <text x="630" y="102" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">90,000 − 12,000</text>
              <text x="630" y="128" text-anchor="middle" fill="var(--accent)" font-size="13" font-weight="700">صافي الربح = 78,000</text>
              <line x1="525" y1="86" x2="495" y2="86" stroke="var(--svg-accent-stroke)" stroke-width="2" />
              <polygon points="495,81 485,86 495,91" fill="var(--svg-accent-stroke)" />
              <rect x="273" y="25" width="210" height="122" rx="12" fill="var(--svg-amber-fill)" stroke="var(--svg-amber-stroke)" stroke-width="1.6" />
              <text x="378" y="54" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">2. الأرباح المبقاة</text>
              <text x="378" y="76" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">(عن نفس الفترة)</text>
              <text x="378" y="102" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">0 + 78,000 − 2,000</text>
              <text x="378" y="128" text-anchor="middle" fill="var(--amber)" font-size="13" font-weight="700">آخر الفترة = 76,000</text>
              <line x1="273" y1="86" x2="243" y2="86" stroke="var(--svg-amber-stroke)" stroke-width="2" />
              <polygon points="243,81 233,86 243,91" fill="var(--svg-amber-stroke)" />
              <rect x="25" y="25" width="206" height="122" rx="12" fill="var(--svg-green-fill)" stroke="var(--svg-green-stroke)" stroke-width="1.6" />
              <text x="128" y="54" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700">3. المركز المالي</text>
              <text x="128" y="76" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">(في تاريخ معين)</text>
              <text x="128" y="102" text-anchor="middle" fill="var(--text-secondary)" font-size="11.5">190,000 + 76,000 + 8,000</text>
              <text x="128" y="128" text-anchor="middle" fill="var(--green)" font-size="13" font-weight="700">توازن = 274,000</text>
            </svg>
          </div>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">2</span><h3>مقارنة شاملة للقوائم المالية الأربع</h3></div>
          <div class="table-wrap">
            <table class="acad-table">
              <thead>
                <tr>
                  <th>القائمة</th>
                  <th>الفترة / التاريخ</th>
                  <th>محتواها وهدفها</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td><strong>1. قائمة الدخل</strong><br /><span class="en-tag">Income Statement</span></td>
                  <td><strong>عن فترة زمنية</strong></td>
                  <td>الإيرادات أولاً ثم المصروفات ← صافي الربح أو الخسارة.</td>
                </tr>
                <tr>
                  <td><strong>2. التغيرات في حقوق الملكية / الأرباح المبقاة</strong><br /><span class="en-tag">Retained Earnings Statement</span></td>
                  <td><strong>عن نفس الفترة</strong></td>
                  <td>رصيد أول الفترة + صافي الربح − صافي الخسارة − المسحوبات = رصيد آخر الفترة. (في المنشآت الصغيرة والمتوسطة تُسمى قائمة الأرباح المبقاة).</td>
                </tr>
                <tr>
                  <td><strong>3. قائمة المركز المالي (الميزانية)</strong><br /><span class="en-tag">Balance Sheet</span></td>
                  <td><strong>في تاريخ معين</strong></td>
                  <td>الأصول والالتزامات وحقوق الملكية في لحظة محددة؛ وتُعرض إما <strong>شكل حساب</strong> (جانبين) أو <strong>شكل تقرير</strong> (الأصول أولاً ثم الالتزامات وحقوق الملكية).</td>
                </tr>
                <tr>
                  <td><strong>4. التدفقات النقدية</strong><br /><span class="en-tag">Statement of Cash Flows</span></td>
                  <td><strong>عن نفس الفترة</strong></td>
                  <td>صافي التدفقات النقدية خلال الفترة (<em>ملحوظة: لن تُدرس تفصيلياً ضمن هذا المقرر</em>).</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <div class="quick-check" data-qc="5">
          <div class="qc-kicker">تحقّق سريع من استيعابك للدرس الخامس</div>
          <p class="qc-stem">عرض قائمة المركز المالي بوضع الأصول أولاً ثم الالتزامات وحقوق الملكية أسفلها يُسمى:</p>
          <div class="q-options">
            <button type="button" class="q-opt" data-qc-opt="0">شكل التقرير</button>
            <button type="button" class="q-opt" data-qc-opt="1">شكل الحساب</button>
          </div>
          <div class="q-rationale" id="qc-rat-5"></div>
        </div>

        <div class="lesson-footer-nav">
          <button type="button" class="btn-secondary" data-goto-lesson="4">→ الدرس الرابع</button>
          <button type="button" class="btn-primary" data-goto-lesson="6">الدرس السادس: خصائص جودة المعلومات (IFRS) ←</button>
        </div>
      </div>

      <!-- ================= LESSON 6 ================= -->
      <div id="lesson-stage-6" class="lesson-stage">
        <div class="lesson-hero-card">
          <div>
            <span class="lesson-num">الدرس السادس من 6 · شرائح 1.60 إلى 1.62</span>
            <h2>خصائص جودة المعلومات المحاسبية وفق إطار IFRS</h2>
            <p class="lesson-slides">المعايير الستة التي تحكم جودة وموثوقية التقارير المالية: خصائص أساسية (لا غنى عنها) وخصائص معززة (ترفع نفعية المعلومة).</p>
          </div>
          <button type="button" class="complete-btn" data-complete-section="6">أتممت استيعاب هذا الدرس</button>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">1</span><h3>الخريطة البصرية الشاملة لخصائص جودة المعلومات (IFRS)</h3></div>
          <div class="svg-map-wrap">
            <svg viewBox="0 0 760 240" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="شجرة خصائص جودة المعلومات">
              <rect x="0" y="0" width="760" height="240" rx="12" fill="var(--svg-bg)" />
              <rect x="220" y="14" width="320" height="40" rx="10" fill="var(--svg-accent-fill)" stroke="var(--svg-accent-stroke)" stroke-width="1.6" />
              <text x="380" y="39" text-anchor="middle" fill="var(--text)" font-size="13.5" font-weight="700">خصائص جودة المعلومات المحاسبية (IFRS)</text>
              <rect x="408" y="76" width="327" height="146" rx="12" fill="var(--svg-node)" stroke="var(--svg-accent-stroke)" stroke-width="1.5" />
              <text x="571" y="102" text-anchor="middle" fill="var(--accent)" font-size="13.5" font-weight="700">الخصائص الأساسية (2)</text>
              <rect x="578" y="116" width="142" height="90" rx="9" fill="var(--svg-accent-fill)" />
              <text x="649" y="140" text-anchor="middle" fill="var(--text)" font-size="12.5" font-weight="700">الملاءمة</text>
              <text x="649" y="162" text-anchor="middle" fill="var(--text-secondary)" font-size="11">• قيمة تنبؤية</text>
              <text x="649" y="182" text-anchor="middle" fill="var(--text-secondary)" font-size="11">• قيمة توكيدية</text>
              <rect x="422" y="116" width="144" height="90" rx="9" fill="var(--svg-accent-fill)" />
              <text x="494" y="140" text-anchor="middle" fill="var(--text)" font-size="12.5" font-weight="700">التعبير الصادق</text>
              <text x="494" y="160" text-anchor="middle" fill="var(--text-secondary)" font-size="11">• مكتملة</text>
              <text x="494" y="177" text-anchor="middle" fill="var(--text-secondary)" font-size="11">• حيادية</text>
              <text x="494" y="194" text-anchor="middle" fill="var(--text-secondary)" font-size="11">• خالية من الأخطاء</text>
              <rect x="25" y="76" width="355" height="146" rx="12" fill="var(--svg-node)" stroke="var(--svg-green-stroke)" stroke-width="1.5" />
              <text x="202" y="102" text-anchor="middle" fill="var(--green)" font-size="13.5" font-weight="700">الخصائص المعززة (4)</text>
              <rect x="208" y="116" width="156" height="40" rx="8" fill="var(--svg-green-fill)" />
              <text x="286" y="141" text-anchor="middle" fill="var(--text)" font-size="12" font-weight="700">1. القابلية للمقارنة</text>
              <rect x="40" y="116" width="156" height="40" rx="8" fill="var(--svg-green-fill)" />
              <text x="118" y="141" text-anchor="middle" fill="var(--text)" font-size="12" font-weight="700">2. القابلية للفهم</text>
              <rect x="208" y="166" width="156" height="40" rx="8" fill="var(--svg-green-fill)" />
              <text x="286" y="191" text-anchor="middle" fill="var(--text)" font-size="12" font-weight="700">3. القابلية للتحقق</text>
              <rect x="40" y="166" width="156" height="40" rx="8" fill="var(--svg-green-fill)" />
              <text x="118" y="191" text-anchor="middle" fill="var(--text)" font-size="12" font-weight="700">4. التوقيت المناسب</text>
            </svg>
          </div>
        </div>

        <div class="concept-card">
          <div class="concept-head"><span class="concept-idx">2</span><h3>مفاتيح التمييز السريع في الاختبار النهائي</h3></div>
          <div class="info-grid">
            <div class="info-box">
              <h5>الملاءمة <span class="en-tag">Relevance</span></h5>
              <p>القدرة على <strong>التأثير في القرارات الاقتصادية</strong> عبر <strong>قيمة تنبؤية</strong> (توقع المستقبل) و<strong>قيمة توكيدية</strong> (تأكيد أو تعديل ملاحظات سابقة).</p>
            </div>
            <div class="info-box">
              <h5>التعبير الصادق <span class="en-tag">Representational Faithfulness</span></h5>
              <p>تعبّر عن <strong>جوهر</strong> المعاملات والموارد والحقوق، وتشترط 3 صفات: <strong>مكتملة</strong> + <strong>حيادية</strong> + <strong>خالية من الأخطاء</strong>.</p>
            </div>
            <div class="info-box">
              <h5>الخصائص المعززة الأربع</h5>
              <p><strong>المقارنة</strong> (بين سنوات أو منشآت) · <strong>الفهم</strong> (سهولة الاستيعاب) · <strong>التحقق</strong> (اتفاق أفراد مختلفين على نفس التعبير) · <strong>التوقيت المناسب</strong> (سرعة إتاحة المعلومة).</p>
            </div>
          </div>
        </div>

        <div class="quick-check" data-qc="6">
          <div class="qc-kicker">تحقّق سريع من استيعابك للدرس السادس</div>
          <p class="qc-stem">الدرجة التي يمكن في ظلها أن «يتفق أفراد مختلفون» على تعبير معين في التقارير المالية تُعرف بـ:</p>
          <div class="q-options">
            <button type="button" class="q-opt" data-qc-opt="0">القابلية للتحقق (Verifiability)</button>
            <button type="button" class="q-opt" data-qc-opt="1">القابلية للمقارنة (Comparability)</button>
          </div>
          <div class="q-rationale" id="qc-rat-6"></div>
        </div>

        <div class="lesson-footer-nav">
          <button type="button" class="btn-secondary" data-goto-lesson="5">→ الدرس الخامس</button>
          <button type="button" class="btn-primary" data-nav="labs">الانتقال إلى المختبرات التفاعلية ←</button>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- VIEW 3: INTERACTIVE LABS                              -->
    <!-- ===================================================== -->
    <section id="view-labs" class="app-view">
      <div class="view-bar">
        <button type="button" class="back-btn" data-nav="home">→ العودة للواجهة الرئيسية</button>
        <button type="button" class="btn-dark-pill" data-nav="terms">التالي: المصطلحات (15) ←</button>
      </div>

      <div class="section-head">
        <div>
          <div class="section-kicker">التطبيق العملي التفاعلي</div>
          <h2 class="section-title">مختبرات الفصل الأول التفاعلية</h2>
          <p class="section-sub">تدرّب عملياً على توازن معادلة المحاسبة في العمليات العشر لمنشأة محمد، واختبر قدرتك على تصنيف الحسابات وطبيعتها.</p>
        </div>
      </div>

      <div class="lab-card">
        <div class="sim-toolbar">
          <div>
            <h3 style="margin:0;font-size:1.18rem;">المختبر الأول: محاكي معادلة المحاسبة الحي (مثال منشأة محمد — 10 عمليات)</h3>
            <p style="margin:4px 0 0;font-size:0.86rem;color:var(--text-muted);">تنقّل بين العمليات العشر وشاهد أثر كل عملية وتوازن المعادلة لحظياً.</p>
          </div>
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <button type="button" id="simPrev" class="icon-btn">السابقة</button>
            <button type="button" id="simNext" class="btn-dark-pill">العملية التالية</button>
            <button type="button" id="simReset" class="icon-btn">إعادة تعيين</button>
          </div>
        </div>
        <div class="step-pills" id="simStepPills" aria-label="اختيار رقم العملية"></div>
        <div class="sim-desc">
          <div class="sim-desc-title" id="simTitle">ابدأ بالعملية الأولى</div>
          <p class="sim-desc-text" id="simText"></p>
          <div class="sim-impact" id="simImpact"></div>
        </div>
        <div class="eq-balance-bar">
          <div class="eq-side">
            <div class="eq-side-lbl">إجمالي الأصول (الجانب الأيمن)</div>
            <div class="eq-side-val" id="simAssetsTotal">0 ريال</div>
          </div>
          <div class="eq-sign" aria-label="متساويان">=</div>
          <div class="eq-side">
            <div class="eq-side-lbl">إجمالي الالتزامات + حقوق الملكية (الجانب الأيسر)</div>
            <div class="eq-side-val" id="simLiabEqTotal">0 ريال</div>
          </div>
        </div>
        <div class="eq-columns" id="simColumns"></div>
      </div>

      <div class="lab-card">
        <div class="sim-toolbar">
          <div>
            <h3 style="margin:0;font-size:1.18rem;">المختبر الثاني: مدرّب تصنيف الحسابات وطبيعتها (مدين / دائن)</h3>
            <p style="margin:4px 0 0;font-size:0.86rem;color:var(--text-muted);">حدّد تصنيف الحساب وطبيعته المحاسبية لتحصل على تقييم وتفسير فوري.</p>
          </div>
          <div class="status-pill" style="margin:0;">
            النتيجة: <strong id="clfScore" style="color:var(--accent);">0 / 10</strong>
          </div>
        </div>
        <div class="clf-box">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
            <span class="lesson-num" style="margin:0;" id="clfCounter">حساب 1 من 10</span>
            <button type="button" id="clfReset" class="icon-btn" style="height:32px;font-size:0.78rem;">إعادة الاختبار</button>
          </div>
          <div class="clf-account-name" id="clfName">النقدية</div>
          <div class="clf-hint" id="clfHint">الأموال السائلة في الصندوق أو الحساب البنكي للمنشأة.</div>
          <div class="clf-group-title">1. اختر تصنيف الحساب:</div>
          <div class="choice-pills" id="clfCatChoices"></div>
          <div class="clf-group-title">2. اختر الطبيعة المحاسبية للحساب:</div>
          <div class="choice-pills" id="clfNatureChoices"></div>
          <div style="margin-top:18px;display:flex;gap:10px;flex-wrap:wrap;">
            <button type="button" id="clfCheck" class="btn-primary" style="padding:10px 22px;font-size:0.88rem;">تحقق من الإجابة</button>
            <button type="button" id="clfNext" class="btn-secondary" style="padding:10px 20px;font-size:0.88rem;display:none;">الحساب التالي</button>
          </div>
          <div id="clfFeedback" class="feedback-box"></div>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- VIEW 4: ENGLISH TERMS HUB (15 FREE + 70 LOCKED)       -->
    <!-- ===================================================== -->
    <section id="view-terms" class="app-view">
      <div class="view-bar">
        <button type="button" class="back-btn" data-nav="home">→ العودة للواجهة الرئيسية</button>
        <button type="button" class="btn-dark-pill" data-nav="quiz">التالي: بنك الأسئلة (35) ←</button>
      </div>

      <div class="section-head">
        <div>
          <div class="section-kicker">معجم المصطلحات الإنجليزية — العينة المجانية</div>
          <h2 class="section-title">15 مصطلحاً إنجليزياً مجانياً (من أصل 85 مصطلحاً)</h2>
          <p class="section-sub">مستخرجة حرفياً من شرائح المقرر الرسمي مع رقم الشريحة، والنطق الصوتي، وبطاقات الاستذكار، واختبار التثبيت.</p>
        </div>
        <div class="segmented" role="tablist" aria-label="أوضاع معجم المصطلحات">
          <button type="button" class="seg-btn active" data-term-mode="table">الجدول والبحث</button>
          <button type="button" class="seg-btn" data-term-mode="cards">بطاقات الاستذكار</button>
          <button type="button" class="seg-btn" data-term-mode="quiz">اختبار المصطلحات</button>
        </div>
      </div>

      <div class="card">
        <div id="termsTableView">
          <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:12px;margin-bottom:14px;">
            <input type="search" id="termSearch" class="search-input" placeholder="ابحث بالعربي أو بالإنجليزي..." aria-label="البحث في المصطلحات" />
            <span style="font-size:0.84rem;color:var(--text-muted);">المُتقَن: <strong id="termsMasteredLabel" style="color:var(--text);">0 / 15</strong></span>
          </div>
          <div class="table-wrap" style="margin:0;">
            <table class="acad-table">
              <thead>
                <tr>
                  <th>#</th>
                  <th>المصطلح بالإنجليزية</th>
                  <th>المقابل بالعربية</th>
                  <th>الشريحة</th>
                  <th>النطق / الإتقان</th>
                </tr>
              </thead>
              <tbody id="termsTableBody"></tbody>
            </table>
          </div>
        </div>

        <div id="termsCardsView" style="display:none;">
          <div class="fc-stage">
            <div style="display:flex;justify-content:center;gap:8px;margin-bottom:14px;flex-wrap:wrap;">
              <button type="button" id="fcDirBtn" class="icon-btn">الاتجاه: إنجليزي ← عربي</button>
              <button type="button" id="fcSpeakBtn" class="icon-btn">استماع للنطق</button>
            </div>
            <div class="fc-card" id="fcCard" tabindex="0" role="button" aria-label="اضغط لقلب البطاقة">
              <div class="fc-badge" id="fcBadge">بطاقة 1 من 15 · شريحة 1</div>
              <div class="fc-main" id="fcMain">Accounting in Business</div>
              <div class="fc-sub" id="fcSub">اضغط على البطاقة لإظهار الترجمة</div>
            </div>
            <div class="fc-controls">
              <button type="button" id="fcPrev" class="icon-btn">السابق</button>
              <button type="button" id="fcMasterToggle" class="complete-btn">تحديد كـ «مُتقَن»</button>
              <button type="button" id="fcNext" class="btn-dark-pill">التالي</button>
            </div>
          </div>
        </div>

        <div id="termsQuizView" style="display:none;">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:14px;flex-wrap:wrap;gap:10px;">
            <span style="font-size:0.9rem;font-weight:700;color:var(--text);" id="tqProgress">السؤال 1 من 15</span>
            <button type="button" id="tqRestart" class="icon-btn">بدء اختبار جديد</button>
          </div>
          <div class="clf-box">
            <div style="font-size:0.84rem;color:var(--text-muted);margin-bottom:6px;">اختر الترجمة العربية الدقيقة للمصطلح التالي:</div>
            <div class="clf-account-name" style="direction:ltr;text-align:right;" id="tqTerm">Accounting</div>
            <div class="q-options" id="tqOptions" style="margin-top:16px;"></div>
            <div id="tqFeedback" class="feedback-box"></div>
            <div style="margin-top:14px;">
              <button type="button" id="tqNext" class="btn-primary" style="padding:9px 20px;font-size:0.86rem;display:none;">المصطلح التالي</button>
            </div>
          </div>
        </div>

        <div class="locked-strip">
          <div style="display:flex;align-items:center;gap:10px;">
            <span class="lock-circle" aria-hidden="true">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
            </span>
            <p><strong>+ 70 مصطلحاً إنجليزياً مقفلاً</strong> (28 مصطلحاً متبقياً في الفصل الأول + 42 مصطلحاً للفصول الثاني إلى الخامس) تفتح بالكامل في النسخة الكاملة.</p>
          </div>
          <button type="button" class="btn-dark-pill" data-nav="upgrade">فتح الـ 85 مصطلحاً — 9 ريال</button>
        </div>
      </div>
    </section>

    <!-- ===================================================== -->
    <!-- VIEW 5: QUESTION BANK (35 INSTANT-FEEDBACK QUESTIONS) -->
    <!-- ===================================================== -->
    <section id="view-quiz" class="app-view">
      <div class="view-bar">
        <button type="button" class="back-btn" data-nav="home">→ العودة للواجهة الرئيسية</button>
        <div style="display:flex;align-items:center;gap:10px;flex-wrap:wrap;">
          <span class="status-pill" style="margin:0;">الصحيحة: <strong id="qbScore" style="color:var(--green);">0 / 35</strong></span>
          <button type="button" id="qbReset" class="icon-btn">إعادة المحاولة</button>
        </div>
      </div>

      <div class="section-head">
        <div>
          <div class="section-kicker">التقييم الذاتي بإجابات وتصحيح فوري</div>
          <h2 class="section-title">بنك أسئلة الفصل الأول الشامل (35 سؤالاً بنمط الفاينل)</h2>
          <p class="section-sub">اضغط على أي خيار لتظهر لك النتيجة فوراً مع التفسير الأكاديمي الدقيق، ويمكنك تصفية الأسئلة حسب الدرس أو مراجعة أخطائك فقط.</p>
        </div>
      </div>

      <div class="filter-row" id="qbFilters">
        <button type="button" class="filter-pill active" data-filter="all">الكل (35)</button>
        <button type="button" class="filter-pill" data-filter="1">الدرس 1: ماهية المحاسبة</button>
        <button type="button" class="filter-pill" data-filter="2">الدرس 2: المصطلحات</button>
        <button type="button" class="filter-pill" data-filter="3">الدرس 3: الافتراضات والمبادئ</button>
        <button type="button" class="filter-pill" data-filter="4">الدرس 4: المعادلة</button>
        <button type="button" class="filter-pill" data-filter="5">الدرس 5: القوائم المالية</button>
        <button type="button" class="filter-pill" data-filter="6">الدرس 6: جودة المعلومات</button>
        <button type="button" class="filter-pill" data-filter="wrong">مراجعة الأخطاء فقط</button>
      </div>

      <div id="qbList"></div>
    </section>

    <!-- ===================================================== -->
    <!-- VIEW 6: UPGRADE TO FULL PLATFORM (9 SAR)              -->
    <!-- ===================================================== -->
    <section id="view-upgrade" class="app-view">
      <div class="view-bar">
        <button type="button" class="back-btn" data-nav="home">→ العودة للواجهة الرئيسية</button>
      </div>

      <div class="upgrade-card">
        <div>
          <div class="section-kicker">النسخة الكاملة — مبادئ المحاسبة المالية I</div>
          <h2 class="section-title" style="margin-bottom:10px;">افتح المنهج الكامل واستعد للفاينل</h2>
          <p style="margin:0;color:var(--text-secondary);font-size:0.95rem;">
            مصممة بنفس الجودة والهدوء البصري والشرح المفصّل الذي جرّبته في دروس الفصل الأول، لتغطي كافة متطلبات الفاينل في مكان واحد.
          </p>
          <ul class="upgrade-list">
            <li><span class="check-mark">✓</span><span>شرح مفصّل للفصول الخمسة كاملة (233 شريحة)</span></li>
            <li><span class="check-mark">✓</span><span>جميع المصطلحات الإنجليزية الـ 85 بالبطاقات والاختبار</span></li>
            <li><span class="check-mark">✓</span><span>دروس مستقلة مع خرائط مفاهيم بصرية لكل درس</span></li>
            <li><span class="check-mark">✓</span><span>مختبر القيود اليومية والترحيل والتسويات والإقفال</span></li>
            <li><span class="check-mark">✓</span><span>بنك أسئلة موسّع بتصحيح فوري + اختبار تجريبي للفاينل</span></li>
            <li><span class="check-mark">✓</span><span>خطة مراجعة منظمة + وضع ليلي ونهاري على جميع الأجهزة</span></li>
          </ul>
        </div>

        <div class="price-panel">
          <div style="font-size:0.84rem;font-weight:600;color:var(--accent);">الاشتراك الكامل للمقرر</div>
          <div class="price-amount">9 <span>ريال فقط</span></div>
          <div class="price-note">تفعيل لمرة واحدة · وصول كامل حتى انتهاء اختبار الفاينل</div>

          <div class="contact-stack">
            <a href="mailto:roshd440@gmail.com?subject=طلب%20تفعيل%20النسخة%20الكاملة%20-%20مبادئ%20المحاسبة%20المالية%20I" class="btn-primary">
              طلب التفعيل عبر البريد الإلكتروني
            </a>
            <button type="button" id="copyEmailBtn" class="btn-secondary">
              نسخ البريد: roshd440@gmail.com
            </button>
          </div>

          <div class="coordinator-box">
            <strong>أو عبر المنسّق المعتمد:</strong>
            يمكنك طلب تفعيل النسخة الكاملة مباشرة عبر <strong>المنسّق المعتمد لمنصة رُشد</strong> الذي وصلك منه هذا الرابط، أو بمراسلة البريد الرسمي أعلاه لتسلّم رابطك الخاص فوراً.
          </div>
        </div>
      </div>

      <div class="pledge-banner" style="margin-top:22px;" role="note">
        <div class="pledge-icon" aria-hidden="true">!</div>
        <div>
          <h3>تنبيه الاستخدام الشخصي</h3>
          <p>الاشتراك في النسخة الكاملة مخصص لطالب واحد فقط؛ يُرجى احترام المجهود الأكاديمي وعدم مشاركة ملف أو رابط النسخة المدفوعة مع الغير.</p>
        </div>
      </div>
    </section>

  </main>

  <!-- Locked Chapter Modal -->
  <div id="lockModal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="lockModalTitle">
    <div class="modal-box">
      <div class="modal-lock-badge" aria-hidden="true">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
      </div>
      <h3 id="lockModalTitle">هذا الفصل متاح في النسخة الكاملة</h3>
      <p id="lockModalDesc"></p>
      <div class="modal-actions">
        <button type="button" id="lockModalUpgrade" class="btn-primary">الانتقال لتفعيل النسخة الكاملة — 9 ريال</button>
        <button type="button" id="lockModalClose" class="btn-secondary">العودة للعينة المجانية</button>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="toast" role="status" aria-live="polite"></div>

  <footer class="site-footer">
    <div style="font-weight:700;color:var(--text);margin-bottom:4px;">منصة رُشد الأكاديمية | ROSHD ACADEMIC</div>
    <div>مبادئ المحاسبة المالية I — عينة معاينة مجانية (الفصل الأول + 15 مصطلحاً)</div>
    <div class="footer-links">
      <a href="mailto:roshd440@gmail.com">البريد الرسمي: roshd440@gmail.com</a>
      <button type="button" data-nav="upgrade">التفعيل عبر المنسّق المعتمد</button>
    </div>
  </footer>

  <script>
    (function () {
      'use strict';

      function loadStore(key, fallback) {
        try {
          var raw = localStorage.getItem(key);
          return raw ? JSON.parse(raw) : fallback;
        } catch (e) { return fallback; }
      }
      function saveStore(key, value) {
        try { localStorage.setItem(key, JSON.stringify(value)); } catch (e) {}
      }

      var toastTimer = null;
      function showToast(msg) {
        var el = document.getElementById('toast');
        el.textContent = msg;
        el.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(function () { el.classList.remove('show'); }, 2400);
      }

      var state = {
        view: 'home',
        activeLesson: 1,
        theme: loadStore('roshd_acc_theme', 'light'),
        completedSections: new Set(loadStore('roshd_acc_sections', [])),
        masteredTerms: new Set(loadStore('roshd_acc_terms', [])),
        quizAnswers: loadStore('roshd_acc_quiz_v2', {}),
        simStep: 0,
        clfIdx: 0, clfCat: null, clfNature: null, clfChecked: false, clfScore: 0,
        fcIdx: 0, fcFlipped: false, fcDir: 'en2ar',
        tqIdx: 0, tqOrder: [], tqScore: 0, tqLocked: false,
        activeFilter: 'all'
      };

      // ---------- Multi-View Router ----------
      var validViews = ['home', 'chapter1', 'labs', 'terms', 'quiz', 'upgrade'];
      function navigateTo(viewName) {
        if (validViews.indexOf(viewName) === -1) viewName = 'home';
        state.view = viewName;
        validViews.forEach(function (v) {
          var sec = document.getElementById('view-' + v);
          if (sec) sec.classList.toggle('active', v === viewName);
        });
        document.querySelectorAll('.nav-link').forEach(function (btn) {
          btn.classList.toggle('active', btn.getAttribute('data-nav') === viewName);
        });
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }
      document.querySelectorAll('[data-nav]').forEach(function (el) {
        el.addEventListener('click', function () { navigateTo(el.getAttribute('data-nav')); });
      });

      // ---------- Separated Lesson Switcher (Lessons 1–6) ----------
      function selectLesson(num) {
        state.activeLesson = num;
        for (var i = 1; i <= 6; i++) {
          var st = document.getElementById('lesson-stage-' + i);
          if (st) st.classList.toggle('active', i === num);
        }
        document.querySelectorAll('.lesson-tab').forEach(function (tab) {
          tab.classList.toggle('active', Number(tab.getAttribute('data-lesson')) === num);
        });
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }
      document.querySelectorAll('.lesson-tab').forEach(function (tab) {
        tab.addEventListener('click', function () { selectLesson(Number(tab.getAttribute('data-lesson'))); });
      });
      document.querySelectorAll('[data-goto-lesson]').forEach(function (btn) {
        btn.addEventListener('click', function () { selectLesson(Number(btn.getAttribute('data-goto-lesson'))); });
      });

      // ---------- Quick-Check Questions Inside Each Lesson ----------
      var qcData = {
        1: { ans: 0, ok: 'ممتاز! قررت SOCPA التبني عام 2012م وبدأ التطبيق الفعلي ابتداءً من عام 2017م.', err: 'الصحيح هو: التبني عام 2012م والتطبيق ابتداءً من عام 2017م (الشريحة 1.18).' },
        2: { ans: 1, ok: 'إجابة دقيقة! المسحوبات تخفّض حقوق الملكية مباشرة في قائمة الأرباح المبقاة ولا تدخل قائمة الدخل.', err: 'انتبه: المسحوبات ليست مصروفاً، لذا لا تؤثر على صافي الربح في قائمة الدخل بل تخفّض حقوق الملكية.' },
        3: { ans: 1, ok: 'أحسنت! افتراض ثبات وحدة القياس النقدي يفترض ثبات قيمة العملة ويتجاهل التضخم.', err: 'الصحيح هو افتراض ثبات وحدة القياس النقدي (Monetary Unit) الذي يتجاهل تغيّر القوة الشرائية والتضخم.' },
        4: { ans: 0, ok: 'صحيح تماماً! سداد الدائنين ينقص أصل النقدية وينقص التزام الدائنين فقط دون أثر على حقوق الملكية.', err: 'انتبه: سداد الدائنين ليس مصروفاً؛ بل ينقص النقدية (أصل) وينقص الدائنين (التزام) بالتساوي.' },
        5: { ans: 0, ok: 'ممتاز! عرض الأصول أولاً ثم الالتزامات وحقوق الملكية أسفلها هو «شكل التقرير».', err: 'الصحيح هو «شكل التقرير»، بينما عرضهما في جانبين متقابلين يُسمى «شكل الحساب».' },
        6: { ans: 0, ok: 'دقيق جداً! اتفاق أفراد مختلفين على تعبير معين هو تعريف «القابلية للتحقق» (Verifiability).', err: 'الصحيح هو «القابلية للتحقق»؛ أما المقارنة فتعني مقارنة القوائم عبر السنوات أو بين منشآت مختلفة.' }
      };
      document.querySelectorAll('[data-qc]').forEach(function (box) {
        var id = Number(box.getAttribute('data-qc'));
        var info = qcData[id];
        var opts = box.querySelectorAll('[data-qc-opt]');
        var rat = document.getElementById('qc-rat-' + id);
        opts.forEach(function (btn) {
          btn.addEventListener('click', function () {
            var idx = Number(btn.getAttribute('data-qc-opt'));
            opts.forEach(function (b) {
              b.disabled = true;
              var bi = Number(b.getAttribute('data-qc-opt'));
              if (bi === info.ans) b.classList.add('correct');
              else if (bi === idx) b.classList.add('wrong');
            });
            rat.innerHTML = '<strong>' + (idx === info.ans ? 'إجابة صحيحة: ' : 'توضيح: ') + '</strong>' + (idx === info.ans ? info.ok : info.err);
            rat.classList.add('show');
          });
        });
      });

      // ---------- Locked Chapter Modal ----------
      var lockedChaptersMeta = {
        '2': { title: 'الفصل الثاني: تحليل وتسجيل العمليات المالية (مقفل)', desc: 'يشمل 83 شريحة و14 مصطلحاً إنجليزياً: نظام القيد المزدوج، دفتر اليومية (القيد البسيط والمركب)، دليل الحسابات، الترحيل لدفتر الأستاذ (حرف T)، الترصيد، وميزان المراجعة مع مختبر القيود التفاعلي.' },
        '3': { title: 'الفصل الثالث: القوائم المالية (مقفل)', desc: 'يشمل 32 شريحة و16 مصطلحاً إنجليزياً: قائمة الدخل، قائمة الدخل الشامل، قائمة التغيرات في حقوق الملكية، وقائمة المركز المالي المبوبة (الأصول المتداولة والثابتة وغير الملموسة والالتزامات).' },
        '4': { title: 'الفصل الرابع: المحاسبة على أساس الاستحقاق (مقفل)', desc: 'يشمل 45 شريحة و11 مصطلحاً إنجليزياً: مبدأ المقابلة، الفرق بين الأساس النقدي وأساس الاستحقاق، وقيود التسويات الجردية للمقدمات والمستحقات (المصروفات والإيرادات المقدمة والمستحقة).' },
        '5': { title: 'الفصل الخامس: ورقة العمل وإكمال الدورة المحاسبية (مقفل)', desc: 'يشمل 11 شريحة: إعداد ورقة العمل، قيود الإقفال (Closing Entries) للحسابات المؤقتة، وميزان المراجعة بعد الإقفال لإكمال الدورة المحاسبية.' }
      };
      var lockModal = document.getElementById('lockModal');
      document.querySelectorAll('[data-locked-ch]').forEach(function (btn) {
        btn.addEventListener('click', function () {
          var info = lockedChaptersMeta[btn.getAttribute('data-locked-ch')];
          if (!info) return;
          document.getElementById('lockModalTitle').textContent = info.title;
          document.getElementById('lockModalDesc').textContent = info.desc;
          lockModal.classList.add('open');
        });
      });
      document.getElementById('lockModalClose').addEventListener('click', function () { lockModal.classList.remove('open'); });
      document.getElementById('lockModalUpgrade').addEventListener('click', function () { lockModal.classList.remove('open'); navigateTo('upgrade'); });
      lockModal.addEventListener('click', function (e) { if (e.target === lockModal) lockModal.classList.remove('open'); });

      // ---------- Copy Email ----------
      document.getElementById('copyEmailBtn').addEventListener('click', function () {
        var email = 'roshd440@gmail.com';
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(email).then(function () { showToast('تم نسخ البريد الإلكتروني: ' + email); }).catch(function () { fallbackCopy(email); });
        } else { fallbackCopy(email); }
      });
      function fallbackCopy(text) {
        var ta = document.createElement('textarea');
        ta.value = text; ta.style.position = 'fixed'; ta.style.opacity = '0';
        document.body.appendChild(ta); ta.select();
        try { document.execCommand('copy'); showToast('تم نسخ البريد الإلكتروني: ' + text); } catch (e) {}
        document.body.removeChild(ta);
      }

      // ---------- Theme Toggle ----------
      var htmlEl = document.documentElement;
      var themeIcon = document.getElementById('themeIcon');
      var themeLabel = document.getElementById('themeLabel');
      function applyTheme(t) {
        state.theme = t;
        htmlEl.setAttribute('data-theme', t);
        themeIcon.textContent = t === 'dark' ? '☀' : '☾';
        themeLabel.textContent = t === 'dark' ? 'نهاري' : 'ليلي';
        saveStore('roshd_acc_theme', t);
      }
      applyTheme(state.theme);
      document.getElementById('themeToggle').addEventListener('click', function () { applyTheme(state.theme === 'dark' ? 'light' : 'dark'); });

      // ---------- Live Countdown to Sunday 2026-12-27 1:00 PM (+03:00) ----------
      var examDate = new Date('2026-12-27T13:00:00+03:00').getTime();
      function updateCountdown() {
        var diff = examDate - Date.now();
        if (diff <= 0) {
          document.getElementById('cdDays').textContent = '0';
          document.getElementById('cdHours').textContent = '00';
          document.getElementById('cdMins').textContent = '00';
          document.getElementById('cdSecs').textContent = '00';
          return;
        }
        document.getElementById('cdDays').textContent = String(Math.floor(diff / 86400000));
        document.getElementById('cdHours').textContent = String(Math.floor((diff % 86400000) / 3600000)).padStart(2, '0');
        document.getElementById('cdMins').textContent = String(Math.floor((diff % 3600000) / 60000)).padStart(2, '0');
        document.getElementById('cdSecs').textContent = String(Math.floor((diff % 60000) / 1000)).padStart(2, '0');
      }
      updateCountdown();
      setInterval(updateCountdown, 1000);

      // ---------- Deepening Toggles ----------
      document.querySelectorAll('.depth-btn').forEach(function (btn) {
        btn.addEventListener('click', function () {
          var panel = document.getElementById(btn.getAttribute('data-toggle'));
          if (!panel) return;
          btn.classList.toggle('active', panel.classList.toggle('open'));
        });
      });

      // ---------- Lesson Completion ----------
      function renderSectionCompletions() {
        document.querySelectorAll('[data-complete-section]').forEach(function (btn) {
          var id = Number(btn.getAttribute('data-complete-section'));
          var done = state.completedSections.has(id);
          btn.classList.toggle('is-done', done);
          btn.textContent = done ? '✓ تم استيعاب الدرس' : 'أتممت استيعاب هذا الدرس';
          var checkSpan = document.getElementById('ltc-' + id);
          if (checkSpan) checkSpan.textContent = done ? '✓' : '';
          var tab = document.querySelector('.lesson-tab[data-lesson="' + id + '"]');
          if (tab) tab.classList.toggle('done', done);
        });
      }
      document.querySelectorAll('[data-complete-section]').forEach(function (btn) {
        btn.addEventListener('click', function () {
          var id = Number(btn.getAttribute('data-complete-section'));
          if (state.completedSections.has(id)) state.completedSections.delete(id);
          else state.completedSections.add(id);
          saveStore('roshd_acc_sections', Array.from(state.completedSections));
          renderSectionCompletions();
          updateReadiness();
        });
      });

      // ---------- Lab 1: Equation Simulator ----------
      var simTransactions = [
        { step: 1, title: 'العملية (1): تكوين منشأة استثمارية', text: 'في 1/1/2023م بدأ محمد أعماله باستثمار مبلغ 190,000 ريال في منشأة لخدمات الحاسب الآلي، حيث أودع المبلغ في البنك باسم المنشأة.', impact: 'أثر العملية: زيادة النقدية (+190,000) في الأصول، وزيادة رأس المال (+190,000) في حقوق الملكية.', deltas: { cash: 190000, capital: 190000 } },
        { step: 2, title: 'العملية (2): شراء أجهزة حاسب آلي بشيك', text: 'اشترت المنشأة أجهزة حاسب آلي بمبلغ 50,000 ريال بشيك.', impact: 'أثر العملية: زيادة الكمبيوتر (+50,000) ونقص النقدية (−50,000) — كلاهما ضمن الأصول فيبقى المجموع ثابتاً.', deltas: { cash: -50000, computer: 50000 } },
        { step: 3, title: 'العملية (3): شراء مهمات مكتبية على الحساب', text: 'قامت المنشأة بشراء مهمات مكتبية بمبلغ 8,000 ريال من مكتبة جرير على الحساب.', impact: 'أثر العملية: زيادة المهمات المكتبية (+8,000) في الأصول، وزيادة الدائنين (+8,000) في الالتزامات.', deltas: { supplies: 8000, payables: 8000 } },
        { step: 4, title: 'العملية (4): مسحوبات نقدية من قبل المالك', text: 'سحب محمد صاحب المنشأة مبلغ 2,000 ريال من نقدية المنشأة لاستخداماته الشخصية.', impact: 'أثر العملية: نقص النقدية (−2,000) في الأصول، ونقص الأرباح المبقاة/حقوق الملكية (−2,000) كمسحوبات.', deltas: { cash: -2000, retained: -2000 } },
        { step: 5, title: 'العملية (5): تقديم خدمات نقداً', text: 'استلمت المنشأة مبلغ 60,000 ريال نقداً من العملاء مقابل ما قدمته لهم من خدمات.', impact: 'أثر العملية: زيادة النقدية (+60,000) في الأصول، وزيادة الأرباح المبقاة/حقوق الملكية (+60,000) كإيرادات.', deltas: { cash: 60000, retained: 60000 } },
        { step: 6, title: 'العملية (6): مصروف إعلان على الحساب', text: 'تم استلام فاتورة بمبلغ 2,000 ريال من جريدة المدينة المنورة مقابل مصروف الإعلان عن افتتاح المنشأة.', impact: 'أثر العملية: زيادة الدائنين (+2,000) في الالتزامات، ونقص حقوق الملكية (−2,000) كمصروف إعلان.', deltas: { payables: 2000, retained: -2000 } },
        { step: 7, title: 'العملية (7): تقديم خدمات نقداً وعلى الحساب', text: 'قدمت المنشأة خدمات للعملاء بمقدار 30,000 ريال، حصّلت منها 20,000 ريال نقداً والباقي 10,000 ريال على الحساب.', impact: 'أثر العملية: زيادة النقدية (+20,000) وزيادة المدينين (+10,000) في الأصول، وزيادة حقوق الملكية (+30,000) كإيرادات.', deltas: { cash: 20000, receivables: 10000, retained: 30000 } },
        { step: 8, title: 'العملية (8): دفع مصروفات بشيك', text: 'دفعت المنشأة المصروفات التالية بشيك: 2,000 ريال إيجار شهري، 7,000 ريال رواتب، 1,000 ريال ماء وكهرباء (الإجمالي 10,000 ريال).', impact: 'أثر العملية: نقص النقدية (−10,000) في الأصول، ونقص حقوق الملكية (−10,000) كمصروفات.', deltas: { cash: -10000, retained: -10000 } },
        { step: 9, title: 'العملية (9): سداد المستحق للدائنين', text: 'سددت المنشأة المستحق لجريدة المدينة المنورة مقابل مصروف الإعلان وقدره 2,000 ريال بشيك.', impact: 'أثر العملية: نقص النقدية (−2,000) في الأصول، ونقص الدائنين (−2,000) في الالتزامات (لا أثر على حقوق الملكية).', deltas: { cash: -2000, payables: -2000 } },
        { step: 10, title: 'العملية (10): تحصيل نقدي من المدينين', text: 'تسلّمت المنشأة 6,000 ريال نقداً كجزء من المستحق على المدينين.', impact: 'أثر العملية: زيادة النقدية (+6,000) ونقص المدينين (−6,000) في الأصول؛ والرصيد النهائي المتوازن = 274,000 ريال.', deltas: { cash: 6000, receivables: -6000 } }
      ];
      var simColsMeta = [
        { key: 'cash', name: 'النقدية', cat: 'أصل' }, { key: 'computer', name: 'الكمبيوتر', cat: 'أصل' },
        { key: 'supplies', name: 'مهمات مكتبية', cat: 'أصل' }, { key: 'receivables', name: 'المدينون', cat: 'أصل' },
        { key: 'payables', name: 'الدائنون', cat: 'التزام' }, { key: 'capital', name: 'رأس المال', cat: 'حقوق ملكية' },
        { key: 'retained', name: 'الأرباح المبقاة', cat: 'حقوق ملكية' }
      ];
      function fmtNum(n) { return n.toLocaleString('en-US'); }
      function renderSim() {
        var balances = { cash: 0, computer: 0, supplies: 0, receivables: 0, payables: 0, capital: 0, retained: 0 };
        for (var i = 0; i <= state.simStep; i++) {
          var d = simTransactions[i].deltas;
          Object.keys(d).forEach(function (k) { balances[k] += d[k]; });
        }
        var curr = simTransactions[state.simStep];
        document.getElementById('simTitle').textContent = curr.title;
        document.getElementById('simText').textContent = curr.text;
        document.getElementById('simImpact').textContent = curr.impact;
        document.getElementById('simAssetsTotal').textContent = fmtNum(balances.cash + balances.computer + balances.supplies + balances.receivables) + ' ريال';
        document.getElementById('simLiabEqTotal').textContent = fmtNum(balances.payables + balances.capital + balances.retained) + ' ريال';

        var pillsWrap = document.getElementById('simStepPills');
        pillsWrap.innerHTML = '';
        simTransactions.forEach(function (t, idx) {
          var b = document.createElement('button');
          b.type = 'button';
          b.className = 'step-pill' + (idx === state.simStep ? ' active' : (idx < state.simStep ? ' visited' : ''));
          b.textContent = String(t.step);
          b.addEventListener('click', function () { state.simStep = idx; renderSim(); });
          pillsWrap.appendChild(b);
        });
        var colsWrap = document.getElementById('simColumns');
        colsWrap.innerHTML = '';
        simColsMeta.forEach(function (c) {
          var delta = curr.deltas[c.key] || 0;
          var div = document.createElement('div');
          div.className = 'eq-col' + (delta !== 0 ? ' changed' : '');
          div.innerHTML =
            '<div class="eq-col-cat">' + c.cat + '</div>' +
            '<div class="eq-col-name">' + c.name + '</div>' +
            '<div class="eq-col-val">' + fmtNum(balances[c.key]) + '</div>' +
            '<div class="eq-col-delta ' + (delta > 0 ? 'delta-pos' : (delta < 0 ? 'delta-neg' : '')) + '">' + (delta > 0 ? ('+' + fmtNum(delta)) : (delta < 0 ? ('−' + fmtNum(Math.abs(delta))) : '')) + '</div>';
          colsWrap.appendChild(div);
        });
        document.getElementById('simPrev').disabled = state.simStep === 0;
        document.getElementById('simNext').disabled = state.simStep === simTransactions.length - 1;
      }
      document.getElementById('simPrev').addEventListener('click', function () { if (state.simStep > 0) { state.simStep--; renderSim(); } });
      document.getElementById('simNext').addEventListener('click', function () { if (state.simStep < simTransactions.length - 1) { state.simStep++; renderSim(); } });
      document.getElementById('simReset').addEventListener('click', function () { state.simStep = 0; renderSim(); });

      // ---------- Lab 2: Account Classifier ----------
      var clfItems = [
        { name: 'النقدية', hint: 'الأموال المتاحة في البنك أو الصندوق.', cat: 'أصل', nature: 'مدين', exp: 'النقدية أصل متداول يقع في الجانب الأيمن لمعادلة المحاسبة، لذا طبيعتها مدينة.' },
        { name: 'الدائنون', hint: 'مبالغ مستحقة على المنشأة لصالح الموردين بسبب الشراء على الحساب.', cat: 'التزام', nature: 'دائن', exp: 'الدائنون التزام متداول (حقوق الغير) يقع في الجانب الأيسر، لذا طبيعته دائنة.' },
        { name: 'رأس المال', hint: 'الأموال التي استثمرها المالك لبدء نشاط المنشأة.', cat: 'حقوق ملكية', nature: 'دائن', exp: 'رأس المال من عناصر حقوق الملكية في الجانب الأيسر، لذا طبيعته دائنة.' },
        { name: 'إيراد الخدمات', hint: 'المقابل الذي تحققه المنشأة من تقديم خدماتها للعملاء.', cat: 'إيراد', nature: 'دائن', exp: 'الإيرادات تزيد حقوق الملكية وتقع في الجانب الأيسر المعدّل، لذا طبيعتها دائنة.' },
        { name: 'مصروف الإيجار', hint: 'قيمة استئجار مقر المنشأة لمزاولة النشاط.', cat: 'مصروف', nature: 'مدين', exp: 'المصروفات تنقص حقوق الملكية وتنتقل للجانب الأيمن في المعادلة المعدّلة، لذا طبيعتها مدينة.' },
        { name: 'المسحوبات الشخصية', hint: 'مبالغ نقدية أو عينية يسحبها المالك لاستخدامه الشخصي.', cat: 'مسحوبات', nature: 'مدين', exp: 'المسحوبات تنقص حقوق الملكية وتقع في الجانب الأيمن المعدّل، لذا طبيعتها مدينة.' },
        { name: 'المدينون', hint: 'حقوق المنشأة طرف العملاء مقابل خدمات قُدّمت على الحساب.', cat: 'أصل', nature: 'مدين', exp: 'المدينون يمثلون حقوقاً للمنشأة طرف الغير، فهم أصل متداول وطبيعتهم مدينة.' },
        { name: 'أجهزة الحاسب الآلي (للاستخدام)', hint: 'أجهزة اشتُريت لاستخدامها في أعمال المنشأة لفترة طويلة.', cat: 'أصل', nature: 'مدين', exp: 'أجهزة الحاسب للاستخدام تُعد أصلاً ثابتاً (طويل الأجل) وطبيعتها مدينة.' },
        { name: 'قرض يستحق بعد 5 سنوات', hint: 'تمويل حصلت عليه المنشأة من البنك يُسدد بعد خمس سنوات.', cat: 'التزام', nature: 'دائن', exp: 'القرض طويل الأجل التزام على المنشأة لصالح الغير وطبيعته دائنة.' },
        { name: 'مصروف الرواتب والأجور', hint: 'ما تدفعه المنشأة للموظفين مقابل عملهم خلال الفترة.', cat: 'مصروف', nature: 'مدين', exp: 'الرواتب من المصروفات التشغيلية وتقع في الجانب الأيمن ذي الطبيعة المدينة.' }
      ];
      var clfCats = ['أصل', 'التزام', 'حقوق ملكية', 'إيراد', 'مصروف', 'مسحوبات'];
      var clfNatures = ['مدين', 'دائن'];
      function renderClf() {
        var item = clfItems[state.clfIdx];
        document.getElementById('clfCounter').textContent = 'حساب ' + (state.clfIdx + 1) + ' من ' + clfItems.length;
        document.getElementById('clfScore').textContent = state.clfScore + ' / ' + clfItems.length;
        document.getElementById('clfName').textContent = item.name;
        document.getElementById('clfHint').textContent = item.hint;
        var catWrap = document.getElementById('clfCatChoices');
        catWrap.innerHTML = '';
        clfCats.forEach(function (c) {
          var b = document.createElement('button');
          b.type = 'button'; b.className = 'choice-pill' + (state.clfCat === c ? ' selected' : '');
          b.textContent = c; b.disabled = state.clfChecked;
          b.addEventListener('click', function () { state.clfCat = c; renderClf(); });
          catWrap.appendChild(b);
        });
        var natWrap = document.getElementById('clfNatureChoices');
        natWrap.innerHTML = '';
        clfNatures.forEach(function (n) {
          var b = document.createElement('button');
          b.type = 'button'; b.className = 'choice-pill' + (state.clfNature === n ? ' selected' : '');
          b.textContent = 'طبيعة ' + n + 'ة (' + n + ')'; b.disabled = state.clfChecked;
          b.addEventListener('click', function () { state.clfNature = n; renderClf(); });
          natWrap.appendChild(b);
        });
        document.getElementById('clfCheck').disabled = state.clfChecked || !state.clfCat || !state.clfNature;
        document.getElementById('clfNext').style.display = (state.clfChecked && state.clfIdx < clfItems.length - 1) ? 'inline-flex' : 'none';
      }
      document.getElementById('clfCheck').addEventListener('click', function () {
        if (state.clfChecked || !state.clfCat || !state.clfNature) return;
        state.clfChecked = true;
        var item = clfItems[state.clfIdx];
        var ok = (state.clfCat === item.cat && state.clfNature === item.nature);
        if (ok) state.clfScore++;
        var fb = document.getElementById('clfFeedback');
        fb.className = 'feedback-box show ' + (ok ? 'ok' : 'err');
        fb.innerHTML = (ok ? '<strong>إجابة صحيحة:</strong> ' : '<strong>الإجابة الدقيقة هي (' + item.cat + ' — طبيعة ' + item.nature + 'ة):</strong> ') + item.exp;
        renderClf();
      });
      document.getElementById('clfNext').addEventListener('click', function () {
        if (state.clfIdx < clfItems.length - 1) {
          state.clfIdx++; state.clfCat = null; state.clfNature = null; state.clfChecked = false;
          document.getElementById('clfFeedback').className = 'feedback-box'; renderClf();
        }
      });
      document.getElementById('clfReset').addEventListener('click', function () {
        state.clfIdx = 0; state.clfCat = null; state.clfNature = null; state.clfChecked = false; state.clfScore = 0;
        document.getElementById('clfFeedback').className = 'feedback-box'; renderClf();
      });

      // ---------- 15 Free English Terms ----------
      var freeTerms = [
        { id: 1, en: 'Accounting in Business', ar: 'المحاسبة في الأعمال', slide: '1' },
        { id: 2, en: 'Accounting', ar: 'المحاسبة', slide: '4' },
        { id: 3, en: 'Accounting objective', ar: 'هدف المحاسبة', slide: '7' },
        { id: 4, en: 'Proprietorship', ar: 'المنشآت الفردية', slide: '8' },
        { id: 5, en: 'Partnership', ar: 'شركات الأشخاص', slide: '8' },
        { id: 6, en: 'Corporation', ar: 'شركات الأموال', slide: '9' },
        { id: 7, en: 'External users', ar: 'المستخدمون الخارجيون', slide: '12' },
        { id: 8, en: 'Internal users', ar: 'المستخدمون الداخليون', slide: '13' },
        { id: 9, en: 'Financial Accounting', ar: 'المحاسبة المالية', slide: '14' },
        { id: 10, en: 'Managerial Accounting', ar: 'المحاسبة الإدارية', slide: '15' },
        { id: 11, en: 'Bookkeeping', ar: 'إمساك الدفاتر', slide: '17' },
        { id: 12, en: 'Accounting Standards', ar: 'معايير المحاسبة', slide: '18' },
        { id: 13, en: 'Saudi Organization for Certified Public Accountants (SOCPA)', ar: 'الهيئة السعودية للمراجعين والمحاسبين', slide: '18' },
        { id: 14, en: 'International Financial Reporting Standard (IFRS)', ar: 'المعايير الدولية للتقرير المالي', slide: '18، 60' },
        { id: 15, en: 'International Accounting Standards Board (IASB)', ar: 'مجلس معايير المحاسبة الدولية', slide: '18' }
      ];
      function speakEnglish(text) {
        try {
          if (!('speechSynthesis' in window)) return;
          window.speechSynthesis.cancel();
          var u = new SpeechSynthesisUtterance(text); u.lang = 'en-US'; u.rate = 0.92;
          window.speechSynthesis.speak(u);
        } catch (e) {}
      }
      function toggleMastered(id) {
        if (state.masteredTerms.has(id)) state.masteredTerms.delete(id);
        else state.masteredTerms.add(id);
        saveStore('roshd_acc_terms', Array.from(state.masteredTerms));
        renderTermsTable(); renderFlashcard(); updateReadiness();
      }
      function renderTermsTable() {
        var q = (document.getElementById('termSearch').value || '').trim().toLowerCase();
        var tbody = document.getElementById('termsTableBody');
        tbody.innerHTML = '';
        document.getElementById('termsMasteredLabel').textContent = state.masteredTerms.size + ' / ' + freeTerms.length;
        freeTerms.filter(function (t) { return !q || t.en.toLowerCase().indexOf(q) !== -1 || t.ar.indexOf(q) !== -1; }).forEach(function (t) {
          var tr = document.createElement('tr');
          var done = state.masteredTerms.has(t.id);
          tr.innerHTML =
            '<td><strong>' + t.id + '</strong></td>' +
            '<td style="direction:ltr;text-align:right;font-weight:600;color:var(--text);">' + t.en + '</td>' +
            '<td>' + t.ar + '</td><td>' + t.slide + '</td>' +
            '<td style="display:flex;gap:6px;flex-wrap:wrap;">' +
              '<button type="button" class="speak-btn" data-speak="' + t.id + '">نطق</button>' +
              '<button type="button" class="speak-btn" data-master="' + t.id + '" style="' + (done ? 'background:var(--green-soft);border-color:var(--green);color:var(--green);' : '') + '">' + (done ? '✓ مُتقَن' : 'تحديد كمتقن') + '</button>' +
            '</td>';
          tbody.appendChild(tr);
        });
        tbody.querySelectorAll('[data-speak]').forEach(function (b) {
          b.addEventListener('click', function () { var item = freeTerms.find(function (x) { return x.id === Number(b.getAttribute('data-speak')); }); if (item) speakEnglish(item.en); });
        });
        tbody.querySelectorAll('[data-master]').forEach(function (b) {
          b.addEventListener('click', function () { toggleMastered(Number(b.getAttribute('data-master'))); });
        });
      }
      document.getElementById('termSearch').addEventListener('input', renderTermsTable);

      function renderFlashcard() {
        var t = freeTerms[state.fcIdx];
        document.getElementById('fcBadge').textContent = 'بطاقة ' + (state.fcIdx + 1) + ' من ' + freeTerms.length + ' · شريحة ' + t.slide;
        var front = state.fcDir === 'en2ar' ? t.en : t.ar;
        var back = state.fcDir === 'en2ar' ? t.ar : t.en;
        var mainEl = document.getElementById('fcMain');
        mainEl.textContent = state.fcFlipped ? back : front;
        mainEl.style.direction = (state.fcFlipped ? (state.fcDir === 'en2ar' ? 'rtl' : 'ltr') : (state.fcDir === 'en2ar' ? 'ltr' : 'rtl'));
        document.getElementById('fcSub').textContent = state.fcFlipped ? 'اضغط للعودة إلى الوجه الأمامي' : 'اضغط على البطاقة لإظهار المقابل';
        var mBtn = document.getElementById('fcMasterToggle');
        var done = state.masteredTerms.has(t.id);
        mBtn.classList.toggle('is-done', done);
        mBtn.textContent = done ? '✓ مُتقَن' : 'تحديد كـ «مُتقَن»';
      }
      document.getElementById('fcCard').addEventListener('click', function () { state.fcFlipped = !state.fcFlipped; renderFlashcard(); });
      document.getElementById('fcPrev').addEventListener('click', function () { state.fcIdx = (state.fcIdx - 1 + freeTerms.length) % freeTerms.length; state.fcFlipped = false; renderFlashcard(); });
      document.getElementById('fcNext').addEventListener('click', function () { state.fcIdx = (state.fcIdx + 1) % freeTerms.length; state.fcFlipped = false; renderFlashcard(); });
      document.getElementById('fcDirBtn').addEventListener('click', function () {
        state.fcDir = state.fcDir === 'en2ar' ? 'ar2en' : 'en2ar'; state.fcFlipped = false;
        document.getElementById('fcDirBtn').textContent = state.fcDir === 'en2ar' ? 'الاتجاه: إنجليزي ← عربي' : 'الاتجاه: عربي ← إنجليزي'; renderFlashcard();
      });
      document.getElementById('fcSpeakBtn').addEventListener('click', function () { speakEnglish(freeTerms[state.fcIdx].en); });
      document.getElementById('fcMasterToggle').addEventListener('click', function () { toggleMastered(freeTerms[state.fcIdx].id); });

      function initTermsQuiz() { state.tqOrder = freeTerms.slice().sort(function () { return Math.random() - 0.5; }); state.tqIdx = 0; state.tqScore = 0; state.tqLocked = false; renderTermsQuiz(); }
      function renderTermsQuiz() {
        var t = state.tqOrder[state.tqIdx];
        document.getElementById('tqProgress').textContent = 'السؤال ' + (state.tqIdx + 1) + ' من ' + state.tqOrder.length + ' · النتيجة: ' + state.tqScore;
        document.getElementById('tqTerm').textContent = t.en;
        document.getElementById('tqFeedback').className = 'feedback-box';
        document.getElementById('tqNext').style.display = 'none';
        state.tqLocked = false;
        var opts = freeTerms.filter(function (x) { return x.id !== t.id; }).sort(function () { return Math.random() - 0.5; }).slice(0, 3).concat([t]).sort(function () { return Math.random() - 0.5; });
        var optWrap = document.getElementById('tqOptions');
        optWrap.innerHTML = '';
        opts.forEach(function (o) {
          var b = document.createElement('button');
          b.type = 'button'; b.className = 'q-opt'; b.textContent = o.ar;
          b.addEventListener('click', function () {
            if (state.tqLocked) return;
            state.tqLocked = true;
            var ok = o.id === t.id;
            if (ok) { state.tqScore++; b.classList.add('correct'); }
            else { b.classList.add('wrong'); optWrap.querySelectorAll('.q-opt').forEach(function (el) { if (el.textContent === t.ar) el.classList.add('correct'); }); }
            var fb = document.getElementById('tqFeedback');
            fb.className = 'feedback-box show ' + (ok ? 'ok' : 'err');
            fb.innerHTML = ok ? '<strong>إجابة صحيحة!</strong> (شريحة ' + t.slide + ')' : '<strong>الإجابة الصحيحة:</strong> ' + t.ar + ' (شريحة ' + t.slide + ')';
            if (state.tqIdx < state.tqOrder.length - 1) document.getElementById('tqNext').style.display = 'inline-flex';
            else document.getElementById('tqProgress').textContent = 'اكتمل الاختبار — النتيجة النهائية: ' + state.tqScore + ' / ' + state.tqOrder.length;
          });
          optWrap.appendChild(b);
        });
      }
      document.getElementById('tqNext').addEventListener('click', function () { if (state.tqIdx < state.tqOrder.length - 1) { state.tqIdx++; renderTermsQuiz(); } });
      document.getElementById('tqRestart').addEventListener('click', initTermsQuiz);
      document.querySelectorAll('[data-term-mode]').forEach(function (btn) {
        btn.addEventListener('click', function () {
          var mode = btn.getAttribute('data-term-mode');
          document.querySelectorAll('[data-term-mode]').forEach(function (b) { b.classList.toggle('active', b === btn); });
          document.getElementById('termsTableView').style.display = mode === 'table' ? 'block' : 'none';
          document.getElementById('termsCardsView').style.display = mode === 'cards' ? 'block' : 'none';
          document.getElementById('termsQuizView').style.display = mode === 'quiz' ? 'block' : 'none';
          if (mode === 'quiz' && state.tqOrder.length === 0) initTermsQuiz();
        });
      });

      // ---------- Expanded 35-Question Instant-Feedback Bank ----------
      var questions = [
        // Lesson 1 (8 Qs)
        { id: 1, sec: '1', secName: 'ماهية المحاسبة', stem: 'أيّ من الأنشطة التالية لا يُعد من الأنشطة الرئيسية الثلاثة للمحاسبة؟', opts: ['تحديد الأحداث الاقتصادية', 'تسجيل العمليات المالية في الدفاتر', 'تعيين الموظفين وإدارة الموارد البشرية', 'توصيل المعلومات المالية إلى المستفيدين'], ans: 2, exp: 'الأنشطة الرئيسية الثلاثة للمحاسبة هي: التحديد، والتسجيل، والتوصيل؛ أما تعيين الموظفين فقرار إداري غير مالي.' },
        { id: 2, sec: '1', secName: 'ماهية المحاسبة', stem: 'يُعد «قرار تعيين موظف جديد» من وجهة النظر المحاسبية:', opts: ['عملية مالية يجب تسجيلها فوراً', 'عملية غير مالية يتم تجاهلها محاسبياً', 'أصلاً ثابتاً للمنشأة', 'التزاماً طويل الأجل'], ans: 1, exp: 'قرار تعيين موظف مثال صريح في الشريحة (1.6) على العمليات غير المالية التي يتم تجاهلها محاسبياً.' },
        { id: 3, sec: '1', secName: 'ماهية المحاسبة', stem: 'أيّ من أنواع الوحدات الاقتصادية التالية تتمتع بشخصية قانونية مستقلة ومسؤولية محدودة لملاكها؟', opts: ['المنشآت الفردية', 'شركات الأشخاص', 'شركات الأموال (الشركات المساهمة)', 'المنشآت الفردية وشركات الأشخاص معاً'], ans: 2, exp: 'شركات الأموال (المساهمة) لها شخصية قانونية مستقلة ومسؤولية المساهم محدودة بقيمة أسهمه فقط.' },
        { id: 4, sec: '1', secName: 'ماهية المحاسبة', stem: 'وفقاً لشرائح المقرر، يُصنّف المستثمرون والملاك والدائنون (البنوك والموردون) ضمن:', opts: ['المستخدمين الداخليين', 'المستخدمين الخارجيين', 'إدارة الإنتاج والتسويق', 'مستخدمي المحاسبة الإدارية فقط'], ans: 1, exp: 'المستثمرون والملاك والدائنون والأجهزة الحكومية (كمصلحة الزكاة والدخل) يُصنّفون ضمن المستخدمين الخارجيين.' },
        { id: 5, sec: '1', secName: 'ماهية المحاسبة', stem: 'ما الفرق الدقيق بين المحاسبة وإمساك الدفاتر (Bookkeeping)؟', opts: ['إمساك الدفاتر أشمل من المحاسبة', 'إمساك الدفاتر يقتصر على تسجيل العمليات المالية فقط وهو جزء من المحاسبة', 'لا يوجد أي فرق بينهما', 'إمساك الدفاتر يقتصر على التقارير الإدارية'], ans: 1, exp: 'إمساك الدفاتر يمثل أبسط أجزاء المعرفة المحاسبية ويقتصر على التسجيل فقط، بينما المحاسبة تشمل التحديد والتسجيل والإفصاح والتوصيل.' },
        { id: 6, sec: '1', secName: 'ماهية المحاسبة', stem: 'في أي عام قررت الهيئة السعودية للمراجعين والمحاسبين (SOCPA) تبني معايير IFRS، ومتى بدأ التطبيق؟', opts: ['التبني 2010م والتطبيق 2015م', 'التبني 2012م والتطبيق 2017م', 'التبني 2015م والتطبيق 2020م', 'التبني 2017م والتطبيق 2019م'], ans: 1, exp: 'قررت SOCPA عام 2012م تبني معايير IFRS الصادرة عن IASB، وبدأ التطبيق ابتداءً من عام 2017م.' },
        { id: 7, sec: '1', secName: 'ماهية المحاسبة', stem: 'المنشآت التي يقوم نشاطها على الشراء والبيع المباشر للسلع دون إجراء أي تغييرات عليها هي:', opts: ['المنشآت الخدمية', 'المنشآت التجارية', 'المنشآت الصناعية', 'الوحدات غير الهادفة للربح'], ans: 1, exp: 'المنشآت التجارية تشتري السلع وتبيعها مباشرة دون تغيير، بخلاف الصناعية التي تحوّل المواد الخام لسلع.' },
        { id: 8, sec: '1', secName: 'ماهية المحاسبة', stem: 'صح أم خطأ: في شركات الأشخاص يكون كل شريك مسؤولاً مسؤولية محدودة بقيمة حصته فقط.', opts: ['صحيح', 'خطأ'], ans: 1, exp: 'خطأ؛ في شركات الأشخاص لا يوجد فاصل قانوني ويكون كل شريك مسؤولاً مسؤولية «غير محدودة» حتى في أمواله الخاصة.' },

        // Lesson 2 (6 Qs)
        { id: 9, sec: '2', secName: 'المصطلحات الأساسية', stem: 'الأصول المتداولة هي النقدية والأصول التي تُحوَّل إلى نقدية خلال فترة النشاط العادي أو سنة مالية:', opts: ['أيهما أقصر', 'أيهما أطول', 'لا تقل عن 5 سنوات', 'خلال شهر واحد فقط'], ans: 1, exp: 'القاعدة الدقيقة في الشريحة 1.21: خلال فترة النشاط العادي أو سنة مالية «أيهما أطول».' },
        { id: 10, sec: '2', secName: 'المصطلحات الأساسية', stem: 'شراء منشأة لأجهزة كهربائية بغرض الإتجار فيها وإعادة بيعها للغير يُصنّف ضمن:', opts: ['الأصول الثابتة', 'الأصول المتداولة', 'الالتزامات المتداولة', 'المسحوبات'], ans: 1, exp: 'ما يُشترى بغرض إعادة البيع يُصنّف ضمن الأصول المتداولة، أما ما يُقتنى للاستخدام الطويل فأصل ثابت.' },
        { id: 11, sec: '2', secName: 'المصطلحات الأساسية', stem: 'أيّ من العناصر التالية يؤدي إلى «زيادة» حقوق الملكية؟', opts: ['المصروفات', 'المسحوبات', 'الإيرادات', 'سداد الدائنين'], ans: 2, exp: 'الإيرادات تزيد حقوق الملكية، بينما المصروفات والمسحوبات تنقصها.' },
        { id: 12, sec: '2', secName: 'المصطلحات الأساسية', stem: 'إذا بلغت إيرادات منشأة خلال الفترة 120,000 ريال ومصروفاتها 145,000 ريال، فإن نتيجة النشاط هي:', opts: ['صافي ربح 25,000 ريال', 'صافي خسارة 25,000 ريال', 'صافي ربح 265,000 ريال', 'لا ربح ولا خسارة'], ans: 1, exp: 'نتيجة النشاط = 120,000 − 145,000 = −25,000 ريال (صافي خسارة).' },
        { id: 13, sec: '2', secName: 'المصطلحات الأساسية', stem: 'القروض التي تستحق السداد بعد 5 سنوات تُصنّف ضمن:', opts: ['الأصول الثابتة', 'الالتزامات المتداولة', 'الالتزامات طويلة الأجل (الثابتة)', 'حقوق الملكية'], ans: 2, exp: 'المبالغ المستحقة بعد فترة تزيد عن السنة المالية الواحدة تُعد التزامات ثابتة (طويلة الأجل).' },
        { id: 14, sec: '2', secName: 'المصطلحات الأساسية', stem: 'صح أم خطأ: تتضمن حقوق الملكية رأس المال والأرباح المحتجزة (المبقاة).', opts: ['صحيح', 'خطأ'], ans: 0, exp: 'صحيح؛ تتضمن حقوق الملكية رأس المال المستثمر من المالك والأرباح المحتجزة التي لم يسحبها.' },

        // Lesson 3 (5 Qs)
        { id: 15, sec: '3', secName: 'الافتراضات والمبادئ', stem: 'تسجيل الأصول بتكلفة شرائها وعدم تعديل قيمتها لاحقاً بتغير الأسعار السوقية يعبّر عن مبدأ:', opts: ['الإفصاح', 'التكلفة التاريخية', 'الفترة المحاسبية', 'الوحدة المحاسبية'], ans: 1, exp: 'مبدأ التكلفة التاريخية (Historical Cost) يقضي بتسجيل الأصول بتكلفة الحصول عليها وعدم تعديلها بتغيرات السوق.' },
        { id: 16, sec: '3', secName: 'الافتراضات والمبادئ', stem: 'أيّ افتراض محاسبي يتجاهل العوامل الاقتصادية التي تغيّر قيمة النقد مع الزمن مثل التضخم؟', opts: ['افتراض الاستمرارية', 'افتراض الفترة المحاسبية', 'افتراض ثبات وحدة القياس النقدي', 'افتراض الوحدة المحاسبية'], ans: 2, exp: 'افتراض ثبات وحدة القياس النقدي (Monetary Unit) يتجاهل التضخم ويفترض ثبات قيمة العملة.' },
        { id: 17, sec: '3', secName: 'الافتراضات والمبادئ', stem: 'يترتب على افتراض «الاستمرارية» (Going concern):', opts: ['تصفية المنشأة في نهاية كل سنة', 'ظهور الأصول بتكلفة شرائها وتجاهل تغيرات الأسعار', 'دمج أموال المالك بأموال المنشأة', 'إلغاء إعداد القوائم المالية'], ans: 1, exp: 'الاستمرارية تعني بقاء المنشأة لأجل غير محدد، فيترتب عليها تطبيق التكلفة التاريخية وتجاهل قيم التصفية.' },
        { id: 18, sec: '3', secName: 'الافتراضات والمبادئ', stem: 'تقسيم حياة المنشأة إلى فترات مالية متساوية (شهر أو ربع سنة أو سنة) للتقرير الدوري هو:', opts: ['مبدأ الإفصاح', 'افتراض الفترة المحاسبية', 'مفهوم الوحدة المحاسبية', 'مبدأ التكلفة التاريخية'], ans: 1, exp: 'افتراض الفترة المحاسبية (Accounting Period) يقسّم حياة المنشأة إلى فترات متساوية لإصدار التقارير المالية.' },
        { id: 19, sec: '3', secName: 'الافتراضات والمبادئ', stem: 'توصيل كافة البيانات والمعلومات الهامة والضرورية لمستخدمي القوائم المالية يُعرف بـ:', opts: ['الإفصاح (Disclosure)', 'الاستمرارية', 'التكلفة التاريخية', 'إمساك الدفاتر'], ans: 0, exp: 'الإفصاح (Disclosure) يعني توصيل كافة المعلومات الهامة والضرورية لمستخدمي القوائم المالية.' },

        // Lesson 4 (7 Qs)
        { id: 20, sec: '4', secName: 'معادلة المحاسبة', stem: 'لماذا تظهر الالتزامات قبل حقوق الملكية في معادلة المحاسبة (الأصول = الالتزامات + حقوق الملكية)؟', opts: ['لأن الالتزامات أكبر مبلغاً دائماً', 'لأن أولوية السداد يجب أن تكون للالتزامات', 'لأن حقوق الملكية غير مهمة', 'بسبب الترتيب الأبجدي فقط'], ans: 1, exp: 'تظهر الالتزامات قبل حقوق الملكية لأن أولوية السداد تكون للالتزامات (حقوق الغير).' },
        { id: 21, sec: '4', secName: 'معادلة المحاسبة', stem: 'إذا بلغ إجمالي أصول منشأة 450,000 ريال وإجمالي التزاماتها 130,000 ريال، فإن حقوق الملكية تساوي:', opts: ['580,000 ريال', '320,000 ريال', '130,000 ريال', '450,000 ريال'], ans: 1, exp: 'حقوق الملكية = الأصول (450,000) − الالتزامات (130,000) = 320,000 ريال.' },
        { id: 22, sec: '4', secName: 'معادلة المحاسبة', stem: 'ما أثر «شراء أجهزة حاسب آلي بمبلغ 50,000 ريال بشيك» على معادلة المحاسبة؟', opts: ['زيادة الأصول وزيادة الالتزامات بـ 50,000', 'زيادة أصل ونقص أصل آخر بـ 50,000 دون تغيّر إجمالي الأصول', 'نقص الأصول ونقص حقوق الملكية بـ 50,000', 'زيادة الالتزامات ونقص حقوق الملكية'], ans: 1, exp: 'يزيد أصل الكمبيوتر (+50,000) وينقص أصل النقدية (−50,000)، فيبقى إجمالي الأصول ثابتاً.' },
        { id: 23, sec: '4', secName: 'معادلة المحاسبة', stem: 'في المعادلة المحاسبية المعدّلة، أيّ مجموعة من الحسابات التالية جميعها «ذات طبيعة مدينة»؟', opts: ['الأصول، الالتزامات، الإيرادات', 'الأصول، المصروفات، المسحوبات', 'الالتزامات، حقوق الملكية، الإيرادات', 'الإيرادات، المصروفات، رأس المال'], ans: 1, exp: 'الجانب الأيمن من المعادلة المعدّلة يضم (الأصول + المصروفات + المسحوبات) وجميعها ذات طبيعة مدينة.' },
        { id: 24, sec: '4', secName: 'معادلة المحاسبة', stem: 'ما أثر «تحصيل 6,000 ريال نقداً من المدينين» على إجمالي الأصول؟', opts: ['يزيد إجمالي الأصول بـ 6,000 ريال', 'ينقص إجمالي الأصول بـ 6,000 ريال', 'لا يتغير إجمالي الأصول (زيادة نقدية ونقص مدينين)', 'تزيد حقوق الملكية بـ 6,000 ريال'], ans: 2, exp: 'التحصيل من المدينين يحوّل أصلاً (مدينين) إلى أصل آخر (نقدية) دون تغيير في الإجمالي ولا يُعد إيراداً جديداً.' },
        { id: 25, sec: '4', secName: 'معادلة المحاسبة', stem: 'ما أثر «استلام فاتورة مصروف إعلان بمبلغ 2,000 ريال على الحساب»؟', opts: ['زيادة الأصول وزيادة الالتزامات', 'زيادة الالتزامات (الدائنون) ونقص حقوق الملكية (مصروف)', 'نقص الأصول ونقص الالتزامات', 'زيادة الأصول وزيادة حقوق الملكية'], ans: 1, exp: 'يزيد التزام الدائنين (+2,000) وتنقص حقوق الملكية بالمصروف (−2,000) في الجانب الأيسر.' },
        { id: 26, sec: '4', secName: 'معادلة المحاسبة', stem: 'الحسابات ذات الطبيعة الدائنة (الالتزامات وحقوق الملكية والإيرادات) عند زيادتها تُسجّل في الجانب:', opts: ['المدين', 'الدائن'], ans: 1, exp: 'كل حساب يزيد في جانب طبيعته؛ فالحسابات الدائنة تزيد في الدائن وتنقص في المدين.' },

        // Lesson 5 (5 Qs)
        { id: 27, sec: '5', secName: 'القوائم المالية', stem: 'أيّ من القوائم المالية التالية تُعدّ «في تاريخ معين» وليس «عن فترة زمنية محددة»؟', opts: ['قائمة الدخل', 'قائمة الأرباح المبقاة', 'قائمة المركز المالي (الميزانية)', 'قائمة التدفقات النقدية'], ans: 2, exp: 'قائمة المركز المالي (Balance Sheet) تُعد في لحظة وتاريخ محدد (مثل 31/1/2023م).' },
        { id: 28, sec: '5', secName: 'القوائم المالية', stem: 'إذا كان رصيد الأرباح المبقاة أول الفترة صفراً، وصافي الربح 78,000 ريال، والمسحوبات 2,000 ريال، فإن الأرباح المبقاة آخر الفترة تساوي:', opts: ['80,000 ريال', '76,000 ريال', '78,000 ريال', '2,000 ريال'], ans: 1, exp: 'الأرباح المبقاة آخر الفترة = 0 + 78,000 − 2,000 = 76,000 ريال.' },
        { id: 29, sec: '5', secName: 'القوائم المالية', stem: 'ما القائمة المالية التي يجب إعدادها «أولاً» قبل بقية القوائم المالية؟', opts: ['قائمة المركز المالي', 'قائمة الأرباح المبقاة', 'قائمة الدخل', 'قائمة التدفقات النقدية'], ans: 2, exp: 'تُعدّ قائمة الدخل أولاً لاستخراج صافي الربح أو الخسارة، الذي يُنقل بعد ذلك إلى قائمة الأرباح المبقاة.' },
        { id: 30, sec: '5', secName: 'القوائم المالية', stem: 'في المنشآت الصغيرة والمتوسطة يُطلق على «قائمة التغيرات في حقوق الملكية» اسم:', opts: ['قائمة الأرباح المبقاة (أو المحتجزة)', 'قائمة الدخل الشامل', 'الميزانية العمومية', 'دفتر الأستاذ'], ans: 0, exp: 'بحسب الشريحة (1.53)، تُسمى في المنشآت الصغيرة والمتوسطة «قائمة الأرباح المبقاة (أو المحتجزة)».' },
        { id: 31, sec: '5', secName: 'القوائم المالية', stem: 'صح أم خطأ: قائمة التدفقات النقدية تغطي نفس الفترة الزمنية التي تغطيها قائمة الدخل.', opts: ['صحيح', 'خطأ'], ans: 0, exp: 'صحيح (الشريحة 1.54)؛ كما يُلاحظ أنها لن تُدرس تفصيلياً ضمن هذا المقرر.' },

        // Lesson 6 (4 Qs)
        { id: 32, sec: '6', secName: 'جودة المعلومات', stem: 'وفق إطار معايير IFRS، أيّ من الخصائص التالية تُعد من «الخصائص النوعية الأساسية» لجودة المعلومات المحاسبية؟', opts: ['القابلية للمقارنة والتوقيت المناسب', 'الملاءمة والتعبير الصادق', 'القابلية للفهم والقابلية للتحقق', 'التوقيت المناسب والقابلية للتحقق'], ans: 1, exp: 'الخصائص الأساسية اثنتان فقط: الملاءمة (Relevance) والتعبير الصادق (Representational Faithfulness).' },
        { id: 33, sec: '6', secName: 'جودة المعلومات', stem: 'لكي تكون المعلومات المحاسبية «معبّرة تعبيراً صادقاً» ينبغي أن تكون:', opts: ['مكتملة وحيادية وخالية من الأخطاء', 'سريعة وقابلة للمقارنة فقط', 'تنبؤية وتوكيدية فقط', 'مختصرة ومقدّرة بالتقريب'], ans: 0, exp: 'مكونات التعبير الصادق الثلاثة في الشريحة (1.61) هي: مكتملة، حيادية، وخالية من الأخطاء.' },
        { id: 34, sec: '6', secName: 'جودة المعلومات', stem: 'تكون المعلومات «ملائمة» (Relevant) إذا كانت تتصف بـ:', opts: ['قيمة تنبؤية وقيمة توكيدية', 'السرعة في النشر فقط', 'الحيادية فقط', 'سهولة الفهم فقط'], ans: 0, exp: 'الملاءمة تتحقق بوجود قيمة تنبؤية (التنبؤ بالمستقبل) وقيمة توكيدية (تأكيد أو تعديل ملاحظات سابقة).' },
        { id: 35, sec: '6', secName: 'جودة المعلومات', stem: 'السرعة التي تصبح بها المعلومات متاحة لمتخذي القرارات تُعرف بخاصية:', opts: ['القابلية للتحقق', 'التوقيت المناسب (Timeliness)', 'القابلية للفهم', 'التعبير الصادق'], ans: 1, exp: 'التوقيت المناسب (Timeliness) هو سرعة إتاحة المعلومات لمتخذي القرارات، وهو من الخصائص المعززة.' }
      ];

      function renderQuizBank() {
        var wrap = document.getElementById('qbList');
        wrap.innerHTML = '';
        var correctCount = 0;
        questions.forEach(function (q) { if (state.quizAnswers[q.id] === q.ans) correctCount++; });
        document.getElementById('qbScore').textContent = correctCount + ' / ' + questions.length;

        var filtered = questions.filter(function (q) {
          if (state.activeFilter === 'all') return true;
          if (state.activeFilter === 'wrong') return typeof state.quizAnswers[q.id] === 'number' && state.quizAnswers[q.id] !== q.ans;
          return q.sec === state.activeFilter;
        });

        if (filtered.length === 0) {
          wrap.innerHTML = '<div class="card" style="text-align:center;color:var(--text-muted);">لا توجد إجابات خاطئة للمراجعة حالياً.</div>';
          return;
        }

        filtered.forEach(function (q) {
          var chosen = state.quizAnswers[q.id];
          var answered = typeof chosen === 'number';
          var card = document.createElement('div');
          card.className = 'q-item';
          var optsHtml = '';
          q.opts.forEach(function (optText, idx) {
            var cls = 'q-opt';
            if (answered) {
              if (idx === q.ans) cls += ' correct';
              else if (idx === chosen && chosen !== q.ans) cls += ' wrong';
            }
            optsHtml += '<button type="button" class="' + cls + '" data-qid="' + q.id + '" data-oidx="' + idx + '"' + (answered ? ' disabled' : '') + '>' + optText + '</button>';
          });
          card.innerHTML =
            '<div class="q-meta"><span>السؤال ' + q.id + ' من ' + questions.length + '</span><span>' + q.secName + '</span></div>' +
            '<p class="q-stem">' + q.stem + '</p>' +
            '<div class="q-options">' + optsHtml + '</div>' +
            '<div class="q-rationale ' + (answered ? 'show' : '') + '"><strong>التفسير الأكاديمي:</strong> ' + q.exp + '</div>';
          wrap.appendChild(card);
        });

        wrap.querySelectorAll('.q-opt').forEach(function (b) {
          b.addEventListener('click', function () {
            state.quizAnswers[Number(b.getAttribute('data-qid'))] = Number(b.getAttribute('data-oidx'));
            saveStore('roshd_acc_quiz_v2', state.quizAnswers);
            renderQuizBank(); updateReadiness();
          });
        });
      }
      document.getElementById('qbFilters').querySelectorAll('.filter-pill').forEach(function (pill) {
        pill.addEventListener('click', function () {
          state.activeFilter = pill.getAttribute('data-filter');
          document.getElementById('qbFilters').querySelectorAll('.filter-pill').forEach(function (p) { p.classList.toggle('active', p === pill); });
          renderQuizBank();
        });
      });
      document.getElementById('qbReset').addEventListener('click', function () {
        state.quizAnswers = {}; saveStore('roshd_acc_quiz_v2', {}); renderQuizBank(); updateReadiness();
      });

      // ---------- Readiness Gauge ----------
      function updateReadiness() {
        var secCount = state.completedSections.size;
        var termCount = state.masteredTerms.size;
        var quizCorrect = 0;
        questions.forEach(function (q) { if (state.quizAnswers[q.id] === q.ans) quizCorrect++; });
        var pct = Math.round((secCount / 6) * 40 + (termCount / 15) * 30 + (quizCorrect / questions.length) * 30);
        var circumference = 219.91;
        document.getElementById('readinessRing').style.strokeDashoffset = (circumference - (pct / 100) * circumference).toFixed(2);
        document.getElementById('readinessPct').textContent = pct + '%';
        document.getElementById('statSections').textContent = secCount + ' / 6';
        document.getElementById('statTerms').textContent = termCount + ' / 15';
        document.getElementById('statQuiz').textContent = quizCorrect + ' / ' + questions.length;
        var badge = 'بداية المذاكرة';
        if (pct >= 85) badge = 'جاهزية ممتازة';
        else if (pct >= 50) badge = 'تقدّم قوي';
        else if (pct > 0) badge = 'قيد التقدّم';
        document.getElementById('readinessBadge').textContent = badge;
      }

      // ---------- Init ----------
      renderSectionCompletions();
      renderSim();
      renderClf();
      renderTermsTable();
      renderFlashcard();
      renderQuizBank();
      updateReadiness();
    })();
  </script>
</body>
</html>
