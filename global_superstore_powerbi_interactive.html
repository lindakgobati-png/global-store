<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Global Superstore · Dashboard</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,400;1,700&family=DM+Mono:wght@300;400;500&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#f6f4ff; --bg2:#eeeaff; --bg3:#e5e0ff;
  --ink:#1a1035; --ink2:#2d2060; --ink3:#6b5fa8;
  --primary:#6c3fff; --primary2:#8b5cf6;
  --primary-glow:rgba(108,63,255,0.1);
  --coral:#ff4d6d; --coral2:#ff6b85; --coral-glow:rgba(255,77,109,0.1);
  --emerald:#00b894; --emerald2:#00d9b0; --emerald-glow:rgba(0,184,148,0.1);
  --amber:#f59e0b; --amber2:#fbbf24; --amber-glow:rgba(245,158,11,0.1);
  --sky:#0ea5e9; --sky2:#38bdf8;
  --terra:var(--coral); --terra2:var(--coral2); --terra-glow:var(--coral-glow);
  --teal:var(--emerald); --teal2:var(--emerald2); --teal-glow:var(--emerald-glow);
  --gold:var(--amber); --gold2:var(--amber2); --gold-glow:var(--amber-glow);
  --purple:var(--primary); --purple-glow:var(--primary-glow);
  --paper:#ffffff; --paper2:#f6f4ff;
  --muted:rgba(26,16,53,0.52); --muted2:rgba(26,16,53,0.36);
  --line:rgba(108,63,255,0.1); --line2:rgba(108,63,255,0.2);
  --card:#ffffff; --card-hover:#f9f7ff;
  --shadow:0 2px 16px rgba(108,63,255,0.08);
  --shadow-lg:0 8px 32px rgba(108,63,255,0.15);
  --nav-h:58px;
}
*{margin:0;padding:0;box-sizing:border-box;}
html,body{width:100%;height:100%;overflow:hidden;font-family:'Inter',sans-serif;background:var(--bg);color:var(--ink);}

