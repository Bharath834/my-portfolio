/* ── TOKENS ─────────────────────────────────────── */
:root {
  --bg:       #0A0E1A;
  --surface:  #111827;
  --border:   #1E293B;
  --accent:   #6C63FF;
  --accent2:  #22D3EE;
  --text:     #E2E8F0;
  --muted:    #64748B;
  --tag-bg:   #1E1B4B;
  --tag-text: #A5B4FC;
  --serif:    'DM Serif Display', serif;
  --sans:     'Space Grotesk', sans-serif;
  --mono:     'JetBrains Mono', monospace;
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--sans);
  font-size: 16px;
  line-height: 1.6;
  overflow-x: hidden;
}

a { color: inherit; text-decoration: none; }

/* ── NAV ─────────────────────────────────────────── */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  display: flex; align-items: center; justify-content: space-between;
  padding: 1.1rem 5vw;
  background: rgba(10,14,26,0.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}
.nav-logo {
  font-family: var(--mono);
  font-size: 0.9rem;
  color: var(--accent2);
  letter-spacing: 0.05em;
}
.nav-links { display: flex; gap: 2rem; }
.nav-links a {
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--muted);
  letter-spacing: 0.04em;
  text-transform: uppercase;
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--text); }

/* ── HERO ────────────────────────────────────────── */
.hero {
  min-height: 100vh;
  display: flex; align-items: center;
  padding: 8rem 5vw 4rem;
  position: relative;
  overflow: hidden;
}
.hero::before {
  content: '';
  position: absolute; top: -20%; left: 50%;
  width: 700px; height: 700px;
  background: radial-gradient(circle, rgba(108,99,255,0.15) 0%, transparent 70%);
  transform: translateX(-50%);
  pointer-events: none;
}
.hero-inner { max-width: 800px; position: relative; }
.hero-eyebrow {
  font-family: var(--mono);
  font-size: 0.8rem;
  color: var(--accent2);
  letter-spacing: 0.12em;
  text-transform: uppercase;
  margin-bottom: 1.2rem;
  display: flex; align-items: center; gap: 0.7rem;
}
.hero-eyebrow::before {
  content: '';
  display: inline-block;
  width: 32px; height: 1px;
  background: var(--accent2);
}
h1 {
  font-family: var(--serif);
  font-size: clamp(3rem, 6vw, 5.5rem);
  line-height: 1.05;
  color: #fff;
  margin-bottom: 1.5rem;
}
h1 em {
  font-style: italic;
  color: var(--accent);
}
.hero-bio {
  font-size: 1.1rem;
  color: var(--muted);
  max-width: 560px;
  line-height: 1.75;
  margin-bottom: 2.5rem;
}
.hero-cta { display: flex; gap: 1rem; flex-wrap: wrap; }
.btn {
  display: inline-flex; align-items: center; gap: 0.5rem;
  padding: 0.75rem 1.6rem;
  border-radius: 6px;
  font-family: var(--sans);
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  border: none;
}
.btn-primary {
  background: var(--accent);
  color: #fff;
}
.btn-primary:hover { background: #5a51e0; transform: translateY(-1px); }
.btn-outline {
  background: transparent;
  color: var(--text);
  border: 1px solid var(--border);
}
.btn-outline:hover { border-color: var(--accent); color: var(--accent); }

/* stat bar */
.hero-stats {
  display: flex; gap: 2.5rem; flex-wrap: wrap;
  margin-top: 3.5rem;
  padding-top: 2rem;
  border-top: 1px solid var(--border);
}
.stat-num {
  font-family: var(--serif);
  font-size: 2rem;
  color: #fff;
}
.stat-label {
  font-size: 0.75rem;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

/* ── SECTIONS ───────────────────────────────────── */
section { padding: 6rem 5vw; }
.section-eyebrow {
  font-family: var(--mono);
  font-size: 0.75rem;
  color: var(--accent2);
  letter-spacing: 0.12em;
  text-transform: uppercase;
  margin-bottom: 0.6rem;
}
.section-title {
  font-family: var(--serif);
  font-size: clamp(2rem, 3.5vw, 3rem);
  color: #fff;
  margin-bottom: 3rem;
}

/* ── SKILLS ─────────────────────────────────────── */
#skills { background: var(--surface); }
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}
.skill-card {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 1.5rem;
  transition: border-color 0.2s, transform 0.2s;
}
.skill-card:hover { border-color: var(--accent); transform: translateY(-3px); }
.skill-card-title {
  font-family: var(--mono);
  font-size: 0.75rem;
  color: var(--accent);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 0.9rem;
}
.skill-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.tag {
  background: var(--tag-bg);
  color: var(--tag-text);
  font-size: 0.78rem;
  font-family: var(--mono);
  padding: 0.3rem 0.65rem;
  border-radius: 4px;
  font-weight: 500;
}

/* ── EXPERIENCE ─────────────────────────────────── */
.exp-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 2rem;
  position: relative;
  overflow: hidden;
  max-width: 800px;
}
.exp-card::before {
  content: '';
  position: absolute; top: 0; left: 0;
  width: 3px; height: 100%;
  background: linear-gradient(to bottom, var(--accent), var(--accent2));
}
.exp-header {
  display: flex; justify-content: space-between;
  flex-wrap: wrap; gap: 0.5rem; margin-bottom: 0.5rem;
}
.exp-role {
  font-family: var(--serif);
  font-size: 1.35rem;
  color: #fff;
}
.exp-period {
  font-family: var(--mono);
  font-size: 0.78rem;
  color: var(--accent2);
  padding: 0.25rem 0.7rem;
  background: rgba(34,211,238,0.08);
  border-radius: 20px;
  align-self: flex-start;
  white-space: nowrap;
}
.exp-company { font-size: 0.9rem; color: var(--muted); margin-bottom: 1.2rem; }
.exp-bullets { list-style: none; display: flex; flex-direction: column; gap: 0.7rem; }
.exp-bullets li {
  font-size: 0.92rem;
  color: var(--muted);
  padding-left: 1.3rem;
  position: relative;
  line-height: 1.65;
}
.exp-bullets li::before {
  content: '▸';
  position: absolute; left: 0;
  color: var(--accent);
  font-size: 0.7rem;
  top: 0.22rem;
}
.exp-bullets strong { color: var(--text); font-weight: 600; }

