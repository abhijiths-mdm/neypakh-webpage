# NayePankh Foundation — Website Build

A single-file, multi-page website for **NayePankh Foundation**, a UP Govt. registered (12A & 80G) youth-led NGO. Content is grounded in the Foundation's real programs: food relief, Pathshala tutoring, menstrual health kits, winter clothing, and animal welfare.

## How to use this file

1. Copy everything inside the ```html code block below into a new file named `index.html`.
2. Open it in any browser — no build step, no dependencies beyond a Google Fonts CDN link.
3. All three "pages" (Home, About Us, Get Involved) live in this one file and are swapped via JavaScript, so it can be hosted anywhere as a single static file (GitHub Pages, Netlify, etc.).

## What's included

**Multiple pages** (client-side routed, no reload)
- **Home** — hero, animated impact counter, 6 program cards, scrolling credibility ticker, FAQ accordion
- **About Us** — origin story, a dotted vertical timeline of the Foundation's growth, values grid, credential pills (12A/80G/Govt. registration)
- **Get Involved** — tabbed interface for Donate / Volunteer / Partner

**Interactive features**
- Tappable donation amount cards that update a live "what this funds" impact note
- A working volunteer sign-up form with validation and a success confirmation state
- Tabbed navigation on the Get Involved page
- Accordion FAQ (single-open behavior)
- Sticky nav with active-page indicator + mobile hamburger menu
- "Back to top" button that appears on scroll

**Animations**
- Numbers count up from 0 when the impact section scrolls into view
- Scroll-triggered fade/rise reveals across sections (staggered for grids)
- A floating dove icon that flutters along a dotted flight-path in the hero — the page's signature visual, tying back to "NayePankh" meaning *"new wings"*
- An infinite-scroll credibility ticker
- Smooth hover lifts on cards and buttons

**Responsive**
- Breakpoints at 900px and 760px/600px collapse multi-column grids to 2-col / 1-col
- Hamburger menu replaces the nav bar on mobile
- `prefers-reduced-motion` is respected — all animation durations collapse for users who request it
- Visible keyboard focus states throughout

## Design notes

The palette (deep navy `#1B3A4B`, marigold `#F4A340`, terracotta `#E85D4E`, wing-green `#2D7D6E` on a warm cream `#FFF8EC`) was chosen to feel warm and Indian without falling into a generic "NGO template" look. Headlines use **Fraunces** (a serif with character) paired with **Inter** for body text. The recurring motif — a dove/wing tracing a dotted arc — is a literal nod to the Foundation's name and mission of "giving wings."

> **Before publishing:** swap the emoji icons and placeholder copy/contact details for real photos and verified contact info, and connect the donate/volunteer forms to a real payment gateway and backend (they currently simulate success client-side).

---

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NayePankh Foundation — New Wings for Every Child</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,500;0,9..144,600;0,9..144,700;1,9..144,500&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
/* ============================= TOKENS ============================= */
:root{
  --cream:#FFF8EC;
  --cream-soft:#FBF0DC;
  --navy:#1B3A4B;
  --navy-soft:#2C5066;
  --marigold:#F4A340;
  --marigold-deep:#E2871F;
  --terracotta:#E85D4E;
  --wing-green:#2D7D6E;
  --ink:#1B3A4B;
  --paper:#ffffff;
  --line:rgba(27,58,75,0.12);
  --shadow:0 10px 30px rgba(27,58,75,0.10);
  --radius:18px;
  --display:"Fraunces", serif;
  --body:"Inter", system-ui, sans-serif;
  --ease:cubic-bezier(.22,.61,.36,1);
}

*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{
  font-family:var(--body);
  background:var(--cream);
  color:var(--ink);
  line-height:1.6;
  overflow-x:hidden;
  -webkit-font-smoothing:antialiased;
}
img{max-width:100%;display:block;}
a{color:inherit;text-decoration:none;}
button{font-family:inherit;cursor:pointer;border:none;background:none;}
h1,h2,h3,h4{font-family:var(--display);font-weight:600;line-height:1.08;letter-spacing:-0.01em;}
.eyebrow{
  font-family:var(--body);
  font-weight:700;
  font-size:.75rem;
  letter-spacing:.14em;
  text-transform:uppercase;
  color:var(--terracotta);
}
.container{max-width:1180px;margin:0 auto;padding:0 28px;}
section{position:relative;}
:focus-visible{outline:3px solid var(--marigold-deep);outline-offset:3px;border-radius:6px;}

@media (prefers-reduced-motion: reduce){
  *{animation-duration:.001ms !important;animation-iteration-count:1 !important;transition-duration:.001ms !important;scroll-behavior:auto !important;}
}

/* ============================= NAV ============================= */
.site-header{
  position:sticky;top:0;z-index:200;
  background:rgba(255,248,236,0.88);
  backdrop-filter:blur(10px);
  border-bottom:1px solid var(--line);
}
.nav{display:flex;align-items:center;justify-content:space-between;padding:16px 28px;max-width:1180px;margin:0 auto;}
.brand{display:flex;align-items:center;gap:10px;font-family:var(--display);font-weight:700;font-size:1.25rem;color:var(--navy);}
.brand-mark{width:34px;height:34px;flex-shrink:0;}
.nav-links{display:flex;gap:30px;align-items:center;}
.nav-links button{
  font-size:.95rem;font-weight:600;color:var(--navy-soft);
  padding:6px 2px;position:relative;transition:color .25s var(--ease);
}
.nav-links button::after{
  content:"";position:absolute;left:0;bottom:-2px;width:0;height:2px;background:var(--terracotta);
  transition:width .3s var(--ease);
}
.nav-links button:hover{color:var(--navy);}
.nav-links button:hover::after,
.nav-links button[aria-current="page"]::after{width:100%;}
.nav-links button[aria-current="page"]{color:var(--navy);}
.nav-cta{
  background:var(--terracotta);color:white !important;
  padding:10px 20px;border-radius:999px;font-weight:700;
  box-shadow:0 6px 16px rgba(232,93,78,0.35);
  transition:transform .25s var(--ease), box-shadow .25s var(--ease);
}
.nav-cta:hover{transform:translateY(-2px);box-shadow:0 10px 22px rgba(232,93,78,0.45);}
.nav-cta::after{display:none;}