/* ── NAV ── */
#topNav{
  position:fixed;top:0;left:0;right:0;height:var(--nav-h);z-index:1000;
  display:flex;align-items:center;justify-content:space-between;padding:0 2rem;
  background:rgba(246,244,255,0.97);backdrop-filter:blur(20px);
  border-bottom:2px solid rgba(108,63,255,.12);
  box-shadow:0 2px 20px rgba(108,63,255,.08);
}
.nav-brand{display:flex;flex-direction:column;gap:1px;}
.nav-brand-sub{font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.3em;text-transform:uppercase;color:var(--primary);}
.nav-brand-name{font-family:'Playfair Display',serif;font-size:1rem;font-weight:700;color:var(--ink);line-height:1;}
.nav-tabs{display:flex;gap:.2rem;background:rgba(108,63,255,.06);padding:.3rem;border-radius:8px;border:1px solid rgba(108,63,255,.12);}
.nav-tab{font-family:'DM Mono',monospace;font-size:.58rem;letter-spacing:.12em;text-transform:uppercase;padding:.45rem 1.1rem;border-radius:5px;cursor:pointer;color:var(--muted);background:none;border:none;transition:all .25s;white-space:nowrap;}
.nav-tab:hover{color:var(--primary);background:rgba(108,63,255,.08);}
.nav-tab.active{color:#fff;background:var(--primary);font-weight:500;box-shadow:0 2px 12px rgba(108,63,255,.35);}
.nav-right{display:flex;align-items:center;gap:1rem;}
.nav-badge{font-family:'DM Mono',monospace;font-size:.52rem;letter-spacing:.1em;text-transform:uppercase;padding:.3rem .7rem;border:1px solid rgba(0,184,148,.4);color:var(--emerald);border-radius:3px;background:var(--emerald-glow);}
.nav-date{font-family:'DM Mono',monospace;font-size:.52rem;color:var(--muted2);}

/* ── PAGE SYSTEM ── */
.page{position:fixed;top:var(--nav-h);left:0;right:0;bottom:0;overflow-y:auto;overflow-x:hidden;opacity:0;pointer-events:none;transition:opacity .4s ease;}
.page.active{opacity:1;pointer-events:all;}

/* ══════════ HOME ══════════ */
#page-home{background:var(--bg);}
.video-bg{position:absolute;inset:0;width:100%;height:100%;overflow:hidden;z-index:0;}
.video-bg canvas{position:absolute;inset:0;width:100%;height:100%;}
.video-overlay{position:absolute;inset:0;
  background:linear-gradient(135deg,rgba(246,244,255,.82),rgba(238,234,255,.65) 50%,rgba(246,244,255,.82)),
  linear-gradient(to top,rgba(246,244,255,.95) 0%,transparent 50%);}
.home-layout{position:relative;z-index:2;display:grid;grid-template-columns:1fr 1fr;gap:3rem;align-items:center;min-height:calc(100vh - var(--nav-h));padding:3rem 3rem 4rem;}
.home-eyebrow{display:inline-flex;align-items:center;gap:.6rem;font-family:'DM Mono',monospace;font-size:.58rem;letter-spacing:.28em;text-transform:uppercase;color:var(--primary);padding:.35rem 1rem;background:var(--primary-glow);border:1px solid rgba(108,63,255,.25);margin-bottom:1.8rem;opacity:0;animation:fadeUp .7s ease forwards .2s;}
.home-eyebrow-dot{width:5px;height:5px;border-radius:50%;background:var(--primary);animation:blink 2s infinite;}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.3}}
.home-title{font-family:'Playfair Display',serif;font-size:clamp(2.4rem,5vw,4.2rem);font-weight:900;line-height:.95;letter-spacing:-.02em;margin-bottom:1.5rem;opacity:0;animation:fadeUp .8s ease forwards .4s;color:var(--ink);}
.home-title em{font-style:italic;color:var(--coral);}
.home-title .hl-teal{color:var(--primary);}
.home-subtitle{font-size:.95rem;font-weight:300;color:var(--muted);line-height:1.8;max-width:440px;margin-bottom:2.2rem;opacity:0;animation:fadeUp .8s ease forwards .6s;}
.home-ctas{display:flex;gap:.8rem;flex-wrap:wrap;opacity:0;animation:fadeUp .8s ease forwards .8s;}
.btn-terra{background:var(--primary);color:#fff;font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.15em;text-transform:uppercase;padding:.75rem 1.8rem;border:none;cursor:pointer;transition:all .2s;box-shadow:0 4px 16px rgba(108,63,255,.35);border-radius:3px;}
.btn-terra:hover{background:var(--primary2);transform:translateY(-2px);box-shadow:0 8px 24px rgba(108,63,255,.45);}
.btn-outline{background:none;border:1.5px solid rgba(108,63,255,.3);color:var(--primary);font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.15em;text-transform:uppercase;padding:.75rem 1.8rem;cursor:pointer;transition:all .3s;border-radius:3px;}
.btn-outline:hover{border-color:var(--primary);background:var(--primary-glow);}

/* KPI cards */
.home-right{opacity:0;animation:fadeUp .9s ease forwards 1s;}
.kpi-grid-home{display:grid;grid-template-columns:1fr 1fr;gap:.75rem;}
.kpi-card-home{background:var(--card);border:1px solid var(--line);padding:1.4rem 1.2rem;position:relative;overflow:hidden;transition:box-shadow .3s,transform .3s;cursor:default;box-shadow:var(--shadow);border-radius:4px;}
.kpi-card-home:hover{box-shadow:var(--shadow-lg);transform:translateY(-2px);}
.kpi-card-home::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;}
.kpi-card-home:nth-child(1)::before{background:linear-gradient(to right,#00b894,#00d9b0);}
.kpi-card-home:nth-child(2)::before{background:linear-gradient(to right,#f59e0b,#fbbf24);}
.kpi-card-home:nth-child(3)::before{background:linear-gradient(to right,#0ea5e9,#38bdf8);}
.kpi-card-home:nth-child(4)::before{background:linear-gradient(to right,#6c3fff,#8b5cf6);}
.kpi-card-home:nth-child(5)::before{background:linear-gradient(to right,#ff4d6d,#ff6b85);}
.kpi-lbl{font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.2em;text-transform:uppercase;color:var(--muted2);margin-bottom:.5rem;}
.kpi-val{font-family:'Playfair Display',serif;font-size:2.2rem;font-weight:700;line-height:1;color:var(--ink);}
.kpi-val.danger{color:var(--coral);}
.kpi-val.success{color:var(--emerald);}
.kpi-sub{font-size:.72rem;color:var(--muted2);margin-top:.35rem;font-style:italic;}
.kpi-card-home.wide{grid-column:1/-1;display:flex;align-items:center;gap:2rem;padding:1.2rem 1.5rem;background:linear-gradient(135deg,rgba(255,77,109,.06),rgba(108,63,255,.05));}
.kpi-wide-num{font-family:'Playfair Display',serif;font-size:3.5rem;font-weight:900;font-style:italic;color:var(--coral);white-space:nowrap;}
.kpi-wide-text{font-size:.85rem;color:var(--muted);line-height:1.7;}
.kpi-wide-text strong{color:var(--ink);font-weight:500;}

/* Ticker */
.ticker{overflow:hidden;background:var(--ink2);padding:.65rem 0;position:absolute;bottom:0;left:0;right:0;z-index:3;}
.ticker-track{display:inline-flex;gap:3.5rem;animation:ticker 28s linear infinite;white-space:nowrap;}
.ticker-item{font-family:'DM Mono',monospace;font-size:.55rem;letter-spacing:.1em;text-transform:uppercase;color:rgba(255,255,255,.3);display:flex;gap:.5rem;align-items:center;}
.ticker-item .up{color:#00d9b0;}
.ticker-item .dn{color:#ff6b85;}
@keyframes ticker{from{transform:translateX(0)}to{transform:translateX(-50%)}}

/* ══════════ DASHBOARD ══════════ */
#page-dashboard{background:var(--bg2);}
.dash-inner{padding:1.8rem 2rem;min-height:calc(100vh - var(--nav-h));}
.filter-bar{display:flex;align-items:center;gap:.8rem;margin-bottom:1.6rem;flex-wrap:wrap;}
.filter-label{font-family:'DM Mono',monospace;font-size:.55rem;letter-spacing:.2em;text-transform:uppercase;color:var(--muted2);}
.filter-btn{font-family:'DM Mono',monospace;font-size:.55rem;letter-spacing:.1em;text-transform:uppercase;padding:.35rem .8rem;border:1px solid var(--line2);background:#fff;color:var(--muted);cursor:pointer;border-radius:4px;transition:all .2s;}
.filter-btn:hover{border-color:var(--primary);color:var(--primary);background:var(--primary-glow);}
.filter-btn.active{background:var(--primary);border-color:var(--primary);color:#fff;box-shadow:0 2px 8px rgba(108,63,255,.3);}
.filter-sep{width:1px;height:16px;background:var(--line2);}
.kpi-strip{display:grid;grid-template-columns:repeat(5,1fr);gap:.75rem;margin-bottom:1.6rem;}
.kpi-strip-card{background:var(--card);border:1px solid var(--line);padding:1.2rem 1rem;position:relative;overflow:hidden;transition:box-shadow .3s,transform .3s;box-shadow:var(--shadow);border-radius:4px;}
.kpi-strip-card:hover{box-shadow:var(--shadow-lg);transform:translateY(-2px);}
.kpi-strip-card::after{content:'';position:absolute;bottom:0;left:0;width:0;height:3px;transition:width .5s ease;}
.kpi-strip-card:hover::after{width:100%;}
.kpi-strip-card:nth-child(1)::after{background:var(--emerald);}
.kpi-strip-card:nth-child(2)::after{background:var(--amber);}
.kpi-strip-card:nth-child(3)::after{background:var(--sky);}
.kpi-strip-card:nth-child(4)::after{background:var(--primary);}
.kpi-strip-card:nth-child(5)::after{background:var(--coral);}
.ks-lbl{font-family:'DM Mono',monospace;font-size:.48rem;letter-spacing:.18em;text-transform:uppercase;color:var(--muted2);margin-bottom:.4rem;}
.ks-val{font-family:'Playfair Display',serif;font-size:1.9rem;font-weight:700;line-height:1;color:var(--ink);}
.ks-val.danger{color:var(--coral);}
.ks-note{font-size:.68rem;color:var(--muted2);margin-top:.25rem;}
.chart-grid{display:grid;grid-template-columns:2fr 1fr;gap:.75rem;margin-bottom:.75rem;}
.chart-grid-2{display:grid;grid-template-columns:1fr 1fr 1fr;gap:.75rem;}
.chart-box{background:var(--card);border:1px solid var(--line);padding:1.4rem;box-shadow:var(--shadow);border-radius:4px;}
.cb-header{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:1.2rem;}
.cb-title{font-family:'Playfair Display',serif;font-size:1rem;font-weight:700;color:var(--ink);line-height:1.2;}
.cb-sub{font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted2);margin-top:.2rem;}
.cb-badge{font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.1em;text-transform:uppercase;padding:.2rem .5rem;border-radius:3px;}
.badge-up{background:rgba(0,184,148,.12);color:var(--emerald);border:1px solid rgba(0,184,148,.3);}
.badge-dn{background:rgba(255,77,109,.1);color:var(--coral);border:1px solid rgba(255,77,109,.25);}

/* regional bars */
.trend-chart-wrap{position:relative;height:180px;}
.reg-bar-list{display:flex;flex-direction:column;gap:.7rem;}
.reg-bar-item{cursor:pointer;}
.reg-bar-meta{display:flex;justify-content:space-between;margin-bottom:.25rem;}
.reg-bar-name{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.06em;color:var(--muted);}
.reg-bar-val{font-family:'DM Mono',monospace;font-size:.6rem;color:var(--primary);}
.reg-bar-track{height:6px;background:rgba(108,63,255,.08);border-radius:4px;overflow:hidden;}
.reg-bar-fill{height:100%;border-radius:4px;width:0;transition:width 1.2s cubic-bezier(.16,1,.3,1);}

/* donut */
.donut-container{display:flex;flex-direction:column;align-items:center;gap:1rem;}
.donut-legend{width:100%;display:flex;flex-direction:column;gap:.5rem;}
.dl-item{display:flex;align-items:center;gap:.6rem;padding:.3rem 0;border-bottom:1px solid var(--line);}
.dl-dot{width:8px;height:8px;border-radius:50%;flex-shrink:0;}
.dl-name{font-family:'Inter',sans-serif;font-size:.75rem;color:var(--muted);flex:1;}
.dl-val{font-family:'DM Mono',monospace;font-size:.65rem;color:var(--ink);font-weight:500;}

/* discount */
.discount-compare{display:grid;grid-template-columns:1fr 1fr;gap:.75rem;height:100%;}
.dc-half{background:rgba(108,63,255,.03);border:1px solid var(--line);padding:1.2rem;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:.5rem;border-radius:4px;}
.dc-num{font-family:'Playfair Display',serif;font-size:2.8rem;font-weight:900;line-height:1;}
.dc-label{font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted2);}
.dc-note{font-size:.75rem;color:var(--muted);line-height:1.6;}

/* subcat bars */
.subcat-list{display:flex;flex-direction:column;gap:.6rem;}
.sc-item{display:flex;align-items:center;gap:.6rem;}
.sc-name{font-family:'DM Mono',monospace;font-size:.58rem;letter-spacing:.04em;color:var(--muted);width:70px;flex-shrink:0;}
.sc-track{flex:1;height:14px;background:rgba(108,63,255,.05);border-radius:3px;overflow:hidden;position:relative;}
.sc-fill{height:100%;border-radius:3px;width:0;transition:width 1.3s cubic-bezier(.16,1,.3,1);display:flex;align-items:center;justify-content:flex-end;padding-right:4px;}
.sc-fill-val{font-family:'DM Mono',monospace;font-size:.48rem;color:rgba(255,255,255,.9);}

/* ══════════ INSIGHTS ══════════ */
#page-insights{background:var(--bg);}
.insights-inner{padding:2rem;min-height:calc(100vh - var(--nav-h));}
.insights-hero{margin-bottom:2rem;}
.insights-hero-title{font-family:'Playfair Display',serif;font-size:clamp(1.6rem,3.5vw,2.6rem);font-weight:900;line-height:1.05;margin-bottom:.6rem;color:var(--ink);}
.insights-hero-title em{font-style:italic;color:var(--primary);}
.insights-hero-sub{font-size:.88rem;font-weight:300;color:var(--muted);line-height:1.75;max-width:600px;}
.insights-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:.75rem;margin-bottom:.75rem;}
.insight-card{background:var(--card);border:1px solid var(--line);padding:1.5rem;position:relative;overflow:hidden;transition:box-shadow .3s,transform .3s;box-shadow:var(--shadow);border-radius:4px;}
.insight-card:hover{box-shadow:var(--shadow-lg);transform:translateY(-3px);}
.insight-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;}
.insight-card:nth-child(1)::before{background:linear-gradient(to right,#ff4d6d,#ff6b85);}
.insight-card:nth-child(2)::before{background:linear-gradient(to right,#00b894,#00d9b0);}
.insight-card:nth-child(3)::before{background:linear-gradient(to right,#f59e0b,#fbbf24);}
.insight-card:nth-child(4)::before{background:linear-gradient(to right,#6c3fff,#8b5cf6);}
.insight-card:nth-child(5)::before{background:linear-gradient(to right,#0ea5e9,#38bdf8);}
.insight-card:nth-child(6)::before{background:linear-gradient(to right,#f59e0b,#ff4d6d);}
.ic-num{font-family:'DM Mono',monospace;font-size:.48rem;letter-spacing:.25em;text-transform:uppercase;color:var(--muted2);margin-bottom:.6rem;}
.ic-title{font-family:'Playfair Display',serif;font-size:1.05rem;font-weight:700;line-height:1.2;margin-bottom:.7rem;color:var(--ink);}
.ic-body{font-size:.8rem;font-weight:300;color:var(--muted);line-height:1.75;}
.ic-stat{font-family:'Playfair Display',serif;font-size:2rem;font-weight:900;margin-top:.8rem;line-height:1;}
.ic-stat.terra{color:var(--coral);}
.ic-stat.teal{color:var(--emerald);}
.ic-stat.gold{color:var(--amber);}
.ic-tag{display:inline-flex;align-items:center;gap:.4rem;margin-top:.8rem;font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.12em;text-transform:uppercase;padding:.25rem .6rem;border:1px solid;border-radius:3px;}
.ic-tag.up{border-color:rgba(0,184,148,.3);color:var(--emerald);background:var(--emerald-glow);}
.ic-tag.dn{border-color:rgba(255,77,109,.3);color:var(--coral);background:var(--coral-glow);}
.ic-tag.nt{border-color:rgba(245,158,11,.3);color:var(--amber);background:var(--amber-glow);}
.insights-wide{display:grid;grid-template-columns:1fr 1fr;gap:.75rem;}
.insight-wide-card{background:var(--card);border:1px solid var(--line);padding:1.8rem;display:grid;grid-template-columns:auto 1fr;gap:1.5rem;align-items:center;box-shadow:var(--shadow);border-radius:4px;transition:box-shadow .3s;}
.insight-wide-card:hover{box-shadow:var(--shadow-lg);}
.iwc-stat{text-align:center;}
.iwc-num{font-family:'Playfair Display',serif;font-size:3.5rem;font-weight:900;font-style:italic;line-height:1;color:var(--coral);}
.iwc-lbl{font-family:'DM Mono',monospace;font-size:.48rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted2);margin-top:.3rem;}
.iwc-text h3{font-family:'Playfair Display',serif;font-size:1.1rem;font-weight:700;margin-bottom:.5rem;line-height:1.2;color:var(--ink);}
.iwc-text h3 em{font-style:italic;color:var(--primary);}
.iwc-text p{font-size:.8rem;font-weight:300;color:var(--muted);line-height:1.75;}

/* ══════════ STRATEGY ══════════ */
#page-strategy{background:var(--bg2);}
.strategy-inner{padding:2rem;min-height:calc(100vh - var(--nav-h));}
.strategy-header{margin-bottom:2rem;}
.strategy-title{font-family:'Playfair Display',serif;font-size:clamp(1.6rem,3.5vw,2.6rem);font-weight:900;line-height:1.05;margin-bottom:.5rem;color:var(--ink);}
.strategy-title em{font-style:italic;color:var(--amber);}
.strategy-sub{font-size:.88rem;font-weight:300;color:var(--muted);line-height:1.75;max-width:580px;}
.rec-list{display:flex;flex-direction:column;gap:.75rem;margin-bottom:1.5rem;}
.rec-card{background:var(--card);border:1px solid var(--line);display:grid;grid-template-columns:64px 1fr auto;align-items:center;gap:0;overflow:hidden;transition:box-shadow .3s,transform .3s;box-shadow:var(--shadow);border-radius:4px;}
.rec-card:hover{box-shadow:var(--shadow-lg);transform:translateY(-1px);}
.rec-num{display:flex;align-items:center;justify-content:center;height:100%;font-family:'Playfair Display',serif;font-size:2.8rem;font-weight:900;color:rgba(108,63,255,.1);border-right:1px solid var(--line);padding:1.4rem .5rem;}
.rec-body{padding:1.4rem 1.5rem;}
.rec-tag{font-family:'DM Mono',monospace;font-size:.48rem;letter-spacing:.22em;text-transform:uppercase;margin-bottom:.4rem;display:flex;align-items:center;gap:.4rem;}
.rec-tag-dot{width:4px;height:4px;border-radius:50%;}
.rec-title{font-family:'Playfair Display',serif;font-size:1.05rem;font-weight:700;margin-bottom:.4rem;color:var(--ink);line-height:1.2;}
.rec-title em{font-style:italic;}
.rec-text{font-size:.78rem;font-weight:300;color:var(--muted);line-height:1.7;max-width:580px;}
.rec-meta{padding:1.4rem 1.5rem;border-left:1px solid var(--line);display:flex;flex-direction:column;gap:.7rem;min-width:160px;}
.rm-lbl{font-family:'DM Mono',monospace;font-size:.44rem;letter-spacing:.18em;text-transform:uppercase;color:var(--muted2);margin-bottom:.15rem;}
.rm-val{font-family:'DM Mono',monospace;font-size:.7rem;letter-spacing:.03em;}
.rm-val.good{color:var(--emerald);}
.rm-val.med{color:var(--amber);}
.rm-val.hi{color:var(--coral);}
.timeline-wrap{background:var(--card);border:1px solid var(--line);padding:1.8rem;box-shadow:var(--shadow);border-radius:4px;}
.tl-header{margin-bottom:1.5rem;}
.tl-title{font-family:'Playfair Display',serif;font-size:1.1rem;font-weight:700;color:var(--ink);}
.tl-sub{font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted2);margin-top:.2rem;}
.timeline{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--line);}
.tl-phase{background:var(--bg2);padding:1.2rem 1rem;}
.tl-phase-label{font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.2em;text-transform:uppercase;margin-bottom:.5rem;display:flex;align-items:center;gap:.5rem;}
.tl-phase-dot{width:8px;height:8px;border-radius:50%;flex-shrink:0;}
.tl-phase-title{font-family:'Playfair Display',serif;font-size:.95rem;font-weight:700;color:var(--ink);margin-bottom:.5rem;line-height:1.2;}
.tl-phase-text{font-size:.75rem;font-weight:300;color:var(--muted);line-height:1.7;}
.tl-tag{display:inline-block;margin-top:.6rem;font-family:'DM Mono',monospace;font-size:.45rem;letter-spacing:.1em;text-transform:uppercase;padding:.2rem .5rem;border:1px solid var(--line2);color:var(--primary);background:var(--primary-glow);margin-right:.3rem;border-radius:2px;}

/* ── SHARED ── */
.sec-label{font-family:'DM Mono',monospace;font-size:.55rem;letter-spacing:.28em;text-transform:uppercase;color:var(--primary);display:flex;align-items:center;gap:.8rem;margin-bottom:.6rem;}
.sec-label::after{content:'';flex:1;height:1px;background:linear-gradient(to right,rgba(108,63,255,.3),transparent);}

/* ── ANIMATIONS ── */
@keyframes fadeUp{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:translateY(0)}}
@keyframes drawLine{from{stroke-dashoffset:800}to{stroke-dashoffset:0}}
@keyframes countUp{from{opacity:0}to{opacity:1}}

/* ── RESPONSIVE ── */
@media(max-width:900px){
  .home-layout{grid-template-columns:1fr;}
  .kpi-strip{grid-template-columns:repeat(3,1fr);}
  .chart-grid,.chart-grid-2{grid-template-columns:1fr;}
  .insights-grid,.insights-wide{grid-template-columns:1fr;}
  .rec-card{grid-template-columns:1fr;}
  .rec-meta{border-left:none;border-top:1px solid var(--line);}
  .timeline{grid-template-columns:1fr;}
  .nav-tabs{gap:0;}
  .nav-tab{padding:.4rem .7rem;font-size:.5rem;}
  .nav-right{display:none;}
}
@media(max-width:600px){
  .kpi-strip{grid-template-columns:1fr 1fr;}
  .kpi-grid-home{grid-template-columns:1fr 1fr;}
  #topNav{padding:0 1rem;}
  .dash-inner,.insights-inner,.strategy-inner{padding:1rem;}
  .home-layout{padding:1.5rem 1rem 4rem;}
}

/* ── INTERACTIVE DASHBOARD ADDITIONS ── */
.filter-btn{font-family:'DM Mono',monospace;font-size:.55rem;letter-spacing:.1em;text-transform:uppercase;padding:.35rem .8rem;border:1px solid rgba(108,63,255,.18);background:#fff;color:var(--muted);cursor:pointer;border-radius:3px;transition:all .2s;box-shadow:0 1px 4px rgba(108,63,255,.06);}
.filter-btn:hover{border-color:var(--primary);color:var(--primary);background:var(--primary-glow);}
.filter-btn.active{background:var(--primary);border-color:var(--primary);color:#fff;box-shadow:0 2px 10px rgba(108,63,255,.3);}
.filter-bar{display:flex;align-items:center;gap:.55rem;margin-bottom:1rem;padding:.7rem 1rem;background:#fff;border:1px solid rgba(108,63,255,.1);border-radius:6px;box-shadow:0 1px 8px rgba(108,63,255,.06);flex-wrap:wrap;}
.filter-label{font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.18em;text-transform:uppercase;color:var(--muted2);}
.filter-sep{width:1px;height:14px;background:rgba(108,63,255,.12);}
.kpi-strip-card{transition:transform .2s,box-shadow .2s;}
.kpi-strip-card:hover{transform:translateY(-3px);box-shadow:var(--shadow-lg);}
.dl-item{cursor:pointer;border-radius:3px;padding:.2rem .3rem;margin-bottom:.1rem;transition:all .2s;}
.dl-item:hover{background:rgba(108,63,255,.05);}
.dc-half{transition:all .2s;}
.dc-half:hover{transform:translateY(-2px);box-shadow:0 4px 16px rgba(108,63,255,.12);}
.sc-item{transition:all .18s;}
.sc-item:hover{background:rgba(108,63,255,.04);border-radius:3px;}
</style>
</head>
<body>

<!-- ═══ TOP NAV ═══ -->
<nav id="topNav">
  <div class="nav-brand">
    <span class="nav-brand-sub">Annual Report</span>
    <span class="nav-brand-name">Global Superstore</span>
  </div>
  <div class="nav-tabs">
    <button class="nav-tab active" data-page="home">⌂ Home</button>
    <button class="nav-tab" data-page="dashboard">⬡ Dashboard</button>
    <button class="nav-tab" data-page="insights">◈ Insights</button>
    <button class="nav-tab" data-page="strategy">◎ Strategy</button>
  </div>
  <div class="nav-right">
    <span class="nav-badge">● Live Data</span>
    <span class="nav-date" id="navDate"></span>
  </div>
</nav>

<!-- ═══════════════════════════════
     PAGE 1 — HOME
═══════════════════════════════ -->
<div class="page active" id="page-home">
  <!-- Animated canvas background -->
  <div class="video-bg">
    <canvas id="bgCanvas"></canvas>
    <div class="video-overlay"></div>
  </div>

  <div class="home-layout">
    <!-- Left: Story -->
    <div class="home-left">
      <div class="home-eyebrow"><span class="home-eyebrow-dot"></span>Global Superstore · FY 2012–2023</div>
      <h1 class="home-title">The <em>Rise</em> &amp;<br>the Hidden<br><span class="hl-teal">Cost</span> of Growth</h1>
      <p class="home-subtitle">$13M in revenue. $1.47M in profit. 13,000 orders that lost money. This dashboard tells the full story — the wins, the gaps, and the three moves that could change everything.</p>
      <div class="home-ctas">
        <button class="btn-terra" data-page="dashboard">Explore Dashboard →</button>
        <button class="btn-outline" data-page="strategy">View Strategy</button>
      </div>
    </div>

    <!-- Right: KPIs -->
    <div class="home-right">
      <div class="kpi-grid-home">
        <div class="kpi-card-home">
          <div class="kpi-lbl">Total Sales</div>
          <div class="kpi-val success" data-count="13" data-suffix="M">0M</div>
          <div class="kpi-sub">All regions combined</div>
        </div>
        <div class="kpi-card-home">
          <div class="kpi-lbl">Total Profit</div>
          <div class="kpi-val" data-count="1.47" data-suffix="M">0M</div>
          <div class="kpi-sub">After all deductions</div>
        </div>
        <div class="kpi-card-home">
          <div class="kpi-lbl">Total Orders</div>
          <div class="kpi-val" data-count="25" data-suffix="K">0K</div>
          <div class="kpi-sub">Globally processed</div>
        </div>
        <div class="kpi-card-home">
          <div class="kpi-lbl">Profit Margin</div>
          <div class="kpi-val" data-count="12" data-suffix="%">0%</div>
          <div class="kpi-sub">Below ~15% avg</div>
        </div>
        <div class="kpi-card-home wide">
          <div class="kpi-wide-num">13K</div>
          <div class="kpi-wide-text"><strong>Orders lost money</strong> — 52% of all transactions resulted in a net loss. The business is scaling, but not profiting.</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Ticker -->
  <div class="ticker">
    <div class="ticker-track">
      <span class="ticker-item">Total Revenue <span class="up">▲ $13M</span></span>
      <span class="ticker-item">Profit Margin <span class="dn">▼ 12%</span></span>
      <span class="ticker-item">Central Region <span class="up">▲ Top Performer</span></span>
      <span class="ticker-item">Technology <span class="up">▲ 37.5% of Sales</span></span>
      <span class="ticker-item">Discounted Orders <span class="dn">▼ Near-Zero Profit</span></span>
      <span class="ticker-item">Loss Orders <span class="dn">▼ 13K Transactions</span></span>
      <span class="ticker-item">Copiers <span class="up">▲ #1 Sub-Category</span></span>
      <span class="ticker-item">East Region <span class="dn">▼ Underperforming</span></span>
      <span class="ticker-item">Total Revenue <span class="up">▲ $13M</span></span>
      <span class="ticker-item">Profit Margin <span class="dn">▼ 12%</span></span>
      <span class="ticker-item">Central Region <span class="up">▲ Top Performer</span></span>
      <span class="ticker-item">Technology <span class="up">▲ 37.5% of Sales</span></span>
      <span class="ticker-item">Discounted Orders <span class="dn">▼ Near-Zero Profit</span></span>
      <span class="ticker-item">Loss Orders <span class="dn">▼ 13K Transactions</span></span>
      <span class="ticker-item">Copiers <span class="up">▲ #1 Sub-Category</span></span>
      <span class="ticker-item">East Region <span class="dn">▼ Underperforming</span></span>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════
     PAGE 2 — DASHBOARD
═══════════════════════════════ -->
<!-- ═══════════════════════════════
     PAGE 2 — DASHBOARD (FULLY INTERACTIVE)
═══════════════════════════════ -->
<div class="page" id="page-dashboard">
  <div class="dash-inner">

    <!-- ── FILTER + ACTIVE STATE BAR ── -->
    <div class="filter-bar" id="filterBar">
      <span class="filter-label">Year:</span>
      <button class="filter-btn active" data-g="year" data-v="all">All Years</button>
      <button class="filter-btn" data-g="year" data-v="2021">2021</button>
      <button class="filter-btn" data-g="year" data-v="2022">2022</button>
      <button class="filter-btn" data-g="year" data-v="2023">2023</button>
      <div class="filter-sep"></div>
      <span class="filter-label">Category:</span>
      <button class="filter-btn active" data-g="cat" data-v="all">All Categories</button>
      <button class="filter-btn" data-g="cat" data-v="tech">Technology</button>
      <button class="filter-btn" data-g="cat" data-v="furn">Furniture</button>
      <button class="filter-btn" data-g="cat" data-v="office">Office Supplies</button>
      <div class="filter-sep"></div>
      <span class="filter-label">Region:</span>
      <button class="filter-btn active" data-g="region" data-v="all">All Regions</button>
      <button class="filter-btn" data-g="region" data-v="central">Central</button>
      <button class="filter-btn" data-g="region" data-v="north">North</button>
      <button class="filter-btn" data-g="region" data-v="east">East</button>
      <button class="filter-btn" data-g="region" data-v="asia">North Asia</button>
      <div class="filter-sep" style="margin-left:auto;"></div>
      <span id="activeFilterLabel" style="font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.1em;text-transform:uppercase;color:var(--muted2);">Showing: <strong id="activeFilterVal" style="color:var(--primary);">All Data</strong></span>
      <button id="clearFiltersBtn" onclick="clearAll()" style="display:none;font-family:'DM Mono',monospace;font-size:.48rem;letter-spacing:.1em;text-transform:uppercase;padding:.25rem .6rem;border:1px solid rgba(255,77,109,.35);background:none;color:var(--coral);cursor:pointer;border-radius:2px;transition:all .2s;">✕ Clear</button>
    </div>

    <!-- ── KPI STRIP (live updating) ── -->
    <div class="kpi-strip">
      <div class="kpi-strip-card" id="kpi0">
        <div class="ks-lbl">Total Sales</div>
        <div class="ks-val" id="kpiSales">$13.0M</div>
        <div class="ks-note" id="kpiSalesNote">↑ 4× growth since 2012</div>
      </div>
      <div class="kpi-strip-card" id="kpi1">
        <div class="ks-lbl">Total Profit</div>
        <div class="ks-val" id="kpiProfit">$1.47M</div>
        <div class="ks-note" id="kpiProfitNote">↑ Margin under pressure</div>
      </div>
      <div class="kpi-strip-card" id="kpi2">
        <div class="ks-lbl">Orders</div>
        <div class="ks-val" id="kpiOrders">25.0K</div>
        <div class="ks-note" id="kpiOrdersNote">Processed globally</div>
      </div>
      <div class="kpi-strip-card" id="kpi3">
        <div class="ks-lbl">Profit Margin</div>
        <div class="ks-val" id="kpiMargin">12.0%</div>
        <div class="ks-note" id="kpiMarginNote">↓ Below 15% industry avg</div>
      </div>
      <div class="kpi-strip-card" id="kpi4">
        <div class="ks-lbl">Loss Orders</div>
        <div class="ks-val danger" id="kpiLoss">13.0K</div>
        <div class="ks-note" id="kpiLossNote">↓ 52% lost money</div>
      </div>
    </div>

    <!-- ── ROW 1: Trend + Regions ── -->
    <div class="chart-grid">
      <div class="chart-box" id="trendBox">
        <div class="cb-header">
          <div>
            <div class="cb-title">Sales &amp; Profit Trend</div>
            <div class="cb-sub" id="trendSubtitle">2012–2023 · Click a dot to filter by year</div>
          </div>
          <div style="display:flex;gap:.5rem;align-items:center;">
            <span id="trendSelection" style="display:none;font-family:'DM Mono',monospace;font-size:.48rem;letter-spacing:.1em;text-transform:uppercase;padding:.2rem .5rem;background:rgba(108,63,255,.1);color:var(--primary);border:1px solid rgba(108,63,255,.25);border-radius:2px;"></span>
            <span style="font-family:'DM Mono',monospace;font-size:.5rem;color:var(--terra);">● Sales</span>
            <span style="font-family:'DM Mono',monospace;font-size:.5rem;color:var(--teal);margin-left:.4rem;">● Profit</span>
          </div>
        </div>
        <div class="trend-chart-wrap">
          <svg id="trendSVG" width="100%" height="180" viewBox="0 0 600 180" preserveAspectRatio="none"></svg>
        </div>
      </div>

      <div class="chart-box" id="regionBox">
        <div class="cb-header">
          <div>
            <div class="cb-title">Regional Profit</div>
            <div class="cb-sub">Click a region to cross-filter</div>
          </div>
          <span id="regionSelection" style="display:none;font-family:'DM Mono',monospace;font-size:.48rem;padding:.2rem .5rem;background:rgba(108,63,255,.1);color:var(--primary);border:1px solid rgba(108,63,255,.25);border-radius:2px;"></span>
        </div>
        <div class="reg-bar-list" id="regionBars"></div>
      </div>
    </div>

    <!-- ── ROW 2: Donut + Discount + Sub-cat ── -->
    <div class="chart-grid-2">
      <div class="chart-box" id="donutBox">
        <div class="cb-header">
          <div>
            <div class="cb-title">Sales by Category</div>
            <div class="cb-sub">Click slice or legend to filter</div>
          </div>
          <span id="catSelection" style="display:none;font-family:'DM Mono',monospace;font-size:.48rem;padding:.2rem .5rem;background:rgba(108,63,255,.1);color:var(--primary);border:1px solid rgba(108,63,255,.25);border-radius:2px;"></span>
        </div>
        <div class="donut-container">
          <svg id="donutSVG" viewBox="0 0 180 180" width="130" height="130" style="flex-shrink:0;"></svg>
          <div class="donut-legend" id="donutLegend"></div>
        </div>
      </div>

      <div class="chart-box" id="discountBox">
        <div class="cb-header">
          <div><div class="cb-title">Discount Impact</div><div class="cb-sub">Click a panel to highlight</div></div>
          <span class="cb-badge badge-dn">⚠ Critical</span>
        </div>
        <div class="discount-compare">
          <div class="dc-half" id="discFull" onclick="clickDiscount('full')" style="border-top:2px solid var(--teal);cursor:pointer;transition:all .2s;">
            <div class="dc-num" id="discFullVal" style="color:var(--teal);">$1.7M</div>
            <div class="dc-label">Full-Price Profit</div>
            <div class="dc-note">Every dollar of margin comes from zero-discount orders</div>
          </div>
          <div class="dc-half" id="discounted" onclick="clickDiscount('disc')" style="border-top:2px solid var(--terra);cursor:pointer;transition:all .2s;">
            <div class="dc-num" id="discDiscVal" style="color:var(--terra);">≈ $0</div>
            <div class="dc-label">Discounted Profit</div>
            <div class="dc-note">Discounts drove volume but contributed nothing to profit</div>
          </div>
        </div>
      </div>

      <div class="chart-box" id="subcatBox">
        <div class="cb-header">
          <div><div class="cb-title">Sub-Category Profit</div><div class="cb-sub">Click a bar to highlight</div></div>
          <span id="subcatSelection" style="display:none;font-family:'DM Mono',monospace;font-size:.48rem;padding:.2rem .5rem;background:rgba(108,63,255,.1);color:var(--primary);border:1px solid rgba(108,63,255,.25);border-radius:2px;"></span>
        </div>
        <div class="subcat-list" id="subcatBars"></div>
      </div>
    </div>

  </div>
</div>
<!-- ═══════════════════════════════
     PAGE 3 — INSIGHTS
═══════════════════════════════ -->
<div class="page" id="page-insights">
  <div class="insights-inner">
    <div class="insights-hero">
      <div class="sec-label">Deep Analysis · Six Critical Findings</div>
      <h2 class="insights-hero-title">What the data <em>really</em> reveals</h2>
      <p class="insights-hero-sub">Beyond the headline numbers, six critical insights emerge — each pointing to a specific lever the business can pull to improve profitability and build sustainable growth.</p>
    </div>

    <div class="insights-grid">
      <div class="insight-card">
        <div class="ic-num">Insight 01</div>
        <div class="ic-title">The Margin Gap Widens Every Year</div>
        <div class="ic-body">Sales grew 4× from 2012–2023 but profit grew at less than half that rate. The company acquires revenue without retaining it — a compounding inefficiency.</div>
        <div class="ic-stat terra">4×</div>
        <span class="ic-tag dn">↓ Margin Erosion</span>
      </div>
      <div class="insight-card">
        <div class="ic-num">Insight 02</div>
        <div class="ic-title">Central Region Carries the Business</div>
        <div class="ic-body">Central generates 5× more profit than East. This concentration risk is dangerous — and the Central playbook needs to be urgently replicated elsewhere.</div>
        <div class="ic-stat teal">5×</div>
        <span class="ic-tag up">↑ Profit Champion</span>
      </div>
      <div class="insight-card">
        <div class="ic-num">Insight 03</div>
        <div class="ic-title">Discounting Is Destroying Value</div>
        <div class="ic-body">$1.7M in profit came exclusively from full-price orders. Every discount is a direct transfer of value from company to customer with zero strategic return.</div>
        <div class="ic-stat terra">$1.7M</div>
        <span class="ic-tag dn">↓ Value Destruction</span>
      </div>
      <div class="insight-card">
        <div class="ic-num">Insight 04</div>
        <div class="ic-title">Technology Is the Only Category to Scale</div>
        <div class="ic-body">Copiers and Phones command premium pricing and face less discount pressure. The business should reposition as technology-first — not a general superstore.</div>
        <div class="ic-stat teal">37.5%</div>
        <span class="ic-tag up">↑ High Margin</span>
      </div>
      <div class="insight-card">
        <div class="ic-num">Insight 05</div>
        <div class="ic-title">Furniture Is a Margin Trap</div>
        <div class="ic-body">Furniture is 32.5% of sales but a disproportionately low share of profit. Chairs and storage attract the heaviest discounting and highest return rates.</div>
        <div class="ic-stat gold">32.5%</div>
        <span class="ic-tag dn">↓ Margin Drag</span>
      </div>
      <div class="insight-card">
        <div class="ic-num">Insight 06</div>
        <div class="ic-title">The 12% Margin Is Structurally Fixable</div>
        <div class="ic-body">Discount governance alone could push margin to 18–22%. No new customers needed. No new products. Just stop giving profit away.</div>
        <div class="ic-stat teal">+6%</div>
        <span class="ic-tag nt">→ Fixable Now</span>
      </div>
    </div>

    <div class="insights-wide" style="margin-top:.75rem;">
      <div class="insight-wide-card">
        <div class="iwc-stat">
          <div class="iwc-num">52%</div>
          <div class="iwc-lbl">of orders lost money</div>
        </div>
        <div class="iwc-text">
          <h3>Half the business works <em>against itself</em></h3>
          <p>13,000 loss-making transactions aren't random. They cluster in East &amp; West regions, Furniture, and 20%+ discount bands. Fix those three intersections and losses could drop by 70% without losing a single customer.</p>
        </div>
      </div>
      <div class="insight-wide-card">
        <div class="iwc-stat">
          <div class="iwc-num" style="color:var(--teal);">$800K</div>
          <div class="iwc-lbl">profit left unrealised</div>
        </div>
        <div class="iwc-text">
          <h3>The upside is <em>hiding in plain sight</em></h3>
          <p>$800,000 of additional annual profit sits in the existing order book — in the gap between what customers pay after discounts and what they'd pay at full price. Tighter discount governance is the single highest-ROI action available right now.</p>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════
     PAGE 4 — STRATEGY
═══════════════════════════════ -->
<div class="page" id="page-strategy">
  <div class="strategy-inner">
    <div class="strategy-header">
      <div class="sec-label">Action Plan · Three Strategic Moves</div>
      <h2 class="strategy-title">Three moves to <em>transform</em> the business</h2>
      <p class="strategy-sub">Each recommendation is grounded in the data — not assumptions. Projected impact and implementation roadmap included for each action.</p>
    </div>

    <div class="rec-list">
      <!-- REC 01 -->
      <div class="rec-card">
        <div class="rec-num">01</div>
        <div class="rec-body">
          <div class="rec-tag" style="color:var(--terra);"><span class="rec-tag-dot" style="background:var(--terra);"></span>Pricing Strategy · Immediate Priority</div>
          <div class="rec-title"><em>Abolish</em> the discount-first culture</div>
          <div class="rec-text">Implement a discount governance framework — max 15% on Technology, max 20% on Furniture, manager approval above 10%, automatic flagging of negative-margin orders. Discounts should be deliberate, not reflexive. The data is clear: every percentage point given away is profit transferred directly to the customer with no strategic return.</div>
        </div>
        <div class="rec-meta">
          <div class="rm-item"><div class="rm-lbl">Profit Impact</div><div class="rm-val good">+$800K / yr</div></div>
          <div class="rm-item"><div class="rm-lbl">Effort</div><div class="rm-val med">Medium</div></div>
          <div class="rm-item"><div class="rm-lbl">Timeline</div><div class="rm-val med">0–3 Months</div></div>
          <div class="rm-item"><div class="rm-lbl">Priority</div><div class="rm-val good">Critical</div></div>
        </div>
      </div>

      <!-- REC 02 -->
      <div class="rec-card">
        <div class="rec-num">02</div>
        <div class="rec-body">
          <div class="rec-tag" style="color:var(--teal);"><span class="rec-tag-dot" style="background:var(--teal);"></span>Regional Strategy · High Impact</div>
          <div class="rec-title">Invest <em>deeper</em> in Central. Diagnose the East.</div>
          <div class="rec-text">Central generates 5× the profit of East. Before attempting to fix underperforming regions, double down on what's working — increase Tech SKU depth in Central, expand the regional sales team, replicate the playbook in North and North Asia. In parallel, commission a root-cause audit of East to understand whether losses are driven by discount abuse, poor product mix, or logistics inefficiency.</div>
        </div>
        <div class="rec-meta">
          <div class="rm-item"><div class="rm-lbl">Profit Impact</div><div class="rm-val med">+$200–350K</div></div>
          <div class="rm-item"><div class="rm-lbl">Effort</div><div class="rm-val med">Medium–High</div></div>
          <div class="rm-item"><div class="rm-lbl">Timeline</div><div class="rm-val med">3–9 Months</div></div>
          <div class="rm-item"><div class="rm-lbl">Priority</div><div class="rm-val med">High</div></div>
        </div>
      </div>

      <!-- REC 03 -->
      <div class="rec-card">
        <div class="rec-num">03</div>
        <div class="rec-body">
          <div class="rec-tag" style="color:var(--gold);"><span class="rec-tag-dot" style="background:var(--gold);"></span>Portfolio Strategy · Long-Term Growth</div>
          <div class="rec-title">Go <em>all-in</em> on Technology. Prune Furniture.</div>
          <div class="rec-text">Expand the Technology assortment aggressively — new Copier and Phone SKUs, better supplier terms, dedicated Tech sales specialists. Simultaneously run a Furniture SKU rationalisation: discontinue the bottom 20% of lines by margin, reduce range complexity, and redirect capital toward Technology. Establish quarterly profit-per-order reviews to track progress.</div>
        </div>
        <div class="rec-meta">
          <div class="rm-item"><div class="rm-lbl">Profit Impact</div><div class="rm-val med">+$150–250K</div></div>
          <div class="rm-item"><div class="rm-lbl">Effort</div><div class="rm-val hi">High</div></div>
          <div class="rm-item"><div class="rm-lbl">Timeline</div><div class="rm-val hi">6–18 Months</div></div>
          <div class="rm-item"><div class="rm-lbl">Priority</div><div class="rm-val med">Medium–High</div></div>
        </div>
      </div>
    </div>

    <!-- Timeline -->
    <div class="timeline-wrap">
      <div class="tl-header">
        <div class="tl-title">18-Month Implementation Roadmap</div>
        <div class="tl-sub">Sequential phases · ordered by impact and effort</div>
      </div>
      <div class="timeline">
        <div class="tl-phase">
          <div class="tl-phase-label"><span class="tl-phase-dot" style="background:var(--terra);"></span><span style="font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.18em;text-transform:uppercase;color:var(--terra);">Phase 1 · Month 0–3</span></div>
          <div class="tl-phase-title">Stop the bleeding immediately</div>
          <div class="tl-phase-text">Deploy discount caps and automated margin alerts. Require VP sign-off for discounts above 20%. Set hard limits: Technology ≤15%, Furniture ≤20%. These controls alone recover $500–800K annually with zero capital expenditure.</div>
          <span class="tl-tag">Discount Caps</span><span class="tl-tag">Margin Alerts</span><span class="tl-tag">Approval Flow</span>
        </div>
        <div class="tl-phase">
          <div class="tl-phase-label"><span class="tl-phase-dot" style="background:var(--teal);"></span><span style="font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.18em;text-transform:uppercase;color:var(--teal);">Phase 2 · Month 3–9</span></div>
          <div class="tl-phase-title">Amplify what works</div>
          <div class="tl-phase-text">Commission a Central region success audit. Identify the product mix, customer profile, and sales behaviours driving outperformance. Apply learnings to North and North Asia. Launch the East diagnostic: quantify losses by SKU, salesperson, and discount band.</div>
          <span class="tl-tag">Central Audit</span><span class="tl-tag">Regional Playbook</span><span class="tl-tag">East Diagnosis</span>
        </div>
        <div class="tl-phase">
          <div class="tl-phase-label"><span class="tl-phase-dot" style="background:var(--gold);"></span><span style="font-family:'DM Mono',monospace;font-size:.5rem;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);">Phase 3 · Month 9–18</span></div>
          <div class="tl-phase-title">Reshape the portfolio</div>
          <div class="tl-phase-text">Execute Technology expansion — new SKUs, better supplier terms, Tech-dedicated sales specialists. Begin Furniture rationalisation: discontinue bottom 20% of lines by margin, redirect capital. Establish quarterly profit-per-order tracking.</div>
          <span class="tl-tag">Tech Expansion</span><span class="tl-tag">SKU Rationalisation</span><span class="tl-tag">Quarterly Reviews</span>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
/* ═══════════════════════════════════════
   NAV + PAGE SWITCHING
═══════════════════════════════════════ */
document.getElementById('navDate').textContent=new Date().toLocaleDateString('en-GB',{day:'numeric',month:'short',year:'numeric'});

function showPage(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(t=>t.classList.remove('active'));
  const page=document.getElementById('page-'+id);
  if(page){page.classList.add('active');page.scrollTop=0;}
  document.querySelectorAll(`[data-page="${id}"]`).forEach(el=>el.classList.add('active'));
  if(id==='dashboard') initDashboard();
  if(id==='insights') animateInsightCards();
}
document.querySelectorAll('[data-page]').forEach(el=>el.addEventListener('click',()=>showPage(el.getAttribute('data-page'))));

/* ═══════════════════════════════════════
   DATA MODEL
═══════════════════════════════════════ */
const DB = {
  base: {sales:13.0,profit:1.47,orders:25.0,margin:12.0,loss:13.0},
  year: {
    '2021':{sales:3.8,profit:0.40,orders:7.2,margin:10.5,loss:3.8},
    '2022':{sales:4.5,profit:0.52,orders:8.6,margin:11.6,loss:4.2},
    '2023':{sales:5.2,profit:0.65,orders:9.1,margin:12.5,loss:4.7}
  },
  cat: {
    'tech':  {sales:4.88,profit:0.74,orders:9.4,margin:15.2,loss:3.1,label:'Technology'},
    'furn':  {sales:4.23,profit:0.29,orders:8.1,margin:6.9, loss:5.8,label:'Furniture'},
    'office':{sales:3.89,profit:0.44,orders:7.5,margin:11.3,loss:4.1,label:'Office Supplies'}
  },
  region: {
    'central':{sales:3.20,profit:0.45,orders:6.8,margin:14.1,loss:1.8,label:'Central'},
    'north':  {sales:2.80,profit:0.35,orders:5.9,margin:12.5,loss:2.1,label:'North'},
    'east':   {sales:1.40,profit:0.09,orders:3.2,margin:6.4, loss:2.9,label:'East'},
    'asia':   {sales:2.10,profit:0.30,orders:4.8,margin:14.3,loss:1.6,label:'North Asia'}
  },
  regions:[
    {name:'Central',   val:0.45,pct:100,key:'central',color:'linear-gradient(90deg,#6c3fff,#8b5cf6)'},
    {name:'North',     val:0.35,pct:78, key:'north',  color:'linear-gradient(90deg,#0ea5e9,#38bdf8)'},
    {name:'North Asia',val:0.30,pct:67, key:'asia',   color:'linear-gradient(90deg,#f59e0b,#fbbf24)'},
    {name:'South',     val:0.25,pct:56, key:'south',  color:'linear-gradient(90deg,#f59e0b,#fde68a)'},
    {name:'Oceania',   val:0.18,pct:40, key:'oceania',color:'linear-gradient(90deg,#9b5de5,#bf8fff)'},
    {name:'West',      val:0.12,pct:27, key:'west',   color:'linear-gradient(90deg,#ff4d6d,#ff8096)'},
    {name:'East',      val:0.09,pct:20, key:'east',   color:'linear-gradient(90deg,#ff4d6d,#fca5a5)'}
  ],
  subcats:[
    {name:'Copiers',    val:0.22,pct:100,cat:'tech',  color:'linear-gradient(90deg,#ff4d6d,#ff7657)'},
    {name:'Phones',     val:0.17,pct:77, cat:'tech',  color:'linear-gradient(90deg,#ff4d6d,#f07060)'},
    {name:'Bookcases',  val:0.13,pct:59, cat:'furn',  color:'linear-gradient(90deg,#9b5de5,#bf8fff)'},
    {name:'Appliances', val:0.11,pct:50, cat:'office',color:'linear-gradient(90deg,#9b5de5,#b07ae0)'},
    {name:'Accessories',val:0.09,pct:41, cat:'tech',  color:'linear-gradient(90deg,#0ea5e9,#38bdf8)'},
    {name:'Chairs',     val:0.05,pct:23, cat:'furn',  color:'linear-gradient(90deg,#f59e0b,#fbbf24)'},
    {name:'Storage',    val:0.03,pct:14, cat:'office', color:'linear-gradient(90deg,#f59e0b,#e0a820)'}
  ],
  trend:[
    {y:'2012',s:.15,p:.02},{y:'2013',s:.18,p:.025},{y:'2014',s:.22,p:.03},
    {y:'2015',s:.20,p:.018},{y:'2016',s:.28,p:.04},{y:'2017',s:.32,p:.035},
    {y:'2018',s:.30,p:.028},{y:'2019',s:.38,p:.05},{y:'2020',s:.42,p:.045},
    {y:'2021',s:.48,p:.06},{y:'2022',s:.52,p:.055},{y:'2023',s:.60,p:.07}
  ]
};

/* ═══════════════════════════════════════
   STATE
═══════════════════════════════════════ */
const S = {year:'all',cat:'all',region:'all',selRegion:null,selCat:null,selSubcat:null,selDiscount:null,selYear:null};

/* ═══════════════════════════════════════
   TOOLTIP
═══════════════════════════════════════ */
const TTel = (() => {
  const el = document.createElement('div');
  el.style.cssText='position:fixed;background:rgba(26,16,53,.96);border:1px solid rgba(108,63,255,.4);padding:.45rem .85rem;font-family:"DM Mono",monospace;font-size:.58rem;color:#fff;pointer-events:none;opacity:0;transition:opacity .15s;z-index:9999;white-space:nowrap;border-radius:3px;box-shadow:0 4px 16px rgba(108,63,255,.2);';
  document.body.appendChild(el);
  return el;
})();
const showTT=(html,e)=>{TTel.innerHTML=html;TTel.style.opacity='1';moveTT(e);};
const moveTT=e=>{TTel.style.left=(e.clientX+14)+'px';TTel.style.top=(e.clientY-8)+'px';};
const hideTT=()=>TTel.style.opacity='0';

/* ═══════════════════════════════════════
   GET CURRENT DATA
═══════════════════════════════════════ */
function currentData(){
  // Chart-level selections take priority over filter buttons
  if(S.selRegion && DB.region[S.selRegion]) return DB.region[S.selRegion];
  if(S.selCat    && DB.cat[S.selCat])       return DB.cat[S.selCat];
  if(S.cat  !== 'all' && DB.cat[S.cat])     return DB.cat[S.cat];
  if(S.year !== 'all' && DB.year[S.year])   return DB.year[S.year];
  if(S.region !== 'all' && DB.region[S.region]) return DB.region[S.region];
  return DB.base;
}

function activeLabel(){
  const parts=[];
  if(S.year !== 'all') parts.push(S.year);
  if(S.cat  !== 'all') parts.push(DB.cat[S.cat]?.label||S.cat);
  if(S.region !== 'all') parts.push(DB.region[S.region]?.label||S.region);
  if(S.selRegion) parts.push(DB.region[S.selRegion]?.label||S.selRegion);
  if(S.selCat)    parts.push(DB.cat[S.selCat]?.label||S.selCat);
  if(S.selSubcat) parts.push(S.selSubcat);
  if(S.selYear)   parts.push(S.selYear);
  if(S.selDiscount) parts.push(S.selDiscount==='full'?'Full-Price':'Discounted');
  return parts.length ? parts.join(' · ') : 'All Data';
}

/* ═══════════════════════════════════════
   FILTER BUTTONS
═══════════════════════════════════════ */
document.querySelectorAll('.filter-btn').forEach(btn=>{
  btn.addEventListener('click',function(){
    const g=this.dataset.g, v=this.dataset.v;
    document.querySelectorAll(`.filter-btn[data-g="${g}"]`).forEach(b=>b.classList.remove('active'));
    this.classList.add('active');
    S[g]=v;
    // Reset chart selections when top filter changes
    S.selRegion=null;S.selCat=null;S.selSubcat=null;S.selDiscount=null;S.selYear=null;
    refreshAll();
  });
});

/* ═══════════════════════════════════════
   CLEAR ALL
═══════════════════════════════════════ */
function clearAll(){
  S.year='all';S.cat='all';S.region='all';
  S.selRegion=null;S.selCat=null;S.selSubcat=null;S.selDiscount=null;S.selYear=null;
  document.querySelectorAll('.filter-btn').forEach(b=>b.classList.toggle('active',b.dataset.v==='all'));
  hideAllSelectionBadges();
  refreshAll();
}

function hideAllSelectionBadges(){
  ['trendSelection','regionSelection','catSelection','subcatSelection'].forEach(id=>{
    const el=document.getElementById(id);
    if(el) el.style.display='none';
  });
}

function showClearBtn(){
  const hasAny=S.year!=='all'||S.cat!=='all'||S.region!=='all'||S.selRegion||S.selCat||S.selSubcat||S.selDiscount||S.selYear;
  const btn=document.getElementById('clearFiltersBtn');
  if(btn) btn.style.display=hasAny?'inline-block':'none';
}

/* ═══════════════════════════════════════
   KPI UPDATE (animated)
═══════════════════════════════════════ */
function animNum(id,target,pre,dec,suf){
  const el=document.getElementById(id);
  if(!el)return;
  const start=parseFloat(el.textContent.replace(/[^0-9.]/g,''))||0;
  const steps=50,stepVal=(target-start)/steps;
  let i=0;
  clearInterval(el._timer);
  el._timer=setInterval(()=>{
    i++;
    const cur=i>=steps?target:start+stepVal*i;
    el.textContent=(pre||'')+cur.toFixed(dec)+(suf||'');
    if(i>=steps)clearInterval(el._timer);
  },14);
}

function updateKPIs(){
  const d=currentData();
  animNum('kpiSales',   d.sales,   '$',1,'M');
  animNum('kpiProfit',  d.profit,  '$',2,'M');
  animNum('kpiOrders',  d.orders,  '',1, 'K');
  animNum('kpiMargin',  d.margin,  '',1, '%');
  animNum('kpiLoss',    d.loss,    '',1, 'K');
  // Update notes based on filtered values
  document.getElementById('kpiSalesNote').textContent  = d.sales>=10 ? '↑ 4× growth since 2012' : `↑ ${((d.sales/13)*100).toFixed(0)}% of total`;
  document.getElementById('kpiMarginNote').textContent  = d.margin>=15 ? '↑ Above industry avg'  : '↓ Below 15% industry avg';
  document.getElementById('kpiMarginNote').style.color  = d.margin>=15 ? 'var(--emerald)' : 'var(--coral)';
  document.getElementById('kpiLoss').className = 'ks-val danger';
}

/* ═══════════════════════════════════════
   TREND CHART
═══════════════════════════════════════ */
let trendBuilt=false;
function buildTrendChart(){
  const svg=document.getElementById('trendSVG');
  if(!svg)return;
  svg.innerHTML='';
  const W=600,H=180,pl=40,pr=15,pt=15,pb=30;
  const iW=W-pl-pr,iH=H-pt-pb;
  const td=DB.trend;
  const maxS=Math.max(...td.map(d=>d.s));
  const sx=i=>pl+(i/(td.length-1))*iW;
  const sy=v=>pt+iH-(v/maxS)*iH;

  // defs + gradients
  const defs=document.createElementNS('http://www.w3.org/2000/svg','defs');
  defs.innerHTML=`
    <linearGradient id="tg1" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#ff4d6d" stop-opacity=".35"/>
      <stop offset="100%" stop-color="#ff4d6d" stop-opacity="0"/>
    </linearGradient>
    <linearGradient id="tg2" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#00b894" stop-opacity=".28"/>
      <stop offset="100%" stop-color="#00b894" stop-opacity="0"/>
    </linearGradient>
    <style>
      @keyframes drawLine{from{stroke-dashoffset:800}to{stroke-dashoffset:0}}
      @keyframes dotIn{to{opacity:1}}
      .ydot{cursor:pointer;transition:r .15s;}
    </style>`;
  svg.appendChild(defs);

  // grid
  for(let i=0;i<=4;i++){
    const y=pt+(i/4)*iH;
    const l=document.createElementNS('http://www.w3.org/2000/svg','line');
    l.setAttribute('x1',pl);l.setAttribute('x2',W-pr);l.setAttribute('y1',y);l.setAttribute('y2',y);
    l.setAttribute('stroke','rgba(108,63,255,.06)');l.setAttribute('stroke-width','1');
    svg.appendChild(l);
  }

  // selected year highlight band
  if(S.selYear||S.year!=='all'){
    const selY=S.selYear||S.year;
    const idx=td.findIndex(d=>d.y===selY);
    if(idx>=0){
      const band=document.createElementNS('http://www.w3.org/2000/svg','rect');
      band.setAttribute('x',sx(idx)-16);band.setAttribute('y',pt);
      band.setAttribute('width',32);band.setAttribute('height',iH);
      band.setAttribute('fill','rgba(108,63,255,.07)');band.setAttribute('rx','4');
      svg.appendChild(band);
    }
  }

  // areas
  const sPts=td.map((d,i)=>`${sx(i)},${sy(d.s)}`).join(' ');
  const pPts=td.map((d,i)=>`${sx(i)},${sy(d.p)}`).join(' ');
  const sArea=document.createElementNS('http://www.w3.org/2000/svg','polygon');
  sArea.setAttribute('points',`${sx(0)},${sy(0)} ${sPts} ${sx(11)},${sy(0)}`);
  sArea.setAttribute('fill','url(#tg1)');svg.appendChild(sArea);
  const pArea=document.createElementNS('http://www.w3.org/2000/svg','polygon');
  pArea.setAttribute('points',`${sx(0)},${sy(0)} ${pPts} ${sx(11)},${sy(0)}`);
  pArea.setAttribute('fill','url(#tg2)');svg.appendChild(pArea);

  // lines
  const sLine=document.createElementNS('http://www.w3.org/2000/svg','polyline');
  sLine.setAttribute('points',sPts);sLine.setAttribute('fill','none');
  sLine.setAttribute('stroke','#ff4d6d');sLine.setAttribute('stroke-width','2');
  sLine.setAttribute('stroke-dasharray','800');sLine.setAttribute('stroke-dashoffset','800');
  sLine.style.animation='drawLine 1.6s ease forwards .1s';svg.appendChild(sLine);
  const pLine=document.createElementNS('http://www.w3.org/2000/svg','polyline');
  pLine.setAttribute('points',pPts);pLine.setAttribute('fill','none');
  pLine.setAttribute('stroke','#00b894');pLine.setAttribute('stroke-width','1.5');
  pLine.setAttribute('stroke-dasharray','800');pLine.setAttribute('stroke-dashoffset','800');
  pLine.style.animation='drawLine 1.6s ease forwards .5s';svg.appendChild(pLine);

  // interactive year dots
  td.forEach((d,i)=>{
    const isSelected=(S.selYear===d.y)||(S.year===d.y);
    const isDimmed=(S.selYear&&S.selYear!==d.y)||(S.year!=='all'&&S.year!==d.y);
    const r=isSelected?6.5:4;
    const fill=isSelected?'#6c3fff':'#ff4d6d';
    const c=document.createElementNS('http://www.w3.org/2000/svg','circle');
    c.setAttribute('class','ydot');
    c.setAttribute('cx',sx(i));c.setAttribute('cy',sy(d.s));c.setAttribute('r',r);
    c.setAttribute('fill',fill);c.setAttribute('stroke','#fff');c.setAttribute('stroke-width','1.5');
    c.setAttribute('opacity',isDimmed?'0.2':'0');
    c.style.animation=`dotIn .3s ease forwards ${1.3+i*.05}s`;
    // click to select year
    c.addEventListener('click',e=>{
      e.stopPropagation();
      if(S.selYear===d.y){S.selYear=null;}else{S.selYear=d.y;}
      const badge=document.getElementById('trendSelection');
      if(S.selYear){badge.textContent=S.selYear+' selected';badge.style.display='inline-block';}
      else{badge.style.display='none';}
      showClearBtn();
      buildTrendChart();updateKPIs();updateActiveLabel();
    });
    c.addEventListener('mouseenter',e=>{
      c.setAttribute('r',isSelected?8:6);
      showTT(`<span style="color:#ff4d6d">● Sales</span> ${d.y}: $${(d.s*1000).toFixed(0)}K &nbsp;<span style="color:#00b894">● Profit</span>: $${(d.p*1000).toFixed(0)}K`,e);
    });
    c.addEventListener('mousemove',moveTT);
    c.addEventListener('mouseleave',()=>{c.setAttribute('r',r);hideTT();});
    svg.appendChild(c);
  });

  // x labels
  [0,3,6,9,11].forEach(i=>{
    const t=document.createElementNS('http://www.w3.org/2000/svg','text');
    t.setAttribute('x',sx(i));t.setAttribute('y',H-6);t.setAttribute('text-anchor','middle');
    t.setAttribute('fill','rgba(26,16,53,.35)');t.setAttribute('font-family','DM Mono');t.setAttribute('font-size','9');
    t.textContent="'"+td[i].y.slice(2);svg.appendChild(t);
  });

  // click background to deselect year
  svg.addEventListener('click',e=>{
    if(e.target.classList.contains('ydot'))return;
    S.selYear=null;
    document.getElementById('trendSelection').style.display='none';
    showClearBtn();buildTrendChart();updateKPIs();updateActiveLabel();
  });
}

/* ═══════════════════════════════════════
   REGIONAL BARS
═══════════════════════════════════════ */
function buildRegionBars(){
  const container=document.getElementById('regionBars');
  if(!container)return;
  container.innerHTML='';
  DB.regions.forEach(r=>{
    const isSelected=S.selRegion===r.key;
    const isDimmed=S.selRegion&&!isSelected;
    const div=document.createElement('div');
    div.className='reg-bar-item';
    div.style.cssText=`cursor:pointer;padding:.28rem .3rem;border-radius:3px;border:1px solid transparent;margin-bottom:.55rem;transition:all .2s;opacity:${isDimmed?'0.28':'1'};background:${isSelected?'rgba(108,63,255,.07)':'transparent'};border-color:${isSelected?'rgba(108,63,255,.25)':'transparent'};`;
    div.innerHTML=`<div class="reg-bar-meta"><span class="reg-bar-name">${r.name}</span><span class="reg-bar-val" style="color:${isSelected?'var(--primary)':'var(--sky)'};">$${r.val}M</span></div><div class="reg-bar-track"><div class="reg-bar-fill" style="background:${r.color};width:0;" data-w="${r.pct}"></div></div>`;
    div.addEventListener('click',()=>{
      S.selRegion=S.selRegion===r.key?null:r.key;
      const badge=document.getElementById('regionSelection');
      if(S.selRegion){badge.textContent=r.name+' selected';badge.style.display='inline-block';}
      else{badge.style.display='none';}
      showClearBtn();refreshAll();
    });
    div.addEventListener('mouseenter',e=>showTT(`<b>${r.name}</b>: $${r.val}M profit &nbsp;·&nbsp; ${r.pct}% of leader`,e));
    div.addEventListener('mousemove',moveTT);
    div.addEventListener('mouseleave',hideTT);
    container.appendChild(div);
  });
  // animate bars
  setTimeout(()=>container.querySelectorAll('.reg-bar-fill[data-w]').forEach((el,i)=>setTimeout(()=>el.style.width=el.dataset.w+'%',i*60)),80);
}

/* ═══════════════════════════════════════
   DONUT CHART
═══════════════════════════════════════ */
const CAT_COLORS={tech:'#ff4d6d',furn:'#9b5de5',office:'#00c9b1'};
const CAT_LABELS={tech:'Technology',furn:'Furniture',office:'Office Supplies'};
const CAT_PCTS={tech:37.53,furn:32.52,office:29.96};

function buildDonut(){
  const svg=document.getElementById('donutSVG');
  if(!svg)return;
  svg.innerHTML='';
  const cx=90,cy=90,r=75,ir=52;
  let ang=-90;
  Object.keys(CAT_COLORS).forEach(k=>{
    const v=CAT_PCTS[k],c=CAT_COLORS[k];
    const ea=ang+v/100*360;
    const x1=cx+r*Math.cos(ang*Math.PI/180),y1=cy+r*Math.sin(ang*Math.PI/180);
    const x2=cx+r*Math.cos(ea*Math.PI/180), y2=cy+r*Math.sin(ea*Math.PI/180);
    const xi1=cx+ir*Math.cos(ang*Math.PI/180),yi1=cy+ir*Math.sin(ang*Math.PI/180);
    const xi2=cx+ir*Math.cos(ea*Math.PI/180), yi2=cy+ir*Math.sin(ea*Math.PI/180);
    const lg=v>180?1:0;
    const isSelected=S.selCat===k;
    const isDimmed=S.selCat&&!isSelected;
    const p=document.createElementNS('http://www.w3.org/2000/svg','path');
    p.setAttribute('d',`M${x1} ${y1} A${r} ${r} 0 ${lg} 1 ${x2} ${y2} L${xi2} ${yi2} A${ir} ${ir} 0 ${lg} 0 ${xi1} ${yi1}Z`);
    p.setAttribute('fill',c);
    p.setAttribute('opacity',isDimmed?'.2':isSelected?'1':'.85');
    p.style.cursor='pointer';p.style.transition='opacity .2s,transform .2s';p.style.transformOrigin='90px 90px';
    if(isSelected)p.style.transform='scale(1.06)';
    p.addEventListener('mouseenter',()=>{if(!isSelected)p.style.transform='scale(1.04)';p.setAttribute('opacity','1');showTT(`${CAT_LABELS[k]}: ${v}%`,{clientX:0,clientY:0});});
    p.addEventListener('mousemove',e=>{showTT(`${CAT_LABELS[k]}: ${v}% of sales`,e);});
    p.addEventListener('mouseleave',()=>{if(!isSelected){p.style.transform='scale(1)';p.setAttribute('opacity',isDimmed?'.2':'.85');}hideTT();});
    p.addEventListener('click',e=>{
      e.stopPropagation();
      S.selCat=S.selCat===k?null:k;
      const badge=document.getElementById('catSelection');
      if(S.selCat){badge.textContent=CAT_LABELS[S.selCat]+' selected';badge.style.display='inline-block';}
      else{badge.style.display='none';}
      showClearBtn();buildDonut();buildLegend();buildSubcatBars();updateKPIs();updateActiveLabel();
    });
    svg.appendChild(p);ang=ea;
  });
  // hole
  const hole=document.createElementNS('http://www.w3.org/2000/svg','circle');
  hole.setAttribute('cx',cx);hole.setAttribute('cy',cy);hole.setAttribute('r',ir);hole.setAttribute('fill','#ffffff');
  svg.appendChild(hole);
  // center label
  const selCatData=S.selCat?DB.cat[S.selCat]:null;
  const ct=document.createElementNS('http://www.w3.org/2000/svg','text');
  ct.setAttribute('x',cx);ct.setAttribute('y',cy-4);ct.setAttribute('text-anchor','middle');
  ct.setAttribute('fill','#1a1035');ct.setAttribute('font-family','Playfair Display');
  ct.setAttribute('font-size','15');ct.setAttribute('font-weight','700');
  ct.textContent=selCatData?`$${selCatData.sales.toFixed(1)}M`:'$13M';
  svg.appendChild(ct);
  const cs=document.createElementNS('http://www.w3.org/2000/svg','text');
  cs.setAttribute('x',cx);cs.setAttribute('y',cy+12);cs.setAttribute('text-anchor','middle');
  cs.setAttribute('fill','rgba(26,16,53,.4)');cs.setAttribute('font-family','DM Mono');cs.setAttribute('font-size','6.5');
  cs.textContent=(S.selCat?CAT_LABELS[S.selCat]:'TOTAL').toUpperCase();
  svg.appendChild(cs);
}

function buildLegend(){
  const container=document.getElementById('donutLegend');
  if(!container)return;
  container.innerHTML='';
  Object.keys(CAT_COLORS).forEach(k=>{
    const isSelected=S.selCat===k;
    const isDimmed=S.selCat&&!isSelected;
    const div=document.createElement('div');
    div.className='dl-item';
    div.style.cssText=`cursor:pointer;transition:all .2s;opacity:${isDimmed?'0.3':'1'};background:${isSelected?'rgba(108,63,255,.06)':'transparent'};border-radius:3px;padding:.25rem .3rem;margin-bottom:.1rem;`;
    div.innerHTML=`<div class="dl-dot" style="background:${CAT_COLORS[k]};width:8px;height:8px;border-radius:50%;flex-shrink:0;"></div><div class="dl-name">${CAT_LABELS[k]}</div><div class="dl-val" style="font-weight:${isSelected?'700':'400'};color:${isSelected?'var(--primary)':'var(--ink)'};">${CAT_PCTS[k]}%</div>`;
    div.addEventListener('click',()=>{
      S.selCat=S.selCat===k?null:k;
      const badge=document.getElementById('catSelection');
      if(S.selCat){badge.textContent=CAT_LABELS[S.selCat]+' selected';badge.style.display='inline-block';}
      else{badge.style.display='none';}
      showClearBtn();buildDonut();buildLegend();buildSubcatBars();updateKPIs();updateActiveLabel();
    });
    div.addEventListener('mouseenter',e=>showTT(`${CAT_LABELS[k]}: ${CAT_PCTS[k]}% of sales`,e));
    div.addEventListener('mousemove',moveTT);
    div.addEventListener('mouseleave',hideTT);
    container.appendChild(div);
  });
}

/* ═══════════════════════════════════════
   SUBCAT BARS
═══════════════════════════════════════ */
function buildSubcatBars(){
  const container=document.getElementById('subcatBars');
  if(!container)return;
  container.innerHTML='';
  DB.subcats.forEach(sc=>{
    const catMatch=!S.selCat||sc.cat===S.selCat;
    const isSelected=S.selSubcat===sc.name;
    const isDimmed=(S.selSubcat&&!isSelected)||!catMatch;
    const div=document.createElement('div');
    div.className='sc-item';
    div.style.cssText=`cursor:pointer;transition:all .18s;opacity:${isDimmed?'0.25':'1'};background:${isSelected?'rgba(108,63,255,.05)':'transparent'};border-radius:3px;padding:.1rem .2rem;border:1px solid ${isSelected?'rgba(108,63,255,.2)':'transparent'};`;
    div.innerHTML=`<span class="sc-name">${sc.name}</span><div class="sc-track"><div class="sc-fill" style="background:${sc.color};width:0;" data-w="${sc.pct}"><span class="sc-fill-val">$${sc.val}M</span></div></div>`;
    div.addEventListener('click',()=>{
      S.selSubcat=S.selSubcat===sc.name?null:sc.name;
      const badge=document.getElementById('subcatSelection');
      if(S.selSubcat){badge.textContent=sc.name+' selected';badge.style.display='inline-block';}
      else{badge.style.display='none';}
      showClearBtn();buildSubcatBars();updateKPIs();updateActiveLabel();
    });
    div.addEventListener('mouseenter',e=>showTT(`<b>${sc.name}</b>: $${sc.val}M profit`,e));
    div.addEventListener('mousemove',moveTT);
    div.addEventListener('mouseleave',hideTT);
    container.appendChild(div);
  });
  setTimeout(()=>container.querySelectorAll('.sc-fill[data-w]').forEach((el,i)=>setTimeout(()=>el.style.width=el.dataset.w+'%',i*55)),80);
}

/* ═══════════════════════════════════════
   DISCOUNT PANELS
═══════════════════════════════════════ */
function clickDiscount(type){
  S.selDiscount=S.selDiscount===type?null:type;
  const full=document.getElementById('discFull');
  const disc=document.getElementById('discounted');
  const fullSel=S.selDiscount==='full';
  const discSel=S.selDiscount==='disc';
  full.style.background=fullSel?'rgba(0,184,148,.08)':'';
  full.style.boxShadow=fullSel?'0 0 0 2px rgba(0,184,148,.3)':'';
  full.style.transform=fullSel?'translateY(-2px)':'';
  disc.style.background=discSel?'rgba(255,77,109,.08)':'';
  disc.style.boxShadow=discSel?'0 0 0 2px rgba(255,77,109,.3)':'';
  disc.style.transform=discSel?'translateY(-2px)':'';
  // KPI update for discount filter
  if(fullSel){document.getElementById('kpiProfit').textContent='$1.70M';document.getElementById('kpiProfitNote').textContent='↑ From full-price orders only';}
  else if(discSel){document.getElementById('kpiProfit').textContent='≈ $0.00M';document.getElementById('kpiProfitNote').textContent='↓ Discounted orders earn nothing';}
  else updateKPIs();
  showClearBtn();updateActiveLabel();
}

/* ═══════════════════════════════════════
   ACTIVE LABEL
═══════════════════════════════════════ */
function updateActiveLabel(){
  const label=activeLabel();
  const el=document.getElementById('activeFilterVal');
  if(el)el.textContent=label;
}

/* ═══════════════════════════════════════
   REFRESH ALL
═══════════════════════════════════════ */
function refreshAll(){
  updateKPIs();
  buildTrendChart();
  buildRegionBars();
  buildDonut();
  buildLegend();
  buildSubcatBars();
  updateActiveLabel();
  showClearBtn();
}

/* ═══════════════════════════════════════
   INIT DASHBOARD (called on page switch)
═══════════════════════════════════════ */
let dashInit=false;
function initDashboard(){
  if(dashInit)return;dashInit=true;
  refreshAll();
}

/* ═══════════════════════════════════════
   KPI COUNTERS (home page)
═══════════════════════════════════════ */
function animateCounters(container){
  (container||document).querySelectorAll('[data-count]').forEach(el=>{
    const target=parseFloat(el.dataset.count),suffix=el.dataset.suffix||'';
    let cur=0;const step=target/80;
    const t=setInterval(()=>{cur=Math.min(cur+step,target);el.textContent=(target%1===0?Math.round(cur):cur.toFixed(2))+suffix;if(cur>=target)clearInterval(t);},18);
  });
}
setTimeout(()=>animateCounters(),500);

/* ═══════════════════════════════════════
   INSIGHT CARDS
═══════════════════════════════════════ */
let insightsInit=false;
function animateInsightCards(){
  if(insightsInit)return;insightsInit=true;
  document.querySelectorAll('#page-insights .insight-card,#page-insights .insight-wide-card').forEach((card,i)=>{
    card.style.opacity='0';card.style.transform='translateY(20px)';
    setTimeout(()=>{card.style.transition='opacity .6s ease,transform .6s ease';card.style.opacity='1';card.style.transform='none';},i*80);
  });
}

/* ═══════════════════════════════════════
   CANVAS BACKGROUND (home page)
═══════════════════════════════════════ */
(function(){
  const canvas=document.getElementById('bgCanvas');
  if(!canvas)return;
  const ctx=canvas.getContext('2d');
  let W,H,blobs=[],lines=[];
  function resize(){W=canvas.width=canvas.offsetWidth;H=canvas.height=canvas.offsetHeight;}
  class Blob{
    constructor(){this.reset();}
    reset(){
      this.x=Math.random()*W;this.y=Math.random()*H;
      this.r=100+Math.random()*180;this.vx=(Math.random()-.5)*.25;this.vy=(Math.random()-.5)*.2;
      this.phase=Math.random()*Math.PI*2;this.speed=.003+Math.random()*.004;
      const p=[[244,63,94],[14,165,150],[217,119,6],[124,58,237],[2,132,199],[59,130,246]];
      const c=p[Math.floor(Math.random()*p.length)];
      this.color=`rgba(${c[0]},${c[1]},${c[2]},`;this.alpha=.06+Math.random()*.1;
    }
    update(){
      this.phase+=this.speed;this.x+=this.vx+Math.sin(this.phase*.6)*.3;this.y+=this.vy+Math.cos(this.phase*.4)*.3;
      if(this.x<-this.r*2)this.x=W+this.r;if(this.x>W+this.r*2)this.x=-this.r;
      if(this.y<-this.r*2)this.y=H+this.r;if(this.y>H+this.r*2)this.y=-this.r;
    }
    draw(){
      const pulse=1+.1*Math.sin(this.phase*2),r=this.r*pulse;
      const g=ctx.createRadialGradient(this.x,this.y,0,this.x,this.y,r);
      g.addColorStop(0,this.color+this.alpha+')');g.addColorStop(.6,this.color+(this.alpha*.4)+')');g.addColorStop(1,this.color+'0)');
      ctx.beginPath();ctx.ellipse(this.x,this.y,r*(.8+.2*Math.sin(this.phase)),r*(.8+.2*Math.cos(this.phase*.8)),this.phase*.25,0,Math.PI*2);
      ctx.fillStyle=g;ctx.fill();
    }
  }
  class FloatLine{
    constructor(){this.reset();}
    reset(){
      this.x=Math.random()*W;this.y=Math.random()*H;this.len=40+Math.random()*100;
      this.angle=Math.random()*Math.PI*2;this.speed=.003+Math.random()*.005;
      this.phase=Math.random()*Math.PI*2;this.alpha=.03+Math.random()*.07;
      this.vx=(Math.random()-.5)*.15;this.vy=(Math.random()-.5)*.12;
    }
    update(){
      this.phase+=this.speed;this.angle+=Math.sin(this.phase)*.012;
      this.x+=this.vx+Math.cos(this.angle)*.2;this.y+=this.vy+Math.sin(this.angle)*.2;
      if(this.x<-200||this.x>W+200||this.y<-200||this.y>H+200)this.reset();
    }
    draw(){
      const a=this.alpha*(.4+.6*Math.sin(this.phase));
      ctx.beginPath();ctx.moveTo(this.x,this.y);ctx.lineTo(this.x+Math.cos(this.angle)*this.len,this.y+Math.sin(this.angle)*this.len);
      ctx.strokeStyle=`rgba(124,58,237,${a*0.5})`;ctx.lineWidth=.6;ctx.stroke();
    }
  }
  function init(){resize();blobs=Array.from({length:8},()=>new Blob());lines=Array.from({length:35},()=>new FloatLine());}
  function animate(){
    requestAnimationFrame(animate);ctx.fillStyle='#f0edff';ctx.fillRect(0,0,W,H);
    ctx.globalCompositeOperation='multiply';blobs.forEach(b=>{b.update();b.draw();});
    ctx.globalCompositeOperation='source-over';lines.forEach(l=>{l.update();l.draw();});
  }
  window.addEventListener('resize',()=>resize());
  init();animate();
})();
</script>
</body>
</html>
