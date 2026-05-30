<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LYL-FX | Formation SMC — Smart Money Concepts</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700;900&family=Crimson+Pro:ital,wght@0,300;0,400;0,600;1,300;1,400&family=JetBrains+Mono:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root{
  --gold:#C9A84C;--gold-light:#E8C96A;--gold-pale:#F5E6B8;--gold-dark:#8B6914;
  --black:#000000;--black-rich:#0A0A0A;--black-card:#111111;--black-mid:#1A1A1A;
  --black-soft:#222222;--black-border:#2A2A2A;--white:#FFFFFF;--white-off:#F0EDE8;
  --muted:#888880;--danger:#C0392B;--success:#27AE60;--info:#2980B9;
  --font-display:'Cinzel',serif;--font-body:'Crimson Pro',serif;--font-mono:'JetBrains Mono',monospace;
}
*{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;}
body{font-family:var(--font-body);background:var(--black-rich);color:var(--white-off);min-height:100vh;overflow-x:hidden;}
::-webkit-scrollbar{width:6px;}
::-webkit-scrollbar-track{background:var(--black);}
::-webkit-scrollbar-thumb{background:var(--gold-dark);border-radius:3px;}
body::before{content:'';position:fixed;top:0;left:0;right:0;height:3px;
  background:linear-gradient(90deg,transparent,var(--gold),var(--gold-light),var(--gold),transparent);z-index:1000;}

/* NAV */
nav{position:fixed;top:3px;left:0;right:0;background:rgba(0,0,0,0.96);backdrop-filter:blur(20px);
  border-bottom:1px solid var(--black-border);z-index:999;padding:0 2rem;height:64px;
  display:flex;align-items:center;justify-content:space-between;}