.hamburger{
  display:none;flex-direction:column;gap:5px;width:30px;height:30px;
  align-items:center;justify-content:center;
}
.hamburger span{width:22px;height:2px;background:var(--navy);border-radius:2px;transition:all .3s var(--ease);}
.hamburger.open span:nth-child(1){transform:translateY(7px) rotate(45deg);}
.hamburger.open span:nth-child(2){opacity:0;}
.hamburger.open span:nth-child(3){transform:translateY(-7px) rotate(-45deg);}

.mobile-menu{
  display:none;flex-direction:column;gap:4px;
  background:var(--cream);border-bottom:1px solid var(--line);
  padding:10px 28px 18px;
}
.mobile-menu.show{display:flex;}
.mobile-menu button{
  text-align:left;padding:12px 4px;font-weight:600;color:var(--navy-soft);
  border-bottom:1px solid var(--line);font-size:1rem;
}
.mobile-menu button[aria-current="page"]{color:var(--terracotta);}

@media (max-width:760px){
  .nav-links{display:none;}
  .hamburger{display:flex;}
}

/* ============================= HERO ============================= */
.hero{
  position:relative;padding:90px 0 140px;overflow:hidden;
}
.hero-grid{
  display:grid;grid-template-columns:1.1fr .9fr;gap:50px;align-items:center;
  max-width:1180px;margin:0 auto;padding:0 28px;
}
.hero h1{
  font-size:clamp(2.6rem,5.6vw,4.4rem);
  color:var(--navy);margin:18px 0 22px;
}
.hero h1 em{font-style:italic;color:var(--terracotta);font-weight:500;}
.hero p.lede{font-size:1.18rem;color:var(--navy-soft);max-width:520px;margin-bottom:34px;}
.hero-actions{display:flex;gap:16px;flex-wrap:wrap;}

