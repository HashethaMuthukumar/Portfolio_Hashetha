[index.html](https://github.com/user-attachments/files/28484780/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Hashetha Muthukumar — Data Analyst & ML Engineer</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,300&display=swap" rel="stylesheet"/>
<style>
/* ── RESET & TOKENS ───────────────────────────────────── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --ink:      #0D1117;
  --ink-2:    #3A3F4A;
  --ink-3:    #6B7280;
  --paper:    #F9F7F4;
  --paper-2:  #F0EDE8;
  --paper-3:  #E5E0D8;
  --accent:   #1B3A5C;
  --accent-2: #2D5A8E;
  --gold:     #C8933A;
  --gold-2:   #E8B96A;
  --green:    #2A6041;
  --red:      #8B2A2A;

  --ff-display: 'DM Serif Display', Georgia, serif;
  --ff-body:    'DM Sans', system-ui, sans-serif;

  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out:   cubic-bezier(0.4, 0, 0.2, 1);
}

html { scroll-behavior: smooth; }

body {
  font-family: var(--ff-body);
  background: var(--paper);
  color: var(--ink);
  line-height: 1.6;
  overflow-x: hidden;
}

/* ── GRAIN OVERLAY ───────────────────────────────────── */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 1000;
  opacity: 0.6;
}

/* ── SCROLLBAR ───────────────────────────────────────── */
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: var(--paper-2); }
::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 3px; }

/* ── NAVIGATION ──────────────────────────────────────── */
nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  padding: 0 2.5rem;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: rgba(249, 247, 244, 0.85);
  backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--paper-3);
  transition: box-shadow 0.3s var(--ease-in-out);
}
nav.scrolled { box-shadow: 0 2px 20px rgba(13,17,23,0.08); }
.nav-logo {
  font-family: var(--ff-display);
  font-size: 1.15rem;
  color: var(--accent);
  letter-spacing: 0.01em;
  text-decoration: none;
}
.nav-links {
  display: flex;
  gap: 2rem;
  list-style: none;
}
.nav-links a {
  font-size: 0.82rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--ink-2);
  text-decoration: none;
  position: relative;
  transition: color 0.2s;
}
.nav-links a::after {
  content: '';
  position: absolute;
  bottom: -3px; left: 0;
  width: 0; height: 1.5px;
  background: var(--gold);
  transition: width 0.3s var(--ease-out-expo);
}
.nav-links a:hover { color: var(--accent); }
.nav-links a:hover::after { width: 100%; }

/* ── HERO ─────────────────────────────────────────────── */
.hero {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  padding: 100px 5vw 60px;
  gap: 4rem;
  position: relative;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 80% 60% at 70% 40%, rgba(27,58,92,0.06) 0%, transparent 70%),
    radial-gradient(ellipse 50% 50% at 10% 80%, rgba(200,147,58,0.05) 0%, transparent 60%);
  pointer-events: none;
}

/* Decorative grid lines */
.hero-bg::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(27,58,92,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(27,58,92,0.04) 1px, transparent 1px);
  background-size: 60px 60px;
}

.hero-content { position: relative; z-index: 1; }

.hero-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 1.25rem;
  opacity: 0;
  animation: fadeUp 0.8s var(--ease-out-expo) 0.2s forwards;
}
.hero-eyebrow::before {
  content: '';
  display: block;
  width: 28px; height: 1.5px;
  background: var(--gold);
}

.hero-name {
  font-family: var(--ff-display);
  font-size: clamp(2.8rem, 5vw, 4.2rem);
  line-height: 1.05;
  color: var(--accent);
  letter-spacing: -0.01em;
  margin-bottom: 0.75rem;
  opacity: 0;
  animation: fadeUp 0.8s var(--ease-out-expo) 0.35s forwards;
}
.hero-name em {
  font-style: italic;
  color: var(--gold);
}

.hero-title {
  font-size: 1.05rem;
  font-weight: 300;
  color: var(--ink-2);
  margin-bottom: 1.5rem;
  opacity: 0;
  animation: fadeUp 0.8s var(--ease-out-expo) 0.5s forwards;
}
.hero-title strong { font-weight: 600; color: var(--accent); }

.hero-bio {
  font-size: 0.92rem;
  color: var(--ink-3);
  max-width: 480px;
  line-height: 1.75;
  margin-bottom: 2.25rem;
  opacity: 0;
  animation: fadeUp 0.8s var(--ease-out-expo) 0.65s forwards;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  opacity: 0;
  animation: fadeUp 0.8s var(--ease-out-expo) 0.8s forwards;
}

.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.75rem;
  background: var(--accent);
  color: #fff;
  font-size: 0.83rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  text-decoration: none;
  border-radius: 2px;
  transition: background 0.2s, transform 0.2s, box-shadow 0.2s;
  box-shadow: 0 4px 16px rgba(27,58,92,0.22);
}
.btn-primary:hover {
  background: var(--accent-2);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(27,58,92,0.3);
}

