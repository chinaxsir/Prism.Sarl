<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="robots" content="index,follow">
<meta name="description" content="Prism 官方用户使用指南（v0.4.33）—— 覆盖安装上手、仪表盘、代理中心、订阅管理、流量分析、Go AIM、Go Lan、Go Cus、授权管理、日志诊断与安全合规说明。">
<title>Prism 用户使用指南 · v0.4.33</title>
<style>
:root {
  --bg: #f4f6f9;
  --bg2: #ffffff;
  --bg-glass: rgba(255, 255, 255, 0.88);
  --ink: #0b1220;
  --ink-soft: #344054;
  --muted: #5b6577;
  --rule: #e3e7ee;
  --rule-strong: #cfd6e2;
  --accent: #007aff;
  --accent-soft: #eaf3ff;
  --accent2: #178a45;
  --accent2-soft: #e8f6ee;
  --orange: #c2590a;
  --orange-soft: #fff3e6;
  --warn: #b54708;
  --warn-soft: #fff4e5;
  --danger: #c4320a;
  --danger-soft: #fdecea;
  --purple: #6941c6;
  --purple-soft: #f4f0ff;
  --code-bg: #f2f5f9;
  --cover-bg: #0a1120;
  --cover-ink: #f4f8ff;
  --cover-muted: #9fb0c9;
  --cover-glow: rgba(0, 122, 255, 0.24);
  --shadow: rgba(16, 24, 40, 0.06);
  --shadow-strong: rgba(16, 24, 40, 0.14);
  --font-head: -apple-system, BlinkMacSystemFont, "SF Pro Display", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif;
  --font-body: -apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif;
  --font-mono: ui-monospace, "SFMono-Regular", Menlo, Consolas, "Liberation Mono", monospace;
  --radius: 14px;
  --page-max: 980px;
}

html[data-theme="dark"] {
  --bg: #0b101b;
  --bg2: #121a2b;
  --bg-glass: rgba(18, 26, 43, 0.88);
  --ink: #f1f5fc;
  --ink-soft: #c7d2e4;
  --muted: #8b9bb4;
  --rule: #222e46;
  --rule-strong: #314162;
  --accent: #3b9cff;
  --accent-soft: rgba(59, 156, 255, 0.14);
  --accent2: #30d158;
  --accent2-soft: rgba(48, 209, 88, 0.14);
  --orange: #ff9f0a;
  --orange-soft: rgba(255, 159, 10, 0.14);
  --warn: #ffb020;
  --warn-soft: rgba(255, 176, 32, 0.13);
  --danger: #ff6961;
  --danger-soft: rgba(255, 105, 97, 0.14);
  --purple: #a78bfa;
  --purple-soft: rgba(167, 139, 250, 0.14);
  --code-bg: #182338;
  --cover-bg: #070c16;
  --cover-ink: #f4f8ff;
  --cover-muted: #98abc7;
  --cover-glow: rgba(59, 156, 255, 0.28);
  --shadow: rgba(0, 0, 0, 0.28);
  --shadow-strong: rgba(0, 0, 0, 0.48);
}

* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 15.5px;
  line-height: 1.75;
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
}
a { color: var(--accent); text-decoration: none; }
a:hover { text-decoration: underline; }
p { margin: 0 0 14px; }
ul, ol { margin: 0 0 16px; padding-left: 24px; }
li { margin: 6px 0; }
strong { color: var(--ink); font-weight: 700; }
code, .code {
  font-family: var(--font-mono);
  font-size: 0.87em;
  background: var(--code-bg);
  border: 1px solid var(--rule);
  border-radius: 6px;
  padding: 1px 6px;
  word-break: break-word;
  color: var(--ink);
}

/* ---------- Layout ---------- */
.shell { display: flex; align-items: flex-start; min-height: 100vh; }
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  width: 272px;
  flex: 0 0 272px;
  padding: 24px 18px 20px;
  background: var(--bg-glass);
  border-right: 1px solid var(--rule);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  overflow-y: auto;
  display: flex;
  flex-direction: column;
}
.brand-row {
  display: flex; align-items: center; justify-content: space-between; gap: 10px;
  margin-bottom: 18px;
}
.brand { display: flex; gap: 11px; align-items: center; min-width: 0; }
.brand-mark {
  width: 30px; height: 30px; flex: 0 0 30px; border-radius: 9px;
  background: linear-gradient(135deg, #007aff, #5ac8fa 55%, #24b414);
  box-shadow: 0 6px 16px var(--cover-glow);
}
.brand-name { font-family: var(--font-head); font-weight: 700; font-size: 16px; line-height: 1.2; letter-spacing: -0.01em; }
.brand-sub { font-size: 11.5px; color: var(--muted); margin-top: 2px; }
.theme-btn {
  flex: 0 0 auto;
  height: 30px;
  padding: 0 9px;
  border-radius: 8px;
  border: 1px solid var(--rule-strong);
  background: var(--bg2);
  color: var(--ink-soft);
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: border-color 0.15s, color 0.15s, background 0.15s;
}
.theme-btn:hover { border-color: var(--accent); color: var(--accent); }

.search-box {
  position: relative;
  margin-bottom: 16px;
}
.search-box input {
  width: 100%;
  height: 36px;
  padding: 0 30px 0 11px;
  border-radius: 10px;
  border: 1px solid var(--rule-strong);
  background: var(--bg2);
  color: var(--ink);
  font-size: 13px;
  outline: none;
  transition: border-color 0.15s, box-shadow 0.15s;
}
.search-box input:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-soft);
}
.search-box input::placeholder { color: var(--muted); }
.search-clear {
  position: absolute;
  right: 7px;
  top: 50%;
  transform: translateY(-50%);
  border: 0;
  background: transparent;
  color: var(--muted);
  font-size: 14px;
  cursor: pointer;
  display: none;
  padding: 2px 5px;
}
.search-clear.show { display: inline-block; }
.search-status {
  display: none;
  margin: -10px 2px 12px;
  font-size: 11.5px;
  color: var(--muted);
}
.search-status.show { display: block; }

.toc-label {
  font-size: 11px; letter-spacing: 0.14em; text-transform: uppercase;
  color: var(--muted); font-weight: 700; margin: 0 0 8px 10px;
}
.toc { display: flex; flex-direction: column; gap: 2px; flex: 1 1 auto; }
.toc a {
  display: block; padding: 6.5px 10px; border-radius: 8px;
  color: var(--ink-soft); font-size: 13.5px; line-height: 1.4;
  border-left: 3px solid transparent;
  transition: background 0.15s, color 0.15s, border-color 0.15s;
}
.toc a:hover { background: var(--accent-soft); color: var(--accent); text-decoration: none; }
.toc a.active {
  background: var(--accent-soft);
  color: var(--accent);
  border-left-color: var(--accent);
  font-weight: 700;
}
.sidebar-foot {
  margin-top: 20px; padding: 14px 10px 4px; border-top: 1px solid var(--rule);
  font-size: 11.5px; color: var(--muted); line-height: 1.7;
}

.main {
  flex: 1 1 auto;
  min-width: 0;
  max-width: var(--page-max);
  margin: 0 auto;
  padding: 0 52px 88px;
}
.mobile-bar { display: none; }

/* Embed mode (?embed=1): compact spacing for host website iframes */
html.is-embed .sidebar { display: none; }
html.is-embed .main { max-width: 100%; padding: 0 20px 48px; }
html.is-embed .cover { margin-top: 14px; }
html.is-embed .mobile-bar { display: flex; }

/* ---------- Cover ---------- */
.cover {
  position: relative; overflow: hidden;
  margin: 34px 0 0;
  padding: 48px 44px 40px;
  border-radius: 24px;
  background: var(--cover-bg);
  color: var(--cover-ink);
  box-shadow: 0 24px 60px var(--shadow-strong);
}
.cover::before {
  content: ""; position: absolute; inset: 0; pointer-events: none;
  background:
    radial-gradient(620px 280px at 88% -10%, var(--cover-glow), transparent 70%),
    radial-gradient(500px 260px at -8% 108%, rgba(36, 180, 20, 0.16), transparent 70%),
    linear-gradient(transparent 0 96%, rgba(255,255,255,0.04) 96%),
    linear-gradient(90deg, transparent 0 96%, rgba(255,255,255,0.04) 96%);
  background-size: auto, auto, 96px 96px, 96px 96px;
}
.cover > * { position: relative; z-index: 1; }
.cover-kicker {
  display: inline-flex; align-items: center; gap: 8px;
  font-size: 12px; letter-spacing: 0.16em; text-transform: uppercase;
  color: var(--cover-muted); font-weight: 700;
}
.cover-kicker::before { content: ""; width: 22px; height: 2px; background: var(--accent); border-radius: 2px; }
.cover h1 {
  margin: 16px 0 12px;
  font-family: var(--font-head);
  font-size: 44px; line-height: 1.14; letter-spacing: -0.03em; font-weight: 700;
  color: var(--cover-ink);
}
.cover .cover-sub {
  max-width: 700px; font-size: 16px; line-height: 1.8;
  color: var(--cover-muted); margin: 0 0 26px;
}
.cover-chips { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 30px; }
.cover-chip {
  border: 1px solid rgba(255,255,255,0.16); border-radius: 999px;
  padding: 5px 12px; font-size: 12.5px; color: var(--cover-muted);
  background: rgba(255,255,255,0.05);
}
.cover-meta {
  display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1px;
  background: rgba(255,255,255,0.1); border-radius: 12px; overflow: hidden;
}
.cover-meta div { background: rgba(10, 17, 32, 0.78); padding: 14px 16px; }
.cover-meta span { display: block; font-size: 11px; letter-spacing: 0.1em; text-transform: uppercase; color: var(--cover-muted); }
.cover-meta b { display: block; margin-top: 4px; font-size: 14px; color: var(--cover-ink); font-weight: 600; }

/* ---------- Chapters ---------- */
.chapter { margin-top: 58px; border-top: 1px solid var(--rule); padding-top: 36px; scroll-margin-top: 22px; }
.chapter:first-of-type { border-top: 0; padding-top: 46px; }
.chapter.search-hidden { display: none; }
.chapter-head { display: flex; gap: 13px; align-items: baseline; }
.chapter-num {
  font-family: var(--font-mono); font-size: 12px; font-weight: 600;
  color: var(--accent); background: var(--accent-soft);
  border: 1px solid rgba(0, 122, 255, 0.22);
  padding: 2px 8px; border-radius: 6px; white-space: nowrap;
}
h2 {
  margin: 0; font-family: var(--font-head); font-size: 26px;
  line-height: 1.3; letter-spacing: -0.02em; font-weight: 700;
}
h3 {
  margin: 30px 0 10px; font-family: var(--font-head); font-size: 18px;
  line-height: 1.45; font-weight: 700; letter-spacing: -0.01em;
  padding-left: 12px; border-left: 3px solid var(--accent);
}
h4 { margin: 18px 0 8px; font-size: 15.5px; font-weight: 700; }
.lead { margin: 12px 0 22px; font-size: 15.5px; color: var(--muted); line-height: 1.85; max-width: 840px; }
.anchor-sub { font-size: 13px; color: var(--muted); margin-top: 6px; }

