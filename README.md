# SIDAHMEDE
<!DOCTYPE html>
<html lang="en" data-theme="dark" data-lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Sidahmed Ettih — Full Stack Developer, Cybersecurity Expert, Graphic Designer">
<title>Sidahmed Ettih — Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&family=Noto+Sans+Arabic:wght@400;500;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
/* ── DESIGN TOKENS ─────────────────────────────────────────── */
:root {
  --ease: cubic-bezier(0.4,0,0.2,1);
  --ease-spring: cubic-bezier(0.34,1.56,0.64,1);

  /* DARK THEME (default) */
  --bg:        #090E1A;
  --bg-2:      #0F1625;
  --bg-card:   #131C30;
  --bg-hover:  #1A2640;
  --border:    rgba(255,255,255,0.07);
  --border-2:  rgba(255,255,255,0.12);
  --text:      #EBE6DC;
  --text-2:    #8A96A8;
  --text-3:    #5A6478;
  --accent:    #C8972A;
  --accent-2:  #E8B84B;
  --accent-rgb:200,151,42;
  --blue:      #2A6FC8;
  --blue-2:    #4B8FE8;
  --tag-bg:    rgba(200,151,42,0.1);
  --tag-border:rgba(200,151,42,0.25);
  --shadow:    0 8px 32px rgba(0,0,0,0.5);
  --shadow-lg: 0 20px 60px rgba(0,0,0,0.6);
}

[data-theme="light"] {
  --bg:        #F4EFE6;
  --bg-2:      #ECE5D8;
  --bg-card:   #FDFAF5;
  --bg-hover:  #F0EAE0;
  --border:    rgba(0,0,0,0.08);
  --border-2:  rgba(0,0,0,0.14);
  --text:      #111827;
  --text-2:    #4B5563;
  --text-3:    #9CA3AF;
  --accent:    #B07D18;
  --accent-2:  #C8972A;
  --accent-rgb:176,125,24;
  --blue:      #1A4B8C;
  --blue-2:    #2A6FC8;
  --tag-bg:    rgba(176,125,24,0.08);
  --tag-border:rgba(176,125,24,0.2);
  --shadow:    0 4px 20px rgba(0,0,0,0.1);
  --shadow-lg: 0 12px 40px rgba(0,0,0,0.15);
}

/* ── RESET ─────────────────────────────────────────────────── */
*, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
html { scroll-behavior:smooth; font-size:16px; }
body {
  font-family:'DM Sans',sans-serif;
  background:var(--bg);
  color:var(--text);
  line-height:1.65;
  transition:background 0.4s var(--ease), color 0.4s var(--ease);
  overflow-x:hidden;
}
[dir="rtl"] { font-family:'Noto Sans Arabic','DM Sans',sans-serif; }
img { max-width:100%; height:auto; display:block; }
a { color:inherit; text-decoration:none; }

/* ── TYPOGRAPHY ─────────────────────────────────────────────── */
.syne  { font-family:'Syne',sans-serif; }
.mono  { font-family:'DM Mono',monospace; }
.arabic{ font-family:'Noto Sans Arabic',sans-serif; }

/* ── SCROLLBAR ──────────────────────────────────────────────── */
::-webkit-scrollbar { width:4px; }
::-webkit-scrollbar-track { background:var(--bg-2); }
::-webkit-scrollbar-thumb { background:var(--accent); border-radius:2px; }

/* ── GRAIN OVERLAY ──────────────────────────────────────────── */
body::before {
  content:'';
  position:fixed; inset:0; z-index:1000;
  background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.025'/%3E%3C/svg%3E");
  pointer-events:none;
  opacity:0.6;
}

/* ── LAYOUT ─────────────────────────────────────────────────── */
.container { max-width:1120px; margin:0 auto; padding:0 24px; }
.section   { padding:80px 0; }

/* ── NAV ─────────────────────────────────────────────────────── */
nav {
  position:fixed; top:0; left:0; right:0; z-index:900;
  padding:16px 0;
  transition:all 0.3s var(--ease);
}
nav.scrolled {
  background:rgba(9,14,26,0.85);
  backdrop-filter:blur(16px);
  border-bottom:1px solid var(--border);
}
[data-theme="light"] nav.scrolled { background:rgba(244,239,230,0.88); }

.nav-inner {
  max-width:1120px; margin:0 auto; padding:0 24px;
  display:flex; align-items:center; justify-content:space-between;
  gap:16px;
}
.nav-logo {
  font-family:'Syne',sans-serif; font-weight:800; font-size:20px;
  color:var(--text); letter-spacing:-0.5px;
}
.nav-logo span { color:var(--accent); }

.nav-links {
  display:flex; align-items:center; gap:8px; list-style:none;
  flex-wrap:wrap;
}
.nav-links a {
  font-size:13px; font-weight:500; color:var(--text-2);
  padding:6px 12px; border-radius:6px;
  transition:color 0.2s, background 0.2s;
}
.nav-links a:hover { color:var(--text); background:var(--bg-hover); }

.nav-controls { display:flex; align-items:center; gap:8px; }

/* Language switcher */
.lang-btn {
  background:none; border:1px solid var(--border-2);
  color:var(--text-2); font-size:11px; font-weight:600;
  padding:5px 10px; border-radius:6px; cursor:pointer;
  font-family:'DM Mono',monospace; letter-spacing:1px;
  transition:all 0.2s;
}
.lang-btn:hover, .lang-btn.active {
  background:var(--accent); border-color:var(--accent);
  color:#fff;
}

/* Theme toggle */
.theme-btn {
  width:38px; height:38px; border-radius:8px;
  border:1px solid var(--border-2); background:none;
  cursor:pointer; display:flex; align-items:center; justify-content:center;
  color:var(--text-2); font-size:16px;
  transition:all 0.2s;
}
.theme-btn:hover { background:var(--bg-hover); color:var(--text); }

/* Mobile menu */
.hamburger {
  display:none; background:none; border:none; cursor:pointer;
  padding:6px; color:var(--text);
}
.hamburger svg { width:22px; height:22px; }