.btn-secondary {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.75rem;
  background: transparent;
  color: var(--accent);
  font-size: 0.83rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  text-decoration: none;
  border: 1.5px solid var(--accent);
  border-radius: 2px;
  transition: all 0.2s;
}
.btn-secondary:hover {
  background: var(--accent);
  color: #fff;
  transform: translateY(-2px);
}

/* Hero stats */
.hero-stats {
  display: flex;
  gap: 2.5rem;
  margin-top: 2.5rem;
  padding-top: 2rem;
  border-top: 1px solid var(--paper-3);
  opacity: 0;
  animation: fadeUp 0.8s var(--ease-out-expo) 0.95s forwards;
}
.stat-item {}
.stat-number {
  font-family: var(--ff-display);
  font-size: 1.9rem;
  color: var(--accent);
  line-height: 1;
}
.stat-number span { font-size: 1rem; color: var(--gold); }
.stat-label { font-size: 0.75rem; color: var(--ink-3); margin-top: 3px; letter-spacing: 0.04em; }

/* Hero visual panel */
.hero-visual {
  position: relative;
  z-index: 1;
  opacity: 0;
  animation: fadeLeft 1s var(--ease-out-expo) 0.4s forwards;
}

.profile-card {
  background: #fff;
  border: 1px solid var(--paper-3);
  border-radius: 4px;
  padding: 2rem;
  box-shadow: 0 8px 40px rgba(13,17,23,0.08), 0 2px 8px rgba(13,17,23,0.04);
  position: relative;
}
.profile-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--accent), var(--gold));
  border-radius: 4px 4px 0 0;
}

.profile-avatar {
  width: 72px; height: 72px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  display: flex; align-items: center; justify-content: center;
  font-family: var(--ff-display);
  font-size: 1.6rem;
  color: #fff;
  margin-bottom: 1rem;
  letter-spacing: 0.02em;
}

.profile-info h3 {
  font-family: var(--ff-display);
  font-size: 1.1rem;
  color: var(--accent);
  margin-bottom: 0.2rem;
}
.profile-info p {
  font-size: 0.8rem;
  color: var(--ink-3);
  margin-bottom: 1.25rem;
}

.profile-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}
.badge {
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  padding: 0.28rem 0.65rem;
  border-radius: 2px;
}
.badge-blue { background: rgba(27,58,92,0.1); color: var(--accent); }
.badge-gold { background: rgba(200,147,58,0.12); color: #8B6020; }
.badge-green { background: rgba(42,96,65,0.1); color: var(--green); }

.profile-contact { display: flex; flex-direction: column; gap: 0.6rem; }
.contact-row {
  display: flex; align-items: center; gap: 0.6rem;
  font-size: 0.8rem; color: var(--ink-2);
}
.contact-icon {
  width: 28px; height: 28px;
  background: var(--paper-2);
  border-radius: 4px;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.contact-icon svg { width: 14px; height: 14px; }

.profile-gpa-bar {
  margin-top: 1.5rem;
  padding-top: 1.25rem;
  border-top: 1px solid var(--paper-2);
}
.gpa-label {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: var(--ink-3);
  margin-bottom: 0.5rem;
}
.gpa-label strong { color: var(--accent); font-weight: 600; }
.gpa-track {
  height: 6px;
  background: var(--paper-2);
  border-radius: 3px;
  overflow: hidden;
}
.gpa-fill {
  height: 100%;
  width: 91.25%;
  background: linear-gradient(90deg, var(--accent), var(--gold));
  border-radius: 3px;
  animation: growWidth 1.2s var(--ease-out-expo) 1.2s both;
}

/* ── SECTIONS COMMON ─────────────────────────────────── */
section { padding: 5rem 5vw; }
section:nth-child(even) { background: var(--paper-2); }

.section-header {
  display: flex;
  align-items: flex-end;
  gap: 1.25rem;
  margin-bottom: 3rem;
}
.section-num {
  font-family: var(--ff-display);
  font-size: 3rem;
  color: var(--paper-3);
  line-height: 1;
  letter-spacing: -0.03em;
  user-select: none;
}
.section-label {}
.section-eyebrow {
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 0.25rem;
}
.section-title {
  font-family: var(--ff-display);
  font-size: 2rem;
  color: var(--accent);
  line-height: 1.1;
}

/* ── SKILLS ──────────────────────────────────────────── */
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.25rem;
}
.skill-category {
  background: #fff;
  border: 1px solid var(--paper-3);
  border-radius: 4px;
  padding: 1.5rem;
  position: relative;
  overflow: hidden;
  transition: transform 0.25s var(--ease-out-expo), box-shadow 0.25s;
}
.skill-category:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(13,17,23,0.08);
}
.skill-category::before {
  content: '';
  position: absolute;
  top: 0; left: 0;
  width: 3px; height: 100%;
}
.skill-category:nth-child(1)::before { background: var(--accent); }
.skill-category:nth-child(2)::before { background: var(--gold); }
.skill-category:nth-child(3)::before { background: var(--green); }
.skill-category:nth-child(4)::before { background: #7B4EA6; }
.skill-category:nth-child(5)::before { background: #2A7080; }

.skill-cat-title {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--ink-3);
  margin-bottom: 1rem;
}
.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}
.skill-tag {
  font-size: 0.78rem;
  font-weight: 500;
  padding: 0.3rem 0.7rem;
  background: var(--paper);
  border: 1px solid var(--paper-3);
  border-radius: 2px;
  color: var(--ink-2);
  transition: all 0.15s;
}
.skill-tag:hover {
  background: var(--accent);
  color: #fff;
  border-color: var(--accent);
}