/* ---------- Cards & grids ---------- */
.grid2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; margin: 18px 0 22px; }
.grid3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; margin: 18px 0 22px; }
.card {
  background: var(--bg2); border: 1px solid var(--rule); border-radius: var(--radius);
  padding: 17px 18px; box-shadow: 0 6px 18px var(--shadow);
  break-inside: avoid;
}
.card h4 { margin: 0 0 8px; font-size: 15px; display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.card p, .card li { font-size: 14px; line-height: 1.75; color: var(--ink-soft); }
.card p:last-child, .card ul:last-child, .card ol:last-child { margin-bottom: 0; }
.card-tag {
  display: inline-block; font-size: 11px; font-weight: 700; letter-spacing: 0.04em;
  padding: 2px 7px; border-radius: 5px; background: var(--accent-soft); color: var(--accent);
}

/* ---------- Callouts ---------- */
.callout {
  border: 1px solid var(--rule); border-left: 3px solid var(--accent);
  background: var(--accent-soft); border-radius: 10px;
  padding: 14px 17px; margin: 18px 0; font-size: 14px; line-height: 1.75;
  color: var(--ink-soft);
}
.callout b { display: block; margin-bottom: 4px; color: var(--ink); }
.callout.good { border-left-color: var(--accent2); background: var(--accent2-soft); }
.callout.warn { border-left-color: var(--warn); background: var(--warn-soft); }
.callout.danger { border-left-color: var(--danger); background: var(--danger-soft); }
.callout p:last-child { margin-bottom: 0; }

/* ---------- Badges ---------- */
.badge {
  display: inline-block; font-size: 11.5px; font-weight: 700; line-height: 1.6;
  padding: 2px 8px; border-radius: 6px; margin: 0 2px;
  border: 1px solid transparent; white-space: nowrap;
}
.badge.blue { color: var(--accent); background: var(--accent-soft); border-color: rgba(0,122,255,0.22); }
.badge.green { color: var(--accent2); background: var(--accent2-soft); border-color: rgba(23,138,69,0.24); }
.badge.orange { color: var(--orange); background: var(--orange-soft); border-color: rgba(194,89,10,0.24); }
.badge.amber { color: var(--warn); background: var(--warn-soft); border-color: rgba(181,71,8,0.22); }
.badge.red { color: var(--danger); background: var(--danger-soft); border-color: rgba(196,50,10,0.22); }
.badge.purple { color: var(--purple); background: var(--purple-soft); border-color: rgba(105,65,198,0.22); }
.badge.gray { color: var(--muted); background: var(--code-bg); border-color: var(--rule); }

/* ---------- Steps ---------- */
.steps { list-style: none; counter-reset: step; padding-left: 0; margin: 18px 0 22px; }
.steps li {
  position: relative; counter-increment: step;
  padding: 0 0 0 42px; margin: 0 0 16px; min-height: 30px;
}
.steps li::before {
  content: counter(step);
  position: absolute; left: 0; top: 0;
  width: 28px; height: 28px; border-radius: 9px;
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-mono); font-size: 12px; font-weight: 700;
  color: var(--accent); background: var(--accent-soft);
  border: 1px solid rgba(0,122,255,0.22);
}
.steps li b { display: block; margin-bottom: 3px; }

/* ---------- Tables ---------- */
.table-wrap {
  overflow-x: auto; overflow-y: auto; max-height: 620px;
  border: 1px solid var(--rule); border-radius: 12px; background: var(--bg2);
  margin: 16px 0 22px;
}
table { width: 100%; border-collapse: collapse; font-size: 13.5px; }
thead th {
  position: sticky; top: 0; z-index: 1;
  background: var(--code-bg); color: var(--ink-soft);
  font-size: 12px; font-weight: 700; letter-spacing: 0.04em;
  text-align: left; padding: 11px 14px; border-bottom: 1px solid var(--rule);
  white-space: nowrap;
}
tbody td { padding: 11px 14px; border-bottom: 1px solid var(--rule); vertical-align: top; line-height: 1.65; color: var(--ink-soft); }
tbody tr:last-child td { border-bottom: 0; }
tbody td:first-child { color: var(--ink); font-weight: 600; white-space: nowrap; }
tbody tr:hover { background: var(--accent-soft); }