.btn{
  display:inline-flex;align-items:center;gap:8px;
  padding:15px 28px;border-radius:999px;font-weight:700;font-size:.98rem;
  transition:transform .25s var(--ease), box-shadow .25s var(--ease), background .25s var(--ease);
}
.btn-primary{background:var(--terracotta);color:#fff;box-shadow:0 8px 22px rgba(232,93,78,0.35);}
.btn-primary:hover{transform:translateY(-3px);box-shadow:0 14px 28px rgba(232,93,78,0.45);}
.btn-ghost{background:transparent;color:var(--navy);border:2px solid var(--navy);}
.btn-ghost:hover{background:var(--navy);color:#fff;transform:translateY(-3px);}

/* Wing flight visual */
.wing-stage{position:relative;height:420px;}
.wing-arc-svg{width:100%;height:100%;}
.flight-dot{
  filter:drop-shadow(0 4px 10px rgba(232,93,78,0.4));
}
.flutter{animation:flutter 2.6s ease-in-out infinite;}
@keyframes flutter{
  0%,100%{transform:translateY(0) rotate(0deg);}
  50%{transform:translateY(-14px) rotate(-4deg);}
}
.diagonal-cut{
  position:absolute;left:0;right:0;bottom:0;height:140px;
  background:var(--navy);
  clip-path:polygon(0 60%, 100% 0%, 100% 100%, 0% 100%);
}

/* floating decorative wing shapes */
.bg-wing{
  position:absolute;opacity:.10;pointer-events:none;
}
.bg-wing svg{width:100%;height:100%;}

/* ============================= IMPACT / SIGNATURE COUNTER ============================= */
.impact{
  background:var(--navy);color:var(--cream);
  padding:100px 0 110px;position:relative;overflow:hidden;
}
.impact .eyebrow{color:var(--marigold);}
.impact h2{color:var(--cream);font-size:clamp(2rem,3.6vw,2.8rem);margin:14px 0 50px;max-width:640px;}
.flightpath-wrap{position:relative;padding:30px 0 10px;}
.flightpath-svg{width:100%;display:block;}
.impact-stats{
  display:grid;grid-template-columns:repeat(4,1fr);gap:24px;margin-top:20px;
}
.stat{text-align:center;}
.stat-num{
  font-family:var(--display);font-weight:700;font-size:clamp(2.1rem,3.4vw,3rem);
  color:var(--marigold);
}
.stat-label{font-size:.92rem;color:rgba(255,248,236,0.75);margin-top:6px;}

@media (max-width:860px){
  .impact-stats{grid-template-columns:repeat(2,1fr);row-gap:34px;}
}

/* ============================= REVEAL ANIMATION ============================= */
.reveal{opacity:0;transform:translateY(28px);transition:opacity .7s var(--ease), transform .7s var(--ease);}
.reveal.in{opacity:1;transform:translateY(0);}
.reveal-stagger > *{opacity:0;transform:translateY(24px);transition:opacity .6s var(--ease), transform .6s var(--ease);}
.reveal-stagger.in > *{opacity:1;transform:translateY(0);}
.reveal-stagger.in > *:nth-child(1){transition-delay:.05s;}
.reveal-stagger.in > *:nth-child(2){transition-delay:.15s;}
.reveal-stagger.in > *:nth-child(3){transition-delay:.25s;}
.reveal-stagger.in > *:nth-child(4){transition-delay:.35s;}

/* ============================= PROGRAMS ============================= */
.programs{padding:110px 0;}
.section-head{max-width:680px;margin-bottom:56px;}
.section-head h2{font-size:clamp(2rem,3.6vw,2.7rem);color:var(--navy);margin-top:14px;}
.section-head p{color:var(--navy-soft);font-size:1.08rem;margin-top:14px;}

.program-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:26px;}
.program-card{
  background:var(--paper);border-radius:var(--radius);padding:34px 28px;
  box-shadow:var(--shadow);border:1px solid var(--line);
  transition:transform .35s var(--ease), box-shadow .35s var(--ease);
}
.program-card:hover{transform:translateY(-8px);box-shadow:0 22px 40px rgba(27,58,75,0.14);}
.program-icon{
  width:54px;height:54px;border-radius:14px;display:flex;align-items:center;justify-content:center;
  margin-bottom:20px;
}
.program-card h3{font-size:1.3rem;color:var(--navy);margin-bottom:10px;}
.program-card p{color:var(--navy-soft);font-size:.98rem;}

@media (max-width:900px){.program-grid{grid-template-columns:1fr 1fr;}}
@media (max-width:600px){.program-grid{grid-template-columns:1fr;}}

/* ============================= ACCORDION (interactive) ============================= */
.faq{padding:90px 0 130px;}
.accordion{max-width:780px;margin:0 auto;}
.acc-item{border-bottom:1px solid var(--line);}
.acc-q{
  width:100%;display:flex;justify-content:space-between;align-items:center;
  padding:24px 4px;font-weight:600;font-size:1.08rem;color:var(--navy);text-align:left;
}
.acc-q .plus{
  width:26px;height:26px;flex-shrink:0;position:relative;margin-left:18px;
}
.acc-q .plus::before,.acc-q .plus::after{
  content:"";position:absolute;background:var(--terracotta);border-radius:2px;
  transition:transform .35s var(--ease);
}
.acc-q .plus::before{width:18px;height:3px;top:11.5px;left:4px;}
.acc-q .plus::after{width:3px;height:18px;top:4px;left:11.5px;}
.acc-item.open .plus::after{transform:rotate(90deg);}
.acc-a{
  max-height:0;overflow:hidden;transition:max-height .4s var(--ease);
}
.acc-a-inner{padding:0 4px 24px;color:var(--navy-soft);font-size:.98rem;max-width:680px;}

/* ============================= TICKER ============================= */
.ticker-wrap{
  background:var(--marigold);overflow:hidden;padding:16px 0;
}
.ticker{display:flex;width:max-content;animation:ticker 26s linear infinite;}
.ticker span{
  font-family:var(--display);font-weight:600;font-size:1.05rem;color:var(--navy);
  padding:0 36px;white-space:nowrap;
}
@keyframes ticker{from{transform:translateX(0);}to{transform:translateX(-50%);}}

/* ============================= FOOTER ============================= */
.site-footer{background:var(--navy);color:var(--cream);padding:70px 0 30px;}
.footer-grid{display:grid;grid-template-columns:1.4fr 1fr 1fr;gap:40px;margin-bottom:50px;}
.footer-brand{font-family:var(--display);font-weight:700;font-size:1.4rem;margin-bottom:14px;}
.footer-brand-tag{color:rgba(255,248,236,0.65);font-size:.95rem;max-width:320px;}
.footer-col h4{font-size:.85rem;letter-spacing:.08em;text-transform:uppercase;color:var(--marigold);margin-bottom:16px;font-family:var(--body);font-weight:700;}
.footer-col button, .footer-col a{display:block;color:rgba(255,248,236,0.78);font-size:.95rem;margin-bottom:11px;transition:color .2s;text-align:left;}
.footer-col button:hover, .footer-col a:hover{color:var(--marigold);}
.footer-bottom{border-top:1px solid rgba(255,248,236,0.15);padding-top:24px;display:flex;justify-content:space-between;flex-wrap:wrap;gap:10px;color:rgba(255,248,236,0.55);font-size:.85rem;}

@media (max-width:760px){
  .footer-grid{grid-template-columns:1fr;gap:30px;}
  .hero-grid{grid-template-columns:1fr;}
  .wing-stage{height:280px;order:-1;}
}

/* ============================= PAGE: ABOUT ============================= */
.page-hero{
  padding:70px 0 60px;background:var(--cream-soft);border-bottom:1px solid var(--line);
}
.page-hero h1{font-size:clamp(2.2rem,4.6vw,3.4rem);color:var(--navy);margin-top:14px;}
.page-hero p{max-width:640px;color:var(--navy-soft);font-size:1.08rem;margin-top:16px;}

.timeline{padding:100px 0;}
.timeline-track{max-width:760px;margin:0 auto;position:relative;}
.timeline-track::before{
  content:"";position:absolute;left:18px;top:6px;bottom:6px;width:2px;
  background:repeating-linear-gradient(to bottom, var(--terracotta) 0 8px, transparent 8px 16px);
}
.tl-item{position:relative;padding-left:54px;margin-bottom:46px;}
.tl-dot{
  position:absolute;left:6px;top:2px;width:26px;height:26px;border-radius:50%;
  background:var(--terracotta);color:#fff;display:flex;align-items:center;justify-content:center;
  font-size:.7rem;font-weight:700;box-shadow:0 0 0 6px var(--cream);
}
.tl-item h3{color:var(--navy);font-size:1.2rem;margin-bottom:6px;}
.tl-item p{color:var(--navy-soft);font-size:.97rem;}

.values-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:20px;max-width:900px;margin:0 auto;}
.value-card{
  background:var(--paper);border-radius:var(--radius);padding:28px;border:1px solid var(--line);
}
.value-card h3{color:var(--navy);font-size:1.1rem;margin-bottom:8px;}
.value-card p{color:var(--navy-soft);font-size:.95rem;}
@media (max-width:700px){.values-grid{grid-template-columns:1fr;}}