.mobile-menu {
  display:none;
  position:fixed; inset:0; z-index:850;
  background:var(--bg);
  flex-direction:column; align-items:center; justify-content:center;
  gap:28px;
}
.mobile-menu.open { display:flex; }
.mobile-menu a {
  font-family:'Syne',sans-serif; font-weight:700; font-size:28px;
  color:var(--text); transition:color 0.2s;
}
.mobile-menu a:hover { color:var(--accent); }
.mobile-menu-close {
  position:absolute; top:20px; right:24px;
  background:none; border:none; color:var(--text-2);
  font-size:28px; cursor:pointer;
}

/* ── HERO ────────────────────────────────────────────────────── */
#hero {
  min-height:100vh;
  display:flex; align-items:center;
  position:relative; overflow:hidden;
  padding:120px 0 80px;
}

#hero::before {
  content:'';
  position:absolute; inset:0;
  background-image:
    linear-gradient(var(--border) 1px, transparent 1px),
    linear-gradient(90deg, var(--border) 1px, transparent 1px);
  background-size:56px 56px;
  mask-image:radial-gradient(ellipse 80% 70% at 50% 50%, black, transparent);
  pointer-events:none;
}

.hero-orb {
  position:absolute; top:20%; right:-10%;
  width:500px; height:500px; border-radius:50%;
  background:radial-gradient(circle, rgba(var(--accent-rgb),0.12) 0%, transparent 70%);
  pointer-events:none;
  animation:orb-drift 8s ease-in-out infinite alternate;
}
@keyframes orb-drift { from{transform:translateY(0) scale(1);} to{transform:translateY(-30px) scale(1.05);} }

.hero-content { position:relative; z-index:2; max-width:760px; }

.hero-tag {
  display:inline-flex; align-items:center; gap:8px;
  background:var(--tag-bg); border:1px solid var(--tag-border);
  padding:6px 14px; border-radius:99px;
  font-size:12px; font-weight:500; color:var(--accent);
  font-family:'DM Mono',monospace; letter-spacing:1px;
  margin-bottom:28px;
  animation:fade-up 0.6s 0.1s both;
}
.hero-tag::before {
  content:''; width:6px; height:6px; border-radius:50%;
  background:var(--accent); flex-shrink:0;
  animation:pulse 2s ease-in-out infinite;
}
@keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.5;transform:scale(0.8)} }

.hero-name {
  font-family:'Syne',sans-serif; font-weight:800;
  font-size:clamp(44px,8vw,88px); line-height:0.95;
  letter-spacing:-2px; color:var(--text);
  margin-bottom:20px;
  animation:fade-up 0.6s 0.2s both;
}
.hero-name em { color:var(--accent); font-style:normal; }

.hero-desc {
  font-size:clamp(16px,2vw,20px); color:var(--text-2);
  font-weight:300; line-height:1.7; max-width:540px;
  margin-bottom:40px;
  animation:fade-up 0.6s 0.35s both;
}

.hero-skills {
  display:flex; flex-wrap:wrap; gap:8px; margin-bottom:44px;
  animation:fade-up 0.6s 0.5s both;
}
.skill-tag {
  padding:6px 14px; border-radius:6px;
  background:var(--bg-card); border:1px solid var(--border-2);
  font-size:12px; font-weight:500; color:var(--text-2);
  font-family:'DM Mono',monospace;
  transition:all 0.2s var(--ease);
}
.skill-tag:hover {
  background:var(--tag-bg); border-color:var(--accent);
  color:var(--accent); transform:translateY(-2px);
}

.hero-cta {
  display:flex; flex-wrap:wrap; gap:12px;
  animation:fade-up 0.6s 0.65s both;
}
.btn-primary {
  padding:12px 28px; border-radius:8px;
  background:var(--accent); color:#fff;
  font-family:'Syne',sans-serif; font-weight:700; font-size:14px;
  border:none; cursor:pointer; letter-spacing:0.3px;
  transition:all 0.2s var(--ease);
  box-shadow:0 4px 20px rgba(var(--accent-rgb),0.35);
}
.btn-primary:hover { transform:translateY(-2px); box-shadow:0 8px 30px rgba(var(--accent-rgb),0.45); }
.btn-secondary {
  padding:12px 28px; border-radius:8px;
  background:none; border:1px solid var(--border-2);
  color:var(--text); font-family:'Syne',sans-serif;
  font-weight:700; font-size:14px; cursor:pointer;
  transition:all 0.2s;
}
.btn-secondary:hover { background:var(--bg-hover); border-color:var(--text-3); }

.hero-stats {
  display:flex; flex-wrap:wrap; gap:32px; margin-top:56px;
  padding-top:32px; border-top:1px solid var(--border);
  animation:fade-up 0.6s 0.8s both;
}
.stat-item { display:flex; flex-direction:column; gap:2px; }
.stat-number {
  font-family:'Syne',sans-serif; font-weight:800; font-size:28px;
  color:var(--accent); line-height:1;
}
.stat-label { font-size:12px; color:var(--text-3); font-weight:500; }

/* ── ABOUT ──────────────────────────────────────────────────── */
#about { background:var(--bg-2); }
.about-grid { display:grid; grid-template-columns:1fr 1.2fr; gap:64px; align-items:center; }

.about-image-placeholder {
  width:100%; aspect-ratio:3/4; max-width:320px;
  background:var(--bg-card); border:1px solid var(--border-2);
  border-radius:16px; overflow:hidden;
  display:flex; align-items:center; justify-content:center;
  font-size:48px; color:var(--text-3);
  position:relative;
}
.about-image-placeholder img { width:100%; height:100%; object-fit:cover; }
.about-image-placeholder::before {
  content:'';
  position:absolute; top:-8px; left:-8px;
  width:60%; height:60%;
  border-top:2px solid var(--accent);
  border-left:2px solid var(--accent);
  border-radius:4px 0 0 0;
  pointer-events:none;
}
.about-image-placeholder::after {
  content:'';
  position:absolute; bottom:-8px; right:-8px;
  width:60%; height:60%;
  border-bottom:2px solid var(--accent);
  border-right:2px solid var(--accent);
  border-radius:0 0 4px 0;
  pointer-events:none;
}

.section-label {
  font-family:'DM Mono',monospace; font-size:11px;
  letter-spacing:3px; color:var(--accent); text-transform:uppercase;
  margin-bottom:12px;
}
.section-title {
  font-family:'Syne',sans-serif; font-weight:800;
  font-size:clamp(28px,4vw,42px); line-height:1.1;
  letter-spacing:-1px; color:var(--text);
  margin-bottom:20px;
}
.section-body { color:var(--text-2); line-height:1.8; margin-bottom:16px; }