/* ---------- UI Schematics ---------- */
.figure { margin: 24px 0 26px; break-inside: avoid; }
.figcap { font-size: 12.5px; color: var(--muted); margin-top: 9px; text-align: center; }
.ui-mock {
  border: 1px solid var(--rule-strong); border-radius: 16px; overflow: hidden;
  background: var(--bg2); box-shadow: 0 12px 30px var(--shadow);
}
.ui-mock-bar {
  display: flex; align-items: center; gap: 7px;
  padding: 10px 14px; background: var(--cover-bg); color: var(--cover-muted);
  font-family: var(--font-mono); font-size: 11px;
}
.ui-dot { width: 8px; height: 8px; border-radius: 50%; background: rgba(255,255,255,0.22); display: inline-block; }
.ui-dot.on { background: #30d158; }
.ui-mock-body { padding: 16px; background: var(--bg); }
.mock-line { display: flex; align-items: center; gap: 9px; margin-bottom: 11px; flex-wrap: wrap; }
.mock-input {
  flex: 1; min-width: 140px; height: 34px; border-radius: 10px; border: 1px solid var(--rule);
  background: var(--bg2); color: var(--muted); font-size: 12.5px;
  display: flex; align-items: center; padding: 0 11px;
}
.mock-btn {
  flex: 0 0 auto; height: 34px; padding: 0 13px; border-radius: 10px;
  display: flex; align-items: center; font-size: 12px; font-weight: 700;
  border: 1px solid var(--rule); background: var(--bg2); color: var(--ink-soft);
}
.mock-btn.primary { background: var(--accent); border-color: var(--accent); color: #fff; }
.mock-status {
  background: var(--bg2); border: 1px solid var(--rule); border-radius: 12px;
  padding: 11px 13px; margin-bottom: 12px;
}
.mock-status .line1 { font-size: 12.5px; color: var(--muted); display: flex; gap: 6px; flex-wrap: wrap; align-items: center; }
.mock-status .node { color: var(--accent); font-weight: 700; }
.mock-status .line2 { font-size: 11.5px; color: var(--muted); margin-top: 4px; }
.mock-progress { height: 4px; border-radius: 99px; background: var(--rule); margin-top: 8px; overflow: hidden; }
.mock-progress span { display: block; height: 100%; width: 68%; border-radius: 99px; background: var(--accent); }
.mock-progress.green span { background: var(--accent2); }
.mock-list { background: var(--bg2); border: 1px solid var(--rule); border-radius: 12px; overflow: hidden; }
.mock-row {
  display: flex; align-items: center; justify-content: space-between; gap: 10px;
  padding: 10px 13px; border-bottom: 1px solid var(--rule); font-size: 12.5px;
}
.mock-row:last-child { border-bottom: 0; }
.mock-row .name { color: var(--ink); font-weight: 600; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.mock-row .proto { font-family: var(--font-mono); font-size: 10px; color: var(--muted); border: 1px solid var(--rule); border-radius: 4px; padding: 1px 5px; }
.mock-row .delay { font-family: var(--font-mono); font-size: 11.5px; color: var(--accent2); white-space: nowrap; }
.mock-wave-card {
  background: var(--bg2); border: 1px solid var(--rule); border-radius: 12px; padding: 14px;
}
.mock-wave-head {
  display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; margin-bottom: 10px;
}
.mock-wave-metric small { display: block; font-size: 11px; color: var(--muted); }
.mock-wave-metric b { display: block; font-family: var(--font-mono); font-size: 18px; margin-top: 2px; }
.mock-wave-metric.down b { color: var(--accent2); }
.mock-wave-metric.up b { color: var(--accent); }
.mock-wave-svg { width: 100%; height: 74px; display: block; }

/* ---------- Flow ---------- */
.flow { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; margin: 20px 0; }
.flow-node {
  flex: 1 1 145px; min-width: 125px; background: var(--bg2); border: 1px solid var(--rule);
  border-radius: 12px; padding: 12px 13px; text-align: center; box-shadow: 0 4px 12px var(--shadow);
}
.flow-node b { display: block; font-size: 13px; }
.flow-node span { display: block; font-size: 11.5px; color: var(--muted); margin-top: 2px; }
.flow-arrow { flex: 0 0 auto; color: var(--accent); font-family: var(--font-mono); font-size: 15px; font-weight: 700; }
.flow-node.accent { border-color: rgba(0,122,255,0.32); background: var(--accent-soft); }
.flow-node.green { border-color: rgba(23,138,69,0.3); background: var(--accent2-soft); }

/* ---------- FAQ ---------- */
.faq {
  background: var(--bg2); border: 1px solid var(--rule); border-radius: 12px;
  margin: 10px 0; padding: 0 16px; break-inside: avoid;
}
.faq.search-hidden { display: none; }
.faq summary {
  cursor: pointer; padding: 14px 0; font-size: 14.5px; font-weight: 700;
  color: var(--ink); list-style: none; display: flex; align-items: baseline; gap: 9px;
}
.faq summary::-webkit-details-marker { display: none; }
.faq summary::before { content: "Q"; font-family: var(--font-mono); font-size: 11px; color: var(--accent); flex: 0 0 auto; }
.faq[open] summary { border-bottom: 1px solid var(--rule); margin-bottom: 12px; }
.faq .answer { padding: 0 0 14px; font-size: 14px; color: var(--ink-soft); line-height: 1.75; }
.faq .answer p:last-child { margin-bottom: 0; }

/* ---------- Misc ---------- */
.quick-links { display: flex; flex-wrap: wrap; gap: 8px; margin: 14px 0 0; }
.quick-links a {
  display: inline-block; font-size: 12.5px; font-weight: 600;
  padding: 6px 11px; border-radius: 8px; border: 1px solid var(--rule);
  background: var(--bg2); color: var(--ink-soft);
}
.quick-links a:hover { border-color: var(--accent); color: var(--accent); text-decoration: none; }
.kv { display: grid; grid-template-columns: 156px 1fr; gap: 1px; background: var(--rule); border: 1px solid var(--rule); border-radius: 10px; overflow: hidden; margin: 14px 0 20px; }
.kv div { background: var(--bg2); padding: 10px 14px; font-size: 13.5px; color: var(--ink-soft); }
.kv .k { color: var(--ink); font-weight: 600; }
.foot { margin-top: 64px; padding-top: 22px; border-top: 1px solid var(--rule); font-size: 12.5px; color: var(--muted); line-height: 1.85; }
.foot-brand { font-weight: 700; color: var(--ink-soft); margin-bottom: 4px; }
.foot-links { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 8px; }
.back-top {
  position: fixed; right: 22px; bottom: 22px; z-index: 40;
  width: 40px; height: 40px; border-radius: 12px;
  border: 1px solid var(--rule-strong); background: var(--bg2); color: var(--ink-soft);
  box-shadow: 0 8px 20px var(--shadow-strong); cursor: pointer;
  display: none; align-items: center; justify-content: center; font-size: 16px; font-weight: 700;
}
.back-top.show { display: flex; }
.back-top:hover { border-color: var(--accent); color: var(--accent); }

/* ---------- Responsive ---------- */
@media (max-width: 1100px) {
  .sidebar { display: none; }
  .main { padding: 0 24px 64px; max-width: 880px; }
  .mobile-bar {
    display: flex; flex-direction: column; gap: 10px;
    margin: 16px 0 0;
  }
  .mobile-top-controls {
    display: flex; align-items: center; gap: 8px;
  }
  .mobile-top-controls .search-box { flex: 1; margin-bottom: 0; }
  .mobile-toc {
    background: var(--bg2); border: 1px solid var(--rule); border-radius: 12px; padding: 0 16px;
  }
  .mobile-toc summary { cursor: pointer; padding: 12px 0; font-weight: 700; font-size: 14px; list-style: none; }
  .mobile-toc summary::-webkit-details-marker { display: none; }
  .mobile-toc nav { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 2px 14px; padding: 0 0 14px; }
  .mobile-toc a { display: block; padding: 6px 0; font-size: 13px; color: var(--ink-soft); }
}
@media (max-width: 720px) {
  body { font-size: 15px; }
  .main { padding: 0 16px 52px; }
  .cover { margin-top: 14px; padding: 28px 22px 24px; border-radius: 18px; }
  .cover h1 { font-size: 30px; }
  .cover .cover-sub { font-size: 14.5px; }
  .cover-meta { grid-template-columns: 1fr; }
  .chapter { margin-top: 44px; padding-top: 28px; }
  .chapter-head { flex-wrap: wrap; gap: 8px; }
  h2 { font-size: 22px; }
  h3 { font-size: 16.5px; }
  .grid2, .grid3 { grid-template-columns: 1fr; }
  .kv { grid-template-columns: 1fr; }
  .flow-arrow { display: none; }
  .flow-node { flex: 1 1 100%; }
  table { min-width: 520px; }
  .mobile-toc nav { grid-template-columns: 1fr; }
  .mock-row .proto { display: none; }
}

/* ---------- Print ---------- */
@media print {
  body { background: #fff; color: #0b1220; font-size: 11pt; }
  .sidebar, .mobile-bar, .back-top { display: none !important; }
  .main { max-width: none; padding: 0; }
  .cover { margin: 0 0 18pt; box-shadow: none; }
  .chapter { break-before: page; border-top: 0; }
  .chapter:first-of-type { break-before: auto; }
  .card, .table-wrap, .figure, .callout, .faq { break-inside: avoid; }
  a { color: #0b1220; text-decoration: none; }
  details { display: block; }
  details > .answer { display: block; }
}
</style>
</head>
<body>
<div class="shell">
<aside class="sidebar" aria-label="文档导航">
  <div class="brand-row">
    <div class="brand">
      <span class="brand-mark" aria-hidden="true"></span>
      <div>
        <div class="brand-name">Prism</div>
        <div class="brand-sub">用户使用指南 · v0.4.33</div>
      </div>
    </div>
    <button type="button" class="theme-btn" id="themeToggleDesktop" aria-label="切换浅色或深色主题">浅色</button>
  </div>

  <div class="search-box">
    <input type="search" id="guideSearchDesktop" placeholder="搜索章节或常见问题…" aria-label="搜索指南内容">
    <button type="button" class="search-clear" id="searchClearDesktop" aria-label="清空搜索">×</button>
  </div>
  <div class="search-status" id="searchStatusDesktop"></div>

  <nav class="toc" aria-label="目录">
    <div class="toc-label">目录</div>
    <a href="#overview">1. 产品概览</a>
    <a href="#install">2. 安装与首次上手</a>
    <a href="#dashboard">3. 仪表盘与流量监控</a>
    <a href="#proxies">4. 代理中心</a>
    <a href="#subscription">5. 订阅与节点导入</a>
    <a href="#analytics">6. 流量分析</a>
    <a href="#settings">7. 系统设置</a>
    <a href="#pro">8. Prism Pro 授权</a>
    <a href="#goaim">9. Go AIM 智能优选</a>
    <a href="#golan">10. Go Lan 私有内网</a>
    <a href="#gocus">11. Go Cus 模块扩展</a>
    <a href="#logs">12. 运行日志与诊断</a>
    <a href="#faq">13. 常见问题</a>
    <a href="#security">14. 安全、隐私与合规声明</a>
    <a href="#glossary">15. 术语速查与附录</a>
  </nav>
  <div class="sidebar-foot">
    <div>适用版本：v0.4.33</div>
    <div>更新日期：2026-12-01</div>
  </div>
</aside>

<main class="main" id="top">
<div class="mobile-bar">
  <div class="mobile-top-controls">
    <div class="search-box">
      <input type="search" id="guideSearchMobile" placeholder="搜索章节或常见问题…" aria-label="搜索指南内容">
      <button type="button" class="search-clear" id="searchClearMobile" aria-label="清空搜索">×</button>
    </div>
    <button type="button" class="theme-btn" id="themeToggleMobile" aria-label="切换浅色或深色主题">浅色</button>
  </div>
  <div class="search-status" id="searchStatusMobile"></div>
  <details class="mobile-toc" id="mobileToc">
    <summary>展开目录（15 章）</summary>
    <nav>
      <a href="#overview">1. 产品概览</a>
      <a href="#install">2. 安装与首次上手</a>
      <a href="#dashboard">3. 仪表盘与流量监控</a>
      <a href="#proxies">4. 代理中心</a>
      <a href="#subscription">5. 订阅与节点导入</a>
      <a href="#analytics">6. 流量分析</a>
      <a href="#settings">7. 系统设置</a>
      <a href="#pro">8. Prism Pro 授权</a>
      <a href="#goaim">9. Go AIM 智能优选</a>
      <a href="#golan">10. Go Lan 私有内网</a>
      <a href="#gocus">11. Go Cus 模块扩展</a>
      <a href="#logs">12. 运行日志与诊断</a>
      <a href="#faq">13. 常见问题</a>
      <a href="#security">14. 安全、隐私与合规声明</a>
      <a href="#glossary">15. 术语速查与附录</a>
    </nav>
  </details>
</div>

<header class="cover">
  <div class="cover-kicker">Official User Guide · 官方使用手册</div>
  <h1>Prism<br>用户使用指南</h1>
  <p class="cover-sub">覆盖安装配置、节点管理、智能分流、实时双轨流量监控、私有内网互联、模块化扩展与问题诊断——帮助您在桌面与移动设备上高效、合规地管理网络路由。</p>
  <div class="cover-chips">
    <span class="cover-chip">多端统一体验</span>
    <span class="cover-chip">精细规则分流</span>
    <span class="cover-chip">双轨流量波形</span>
    <span class="cover-chip">Go AIM 优选</span>
    <span class="cover-chip">Go Lan 内网互联</span>
    <span class="cover-chip">Go Cus 模块扩展</span>
  </div>
  <div class="cover-meta">
    <div><span>适用版本</span><b>v0.4.33</b></div>
    <div><span>支持平台</span><b>macOS · iOS / iPadOS · Android</b></div>
    <div><span>更新日期</span><b>2026-12-01</b></div>
  </div>
</header>

<!-- ==================== 01 ==================== -->
<section class="chapter" id="overview">
  <div class="chapter-head"><span class="chapter-num">01</span><h2>产品概览</h2></div>
  <p class="lead">Prism 是一款面向多平台的网络路由管理与链路质量诊断客户端，将节点管理、规则分流、流量观测与私有内网互联整合为清晰直观的五大页面，并为进阶用户提供 Go AIM、Go Lan、Go Cus 三大 Pro 能力引擎。</p>

  <div class="callout warn">
    <b>重要定位说明</b>
    <p>Prism 仅作为本地网络配置管理与路由调度工具，<strong>不提供、不内置、不出售任何网络节点、服务器线路或内容服务</strong>。请使用您合法拥有或获得授权的网络配置与内网资源。</p>
  </div>

  <h3>1.1 核心能力</h3>
  <div class="grid2">
    <div class="card">
      <h4>一键接入与多端一致</h4>
      <p>桌面端支持系统代理与 TUN 虚拟网卡，移动端通过系统网络扩展平稳运行；支持深浅色外观与中英文即时切换。</p>
    </div>
    <div class="card">
      <h4>精准路由分流</h4>
      <p>自定义规则、模块规则、内置基础规则与订阅规则按优先级协同工作，支持直连、节点转发与拦截三种策略。</p>
    </div>
    <div class="card">
      <h4>全链路可观测</h4>
      <p>提供双轨实时速率波形、跨网平滑今日流量、活跃连接追踪、域名/IP 流量排行与七分类运行日志。</p>
    </div>
    <div class="card">
      <h4>三大 Pro 引擎</h4>
      <p>Go AIM 综合链路质量优选、Go Lan 多档案私有内网安全直连、Go Cus 规则与调试模块扩展，按需启用。</p>
    </div>
  </div>

  <div class="figure">
    <div class="flow">
      <div class="flow-node"><b>应用请求</b><span>浏览器 / 系统 / 客户端</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node accent"><b>本地接入</b><span>系统代理 / TUN / 网络扩展</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node"><b>路由决策</b><span>规则 / 模块 / 内网识别</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node"><b>出站策略</b><span>选定节点 / 直连 / 拦截</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node green"><b>目标网络</b><span>公网服务 / 私有内网</span></div>
    </div>
    <div class="figcap">图 1-1　连接在 Prism 中的标准路由流转</div>
  </div>

  <h3>1.2 五大页面导览</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>页面</th><th>核心功能</th><th>常见操作</th></tr></thead>
      <tbody>
        <tr><td>仪表盘</td><td>出站模式、连接主控、当前节点、今日流量、双轨速率波形、Pro 引擎卡</td><td>一键启停、快捷换点、查看实时波形与引擎状态</td></tr>
        <tr><td>代理中心</td><td>节点、连接、规则、Go Cus 四个分页</td><td>节点测速、AIM 检测与详情查看、管理连接、维护规则</td></tr>
        <tr><td>订阅</td><td>订阅链接、扫码导入、手动节点、用量与到期信息</td><td>新增配置、一键全部更新、启停、重命名、删除</td></tr>
        <tr><td>分析</td><td>分流占比、Top 域名/IP 排行、规则类型统计、规则命中排行</td><td>查看流量去向、从排行一键加规则</td></tr>
        <tr><td>设置</td><td>外观语言、接入模式、本地端口、Go Lan、高级选项、日志、授权与帮助</td><td>切换语言与深浅色、调整端口、管理 Pro 授权、导出日志</td></tr>
      </tbody>
    </table>
  </div>

  <h3>1.3 支持平台与版本对比</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>平台</th><th>系统要求与说明</th></tr></thead>
      <tbody>
        <tr><td>macOS</td><td>支持 Apple Silicon 与 Intel 芯片。首次打开若遇系统安全提示，请在「系统设置 → 隐私与安全性」中确认允许。</td></tr>
        <tr><td>iOS / iPadOS</td><td>支持 iPhone 与 iPad 自适应界面。请通过官方发布渠道安装，并按系统引导完成网络扩展授权。</td></tr>
        <tr><td>Android</td><td>支持 Android 7.0 及以上 arm64 设备。首次启动时请允许系统 VPN 连接授权并关闭激进省电限制。</td></tr>
      </tbody>
    </table>
  </div>
  <p class="anchor-sub">Windows 桌面版将在后续版本推出，请留意官方频道发布公告。</p>

  <div class="table-wrap">
    <table>
      <thead><tr><th>功能项</th><th>免费版</th><th>Prism Pro</th></tr></thead>
      <tbody>
        <tr><td>节点来源数量</td><td>1 个订阅来源</td><td>多订阅管理，并支持订阅云端同步</td></tr>
        <tr><td>节点浏览、测速与切换</td><td>支持</td><td>支持</td></tr>
        <tr><td>仪表盘双轨波形、分析与运行日志</td><td>支持</td><td>支持</td></tr>
        <tr><td>桌面端系统代理</td><td>支持</td><td>支持</td></tr>
        <tr><td>桌面端 TUN 虚拟网卡模式</td><td>不支持</td><td>支持</td></tr>
        <tr><td>实时连接管理与自定义规则</td><td>不支持</td><td>支持</td></tr>
        <tr><td>Go AIM / Go Lan / Go Cus 引擎</td><td>不支持</td><td>支持</td></tr>
      </tbody>
    </table>
  </div>

  <div class="quick-links">
    <a href="#install">三分钟快速上手</a>
    <a href="#dashboard">双轨流量波形</a>
    <a href="#goaim">Go AIM 检测与详情</a>
    <a href="#golan">Go Lan 私有内网</a>
    <a href="#gocus">Go Cus 模块扩展</a>
    <a href="#faq">常见问题</a>
  </div>
</section>

<!-- ==================== 02 ==================== -->
<section class="chapter" id="install">
  <div class="chapter-head"><span class="chapter-num">02</span><h2>安装与首次上手</h2></div>
  <p class="lead">完成安装后，只需「导入配置 → 启动连接 → 选择合适节点」三步即可开始日常使用。</p>

  <h3>2.1 获取与安装</h3>
  <div class="grid3">
    <div class="card">
      <h4>macOS</h4>
      <p>从官方渠道下载对应芯片（Apple Silicon 或 Intel）的安装包，拖入「应用程序」文件夹。如系统提示安全验证，在「系统设置 → 隐私与安全性」中放行后再次打开。</p>
    </div>
    <div class="card">
      <h4>iOS / iPadOS</h4>
      <p>通过官方说明渠道安装对应版本。首次点击启动时，系统会弹出添加 VPN 网络配置确认框，请选择允许并完成设备身份验证。</p>
    </div>
    <div class="card">
      <h4>Android</h4>
      <p>从官方渠道获取 APK 安装包，按系统提示完成安装。首次连接时确认系统 VPN 授权，并建议在系统电池设置中设为「不受限制」。</p>
    </div>
  </div>

  <h3>2.2 三分钟首次上手</h3>
  <ol class="steps">
    <li><b>导入节点配置</b>进入「订阅」页，粘贴您自己的订阅链接并保存；也可以点击右上角「扫码」或「手动添加」导入单条合规节点配置。</li>
    <li><b>启动连接</b>回到「仪表盘」，确认顶部出站模式（日常推荐「规则」），点击启动按钮。按钮变为「启动中」时请稍候几秒，待状态转为「已连接」即可。</li>
    <li><b>测速并选择节点</b>进入「代理中心 → 节点」，点击「测速」等待结果按延迟排序，点选延迟较低且稳定的节点即可即时生效。</li>
    <li><b>按需定制偏好</b>前往「设置」调整界面语言（简体中文 / English）、深浅色外观、局域网共享或激活 Prism Pro 体验高级引擎。</li>
  </ol>

  <div class="callout warn">
    <b>请勿在「启动中」连续重复点击</b>
    <p>启动阶段需要加载配置并建立系统网络通道，连续点击按钮可能中断初始化流程。请耐心等待状态指示变为「已连接」或出现明确提示。</p>
  </div>

  <h3>2.3 连接状态说明</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>状态</th><th>说明</th><th>可进行的操作</th></tr></thead>
      <tbody>
        <tr><td>未连接</td><td>网络服务尚未启动或已手动停止</td><td>点击启动、预览节点、预先测速、管理订阅</td></tr>
        <tr><td>启动中</td><td>正在加载配置并建立本地接入通道</td><td>稍候，等待状态就绪</td></tr>
        <tr><td>已连接</td><td>服务运行正常，流量按当前模式转发</td><td>实时切换节点、管理连接、运行 AIM 检测</td></tr>
        <tr><td>启动失败</td><td>配置异常、端口冲突或缺少系统权限</td><td>查看提示卡片，按第 12/13 章快速排查</td></tr>
      </tbody>
    </table>
  </div>

  <h3>2.4 桌面端与移动端操作差异</h3>
  <div class="grid2">
    <div class="card">
      <h4>桌面端（macOS）</h4>
      <ul>
        <li>采用左侧边栏导航，关闭主窗口会最小化至系统托盘继续在后台运行。</li>
        <li>如需彻底退出并自动恢复系统代理设置，请通过托盘菜单选择「退出」。</li>
        <li>可在设置中自由切换「系统代理」与「TUN 虚拟网卡（Pro）」。</li>
      </ul>
    </div>
    <div class="card">
      <h4>移动端（iOS / iPadOS / Android）</h4>
      <ul>
        <li>采用底部五栏导航，大屏 iPad 与手机均自动适配排版。</li>
        <li>切换应用至后台时网络服务保持持续运行；如需断开连接，请在仪表盘点击「停止」。</li>
        <li>固定通过系统网络扩展接管流量，无需手动配置端口。</li>
      </ul>
    </div>
  </div>
</section>

<!-- ==================== 03 ==================== -->
<section class="chapter" id="dashboard">
  <div class="chapter-head"><span class="chapter-num">03</span><h2>仪表盘与流量监控</h2></div>
  <p class="lead">仪表盘聚焦日常最高频的操作与核心运行指标：出站模式切换、一键启停、当前节点、今日累计流量、实时双轨速率波形与三大 Pro 引擎入口。</p>

  <h3>3.1 出站模式（即时生效）</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>模式</th><th>转发行为</th><th>推荐场景</th></tr></thead>
      <tbody>
        <tr><td>规则</td><td>按自定义规则、模块规则与内置/订阅规则智能分流</td><td>日常主力模式，兼顾访问速度与灵活性</td></tr>
        <tr><td>全局</td><td>所有经 Prism 接管的请求均通过当前选中节点转发</td><td>需要统一出口或排查规则问题时</td></tr>
        <tr><td>直连</td><td>所有请求均直接通过本地物理网络发出，不经过节点</td><td>临时停用节点转发但保持日志或内网能力运行</td></tr>
      </tbody>
    </table>
  </div>

  <h3>3.2 当前节点与今日流量</h3>
  <div class="grid2">
    <div class="card">
      <h4>当前节点与快捷选择器</h4>
      <p>展示当前生效节点名称与最新延迟。点击卡片可弹出快捷节点列表，按延迟升序展示，点击即可秒级切换。</p>
    </div>
    <div class="card">
      <h4>今日流量（跨网平滑累计）</h4>
      <p>按自然日统计本机经 Prism 转发的上行与下行总流量。在 Wi-Fi 与蜂窝移动网络之间切换时，数值保持平滑递增，不闪烁、不跳回。</p>
    </div>
  </div>
  <p class="anchor-sub">说明：今日流量为本机统计值，仅供日常参考，具体计费流量请以您的网络服务提供商统计为准。</p>

  <h3>3.3 实时速率与双轨流量波形图</h3>
  <p>仪表盘中部卡片同步展示<strong>下载速率（绿色曲线）</strong>与<strong>上传速率（蓝色曲线）</strong>，以及各自的实时峰值。</p>
  <div class="figure">
    <div class="ui-mock">
      <div class="ui-mock-bar"><span class="ui-dot on"></span><span class="ui-dot"></span><span class="ui-dot"></span><span>仪表盘 · 实时双轨流量监控</span></div>
      <div class="ui-mock-body">
        <div class="mock-wave-card">
          <div class="mock-wave-head">
            <div class="mock-wave-metric down">
              <small>● ↓ 下载 · 峰值 198.5 KB/s</small>
              <b>42.6 KB/s</b>
            </div>
            <div class="mock-wave-metric up">
              <small>● ↑ 上传 · 峰值 36.4 KB/s</small>
              <b>11.8 KB/s</b>
            </div>
          </div>
          <svg class="mock-wave-svg" viewBox="0 0 600 84" preserveAspectRatio="none" aria-hidden="true">
            <defs>
              <linearGradient id="gDown" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#24b414" stop-opacity="0.28"/>
                <stop offset="100%" stop-color="#24b414" stop-opacity="0.02"/>
              </linearGradient>
              <linearGradient id="gUp" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#007aff" stop-opacity="0.26"/>
                <stop offset="100%" stop-color="#007aff" stop-opacity="0.02"/>
              </linearGradient>
            </defs>
            <line x1="0" y1="22" x2="600" y2="22" stroke="currentColor" stroke-opacity="0.08" stroke-dasharray="4 4"/>
            <line x1="0" y1="52" x2="600" y2="52" stroke="currentColor" stroke-opacity="0.08" stroke-dasharray="4 4"/>
            <path d="M0,76 C50,70 80,26 125,32 C170,38 200,14 250,24 C300,34 335,44 385,22 C435,10 470,36 520,28 C555,22 580,32 600,30 L600,82 L0,82 Z" fill="url(#gDown)"/>
            <path d="M0,76 C50,70 80,26 125,32 C170,38 200,14 250,24 C300,34 335,44 385,22 C435,10 470,36 520,28 C555,22 580,32 600,30" fill="none" stroke="#24b414" stroke-width="2.4"/>
            <path d="M0,80 C55,76 90,56 140,60 C190,64 220,44 275,52 C330,60 365,64 415,48 C465,38 500,58 550,52 C575,49 590,54 600,52 L600,82 L0,82 Z" fill="url(#gUp)"/>
            <path d="M0,80 C55,76 90,56 140,60 C190,64 220,44 275,52 C330,60 365,64 415,48 C465,38 500,58 550,52 C575,49 590,54 600,52" fill="none" stroke="#007aff" stroke-width="2.2"/>
            <circle cx="596" cy="30" r="3.5" fill="#24b414"/>
            <circle cx="596" cy="52" r="3.5" fill="#007aff"/>
          </svg>
        </div>
      </div>
    </div>
    <div class="figcap">图 3-1　仪表盘双轨实时流量波形示意：同时清晰呈现下载（绿）与上传（蓝）走势</div>
  </div>
  <ul>
    <li><strong>双曲线完整呈现</strong>：即使上传与下载速率差距较大，两条曲线都会完整显示在画布区域内，避免上传波动被遮挡。</li>
    <li><strong>后台持续输出</strong>：应用切入后台期间仍持续采样记录，回到前台即可直接看到连贯走势，不会从零重新绘制。</li>
  </ul>

  <h3>3.4 Pro 引擎快捷卡片</h3>
  <p>仪表盘下方展示 <strong>Go AIM</strong>、<strong>Go Lan</strong>、<strong>Go Cus</strong> 三张状态卡。激活 Prism Pro 后可直接在此一键启停、触发重测或跳转配置；未激活时控件保持禁用状态，统一在「设置 → Prism Pro」完成激活。</p>
</section>

<!-- ==================== 04 ==================== -->
<section class="chapter" id="proxies">
  <div class="chapter-head"><span class="chapter-num">04</span><h2>代理中心</h2></div>
  <p class="lead">代理中心由四个分页组成：<strong>节点</strong>（全部用户可用）、<strong>连接</strong>、<strong>规则</strong>、<strong>Go Cus</strong>（后三项需 Prism Pro 授权）。</p>

  <h3>4.1 节点页：搜索、AIM 检测与测速</h3>
  <p>顶部单行工具栏依次为节点搜索框、<strong>AIM 检测</strong>（Pro）与<strong>测速</strong>按钮。下方状态区展示当前节点、手动锁定状态、运行状态及实时进度条。</p>

  <div class="figure">
    <div class="ui-mock">
      <div class="ui-mock-bar"><span class="ui-dot on"></span><span class="ui-dot"></span><span class="ui-dot"></span><span>代理中心 · 节点</span></div>
      <div class="ui-mock-body">
        <div class="mock-line">
          <div class="mock-input">搜索节点名称…</div>
          <div class="mock-btn">🎯 AIM 检测</div>
          <div class="mock-btn primary">⚡ 测速</div>
        </div>
        <div class="mock-status">
          <div class="line1">
            当前：<span class="node">新加坡 01</span>
            <span class="badge amber">已指定</span>
            <span class="badge gray">恢复自动</span>
            · <span class="badge green">运行中</span>
          </div>
          <div class="line2">18 AIM 节点 · 检测进度 32/32（100%）</div>
          <div class="mock-progress green"><span style="width:100%"></span></div>
        </div>
        <div class="mock-list">
          <div class="mock-row" style="display:block">
            <div style="display:flex;justify-content:space-between;align-items:center;gap:10px">
              <span class="name">新加坡 01 <span class="badge green">AIM 推荐</span></span>
              <span class="delay">46 ms</span>
            </div>
            <div style="margin-top:6px;display:flex;gap:5px;flex-wrap:wrap;align-items:center">
              <span class="proto">VLESS</span>
              <span class="badge green">服务已验证</span>
              <span class="badge gray">详情</span>
            </div>
          </div>
          <div class="mock-row">
            <span class="name">东京 02 <span class="proto">Trojan</span></span>
            <span class="delay">78 ms</span>
          </div>
          <div class="mock-row">
            <span class="name">备用线路 03 <span class="badge red">代理不可用</span></span>
            <span class="delay" style="color:var(--muted)">超时</span>
          </div>
        </div>
      </div>
    </div>
    <div class="figcap">图 4-1　节点页顶栏、手动锁定/恢复自动状态栏与节点列表结构示意</div>
  </div>

  <h3>4.2 延迟颜色、自动过滤与排序规则</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>显示值</th><th>状态色</th><th>含义</th></tr></thead>
      <tbody>
        <tr><td>&lt; 100 ms</td><td>绿色</td><td>延迟较低，响应迅速</td></tr>
        <tr><td>100 ～ 299 ms</td><td>黄色</td><td>延迟适中，日常可用</td></tr>
        <tr><td>≥ 300 ms</td><td>红色</td><td>延迟偏高，可能影响交互体验</td></tr>
        <tr><td>未测速 / 超时</td><td>灰色</td><td>尚未测速，或节点当前不可达</td></tr>
      </tbody>
    </table>
  </div>
  <ul>
    <li><strong>无效假延迟过滤</strong>：系统会自动识别并过滤异常极低延迟（例如本机虚拟回环造成的失真数值），将其归类为超时，确保展示结果真实可靠。</li>
    <li><strong>智能排序</strong>：普通模式下按有效延迟升序 → 未测速 → 超时排列；开启 Pro + Go AIM 后，综合评估通过的优质节点优先置顶展示。</li>
    <li><strong>手动锁定与恢复自动</strong>：手动点选某个节点后，顶部会显示「已指定」徽标，后续自动测速或优选不会覆盖您的选择；若该手动节点超时，顶部会给出温和提示。点击「恢复自动」即可一键重新交由系统自动择优。</li>
    <li><strong>预览模式</strong>：未启动连接时仍可浏览已导入节点并进行预测速，启动后再点击切换节点。</li>
  </ul>

  <h3>4.3 节点 AIM 检测详情弹窗（全量多语言）</h3>
  <p>已探测节点在第二行右侧提供「详情」按钮，点击可打开单节点检测详情弹窗：</p>
  <ul>
    <li>展示节点出口基础信息、综合评分、延迟与总体连通状态。</li>
    <li>逐项列出各服务维度的五级评估结果（<span class="badge green">已验证</span> <span class="badge blue">可访问</span> <span class="badge amber">部分支持</span> <span class="badge red">已封锁</span> <span class="badge gray">未知</span>）、耗时、状态与判定依据说明。</li>
    <li><strong>随应用语言即时切换</strong>：在设置中切换「简体中文 / English」后，节点列表红标、延迟状态、实时检测看板、详情弹窗状态与判定说明以及导出报告都会立即同步为对应语言，无需重新检测。</li>
    <li><strong>导出标准单节点报告</strong>：点击底部「导出单节点报告」，系统将生成简洁的纯文本诊断摘要（不含敏感正文），自动复制到剪贴板并调用系统保存/分享界面。</li>
  </ul>

  <h3>4.4 连接页（Pro）</h3>
  <p>实时观测当前全部活跃连接，顶部汇总总上行、总下行、实时速率与活跃连接数；列表展示连接状态、协议、来源与目标地址、命中规则、实际出站与流量。</p>
  <div class="grid2">
    <div class="card">
      <h4>暂停与快照</h4>
      <p>点击「暂停」可冻结当前列表便于逐条排查，再次点击恢复实时流式刷新。</p>
    </div>
    <div class="card">
      <h4>快捷操作</h4>
      <p>支持关闭单条连接或全部连接、清空界面历史记录、复制目标地址，以及为目标一键生成「直连 / 走节点 / 拦截」规则。</p>
    </div>
  </div>

  <h3>4.5 规则页（Pro）</h3>
  <p>分为「自定义规则」与「生效规则」两区。自定义规则自上而下优先匹配，优先级高于订阅规则。</p>
  <ul>
    <li><strong>手动新增</strong>：输入域名、IP 网段或关键词并指定策略（直连、拦截或特定节点/策略组），输入子域名时可自动归一化为根域名规则。</li>
    <li><strong>批量快捷选取</strong>：支持直接从「连接」或「分析」中采集到的域名与 IP 列表中勾选多个目标，一次性批量生成规则。</li>
  </ul>
</section>

<!-- ==================== 05 ==================== -->
<section class="chapter" id="subscription">
  <div class="chapter-head"><span class="chapter-num">05</span><h2>订阅与节点导入</h2></div>
  <p class="lead">订阅页集中管理您的全部节点来源。支持链接订阅、二维码扫描与手动单节点导入，兼容主流标准节点配置格式。</p>

  <h3>5.1 三种导入方式</h3>
  <div class="grid3">
    <div class="card">
      <h4>订阅链接</h4>
      <p>粘贴 <code>http://</code> 或 <code>https://</code> 订阅地址并可选填写备注名，点击「添加并更新」自动解析节点并同步展示用量/到期信息（若订阅源提供）。</p>
    </div>
    <div class="card">
      <h4>二维码扫码</h4>
      <p>点击页面扫码入口，通过摄像头或图片识别标准节点二维码或订阅链接，快速完成录入。</p>
    </div>
    <div class="card">
      <h4>手动添加节点</h4>
      <p>点击手动添加入口，直接粘贴单条或多条标准节点链接，适合自建服务器或临时测试线路。</p>
    </div>
  </div>

  <h3>5.2 订阅卡片管理</h3>
  <ul>
    <li><strong>独立启停</strong>：通过卡片开关可随时停用某个订阅，停用后其节点暂时不参与分流，但地址与备注仍保留。</li>
    <li><strong>单个 / 全部更新</strong>：支持单卡刷新或右上角「全部更新」。若某次拉取失败，应用会自动保留上次成功缓存的节点，避免节点列表被清空。</li>
    <li><strong>每日自动更新</strong>：在「设置 → 高级」中开启「启动时自动更新订阅（每天一次）」后，应用每日首次打开自动同步已启用订阅。</li>
    <li><strong>重命名与删除</strong>：行内修改本地备注名即时生效；删除操作需二次确认，避免误删。</li>
    <li><strong>云端同步（Pro）</strong>：Prism Pro 订阅与买断用户支持在已授权设备间同步订阅清单（具体权限以当前授权方案为准）。</li>
  </ul>

  <h3>5.3 支持的常见标准协议</h3>
  <p>支持常见标准网络传输协议配置（如 Shadowsocks、VMess、VLESS、Trojan、Hysteria / Hysteria2、TUIC、AnyTLS、SOCKS5、HTTP 等）以及常见标准订阅编码格式；配置中无法识别的无效条目会被自动忽略，不影响其余有效节点的正常导入。</p>
</section>

<!-- ==================== 06 ==================== -->
<section class="chapter" id="analytics">
  <div class="chapter-head"><span class="chapter-num">06</span><h2>流量分析</h2></div>
  <p class="lead">分析页将连接流量聚合成「分流占比、Top 主机名、规则统计与规则命中」四大视图，帮助您清晰掌握流量去向并持续优化规则。</p>

  <div class="grid2">
    <div class="card">
      <h4>分流占比</h4>
      <p>以直观占比条呈现<span class="badge blue">代理</span><span class="badge green">直连</span><span class="badge orange">Go Lan</span>三类出站的流量比例与精确字节数。</p>
    </div>
    <div class="card">
      <h4>Top 主机名（域名 / IP 双视图）</h4>
      <p>展示流量最高的前 12 个目标，支持一键切换「域名」与「IP」独立视图、按关键词搜索，并可在行尾一键添加分流规则。</p>
    </div>
    <div class="card">
      <h4>规则类型统计</h4>
      <p>展示当前生效规则按匹配类型（如域名后缀、关键词、IP 网段等）的分布数量。</p>
    </div>
    <div class="card">
      <h4>规则命中排行</h4>
      <p>按规则统计实际命中次数与流量规模，便于验证自定义规则是否真正生效或被前序规则覆盖。</p>
    </div>
  </div>

  <div class="figure">
    <div class="flow">
      <div class="flow-node accent"><b>查看分析</b><span>发现大流量目标</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node"><b>评估策略</b><span>决定直连 / 代理 / 拦截</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node"><b>一键加规则</b><span>自动提取根域名或网段</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node green"><b>回归验证</b><span>在连接与命中排行确认</span></div>
    </div>
    <div class="figcap">图 6-1　从流量观测到规则优化的闭环操作</div>
  </div>
  <p class="anchor-sub">历史聚合统计保存在本机；未启动连接时页面顶部会提示「仅展示已采集数据」，切页或停止连接不会丢失已有统计。</p>
</section>

<!-- ==================== 07 ==================== -->
<section class="chapter" id="settings">
  <div class="chapter-head"><span class="chapter-num">07</span><h2>系统设置</h2></div>
  <p class="lead">设置页涵盖外观语言、接入方式、本地端口、Go Lan 快捷入口、高级行为、日志诊断、软件信息与 Prism Pro 授权。所有改动即时生效并自动保存。</p>

  <h3>7.1 外观与语言</h3>
  <ul>
    <li><strong>界面语言</strong>：提供「跟随系统 / 简体中文 / English」，切换后全站文案及代理中心节点 AIM 检测详情即时同步更新。</li>
    <li><strong>深浅色外观</strong>：支持「自动 / 深色 / 浅色」，自动模式随操作系统主题平滑切换。</li>
  </ul>

  <h3>7.2 接入模式（桌面端）与本地入站</h3>
  <div class="kv">
    <div class="k">系统代理</div><div>接管读取系统代理设置的应用流量，免费可用；停止连接或退出时自动恢复系统原代理配置。</div>
    <div class="k">TUN 虚拟网卡（Pro）</div><div>在网络层接管更广泛的应用流量，需 Pro 授权与系统网络权限；连接状态下切换会自动重新生效。</div>
    <div class="k">混合代理端口</div><div>同一本地端口同时提供 HTTP 与 SOCKS5 接入，合法范围 <code>1024–65535</code>，输入越界自动回退有效值。</div>
    <div class="k">允许局域网连接</div><div>开启后允许同一局域网下的其他设备接入本机代理，并在下方直接展示本机局域网代理地址。</div>
    <div class="k">设置系统代理 / 自启动</div><div>桌面端专有，可控制启动连接时是否自动写入系统代理，以及登录后是否自动启动客户端。</div>
  </div>

  <h3>7.3 高级选项与关于帮助</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>设置项</th><th>作用说明</th><th>使用建议</th></tr></thead>
      <tbody>
        <tr><td>IPv6</td><td>启用 IPv6 解析与转发支持</td><td>仅在本地网络与节点均完整支持 IPv6 时开启</td></tr>
        <tr><td>阻止 QUIC</td><td>拦截基于 UDP 的 QUIC 流量并引导回退至常规 TCP</td><td>当部分应用出现连接不稳定或规则未按预期命中时尝试开启</td></tr>
        <tr><td>切换策略时关闭连接</td><td>切换节点后断开已有长连接，使新节点立即接管</td><td>默认开启；如需减少切换瞬间中断可按需关闭</td></tr>
        <tr><td>启动时自动更新订阅</td><td>每天首次打开应用自动刷新已启用订阅</td><td>推荐保持开启，自动获取最新可用节点</td></tr>
      </tbody>
    </table>
  </div>
  <p>在「关于帮助」区域可随时查看当前软件版本号，并直达官方<strong>用户指南</strong>、<strong>服务条款</strong>、<strong>隐私政策</strong>、<strong>提交工单</strong>与<strong>官方频道</strong>。</p>
</section>

<!-- ==================== 08 ==================== -->
<section class="chapter" id="pro">
  <div class="chapter-head"><span class="chapter-num">08</span><h2>Prism Pro 授权</h2></div>
  <p class="lead">激活 Prism Pro 可解锁多订阅管理、订阅云端同步、TUN 虚拟网卡模式、连接管理、自定义规则以及 Go AIM / Go Lan / Go Cus 三大引擎。</p>

  <h3>8.1 授权类型</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>方案名称</th><th>有效期说明</th><th>特点</th></tr></thead>
      <tbody>
        <tr><td>试用版 (Trial)</td><td>按发放有效期生效</td><td>适合体验完整 Pro 功能</td></tr>
        <tr><td>Pro 订阅版</td><td>按订阅周期生效，临近到期提前提醒</td><td>支持续期与多设备名额管理</td></tr>
        <tr><td>终身买断版</td><td>授权版本范围内永久有效</td><td>一次授权长期使用</td></tr>
        <tr><td>内测体验授权</td><td>按受邀活动周期生效</td><td>面向受邀体验用户，具体名额与权益以授权信息页显示为准</td></tr>
      </tbody>
    </table>
  </div>

  <h3>8.2 激活步骤</h3>
  <ol class="steps">
    <li><b>打开唯一激活入口</b>前往「设置 → Prism Pro」卡片点击进入激活弹窗。</li>
    <li><b>填写授权凭证</b>输入官方发放的授权密钥（License Key）与购买/登记时使用的电子邮箱，建议直接粘贴并避免多余空格。</li>
    <li><b>完成绑定</b>点击确认激活。验证通过后，设置页、仪表盘与代理中心的全部 Pro 功能即刻解锁。</li>
  </ol>

  <h3>8.3 实时设备名额同步与反向激活</h3>
  <div class="grid2">
    <div class="card">
      <h4>实时查看与同步</h4>
      <p>点击「设置 → Prism Pro」卡片进入「授权信息」弹窗，可查看并复制<strong>设备 ID</strong>、查看当前订阅方案、到期时间与剩余天数、<strong>实时已用/总设备名额</strong>及上次校验日期。打开弹窗或从官网管理后台切回应用时，设备名额会自动同步，也可手动点击「校验授权」立即刷新。</p>
    </div>
    <div class="card">
      <h4>反向激活（解绑本机）</h4>
      <p>更换设备前，可在「授权信息」弹窗点击「反向激活」将本机解绑，立即释放一个设备名额供新设备使用（受邀内测授权不支持自助解绑）。解绑后若需恢复，在名额充足时重新输入密钥与邮箱即可。</p>
    </div>
  </div>

  <h3>8.4 常见授权提示排查</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>界面提示</th><th>常见原因</th><th>处理方法</th></tr></thead>
      <tbody>
        <tr><td>密钥无效或格式有误</td><td>复制不完整、包含多余空格或全角字符</td><td>重新从官方邮件或后台完整复制授权密钥</td></tr>
        <tr><td>邮箱不匹配</td><td>输入邮箱与授权登记邮箱不一致</td><td>请填写购买或申领授权时绑定的同一邮箱</td></tr>
        <tr><td>设备名额已满</td><td>当前授权绑定设备数已达上限</td><td>在闲置旧设备执行「反向激活」，或在官网管理后台解绑旧设备后重试</td></tr>
        <tr><td>离线待校验</td><td>当前网络暂时无法连接授权服务</td><td>Pro 功能会暂时挂起，网络恢复后自动恢复正常，无需重复激活</td></tr>
        <tr><td>操作过于频繁</td><td>短时间内连续提交过多请求</td><td>请按提示稍候片刻后再试</td></tr>
        <tr><td>授权已到期或被解绑</td><td>订阅周期结束或在管理后台解除了本机绑定</td><td>续期或确认设备名额后重新激活即可</td></tr>
      </tbody>
    </table>
  </div>
</section>

<!-- ==================== 09 ==================== -->
<section class="chapter" id="goaim">
  <div class="chapter-head"><span class="chapter-num">09</span><h2>Go AIM 智能优选</h2></div>
  <p class="lead">Go AIM 是 Pro 专属的链路质量检测与智能择优引擎，能够综合评估各节点对常见在线 AI 服务与主流流媒体服务的真实连通性与延迟表现，并自动为您推荐稳定可用的节点。</p>

  <h3>9.1 开启与实时检测看板</h3>
  <ol class="steps">
    <li><b>确认前置条件</b>已激活 Prism Pro、已导入有效节点，且仪表盘连接状态为「已连接」。</li>
    <li><b>启动检测</b>在仪表盘开启 Go AIM 开关，或在「代理中心 → 节点」点击「🎯 AIM 检测」（或仪表盘「重测」）。</li>
    <li><b>查看双阶段看板</b>节点页会实时展示当前阶段（快速存活筛查 → 深度服务检测）、存活节点数、检测进度、已耗时与当前正在检测的节点。</li>
    <li><b>应用优选结果</b>检测完成后，优质节点会自动标注「AIM 推荐」并按综合质量排序靠前。</li>
  </ol>

  <h3>9.2 五级评估标识与详情导出</h3>
  <p>为避免误导，节点列表仅直接展示<strong>已通过完整验证</strong>的服务标签；对于代理链路不可用的节点会标注红色「代理不可用」提示。点击节点第二行的「详情」，可查看完整五级评估状态：</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>状态标识</th><th>中文 / English</th><th>含义说明</th></tr></thead>
      <tbody>
        <tr><td><span class="badge green">已验证</span></td><td>已验证 / Verified</td><td>真实请求验证通过，服务正常可用</td></tr>
        <tr><td><span class="badge blue">可访问</span></td><td>可访问 / Accessible</td><td>基础入口可达，但完整业务特征尚待进一步确认</td></tr>
        <tr><td><span class="badge amber">部分支持</span></td><td>部分支持 / Partial</td><td>仅部分目录或基础能力可用</td></tr>
        <tr><td><span class="badge red">已封锁</span></td><td>已封锁 / Blocked</td><td>目标服务返回明确受限或拒绝响应</td></tr>
        <tr><td><span class="badge gray">未知</span></td><td>未知 / Unknown</td><td>请求超时或网络抖动未能获得明确结论，可稍后重测</td></tr>
      </tbody>
    </table>
  </div>

  <h3>9.3 自动优选与手动锁定</h3>
  <ul>
    <li><strong>自动优选模式</strong>：开启 Go AIM 后自动选取综合表现最佳的节点，并在当前节点异常失联时自动平滑切换至备用优质节点。</li>
    <li><strong>手动锁定优先</strong>：如果您在节点页或仪表盘手动选择了指定节点，界面会显示「已指定」徽标，系统将严格尊重您的手动选择；随时点击「恢复自动」即可切回智能优选。</li>
  </ul>
</section>

<!-- ==================== 10 ==================== -->
<section class="chapter" id="golan">
  <div class="chapter-head"><span class="chapter-num">10</span><h2>Go Lan 私有内网</h2></div>
  <p class="lead">Go Lan（Pro）帮助您在外出时通过加密隧道安全访问家庭、办公室或工作室的私有内网资源（如 NAS、路由器、内部管理系统），并在回到同一局域网时自动切换本地直连。</p>

  <h3>10.1 多内网档案与完全空白隔离</h3>
  <ol class="steps">
    <li><b>打开配置弹窗</b>从仪表盘 Go Lan 卡片或「设置 → Go Lan」点击「配置」。</li>
    <li><b>新增独立内网档案</b>点击「+ 新增内网」创建独立档案（例如「家里」「办公室」「工作室」）。</li>
    <li><b>纯净空白初始化</b><strong>每次新建内网配置时，所有表单项均默认为完全空白</strong>，绝不会复制或继承已有配置中的服务器地址、端口、密钥、网段、DNS、托管地址或设备码，彻底避免多内网串配风险。</li>
    <li><b>按需独立启停</b>每个内网档案均可单独开启或关闭，互不干扰；保存后即可在主界面查看各档案当前处于「直连」还是「隧道」状态。</li>
  </ol>

  <h3>10.2 两种接入方式</h3>
  <div class="grid2">
    <div class="card">
      <h4>手动配置</h4>
      <p>支持标准加密隧道配置（WireGuard 参数，支持将整段 <code>.conf</code> 配置粘贴到快捷识别框自动填入）或单条合规节点分享链接，再填写需要访问的内网网段（如 <code>192.168.10.0/24</code>）即可。</p>
    </div>
    <div class="card">
      <h4>托管下发</h4>
      <p>适用于由您自建或管理员托管的内网服务：填写托管服务器地址与本机设备识别码，点击「立即拉取」自动同步配置，补充内网网段后保存启用。</p>
    </div>
  </div>

  <h3>10.3 同局域网自动直连（On-Demand）与连通性检测</h3>
  <div class="figure">
    <div class="flow">
      <div class="flow-node accent"><b>访问内网设备</b><span>如 192.168.10.10</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node"><b>识别当前物理网络</b><span>按单个档案独立判断</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node green"><b>身处目标局域网</b><span>自动走本地直连，原生满速</span></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node"><b>外出 / 蜂窝网络</b><span>自动经加密隧道安全回连</span></div>
    </div>
    <div class="figcap">图 10-1　Go Lan 单档案智能直连与远程隧道切换流程</div>
  </div>
  <ul>
    <li><strong>独立判定</strong>：每个档案拥有独立的「同局域网自动直连」开关，彼此独立判断，互不影响。</li>
    <li><strong>网段冲突提示</strong>：若外出连接的公共 Wi-Fi 网段恰好与家庭内网完全重合（例如同为 <code>192.168.1.0/24</code>），建议为家庭内网规划更不易冲突的私有网段，或临时关闭该档案的自动直连开关。</li>
    <li><strong>内网服务连通性检测</strong>：弹窗底部支持输入内网 <code>IP:端口</code>（推荐带端口号），一键测试目标内网设备的可达性与延迟。</li>
  </ul>
</section>

<!-- ==================== 11 ==================== -->
<section class="chapter" id="gocus">
  <div class="chapter-head"><span class="chapter-num">11</span><h2>Go Cus 模块扩展</h2></div>
  <p class="lead">Go Cus（Pro）面向进阶用户与网络调试场景，提供模块化的分流覆写、URL 改写、本地 Host 映射、自定义脚本与 HTTPS 调试能力。</p>

  <h3>11.1 模块导入与可视化管理</h3>
  <ul>
    <li><strong>多种导入途径</strong>：支持通过可信远程链接、直接粘贴文本导入主流标准模块格式（如 <code>.sgmodule</code>、<code>.conf</code>、<code>.plugin</code>、<code>.stoverride</code>），也可在对应分栏中直接手动新建、编辑与启停单条规则、改写、Host 映射或脚本。</li>
    <li><strong>官方精选模板库</strong>：内置通用净化、隐私请求头清理、短链还原与自定义本地 Host 映射四类开箱即用模板，点击一键添加并自动生效。</li>
    <li><strong>精细控制</strong>：提供「总开关 + 单模块开关 + 二次确认删除」，修改后自动热重载，无需手动重启应用。</li>
  </ul>

  <h3>11.2 脚本调试与 HTTPS 调试（MitM）</h3>
  <div class="grid2">
    <div class="card">
      <h4>自定义脚本与试运行</h4>
      <p>支持管理请求/响应阶段的自定义调试脚本，并提供内置安全测试入口，便于在正式启用前验证脚本输入输出是否符合预期。</p>
    </div>
    <div class="card">
      <h4>HTTPS 调试与本机 CA 证书</h4>
      <p>仅在个人合规开发调试场景下按需开启：在 MitM 分栏生成本机专属 CA 证书，通过系统浏览器下载安装并在系统设置中开启信任后，仅对您明确列出的调试主机名生效。</p>
    </div>
  </div>
  <div class="callout danger">
    <b>证书与模块安全警示</b>
    <p>CA 证书私钥仅保存在当前设备，切勿分享给他人或在公共设备上启用 MitM。请只导入来源完全可信的模块与脚本；调试完毕后请及时关闭 MitM 开关并从系统中移除该本地 CA 证书。</p>
  </div>
</section>

<!-- ==================== 12 ==================== -->
<section class="chapter" id="logs">
  <div class="chapter-head"><span class="chapter-num">12</span><h2>运行日志与诊断</h2></div>
  <p class="lead">遇到启动异常、节点不可达、规则未命中或内网无法连通时，运行日志是最直接的排查依据。</p>

  <h3>12.1 七大独立模块分类</h3>
  <p>在「设置 → 运行日志」点击「查看日志」，界面按模块严格划分为七个独立标签，并实时显示各分类条目数，切换标签零等待：</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>分类</th><th>记录内容</th><th>适用排查场景</th></tr></thead>
      <tbody>
        <tr><td>内核</td><td>连接启停、入站端口、系统代理与核心状态</td><td>启动失败、端口占用、权限不足</td></tr>
        <tr><td>节点</td><td>节点解析、延迟测速与出站切换</td><td>节点超时、切换异常</td></tr>
        <tr><td>规则</td><td>规则加载与自定义分流生效状态</td><td>规则未生效、策略不符预期</td></tr>
        <tr><td>Go AIM</td><td>检测进度、质量评估与自动择优（支持按批次/节点/服务/级别筛选与专项导出）</td><td>AIM 评估异常、结果排查</td></tr>
        <tr><td>Go Lan</td><td>内网档案加载、直连识别与连通性测试</td><td>内网无法访问、直连状态异常</td></tr>
        <tr><td>Go Cus</td><td>模块解析、改写与脚本运行状态</td><td>模块导入失败、改写未触发</td></tr>
        <tr><td>订阅</td><td>订阅拉取、格式识别与节点数变化</td><td>订阅更新失败、节点为空</td></tr>
      </tbody>
    </table>
  </div>

  <h3>12.2 自动容量管理与一键导出</h3>
  <ul>
    <li><strong>自动滚动保护</strong>：日志弹窗右上角实时显示当前占用空间与上限；超出容量上限时系统会自动滚动清理较旧日志并保留最新记录，长期运行也不会持续占用磁盘空间。</li>
    <li><strong>一键导出</strong>：点击底部「导出日志」会按七个分类整理成清晰的分章节文本，自动复制到剪贴板并调用系统保存或分享面板（桌面端可直接保存为文本文件，移动端直接调用系统文件保存/分享）。</li>
    <li><strong>提交工单前请脱敏</strong>：分享或上传日志前，请务必隐去个人订阅令牌、私有内网地址、自定义敏感域名，切勿附带授权密钥或任何私钥。</li>
  </ul>
</section>

<!-- ==================== 13 ==================== -->
<section class="chapter" id="faq">
  <div class="chapter-head"><span class="chapter-num">13</span><h2>常见问题</h2></div>
  <p class="lead">按「连接启动 → 节点测速 → Pro 引擎 → 授权同步 → 系统兼容」整理最高频问题与最短排查路径。</p>

  <details class="faq" open>
    <summary>点击启动后一直停在「启动中」或提示失败怎么办？</summary>
    <div class="answer">
      <p>首次启动请等待数秒，避免连续点击。若提示失败，建议按顺序排查：① 确认已导入且启用至少一个有效节点；② 在设置中更换混合代理端口以排除端口冲突；③ 桌面端先切回「系统代理」验证是否为 TUN 权限问题；④ 完全退出应用后重新打开。仍未解决请导出「内核」分类日志提交工单。</p>
    </div>
  </details>

  <details class="faq">
    <summary>桌面端停止连接或退出后无法正常上网怎么办？</summary>
    <div class="answer">
      <p>正常停止或通过托盘「退出」都会自动恢复系统代理。若因系统异常断电或强制结束进程导致系统代理残留，重新打开 Prism 执行一次「启动 → 停止」即可自动清理恢复。</p>
    </div>
  </details>

  <details class="faq">
    <summary>节点列表为空，或更新订阅失败怎么办？</summary>
    <div class="answer">
      <p>请确认订阅链接可正常访问且未过期、订阅卡片开关处于开启状态。免费版仅支持 1 个订阅来源；若更新失败，应用会自动保留上次缓存节点。可打开「设置 → 运行日志 → 订阅」查看具体原因。</p>
    </div>
  </details>

  <details class="faq">
    <summary>为什么有些节点测速显示「超时」，但没有 1～4 ms 的极低延迟？</summary>
    <div class="answer">
      <p>极低的毫秒数通常属于本机虚拟地址或异常回环响应，不能反映真实链路延迟，应用已自动过滤此类失真值并归为超时。若大量节点超时，建议先更新订阅并在稳定网络下重新测速。</p>
    </div>
  </details>

  <details class="faq">
    <summary>开启 Go AIM 后我手动选了节点，为什么不再自动切换？</summary>
    <div class="answer">
      <p>手动选择节点后，界面顶部会出现「已指定」标识，系统会锁定您的选择而不擅自覆盖。如需恢复自动优选，只需点击状态栏中的「恢复自动」按钮即可。</p>
    </div>
  </details>

  <details class="faq">
    <summary>切换应用语言后，节点 AIM 检测详情还是旧语言吗？</summary>
    <div class="answer">
      <p>不会。在「设置 → 外观语言」切换简体中文或 English 后，代理中心节点列表状态、AIM 检测详情弹窗（包含评估标签、评分、判定说明）以及导出的标准单节点报告都会即时切换为当前语言，无需重新探测。</p>
    </div>
  </details>

  <details class="faq">
    <summary>Go Lan 新建第二个内网配置时，会覆盖或带入第一个配置吗？</summary>
    <div class="answer">
      <p>不会。每个内网档案相互完全隔离，点击「+ 新增内网」创建的配置默认为全空白表单，不会复制已有档案中的服务器、密钥、网段、托管地址或设备码，也不会影响已启用档案的正常运行。</p>
    </div>
  </details>

  <details class="faq">
    <summary>已经回到家里 Wi-Fi，Go Lan 为什么仍显示「隧道」而不是「直连」？</summary>
    <div class="answer">
      <p>请依次检查：① 该档案已开启且勾选了「同局域网自动直连」；② 填写的内网网段（LAN CIDR）准确覆盖当前家庭局域网网段；③ 设备当前确实连接在该物理 Wi-Fi 下而非蜂窝网络。</p>
    </div>
  </details>

  <details class="faq">
    <summary>在官网管理后台解绑设备后，APP 里显示的设备名额怎么更新？</summary>
    <div class="answer">
      <p>在 APP 中打开「设置 → Prism Pro」进入「授权信息」弹窗，系统会自动与授权中心同步最新设备名额；从官网切回 APP 时也会自动刷新，您也可以随时点击「校验授权」立即手动对齐。</p>
    </div>
  </details>

  <details class="faq">
    <summary>移动端切到后台一段时间后连接被系统断开怎么办？</summary>
    <div class="answer">
      <p>部分手机系统在省电模式下会限制后台网络连接。建议在系统设置中为 Prism 关闭省电优化并允许后台运行，同时保持系统 VPN 授权有效。</p>
    </div>
  </details>

  <details class="faq">
    <summary>为什么日志里较早前的记录自动不见了？</summary>
    <div class="answer">
      <p>运行日志内置固定容量上限并自动滚动保留最新记录，以防止长期运行持续占用存储空间。如需留存排查记录，建议在复现问题后第一时间点击「导出日志」。</p>
    </div>
  </details>
</section>

<!-- ==================== 14 ==================== -->
<section class="chapter" id="security">
  <div class="chapter-head"><span class="chapter-num">14</span><h2>安全、隐私与合规声明</h2></div>
  <p class="lead">Prism 坚持数据最小化与本地优先原则，致力于保护用户隐私与系统安全；同时请您严格遵守适用法律法规与软件授权协议。</p>

  <h3>14.1 隐私与本地数据原则</h3>
  <div class="grid2">
    <div class="card">
      <h4>本地优先存储</h4>
      <p>您的界面偏好、分流规则、流量统计、运行日志及自定义模块均保存在当前设备本地，Prism 不会主动采集或上传您的浏览记录或明文流量内容。</p>
    </div>
    <div class="card">
      <h4>按需加密通信</h4>
      <p>仅在您主动触发订阅更新、Pro 授权激活/校验、订阅云同步（Pro）、托管内网拉取或节点质量检测时，应用才会与对应目标地址发起必要的加密网络通信。</p>
    </div>
  </div>

  <h3>14.2 账号与凭证保护建议</h3>
  <ul>
    <li>请妥善保管您的设备锁屏密码、授权密钥（License Key）、订阅链接、私有内网密钥与本机 CA 证书，切勿在公开社区、群聊或截图中泄露。</li>
    <li>请仅从 Prism 官方渠道下载安装包，切勿使用来源不明的第三方修改版、破解版或共享授权，以免造成账号被盗或流量被劫持。</li>
    <li>请仅导入您信任的规则模块与脚本；如不再需要 HTTPS 调试，请及时关闭 MitM 并在系统证书管理中删除对应本地 CA 证书。</li>
  </ul>

  <h3>14.3 合规使用与免责声明</h3>
  <div class="callout warn">
    <b>合法合规使用承诺</b>
    <p>1. Prism 是一款中立的本地网络路由管理、链路质量检测与私有内网互联客户端软件，<strong>不提供、不内置、不推荐任何第三方网络节点、线路或内容服务</strong>。</p>
    <p>2. 使用本软件时，您必须严格遵守您所在地及服务所在国家/地区的全部适用法律法规、监管要求、网络服务条款及所在组织的信息安全规范，严禁将本软件用于任何违法违规、侵害他人合法权益或破坏网络秩序的活动。</p>
    <p>3. 您对自行导入的任何订阅链接、节点配置、自定义规则、第三方模块、脚本及所有网络访问行为承担全部独立责任；因违规使用或导入不可信第三方配置造成的任何损失或法律后果，由使用者自行承担。</p>
  </div>

  <h3>14.4 知识产权与反逆向声明</h3>
  <div class="callout">
    <b>著作权保护</b>
    <p>Prism 软件、界面设计、品牌标识及本用户使用指南的著作权与相关知识产权均归 Prism 官方所有。未经官方书面许可，任何个人或组织不得对本软件及配套文档进行抄袭、篡改、反编译、反汇编、逆向工程、破解或绕过授权验证机制，亦不得进行未经授权的二次打包、镜像分发或商业利用。官方保留对侵权及恶意破坏行为依法追究责任的权利。</p>
  </div>
</section>

<!-- ==================== 15 ==================== -->
<section class="chapter" id="glossary">
  <div class="chapter-head"><span class="chapter-num">15</span><h2>术语速查与附录</h2></div>
  <p class="lead">汇总指南中常见核心概念与快速入口，方便随时查阅。</p>

  <h3>15.1 术语速查</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>术语</th><th>简明含义</th></tr></thead>
      <tbody>
        <tr><td>节点</td><td>由您导入的一条可用网络出站配置</td></tr>
        <tr><td>订阅</td><td>用于批量同步和更新节点配置的远程链接</td></tr>
        <tr><td>分流 / 规则</td><td>根据域名、IP 网段或关键词决定请求走直连、节点或拦截的匹配策略</td></tr>
        <tr><td>系统代理 / TUN</td><td>桌面端两种流量接入方式；TUN 为网络层全局接管（需 Pro）</td></tr>
        <tr><td>混合代理端口</td><td>同一本地端口同时兼容 HTTP 与 SOCKS5 协议的接入入口</td></tr>
        <tr><td>预览模式</td><td>连接未启动时浏览节点列表和执行预测速的状态</td></tr>
        <tr><td>Go AIM</td><td>Pro 链路质量检测与智能优选引擎，支持详情查看与多语言报告导出</td></tr>
        <tr><td>Go Lan</td><td>Pro 多档案私有内网加密互联引擎，支持同局域网自动直连</td></tr>
        <tr><td>Go Cus</td><td>Pro 模块化规则覆写、改写、Host、脚本与调试扩展引擎</td></tr>
        <tr><td>反向激活</td><td>将当前设备从授权名额中解绑，释放额度供其他设备使用</td></tr>
      </tbody>
    </table>
  </div>

  <h3>15.2 版本与帮助渠道</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>项目</th><th>说明</th></tr></thead>
      <tbody>
        <tr><td>产品名称</td><td>Prism</td></tr>
        <tr><td>指南对应版本</td><td>v0.4.33（更新日期：2026-12-01）</td></tr>
        <tr><td>支持平台</td><td>macOS · iOS / iPadOS · Android</td></tr>
        <tr><td>获取支持</td><td>应用内「设置 → 关于帮助」可直达官方用户指南、服务条款、隐私政策、工单系统与官方频道</td></tr>
      </tbody>
    </table>
  </div>
</section>

<footer class="foot">
  <div class="foot-brand">Prism · 官方用户使用指南（v0.4.33）</div>
  <div>© Prism. 保留所有权利。本指南随客户端版本持续更新，界面细节请以您当前安装的版本为准。</div>
  <div class="foot-links">
    <a href="https://prism.sarl/guide" target="_blank" rel="noopener noreferrer">官方指南</a>
    <a href="https://prism.sarl/terms" target="_blank" rel="noopener noreferrer">服务条款</a>
    <a href="https://prism.sarl/privacy" target="_blank" rel="noopener noreferrer">隐私政策</a>
    <a href="https://prism.sarl/ticket" target="_blank" rel="noopener noreferrer">提交工单</a>
  </div>
</footer>
</main>
</div>

<button type="button" class="back-top" id="backTop" aria-label="返回顶部" title="返回顶部">↑</button>

<script>
(function () {
  var root = document.documentElement;
  var params = new URLSearchParams(window.location.search);

  // 1. 网站嵌入模式 (?embed=1) 与主题参数 (?theme=dark|light)
  var isEmbed = params.get("embed") === "1" || params.get("embed") === "true";
  if (isEmbed) root.classList.add("is-embed");

  var themeParam = params.get("theme");
  var savedTheme = null;
  try { savedTheme = localStorage.getItem("prism_guide_theme"); } catch (e) {}
  var systemDark = window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches;

  function applyTheme(mode) {
    var dark = mode === "dark";
    root.setAttribute("data-theme", dark ? "dark" : "light");
    var label = dark ? "深色" : "浅色";
    var dBtn = document.getElementById("themeToggleDesktop");
    var mBtn = document.getElementById("themeToggleMobile");
    if (dBtn) dBtn.textContent = label;
    if (mBtn) mBtn.textContent = label;
  }

  applyTheme(
    themeParam === "dark" || themeParam === "light"
      ? themeParam
      : (savedTheme === "dark" || savedTheme === "light" ? savedTheme : (systemDark ? "dark" : "light"))
  );

  function toggleTheme() {
    var next = root.getAttribute("data-theme") === "dark" ? "light" : "dark";
    applyTheme(next);
    try { localStorage.setItem("prism_guide_theme", next); } catch (e) {}
  }
  ["themeToggleDesktop", "themeToggleMobile"].forEach(function (id) {
    var el = document.getElementById(id);
    if (el) el.addEventListener("click", toggleTheme);
  });

  // 2. 站内实时关键词筛选（同时覆盖章节与 FAQ）
  var chapters = Array.prototype.slice.call(document.querySelectorAll("section.chapter"));
  var faqs = Array.prototype.slice.call(document.querySelectorAll("details.faq"));
  var inputs = [
    document.getElementById("guideSearchDesktop"),
    document.getElementById("guideSearchMobile")
  ].filter(Boolean);
  var clears = [
    document.getElementById("searchClearDesktop"),
    document.getElementById("searchClearMobile")
  ].filter(Boolean);
  var statuses = [
    document.getElementById("searchStatusDesktop"),
    document.getElementById("searchStatusMobile")
  ].filter(Boolean);

  function applySearch(raw, source) {
    var q = (raw || "").trim().toLowerCase();
    inputs.forEach(function (inp) {
      if (inp !== source) inp.value = raw;
    });
    clears.forEach(function (btn) {
      btn.classList.toggle("show", q.length > 0);
    });

    if (!q) {
      chapters.forEach(function (ch) { ch.classList.remove("search-hidden"); });
      faqs.forEach(function (f) { f.classList.remove("search-hidden"); });
      statuses.forEach(function (s) { s.classList.remove("show"); s.textContent = ""; });
      notifyEmbedHeight();
      return;
    }

    var matchedChapters = 0;
    chapters.forEach(function (ch) {
      var text = (ch.textContent || "").toLowerCase();
      var hit = text.indexOf(q) !== -1;
      ch.classList.toggle("search-hidden", !hit);
      if (hit) matchedChapters++;
    });

    faqs.forEach(function (f) {
      var hit = (f.textContent || "").toLowerCase().indexOf(q) !== -1;
      f.classList.toggle("search-hidden", !hit);
      if (hit) f.open = true;
    });

    var msg = matchedChapters > 0
      ? "匹配到 " + matchedChapters + " 个相关章节"
      : "未找到匹配内容，可尝试更简短的关键词";
    statuses.forEach(function (s) { s.textContent = msg; s.classList.add("show"); });
    notifyEmbedHeight();
  }

  inputs.forEach(function (inp) {
    inp.addEventListener("input", function () { applySearch(inp.value, inp); });
  });
  clears.forEach(function (btn) {
    btn.addEventListener("click", function () { applySearch("", null); });
  });

  // 移动端点击目录项后自动收起目录折叠框
  var mobileToc = document.getElementById("mobileToc");
  if (mobileToc) {
    mobileToc.querySelectorAll("a").forEach(function (a) {
      a.addEventListener("click", function () { mobileToc.open = false; });
    });
  }

  // 3. 目录滚动高亮与返回顶部按钮
  var tocLinks = Array.prototype.slice.call(document.querySelectorAll(".toc a"));
  var backTop = document.getElementById("backTop");

  function updateScrollState() {
    if (backTop) backTop.classList.toggle("show", window.scrollY > 420);
    var activeId = chapters[0] ? chapters[0].id : "";
    for (var i = 0; i < chapters.length; i++) {
      var ch = chapters[i];
      if (ch.classList.contains("search-hidden")) continue;
      if (ch.getBoundingClientRect().top <= 140) activeId = ch.id;
    }
    tocLinks.forEach(function (link) {
      link.classList.toggle("active", link.getAttribute("href") === "#" + activeId);
    });
  }
  window.addEventListener("scroll", updateScrollState, { passive: true });
  updateScrollState();

  if (backTop) {
    backTop.addEventListener("click", function () {
      window.scrollTo({ top: 0, behavior: "smooth" });
    });
  }

  // 4. 供宿主网站 iframe 自适应高度与外部主题同步（可选监听）
  function notifyEmbedHeight() {
    if (!isEmbed || window.parent === window) return;
    try {
      window.parent.postMessage({
        type: "prism-guide-height",
        height: document.documentElement.scrollHeight
      }, "*");
    } catch (e) {}
  }
  window.addEventListener("load", notifyEmbedHeight);
  window.addEventListener("resize", notifyEmbedHeight);
  window.addEventListener("message", function (ev) {
    if (ev && ev.data && ev.data.type === "prism-guide-theme") {
      if (ev.data.theme === "dark" || ev.data.theme === "light") {
        applyTheme(ev.data.theme);
      }
    }
  });
  faqs.forEach(function (f) { f.addEventListener("toggle", notifyEmbedHeight); });
})();
</script>
</body>
</html>