.credential-strip{
  display:flex;flex-wrap:wrap;gap:14px;margin-top:30px;
}
.credential-pill{
  background:var(--paper);border:1px solid var(--line);border-radius:999px;
  padding:10px 18px;font-size:.88rem;font-weight:600;color:var(--navy);
  display:flex;align-items:center;gap:8px;
}
.credential-pill .dot{width:8px;height:8px;border-radius:50%;background:var(--wing-green);}

/* ============================= PAGE: GET INVOLVED ============================= */
.tabs-wrap{padding:90px 0 60px;}
.tabs-nav{display:flex;gap:10px;border-bottom:2px solid var(--line);margin-bottom:46px;flex-wrap:wrap;}
.tab-btn{
  padding:14px 6px;font-weight:700;color:var(--navy-soft);position:relative;font-size:1.02rem;
  margin-right:24px;
}
.tab-btn::after{content:"";position:absolute;left:0;bottom:-2px;height:3px;width:0;background:var(--terracotta);transition:width .3s var(--ease);}
.tab-btn[aria-selected="true"]{color:var(--navy);}
.tab-btn[aria-selected="true"]::after{width:100%;}
.tab-panel{display:none;}
.tab-panel.show{display:block;}

.donate-options{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-bottom:36px;}
.donate-amt{
  padding:22px 10px;text-align:center;border-radius:14px;border:2px solid var(--line);
  font-weight:700;font-size:1.1rem;color:var(--navy);background:var(--paper);
  transition:all .25s var(--ease);
}
.donate-amt:hover{border-color:var(--terracotta);}
.donate-amt.selected{background:var(--terracotta);color:#fff;border-color:var(--terracotta);transform:translateY(-3px);}
.donate-amt small{display:block;font-size:.72rem;font-weight:500;color:var(--navy-soft);margin-top:4px;}
.donate-amt.selected small{color:rgba(255,255,255,0.85);}
@media (max-width:600px){.donate-options{grid-template-columns:repeat(2,1fr);}}

.donate-impact-note{
  background:var(--cream-soft);border-radius:14px;padding:20px 24px;font-size:.97rem;color:var(--navy-soft);
  border-left:4px solid var(--marigold-deep);margin-bottom:36px;min-height:30px;
}
.donate-impact-note strong{color:var(--navy);}

.volunteer-form{max-width:600px;display:flex;flex-direction:column;gap:18px;}
.form-row{display:flex;flex-direction:column;gap:6px;}
.form-row label{font-size:.88rem;font-weight:700;color:var(--navy);}
.form-row input, .form-row select, .form-row textarea{
  padding:13px 16px;border-radius:10px;border:1.5px solid var(--line);font-family:inherit;font-size:.97rem;
  background:var(--paper);color:var(--ink);transition:border-color .2s;
}
.form-row input:focus, .form-row select:focus, .form-row textarea:focus{border-color:var(--terracotta);}
.form-success{
  display:none;background:#E9F5F1;border:1.5px solid var(--wing-green);border-radius:14px;
  padding:22px 24px;color:var(--navy);font-weight:600;
}
.form-success.show{display:block;animation:popIn .4s var(--ease);}
@keyframes popIn{from{opacity:0;transform:scale(.96);}to{opacity:1;transform:scale(1);}}

.partner-cards{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;}
@media (max-width:900px){.partner-cards{grid-template-columns:1fr;}}
.partner-card{
  background:var(--paper);border-radius:var(--radius);padding:30px;border:1px solid var(--line);
  text-align:center;
}
.partner-card .program-icon{margin:0 auto 18px;}
.partner-card h3{color:var(--navy);margin-bottom:8px;font-size:1.15rem;}
.partner-card p{color:var(--navy-soft);font-size:.92rem;}

/* back to top */
.to-top{
  position:fixed;bottom:26px;right:26px;width:50px;height:50px;border-radius:50%;
  background:var(--navy);color:var(--cream);display:flex;align-items:center;justify-content:center;
  box-shadow:0 8px 20px rgba(27,58,75,0.3);opacity:0;pointer-events:none;
  transition:opacity .3s var(--ease), transform .25s var(--ease);z-index:150;
}
.to-top.show{opacity:1;pointer-events:auto;}
.to-top:hover{transform:translateY(-3px);}

.page{display:none;}
.page.active{display:block;}
</style>
</head>
<body>

<header class="site-header">
  <nav class="nav" aria-label="Primary">
    <a href="#" class="brand" data-nav="home">
      <svg class="brand-mark" viewBox="0 0 48 48" fill="none">
        <path d="M24 6C24 6 14 10 10 20C7 27 9 35 16 39C16 39 13 30 18 24C21 20.5 24 19 24 19C24 19 27 20.5 30 24C35 30 32 39 32 39C39 35 41 27 38 20C34 10 24 6 24 6Z" fill="#E85D4E"/>
      </svg>
      NayePankh
    </a>
    <div class="nav-links">
      <button data-nav="home" aria-current="page">Home</button>
      <button data-nav="about">About Us</button>
      <button data-nav="involved">Get Involved</button>
      <button class="nav-cta" data-nav="involved" data-tab="donate">Donate</button>
    </div>
    <button class="hamburger" id="hamburger" aria-label="Toggle menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </nav>
  <div class="mobile-menu" id="mobileMenu">
    <button data-nav="home" aria-current="page">Home</button>
    <button data-nav="about">About Us</button>
    <button data-nav="involved">Get Involved</button>
    <button data-nav="involved" data-tab="donate" style="color:var(--terracotta)">Donate Now</button>
  </div>
</header>

<!-- ============================= PAGE 1: HOME ============================= -->
<main class="page active" id="page-home">

  <section class="hero">
    <div class="hero-grid">
      <div>
        <p class="eyebrow reveal">UP GOVT. REGISTERED · 12A &amp; 80G NGO</p>
        <h1 class="reveal">Every child deserves <em>new wings</em> to rise.</h1>
        <p class="lede reveal">NayePankh Foundation is a youth-led movement uplifting underprivileged communities across India — through food, education, menstrual health, and warmth, one neighbourhood at a time.</p>
        <div class="hero-actions reveal">
          <button class="btn btn-primary" data-nav="involved" data-tab="donate">Donate Now →</button>
          <button class="btn btn-ghost" data-nav="involved" data-tab="volunteer">Volunteer With Us</button>
        </div>
      </div>
      <div class="wing-stage reveal">
        <svg class="wing-arc-svg" viewBox="0 0 400 420" fill="none">
          <path id="arcPath" d="M40 380 C 40 200, 150 60, 360 50" stroke="#1B3A4B" stroke-width="2.5" stroke-dasharray="2 10" stroke-linecap="round" fill="none" opacity="0.35"/>
          <circle cx="40" cy="380" r="5" fill="#2D7D6E"/>
          <circle cx="360" cy="50" r="5" fill="#F4A340"/>
        </svg>
        <div class="flutter" style="position:absolute;top:8%;left:78%;font-size:2.6rem;" aria-hidden="true">🕊️</div>
      </div>
    </div>
  </section>

  <!-- SIGNATURE: Flight-path impact counter -->
  <section class="impact" id="impactSection">
    <div class="container">
      <p class="eyebrow">OUR FLIGHT SO FAR</p>
      <h2 class="reveal">Since taking off in the pandemic, here's the distance we've covered together.</h2>
      <div class="impact-stats reveal-stagger" id="statsGrid">
        <div class="stat">
          <div class="stat-num" data-target="200000" data-suffix="+">0</div>
          <div class="stat-label">People helped directly</div>
        </div>
        <div class="stat">
          <div class="stat-num" data-target="50000" data-suffix="+">0</div>
          <div class="stat-label">Meals &amp; ration kits served</div>
        </div>
        <div class="stat">
          <div class="stat-num" data-target="15000" data-suffix="+">0</div>
          <div class="stat-label">Sanitary kits distributed</div>
        </div>
        <div class="stat">
          <div class="stat-num" data-target="500" data-suffix="+">0</div>
          <div class="stat-label">Student volunteers</div>
        </div>
      </div>
    </div>
  </section>

  <section class="programs">
    <div class="container">
      <div class="section-head reveal">
        <p class="eyebrow">WHERE WE WORK</p>
        <h2>Four wings, one mission.</h2>
        <p>Each program is a different way we help someone stand a little taller — run on the ground by student volunteers, not from behind a desk.</p>
      </div>
      <div class="program-grid reveal-stagger">
        <div class="program-card">
          <div class="program-icon" style="background:#FDEFE3;">🍛</div>
          <h3>Food Relief</h3>
          <p>Hot, nutritious meals for pavement dwellers and daily-wage families — plus a bowl for the strays nobody else feeds.</p>
        </div>
        <div class="program-card">
          <div class="program-icon" style="background:#E9F5F1;">📚</div>
          <h3>Pathshala Tutoring</h3>
          <p>Mobile classrooms run by student volunteers, bringing books, stationery, and steady attention to children of daily-wage workers.</p>
        </div>
        <div class="program-card">
          <div class="program-icon" style="background:#FDE9E6;">🌸</div>
          <h3>Menstrual Health</h3>
          <p>Free sanitary kits and stigma-free awareness sessions for women and girls in rural and low-income settlements.</p>
        </div>
        <div class="program-card">
          <div class="program-icon" style="background:#FFF3DA;">🧥</div>
          <h3>Warmth &amp; Clothing</h3>
          <p>Blankets and clothes distributed before every winter to families who'd otherwise go without.</p>
        </div>
        <div class="program-card">
          <div class="program-icon" style="background:#E9F5F1;">🐾</div>
          <h3>Animal Welfare</h3>
          <p>Regular feeding rounds and basic care for stray animals across our operating neighbourhoods.</p>
        </div>
        <div class="program-card">
          <div class="program-icon" style="background:#FDEFE3;">🤝</div>
          <h3>Youth Internships</h3>
          <p>Hands-on roles for students who want real responsibility — from outreach to design to operations.</p>
        </div>
      </div>
    </div>
  </section>

  <div class="ticker-wrap" aria-hidden="true">
    <div class="ticker">
      <span>★ 80G &amp; 12A TAX-EXEMPT DONATIONS</span>
      <span>★ FEATURED IN DAINIK JAGRAN &amp; HINDUSTAN</span>
      <span>★ ONE OF INDIA'S LARGEST STUDENT-LED NGOs</span>
      <span>★ 200,000+ LIVES TOUCHED</span>
      <span>★ 80G &amp; 12A TAX-EXEMPT DONATIONS</span>
      <span>★ FEATURED IN DAINIK JAGRAN &amp; HINDUSTAN</span>
      <span>★ ONE OF INDIA'S LARGEST STUDENT-LED NGOs</span>
      <span>★ 200,000+ LIVES TOUCHED</span>
    </div>
  </div>

  <section class="faq">
    <div class="container">
      <div class="section-head reveal">
        <p class="eyebrow">GOOD TO KNOW</p>
        <h2>Frequently asked questions</h2>
      </div>
      <div class="accordion reveal">
        <div class="acc-item open">
          <button class="acc-q" aria-expanded="true">Is my donation tax-deductible? <span class="plus"></span></button>
          <div class="acc-a" style="max-height:200px;">
            <div class="acc-a-inner">Yes. NayePankh Foundation is registered under Section 80G and 12A, so donors based in India can claim a 50% tax deduction on contributions. You'll receive a receipt by email for your records.</div>
          </div>
        </div>
        <div class="acc-item">
          <button class="acc-q" aria-expanded="false">Can students volunteer remotely? <span class="plus"></span></button>
          <div class="acc-a">
            <div class="acc-a-inner">Absolutely. While most of our field programs run on-ground in Uttar Pradesh, we have remote roles in design, content, outreach, and fundraising — perfect for students anywhere in India.</div>
          </div>
        </div>
        <div class="acc-item">
          <button class="acc-q" aria-expanded="false">How is my donation actually used? <span class="plus"></span></button>
          <div class="acc-a">
            <div class="acc-a-inner">Every rupee goes directly into our five programs — food, tutoring, sanitary kits, clothing, and animal welfare. As a fully youth-run organisation, we keep overheads minimal so more reaches the people who need it.</div>
          </div>
        </div>
        <div class="acc-item">
          <button class="acc-q" aria-expanded="false">Do you issue internship certificates?</button>
          <div class="acc-a">
            <div class="acc-a-inner">Yes — student interns who complete their assigned deliverables receive a certificate and a letter of recommendation, along with hands-on project experience to show for it.</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</main>

<!-- ============================= PAGE 2: ABOUT ============================= -->
<main class="page" id="page-about">
  <section class="page-hero">
    <div class="container">
      <p class="eyebrow reveal">OUR STORY</p>
      <h1 class="reveal">Born in a crisis. Built to last.</h1>
      <p class="reveal">NayePankh started as a handful of students handing out meals during the COVID-19 lockdowns. The name means "new wings" — because giving someone their next meal, their next lesson, or their next chance is the same act: helping them rise.</p>
      <div class="credential-strip reveal">
        <span class="credential-pill"><span class="dot"></span>UP Govt. Registered Society</span>
        <span class="credential-pill"><span class="dot"></span>12A Certified</span>
        <span class="credential-pill"><span class="dot"></span>80G Tax Exemption</span>
        <span class="credential-pill"><span class="dot"></span>Student-Led, 100%</span>
      </div>
    </div>
  </section>

  <section class="timeline">
    <div class="container">
      <div class="section-head reveal">
        <p class="eyebrow">HOW WE GREW</p>
        <h2>From street kitchens to a statewide movement</h2>
      </div>
      <div class="timeline-track">
        <div class="tl-item reveal">
          <div class="tl-dot">1</div>
          <h3>The first meal</h3>
          <p>During lockdown, a small group of college students began cooking and distributing meals to stranded daily-wage workers in Kanpur.</p>
        </div>
        <div class="tl-item reveal">
          <div class="tl-dot">2</div>
          <h3>Becoming NayePankh</h3>
          <p>As the work grew beyond food relief, the group formally registered as NayePankh Foundation — "new wings" — to reflect a wider mission of upliftment.</p>
        </div>
        <div class="tl-item reveal">
          <div class="tl-dot">3</div>
          <h3>Going legal, going further</h3>
          <p>NayePankh became a UP Government registered society and secured 12A and 80G status, making donations tax-deductible and operations fully transparent.</p>
        </div>
        <div class="tl-item reveal">
          <div class="tl-dot">4</div>
          <h3>Five programs, one team</h3>
          <p>Today, food relief, tutoring, menstrual health, winter clothing, and animal welfare run side by side — powered almost entirely by student volunteers and interns.</p>
        </div>
      </div>
    </div>
  </section>

  <section class="programs" style="padding-top:0;">
    <div class="container">
      <div class="section-head reveal">
        <p class="eyebrow">WHAT WE STAND FOR</p>
        <h2>Our values</h2>
      </div>
      <div class="values-grid reveal-stagger">
        <div class="value-card">
          <h3>Service over status</h3>
          <p>We measure ourselves by meals served and lessons taught, not by titles. Most of our team is still in school or college.</p>
        </div>
        <div class="value-card">
          <h3>Dignity, always</h3>
          <p>Whether it's a meal, a sanitary kit, or a class — every interaction is designed to uplift, never to embarrass.</p>
        </div>
        <div class="value-card">
          <h3>Transparency by design</h3>
          <p>Registered, audited, and 80G-certified — so every donor knows exactly where their support goes.</p>
        </div>
        <div class="value-card">
          <h3>Youth in the lead</h3>
          <p>We believe young people don't have to wait for adulthood to start changing the world around them.</p>
        </div>
      </div>
    </div>
  </section>
</main>

<!-- ============================= PAGE 3: GET INVOLVED ============================= -->
<main class="page" id="page-involved">
  <section class="page-hero">
    <div class="container">
      <p class="eyebrow reveal">JOIN THE FLIGHT</p>
      <h1 class="reveal">Give an hour, give a hundred rupees, give your skills.</h1>
      <p class="reveal">Every form of support moves someone forward. Pick what fits you below.</p>
    </div>
  </section>

  <section class="tabs-wrap">
    <div class="container">
      <div class="tabs-nav" role="tablist">
        <button class="tab-btn" data-tab="donate" role="tab" aria-selected="true">Donate</button>
        <button class="tab-btn" data-tab="volunteer" role="tab" aria-selected="false">Volunteer</button>
        <button class="tab-btn" data-tab="partner" role="tab" aria-selected="false">Partner With Us</button>
      </div>

      <!-- DONATE TAB -->
      <div class="tab-panel show" id="panel-donate">
        <p class="eyebrow">CHOOSE AN IMPACT</p>
        <h2 style="color:var(--navy);font-size:1.7rem;margin:12px 0 28px;">Every amount is 50% tax-deductible under 80G</h2>
        <div class="donate-options" id="donateOptions">
          <button class="donate-amt" data-amt="500" data-impact="Provides a week of nutritious meals to one family.">₹500<small>A week of meals</small></button>
          <button class="donate-amt" data-amt="1200" data-impact="Supplies a child with a full school stationery kit for a year.">₹1,200<small>A year of stationery</small></button>
          <button class="donate-amt" data-amt="2500" data-impact="Funds 50 sanitary hygiene kits for women in rural settlements.">₹2,500<small>50 sanitary kits</small></button>
          <button class="donate-amt" data-amt="5000" data-impact="Covers winter blankets for an entire pavement-dwelling community block.">₹5,000<small>Winter for a block</small></button>
        </div>
        <div class="donate-impact-note" id="impactNote">Select an amount above to see exactly what it funds.</div>
        <button class="btn btn-primary" id="donateSubmit">Continue to Donate →</button>
        <div class="form-success" id="donateSuccess" style="margin-top:22px;">🕊️ Thank you! In a live deployment, this would securely redirect you to our payment gateway.</div>
      </div>

      <!-- VOLUNTEER TAB -->
      <div class="tab-panel" id="panel-volunteer">
        <p class="eyebrow">BECOME A VOLUNTEER</p>
        <h2 style="color:var(--navy);font-size:1.7rem;margin:12px 0 28px;">Tell us how you'd like to help</h2>
        <form class="volunteer-form" id="volunteerForm">
          <div class="form-row">
            <label for="vName">Full name</label>
            <input id="vName" type="text" required placeholder="Your name">
          </div>
          <div class="form-row">
            <label for="vEmail">Email address</label>
            <input id="vEmail" type="email" required placeholder="you@example.com">
          </div>
          <div class="form-row">
            <label for="vCity">City</label>
            <input id="vCity" type="text" required placeholder="Kanpur, Lucknow, etc.">
          </div>
          <div class="form-row">
            <label for="vArea">I'd like to help with</label>
            <select id="vArea">
              <option>Food relief drives</option>
              <option>Pathshala tutoring</option>
              <option>Menstrual health awareness</option>
              <option>Design &amp; content</option>
              <option>Fundraising &amp; outreach</option>
            </select>
          </div>
          <div class="form-row">
            <label for="vMsg">Anything else we should know? (optional)</label>
            <textarea id="vMsg" rows="3" placeholder="Availability, skills, past experience..."></textarea>
          </div>
          <button type="submit" class="btn btn-primary" style="align-self:flex-start;">Submit Application</button>
        </form>
        <div class="form-success" id="volunteerSuccess" style="margin-top:22px;">🕊️ Thanks for stepping up! Our team will reach out within 3–5 days with next steps.</div>
      </div>

      <!-- PARTNER TAB -->
      <div class="tab-panel" id="panel-partner">
        <p class="eyebrow">CORPORATE &amp; INSTITUTIONAL</p>
        <h2 style="color:var(--navy);font-size:1.7rem;margin:12px 0 28px;">Partner with NayePankh</h2>
        <div class="partner-cards">
          <div class="partner-card">
            <div class="program-icon" style="background:#FDEFE3;">🏢</div>
            <h3>CSR Partnerships</h3>
            <p>Fund a full program cycle and get transparent impact reporting for your CSR mandate.</p>
          </div>
          <div class="partner-card">
            <div class="program-icon" style="background:#E9F5F1;">🎓</div>
            <h3>Campus Chapters</h3>
            <p>Start a NayePankh chapter at your college and run local drives with our playbooks.</p>
          </div>
          <div class="partner-card">
            <div class="program-icon" style="background:#FDE9E6;">📦</div>
            <h3>In-Kind Giving</h3>
            <p>Donate stationery, blankets, or hygiene products directly — we'll arrange pickup for bulk contributions.</p>
          </div>
        </div>
        <p style="margin-top:30px;color:var(--navy-soft);">Reach out to <strong style="color:var(--navy);">partnerships@nayepankh.com</strong> to start the conversation.</p>
      </div>
    </div>
  </section>
</main>

<button class="to-top" id="toTop" aria-label="Back to top">↑</button>

<footer class="site-footer">
  <div class="container">
    <div class="footer-grid">
      <div>
        <div class="footer-brand">NayePankh Foundation</div>
        <p class="footer-brand-tag">A youth-led, UP Govt. registered NGO giving new wings to underprivileged communities across India.</p>
      </div>
      <div class="footer-col">
        <h4>Explore</h4>
        <button data-nav="home">Home</button>
        <button data-nav="about">About Us</button>
        <button data-nav="involved">Get Involved</button>
      </div>
      <div class="footer-col">
        <h4>Connect</h4>
        <a href="#">Instagram</a>
        <a href="#">LinkedIn</a>
        <a href="#">Facebook</a>
        <a href="#">partnerships@nayepankh.com</a>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 NayePankh Foundation. All rights reserved.</span>
      <span>Registered Society · 12A &amp; 80G Certified</span>
    </div>
  </div>
</footer>

<script>
(function(){
  "use strict";

  /* ---------- PAGE ROUTING ---------- */
  var pages = {home:"page-home", about:"page-about", involved:"page-involved"};
  function goTo(name, tab){
    Object.keys(pages).forEach(function(k){
      document.getElementById(pages[k]).classList.toggle("active", k===name);
    });
    document.querySelectorAll("[data-nav]").forEach(function(btn){
      var match = btn.getAttribute("data-nav") === name;
      if(btn.classList.contains("nav-cta")) return;
      if(btn.hasAttribute("aria-current") || match){
        if(match){btn.setAttribute("aria-current","page");}
        else{btn.removeAttribute("aria-current");}
      }
    });
    window.scrollTo({top:0, behavior:"instant" in window ? "instant" : "auto"});
    document.getElementById("mobileMenu").classList.remove("show");
    document.getElementById("hamburger").classList.remove("open");
    if(name==="involved" && tab){ activateTab(tab); }
    refreshReveals();
  }

  document.querySelectorAll("[data-nav]").forEach(function(btn){
    btn.addEventListener("click", function(){
      goTo(btn.getAttribute("data-nav"), btn.getAttribute("data-tab"));
    });
  });

  /* ---------- MOBILE MENU ---------- */
  var hamburger = document.getElementById("hamburger");
  var mobileMenu = document.getElementById("mobileMenu");
  hamburger.addEventListener("click", function(){
    var open = mobileMenu.classList.toggle("show");
    hamburger.classList.toggle("open", open);
    hamburger.setAttribute("aria-expanded", open);
  });

  /* ---------- TABS (Get Involved page) ---------- */
  function activateTab(tab){
    document.querySelectorAll(".tab-btn").forEach(function(b){
      b.setAttribute("aria-selected", b.getAttribute("data-tab")===tab);
    });
    document.querySelectorAll(".tab-panel").forEach(function(p){
      p.classList.toggle("show", p.id === "panel-"+tab);
    });
  }
  document.querySelectorAll(".tab-btn").forEach(function(btn){
    btn.addEventListener("click", function(){ activateTab(btn.getAttribute("data-tab")); });
  });

  /* ---------- ACCORDION ---------- */
  document.querySelectorAll(".acc-item").forEach(function(item){
    var q = item.querySelector(".acc-q");
    var a = item.querySelector(".acc-a");
    q.addEventListener("click", function(){
      var isOpen = item.classList.contains("open");
      document.querySelectorAll(".acc-item").forEach(function(other){
        other.classList.remove("open");
        other.querySelector(".acc-q").setAttribute("aria-expanded","false");
        other.querySelector(".acc-a").style.maxHeight = null;
      });
      if(!isOpen){
        item.classList.add("open");
        q.setAttribute("aria-expanded","true");
        a.style.maxHeight = a.scrollHeight + "px";
      }
    });
  });

  /* ---------- DONATE AMOUNT SELECTOR ---------- */
  var note = document.getElementById("impactNote");
  document.querySelectorAll(".donate-amt").forEach(function(btn){
    btn.addEventListener("click", function(){
      document.querySelectorAll(".donate-amt").forEach(function(b){ b.classList.remove("selected"); });
      btn.classList.add("selected");
      note.innerHTML = "<strong>₹"+btn.getAttribute("data-amt")+":</strong> "+btn.getAttribute("data-impact");
    });
  });
  document.getElementById("donateSubmit").addEventListener("click", function(){
    document.getElementById("donateSuccess").classList.add("show");
  });

  /* ---------- VOLUNTEER FORM ---------- */
  document.getElementById("volunteerForm").addEventListener("submit", function(e){
    e.preventDefault();
    document.getElementById("volunteerSuccess").classList.add("show");
    this.reset();
  });

  /* ---------- BACK TO TOP ---------- */
  var toTop = document.getElementById("toTop");
  window.addEventListener("scroll", function(){
    toTop.classList.toggle("show", window.scrollY > 500);
  });
  toTop.addEventListener("click", function(){
    window.scrollTo({top:0, behavior:"smooth"});
  });

  /* ---------- SCROLL REVEAL ---------- */
  var observer = new IntersectionObserver(function(entries){
    entries.forEach(function(entry){
      if(entry.isIntersecting){ entry.target.classList.add("in"); }
    });
  }, {threshold:0.15});
  function refreshReveals(){
    document.querySelectorAll(".reveal, .reveal-stagger").forEach(function(el){
      observer.observe(el);
    });
  }
  refreshReveals();

  /* ---------- COUNT-UP STATS (signature interaction) ---------- */
  var counted = false;
  function animateCount(el){
    var target = parseInt(el.getAttribute("data-target"), 10);
    var suffix = el.getAttribute("data-suffix") || "";
    var dur = 1600, start = null;
    function step(ts){
      if(!start) start = ts;
      var progress = Math.min((ts-start)/dur, 1);
      var eased = 1 - Math.pow(1-progress, 3);
      var val = Math.floor(eased * target);
      el.textContent = val.toLocaleString("en-IN") + suffix;
      if(progress < 1){ requestAnimationFrame(step); }
      else { el.textContent = target.toLocaleString("en-IN") + suffix; }
    }
    requestAnimationFrame(step);
  }
  var statsObserver = new IntersectionObserver(function(entries){
    entries.forEach(function(entry){
      if(entry.isIntersecting && !counted){
        counted = true;
        document.querySelectorAll(".stat-num").forEach(animateCount);
      }
    });
  }, {threshold:0.4});
  statsObserver.observe(document.getElementById("impactSection"));

})();
</script>
</body>
</html>

```