/* ── EXPERIENCE ──────────────────────────────────────── */
.timeline { position: relative; }
.timeline::before {
  content: '';
  position: absolute;
  left: 16px; top: 8px; bottom: 0;
  width: 1.5px;
  background: linear-gradient(to bottom, var(--accent), transparent);
}
.timeline-item {
  display: grid;
  grid-template-columns: 48px 1fr;
  gap: 1.5rem;
  margin-bottom: 2.5rem;
}
.timeline-dot {
  width: 14px; height: 14px;
  border-radius: 50%;
  background: var(--accent);
  border: 3px solid var(--paper);
  box-shadow: 0 0 0 2px var(--accent);
  margin-top: 6px;
  flex-shrink: 0;
  justify-self: center;
}
.timeline-card {
  background: #fff;
  border: 1px solid var(--paper-3);
  border-radius: 4px;
  padding: 1.75rem;
  box-shadow: 0 2px 8px rgba(13,17,23,0.04);
  transition: transform 0.25s, box-shadow 0.25s;
}
.timeline-card:hover {
  transform: translateX(4px);
  box-shadow: 0 8px 24px rgba(13,17,23,0.08);
}
.timeline-meta {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
  gap: 0.5rem;
}
.timeline-role {
  font-family: var(--ff-display);
  font-size: 1.1rem;
  color: var(--accent);
}
.timeline-date {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  color: var(--gold);
  background: rgba(200,147,58,0.1);
  padding: 0.2rem 0.6rem;
  border-radius: 2px;
}
.timeline-company {
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--ink-2);
  margin-bottom: 0.25rem;
}
.timeline-location {
  font-size: 0.77rem;
  color: var(--ink-3);
  margin-bottom: 1rem;
}
.timeline-bullets { list-style: none; }
.timeline-bullets li {
  font-size: 0.85rem;
  color: var(--ink-2);
  padding: 0.35rem 0;
  padding-left: 1.1rem;
  position: relative;
  line-height: 1.6;
  border-bottom: 1px solid var(--paper-2);
}
.timeline-bullets li:last-child { border-bottom: none; }
.timeline-bullets li::before {
  content: '';
  position: absolute;
  left: 0; top: 13px;
  width: 5px; height: 5px;
  border-radius: 50%;
  background: var(--gold);
}
.timeline-bullets li strong { color: var(--accent); font-weight: 600; }

/* ── PROJECTS ────────────────────────────────────────── */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 1.5rem;
}
.project-card {
  background: #fff;
  border: 1px solid var(--paper-3);
  border-radius: 4px;
  padding: 1.75rem;
  position: relative;
  overflow: hidden;
  transition: transform 0.3s var(--ease-out-expo), box-shadow 0.3s;
  display: flex;
  flex-direction: column;
}
.project-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 40px rgba(13,17,23,0.1);
}
.project-card::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0; right: 0;
  height: 2px;
  opacity: 0;
  transition: opacity 0.3s;
}
.project-card:hover::after { opacity: 1; }
.project-card:nth-child(1)::after { background: linear-gradient(90deg, var(--accent), var(--gold)); }
.project-card:nth-child(2)::after { background: linear-gradient(90deg, #7B4EA6, #2A7080); }
.project-card:nth-child(3)::after { background: linear-gradient(90deg, var(--green), var(--gold)); }
.project-card:nth-child(4)::after { background: linear-gradient(90deg, var(--accent-2), var(--green)); }

.project-num {
  font-family: var(--ff-display);
  font-size: 0.8rem;
  color: var(--paper-3);
  letter-spacing: 0.1em;
  margin-bottom: 0.75rem;
}
.project-title {
  font-family: var(--ff-display);
  font-size: 1.15rem;
  color: var(--accent);
  margin-bottom: 0.4rem;
  line-height: 1.3;
}
.project-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
  margin-bottom: 1rem;
}
.stack-tag {
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 0.2rem 0.5rem;
  background: var(--paper);
  border: 1px solid var(--paper-3);
  color: var(--ink-3);
  border-radius: 2px;
}
.project-bullets {
  list-style: none;
  flex: 1;
}
.project-bullets li {
  font-size: 0.82rem;
  color: var(--ink-2);
  padding: 0.3rem 0 0.3rem 1rem;
  position: relative;
  line-height: 1.6;
}
.project-bullets li::before {
  content: '→';
  position: absolute;
  left: 0;
  color: var(--gold);
  font-size: 0.75rem;
  top: 0.35rem;
}
.project-bullets li strong { color: var(--accent); }
.project-metric {
  display: flex;
  gap: 1rem;
  margin-top: 1.25rem;
  padding-top: 1rem;
  border-top: 1px solid var(--paper-2);
}
.metric-pill {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--green);
  background: rgba(42,96,65,0.08);
  padding: 0.25rem 0.6rem;
  border-radius: 2px;
  letter-spacing: 0.04em;
}