.about-list { list-style:none; display:flex; flex-direction:column; gap:10px; margin-top:24px; }
.about-list li {
  display:flex; align-items:center; gap:12px;
  font-size:14px; color:var(--text-2);
}
.about-list li::before { content:'→'; color:var(--accent); font-weight:700; flex-shrink:0; }

/* ── SKILLS ─────────────────────────────────────────────────── */
.skills-grid {
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(240px, 1fr));
  gap:16px; margin-top:48px;
}
.skill-card {
  background:var(--bg-card); border:1px solid var(--border);
  border-radius:12px; padding:28px 24px;
  transition:all 0.3s var(--ease);
  position:relative; overflow:hidden;
}
.skill-card::before {
  content:'';
  position:absolute; top:0; left:0; right:0; height:3px;
  background:linear-gradient(to right, var(--accent), transparent);
  transform:scaleX(0); transform-origin:left;
  transition:transform 0.3s var(--ease);
}
.skill-card:hover::before { transform:scaleX(1); }
.skill-card:hover { border-color:var(--border-2); transform:translateY(-4px); box-shadow:var(--shadow); }

.skill-icon { font-size:28px; margin-bottom:16px; }
.skill-card-title {
  font-family:'Syne',sans-serif; font-weight:700; font-size:17px;
  color:var(--text); margin-bottom:8px;
}
.skill-card-desc { font-size:13px; color:var(--text-2); line-height:1.6; }

.skill-bars { margin-top:16px; display:flex; flex-direction:column; gap:8px; }
.skill-bar-row { display:flex; flex-direction:column; gap:4px; }
.skill-bar-label { display:flex; justify-content:space-between; font-size:11px; color:var(--text-3); font-family:'DM Mono',monospace; }
.skill-bar-track { height:3px; background:var(--border-2); border-radius:2px; overflow:hidden; }
.skill-bar-fill {
  height:100%; background:var(--accent); border-radius:2px;
  transform:scaleX(0); transform-origin:left;
  transition:transform 1s 0.3s var(--ease);
}
.skill-card.visible .skill-bar-fill { transform:scaleX(1); }

/* ── PROJECTS ────────────────────────────────────────────────── */
#projects { background:var(--bg-2); }
.projects-grid {
  display:grid;
  grid-template-columns:repeat(auto-fill, minmax(320px, 1fr));
  gap:20px; margin-top:48px;
}
.project-card {
  background:var(--bg-card); border:1px solid var(--border);
  border-radius:14px; overflow:hidden;
  transition:all 0.3s var(--ease);
  display:flex; flex-direction:column;
}
.project-card:hover { border-color:var(--border-2); transform:translateY(-6px); box-shadow:var(--shadow-lg); }

.project-img {
  width:100%; aspect-ratio:16/9; overflow:hidden;
  background:var(--bg-hover); position:relative;
}
.project-img img {
  width:100%; height:100%; object-fit:cover;
  transition:transform 0.5s var(--ease);
}
.project-card:hover .project-img img { transform:scale(1.05); }

.project-img-placeholder {
  width:100%; height:100%;
  display:flex; align-items:center; justify-content:center;
  font-size:36px; color:var(--text-3);
  background:linear-gradient(135deg, var(--bg-2), var(--bg-hover));
}

.project-img-overlay {
  position:absolute; inset:0;
  background:rgba(0,0,0,0.5);
  display:flex; align-items:center; justify-content:center;
  opacity:0; transition:opacity 0.3s;
}
.project-card:hover .project-img-overlay { opacity:1; }
.project-overlay-btn {
  padding:8px 20px; border-radius:6px;
  background:var(--accent); color:#fff;
  font-family:'Syne',sans-serif; font-weight:700; font-size:13px;
  transition:transform 0.2s;
}
.project-overlay-btn:hover { transform:scale(1.05); }