.nav-logo{display:flex;align-items:center;gap:1rem;text-decoration:none;cursor:pointer;}
.nav-logo-img{width:46px;height:46px;border-radius:4px;overflow:hidden;border:1.5px solid rgba(201,168,76,0.5);background:#000;}
.nav-logo-img img{width:100%;height:100%;object-fit:contain;display:block;}
.nav-brand{font-family:var(--font-display);font-size:1.1rem;font-weight:700;color:var(--gold);letter-spacing:.15em;}
.nav-brand span{color:var(--white-off);}
.nav-subtitle{font-family:var(--font-mono);font-size:0.54rem;letter-spacing:.18em;color:var(--muted);text-transform:uppercase;margin-top:2px;}
.nav-links{display:flex;gap:.2rem;list-style:none;}
.nav-links a{color:var(--muted);text-decoration:none;font-family:var(--font-display);font-size:.6rem;
  letter-spacing:.12em;padding:.5rem .7rem;border-radius:2px;transition:all .2s;text-transform:uppercase;}
.nav-links a:hover,.nav-links a.active{color:var(--gold);background:rgba(201,168,76,.08);}
.nav-badge{background:linear-gradient(135deg,var(--gold-dark),var(--gold));color:var(--black);
  font-family:var(--font-display);font-size:.58rem;letter-spacing:.1em;padding:.4rem 1rem;border-radius:2px;font-weight:700;}

/* HERO */
.hero{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;
  text-align:center;padding:8rem 2rem 4rem;position:relative;overflow:hidden;}
.hero-bg{position:absolute;inset:0;
  background:radial-gradient(ellipse 60% 50% at 50% 40%,rgba(201,168,76,.07) 0%,transparent 70%),
    radial-gradient(ellipse 30% 30% at 20% 80%,rgba(201,168,76,.04) 0%,transparent 60%),
    radial-gradient(ellipse 40% 40% at 80% 20%,rgba(201,168,76,.04) 0%,transparent 60%);}
.hero-grid{position:absolute;inset:0;
  background-image:linear-gradient(rgba(201,168,76,.04) 1px,transparent 1px),
    linear-gradient(90deg,rgba(201,168,76,.04) 1px,transparent 1px);
  background-size:60px 60px;
  mask-image:radial-gradient(ellipse 80% 80% at 50% 50%,black 30%,transparent 80%);}
.hero-eyebrow{font-family:var(--font-mono);font-size:.72rem;letter-spacing:.35em;color:var(--gold);
  text-transform:uppercase;margin-bottom:1.5rem;opacity:0;animation:fadeUp .8s ease .2s forwards;}
.hero-logo-area{margin-bottom:2.5rem;opacity:0;animation:fadeUp .8s ease .3s forwards;}
.hero-logo-box{width:140px;height:140px;border:2px solid rgba(201,168,76,.6);border-radius:10px;
  margin:0 auto;overflow:hidden;background:#000;position:relative;transition:all .3s;}
.hero-logo-box::before{content:'';position:absolute;inset:-6px;border:1px solid rgba(201,168,76,.2);border-radius:14px;pointer-events:none;}
.hero-logo-box img{width:100%;height:100%;object-fit:contain;display:block;background:#000;}
.hero-logo-box:hover{border-color:var(--gold);transform:scale(1.03);}
.hero h1{font-family:var(--font-display);font-size:clamp(2.2rem,6vw,5rem);font-weight:900;line-height:1.05;
  color:var(--white);margin-bottom:1rem;opacity:0;animation:fadeUp .8s ease .4s forwards;
  text-shadow:0 0 80px rgba(201,168,76,.2);}
.hero h1 .gold{color:var(--gold);}
.hero h1 .outline{-webkit-text-stroke:1px var(--gold);color:transparent;}
.hero-sub{font-size:1.2rem;color:var(--muted);max-width:640px;line-height:1.75;margin:0 auto 2.5rem;
  font-weight:300;font-style:italic;opacity:0;animation:fadeUp .8s ease .5s forwards;}
.hero-tags{display:flex;justify-content:center;gap:1rem;flex-wrap:wrap;margin-bottom:3rem;
  opacity:0;animation:fadeUp .8s ease .6s forwards;}
.hero-tag{border:1px solid var(--black-border);color:var(--muted);font-family:var(--font-mono);
  font-size:.68rem;letter-spacing:.1em;padding:.4rem 1rem;border-radius:99px;text-transform:uppercase;}
.hero-tag.gold{border-color:var(--gold-dark);color:var(--gold);background:rgba(201,168,76,.06);}
.hero-cta{display:flex;gap:1rem;justify-content:center;flex-wrap:wrap;opacity:0;animation:fadeUp .8s ease .7s forwards;}
.btn-primary{background:linear-gradient(135deg,var(--gold-dark) 0%,var(--gold) 50%,var(--gold-light) 100%);
  color:var(--black);font-family:var(--font-display);font-size:.75rem;letter-spacing:.15em;text-transform:uppercase;
  padding:1rem 2.5rem;border:none;border-radius:2px;cursor:pointer;text-decoration:none;font-weight:700;
  transition:all .3s;box-shadow:0 8px 40px rgba(201,168,76,.25);}
.btn-primary:hover{transform:translateY(-2px);box-shadow:0 12px 50px rgba(201,168,76,.4);}
.btn-secondary{border:1px solid var(--gold-dark);color:var(--gold);font-family:var(--font-display);
  font-size:.75rem;letter-spacing:.15em;text-transform:uppercase;padding:1rem 2.5rem;border-radius:2px;
  cursor:pointer;text-decoration:none;background:transparent;transition:all .3s;}
.btn-secondary:hover{background:rgba(201,168,76,.08);border-color:var(--gold);}
.hero-stats{display:flex;justify-content:center;gap:4rem;flex-wrap:wrap;margin-top:5rem;padding-top:3rem;
  border-top:1px solid var(--black-border);width:100%;max-width:700px;opacity:0;animation:fadeUp .8s ease .9s forwards;}
.stat-item{text-align:center;}
.stat-num{font-family:var(--font-display);font-size:2.2rem;color:var(--gold);font-weight:700;display:block;}
.stat-label{font-family:var(--font-mono);font-size:.62rem;letter-spacing:.18em;text-transform:uppercase;color:var(--muted);margin-top:.3rem;}
@keyframes fadeUp{from{opacity:0;transform:translateY(24px);}to{opacity:1;transform:translateY(0);}}

/* SECTIONS */
section{padding:6rem 2rem;max-width:1100px;margin:0 auto;}
.section-eyebrow{font-family:var(--font-mono);font-size:.68rem;letter-spacing:.3em;text-transform:uppercase;
  color:var(--gold);margin-bottom:.8rem;display:flex;align-items:center;gap:1rem;}
.section-eyebrow::after{content:'';flex:1;max-width:60px;height:1px;background:var(--gold-dark);}
.section-title{font-family:var(--font-display);font-size:clamp(1.8rem,4vw,3rem);font-weight:700;
  color:var(--white);line-height:1.2;margin-bottom:1rem;}
.section-title .gold{color:var(--gold);}
.section-desc{font-size:1.1rem;color:var(--muted);line-height:1.8;max-width:580px;font-style:italic;}
.gold-divider{height:1px;background:linear-gradient(90deg,transparent,var(--gold-dark),var(--gold),var(--gold-dark),transparent);margin:0;}

/* MODULES GRID */
.modules-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:1px;
  background:var(--black-border);border:1px solid var(--black-border);margin-top:3rem;}
.module-card{background:var(--black-card);padding:2rem;cursor:pointer;transition:all .3s;
  position:relative;overflow:hidden;text-decoration:none;display:block;}
.module-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:linear-gradient(90deg,transparent,var(--gold),transparent);transform:scaleX(0);transition:transform .4s;}
.module-card:hover{background:var(--black-soft);}
.module-card:hover::before{transform:scaleX(1);}
.module-num{font-family:var(--font-mono);font-size:.62rem;letter-spacing:.2em;color:var(--gold-dark);margin-bottom:.8rem;}
.module-icon{font-size:2rem;margin-bottom:1rem;display:block;}
.module-name{font-family:var(--font-display);font-size:1rem;color:var(--white);font-weight:600;margin-bottom:.6rem;letter-spacing:.05em;}
.module-desc{font-size:.92rem;color:var(--muted);line-height:1.6;font-style:italic;}
.module-lessons{margin-top:1rem;font-family:var(--font-mono);font-size:.6rem;letter-spacing:.1em;color:var(--gold-dark);text-transform:uppercase;}

/* MODULE PAGES */
.module-page{display:none;}
.module-page.active{display:block;}
.content-hero{background:var(--black-card);border-bottom:1px solid var(--black-border);
  padding:5rem 2rem 3rem;text-align:center;position:relative;overflow:hidden;}
.content-hero::before{content:'';position:absolute;inset:0;
  background:radial-gradient(ellipse 60% 60% at 50% 100%,rgba(201,168,76,.06),transparent);}
.content-hero .module-badge{display:inline-block;border:1px solid var(--gold-dark);color:var(--gold);
  font-family:var(--font-mono);font-size:.62rem;letter-spacing:.2em;padding:.35rem 1rem;margin-bottom:1.2rem;text-transform:uppercase;}
.content-hero h2{font-family:var(--font-display);font-size:clamp(1.8rem,4vw,3.5rem);font-weight:700;color:var(--white);margin-bottom:.8rem;}
.content-hero h2 .gold{color:var(--gold);}
.content-hero p{font-size:1.1rem;color:var(--muted);font-style:italic;max-width:600px;margin:0 auto;line-height:1.7;}

/* LESSON WRAP */
.lesson-wrap{max-width:920px;margin:0 auto;padding:3rem 2rem 5rem;}
.lesson-section{margin-bottom:4rem;}
.lesson-section h3{font-family:var(--font-display);font-size:1.5rem;color:var(--gold);font-weight:600;
  margin-bottom:1.5rem;padding-bottom:.8rem;border-bottom:1px solid var(--black-border);letter-spacing:.05em;}
.lesson-section h4{font-family:var(--font-display);font-size:1.1rem;color:var(--white);margin:1.5rem 0 .8rem;letter-spacing:.05em;}
.lesson-section p{font-size:1.05rem;line-height:1.85;color:#C8C4BC;margin-bottom:1rem;}
.lesson-section ul,.lesson-section ol{padding-left:1.5rem;margin:.8rem 0;}
.lesson-section li{font-size:1.02rem;line-height:1.8;color:#C8C4BC;margin-bottom:.4rem;}
.lesson-section li::marker{color:var(--gold);}

/* CALLOUTS */
.callout{border-left:3px solid var(--gold);background:rgba(201,168,76,.05);padding:1.2rem 1.5rem;margin:1.5rem 0;border-radius:0 4px 4px 0;}
.callout.warning{border-left-color:#E67E22;background:rgba(230,126,34,.05);}
.callout.danger{border-left-color:var(--danger);background:rgba(192,57,43,.05);}
.callout.success{border-left-color:var(--success);background:rgba(39,174,96,.05);}
.callout.info{border-left-color:#2980B9;background:rgba(41,128,185,.05);}
.callout-title{font-family:var(--font-display);font-size:.75rem;letter-spacing:.15em;text-transform:uppercase;color:var(--gold);margin-bottom:.5rem;}
.callout.warning .callout-title{color:#E67E22;}
.callout.danger .callout-title{color:var(--danger);}
.callout.success .callout-title{color:var(--success);}
.callout.info .callout-title{color:#64B5F6;}
.callout p{font-size:.97rem;margin:0;}

/* DEF GRID */
.def-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:1rem;margin:1.5rem 0;}
.def-card{background:var(--black-card);border:1px solid var(--black-border);padding:1.2rem 1.4rem;border-radius:2px;transition:border-color .2s;}
.def-card:hover{border-color:var(--gold-dark);}
.def-term{font-family:var(--font-display);font-size:.85rem;color:var(--gold);font-weight:600;letter-spacing:.08em;margin-bottom:.5rem;}
.def-body{font-size:.92rem;color:var(--muted);line-height:1.65;}

/* CHART */
.chart-container{background:var(--black-card);border:1px solid var(--black-border);border-radius:4px;padding:1.5rem;margin:1.5rem 0;overflow:hidden;}
.chart-label{font-family:var(--font-mono);font-size:.68rem;letter-spacing:.2em;text-transform:uppercase;color:var(--gold);margin-bottom:.5rem;}
.chart-sub{font-family:var(--font-mono);font-size:.6rem;color:var(--muted);margin-bottom:1rem;letter-spacing:.1em;}

/* TABLE */
.lesson-table{width:100%;border-collapse:collapse;margin:1.5rem 0;font-size:.93rem;}
.lesson-table th{background:rgba(201,168,76,.1);color:var(--gold);font-family:var(--font-display);
  font-size:.72rem;letter-spacing:.12em;text-transform:uppercase;padding:.8rem 1rem;text-align:left;border-bottom:1px solid var(--gold-dark);}
.lesson-table td{padding:.75rem 1rem;border-bottom:1px solid var(--black-border);color:#C8C4BC;vertical-align:top;line-height:1.6;}
.lesson-table tr:hover td{background:rgba(201,168,76,.03);}

/* STEPS */
.steps{margin:1.5rem 0;}
.step{display:flex;gap:1.2rem;margin-bottom:1.2rem;align-items:flex-start;}
.step-num{width:32px;height:32px;flex-shrink:0;background:rgba(201,168,76,.1);border:1px solid var(--gold-dark);
  border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:var(--font-display);font-size:.75rem;color:var(--gold);font-weight:700;}
.step-content h5{font-family:var(--font-display);font-size:.9rem;color:var(--white);font-weight:600;margin-bottom:.3rem;letter-spacing:.05em;}
.step-content p{font-size:.93rem;margin:0;}

/* PILLS */
.pill{display:inline-block;border:1px solid var(--gold-dark);color:var(--gold);font-family:var(--font-mono);
  font-size:.6rem;letter-spacing:.1em;padding:.2rem .7rem;border-radius:99px;text-transform:uppercase;margin:.2rem;}
.pill.red{border-color:#6E1A1A;color:#E57373;}
.pill.green{border-color:#1A4E1A;color:#66BB6A;}
.pill.blue{border-color:#1A3A6E;color:#64B5F6;}
.pill.orange{border-color:#5E3A00;color:#FFA726;}

/* BACK BTN */
.back-btn{display:inline-flex;align-items:center;gap:.6rem;color:var(--gold);font-family:var(--font-mono);
  font-size:.68rem;letter-spacing:.15em;text-transform:uppercase;cursor:pointer;border:1px solid var(--black-border);
  padding:.6rem 1.2rem;background:var(--black-card);transition:all .2s;margin:2rem;text-decoration:none;}
.back-btn:hover{border-color:var(--gold-dark);background:rgba(201,168,76,.06);}

/* TWO COL */
.two-col{display:grid;grid-template-columns:1fr 1fr;gap:2rem;margin:1.5rem 0;}
@media(max-width:680px){.two-col{grid-template-columns:1fr;}}

/* HIGHLIGHT BOX */
.highlight-box{background:linear-gradient(135deg,rgba(201,168,76,.08) 0%,rgba(201,168,76,.03) 100%);
  border:1px solid var(--gold-dark);border-radius:4px;padding:1.5rem 2rem;margin:1.5rem 0;}
.highlight-box h4{font-family:var(--font-display);color:var(--gold);font-size:1rem;margin-bottom:.8rem;letter-spacing:.08em;}
.highlight-box p{font-size:.97rem;color:#C8C4BC;margin:0;line-height:1.8;}

/* QUOTE */
.quote-block{border-left:3px solid var(--gold);padding:1rem 1.5rem;margin:1.5rem 0;font-style:italic;}
.quote-block p{font-size:1.1rem;color:var(--gold-pale);line-height:1.8;margin:0;}
.quote-block cite{font-family:var(--font-mono);font-size:.65rem;color:var(--muted);letter-spacing:.1em;margin-top:.5rem;display:block;}

/* FOOTER */
footer{background:var(--black);border-top:1px solid var(--black-border);padding:3rem 2rem;text-align:center;}
.footer-logo-img{display:flex;justify-content:center;margin-bottom:.8rem;}
.footer-logo-img img{height:70px;object-fit:contain;display:block;}
.footer-tagline{font-family:var(--font-mono);font-size:.62rem;letter-spacing:.2em;color:var(--muted);margin-bottom:1.5rem;text-transform:uppercase;}
.footer-links{display:flex;justify-content:center;gap:2rem;flex-wrap:wrap;margin-bottom:2rem;}
.footer-links a{color:var(--muted);font-family:var(--font-mono);font-size:.62rem;letter-spacing:.15em;text-transform:uppercase;text-decoration:none;transition:color .2s;}
.footer-links a:hover{color:var(--gold);}
.footer-copy{font-size:.78rem;color:rgba(136,136,128,.5);}

@media(max-width:768px){nav{padding:0 1rem;}.nav-links{display:none;}.hero{padding:6rem 1.5rem 3rem;}}
</style>
</head>
<body>

<!-- NAV -->
<nav id="mainNav">
  <a href="#" class="nav-logo" onclick="showHome();return false;">
    <div class="nav-logo-img" style="width:46px;height:46px;border-radius:4px;overflow:hidden;border:1.5px solid rgba(201,168,76,0.5);background:#000;flex-shrink:0;">
      <img style="width:100%;height:100%;object-fit:contain;display:block;" src="data:image/jpeg;base64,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" alt="LYL-FX" />
    </div>
    <div>
      <div class="nav-brand">LYL<span>-FX</span></div>
      <div class="nav-subtitle">Smart Money Concepts</div>
    </div>
  </a>
  <ul class="nav-links">
    <li><a href="#" onclick="showHome();return false;" id="nav-home">Accueil</a></li>
    <li><a href="#" onclick="showModule('smc');return false;">SMC</a></li>
    <li><a href="#" onclick="showModule('structure');return false;">Structure</a></li>
    <li><a href="#" onclick="showModule('liquidite');return false;">Liquidité</a></li>
    <li><a href="#" onclick="showModule('institutionnel');return false;">Institutionnel</a></li>
    <li><a href="#" onclick="showModule('confluence');return false;">Confluence</a></li>
    <li><a href="#" onclick="showModule('risk');return false;">Risk</a></li>
  </ul>
  <div class="nav-badge">SMC Pro</div>
</nav>

<!-- ═══════════ HOME ═══════════ -->
<div id="homePage">

<section class="hero" style="max-width:100%;padding-top:8rem;">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="hero-eyebrow">Formation Professionnelle · Smart Money Concepts</div>
  <div class="hero-logo-area">
    <div class="hero-logo-box" style="width:140px;height:140px;border:2px solid rgba(201,168,76,.6);border-radius:10px;overflow:hidden;background:#000;margin:0 auto;">
      <img style="width:100%;height:100%;object-fit:contain;display:block;" src="data:image/jpeg;base64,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" alt="LYL-FX Trading Company">
    </div>
  </div>
  <h1>Trader comme les<br><span class="gold">Institutions</span><br><span class="outline">Smart Money</span></h1>
  <p class="hero-sub">Smart Money Concepts · Market Structure · Liquidité · Trading Institutionnel<br>Décryptez les mécanismes cachés qui gouvernent les marchés financiers</p>
  <div class="hero-tags">
    <span class="hero-tag gold">Smart Money Concepts</span>
    <span class="hero-tag">Market Structure</span>
    <span class="hero-tag gold">Liquidity</span>
    <span class="hero-tag">Institutional Trading</span>
    <span class="hero-tag">Order Flow</span>
    <span class="hero-tag gold">Wyckoff · SMC</span>
  </div>
  <div class="hero-cta">
    <a href="#modules" class="btn-primary">Commencer la Formation</a>
    <a href="#programme" class="btn-secondary">Voir le Programme</a>
  </div>
  <div class="hero-stats">
    <div class="stat-item"><span class="stat-num">7</span><span class="stat-label">Modules Complets</span></div>
    <div class="stat-item"><span class="stat-num">50+</span><span class="stat-label">Illustrations SVG</span></div>
    <div class="stat-item"><span class="stat-num">150+</span><span class="stat-label">Concepts SMC</span></div>
    <div class="stat-item"><span class="stat-num">Pro</span><span class="stat-label">Niveau Avancé</span></div>
  </div>
</section>

<div class="gold-divider"></div>

<!-- PROGRAMME -->
<section id="programme">
  <div class="section-eyebrow">Programme</div>
  <div class="section-title">Ce que vous allez <span class="gold">maîtriser</span></div>
  <p class="section-desc">Une formation de référence sur les Smart Money Concepts — la méthode utilisée par les traders institutionnels pour dominer les marchés.</p>
  <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:1.5rem;margin-top:3rem;">
    <div class="def-card" style="border-left:3px solid var(--gold);">
      <div class="def-term">🧠 Pensée Institutionnelle</div>
      <div class="def-body">Comprendre comment les banques, hedge funds et market makers pensent et agissent sur les marchés.</div>
    </div>
    <div class="def-card" style="border-left:3px solid var(--gold);">
      <div class="def-term">📐 Market Structure SMC</div>
      <div class="def-body">BOS, CHoCH, MSS, IDM — lire la structure de marché comme une institution pour anticiper les grands mouvements.</div>
    </div>
    <div class="def-card" style="border-left:3px solid var(--gold);">
      <div class="def-term">💧 Liquidity Theory</div>
      <div class="def-body">Buy-side, Sell-side, EQH, EQL, liquidity voids — identifier et exploiter les zones de liquidité institutionnelle.</div>
    </div>
    <div class="def-card" style="border-left:3px solid var(--gold);">
      <div class="def-term">🏛️ Trading Institutionnel</div>
      <div class="def-body">Order Flow, COT Report, commitment of traders, positionnement des grandes mains sur les marchés.</div>
    </div>
    <div class="def-card" style="border-left:3px solid var(--gold);">
      <div class="def-term">🎯 Zones Clés SMC</div>
      <div class="def-body">POI (Points of Interest), demand/supply zones, OB, FVG, Breaker — les zones de réaction institutionnelle.</div>
    </div>
    <div class="def-card" style="border-left:3px solid var(--gold);">
      <div class="def-term">⚡ Confluence & Entrées</div>
      <div class="def-body">Combiner plusieurs concepts SMC pour des entrées de très haute probabilité avec un ratio risque/rendement optimal.</div>
    </div>
    <div class="def-card" style="border-left:3px solid var(--gold);">
      <div class="def-term">📊 Wyckoff & SMC</div>
      <div class="def-body">La méthode Wyckoff est le précurseur du SMC. Accumulation, distribution, spring, upthrust — les cycles institutionnels.</div>
    </div>
    <div class="def-card" style="border-left:3px solid var(--gold);">
      <div class="def-term">🛡️ Risk Management Pro</div>
      <div class="def-body">Position sizing institutionnel, gestion du drawdown, journaling avancé et psychologie du trader professionnel.</div>
    </div>
  </div>
</section>

<div class="gold-divider"></div>

<!-- MODULES -->
<section id="modules">
  <div class="section-eyebrow">Curriculum SMC</div>
  <div class="section-title">Les <span class="gold">7 Modules</span> de Formation</div>
  <p class="section-desc">Du fondement théorique à l'application pratique — une progression logique et complète vers la maîtrise du Smart Money.</p>
  <div class="modules-grid">
    <a class="module-card" onclick="showModule('smc');return false;" href="#">
      <div class="module-num">MODULE 01</div><span class="module-icon">🧠</span>
      <div class="module-name">Introduction au Smart Money</div>
      <div class="module-desc">Origine, philosophie et principes fondamentaux du SMC. Qui sont les Smart Money et comment les identifier.</div>
      <div class="module-lessons">10 leçons · Fondamental</div>
    </a>
    <a class="module-card" onclick="showModule('structure');return false;" href="#">
      <div class="module-num">MODULE 02</div><span class="module-icon">📐</span>
      <div class="module-name">Market Structure SMC</div>
      <div class="module-desc">BOS, CHoCH, MSS, IDM, Swing Highs/Lows — lire la structure de marché au niveau institutionnel.</div>
      <div class="module-lessons">12 leçons · Intermédiaire</div>
    </a>
    <a class="module-card" onclick="showModule('liquidite');return false;" href="#">
      <div class="module-num">MODULE 03</div><span class="module-icon">💧</span>
      <div class="module-name">Théorie de la Liquidité</div>
      <div class="module-desc">BSL, SSL, EQH, EQL, Liquidity Voids, Stop Hunts — la liquidité comme carburant institutionnel.</div>
      <div class="module-lessons">14 leçons · Avancé</div>
    </a>
    <a class="module-card" onclick="showModule('zones');return false;" href="#">
      <div class="module-num">MODULE 04</div><span class="module-icon">🎯</span>
      <div class="module-name">Zones & Points d'Intérêt</div>
      <div class="module-desc">POI, Order Blocks, FVG, Demand/Supply Zones, Breaker Blocks — les zones de décision institutionnelles.</div>
      <div class="module-lessons">15 leçons · Avancé</div>
    </a>
    <a class="module-card" onclick="showModule('institutionnel');return false;" href="#">
      <div class="module-num">MODULE 05</div><span class="module-icon">🏛️</span>
      <div class="module-name">Trading Institutionnel</div>
      <div class="module-desc">Order Flow, COT Report, sessions, fixing, algorithmes de livraison de prix et manipulation institutionnelle.</div>
      <div class="module-lessons">12 leçons · Expert</div>
    </a>
    <a class="module-card" onclick="showModule('confluence');return false;" href="#">
      <div class="module-num">MODULE 06</div><span class="module-icon">⚡</span>
      <div class="module-name">Confluence & Setups</div>
      <div class="module-desc">Combiner Structure + Liquidité + Zones pour des setups SMC de très haute probabilité avec des R:R exceptionnels.</div>
      <div class="module-lessons">10 leçons · Expert</div>
    </a>
    <a class="module-card" onclick="showModule('risk');return false;" href="#">
      <div class="module-num">MODULE 07</div><span class="module-icon">🛡️</span>
      <div class="module-name">Risk Management & Psychologie</div>
      <div class="module-desc">Position sizing, drawdown, journaling SMC, backtesting et psychologie du trader institutionnel.</div>
      <div class="module-lessons">8 leçons · Tous niveaux</div>
    </a>
  </div>
</section>

<footer>
  <div class="footer-logo-img" style="display:flex;justify-content:center;margin-bottom:.8rem;"><img style="height:70px;width:auto;object-fit:contain;display:block;" src="data:image/jpeg;base64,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" alt="LYL-FX"></div>
  <div class="footer-tagline">Smart Money Concepts — Formation Professionnelle · LYL-FX Trading Company</div>
  <div class="footer-links">
    <a href="#" onclick="showModule('smc');return false;">SMC</a>
    <a href="#" onclick="showModule('structure');return false;">Structure</a>
    <a href="#" onclick="showModule('liquidite');return false;">Liquidité</a>
    <a href="#" onclick="showModule('institutionnel');return false;">Institutionnel</a>
    <a href="#" onclick="showModule('confluence');return false;">Confluence</a>
    <a href="#" onclick="showModule('risk');return false;">Risk</a>
  </div>
  <div class="footer-copy">© 2025 LYL-FX Trading Company · Tous droits réservés · Formation conçue par LYL-FX</div>
</footer>
</div>

<!-- ═══════════ MODULE 01 — SMC ═══════════ -->
<div id="page-smc" class="module-page">
<a class="back-btn" onclick="showHome();return false;" href="#">← Retour au Programme</a>
<div class="content-hero">
  <div class="module-badge">Module 01 · Fondamentaux</div>
  <h2>Introduction au <span class="gold">Smart Money</span></h2>
  <p>Comprendre qui sont les Smart Money, comment ils pensent et comment lire leurs empreintes sur le marché.</p>
</div>
<div class="lesson-wrap">

  <div class="lesson-section">
    <h3>1.1 — Qu'est-ce que le Smart Money ?</h3>
    <p>Le terme <strong>Smart Money</strong> désigne les acteurs institutionnels — banques centrales, banques d'affaires, hedge funds, fonds de pension, market makers — qui disposent d'informations, de capitaux et d'outils supérieurs aux traders particuliers. Ils représentent <strong>85 à 90% du volume</strong> total des marchés financiers.</p>
    <div class="quote-block">
      <p>"The market is designed to transfer money from the uninformed (retail) to the informed (institutional). Understanding this is the first step toward profitability."</p>
      <cite>— Principe fondateur du Smart Money Concept</cite>
    </div>
    <div class="def-grid">
      <div class="def-card" style="border-left:3px solid var(--gold);">
        <div class="def-term">🏦 Banques Centrales</div>
        <div class="def-body">Fed, BCE, BoE, BoJ — fixent les taux directeurs et influencent directement les devises, les obligations et l'or. Acteurs au-dessus du marché.</div>
      </div>
      <div class="def-card" style="border-left:3px solid var(--gold);">
        <div class="def-term">🏛️ Banques d'Investissement</div>
        <div class="def-body">Goldman Sachs, JPMorgan, Deutsche Bank — tiennent les carnets d'ordres réels et créent la liquidité nécessaire au marché.</div>
      </div>
      <div class="def-card" style="border-left:3px solid var(--gold);">
        <div class="def-term">📈 Hedge Funds</div>
        <div class="def-body">Gèrent des milliards en spéculation directionnelle. Leur positionnement est visible dans le COT Report avec un délai de 3 jours.</div>
      </div>
      <div class="def-card" style="border-left:3px solid var(--gold);">
        <div class="def-term">⚙️ Market Makers</div>
        <div class="def-body">Fournissent la liquidité, fixent les spreads et "font le marché". Leur rôle est de trouver la liquidité des deux côtés avant de livrer le prix.</div>
      </div>
    </div>

    <!-- SVG: Pyramide des acteurs -->
    <div class="chart-container">
      <div class="chart-label">PYRAMIDE DES ACTEURS DU MARCHÉ</div>
      <div class="chart-sub">Du plus puissant au plus vulnérable</div>
      <svg viewBox="0 0 700 300" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-height:300px;">
        <!-- Level 1 - Banques Centrales -->
        <polygon points="350,20 420,80 280,80" fill="rgba(201,168,76,0.25)" stroke="#C9A84C" stroke-width="2"/>
        <text x="350" y="58" fill="#C9A84C" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">BANQUES CENTRALES</text>
        <!-- Level 2 - Market Makers -->
        <polygon points="280,82 420,82 460,140 240,140" fill="rgba(201,168,76,0.15)" stroke="#C9A84C" stroke-width="1.5"/>
        <text x="350" y="116" fill="#E8C96A" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">MARKET MAKERS</text>
        <text x="350" y="130" fill="#888" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Goldman · JPMorgan · Citi</text>
        <!-- Level 3 - Hedge Funds -->
        <polygon points="240,142 460,142 510,210 190,210" fill="rgba(201,168,76,0.09)" stroke="#8B6914" stroke-width="1.5"/>
        <text x="350" y="178" fill="#C9A84C" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">HEDGE FUNDS &amp; FONDS INSTITUTIONNELS</text>
        <text x="350" y="196" fill="#888" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Bridgewater · Renaissance · Two Sigma</text>
        <!-- Level 4 - Retail -->
        <polygon points="190,212 510,212 570,285 130,285" fill="rgba(192,57,43,0.12)" stroke="#C0392B" stroke-width="1.5"/>
        <text x="350" y="252" fill="#EF9A9A" font-family="Cinzel,serif" font-size="11" text-anchor="middle" font-weight="700">RETAIL TRADERS</text>
        <text x="350" y="270" fill="#888" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Fournisseurs de liquidité involontaires — 90% perdants</text>
        <!-- Volume labels -->
        <text x="610" y="55" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="8">&lt;1%</text>
        <text x="610" y="115" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="8">~15%</text>
        <text x="610" y="180" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="8">~55%</text>
        <text x="610" y="255" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="8">~30%</text>
        <text x="610" y="295" fill="#444" font-family="JetBrains Mono,monospace" font-size="7">volume</text>
      </svg>
    </div>
  </div>

  <div class="lesson-section">
    <h3>1.2 — Le Cycle de Manipulation du Prix</h3>
    <p>Le marché ne se déplace pas de manière aléatoire. Il suit un <strong>cycle orchestré</strong> par les institutions qui ont besoin de liquidité pour remplir leurs ordres massifs. Ce cycle est composé de 4 phases.</p>
    <div class="chart-container">
      <div class="chart-label">CYCLE INSTITUTIONNEL DU PRIX — 4 PHASES</div>
      <svg viewBox="0 0 800 240" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Phase backgrounds -->
        <rect x="20" y="20" width="178" height="200" fill="rgba(41,128,185,0.06)" stroke="#2980B9" stroke-width="1" stroke-dasharray="4,3" rx="3"/>
        <rect x="202" y="20" width="178" height="200" fill="rgba(192,57,43,0.06)" stroke="#C0392B" stroke-width="1" stroke-dasharray="4,3" rx="3"/>
        <rect x="384" y="20" width="178" height="200" fill="rgba(39,174,96,0.06)" stroke="#27AE60" stroke-width="1" stroke-dasharray="4,3" rx="3"/>
        <rect x="566" y="20" width="178" height="200" fill="rgba(201,168,76,0.06)" stroke="#C9A84C" stroke-width="1" stroke-dasharray="4,3" rx="3"/>
        <!-- Phase labels -->
        <text x="109" y="42" fill="#64B5F6" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">PHASE 1</text>
        <text x="109" y="55" fill="#64B5F6" font-family="Cinzel,serif" font-size="9" text-anchor="middle">ACCUMULATION</text>
        <text x="291" y="42" fill="#EF9A9A" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">PHASE 2</text>
        <text x="291" y="55" fill="#EF9A9A" font-family="Cinzel,serif" font-size="9" text-anchor="middle">MANIPULATION</text>
        <text x="473" y="42" fill="#66BB6A" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">PHASE 3</text>
        <text x="473" y="55" fill="#66BB6A" font-family="Cinzel,serif" font-size="9" text-anchor="middle">DISTRIBUTION</text>
        <text x="655" y="42" fill="#C9A84C" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">PHASE 4</text>
        <text x="655" y="55" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle">RÉACCUMULATION</text>
        <!-- Price path -->
        <!-- Accumulation: choppy sideways -->
        <polyline points="40,160 70,155 90,162 110,150 130,158 150,145 175,152 195,148" fill="none" stroke="#2980B9" stroke-width="2"/>
        <!-- Manipulation: fake breakdown -->
        <polyline points="195,148 215,160 230,175 245,185 240,185 228,172 218,162 210,158 220,130 250,100 275,80 300,65 320,55 340,48 365,42" fill="none" stroke="#C0392B" stroke-width="2.5"/>
        <!-- SSL label -->
        <text x="242" y="200" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">SSL Chassé ↓</text>
        <line x1="242" y1="192" x2="242" y2="183" stroke="#E57373" stroke-width="1"/>
        <!-- Distribution: strong move up -->
        <polyline points="365,42 395,38 420,32 450,25 480,30 510,22 540,28 558,24" fill="none" stroke="#27AE60" stroke-width="3"/>
        <!-- Re-accumulation: slight pullback then up -->
        <polyline points="558,24 580,35 600,42 620,38 640,45 660,38 680,30 720,22 750,15" fill="none" stroke="#C9A84C" stroke-width="2"/>
        <!-- Descriptions -->
        <text x="109" y="175" fill="#64B5F6" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Institutions achètent</text>
        <text x="109" y="187" fill="#64B5F6" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">discrètement</text>
        <text x="291" y="210" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Faux breakdown</text>
        <text x="291" y="222" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Stop Hunt Retail</text>
        <text x="473" y="175" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Vrai mouvement</text>
        <text x="473" y="187" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">institutionnel ↑</text>
        <text x="655" y="175" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Continuation après</text>
        <text x="655" y="187" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">légère consolidation</text>
      </svg>
    </div>
    <div class="callout warning">
      <div class="callout-title">⚠️ Le Piège du Retail</div>
      <p>Les traders retail entrent SHORT lors de la <strong>Phase 2 (Manipulation)</strong> en pensant que le marché baisse. Les institutions utilisent cette liquidité pour lancer la vraie montée en <strong>Phase 3</strong>. Ce schéma se répète inlassablement sur tous les marchés et toutes les unités de temps.</p>
    </div>
  </div>

  <div class="lesson-section">
    <h3>1.3 — SMC vs Analyse Technique Classique</h3>
    <table class="lesson-table">
      <thead><tr><th>Analyse Technique Classique</th><th>Smart Money Concepts (SMC)</th></tr></thead>
      <tbody>
        <tr><td>Supports et résistances horizontaux</td><td>Points of Interest (POI) institutionnels avec contexte</td></tr>
        <tr><td>Indicateurs laggards (RSI, MACD)</td><td>Price Action pur — empreintes institutionnelles</td></tr>
        <tr><td>Breakout = signal d'achat/vente</td><td>Breakout = potentielle manipulation à contre-trader</td></tr>
        <tr><td>Tendance = suivre la direction visible</td><td>Tendance = identifier la prochaine zone de liquidité</td></tr>
        <tr><td>Stop sous le support = logique</td><td>Stop sous le support = vous nourrissez les institutions</td></tr>
        <tr><td>Patterns (tête-épaules, double top)</td><td>Ces patterns sont des pièges à liquidité institutionnels</td></tr>
        <tr><td>Volume = indicateur de confirmation</td><td>Volume = empreinte institutionnelle à décoder</td></tr>
      </tbody>
    </table>
    <div class="callout success">
      <div class="callout-title">✅ Avantage SMC</div>
      <p>Le SMC ne vous demande pas de prédire où le marché va aller — il vous demande d'identifier <strong>où se trouve la liquidité</strong> et d'anticiper que les institutions vont aller la chercher. C'est une approche basée sur la <em>compréhension mécanique</em> du marché, pas sur la spéculation.</p>
    </div>
  </div>

  <div class="lesson-section">
    <h3>1.4 — Wyckoff : Le Père du SMC</h3>
    <p>La méthode <strong>Wyckoff</strong> (1930) est le précurseur direct du SMC moderne. Richard Wyckoff a le premier décrit comment les "Composite Man" (ancêtres des institutions actuelles) manipulent les prix pour accumuler ou distribuer des positions.</p>
    <div class="chart-container">
      <div class="chart-label">SCHÉMA DE WYCKOFF — ACCUMULATION</div>
      <svg viewBox="0 0 800 260" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Phase background zones -->
        <rect x="20" y="30" width="140" height="180" fill="rgba(41,128,185,0.05)" stroke="#1a3a5e" stroke-width="1" rx="2"/>
        <rect x="164" y="30" width="100" height="180" fill="rgba(201,168,76,0.05)" stroke="#5e4a1a" stroke-width="1" rx="2"/>
        <rect x="268" y="30" width="120" height="180" fill="rgba(41,128,185,0.07)" stroke="#1a3a5e" stroke-width="1" rx="2"/>
        <rect x="392" y="30" width="100" height="180" fill="rgba(192,57,43,0.07)" stroke="#5e1a1a" stroke-width="1" rx="2"/>
        <rect x="496" y="30" width="280" height="180" fill="rgba(39,174,96,0.05)" stroke="#1a4e1a" stroke-width="1" rx="2"/>
        <!-- Phase labels top -->
        <text x="90" y="25" fill="#64B5F6" font-family="Cinzel,serif" font-size="9" text-anchor="middle">Phase A</text>
        <text x="214" y="25" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle">Phase B</text>
        <text x="328" y="25" fill="#64B5F6" font-family="Cinzel,serif" font-size="9" text-anchor="middle">Phase C</text>
        <text x="442" y="25" fill="#EF9A9A" font-family="Cinzel,serif" font-size="9" text-anchor="middle">Phase D</text>
        <text x="636" y="25" fill="#66BB6A" font-family="Cinzel,serif" font-size="9" text-anchor="middle">Phase E</text>
        <!-- Support line -->
        <line x1="20" y1="190" x2="780" y2="190" stroke="#2A2A2A" stroke-width="1.5" stroke-dasharray="6,4"/>
        <text x="10" y="194" fill="#444" font-family="JetBrains Mono,monospace" font-size="7">SC</text>
        <!-- Resistance line -->
        <line x1="20" y1="90" x2="490" y2="90" stroke="#2A2A2A" stroke-width="1.5" stroke-dasharray="6,4"/>
        <text x="10" y="94" fill="#444" font-family="JetBrains Mono,monospace" font-size="7">AR</text>
        <!-- Price path -->
        <polyline points="30,150 50,165 60,180 65,192 60,190 55,185 65,160 80,140 95,150 110,130 125,145 140,125 155,140 163,130 
          170,110 185,95 195,105 205,115 215,105 225,110 215,100 225,115 235,120 250,105 263,115 267,108
          275,120 285,110 295,125 310,105 320,120 330,108 340,115 388,110 
          400,125 410,110 420,130 430,105 440,120 490,108
          505,95 520,85 540,78 560,65 580,55 610,45 640,35 670,28 710,20 750,15" 
          fill="none" stroke="#C9A84C" stroke-width="2"/>
        <!-- Key events -->
        <circle cx="65" cy="192" r="5" fill="#E53935"/>
        <text x="65" y="210" fill="#EF9A9A" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">SC</text>
        <circle cx="155" cy="95" r="5" fill="#2980B9"/>
        <text x="155" y="88" fill="#64B5F6" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">AR</text>
        <circle cx="310" cy="198" r="5" fill="#E67E22"/>
        <text x="310" y="215" fill="#FFA726" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Spring</text>
        <circle cx="430" cy="87" r="5" fill="#27AE60"/>
        <text x="430" y="81" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">LPSY</text>
        <circle cx="505" cy="95" r="5" fill="#C9A84C"/>
        <text x="505" y="88" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">SOS</text>
        <!-- Legend -->
        <text x="30" y="248" fill="#444" font-family="JetBrains Mono,monospace" font-size="7.5">SC=Selling Climax · AR=Automatic Rally · Spring=Stop Hunt sous support · LPSY=Last Point Supply · SOS=Sign of Strength</text>
      </svg>
    </div>
  </div>

</div>
</div>

<!-- ═══════════ MODULE 02 — STRUCTURE ═══════════ -->
<div id="page-structure" class="module-page">
<a class="back-btn" onclick="showHome();return false;" href="#">← Retour au Programme</a>
<div class="content-hero">
  <div class="module-badge">Module 02 · Market Structure</div>
  <h2>Market <span class="gold">Structure SMC</span></h2>
  <p>Lire la structure de marché en professionnel — BOS, CHoCH, MSS, IDM et la hiérarchie des swings institutionnels.</p>
</div>
<div class="lesson-wrap">

  <div class="lesson-section">
    <h3>2.1 — Les Fondements de la Structure SMC</h3>
    <p>La structure de marché SMC est basée sur l'identification des <strong>Swing Highs</strong> et <strong>Swing Lows</strong> institutionnels — non pas tout haut ou bas, mais ceux qui ont une signification pour les institutions.</p>

    <div class="chart-container">
      <div class="chart-label">STRUCTURE HAUSSIÈRE COMPLÈTE — SMC</div>
      <svg viewBox="0 0 800 270" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <defs>
          <marker id="arrowG" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto">
            <path d="M0,0 L8,4 L0,8 Z" fill="#27AE60"/>
          </marker>
          <marker id="arrowR" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto">
            <path d="M0,0 L8,4 L0,8 Z" fill="#E53935"/>
          </marker>
          <marker id="arrowG2" markerWidth="6" markerHeight="6" refX="3" refY="3" orient="auto">
            <path d="M0,0 L6,3 L0,6 Z" fill="#C9A84C"/>
          </marker>
        </defs>
        <!-- Price path bullish -->
        <polyline points="30,220 70,190 100,205 150,160 185,175 240,120 270,135 330,80 360,95 420,45 450,60 510,20 540,35 590,25 640,15" 
          fill="none" stroke="#27AE60" stroke-width="2.5"/>
        <!-- Swing Highs -->
        <circle cx="70" cy="190" r="5" fill="none" stroke="#C9A84C" stroke-width="2"/>
        <text x="70" y="183" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">SH</text>
        <circle cx="150" cy="160" r="5" fill="none" stroke="#C9A84C" stroke-width="2"/>
        <text x="150" y="153" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">HH</text>
        <circle cx="240" cy="120" r="5" fill="none" stroke="#C9A84C" stroke-width="2"/>
        <text x="240" y="113" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">HH</text>
        <circle cx="330" cy="80" r="5" fill="none" stroke="#C9A84C" stroke-width="2"/>
        <text x="330" y="73" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">HH</text>
        <circle cx="420" cy="45" r="5" fill="none" stroke="#C9A84C" stroke-width="2"/>
        <text x="420" y="38" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">HH</text>
        <!-- Swing Lows -->
        <circle cx="100" cy="205" r="5" fill="none" stroke="#27AE60" stroke-width="2"/>
        <text x="100" y="220" fill="#27AE60" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">SL</text>
        <circle cx="185" cy="175" r="5" fill="none" stroke="#27AE60" stroke-width="2"/>
        <text x="185" y="190" fill="#27AE60" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">HL</text>
        <circle cx="270" cy="135" r="5" fill="none" stroke="#27AE60" stroke-width="2"/>
        <text x="270" y="150" fill="#27AE60" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">HL</text>
        <circle cx="360" cy="95" r="5" fill="none" stroke="#27AE60" stroke-width="2"/>
        <text x="360" y="110" fill="#27AE60" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">HL</text>
        <circle cx="450" cy="60" r="5" fill="none" stroke="#27AE60" stroke-width="2"/>
        <text x="450" y="75" fill="#27AE60" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">HL</text>
        <!-- BOS lines -->
        <line x1="70" y1="188" x2="150" y2="162" stroke="#C9A84C" stroke-width="1" stroke-dasharray="5,3" marker-end="url(#arrowG2)"/>
        <text x="110" y="170" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">BOS</text>
        <line x1="150" y1="158" x2="240" y2="122" stroke="#C9A84C" stroke-width="1" stroke-dasharray="5,3" marker-end="url(#arrowG2)"/>
        <text x="195" y="132" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">BOS</text>
        <line x1="240" y1="118" x2="330" y2="82" stroke="#C9A84C" stroke-width="1" stroke-dasharray="5,3" marker-end="url(#arrowG2)"/>
        <text x="285" y="92" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">BOS</text>
        <line x1="330" y1="78" x2="420" y2="47" stroke="#C9A84C" stroke-width="1" stroke-dasharray="5,3" marker-end="url(#arrowG2)"/>
        <text x="375" y="55" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">BOS</text>
        <!-- Annotations -->
        <text x="400" y="255" fill="#444" font-family="JetBrains Mono,monospace" font-size="8.5" text-anchor="middle">HH = Higher High · HL = Higher Low · SH = Swing High · SL = Swing Low · BOS = Break of Structure</text>
      </svg>
    </div>
  </div>

  <div class="lesson-section">
    <h3>2.2 — BOS vs CHoCH : La Distinction Fondamentale</h3>
    <div class="two-col">
      <div class="def-card" style="border:2px solid #27AE60;padding:1.5rem;">
        <div class="def-term" style="color:#66BB6A;font-size:1rem;">BOS — Break of Structure</div>
        <div class="def-body" style="font-size:.95rem;line-height:1.8;">
          <p style="color:#C8C4BC;margin-bottom:.6rem;">Le prix casse un <strong style="color:#fff;">Previous Swing High</strong> (en tendance haussière) ou un <strong style="color:#fff;">Previous Swing Low</strong> (en tendance baissière).</p>
          <p style="color:#66BB6A;font-size:.88rem;"><strong>→ Signal de CONTINUATION</strong></p>
          <p style="color:#888;font-size:.82rem;margin-top:.4rem;">Valide la tendance en cours. Les institutions continuent dans la même direction.</p>
        </div>
      </div>
      <div class="def-card" style="border:2px solid var(--gold);padding:1.5rem;">
        <div class="def-term" style="font-size:1rem;">CHoCH — Change of Character</div>
        <div class="def-body" style="font-size:.95rem;line-height:1.8;">
          <p style="color:#C8C4BC;margin-bottom:.6rem;">Le prix casse un swing <strong style="color:#fff;">contre la tendance actuelle</strong>. Premier signal que les institutions changent de direction.</p>
          <p style="color:#C9A84C;font-size:.88rem;"><strong>→ Signal de RETOURNEMENT potentiel</strong></p>
          <p style="color:#888;font-size:.82rem;margin-top:.4rem;">Alerte d'un changement institutionnel. Nécessite une confirmation avant d'agir.</p>
        </div>
      </div>
    </div>

    <div class="chart-container">
      <div class="chart-label">BOS vs CHoCH — IDENTIFICATION VISUELLE</div>
      <svg viewBox="0 0 800 220" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Bullish trend -->
        <polyline points="30,190 70,165 95,178 140,140 165,152 210,110 235,122 270,88 295,100 320,72" 
          fill="none" stroke="#27AE60" stroke-width="2"/>
        <!-- BOS markers -->
        <text x="160" y="100" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="9" font-weight="bold">BOS ↑</text>
        <line x1="70" y1="163" x2="140" y2="142" stroke="#C9A84C" stroke-width="1" stroke-dasharray="4,3"/>
        <text x="250" y="78" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="9" font-weight="bold">BOS ↑</text>
        <line x1="210" y1="108" x2="270" y2="90" stroke="#C9A84C" stroke-width="1" stroke-dasharray="4,3"/>
        <!-- CHoCH zone -->
        <rect x="318" y="60" width="160" height="130" fill="rgba(230,126,34,0.06)" stroke="#E67E22" stroke-width="1.5" stroke-dasharray="5,3" rx="2"/>
        <text x="398" y="53" fill="#E67E22" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">ZONE CHoCH</text>
        <!-- CHoCH price action -->
        <polyline points="320,72 340,60 360,72 380,58 400,68 420,55 450,75 470,90 490,78 510,100 530,85 560,110 580,95 610,120 640,105 670,140 700,125 730,158" 
          fill="none" stroke="#E67E22" stroke-width="2"/>
        <!-- CHoCH label -->
        <text x="450" y="50" fill="#E67E22" font-family="JetBrains Mono,monospace" font-size="9" text-anchor="middle" font-weight="bold">CHoCH ↓</text>
        <circle cx="470" cy="90" r="6" fill="none" stroke="#E67E22" stroke-width="2"/>
        <!-- MSS label -->
        <text x="620" y="100" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="9" font-weight="bold">MSS ↓</text>
        <text x="400" y="208" fill="#444" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Le CHoCH est le premier signal · Le MSS (Market Structure Shift) confirme le retournement complet</text>
      </svg>
    </div>
  </div>

  <div class="lesson-section">
    <h3>2.3 — IDM : Inducement</h3>
    <p>L'<strong>Inducement (IDM)</strong> est un concept SMC avancé : c'est un mouvement fictif créé par les institutions pour piéger le retail dans une direction avant de partir dans la direction opposée.</p>
    <div class="callout warning">
      <div class="callout-title">⚠️ Définition IDM</div>
      <p>L'IDM ressemble à un CHoCH mais n'en est pas un — c'est une fausse rupture de structure destinée à récupérer la liquidité du retail avant le vrai mouvement. Il se reconnaît par l'absence de momentum, un volume faible et une rapide invalidation.</p>
    </div>
    <div class="chart-container">
      <div class="chart-label">IDM — INDUCEMENT vs VRAI CHoCH</div>
      <svg viewBox="0 0 800 200" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Price: up trend -->
        <polyline points="30,170 70,145 95,158 140,120 165,132 210,95 230,105" fill="none" stroke="#27AE60" stroke-width="2"/>
        <!-- IDM fake breakdown -->
        <polyline points="230,105 255,120 270,132 280,140 275,138 262,125 248,114 238,108 245,85 270,65 300,50 330,40" fill="none" stroke="#E67E22" stroke-width="2" stroke-dasharray="2,1"/>
        <text x="260" y="155" fill="#E67E22" font-family="JetBrains Mono,monospace" font-size="9" text-anchor="middle" font-weight="bold">IDM ← Piège</text>
        <circle cx="278" cy="140" r="8" fill="none" stroke="#E67E22" stroke-width="1.5"/>
        <text x="278" y="160" fill="#E67E22" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Retail short ici</text>
        <!-- True move up -->
        <polyline points="330,40 365,30 400,20 440,14 480,18 520,10 560,14 600,8" fill="none" stroke="#C9A84C" stroke-width="3"/>
        <text x="465" y="8" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="9">Vrai Move ↑</text>
        <!-- Annotations -->
        <text x="60" y="195" fill="#888" font-family="JetBrains Mono,monospace" font-size="8">Tendance initiale ↑</text>
        <text x="260" y="190" fill="#E67E22" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">IDM : fausse cassure pour piéger les shorts</text>
        <text x="500" y="195" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="8">Distribution haussière réelle</text>
      </svg>
    </div>
  </div>

  <div class="lesson-section">
    <h3>2.4 — Hierarchie des Structures : External vs Internal</h3>
    <div class="def-grid">
      <div class="def-card" style="border-left:3px solid var(--gold);">
        <div class="def-term">External Structure (HTF)</div>
        <div class="def-body">Les grands swings visibles sur Daily, Weekly. Définissent le biais macro et la direction institutionnelle. Toujours analysés en premier. Inviolables en intraday.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #2980B9;">
        <div class="def-term" style="color:#64B5F6;">Internal Structure (LTF)</div>
        <div class="def-body">Les petits swings à l'intérieur de la structure externe. Servent à affiner l'entrée et à identifier le timing précis. Alignés avec l'external structure.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #27AE60;">
        <div class="def-term" style="color:#66BB6A;">Swing Majeur</div>
        <div class="def-body">Swing significatif qui a créé un BOS sur HTF. Point de référence pour les zones de liquidité HTF et les PD Arrays.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #9C27B0;">
        <div class="def-term" style="color:#CE93D8;">Swing Mineur</div>
        <div class="def-body">Swing à l'intérieur d'un swing majeur. Utilisé pour les entrées précises sur LTF. Ne définit pas le biais macro.</div>
      </div>
    </div>
  </div>

</div>
</div>

<!-- ═══════════ MODULE 03 — LIQUIDITÉ ═══════════ -->
<div id="page-liquidite" class="module-page">
<a class="back-btn" onclick="showHome();return false;" href="#">← Retour au Programme</a>
<div class="content-hero">
  <div class="module-badge">Module 03 · Liquidité</div>
  <h2>Théorie de la <span class="gold">Liquidité</span></h2>
  <p>Le carburant des institutions — comprendre, identifier et exploiter toutes les formes de liquidité sur les marchés.</p>
</div>
<div class="lesson-wrap">

  <div class="lesson-section">
    <h3>3.1 — La Liquidité : Définition Institutionnelle</h3>
    <p>Pour une institution qui cherche à acheter 50 000 contrats sur EUR/USD, il lui faut <strong>50 000 vendeurs en face</strong>. Ces vendeurs existent sous forme de <strong>stop-loss</strong> des traders acheteurs, et d'<strong>ordres limites</strong> de vente. Les institutions créent des mouvements pour <em>trouver cette liquidité</em>.</p>
    <div class="highlight-box">
      <h4>Principe Fondamental de la Liquidité SMC</h4>
      <p>La liquidité ne se trouve pas n'importe où — elle est concentrée dans des zones précises et prévisibles : sous les bas évidents, au-dessus des hauts évidents, aux points de croisement de trendlines et aux niveaux psychologiques ronds. <strong>Les institutions vont TOUJOURS chercher la liquidité avant de lancer un grand mouvement.</strong></p>
    </div>
  </div>

  <div class="lesson-section">
    <h3>3.2 — Cartographie Complète des Types de Liquidité</h3>
    <div class="chart-container">
      <div class="chart-label">CARTE DES ZONES DE LIQUIDITÉ</div>
      <svg viewBox="0 0 800 300" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Buy-side liquidity zone (top) -->
        <rect x="30" y="20" width="740" height="45" fill="rgba(39,174,96,0.08)" stroke="#27AE60" stroke-width="1.5" stroke-dasharray="5,3" rx="2"/>
        <text x="400" y="38" fill="#66BB6A" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">BUY-SIDE LIQUIDITY (BSL)</text>
        <text x="400" y="52" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Stops des vendeurs · Résistances · Previous Highs · Equal Highs (EQH) · Trendline Highs</text>
        <!-- Price action in middle -->
        <polyline points="50,180 100,165 130,175 160,145 195,158 230,125 265,138 295,110 330,125 360,95 390,110 420,85 450,100 480,75 510,90 540,65 570,80 600,55 640,70 680,48" 
          fill="none" stroke="#C9A84C" stroke-width="2"/>
        <!-- Sell-side liquidity zone (bottom) -->
        <rect x="30" y="235" width="740" height="45" fill="rgba(192,57,43,0.08)" stroke="#C0392B" stroke-width="1.5" stroke-dasharray="5,3" rx="2"/>
        <text x="400" y="255" fill="#EF9A9A" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">SELL-SIDE LIQUIDITY (SSL)</text>
        <text x="400" y="270" fill="#EF9A9A" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Stops des acheteurs · Supports · Previous Lows · Equal Lows (EQL) · Trendline Lows</text>
        <!-- EQH markers -->
        <circle cx="230" cy="125" r="5" fill="none" stroke="#66BB6A" stroke-width="2"/>
        <circle cx="295" cy="110" r="5" fill="none" stroke="#66BB6A" stroke-width="2"/>
        <line x1="230" y1="120" x2="295" y2="110" stroke="#66BB6A" stroke-width="1" stroke-dasharray="3,2"/>
        <text x="263" y="104" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">EQH → BSL</text>
        <!-- Sweep arrows -->
        <path d="M 400 85 Q 400 55 400 40" fill="none" stroke="#66BB6A" stroke-width="1.5" marker-end="url(#arrowG2)" stroke-dasharray="3,2"/>
        <text x="415" y="60" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7.5">Sweep BSL</text>
        <!-- NWOG label -->
        <line x1="50" y1="180" x2="680" y2="180" stroke="#C9A84C" stroke-width="1" stroke-dasharray="8,4" opacity="0.4"/>
        <text x="750" y="184" fill="#8B6914" font-family="JetBrains Mono,monospace" font-size="7.5">EQ</text>
      </svg>
    </div>
  </div>

  <div class="lesson-section">
    <h3>3.3 — Types de Liquidité Détaillés</h3>
    <table class="lesson-table">
      <thead><tr><th>Type</th><th>Localisation</th><th>Signification</th><th>Côté</th></tr></thead>
      <tbody>
        <tr><td><strong>EQH</strong></td><td>2+ hauts alignés au même niveau</td><td>Concentration massive de stops courts au-dessus</td><td><span class="pill green">BSL</span></td></tr>
        <tr><td><strong>EQL</strong></td><td>2+ bas alignés au même niveau</td><td>Concentration massive de stops longs en-dessous</td><td><span class="pill red">SSL</span></td></tr>
        <tr><td><strong>PDH/PDL</strong></td><td>Previous Day High/Low</td><td>Niveaux de liquidité quotidiens clés</td><td>Les deux</td></tr>
        <tr><td><strong>PWH/PWL</strong></td><td>Previous Week High/Low</td><td>Objectifs hebdomadaires institutionnels</td><td>Les deux</td></tr>
        <tr><td><strong>PMH/PML</strong></td><td>Previous Month High/Low</td><td>Cibles mensuelles pour grands fonds</td><td>Les deux</td></tr>
        <tr><td><strong>Asian High/Low</strong></td><td>Hauts/bas de la session asiatique</td><td>Range à sweeper par London ou NY</td><td>Les deux</td></tr>
        <tr><td><strong>Trendline Liquidity</strong></td><td>Sous/sur une trendline visible</td><td>Stops accumulés sous/sur la ligne</td><td>SSL ou BSL</td></tr>
        <tr><td><strong>Round Numbers</strong></td><td>1.2000, 1.2500, 2000 sur XAU</td><td>Niveaux psychologiques — stops naïfs du retail</td><td>Les deux</td></tr>
      </tbody>
    </table>
  </div>

  <div class="lesson-section">
    <h3>3.4 — Liquidity Sweep : L'Entrée SMC Parfaite</h3>
    <p>Le <strong>Liquidity Sweep</strong> (ou Stop Hunt) est le mouvement par lequel le marché dépasse brièvement une zone de liquidité pour déclencher les stops avant de repartir dans la vraie direction. C'est l'entrée de référence du trader SMC.</p>
    <div class="chart-container">
      <div class="chart-label">ANATOMIE D'UN LIQUIDITY SWEEP — ENTRÉE SMC</div>
      <svg viewBox="0 0 800 230" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Support zone (SSL) -->
        <rect x="30" y="175" width="740" height="15" fill="rgba(192,57,43,0.12)" stroke="#C0392B" stroke-width="1" rx="1"/>
        <text x="10" y="186" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="8">SSL</text>
        <!-- Pre-sweep price -->
        <polyline points="40,150 80,140 110,148 150,130 180,142 210,120 240,132 260,115" fill="none" stroke="#888" stroke-width="1.5"/>
        <!-- Sweep wick -->
        <line x1="280" y1="115" x2="280" y2="192" stroke="#E53935" stroke-width="2.5"/>
        <rect x="272" y="145" width="16" height="40" fill="#E53935" rx="1" opacity="0.8"/>
        <text x="300" y="200" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="8.5" font-weight="bold">← SWEEP (Stop Hunt)</text>
        <!-- Entry candle -->
        <rect x="310" y="90" width="18" height="60" fill="#27AE60" rx="1"/>
        <line x1="319" y1="78" x2="319" y2="152" stroke="#27AE60" stroke-width="2"/>
        <text x="319" y="72" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle" font-weight="bold">ENTRÉE</text>
        <!-- SL zone -->
        <rect x="308" y="176" width="200" height="12" fill="rgba(201,168,76,0.1)" stroke="#8B6914" stroke-width="1" stroke-dasharray="3,2" rx="1"/>
        <text x="310" y="203" fill="#8B6914" font-family="JetBrains Mono,monospace" font-size="7.5">SL sous le sweep</text>
        <!-- Continuation -->
        <polyline points="328,90 360,75 395,60 430,50 465,40 500,32 535,25 570,18 605,12 640,16 675,10" fill="none" stroke="#27AE60" stroke-width="2.5"/>
        <!-- TP levels -->
        <line x1="328" y1="120" x2="675" y2="120" stroke="#C9A84C" stroke-width="1" stroke-dasharray="5,3" opacity="0.5"/>
        <text x="685" y="124" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="7.5">TP1</text>
        <line x1="328" y1="80" x2="675" y2="80" stroke="#C9A84C" stroke-width="1" stroke-dasharray="5,3" opacity="0.4"/>
        <text x="685" y="84" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="7.5">TP2</text>
        <line x1="328" y1="50" x2="675" y2="50" stroke="#C9A84C" stroke-width="1" stroke-dasharray="5,3" opacity="0.3"/>
        <text x="685" y="54" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="7.5">TP3</text>
      </svg>
    </div>
    <div class="steps">
      <div class="step"><div class="step-num">1</div><div class="step-content"><h5>Identifier la zone SSL (Sell-Side Liquidity)</h5><p>Equal Lows, Previous Day Low, support visible avec accumulation de stops en-dessous.</p></div></div>
      <div class="step"><div class="step-num">2</div><div class="step-content"><h5>Observer le Sweep</h5><p>Le prix dépasse brièvement la zone et revient immédiatement. La bougie sweep a souvent une longue mèche inférieure.</p></div></div>
      <div class="step"><div class="step-num">3</div><div class="step-content"><h5>Attendre la bougie de confirmation</h5><p>Bougie haussière forte (engulfing ou forte impulsion) qui clôt au-dessus de la zone SSL. C'est le signal d'entrée.</p></div></div>
      <div class="step"><div class="step-num">4</div><div class="step-content"><h5>Placer SL et TP</h5><p>SL sous le bas du sweep + marge. TP1 = prochain POI/OB. TP2 = BSL suivante. TP3 = objectif HTF.</p></div></div>
    </div>
  </div>

  <div class="lesson-section">
    <h3>3.5 — Liquidity Void & Imbalance</h3>
    <div class="def-grid">
      <div class="def-card" style="border-left:3px solid #E67E22;">
        <div class="def-term" style="color:#FFA726;">Liquidity Void</div>
        <div class="def-body">Zone de prix traversée si rapidement qu'aucun ordre n'a pu se remplir. Le marché est "forcé" d'y revenir pour permettre les transactions manquantes. Similaire au FVG ICT.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #9C27B0;">
        <div class="def-term" style="color:#CE93D8;">Imbalance</div>
        <div class="def-body">Déséquilibre entre acheteurs et vendeurs créant un vide de liquidité. Se visualise comme un espace entre les mèches de bougies consécutives. Aimant à prix.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #00BCD4;">
        <div class="def-term" style="color:#80DEEA;">SIBI / BISI</div>
        <div class="def-body">Sellside Imbalance Buyside Inefficiency / Buyside Imbalance Sellside Inefficiency. Types d'imbalances directionnels utilisés pour les cibles TP.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #F44336;">
        <div class="def-term" style="color:#EF9A9A;">Void Filling Rule</div>
        <div class="def-body">Les Liquidity Voids se comblent toujours — soit partiellement (50%) soit totalement. Utilisez-les comme cibles TP2 et TP3 sur vos trades.</div>
      </div>
    </div>
  </div>

</div>
</div>

<!-- ═══════════ MODULE 04 — ZONES ═══════════ -->
<div id="page-zones" class="module-page">
<a class="back-btn" onclick="showHome();return false;" href="#">← Retour au Programme</a>
<div class="content-hero">
  <div class="module-badge">Module 04 · POI & Zones</div>
  <h2>Zones & <span class="gold">Points d'Intérêt</span></h2>
  <p>Order Blocks, FVG, Demand/Supply Zones, Breaker Blocks — les zones de décision institutionnelle à maîtriser.</p>
</div>
<div class="lesson-wrap">

  <div class="lesson-section">
    <h3>4.1 — POI : Points of Interest</h3>
    <p>Un <strong>Point of Interest (POI)</strong> est toute zone sur un graphique où des ordres institutionnels ont été placés et pourraient encore être actifs. Ce sont les zones où le prix est le plus susceptible de réagir. Tout le trading SMC tourne autour de l'identification des POI.</p>
    <div class="chart-container">
      <div class="chart-label">HIÉRARCHIE DES POI SMC</div>
      <svg viewBox="0 0 750 200" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <defs>
          <linearGradient id="poiGrad" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#C9A84C" stop-opacity="0.3"/>
            <stop offset="100%" stop-color="#C9A84C" stop-opacity="0.05"/>
          </linearGradient>
        </defs>
        <!-- POI rows -->
        <rect x="20" y="20" width="710" height="28" fill="rgba(201,168,76,0.2)" stroke="#C9A84C" stroke-width="1.5" rx="2"/>
        <text x="375" y="38" fill="#C9A84C" font-family="Cinzel,serif" font-size="11" text-anchor="middle" font-weight="700">★ ORDRE 1 — Order Block HTF (Weekly/Daily H4)</text>
        <rect x="20" y="54" width="710" height="28" fill="rgba(201,168,76,0.14)" stroke="#C9A84C" stroke-width="1.2" rx="2"/>
        <text x="375" y="72" fill="#E8C96A" font-family="Cinzel,serif" font-size="10.5" text-anchor="middle" font-weight="700">ORDRE 2 — Fair Value Gap (FVG) HTF</text>
        <rect x="20" y="88" width="710" height="26" fill="rgba(201,168,76,0.1)" stroke="#8B6914" stroke-width="1.2" rx="2"/>
        <text x="375" y="105" fill="#C9A84C" font-family="Cinzel,serif" font-size="10" text-anchor="middle">ORDRE 3 — Demand / Supply Zone HTF</text>
        <rect x="20" y="120" width="710" height="26" fill="rgba(201,168,76,0.07)" stroke="#8B6914" stroke-width="1" rx="2"/>
        <text x="375" y="137" fill="#C9A84C" font-family="Cinzel,serif" font-size="10" text-anchor="middle">ORDRE 4 — Breaker Block / Mitigation Block</text>
        <rect x="20" y="152" width="710" height="26" fill="rgba(201,168,76,0.04)" stroke="#5c4700" stroke-width="1" rx="2"/>
        <text x="375" y="169" fill="#8B6914" font-family="Cinzel,serif" font-size="10" text-anchor="middle">ORDRE 5 — Order Block LTF (H1/M15) seul</text>
        <text x="375" y="195" fill="#444" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Plus on est haut dans la hiérarchie = plus le POI est fiable = plus grand RR possible</text>
      </svg>
    </div>
  </div>

  <div class="lesson-section">
    <h3>4.2 — Order Block (OB) SMC Détaillé</h3>
    <p>L'Order Block en SMC est défini comme la <strong>dernière bougie contrariante</strong> avant un mouvement institutionnel fort qui crée un BOS. Il représente une zone où des ordres institutionnels massifs non exécutés sont encore actifs.</p>

    <div class="two-col">
      <div>
        <h4>OB Haussier (Bullish OB)</h4>
        <div class="chart-container">
          <div class="chart-label">BULLISH ORDER BLOCK</div>
          <svg viewBox="0 0 340 180" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
            <!-- OB Zone -->
            <rect x="100" y="90" width="38" height="45" fill="rgba(39,174,96,0.15)" stroke="#27AE60" stroke-width="2" stroke-dasharray="3,2" rx="1"/>
            <text x="119" y="84" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle" font-weight="bold">OB ZONE</text>
            <!-- Last bearish candle = OB -->
            <rect x="105" y="92" width="16" height="40" fill="#E53935" rx="1"/>
            <line x1="113" y1="80" x2="113" y2="136" stroke="#E53935" stroke-width="1.5"/>
            <text x="113" y="152" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">← OB Candle</text>
            <!-- Big move up BOS -->
            <rect x="150" y="50" width="14" height="52" fill="#27AE60" rx="1"/>
            <rect x="175" y="38" width="14" height="58" fill="#27AE60" rx="1"/>
            <rect x="200" y="25" width="14" height="60" fill="#27AE60" rx="1"/>
            <text x="190" y="18" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7.5">BOS ↑</text>
            <!-- Return to OB -->
            <polyline points="214,25 230,32 250,45 268,68 280,85 295,98 305,107" fill="none" stroke="#888" stroke-width="1.5" stroke-dasharray="4,3"/>
            <text x="265" y="60" fill="#888" font-family="JetBrains Mono,monospace" font-size="7">Retour OB</text>
            <!-- Reaction -->
            <polyline points="305,107 315,82 325,60 335,40" fill="none" stroke="#27AE60" stroke-width="2"/>
            <circle cx="305" cy="107" r="4" fill="none" stroke="#27AE60" stroke-width="2"/>
            <text x="305" y="120" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">ENTRÉE</text>
          </svg>
        </div>
      </div>
      <div>
        <h4>OB Baissier (Bearish OB)</h4>
        <div class="chart-container">
          <div class="chart-label">BEARISH ORDER BLOCK</div>
          <svg viewBox="0 0 340 180" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
            <!-- Pre-move candles down -->
            <rect x="30" y="50" width="14" height="40" fill="#E53935" rx="1"/>
            <rect x="55" y="62" width="14" height="45" fill="#E53935" rx="1"/>
            <!-- OB Zone (last bullish before drop) -->
            <rect x="78" y="40" width="38" height="50" fill="rgba(192,57,43,0.15)" stroke="#C0392B" stroke-width="2" stroke-dasharray="3,2" rx="1"/>
            <text x="97" y="34" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle" font-weight="bold">OB ZONE</text>
            <!-- Last bullish candle = Bearish OB -->
            <rect x="83" y="45" width="16" height="42" fill="#27AE60" rx="1"/>
            <line x1="91" y1="32" x2="91" y2="90" stroke="#27AE60" stroke-width="1.5"/>
            <text x="91" y="102" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">← OB Candle</text>
            <!-- Big move down BOS -->
            <rect x="128" y="80" width="14" height="50" fill="#E53935" rx="1"/>
            <rect x="153" y="98" width="14" height="55" fill="#E53935" rx="1"/>
            <rect x="178" y="115" width="14" height="58" fill="#E53935" rx="1"/>
            <text x="168" y="180" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7.5">BOS ↓</text>
            <!-- Return to OB -->
            <polyline points="192,115 208,100 228,80 248,65 265,55 280,48 295,44" fill="none" stroke="#888" stroke-width="1.5" stroke-dasharray="4,3"/>
            <text x="248" y="42" fill="#888" font-family="JetBrains Mono,monospace" font-size="7">Retour OB</text>
            <!-- Reaction down -->
            <polyline points="295,44 305,65 315,88 325,112 335,138" fill="none" stroke="#E53935" stroke-width="2"/>
            <circle cx="295" cy="44" r="4" fill="none" stroke="#E53935" stroke-width="2"/>
            <text x="295" y="35" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">VENTE</text>
          </svg>
        </div>
      </div>
    </div>
  </div>

  <div class="lesson-section">
    <h3>4.3 — Demand & Supply Zones SMC</h3>
    <p>Les zones <strong>Demand</strong> (demande) et <strong>Supply</strong> (offre) sont des zones plus larges que les Order Blocks où une concentration de transactions institutionnelles a eu lieu. Elles représentent des déséquilibres entre acheteurs et vendeurs.</p>
    <div class="chart-container">
      <div class="chart-label">SUPPLY & DEMAND — ZONE FORMATION</div>
      <svg viewBox="0 0 800 230" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Demand zone -->
        <rect x="60" y="155" width="680" height="35" fill="rgba(39,174,96,0.12)" stroke="#27AE60" stroke-width="1.5" rx="2"/>
        <text x="400" y="168" fill="#66BB6A" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">DEMAND ZONE (Zone d'Achat Institutionnel)</text>
        <text x="400" y="181" fill="#2d7a40" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Base · Leg up origine · Drop-Base-Rally</text>
        <!-- Supply zone -->
        <rect x="60" y="30" width="680" height="35" fill="rgba(192,57,43,0.12)" stroke="#C0392B" stroke-width="1.5" rx="2"/>
        <text x="400" y="43" fill="#EF9A9A" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">SUPPLY ZONE (Zone de Vente Institutionnel)</text>
        <text x="400" y="56" fill="#7a2020" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Cap · Leg down origine · Rally-Base-Drop</text>
        <!-- Price bouncing between zones -->
        <polyline points="80,155 130,120 160,135 200,100 240,115 280,80 320,95 360,68 400,82 440,65 480,78 510,55 550,70 580,50 610,62 640,45" 
          fill="none" stroke="#C9A84C" stroke-width="2"/>
        <!-- Bounce arrows from demand -->
        <path d="M 130 155 L 130 130" fill="none" stroke="#27AE60" stroke-width="2" marker-end="url(#arrowG2)"/>
        <path d="M 280 155 L 280 95" fill="none" stroke="#27AE60" stroke-width="2" marker-end="url(#arrowG2)"/>
        <!-- Rejection from supply -->
        <path d="M 360 65 L 360 90" fill="none" stroke="#C0392B" stroke-width="2"/>
        <polygon points="356,90 360,100 364,90" fill="#C0392B"/>
        <path d="M 510 55 L 510 80" fill="none" stroke="#C0392B" stroke-width="2"/>
        <polygon points="506,80 510,90 514,80" fill="#C0392B"/>
      </svg>
    </div>
    <div class="def-grid">
      <div class="def-card" style="border-left:3px solid #27AE60;">
        <div class="def-term" style="color:#66BB6A;">Drop-Base-Rally (DBR)</div>
        <div class="def-body">Le prix chute, consolide (base = zone de demande), puis rally fortement. La base = zone de demande à trader au retour.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #C0392B;">
        <div class="def-term" style="color:#EF9A9A;">Rally-Base-Drop (RBD)</div>
        <div class="def-body">Le prix monte, consolide (base = zone d'offre), puis chute fortement. La base = zone d'offre à trader au retour.</div>
      </div>
      <div class="def-card" style="border-left:3px solid var(--gold);">
        <div class="def-term">Rally-Base-Rally (RBR)</div>
        <div class="def-body">Consolidation dans une tendance haussière. La base devient une zone de demande (continuation). Plus faible qu'un DBR.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #888;">
        <div class="def-term" style="color:#aaa;">Drop-Base-Drop (DBD)</div>
        <div class="def-body">Consolidation dans une tendance baissière. La base devient une zone d'offre (continuation). Plus faible qu'un RBD.</div>
      </div>
    </div>
  </div>

  <div class="lesson-section">
    <h3>4.4 — Breaker Block & Mitigation Block</h3>
    <div class="chart-container">
      <div class="chart-label">BREAKER BLOCK — CHANGEMENT DE POLARITÉ</div>
      <svg viewBox="0 0 800 210" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Phase 1: bullish, OB respected -->
        <rect x="80" y="130" width="50" height="30" fill="rgba(39,174,96,0.15)" stroke="#27AE60" stroke-width="1.5" rx="1"/>
        <text x="105" y="124" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">OB Haussier</text>
        <polyline points="30,170 70,145 90,155 110,130 130,140 160,105 185,118 210,85 240,100 270,68 300,82 330,55" fill="none" stroke="#27AE60" stroke-width="2"/>
        <!-- OB broken = becomes breaker (bearish) -->
        <rect x="80" y="130" width="50" height="30" fill="rgba(192,57,43,0.15)" stroke="#C0392B" stroke-width="2" stroke-dasharray="4,2" rx="1"/>
        <text x="105" y="170" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">→ BREAKER BLOCK</text>
        <!-- Price reversal -->
        <polyline points="330,55 360,45 380,50 400,38 420,44 440,32 460,48 480,65 500,80 520,100 540,115 560,132 575,148" fill="none" stroke="#E53935" stroke-width="2.5"/>
        <text x="460" y="28" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="9" font-weight="bold">CHoCH → Retournement</text>
        <!-- Return to breaker -->
        <polyline points="575,148 600,140 620,145 640,135 660,140 680,130" fill="none" stroke="#888" stroke-width="1.5" stroke-dasharray="4,3"/>
        <text x="630" y="122" fill="#888" font-family="JetBrains Mono,monospace" font-size="7.5">Retour Breaker</text>
        <!-- Reaction from breaker -->
        <polyline points="680,130 695,150 710,168 725,185 740,198" fill="none" stroke="#E53935" stroke-width="2.5"/>
        <circle cx="680" cy="130" r="5" fill="none" stroke="#C0392B" stroke-width="2"/>
        <text x="680" y="120" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">VENTE</text>
        <!-- Labels -->
        <text x="400" y="200" fill="#444" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Un OB haussier cassé devient un Breaker Block baissier — la zone change de polarité</text>
      </svg>
    </div>
  </div>

</div>
</div>

<!-- ═══════════ MODULE 05 — INSTITUTIONNEL ═══════════ -->
<div id="page-institutionnel" class="module-page">
<a class="back-btn" onclick="showHome();return false;" href="#">← Retour au Programme</a>
<div class="content-hero">
  <div class="module-badge">Module 05 · Institutionnel</div>
  <h2>Trading <span class="gold">Institutionnel</span></h2>
  <p>Order Flow, COT Report, algorithmes de livraison de prix et manipulation institutionnelle — les secrets des grandes mains.</p>
</div>
<div class="lesson-wrap">

  <div class="lesson-section">
    <h3>5.1 — Order Flow : Lire le Flux des Ordres</h3>
    <p>L'<strong>Order Flow</strong> est la séquence d'ordres qui déplace le prix. En lisant le flux des ordres, on peut anticiper où le prix va avant qu'il n'y arrive. C'est la compétence ultime du trader institutionnel.</p>
    <div class="chart-container">
      <div class="chart-label">ORDER FLOW — LECTURE DU FLUX INSTITUTIONNEL</div>
      <svg viewBox="0 0 800 230" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Boxes representing order flow -->
        <!-- Buy pressure builds -->
        <rect x="30" y="80" width="60" height="120" fill="rgba(39,174,96,0.08)" stroke="#27AE60" stroke-width="1" rx="2"/>
        <text x="60" y="72" fill="#27AE60" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Accumulation</text>
        <text x="60" y="82" fill="#27AE60" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Ordres Achat</text>
        <rect x="35" y="85" width="50" height="12" fill="rgba(39,174,96,0.3)" rx="1"/><text x="60" y="95" fill="#fff" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Buy 500M</text>
        <rect x="35" y="100" width="50" height="12" fill="rgba(39,174,96,0.25)" rx="1"/><text x="60" y="110" fill="#fff" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Buy 320M</text>
        <rect x="35" y="115" width="50" height="12" fill="rgba(39,174,96,0.2)" rx="1"/><text x="60" y="125" fill="#fff" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Buy 180M</text>
        <rect x="35" y="130" width="50" height="12" fill="rgba(39,174,96,0.15)" rx="1"/><text x="60" y="140" fill="#fff" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Buy 90M</text>

        <!-- Arrow -->
        <path d="M 92 140 L 120 140" fill="none" stroke="#C9A84C" stroke-width="2" marker-end="url(#arrowG2)"/>

        <!-- Price impact -->
        <rect x="122" y="60" width="180" height="160" fill="rgba(201,168,76,0.04)" stroke="#8B6914" stroke-width="1" rx="2"/>
        <text x="212" y="54" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">Impact sur le Prix</text>
        <polyline points="130,200 150,185 170,170 190,152 210,135 230,115 250,95 270,78 290,65" fill="none" stroke="#C9A84C" stroke-width="2.5"/>
        <text x="212" y="228" fill="#888" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Pression acheteuse → Prix monte</text>

        <!-- Arrow -->
        <path d="M 305 140 L 335 140" fill="none" stroke="#C9A84C" stroke-width="2" marker-end="url(#arrowG2)"/>

        <!-- Distribution sell orders -->
        <rect x="337" y="80" width="60" height="120" fill="rgba(192,57,43,0.08)" stroke="#C0392B" stroke-width="1" rx="2"/>
        <text x="367" y="72" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Distribution</text>
        <text x="367" y="82" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Ordres Vente</text>
        <rect x="342" y="85" width="50" height="12" fill="rgba(192,57,43,0.3)" rx="1"/><text x="367" y="95" fill="#fff" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Sell 600M</text>
        <rect x="342" y="100" width="50" height="12" fill="rgba(192,57,43,0.25)" rx="1"/><text x="367" y="110" fill="#fff" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Sell 400M</text>
        <rect x="342" y="115" width="50" height="12" fill="rgba(192,57,43,0.2)" rx="1"/><text x="367" y="125" fill="#fff" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Sell 220M</text>

        <!-- Resulting bearish move -->
        <rect x="430" y="60" width="180" height="160" fill="rgba(192,57,43,0.04)" stroke="#6E1A1A" stroke-width="1" rx="2"/>
        <text x="520" y="54" fill="#EF9A9A" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">Impact sur le Prix</text>
        <polyline points="438,65 458,80 478,98 498,118 518,135 538,152 558,168 578,182 598,195" fill="none" stroke="#E53935" stroke-width="2.5"/>
        <text x="520" y="228" fill="#888" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">Pression vendeuse → Prix baisse</text>
        <path d="M 398 140 L 428 140" fill="none" stroke="#C9A84C" stroke-width="2" marker-end="url(#arrowG2)"/>
      </svg>
    </div>
  </div>

  <div class="lesson-section">
    <h3>5.2 — Le COT Report : Radiographie des Institutions</h3>
    <p>Le <strong>Commitment of Traders (COT) Report</strong> est publié chaque vendredi par la CFTC. Il révèle le positionnement des grands acteurs sur les marchés futures — un outil rare d'insight institutionnel.</p>
    <table class="lesson-table">
      <thead><tr><th>Catégorie</th><th>Qui</th><th>Signification</th><th>Comment l'utiliser</th></tr></thead>
      <tbody>
        <tr>
          <td><span class="pill green">Commercial</span></td>
          <td>Producteurs, entreprises (hedgers)</td>
          <td>Utilisent les marchés futures pour se couvrir (hedge) contre la volatilité des prix</td>
          <td>Positions extrêmes = signaux de retournement à long terme</td>
        </tr>
        <tr>
          <td><span class="pill orange">Non-Commercial</span></td>
          <td>Large Speculators (hedge funds, CTA)</td>
          <td>Spéculateurs institutionnels qui suivent les grandes tendances</td>
          <td>Suivre leur direction — ils sont souvent du bon côté en tendance</td>
        </tr>
        <tr>
          <td><span class="pill">Non-Reportable</span></td>
          <td>Small Speculators (retail)</td>
          <td>Petits traders — souvent du mauvais côté aux retournements</td>
          <td>Signal contrarian : positions extrêmes retail = probable retournement</td>
        </tr>
      </tbody>
    </table>
    <div class="callout info">
      <div class="callout-title">📊 Où Trouver le COT Report</div>
      <p>Site officiel : <strong>cftc.gov</strong> — publié tous les vendredis à 15h30 EST avec un décalage de 3 jours. Pour une analyse visuelle : <strong>barchart.com</strong>, <strong>cotbase.com</strong>, <strong>cotpricecharts.com</strong>. Cherchez les positions "Net" Non-Commercial pour le biais directionnel.</p>
    </div>
  </div>

  <div class="lesson-section">
    <h3>5.3 — IPDA : Algorithme de Livraison de Prix</h3>
    <p>L'<strong>Interbank Price Delivery Algorithm (IPDA)</strong> est le concept ICT/SMC selon lequel le prix est livré algorithmiquement par les banques. L'algorithme cherche systématiquement la liquidité dans un rayon temporel défini.</p>
    <div class="chart-container">
      <div class="chart-label">IPDA — FENÊTRES TEMPORELLES DE RECHERCHE DE LIQUIDITÉ</div>
      <svg viewBox="0 0 800 180" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Timeline -->
        <line x1="30" y1="90" x2="770" y2="90" stroke="#2A2A2A" stroke-width="2"/>
        <!-- Today marker -->
        <line x1="400" y1="20" x2="400" y2="160" stroke="#C9A84C" stroke-width="2" stroke-dasharray="5,3"/>
        <text x="400" y="15" fill="#C9A84C" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">AUJOURD'HUI</text>
        <!-- 20-day lookback -->
        <rect x="160" y="70" width="240" height="40" fill="rgba(41,128,185,0.1)" stroke="#2980B9" stroke-width="1.5" rx="2"/>
        <text x="280" y="86" fill="#64B5F6" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">20 JOURS</text>
        <text x="280" y="102" fill="#64B5F6" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Lookback court terme</text>
        <!-- 40-day lookback -->
        <rect x="40" y="60" width="360" height="60" fill="rgba(201,168,76,0.06)" stroke="#8B6914" stroke-width="1" rx="2"/>
        <text x="220" y="55" fill="#8B6914" font-family="JetBrains Mono,monospace" font-size="8">40 jours — Moyen terme</text>
        <!-- 60-day lookback -->
        <line x1="30" y1="55" x2="400" y2="55" stroke="#444" stroke-width="1" stroke-dasharray="3,3"/>
        <text x="215" y="50" fill="#444" font-family="JetBrains Mono,monospace" font-size="7.5">60 jours — Long terme</text>
        <!-- Future projections -->
        <rect x="400" y="70" width="160" height="40" fill="rgba(39,174,96,0.1)" stroke="#27AE60" stroke-width="1.5" rx="2"/>
        <text x="480" y="86" fill="#66BB6A" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">20 JOURS</text>
        <text x="480" y="102" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">Projection cibles</text>
        <rect x="400" y="60" width="320" height="60" fill="rgba(39,174,96,0.04)" stroke="#1A4E1A" stroke-width="1" rx="2"/>
        <text x="560" y="55" fill="#1A4E1A" font-family="JetBrains Mono,monospace" font-size="8">40 jours — Cibles futures</text>
        <!-- Labels on timeline -->
        <text x="40" y="110" fill="#444" font-family="JetBrains Mono,monospace" font-size="7.5">J-60</text>
        <text x="160" y="110" fill="#444" font-family="JetBrains Mono,monospace" font-size="7.5">J-20</text>
        <text x="560" y="110" fill="#444" font-family="JetBrains Mono,monospace" font-size="7.5">J+20</text>
        <text x="720" y="110" fill="#444" font-family="JetBrains Mono,monospace" font-size="7.5">J+40</text>
        <text x="400" y="168" fill="#444" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle">L'IPDA recherche la liquidité dans les 20/40/60 derniers jours et projette les cibles futures</text>
      </svg>
    </div>
  </div>

  <div class="lesson-section">
    <h3>5.4 — Les 3 Grandes Manipulations Institutionnelles</h3>
    <div class="def-grid">
      <div class="def-card" style="border-left:3px solid #E67E22;">
        <div class="def-term" style="color:#FFA726;">1. Stop Hunt / Liquidity Grab</div>
        <div class="def-body">Mouvement intentionnel au-delà d'un niveau clé pour déclencher les stops du retail, récupérer leur liquidité, puis repartir dans la vraie direction. Le schéma le plus courant.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #9C27B0;">
        <div class="def-term" style="color:#CE93D8;">2. Fakeout / Fake Breakout</div>
        <div class="def-body">Cassure d'un support/résistance qui attire le retail dans un breakout. Les institutions absorbent ces ordres et font revenir le prix dans l'intervalle initial. Très courant sur les consolidations.</div>
      </div>
      <div class="def-card" style="border-left:3px solid var(--danger);">
        <div class="def-term" style="color:#EF9A9A;">3. Media/News Manipulation</div>
        <div class="def-body">Les annonces économiques servent souvent à masquer ou accélérer les mouvements institutionnels planifiés. La réaction initiale aux news est souvent fausse — la "vrai" direction vient après.</div>
      </div>
      <div class="def-card" style="border-left:3px solid #2980B9;">
        <div class="def-term" style="color:#64B5F6;">4. Painting the Tape</div>
        <div class="def-body">Manipulation visible sur le DOM (Depth of Market) où de gros ordres apparaissent et disparaissent pour créer une impression de demande ou d'offre fictive.</div>
      </div>
    </div>
  </div>

</div>
</div>

<!-- ═══════════ MODULE 06 — CONFLUENCE ═══════════ -->
<div id="page-confluence" class="module-page">
<a class="back-btn" onclick="showHome();return false;" href="#">← Retour au Programme</a>
<div class="content-hero">
  <div class="module-badge">Module 06 · Confluence</div>
  <h2>Confluence &amp; <span class="gold">Setups SMC</span></h2>
  <p>Combiner tous les concepts SMC pour des entrées de très haute probabilité — la synthèse de tout ce que vous avez appris.</p>
</div>
<div class="lesson-wrap">

  <div class="lesson-section">
    <h3>6.1 — Le Modèle SMC 5 Éléments</h3>
    <p>Un setup SMC de haute qualité requiert la convergence de <strong>5 éléments</strong>. Plus il y a d'éléments alignés, plus la probabilité de réussite est élevée.</p>
    <div class="chart-container">
      <div class="chart-label">LES 5 ÉLÉMENTS DU SETUP SMC PARFAIT</div>
      <svg viewBox="0 0 700 260" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Pentagon / 5 circles -->
        <circle cx="350" cy="130" r="100" fill="none" stroke="rgba(201,168,76,0.15)" stroke-width="1" stroke-dasharray="4,4"/>
        <!-- Element 1 - top -->
        <circle cx="350" cy="35" r="36" fill="rgba(201,168,76,0.15)" stroke="#C9A84C" stroke-width="2"/>
        <text x="350" y="30" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">STRUCTURE</text>
        <text x="350" y="43" fill="#888" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">HTF Bias</text>
        <!-- Element 2 - top right -->
        <circle cx="448" cy="88" r="36" fill="rgba(39,174,96,0.1)" stroke="#27AE60" stroke-width="2"/>
        <text x="448" y="83" fill="#66BB6A" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">LIQUIDITY</text>
        <text x="448" y="96" fill="#888" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Sweep</text>
        <!-- Element 3 - bottom right -->
        <circle cx="420" cy="195" r="36" fill="rgba(41,128,185,0.1)" stroke="#2980B9" stroke-width="2"/>
        <text x="420" y="190" fill="#64B5F6" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">POI ZONE</text>
        <text x="420" y="203" fill="#888" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">OB/FVG/D.Zone</text>
        <!-- Element 4 - bottom left -->
        <circle cx="280" cy="195" r="36" fill="rgba(230,126,34,0.1)" stroke="#E67E22" stroke-width="2"/>
        <text x="280" y="190" fill="#FFA726" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">CONFIRMATION</text>
        <text x="280" y="203" fill="#888" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">CHoCH LTF</text>
        <!-- Element 5 - top left -->
        <circle cx="252" cy="88" r="36" fill="rgba(156,39,176,0.1)" stroke="#9C27B0" stroke-width="2"/>
        <text x="252" y="83" fill="#CE93D8" font-family="Cinzel,serif" font-size="9" text-anchor="middle" font-weight="700">TIMING</text>
        <text x="252" y="96" fill="#888" font-family="JetBrains Mono,monospace" font-size="7" text-anchor="middle">Kill Zone</text>
        <!-- Center -->
        <circle cx="350" cy="130" r="32" fill="rgba(201,168,76,0.2)" stroke="#C9A84C" stroke-width="2"/>
        <text x="350" y="126" fill="#C9A84C" font-family="Cinzel,serif" font-size="10" text-anchor="middle" font-weight="700">SETUP</text>
        <text x="350" y="140" fill="#C9A84C" font-family="Cinzel,serif" font-size="9" text-anchor="middle">PARFAIT</text>
        <!-- Connecting lines -->
        <line x1="350" y1="70" x2="350" y2="98" stroke="rgba(201,168,76,0.3)" stroke-width="1"/>
        <line x1="413" y1="88" x2="382" y2="108" stroke="rgba(39,174,96,0.3)" stroke-width="1"/>
        <line x1="395" y1="168" x2="375" y2="152" stroke="rgba(41,128,185,0.3)" stroke-width="1"/>
        <line x1="306" y1="168" x2="326" y2="152" stroke="rgba(230,126,34,0.3)" stroke-width="1"/>
        <line x1="287" y1="88" x2="318" y2="108" stroke="rgba(156,39,176,0.3)" stroke-width="1"/>
      </svg>
    </div>

    <table class="lesson-table">
      <thead><tr><th>Élément</th><th>Outil/Concept</th><th>Timeframe</th><th>Rôle</th></tr></thead>
      <tbody>
        <tr><td><span class="pill">1. Structure</span></td><td>HTF Bias · BOS · CHoCH</td><td>Daily / H4</td><td>Définir la direction macro. On ne trade QUE dans cette direction.</td></tr>
        <tr><td><span class="pill green">2. Liquidity</span></td><td>SSL/BSL · Sweep · EQL/EQH</td><td>H4 / H1</td><td>Confirmer que la liquidité a été récupérée avant l'entrée.</td></tr>
        <tr><td><span class="pill blue">3. POI Zone</span></td><td>OB · FVG · D/S Zone</td><td>H1 / M15</td><td>Identifier la zone précise où entrer (POI de haute qualité).</td></tr>
        <tr><td><span class="pill orange">4. Confirmation</span></td><td>CHoCH LTF · Engulf · BOS</td><td>M15 / M5</td><td>Confirmer que le prix réagit dans la zone avant d'entrer.</td></tr>
        <tr><td><span class="pill" style="border-color:#6E2080;color:#CE93D8;">5. Timing</span></td><td>Kill Zones · Session</td><td>Heure du jour</td><td>Trader uniquement pendant les kill zones actives.</td></tr>
      </tbody>
    </table>
  </div>

  <div class="lesson-section">
    <h3>6.2 — Setup Type SMC : Exemple Complet</h3>
    <div class="chart-container">
      <div class="chart-label">SETUP SMC COMPLET — DE L'ANALYSE À L'ENTRÉE</div>
      <svg viewBox="0 0 800 260" xmlns="http://www.w3.org/2000/svg" style="width:100%;">
        <!-- Daily structure context area -->
        <rect x="10" y="10" width="790" height="240" fill="rgba(201,168,76,0.02)" rx="3"/>
        <!-- HTF bias arrow -->
        <text x="30" y="28" fill="#8B6914" font-family="JetBrains Mono,monospace" font-size="8">DAILY BIAIS ↑</text>
        <!-- OB zone HTF -->
        <rect x="10" y="145" width="790" height="30" fill="rgba(39,174,96,0.08)" stroke="#27AE60" stroke-width="1" stroke-dasharray="4,3"/>
        <text x="15" y="158" fill="#27AE60" font-family="JetBrains Mono,monospace" font-size="8">H4 OB</text>
        <text x="15" y="169" fill="#27AE60" font-family="JetBrains Mono,monospace" font-size="7">Zone d'achat</text>
        <!-- SSL below -->
        <rect x="10" y="200" width="790" height="12" fill="rgba(192,57,43,0.08)" stroke="#C0392B" stroke-width="1" stroke-dasharray="3,2"/>
        <text x="15" y="210" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7">SSL</text>
        <!-- Price action -->
        <!-- Previous high structure -->
        <polyline points="30,120 60,110 80,118 110,95 135,105 160,80 185,90 210,65 235,75 260,55 285,65" fill="none" stroke="#888" stroke-width="1.5" stroke-dasharray="4,3"/>
        <!-- Drop to sweep SSL -->
        <polyline points="285,65 295,80 305,100 315,120 325,140 335,155 340,168 338,175 330,170 320,158 315,150 310,145 318,115 335,90 360,70 385,55 410,42 440,32 470,22 500,15" fill="none" stroke="#C9A84C" stroke-width="2.5"/>
        <!-- SSL sweep point -->
        <circle cx="340" cy="175" r="7" fill="none" stroke="#E53935" stroke-width="2"/>
        <text x="340" y="195" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle" font-weight="bold">1. SWEEP SSL</text>
        <!-- OB reaction -->
        <circle cx="315" cy="147" r="6" fill="none" stroke="#27AE60" stroke-width="2"/>
        <text x="290" y="140" fill="#66BB6A" font-family="JetBrains Mono,monospace" font-size="7.5">2. OB Touch</text>
        <!-- CHoCH -->
        <circle cx="360" cy="70" r="6" fill="none" stroke="#C9A84C" stroke-width="2"/>
        <text x="360" y="62" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="7.5" text-anchor="middle">3. CHoCH ↑</text>
        <!-- Entry -->
        <circle cx="410" cy="42" r="6" fill="#C9A84C"/>
        <text x="410" y="34" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="8" text-anchor="middle" font-weight="bold">4. ENTRÉE</text>
        <!-- SL -->
        <line x1="350" y1="190" x2="500" y2="190" stroke="#C0392B" stroke-width="1" stroke-dasharray="4,3"/>
        <text x="505" y="194" fill="#E57373" font-family="JetBrains Mono,monospace" font-size="7.5">SL</text>
        <!-- TP levels -->
        <line x1="410" y1="55" x2="800" y2="55" stroke="#C9A84C" stroke-width="1" stroke-dasharray="4,3" opacity="0.5"/>
        <text x="760" y="50" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="7.5">TP1</text>
        <line x1="410" y1="25" x2="800" y2="25" stroke="#C9A84C" stroke-width="1" stroke-dasharray="4,3" opacity="0.35"/>
        <text x="760" y="20" fill="#C9A84C" font-family="JetBrains Mono,monospace" font-size="7.5">TP2</text>
      </svg>
    </div>
    <div class="callout success">
      <div class="callout-title">✅ Checklist du Setup SMC — LYL-FX</div>
      <p>☑ Biais HTF défini (Daily/H4) → ☑ Zone de liquidité identifiée (SSL/BSL) → ☑ Sweep de liquidité observé → ☑ POI de qualité touché (OB/FVG) → ☑ CHoCH sur LTF (M15/H1) → ☑ Kill Zone active → ☑ RR ≥ 1:2 → <strong>ENTRÉE</strong></p>
    </div>
  </div>

</div>
</div>

<!-- ═══════════ MODULE 07 — RISK ═══════════ -->
<div id="page-risk" class="module-page">
<a class="back-btn" onclick="showHome();return false;" href="#">← Retour au Programme</a>
<div class="content-hero">
  <div class="module-badge">Module 07 · Risk &amp; Psychologie</div>
  <h2>Risk Management &amp; <span class="gold">Psychologie</span></h2>
  <p>Les fondations invisibles du succès — sans gestion du risque et maîtrise émotionnelle, aucun système ne tient.</p>
</div>
<div class="lesson-wrap">

  <div class="lesson-section">
    <h3>7.1 — Position Sizing Institutionnel</h3>
    <p>Le <strong>position sizing</strong> est la compétence numéro 1 des traders professionnels. Un mauvais sizing peut ruiner un excellent système. Voici la formule institutionnelle.</p>
    <div class="highlight-box">
      <h4>Formule de Calcul du Lot Size</h4>
      <p><strong>Lot Size = (Capital × % Risque) ÷ (SL en pips × Valeur du pip)</strong><br><br>
      Exemple : Capital = 10 000$ · Risque = 1% = 100$ · SL = 50 pips · Valeur pip EUR/USD (1 lot) = 10$<br>
      → Lot Size = 100 ÷ (50 × 10) = 100 ÷ 500 = <strong>0.2 lot</strong></p>
    </div>
    <div class="def-grid">
      <div class="def-card" style="border-left:3px solid var(--danger);">
        <div class="def-term" style="color:#EF9A9A;">Règle Absolue des 1%</div>
        <div class="def-body">Jamais plus de 1% du capital par trade. Avec une série de 10 pertes consécutives, vous perdez 10% seulement. Avec 2%, déjà 20%. La règle des 1% est intouchable.</div>
      </div>
      <div class="def-card" style="border-left:3px solid var(--success);">
        <div class="def-term" style="color:#66BB6A;">R:R Minimum 1:2</div>
        <div class="def-body">Avec un R:R de 1:2 et seulement 40% de winrate, vous êtes rentable. Avec 50% de winrate et 1:2, vous construisez une fortune au fil du temps.</div>
      </div>
      <div class="def-card">
        <div class="def-term">Drawdown Maximum</div>
        <div class="def-body">5% journalier · 10% hebdomadaire · 20% mensuel. Au-delà de ces limites : pause totale, analyse, révision du plan. Jamais de revenge trading.</div>
      </div>
      <div class="def-card">
        <div class="def-term">Corrélation des Trades</div>
        <div class="def-body">Evitez d'avoir simultanément EUR/USD long et GBP/USD long — c'est exposer 2% à la même direction USD. Comptabilisez les corrélations dans votre risque total.</div>
      </div>
    </div>
  </div>

  <div class="lesson-section">
    <h3>7.2 — Le Journal de Trading SMC Avancé</h3>
    <table class="lesson-table">
      <thead><tr><th>Champ</th><th>Ce qu'il faut renseigner</th></tr></thead>
      <tbody>
        <tr><td>Date + Heure + Session</td><td>London Open · NY Open · etc.</td></tr>
        <tr><td>Actif + Direction</td><td>XAU/USD Long · EUR/USD Short</td></tr>
        <tr><td>Biais HTF</td><td>Daily/H4 — Haussier / Baissier</td></tr>
        <tr><td>Liquidité sweepée</td><td>SSL / BSL / EQL / EQH / PDL</td></tr>
        <tr><td>POI utilisé</td><td>OB H4 / FVG H1 / Demand Zone Daily</td></tr>
        <tr><td>Confirmation LTF</td><td>CHoCH M15 · BOS M5 · Engulfing</td></tr>
        <tr><td>Entry / SL / TP1 / TP2 / TP3</td><td>Prix précis de chaque niveau</td></tr>
        <tr><td>Résultat (R)</td><td>+2.5R · -1R · Breakeven + commission</td></tr>
        <tr><td>Respect du plan ?</td><td>Oui / Non + raison si non</td></tr>
        <tr><td>Screenshot avant + après</td><td>Obligatoire — analyse post-trade</td></tr>
        <tr><td>Leçon apprise</td><td>1 leçon concrète par trade perdant</td></tr>
      </tbody>
    </table>
  </div>

  <div class="lesson-section">
    <h3>7.3 — Psychologie du Trader SMC Professionnel</h3>
    <div class="quote-block">
      <p>"Trade what you see, not what you think. The market does not care about your opinion — it only cares about liquidity."</p>
      <cite>— Principe du Trading SMC</cite>
    </div>
    <div class="two-col">
      <div>
        <h4 style="color:var(--danger);margin-bottom:.8rem;">❌ Les 6 Erreurs Fatales</h4>
        <div class="callout danger">
          <div class="callout-title">🚫 À Éviter Absolument</div>
          <ul>
            <li>FOMO — entrer en retard par peur de rater</li>
            <li>Revenge Trading — doubler après perte</li>
            <li>Moving Stop Loss — changer le SL en cours de trade</li>
            <li>Overtrading — chercher des trades là où il n'y en a pas</li>
            <li>Surconfiance — augmenter le risque après une série gagnante</li>
            <li>Ignorer le biais HTF — trader contre la structure macro</li>
          </ul>
        </div>
      </div>
      <div>
        <h4 style="color:var(--success);margin-bottom:.8rem;">✅ Les 6 Piliers du Succès</h4>
        <div class="callout success">
          <div class="callout-title">💎 Habitudes des Traders Professionnels</div>
          <ul>
            <li>Patience absolue — attendre le setup 5 éléments</li>
            <li>Journal quotidien — analyse froide de chaque trade</li>
            <li>Backtesting mensuel — valider les setups en données passées</li>
            <li>Règle des 1% — non négociable, jamais</li>
            <li>Détachement émotionnel — un trade = une probabilité</li>
            <li>Révision hebdomadaire — analyse des erreurs systémiques</li>
          </ul>
        </div>
      </div>
    </div>
  </div>

  <div class="lesson-section">
    <h3>7.4 — Plan de Trading SMC — Template LYL-FX</h3>
    <div class="highlight-box">
      <h4>Structure du Plan de Trading LYL-FX</h4>
      <p>
        <strong>1. Analyse Pré-Session (veille, 20h-22h) :</strong> Analyser Daily + H4 · Identifier biais + zones clés · Définir scenarios A, B, C · Planifier les niveaux d'entrée potentiels<br><br>
        <strong>2. Matin Kill Zone (07h-09h UTC) :</strong> Vérifier si la liquidité attendue est chassée · Observer le sweep · Attendre la confirmation LTF avant toute entrée<br><br>
        <strong>3. NY Kill Zone (13h-16h UTC) :</strong> Reprendre l'analyse si London n'a pas livré de setup · Réajuster selon le nouveau contexte · Maximum 2 trades/jour<br><br>
        <strong>4. Fin de session (après 17h UTC) :</strong> Mettre à jour le journal · Analyser les trades pris · Identifier les erreurs · Préparer l'analyse du lendemain
      </p>
    </div>
    <div class="callout">
      <div class="callout-title">💡 Message Final LYL-FX</div>
      <p>Le trading professionnel n'est pas une course à la richesse rapide — c'est un <strong>business sérieux</strong> qui demande de la rigueur, de la discipline et un apprentissage continu. Le SMC vous donne les outils pour lire le marché comme une institution. C'est à vous d'appliquer ces connaissances avec patience et constance. La profitabilité est une conséquence naturelle d'un processus maîtrisé.</p>
    </div>
  </div>

</div>
</div>

<!-- JAVASCRIPT -->
<script>
const pages=['homePage','page-smc','page-structure','page-liquidite','page-zones','page-institutionnel','page-confluence','page-risk'];
function hideAll(){pages.forEach(id=>{const el=document.getElementById(id);if(el){el.style.display='none';el.classList.remove('active');}});}
function showHome(){hideAll();document.getElementById('homePage').style.display='block';window.scrollTo({top:0,behavior:'smooth'});return false;}
function showModule(name){hideAll();const el=document.getElementById('page-'+name);if(el){el.style.display='block';el.classList.add('active');window.scrollTo({top:0,behavior:'smooth'});}return false;}
const observer=new IntersectionObserver((entries)=>{entries.forEach(entry=>{if(entry.isIntersecting){entry.target.style.opacity='1';entry.target.style.transform='translateY(0)';}});},{threshold:0.1});
document.querySelectorAll('.def-card,.module-card,.step,.chart-container,.highlight-box,.callout').forEach(el=>{el.style.opacity='0';el.style.transform='translateY(14px)';el.style.transition='opacity 0.5s ease,transform 0.5s ease';observer.observe(el);});
showHome();
</script>
</body>
</html>