/* ── EDUCATION ───────────────────────────────────────── */
.edu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 1.25rem;
}
.edu-card {
  background: #fff;
  border: 1px solid var(--paper-3);
  border-radius: 4px;
  padding: 1.75rem;
  position: relative;
  overflow: hidden;
}
.edu-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 3px;
}
.edu-card:nth-child(1)::before { background: linear-gradient(90deg, var(--accent), var(--gold)); }
.edu-card:nth-child(2)::before { background: linear-gradient(90deg, var(--paper-3), var(--paper-3)); }

.edu-degree {
  font-family: var(--ff-display);
  font-size: 1.1rem;
  color: var(--accent);
  margin-bottom: 0.3rem;
}
.edu-school {
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--ink-2);
  margin-bottom: 0.15rem;
}
.edu-location { font-size: 0.78rem; color: var(--ink-3); margin-bottom: 1rem; }
.edu-meta {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
  margin-bottom: 1rem;
}
.edu-pill {
  font-size: 0.72rem;
  font-weight: 600;
  padding: 0.25rem 0.65rem;
  border-radius: 2px;
}
.edu-pill-blue { background: rgba(27,58,92,0.1); color: var(--accent); }
.edu-pill-gold { background: rgba(200,147,58,0.12); color: #8B6020; }
.edu-courses-label {
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--ink-3);
  margin-bottom: 0.5rem;
}
.edu-courses {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
}
.course-tag {
  font-size: 0.72rem;
  padding: 0.22rem 0.55rem;
  background: var(--paper);
  border: 1px solid var(--paper-3);
  color: var(--ink-2);
  border-radius: 2px;
}

/* ── CERTIFICATIONS ──────────────────────────────────── */
.certs-list { display: flex; flex-direction: column; gap: 1rem; }
.cert-card {
  background: #fff;
  border: 1px solid var(--paper-3);
  border-radius: 4px;
  padding: 1.25rem 1.5rem;
  display: flex;
  align-items: center;
  gap: 1.25rem;
  transition: transform 0.2s, box-shadow 0.2s;
}
.cert-card:hover {
  transform: translateX(4px);
  box-shadow: 0 4px 16px rgba(13,17,23,0.06);
}
.cert-icon {
  width: 44px; height: 44px;
  border-radius: 4px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.2rem;
  flex-shrink: 0;
}
.cert-icon-blue { background: rgba(27,58,92,0.1); }
.cert-icon-gold { background: rgba(200,147,58,0.1); }
.cert-icon-purple { background: rgba(123,78,166,0.1); }

.cert-info { flex: 1; }
.cert-name {
  font-weight: 600;
  font-size: 0.9rem;
  color: var(--accent);
  margin-bottom: 0.15rem;
}
.cert-issuer { font-size: 0.78rem; color: var(--ink-3); }
.cert-status {
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  padding: 0.25rem 0.65rem;
  border-radius: 2px;
}
.status-progress { background: rgba(42,96,65,0.1); color: var(--green); }
.status-planned { background: rgba(200,147,58,0.1); color: #8B6020; }

/* ── ACHIEVEMENTS ────────────────────────────────────── */
.achieve-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
}
.achieve-card {
  background: #fff;
  border: 1px solid var(--paper-3);
  border-radius: 4px;
  padding: 1.5rem;
  display: flex;
  gap: 1rem;
  align-items: flex-start;
  transition: transform 0.2s, box-shadow 0.2s;
}
.achieve-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 24px rgba(13,17,23,0.06);
}
.achieve-icon {
  font-size: 1.4rem;
  flex-shrink: 0;
  margin-top: 2px;
}
.achieve-text {}
.achieve-title {
  font-weight: 600;
  font-size: 0.88rem;
  color: var(--accent);
  margin-bottom: 0.3rem;
}
.achieve-desc { font-size: 0.8rem; color: var(--ink-3); line-height: 1.6; }