/* ── PROJECTS ───────────────────────────────────── */
#projects { background: var(--surface); }
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(330px, 1fr));
  gap: 1.5rem;
}
.project-card {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 1.8rem;
  display: flex; flex-direction: column; gap: 1rem;
  transition: border-color 0.2s, transform 0.2s;
}
.project-card:hover { border-color: var(--accent); transform: translateY(-4px); }
.project-header {
  display: flex; justify-content: space-between; align-items: flex-start;
}
.project-icon {
  width: 40px; height: 40px; border-radius: 8px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.2rem;
}
.project-icon.purple { background: rgba(108,99,255,0.15); }
.project-icon.cyan   { background: rgba(34,211,238,0.1); }
.project-title {
  font-family: var(--serif);
  font-size: 1.2rem;
  color: #fff;
  line-height: 1.25;
}
.project-desc { font-size: 0.88rem; color: var(--muted); line-height: 1.7; }
.project-metric {
  font-family: var(--mono);
  font-size: 0.78rem;
  color: var(--accent2);
  background: rgba(34,211,238,0.06);
  border: 1px solid rgba(34,211,238,0.15);
  padding: 0.4rem 0.8rem;
  border-radius: 6px;
  align-self: flex-start;
}
.project-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; }

/* ── ACHIEVEMENTS ───────────────────────────────── */
.ach-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.2rem;
  max-width: 900px;
}
.ach-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 1.3rem 1.5rem;
  display: flex; align-items: flex-start; gap: 1rem;
  transition: border-color 0.2s;
}
.ach-card:hover { border-color: var(--accent2); }
.ach-icon { font-size: 1.4rem; line-height: 1; flex-shrink: 0; margin-top: 0.1rem; }
.ach-title { font-weight: 600; color: #fff; font-size: 0.92rem; margin-bottom: 0.2rem; }
.ach-sub { font-size: 0.8rem; color: var(--muted); }

/* ── CONTACT ────────────────────────────────────── */
#contact { text-align: center; }
.contact-inner { max-width: 560px; margin: 0 auto; }
.contact-inner .section-title { margin-bottom: 1rem; }
.contact-sub { color: var(--muted); margin-bottom: 2rem; font-size: 0.95rem; }
.contact-links { display: flex; flex-wrap: wrap; justify-content: center; gap: 1rem; }
.contact-link {
  display: inline-flex; align-items: center; gap: 0.5rem;
  padding: 0.7rem 1.4rem;
  border: 1px solid var(--border);
  border-radius: 6px;
  font-size: 0.88rem;
  font-family: var(--mono);
  color: var(--muted);
  transition: all 0.2s;
}
.contact-link:hover { border-color: var(--accent); color: var(--accent); }

/* ── FOOTER ─────────────────────────────────────── */
footer {
  border-top: 1px solid var(--border);
  text-align: center;
  padding: 1.5rem 5vw;
  font-size: 0.78rem;
  color: var(--muted);
  font-family: var(--mono);
}

/* ── SCROLL FADE-IN ─────────────────────────────── */
.fade-up { opacity: 0; transform: translateY(24px); transition: opacity 0.6s ease, transform 0.6s ease; }
.fade-up.visible { opacity: 1; transform: none; }

/* ── MOBILE ─────────────────────────────────────── */
@media (max-width: 640px) {
  .nav-links { display: none; }
  .hero-stats { gap: 1.5rem; }
  .exp-header { flex-direction: column; }
}