.project-body { padding:20px 22px; flex:1; display:flex; flex-direction:column; }
.project-type {
  font-family:'DM Mono',monospace; font-size:10px;
  letter-spacing:2px; color:var(--accent); text-transform:uppercase;
  margin-bottom:8px;
}
.project-title {
  font-family:'Syne',sans-serif; font-weight:700; font-size:18px;
  color:var(--text); margin-bottom:8px; line-height:1.3;
}
.project-desc { font-size:13px; color:var(--text-2); line-height:1.6; margin-bottom:16px; flex:1; }
.project-tags { display:flex; flex-wrap:wrap; gap:6px; margin-bottom:16px; }
.project-tag {
  padding:3px 10px; border-radius:4px;
  background:var(--tag-bg); border:1px solid var(--tag-border);
  font-size:11px; color:var(--accent); font-family:'DM Mono',monospace;
}
.project-links { display:flex; gap:10px; }
.project-link {
  display:inline-flex; align-items:center; gap:6px;
  padding:7px 16px; border-radius:6px;
  font-size:12px; font-weight:600; font-family:'Syne',sans-serif;
  transition:all 0.2s;
}
.project-link-primary { background:var(--accent); color:#fff; }
.project-link-primary:hover { transform:translateY(-2px); box-shadow:0 4px 16px rgba(var(--accent-rgb),0.4); }

/* ── CONTACT ─────────────────────────────────────────────────── */
#contact { background:var(--bg-2); text-align:center; }
.contact-card {
  max-width:600px; margin:48px auto 0;
  background:var(--bg-card); border:1px solid var(--border-2);
  border-radius:20px; padding:48px 40px;
  box-shadow:var(--shadow);
}
.contact-email {
  display:inline-block; margin-top:24px;
  font-family:'Syne',sans-serif; font-weight:700;
  font-size:clamp(16px,2.5vw,22px);
  color:var(--accent); letter-spacing:-0.3px;
  border-bottom:2px solid transparent;
  transition:border-color 0.2s;
}
.contact-email:hover { border-color:var(--accent); }
.contact-socials { display:flex; gap:12px; justify-content:center; margin-top:28px; flex-wrap:wrap; }
.social-link {
  padding:10px 20px; border-radius:8px;
  background:var(--bg-hover); border:1px solid var(--border-2);
  font-size:13px; font-weight:600; color:var(--text-2);
  font-family:'Syne',sans-serif;
  transition:all 0.2s;
}
.social-link:hover { background:var(--accent); border-color:var(--accent); color:#fff; }

/* ── FOOTER ──────────────────────────────────────────────────── */
footer {
  padding:24px 0; border-top:1px solid var(--border);
  text-align:center;
}
.footer-text { font-size:12px; color:var(--text-3); font-family:'DM Mono',monospace; }

/* ── ANIMATIONS ──────────────────────────────────────────────── */
@keyframes fade-up {
  from { opacity:0; transform:translateY(24px); }
  to   { opacity:1; transform:translateY(0); }
}
.reveal {
  opacity:0; transform:translateY(28px);
  transition:opacity 0.7s var(--ease), transform 0.7s var(--ease);
}
.reveal.visible { opacity:1; transform:translateY(0); }
.reveal-delay-1 { transition-delay:0.1s; }
.reveal-delay-2 { transition-delay:0.2s; }
.reveal-delay-3 { transition-delay:0.3s; }

/* ── UTILS ────────────────────────────────────────────────────── */
.text-accent { color:var(--accent); }
.divider { height:1px; background:var(--border); margin:48px 0; }

/* ── RESPONSIVE ──────────────────────────────────────────────── */
@media (max-width:900px) {
  .about-grid { grid-template-columns:1fr; }
  .about-image-wrap { display:flex; justify-content:center; }
  .about-image-placeholder { max-width:260px; }
  .nav-links { display:none; }
  .hamburger { display:flex; align-items:center; }
}
@media (max-width:640px) {
  .section { padding:60px 0; }
  .hero-stats { gap:20px; }
  .projects-grid { grid-template-columns:1fr; }
  .contact-card { padding:32px 20px; }
}
@media (max-width:400px) {
  .container { padding:0 16px; }
  .hero-name { letter-spacing:-1px; }
}

/* ── RTL SUPPORT ──────────────────────────────────────────────── */
[dir="rtl"] .hero-name { letter-spacing:0; }
[dir="rtl"] .about-image-placeholder::before { left:auto; right:-8px; border-left:none; border-right:2px solid var(--accent); border-radius:0 4px 0 0; }
[dir="rtl"] .about-image-placeholder::after  { right:auto; left:-8px;  border-right:none; border-left:2px solid var(--accent); border-radius:0 0 0 4px; }
[dir="rtl"] .skill-bar-fill  { transform-origin:right; }
[dir="rtl"] .skill-card::before { transform-origin:right; }
</style>
</head>
<body>

<!-- ═══ NAVIGATION ═══ -->
<nav id="navbar">
  <div class="nav-inner">
    <div class="nav-logo">SE<span>.</span></div>
    <ul class="nav-links" id="navLinks">
      <li><a href="#about"   data-i18n="nav.about">About</a></li>
      <li><a href="#skills"  data-i18n="nav.skills">Skills</a></li>
      <li><a href="#projects" data-i18n="nav.projects">Works</a></li>
      <li><a href="#contact" data-i18n="nav.contact">Contact</a></li>
    </ul>
    <div class="nav-controls">
      <button class="lang-btn" onclick="setLang('en')">EN</button>
      <button class="lang-btn" onclick="setLang('fr')">FR</button>
      <button class="lang-btn" onclick="setLang('ar')">ع</button>
      <button class="theme-btn" id="themeBtn" onclick="toggleTheme()" aria-label="Toggle theme">
        <span id="themeIcon">☀</span>
      </button>
      <button class="hamburger" id="hamburger" onclick="openMenu()" aria-label="Menu">
        <svg fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
        </svg>
      </button>
    </div>
  </div>
</nav>

<!-- Mobile Menu -->
<div class="mobile-menu" id="mobileMenu">
  <button class="mobile-menu-close" onclick="closeMenu()">✕</button>
  <a href="#about"    onclick="closeMenu()" data-i18n="nav.about">About</a>
  <a href="#skills"   onclick="closeMenu()" data-i18n="nav.skills">Skills</a>
  <a href="#projects" onclick="closeMenu()" data-i18n="nav.projects">Works</a>
  <a href="#contact"  onclick="closeMenu()" data-i18n="nav.contact">Contact</a>
</div>

<!-- ═══ HERO ═══ -->
<section id="hero">
  <div class="hero-orb"></div>
  <div class="container">
    <div class="hero-content">
      <div class="hero-tag" data-i18n="hero.tag">Available for opportunities</div>
      <h1 class="hero-name syne">Sidahmed<br><em>Ettih.</em></h1>
      <p class="hero-desc" data-i18n="hero.desc">
        Full Stack Developer · Cybersecurity Expert · Graphic Designer. I build systems that are fast, secure, and beautiful.
      </p>
      <div class="hero-skills">
        <span class="skill-tag mono">Full Stack Dev</span>
        <span class="skill-tag mono">Cybersecurity</span>
        <span class="skill-tag mono">UI/UX Design</span>
        <span class="skill-tag mono">Video Editing</span>
        <span class="skill-tag mono">Mobile Dev</span>
        <span class="skill-tag mono">IT Expert</span>
      </div>
      <div class="hero-cta">
        <a href="#projects" class="btn-primary syne"   data-i18n="hero.cta.work">View My Work</a>
        <a href="#contact"  class="btn-secondary syne" data-i18n="hero.cta.contact">Get In Touch</a>
      </div>
      <div class="hero-stats">
        <div class="stat-item">
          <div class="stat-number syne">5+</div>
          <div class="stat-label" data-i18n="hero.stat.years">Years Experience</div>
        </div>
        <div class="stat-item">
          <div class="stat-number syne">20+</div>
          <div class="stat-label" data-i18n="hero.stat.projects">Projects Delivered</div>
        </div>
        <div class="stat-item">
          <div class="stat-number syne">4</div>
          <div class="stat-label" data-i18n="hero.stat.skills">Core Disciplines</div>
        </div>
        <div class="stat-item">
          <div class="stat-number syne">∞</div>
          <div class="stat-label" data-i18n="hero.stat.curiosity">Curiosity</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══ ABOUT ═══ -->
<section id="about" class="section">
  <div class="container">
    <div class="about-grid">
      <div class="about-image-wrap reveal">
        <div class="about-image-placeholder">
          <!-- Replace with: <img src="your-photo.jpg" alt="Sidahmed Ettih"> -->
          👤
        </div>
      </div>
      <div>
        <div class="section-label reveal" data-i18n="about.label">About Me</div>
        <h2 class="section-title reveal reveal-delay-1" data-i18n="about.title">
          Building at the intersection of code, security, and design.
        </h2>
        <p class="section-body reveal reveal-delay-2" data-i18n="about.body1">
          I'm a multi-disciplinary technologist from Algeria with deep expertise across full stack development, cybersecurity, graphic design, and video editing. I thrive where disciplines overlap.
        </p>
        <p class="section-body reveal reveal-delay-2" data-i18n="about.body2">
          My experience as an IT Expert at a travel agency sharpened my ability to deliver real solutions under pressure — managing systems, securing data, and designing user experiences that actually work for real people.
        </p>
        <ul class="about-list reveal reveal-delay-3">
          <li data-i18n="about.li1">Based in Algeria, open to remote worldwide</li>
          <li data-i18n="about.li2">Trilingual: Arabic, French, English</li>
          <li data-i18n="about.li3">Passionate about security-first architecture</li>
          <li data-i18n="about.li4">Creator at heart — from UI pixels to full systems</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ═══ SKILLS ═══ -->
<section id="skills" class="section">
  <div class="container">
    <div class="section-label reveal" data-i18n="skills.label">What I Do</div>
    <h2 class="section-title reveal reveal-delay-1" data-i18n="skills.title">Core Disciplines</h2>

    <div class="skills-grid">

      <div class="skill-card reveal">
        <div class="skill-icon">⚡</div>
        <div class="skill-card-title syne" data-i18n="skills.fullstack.title">Full Stack Development</div>
        <div class="skill-card-desc" data-i18n="skills.fullstack.desc">From REST APIs to pixel-perfect frontends. I architect complete web systems that scale.</div>
        <div class="skill-bars">
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>JavaScript / TypeScript</span><span>90%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:90%"></div></div>
          </div>
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>React / Vue / Node</span><span>85%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:85%"></div></div>
          </div>
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>Python / PHP / SQL</span><span>80%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:80%"></div></div>
          </div>
        </div>
      </div>

      <div class="skill-card reveal reveal-delay-1">
        <div class="skill-icon">🔐</div>
        <div class="skill-card-title syne" data-i18n="skills.cyber.title">Cybersecurity</div>
        <div class="skill-card-desc" data-i18n="skills.cyber.desc">Penetration testing, network hardening, secure architecture design, and threat analysis.</div>
        <div class="skill-bars">
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>Network Security</span><span>88%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:88%"></div></div>
          </div>
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>Pen Testing / CTF</span><span>82%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:82%"></div></div>
          </div>
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>Linux / OSINT</span><span>85%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:85%"></div></div>
          </div>
        </div>
      </div>

      <div class="skill-card reveal reveal-delay-2">
        <div class="skill-icon">🎨</div>
        <div class="skill-card-title syne" data-i18n="skills.design.title">Graphic Design & Video</div>
        <div class="skill-card-desc" data-i18n="skills.design.desc">Brand identity, UI/UX design, motion graphics, and professional video editing.</div>
        <div class="skill-bars">
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>Figma / Photoshop</span><span>90%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:90%"></div></div>
          </div>
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>Illustrator / XD</span><span>82%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:82%"></div></div>
          </div>
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>Premiere / After Effects</span><span>78%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:78%"></div></div>
          </div>
        </div>
      </div>

      <div class="skill-card reveal reveal-delay-3">
        <div class="skill-icon">📱</div>
        <div class="skill-card-title syne" data-i18n="skills.mobile.title">Mobile Development</div>
        <div class="skill-card-desc" data-i18n="skills.mobile.desc">Cross-platform mobile applications with clean UX and robust backend integration.</div>
        <div class="skill-bars">
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>React Native</span><span>80%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:80%"></div></div>
          </div>
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>Flutter / Dart</span><span>72%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:72%"></div></div>
          </div>
          <div class="skill-bar-row">
            <div class="skill-bar-label"><span>REST APIs / Firebase</span><span>85%</span></div>
            <div class="skill-bar-track"><div class="skill-bar-fill" style="width:85%"></div></div>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- ═══ PROJECTS ═══ -->
<section id="projects" class="section">
  <div class="container">
    <div class="section-label reveal" data-i18n="projects.label">My Works</div>
    <h2 class="section-title reveal reveal-delay-1" data-i18n="projects.title">Some of my Works</h2>
    <p class="section-body reveal reveal-delay-2" style="max-width:520px;" data-i18n="projects.sub">A selection of things I've built across different disciplines.</p>

    <div class="projects-grid">

      <!-- CARD 1 -->
      <div class="project-card reveal">
        <div class="project-img">
          <div class="project-img-placeholder">🌐</div>
          <div class="project-img-overlay">
            <a href="#" class="project-overlay-btn" data-i18n="projects.view">View Project</a>
          </div>
        </div>
        <div class="project-body">
          <div class="project-type mono" data-i18n="projects.type.web">Web</div>
          <div class="project-title syne" data-i18n="projects.p1.title">Project Name Here</div>
          <div class="project-desc" data-i18n="projects.p1.desc">Add your project description here. What does it do? What problem does it solve? Keep it concise — 2 sentences max.</div>
          <div class="project-tags">
            <span class="project-tag">React</span>
            <span class="project-tag">Node.js</span>
            <span class="project-tag">MongoDB</span>
          </div>
          <div class="project-links">
            <a href="#" class="project-link project-link-primary syne" data-i18n="projects.view">View Project</a>
          </div>
        </div>
      </div>

      <!-- CARD 2 -->
      <div class="project-card reveal reveal-delay-1">
        <div class="project-img">
          <div class="project-img-placeholder">🔒</div>
          <div class="project-img-overlay">
            <a href="#" class="project-overlay-btn" data-i18n="projects.view">View Project</a>
          </div>
        </div>
        <div class="project-body">
          <div class="project-type mono" data-i18n="projects.type.security">Security Tool</div>
          <div class="project-title syne" data-i18n="projects.p2.title">Project Name Here</div>
          <div class="project-desc" data-i18n="projects.p2.desc">Add your project description here. What does it do? What problem does it solve?</div>
          <div class="project-tags">
            <span class="project-tag">Python</span>
            <span class="project-tag">Linux</span>
            <span class="project-tag">Networking</span>
          </div>
          <div class="project-links">
            <a href="#" class="project-link project-link-primary syne" data-i18n="projects.view">View Project</a>
          </div>
        </div>
      </div>

      <!-- CARD 3 -->
      <div class="project-card reveal reveal-delay-2">
        <div class="project-img">
          <div class="project-img-placeholder">🎨</div>
          <div class="project-img-overlay">
            <a href="#" class="project-overlay-btn" data-i18n="projects.view">View Project</a>
          </div>
        </div>
        <div class="project-body">
          <div class="project-type mono" data-i18n="projects.type.design">Design</div>
          <div class="project-title syne" data-i18n="projects.p3.title">Project Name Here</div>
          <div class="project-desc" data-i18n="projects.p3.desc">Add your project description here. What does it do? What problem does it solve?</div>
          <div class="project-tags">
            <span class="project-tag">Figma</span>
            <span class="project-tag">UI Design</span>
            <span class="project-tag">Branding</span>
          </div>
          <div class="project-links">
            <a href="#" class="project-link project-link-primary syne" data-i18n="projects.view">View Project</a>
          </div>
        </div>
      </div>

      <!-- CARD 4 -->
      <div class="project-card reveal">
        <div class="project-img">
          <div class="project-img-placeholder">📱</div>
          <div class="project-img-overlay">
            <a href="#" class="project-overlay-btn" data-i18n="projects.view">View Project</a>
          </div>
        </div>
        <div class="project-body">
          <div class="project-type mono" data-i18n="projects.type.mobile">Mobile</div>
          <div class="project-title syne" data-i18n="projects.p4.title">Project Name Here</div>
          <div class="project-desc" data-i18n="projects.p4.desc">Add your project description here. What does it do? What problem does it solve?</div>
          <div class="project-tags">
            <span class="project-tag">React Native</span>
            <span class="project-tag">Firebase</span>
          </div>
          <div class="project-links">
            <a href="#" class="project-link project-link-primary syne" data-i18n="projects.view">View Project</a>
          </div>
        </div>
      </div>

      <!-- CARD 5 -->
      <div class="project-card reveal reveal-delay-1">
        <div class="project-img">
          <div class="project-img-placeholder">✈️</div>
          <div class="project-img-overlay">
            <a href="#" class="project-overlay-btn" data-i18n="projects.view">View Project</a>
          </div>
        </div>
        <div class="project-body">
          <div class="project-type mono" data-i18n="projects.type.web">Web</div>
          <div class="project-title syne" data-i18n="projects.p5.title">Project Name Here</div>
          <div class="project-desc" data-i18n="projects.p5.desc">Internal IT systems, booking platforms, and security infrastructure built during my time as IT Expert.</div>
          <div class="project-tags">
            <span class="project-tag">PHP</span>
            <span class="project-tag">MySQL</span>
            <span class="project-tag">Security</span>
          </div>
          <div class="project-links">
            <a href="#" class="project-link project-link-primary syne" data-i18n="projects.view">View Project</a>
          </div>
        </div>
      </div>

      <!-- CARD 6 -->
      <div class="project-card reveal reveal-delay-2">
        <div class="project-img">
          <div class="project-img-placeholder">🎬</div>
          <div class="project-img-overlay">
            <a href="#" class="project-overlay-btn" data-i18n="projects.view">View Project</a>
          </div>
        </div>
        <div class="project-body">
          <div class="project-type mono" data-i18n="projects.type.video">Video</div>
          <div class="project-title syne" data-i18n="projects.p6.title">Project Name Here</div>
          <div class="project-desc" data-i18n="projects.p6.desc">Add your video editing / motion graphics project description here.</div>
          <div class="project-tags">
            <span class="project-tag">Premiere Pro</span>
            <span class="project-tag">After Effects</span>
          </div>
          <div class="project-links">
            <a href="#" class="project-link project-link-primary syne" data-i18n="projects.view">View Project</a>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- ═══ CONTACT ═══ -->
<section id="contact" class="section">
  <div class="container">
    <div class="section-label reveal" data-i18n="contact.label">Get In Touch</div>
    <h2 class="section-title reveal reveal-delay-1" data-i18n="contact.title">Let's Build Something Together</h2>

    <div class="contact-card reveal reveal-delay-2">
      <p class="section-body" data-i18n="contact.body">
        Whether it's a web platform, a security audit, or a design project — I'd love to hear about it. No contact form. Just a direct line.
      </p>
      <a href="mailto:sidahmedettih@email.com" class="contact-email">
        sidahmedettih@email.com
      </a>
      <div class="contact-socials">
        <a href="#" class="social-link syne">GitHub</a>
        <a href="#" class="social-link syne">LinkedIn</a>
        <a href="#" class="social-link syne">Behance</a>
        <a href="#" class="social-link syne">Twitter / X</a>
      </div>
    </div>
  </div>
</section>

<!-- ═══ FOOTER ═══ -->
<footer>
  <div class="container">
    <p class="footer-text" data-i18n="footer.text">© 2026 Sidahmed Ettih — Designed & built with care.</p>
  </div>
</footer>

<!-- ═══ JAVASCRIPT ═══ -->
<script>
// ── TRANSLATIONS ──────────────────────────────────────────────
const i18n = {
  en: {
    'nav.about':'About','nav.skills':'Skills','nav.projects':'Works','nav.contact':'Contact',
    'hero.tag':'Available for opportunities',
    'hero.desc':'Full Stack Developer · Cybersecurity Expert · Graphic Designer. I build systems that are fast, secure, and beautiful.',
    'hero.cta.work':'View My Work','hero.cta.contact':'Get In Touch',
    'hero.stat.years':'Years Experience','hero.stat.projects':'Projects Delivered',
    'hero.stat.skills':'Core Disciplines','hero.stat.curiosity':'Curiosity',
    'about.label':'About Me',
    'about.title':'Building at the intersection of code, security, and design.',
    'about.body1':"I'm a multi-disciplinary technologist from Algeria with deep expertise across full stack development, cybersecurity, graphic design, and video editing. I thrive where disciplines overlap.",
    'about.body2':"My experience as an IT Expert at a travel agency sharpened my ability to deliver real solutions under pressure — managing systems, securing data, and designing user experiences that actually work.",
    'about.li1':'Based in Algeria, open to remote worldwide',
    'about.li2':'Trilingual: Arabic, French, English',
    'about.li3':'Passionate about security-first architecture',
    'about.li4':'Creator at heart — from UI pixels to full systems',
    'skills.label':'What I Do','skills.title':'Core Disciplines',
    'skills.fullstack.title':'Full Stack Development',
    'skills.fullstack.desc':'From REST APIs to pixel-perfect frontends. I architect complete web systems that scale.',
    'skills.cyber.title':'Cybersecurity',
    'skills.cyber.desc':'Penetration testing, network hardening, secure architecture design, and threat analysis.',
    'skills.design.title':'Graphic Design & Video',
    'skills.design.desc':'Brand identity, UI/UX design, motion graphics, and professional video editing.',
    'skills.mobile.title':'Mobile Development',
    'skills.mobile.desc':'Cross-platform mobile applications with clean UX and robust backend integration.',
    'projects.label':'My Works','projects.title':'Some of my Works',
    'projects.sub':'A selection of things I\'ve built across different disciplines.',
    'projects.view':'View Project',
    'projects.type.web':'Web','projects.type.security':'Security Tool',
    'projects.type.design':'Design','projects.type.mobile':'Mobile','projects.type.video':'Video',
    'projects.p1.title':'Project Name Here','projects.p1.desc':'Add your project description here. What does it do? What problem does it solve?',
    'projects.p2.title':'Project Name Here','projects.p2.desc':'Add your project description here.',
    'projects.p3.title':'Project Name Here','projects.p3.desc':'Add your project description here.',
    'projects.p4.title':'Project Name Here','projects.p4.desc':'Add your project description here.',
    'projects.p5.title':'Project Name Here','projects.p5.desc':'Internal IT systems and security infrastructure built during my time as IT Expert.',
    'projects.p6.title':'Project Name Here','projects.p6.desc':'Add your video editing / motion graphics project description here.',
    'contact.label':'Get In Touch','contact.title':'Let\'s Build Something Together',
    'contact.body':'Whether it\'s a web platform, a security audit, or a design project — I\'d love to hear about it.',
    'footer.text':'© 2026 Sidahmed Ettih — Designed & built with care.'
  },
  fr: {
    'nav.about':'À propos','nav.skills':'Compétences','nav.projects':'Travaux','nav.contact':'Contact',
    'hero.tag':'Disponible pour des opportunités',
    'hero.desc':'Développeur Full Stack · Expert Cybersécurité · Graphiste. Je construis des systèmes rapides, sécurisés et beaux.',
    'hero.cta.work':'Voir mes projets','hero.cta.contact':'Me contacter',
    'hero.stat.years':'Ans d\'expérience','hero.stat.projects':'Projets livrés',
    'hero.stat.skills':'Disciplines clés','hero.stat.curiosity':'Curiosité',
    'about.label':'À propos',
    'about.title':'À l\'intersection du code, de la sécurité et du design.',
    'about.body1':"Je suis un technologue multidisciplinaire d'Algérie avec une expertise en développement full stack, cybersécurité, design graphique et montage vidéo.",
    'about.body2':"Mon expérience comme Expert IT en agence de voyages m'a appris à livrer des solutions réelles sous pression — gestion des systèmes, sécurisation des données et conception d'interfaces.",
    'about.li1':'Basé en Algérie, ouvert au télétravail mondial',
    'about.li2':'Trilingue : Arabe, Français, Anglais',
    'about.li3':'Passionné par l\'architecture sécurisée',
    'about.li4':'Créateur dans l\'âme — des pixels UI aux systèmes complets',
    'skills.label':'Ce que je fais','skills.title':'Disciplines principales',
    'skills.fullstack.title':'Développement Full Stack',
    'skills.fullstack.desc':'Des APIs REST aux interfaces pixel-perfect. J\'architecture des systèmes web complets qui scalent.',
    'skills.cyber.title':'Cybersécurité',
    'skills.cyber.desc':'Tests d\'intrusion, durcissement réseau, architecture sécurisée et analyse de menaces.',
    'skills.design.title':'Design Graphique & Vidéo',
    'skills.design.desc':'Identité de marque, UI/UX, motion design et montage vidéo professionnel.',
    'skills.mobile.title':'Développement Mobile',
    'skills.mobile.desc':'Applications mobiles cross-platform avec UX soignée et intégration backend robuste.',
    'projects.label':'Mes travaux','projects.title':'Quelques-uns de mes travaux',
    'projects.sub':'Une sélection de réalisations dans différentes disciplines.',
    'projects.view':'Voir le projet',
    'projects.type.web':'Web','projects.type.security':'Outil Sécurité',
    'projects.type.design':'Design','projects.type.mobile':'Mobile','projects.type.video':'Vidéo',
    'projects.p1.title':'Nom du projet','projects.p1.desc':'Ajoutez la description de votre projet ici.',
    'projects.p2.title':'Nom du projet','projects.p2.desc':'Ajoutez la description de votre projet ici.',
    'projects.p3.title':'Nom du projet','projects.p3.desc':'Ajoutez la description de votre projet ici.',
    'projects.p4.title':'Nom du projet','projects.p4.desc':'Ajoutez la description de votre projet ici.',
    'projects.p5.title':'Nom du projet','projects.p5.desc':'Systèmes IT internes construits pendant mon expérience comme expert IT.',
    'projects.p6.title':'Nom du projet','projects.p6.desc':'Ajoutez la description de votre projet vidéo ici.',
    'contact.label':'Me contacter','contact.title':'Construisons quelque chose ensemble',
    'contact.body':'Que ce soit une plateforme web, un audit de sécurité ou un projet design — j\'adorerais en entendre parler.',
    'footer.text':'© 2026 Sidahmed Ettih — Conçu et développé avec soin.'
  },
  ar: {
    'nav.about':'عني','nav.skills':'مهاراتي','nav.projects':'أعمالي','nav.contact':'تواصل',
    'hero.tag':'متاح للفرص المهنية',
    'hero.desc':'مطور ويب متكامل · خبير أمن سيبراني · مصمم جرافيك. أبني أنظمة سريعة وآمنة وجميلة.',
    'hero.cta.work':'اطّلع على أعمالي','hero.cta.contact':'تواصل معي',
    'hero.stat.years':'سنوات خبرة','hero.stat.projects':'مشروع منجز',
    'hero.stat.skills':'تخصصات أساسية','hero.stat.curiosity':'فضول',
    'about.label':'من أنا',
    'about.title':'أعمل عند تقاطع البرمجة والأمن والتصميم.',
    'about.body1':'أنا مطور متعدد التخصصات من الجزائر، أتقن تطوير الويب الكامل، الأمن السيبراني، تصميم الجرافيك، وتحرير الفيديو.',
    'about.body2':'خبرتي كخبير تقنية المعلومات في وكالة سياحية صقلت قدرتي على تقديم حلول حقيقية تحت الضغط — إدارة الأنظمة، تأمين البيانات، وتصميم تجارب مستخدم فعّالة.',
    'about.li1':'مقيم في الجزائر، منفتح على العمل عن بُعد',
    'about.li2':'ثلاثي اللغة: العربية، الفرنسية، الإنجليزية',
    'about.li3':'شغوف بالبنى المعتمدة على الأمن أولاً',
    'about.li4':'مبدع في الجوهر — من البيكسل إلى الأنظمة الكاملة',
    'skills.label':'ما أفعله','skills.title':'التخصصات الأساسية',
    'skills.fullstack.title':'تطوير الويب الكامل',
    'skills.fullstack.desc':'من واجهات برمجة التطبيقات إلى الواجهات الأمامية المتقنة. أصمم أنظمة ويب متكاملة وقابلة للتوسع.',
    'skills.cyber.title':'الأمن السيبراني',
    'skills.cyber.desc':'اختبار الاختراق، تقوية الشبكات، تصميم البنى الآمنة، وتحليل التهديدات.',
    'skills.design.title':'تصميم جرافيك وفيديو',
    'skills.design.desc':'هوية بصرية، تصميم UI/UX، موشن جرافيك، ومونتاج فيديو احترافي.',
    'skills.mobile.title':'تطوير التطبيقات المحمولة',
    'skills.mobile.desc':'تطبيقات موبايل متعددة المنصات بتجربة مستخدم نظيفة وتكامل خلفية متين.',
    'projects.label':'أعمالي','projects.title':'بعض من أعمالي',
    'projects.sub':'مجموعة مختارة من مشاريعي في مختلف التخصصات.',
    'projects.view':'عرض المشروع',
    'projects.type.web':'ويب','projects.type.security':'أداة أمنية',
    'projects.type.design':'تصميم','projects.type.mobile':'موبايل','projects.type.video':'فيديو',
    'projects.p1.title':'اسم المشروع','projects.p1.desc':'أضف وصف مشروعك هنا. ماذا يفعل؟ أي مشكلة يحل؟',
    'projects.p2.title':'اسم المشروع','projects.p2.desc':'أضف وصف مشروعك هنا.',
    'projects.p3.title':'اسم المشروع','projects.p3.desc':'أضف وصف مشروعك هنا.',
    'projects.p4.title':'اسم المشروع','projects.p4.desc':'أضف وصف مشروعك هنا.',
    'projects.p5.title':'اسم المشروع','projects.p5.desc':'أنظمة تقنية داخلية وبنية أمنية أنشأتها خلال فترة عملي كخبير IT.',
    'projects.p6.title':'اسم المشروع','projects.p6.desc':'أضف وصف مشروع الفيديو أو الموشن جرافيك هنا.',
    'contact.label':'تواصل معي','contact.title':'لنبني شيئاً معاً',
    'contact.body':'سواء كان مشروع ويب، تدقيق أمني، أو مشروع تصميم — يسعدني سماع فكرتك.',
    'footer.text':'© 2026 سيد أحمد عطية — مصمم ومبني بعناية.'
  }
};

let currentLang = 'en';

function setLang(lang) {
  currentLang = lang;
  document.documentElement.setAttribute('data-lang', lang);
  document.documentElement.setAttribute('dir', lang === 'ar' ? 'rtl' : 'ltr');
  document.documentElement.setAttribute('lang', lang);

  document.querySelectorAll('[data-i18n]').forEach(el => {
    const key = el.getAttribute('data-i18n');
    if (i18n[lang] && i18n[lang][key]) el.textContent = i18n[lang][key];
  });

  document.querySelectorAll('.lang-btn').forEach(btn => {
    const btnLang = btn.textContent.trim() === 'ع' ? 'ar' : btn.textContent.trim().toLowerCase();
    btn.classList.toggle('active', btnLang === lang);
  });
}

// ── THEME ─────────────────────────────────────────────────────
let darkMode = true;

function toggleTheme() {
  darkMode = !darkMode;
  document.documentElement.setAttribute('data-theme', darkMode ? 'dark' : 'light');
  document.getElementById('themeIcon').textContent = darkMode ? '☀' : '☾';
}

// ── NAVBAR SCROLL ─────────────────────────────────────────────
window.addEventListener('scroll', () => {
  document.getElementById('navbar').classList.toggle('scrolled', window.scrollY > 40);
});

// ── MOBILE MENU ───────────────────────────────────────────────
function openMenu()  { document.getElementById('mobileMenu').classList.add('open');    document.body.style.overflow = 'hidden'; }
function closeMenu() { document.getElementById('mobileMenu').classList.remove('open'); document.body.style.overflow = ''; }

// ── INTERSECTION OBSERVER ─────────────────────────────────────
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      if (entry.target.classList.contains('skill-card')) {
        entry.target.querySelectorAll('.skill-bar-fill').forEach(bar => {
          bar.style.transform = 'scaleX(' + (parseInt(bar.style.width) / 100) + ')';
        });
      }
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.reveal, .skill-card').forEach(el => observer.observe(el));

// ── SMOOTH SCROLL ─────────────────────────────────────────────
document.querySelectorAll('a[href^="#"]').forEach(link => {
  link.addEventListener('click', e => {
    const target = document.querySelector(link.getAttribute('href'));
    if (target) { e.preventDefault(); target.scrollIntoView({ behavior: 'smooth', block: 'start' }); }
  });
});

// ── INIT ──────────────────────────────────────────────────────
setLang('en');
</script>
</body>
</html>