/* ── FOOTER ──────────────────────────────────────────── */
footer {
  background: var(--accent);
  color: rgba(255,255,255,0.7);
  padding: 3rem 5vw;
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: center;
  gap: 2rem;
}
.footer-brand {
  font-family: var(--ff-display);
  font-size: 1.4rem;
  color: #fff;
  margin-bottom: 0.4rem;
}
.footer-sub { font-size: 0.8rem; }
.footer-links {
  display: flex;
  gap: 1rem;
}
.footer-link {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.6);
  text-decoration: none;
  padding: 0.5rem 0.9rem;
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 2px;
  transition: all 0.2s;
}
.footer-link:hover {
  color: #fff;
  border-color: rgba(255,255,255,0.5);
  background: rgba(255,255,255,0.06);
}

/* ── ANIMATIONS ──────────────────────────────────────── */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes fadeLeft {
  from { opacity: 0; transform: translateX(32px); }
  to   { opacity: 1; transform: translateX(0); }
}
@keyframes growWidth {
  from { width: 0; }
}

/* Scroll reveal */
.reveal {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.7s var(--ease-out-expo), transform 0.7s var(--ease-out-expo);
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* ── RESPONSIVE ──────────────────────────────────────── */
@media (max-width: 900px) {
  .hero {
    grid-template-columns: 1fr;
    padding-top: 100px;
    gap: 2.5rem;
  }
  .hero-visual { order: -1; }
  .profile-card { max-width: 420px; }
  nav { padding: 0 1.5rem; }
  .nav-links { gap: 1.25rem; }
  footer { grid-template-columns: 1fr; }
}
@media (max-width: 600px) {
  .nav-links { display: none; }
  section { padding: 3.5rem 1.25rem; }
  .hero { padding: 90px 1.25rem 40px; }
  .hero-stats { gap: 1.5rem; }
  .footer-links { flex-wrap: wrap; }
}
</style>
</head>
<body>

<!-- NAVIGATION -->
<nav id="navbar">
  <a href="#" class="nav-logo">Hashetha M.</a>
  <ul class="nav-links">
    <li><a href="#skills">Skills</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#education">Education</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-bg"></div>

  <div class="hero-content">
    <div class="hero-eyebrow">Available for full-time roles &amp; internships · May 2026</div>
    <h1 class="hero-name">Hashetha<br/><em>Muthukumar</em></h1>
    <p class="hero-title">
      <strong>Data Analyst</strong> · Business Intelligence Analyst · Junior Data Scientist
    </p>
    <p class="hero-bio">
      M.S. Computer Science candidate at the University of Illinois Springfield with hands-on experience in ETL pipeline optimization, SQL-driven KPI reporting, predictive modeling, and interactive dashboard development. Passionate about turning raw data into measurable business impact.
    </p>
    <div class="hero-actions">
      <a href="mailto:hashetha@gmail.com?subject=Opportunity%20for%20Hashetha%20Muthukumar" class="btn-primary" target="_blank" rel="noopener">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
        Get In Touch
      </a>
      <a href="https://linkedin.com/in/hashethamuthukumar2026" target="_blank" class="btn-secondary">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/></svg>
        LinkedIn
      </a>
    </div>
    <div class="hero-stats">
      <div class="stat-item">
        <div class="stat-number">50K<span>+</span></div>
        <div class="stat-label">Records Analyzed</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">30<span>%</span></div>
        <div class="stat-label">ETL Efficiency Gain</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">4</div>
        <div class="stat-label">ML Projects</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">3.65</div>
        <div class="stat-label">GPA / 4.0</div>
      </div>
    </div>
  </div>

  <div class="hero-visual">
    <div class="profile-card">
      <div class="profile-avatar">HM</div>
      <div class="profile-info">
        <h3>Hashetha Muthukumar</h3>
        <p>Springfield, IL</p>
      </div>
      <div class="profile-badges">
        <span class="badge badge-blue">Data Analytics</span>
        <span class="badge badge-blue">Business Intelligence</span>
        <span class="badge badge-gold">Machine Learning</span>
        <span class="badge badge-gold">ETL Pipelines</span>
        <span class="badge badge-green">Power BI</span>
        <span class="badge badge-green">Tableau</span>
        <span class="badge badge-blue">Python · SQL</span>
        <span class="badge badge-gold">NLP · GenAI</span>
      </div>
      <div class="profile-contact">
        <div class="contact-row">
          <div class="contact-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="var(--accent)" stroke-width="2"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
          </div>
          hashetha@gmail.com
        </div>
        <div class="contact-row">
          <div class="contact-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="var(--accent)" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12 19.79 19.79 0 0 1 1.61 3.4 2 2 0 0 1 3.6 1.22h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L7.91 8.96a16 16 0 0 0 6.13 6.13l.93-.93a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
          </div>
          (217) 572-0066
        </div>
        <div class="contact-row">
          <div class="contact-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="var(--accent)" stroke-width="2"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"/></svg>
          </div>
          github.com/HashethaMuthukumar
        </div>
      </div>
      <div class="profile-gpa-bar">
        <div class="gpa-label"><span>GPA</span><strong>3.65 / 4.0</strong></div>
        <div class="gpa-track"><div class="gpa-fill"></div></div>
      </div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <div class="section-header reveal">
    <div class="section-num">01</div>
    <div class="section-label">
      <div class="section-eyebrow">Technical Expertise</div>
      <div class="section-title">Skills & Technologies</div>
    </div>
  </div>
  <div class="skills-grid">
    <div class="skill-category reveal">
      <div class="skill-cat-title">Languages & Querying</div>
      <div class="skill-tags">
        <span class="skill-tag">Python</span><span class="skill-tag">SQL</span><span class="skill-tag">R</span>
        <span class="skill-tag">Pandas</span><span class="skill-tag">NumPy</span><span class="skill-tag">Scikit-learn</span>
        <span class="skill-tag">Matplotlib</span><span class="skill-tag">Seaborn</span>
        <span class="skill-tag">CTEs & Window Functions</span>
      </div>
    </div>
    <div class="skill-category reveal">
      <div class="skill-cat-title">BI & Visualization</div>
      <div class="skill-tags">
        <span class="skill-tag">Power BI</span><span class="skill-tag">Tableau</span>
        <span class="skill-tag">Looker</span><span class="skill-tag">Google Data Studio</span>
        <span class="skill-tag">Plotly</span><span class="skill-tag">Excel</span>
        <span class="skill-tag">Power Query</span><span class="skill-tag">Pivot Tables</span>
      </div>
    </div>
    <div class="skill-category reveal">
      <div class="skill-cat-title">Databases & ETL</div>
      <div class="skill-tags">
        <span class="skill-tag">MongoDB</span><span class="skill-tag">MySQL</span>
        <span class="skill-tag">PostgreSQL</span><span class="skill-tag">ETL Pipelines</span>
        <span class="skill-tag">Data Warehousing</span><span class="skill-tag">Data Modeling</span>
        <span class="skill-tag">Data Governance</span><span class="skill-tag">AWS S3/EC2</span>
      </div>
    </div>
    <div class="skill-category reveal">
      <div class="skill-cat-title">Machine Learning & AI</div>
      <div class="skill-tags">
        <span class="skill-tag">Regression</span><span class="skill-tag">Classification</span>
        <span class="skill-tag">Feature Engineering</span><span class="skill-tag">Predictive Modeling</span>
        <span class="skill-tag">NLP</span><span class="skill-tag">Generative AI</span>
        <span class="skill-tag">LLMs</span><span class="skill-tag">Model Evaluation</span>
      </div>
    </div>
    <div class="skill-category reveal">
      <div class="skill-cat-title">Analytics & Methods</div>
      <div class="skill-tags">
        <span class="skill-tag">A/B Testing</span><span class="skill-tag">Hypothesis Testing</span>
        <span class="skill-tag">Statistical Inference</span><span class="skill-tag">EDA</span>
        <span class="skill-tag">KPI Reporting</span><span class="skill-tag">Stakeholder Reporting</span>
        <span class="skill-tag">Agile/Scrum</span><span class="skill-tag">Self-Service Analytics</span>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="section-header reveal">
    <div class="section-num">02</div>
    <div class="section-label">
      <div class="section-eyebrow">Work History</div>
      <div class="section-title">Professional Experience</div>
    </div>
  </div>
  <div class="timeline">
    <div class="timeline-item reveal">
      <div class="timeline-dot"></div>
      <div class="timeline-card">
        <div class="timeline-meta">
          <div class="timeline-role">Data Analytics Intern</div>
          <div class="timeline-date">Jun 2024 – Jul 2024</div>
        </div>
        <div class="timeline-company">Edvoy Technologies</div>
        <div class="timeline-location">📍 Chennai, India</div>
        <ul class="timeline-bullets">
          <li>Performed EDA and preprocessing on <strong>50,000+ student records</strong> using Python (Pandas, NumPy) and MongoDB, surfacing enrollment patterns that drove measurable <strong>business impact</strong> across 3 regional markets.</li>
          <li>Optimized <strong>ETL pipelines and data pipelines</strong>, reducing retrieval time by <strong>30%</strong> and query runtime by <strong>40%</strong>, enabling near-real-time KPI reporting for business stakeholders.</li>
          <li>Built <strong>interactive Power BI dashboards</strong> consolidating enrollment, engagement, and retention KPIs, driving data-driven decision-making for operations and product teams.</li>
          <li>Automated data cleansing workflows, cutting <strong>25% of manual effort</strong> and improving data quality and governance for downstream analytics.</li>
          <li>Translated <strong>business requirements</strong> from cross-functional stakeholders into SQL-based reports in an <strong>Agile environment</strong>, supporting stakeholder management across engineering, operations, and business units.</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-header reveal">
    <div class="section-num">03</div>
    <div class="section-label">
      <div class="section-eyebrow">Portfolio</div>
      <div class="section-title">Featured Projects</div>
    </div>
  </div>
  <div class="projects-grid">

    <div class="project-card reveal">
      <div class="project-num">Project 01</div>
      <div class="project-title">Customer Churn Prediction Platform</div>
      <div class="project-stack">
        <span class="stack-tag">Python</span><span class="stack-tag">SQL</span>
        <span class="stack-tag">Scikit-learn</span><span class="stack-tag">Power BI</span>
      </div>
      <ul class="project-bullets">
        <li>Engineered a churn prediction <strong>data pipeline</strong> on 80,000+ customer records using feature engineering, logistic regression, and random forest.</li>
        <li>Applied <strong>A/B testing</strong> on retention messaging segments; delivered Power BI dashboard surfacing churn risk scores and segment KPIs.</li>
      </ul>
      <div class="project-metric">
        <span class="metric-pill">88% Recall</span>
        <span class="metric-pill">15% Churn Reduction</span>
      </div>
    </div>

    <div class="project-card reveal">
      <div class="project-num">Project 02</div>
      <div class="project-title">GenAI Business Intelligence Assistant</div>
      <div class="project-stack">
        <span class="stack-tag">Python</span><span class="stack-tag">LLMs</span>
        <span class="stack-tag">NLP</span><span class="stack-tag">REST APIs</span>
      </div>
      <ul class="project-bullets">
        <li>Built a natural-language BI assistant using <strong>LLM integration and NLP</strong> that translates business questions into SQL queries, enabling self-service analytics.</li>
        <li>Designed a <strong>RAG-based retrieval layer</strong> over structured datasets, achieving 91% query accuracy for non-technical stakeholders.</li>
      </ul>
      <div class="project-metric">
        <span class="metric-pill">91% Query Accuracy</span>
        <span class="metric-pill">Hours → 30 Seconds</span>
      </div>
    </div>

    <div class="project-card reveal">
      <div class="project-num">Project 03</div>
      <div class="project-title">Retail Sales Analysis Dashboard</div>
      <div class="project-stack">
        <span class="stack-tag">Python</span><span class="stack-tag">SQL</span>
        <span class="stack-tag">Tableau</span><span class="stack-tag">ETL</span>
      </div>
      <ul class="project-bullets">
        <li>Built an end-to-end <strong>ETL pipeline</strong> on 100,000+ retail transactions, normalizing data across product, region, and time dimensions.</li>
        <li>Applied <strong>SQL window functions and A/B testing</strong> to identify top-performing SKUs and seasonal demand peaks across 8 product categories.</li>
      </ul>
      <div class="project-metric">
        <span class="metric-pill">100K+ Transactions</span>
        <span class="metric-pill">40% Better Visibility</span>
      </div>
    </div>

    <div class="project-card reveal">
      <div class="project-num">Project 04</div>
      <div class="project-title">Job Market Intelligence Platform</div>
      <div class="project-stack">
        <span class="stack-tag">Python</span><span class="stack-tag">NLP</span>
        <span class="stack-tag">SQL</span><span class="stack-tag">Data Viz</span>
      </div>
      <ul class="project-bullets">
        <li>Scraped, cleaned, and analyzed <strong>10,000+ job postings across 15 industries</strong> using NLP-based keyword extraction.</li>
        <li>Mapped in-demand skills by role and region, producing actionable career intelligence reports and reducing manual research time by 60%.</li>
      </ul>
      <div class="project-metric">
        <span class="metric-pill">10K+ Postings</span>
        <span class="metric-pill">60% Time Saved</span>
      </div>
    </div>

  </div>
</section>

<!-- EDUCATION -->
<section id="education">
  <div class="section-header reveal">
    <div class="section-num">04</div>
    <div class="section-label">
      <div class="section-eyebrow">Academic Background</div>
      <div class="section-title">Education</div>
    </div>
  </div>
  <div class="edu-grid">
    <div class="edu-card reveal">
      <div class="edu-degree">M.S. in Computer Science</div>
      <div class="edu-school">University of Illinois Springfield</div>
      <div class="edu-location">📍 Springfield, Illinois</div>
      <div class="edu-meta">
        <span class="edu-pill edu-pill-blue">Aug 2024 – May 2026</span>
        <span class="edu-pill edu-pill-gold">GPA: 3.65 / 4.0</span>
      </div>
      <div class="edu-courses-label">Relevant Coursework</div>
      <div class="edu-courses">
        <span class="course-tag">Machine Learning</span>
        <span class="course-tag">Database Systems</span>
        <span class="course-tag">Data Mining</span>
        <span class="course-tag">Statistical Computing</span>
        <span class="course-tag">Algorithms</span>
      </div>
    </div>
    <div class="edu-card reveal">
      <div class="edu-degree">B.S. in Computer Applications</div>
      <div class="edu-school">Stella Maris College</div>
      <div class="edu-location">📍 Chennai, India</div>
      <div class="edu-meta">
        <span class="edu-pill edu-pill-blue">Graduated Apr 2024</span>
      </div>
    </div>
  </div>
</section>

<!-- CERTIFICATIONS -->
<section>
  <div class="section-header reveal">
    <div class="section-num">05</div>
    <div class="section-label">
      <div class="section-eyebrow">Professional Development</div>
      <div class="section-title">Certifications</div>
    </div>
  </div>
  <div class="certs-list" style="max-width:680px">
    <div class="cert-card reveal">
      <div class="cert-icon cert-icon-blue">🔵</div>
      <div class="cert-info">
        <div class="cert-name">Google Data Analytics Professional Certificate</div>
        <div class="cert-issuer">Google · Coursera</div>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-icon cert-icon-gold">🟡</div>
      <div class="cert-info">
        <div class="cert-name">Microsoft Power BI Data Analyst (PL-300)</div>
        <div class="cert-issuer">Microsoft</div>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-icon cert-icon-purple">🟣</div>
      <div class="cert-info">
        <div class="cert-name">IBM Data Science Professional Certificate</div>
        <div class="cert-issuer">IBM · Coursera</div>
      </div>
    </div>
  </div>
</section>

<!-- ACHIEVEMENTS -->
<section id="achievements">
  <div class="section-header reveal">
    <div class="section-num">06</div>
    <div class="section-label">
      <div class="section-eyebrow">Recognition & Leadership</div>
      <div class="section-title">Achievements</div>
    </div>
  </div>
  <div class="achieve-grid">
    <div class="achieve-card reveal">
      <div class="achieve-icon">🏆</div>
      <div class="achieve-text">
        <div class="achieve-title">Academic Conference Presenter</div>
        <div class="achieve-desc">Presented research on "Comparative Analysis of ML Models in Heart Disease Prediction" and "Artificial Intelligence and Its Societal Impact" at academic conferences.</div>
      </div>
    </div>
    <div class="achieve-card reveal">
      <div class="achieve-icon">🤝</div>
      <div class="achieve-text">
        <div class="achieve-title">Community Education Volunteer</div>
        <div class="achieve-desc">Volunteered with BHUMI & NSS, leading computer literacy and robotics workshops for 200+ school students across Chennai.</div>
      </div>
    </div>
    <div class="achieve-card reveal">
      <div class="achieve-icon">📊</div>
      <div class="achieve-text">
        <div class="achieve-title">Analytics Leadership Recognition</div>
        <div class="achieve-desc">Recognized for leadership and initiative in data analysis and visualization projects during undergraduate studies at Stella Maris College.</div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER / CONTACT -->
<footer id="contact">
  <div>
    <div class="footer-brand">Hashetha Muthukumar</div>
    <div class="footer-sub">Data Analyst · BI Analyst · Junior Data Scientist · Open to full-time roles &amp; internships from May 2026</div>
  </div>
  <div class="footer-links">
    <a href="mailto:hashetha@gmail.com?subject=Opportunity%20for%20Hashetha%20Muthukumar" class="footer-link" target="_blank" rel="noopener">
      <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
      Email
    </a>
    <a href="https://linkedin.com/in/hashethamuthukumar2026" target="_blank" class="footer-link">
      <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/></svg>
      LinkedIn
    </a>
    <a href="https://github.com/HashethaMuthukumar" target="_blank" class="footer-link">
      <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"/></svg>
      GitHub
    </a>
  </div>
</footer>

<script>
// Nav scroll effect
const navbar = document.getElementById('navbar');
window.addEventListener('scroll', () => {
  navbar.classList.toggle('scrolled', window.scrollY > 20);
});

// Scroll reveal
const reveals = document.querySelectorAll('.reveal');
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry, i) => {
    if (entry.isIntersecting) {
      // Stagger children in same parent
      const siblings = entry.target.parentElement.querySelectorAll('.reveal');
      let delay = 0;
      siblings.forEach((sib, idx) => {
        if (sib === entry.target) delay = idx * 80;
      });
      setTimeout(() => {
        entry.target.classList.add('visible');
      }, delay);
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });

reveals.forEach(el => observer.observe(el));

// Smooth active nav highlighting
const sections = document.querySelectorAll('section[id]');
const navLinks = document.querySelectorAll('.nav-links a');
window.addEventListener('scroll', () => {
  let current = '';
  sections.forEach(s => {
    if (window.scrollY >= s.offsetTop - 100) current = s.getAttribute('id');
  });
  navLinks.forEach(a => {
    a.style.color = a.getAttribute('href') === '#' + current ? 'var(--accent)' : '';
  });
});
</script>
</body>
</html>
