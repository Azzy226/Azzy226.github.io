<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Terry Freeman</title>
<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Oswald:wght@300;400;600;700&family=Courier+Prime:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0e14;
    --paper: #0d1219;
    --grid: rgba(55, 140, 200, 0.08);
    --grid-strong: rgba(55, 140, 200, 0.18);
    --blue: #3eb8f0;
    --blue-dim: #1a6a96;
    --cyan: #00e5ff;
    --orange: #ff6b2b;
    --white: #d8eaf5;
    --dim: #4a6a80;
    --stamp: rgba(255, 107, 43, 0.85);
    --line: rgba(62, 184, 240, 0.3);
    --font-mono: 'Share Tech Mono', monospace;
    --font-head: 'Oswald', sans-serif;
    --font-body: 'Courier Prime', monospace;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background-color: var(--bg);
    color: var(--white);
    font-family: var(--font-body);
    overflow-x: hidden;
    cursor: crosshair;
  }

  /* ── BLUEPRINT GRID BACKGROUND ── */
  .grid-bg {
    position: fixed;
    inset: 0;
    z-index: 0;
    pointer-events: none;
    background-image:
      linear-gradient(var(--grid) 1px, transparent 1px),
      linear-gradient(90deg, var(--grid) 1px, transparent 1px),
      linear-gradient(var(--grid-strong) 1px, transparent 1px),
      linear-gradient(90deg, var(--grid-strong) 1px, transparent 1px);
    background-size: 20px 20px, 20px 20px, 100px 100px, 100px 100px;
  }

  .grid-bg::after {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse at 50% 0%, rgba(10,14,20,0) 0%, rgba(10,14,20,0.6) 100%);
  }

  /* ── HEADER / NAV ── */
  header {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    background: rgba(10, 14, 20, 0.92);
    border-bottom: 1px solid var(--line);
    backdrop-filter: blur(8px);
  }

  .header-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 2rem;
    height: 56px;
  }

  .logo {
    display: flex;
    align-items: baseline;
    gap: 0.6rem;
  }

  .logo-handle {
    font-family: var(--font-head);
    font-size: 1.5rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    color: var(--cyan);
    text-transform: uppercase;
  }

  .logo-sub {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    color: var(--dim);
    letter-spacing: 0.08em;
  }

  .nav-links {
    display: flex;
    list-style: none;
    gap: 2rem;
  }

  .nav-links a {
    font-family: var(--font-mono);
    font-size: 0.72rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--dim);
    text-decoration: none;
    transition: color 0.2s;
    position: relative;
  }

  .nav-links a::before {
    content: '//';
    margin-right: 4px;
    opacity: 0;
    transition: opacity 0.2s;
    color: var(--cyan);
  }

  .nav-links a:hover { color: var(--cyan); }
  .nav-links a:hover::before { opacity: 1; }

  .nav-indicator {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    color: var(--blue-dim);
    border: 1px solid var(--blue-dim);
    padding: 2px 8px;
  }

  /* ── SECTIONS COMMON ── */
  section {
    position: relative;
    z-index: 1;
    max-width: 1400px;
    margin: 0 auto;
    padding: 6rem 2rem 4rem;
  }

  .section-label {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--orange);
    display: flex;
    align-items: center;
    gap: 0.8rem;
    margin-bottom: 0.6rem;
  }

  .section-label::before {
    content: '';
    display: inline-block;
    width: 32px;
    height: 1px;
    background: var(--orange);
  }

  .section-label::after {
    content: '';
    display: inline-block;
    width: 6px;
    height: 6px;
    border: 1px solid var(--orange);
    transform: rotate(45deg);
  }

  .section-title {
    font-family: var(--font-head);
    font-size: clamp(2rem, 4vw, 3.2rem);
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--white);
    line-height: 1;
    margin-bottom: 0.4rem;
  }

  .section-title span { color: var(--blue); }

  .section-rule {
    height: 1px;
    background: linear-gradient(90deg, var(--line) 0%, transparent 80%);
    margin: 1.5rem 0 3rem;
  }

  /* ── HERO ── */
  #hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding-top: 80px;
    position: relative;
    z-index: 1;
  }

  .hero-tag {
    font-family: var(--font-mono);
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    color: var(--blue-dim);
    margin-bottom: 1.2rem;
    display: flex;
    align-items: center;
    gap: 1rem;
  }

  .hero-tag::before {
    content: '';
    width: 60px;
    height: 1px;
    background: var(--blue-dim);
  }

  .hero-name {
    font-family: var(--font-head);
    font-size: clamp(3rem, 8vw, 7rem);
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    line-height: 0.9;
    color: var(--white);
    margin-bottom: 0.2rem;
  }

  .hero-handle {
    font-family: var(--font-head);
    font-size: clamp(1.5rem, 4vw, 3.5rem);
    font-weight: 300;
    text-transform: uppercase;
    letter-spacing: 0.18em;
    color: var(--cyan);
    margin-bottom: 2rem;
    display: flex;
    align-items: center;
    gap: 1rem;
  }

  .hero-handle::before { content: '[ '; opacity: 0.4; }
  .hero-handle::after { content: ' ]'; opacity: 0.4; }

  .hero-desc {
    font-family: var(--font-body);
    font-size: 1rem;
    color: var(--dim);
    max-width: 560px;
    line-height: 1.8;
    border-left: 2px solid var(--blue-dim);
    padding-left: 1.2rem;
    margin-bottom: 3rem;
  }

  .hero-stats {
    display: flex;
    gap: 3rem;
    flex-wrap: wrap;
  }

  .stat {
    display: flex;
    flex-direction: column;
    gap: 0.2rem;
  }

  .stat-num {
    font-family: var(--font-head);
    font-size: 2rem;
    font-weight: 600;
    color: var(--blue);
    line-height: 1;
  }

  .stat-label {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--dim);
  }

  .hero-corner {
    position: absolute;
    bottom: 3rem;
    right: 2rem;
    font-family: var(--font-mono);
    font-size: 0.6rem;
    color: var(--blue-dim);
    text-align: right;
    line-height: 1.8;
  }

  /* Drawing corner marks */
  .corner-mark {
    position: absolute;
    width: 20px;
    height: 20px;
  }
  .corner-mark.tl { top: 80px; left: 2rem; border-top: 1px solid var(--blue-dim); border-left: 1px solid var(--blue-dim); }
  .corner-mark.tr { top: 80px; right: 2rem; border-top: 1px solid var(--blue-dim); border-right: 1px solid var(--blue-dim); }
  .corner-mark.bl { bottom: 2rem; left: 2rem; border-bottom: 1px solid var(--blue-dim); border-left: 1px solid var(--blue-dim); }
  .corner-mark.br { bottom: 2rem; right: 2rem; border-bottom: 1px solid var(--blue-dim); border-right: 1px solid var(--blue-dim); }

  /* ── ABOUT ── */
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: start;
  }

  .about-text p {
    font-size: 0.95rem;
    color: var(--white);
    line-height: 1.9;
    margin-bottom: 1.2rem;
    opacity: 0.85;
  }

  .spec-sheet {
    border: 1px solid var(--line);
    padding: 1.5rem;
    position: relative;
  }

  .spec-sheet::before {
    content: 'SPEC SHEET — REV.01';
    position: absolute;
    top: -0.5rem;
    left: 1rem;
    background: var(--bg);
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.15em;
    color: var(--blue-dim);
    padding: 0 0.4rem;
  }

  .spec-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.6rem 0;
    border-bottom: 1px solid rgba(62, 184, 240, 0.08);
    gap: 1rem;
  }

  .spec-row:last-child { border-bottom: none; }

  .spec-key {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--dim);
    white-space: nowrap;
  }

  .spec-val {
    font-family: var(--font-mono);
    font-size: 0.75rem;
    color: var(--blue);
    text-align: right;
  }

  .skill-bar-wrap {
    margin-top: 2rem;
  }

  .skill-item {
    margin-bottom: 1rem;
  }

  .skill-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 0.3rem;
  }

  .skill-name {
    font-family: var(--font-mono);
    font-size: 0.68rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--white);
  }

  .skill-pct {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    color: var(--blue-dim);
  }

  .skill-track {
    height: 3px;
    background: rgba(62, 184, 240, 0.12);
    position: relative;
    overflow: hidden;
  }

  .skill-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--blue-dim), var(--cyan));
    position: relative;
    transition: width 1.5s cubic-bezier(0.4, 0, 0.2, 1);
  }

  /* ── PROJECT CARDS ── */
  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 1.5rem;
  }

  .project-card {
    border: 1px solid var(--line);
    background: rgba(13, 18, 25, 0.8);
    padding: 1.5rem;
    position: relative;
    transition: border-color 0.2s, transform 0.2s;
    overflow: hidden;
    cursor: pointer;
  }

  .project-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--cyan), var(--blue));
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s;
  }

  .project-card:hover { border-color: var(--blue); transform: translateY(-2px); }
  .project-card:hover::before { transform: scaleX(1); }

  .card-stamp {
    position: absolute;
    top: 0.8rem;
    right: 0.8rem;
    font-family: var(--font-mono);
    font-size: 0.55rem;
    letter-spacing: 0.1em;
    color: var(--orange);
    border: 1px solid var(--orange);
    padding: 2px 6px;
    opacity: 0.7;
  }

  .card-id {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.15em;
    color: var(--blue-dim);
    margin-bottom: 0.6rem;
  }

  .card-title {
    font-family: var(--font-head);
    font-size: 1.2rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--white);
    margin-bottom: 0.6rem;
    line-height: 1.2;
  }

  .card-desc {
    font-size: 0.82rem;
    color: var(--dim);
    line-height: 1.7;
    margin-bottom: 1.2rem;
  }

  .card-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-bottom: 1.2rem;
  }

  .tag {
    font-family: var(--font-mono);
    font-size: 0.58rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--blue);
    border: 1px solid var(--blue-dim);
    padding: 2px 8px;
    background: rgba(62, 184, 240, 0.04);
  }

  .card-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-top: 1px solid rgba(62, 184, 240, 0.08);
    padding-top: 0.8rem;
  }

  .card-status {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.1em;
    display: flex;
    align-items: center;
    gap: 0.4rem;
  }

  .status-dot {
    width: 5px;
    height: 5px;
    border-radius: 50%;
    background: var(--cyan);
    box-shadow: 0 0 6px var(--cyan);
    animation: pulse 2s infinite;
  }

  .status-dot.inactive { background: var(--dim); box-shadow: none; animation: none; }
  .status-dot.wip { background: var(--orange); box-shadow: 0 0 6px var(--orange); }

  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
  }

  .card-link {
    font-family: var(--font-mono);
    font-size: 0.62rem;
    color: var(--cyan);
    text-decoration: none;
    letter-spacing: 0.1em;
    transition: color 0.2s;
  }

  .card-link:hover { color: var(--white); }

  /* ── UPLOAD ZONE ── */
  .upload-section {
    margin-top: 3rem;
    border: 1px solid var(--line);
    padding: 2rem;
    position: relative;
  }

  .upload-section::before {
    content: 'FILE UPLOAD — ENGINEERING ASSETS';
    position: absolute;
    top: -0.5rem;
    left: 1rem;
    background: var(--bg);
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.15em;
    color: var(--blue-dim);
    padding: 0 0.4rem;
  }

  .upload-zone {
    border: 2px dashed var(--blue-dim);
    padding: 3rem;
    text-align: center;
    transition: border-color 0.2s, background 0.2s;
    cursor: pointer;
  }

  .upload-zone:hover, .upload-zone.dragover {
    border-color: var(--cyan);
    background: rgba(0, 229, 255, 0.03);
  }

  .upload-icon {
    font-size: 2rem;
    margin-bottom: 0.8rem;
    color: var(--blue-dim);
  }

  .upload-label {
    font-family: var(--font-mono);
    font-size: 0.75rem;
    letter-spacing: 0.1em;
    color: var(--dim);
    margin-bottom: 0.4rem;
  }

  .upload-types {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.08em;
    color: var(--blue-dim);
  }

  #file-input { display: none; }

  .uploaded-files {
    margin-top: 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
  }

  .file-entry {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0.6rem 1rem;
    background: rgba(62, 184, 240, 0.04);
    border: 1px solid rgba(62, 184, 240, 0.1);
    font-family: var(--font-mono);
    font-size: 0.7rem;
  }

  .file-name { color: var(--white); }
  .file-size { color: var(--dim); }
  .file-type { color: var(--cyan); letter-spacing: 0.08em; }

  /* ── CYBER ARCHITECTURE ── */
  .arch-diagram {
    border: 1px solid var(--line);
    padding: 2rem;
    margin-bottom: 2rem;
    position: relative;
    min-height: 320px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .arch-diagram::before {
    content: 'NETWORK ARCHITECTURE — DRAFT 001';
    position: absolute;
    top: -0.5rem;
    left: 1rem;
    background: var(--bg);
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.15em;
    color: var(--blue-dim);
    padding: 0 0.4rem;
  }

  /* SVG architecture diagram */
  .arch-svg {
    width: 100%;
    max-width: 760px;
  }

  .arch-node {
    fill: rgba(10,14,20,0.9);
    stroke: var(--blue);
    stroke-width: 1;
  }

  .arch-node.critical { stroke: var(--orange); }
  .arch-node.external { stroke: var(--dim); stroke-dasharray: 4,2; }

  .arch-line {
    stroke: var(--blue-dim);
    stroke-width: 1;
    fill: none;
  }

  .arch-line.encrypted {
    stroke: var(--cyan);
    stroke-dasharray: 6,3;
    animation: dash 2s linear infinite;
  }

  @keyframes dash {
    to { stroke-dashoffset: -9; }
  }

  .arch-text {
    font-family: var(--font-mono);
    font-size: 9px;
    fill: var(--white);
    text-anchor: middle;
  }

  .arch-label {
    font-family: var(--font-mono);
    font-size: 7px;
    fill: var(--dim);
    text-anchor: middle;
  }

  .cyber-cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1.2rem;
  }

  .cyber-card {
    border: 1px solid var(--line);
    padding: 1.2rem;
    position: relative;
    background: rgba(13, 18, 25, 0.6);
  }

  .cyber-card-icon {
    font-size: 1.4rem;
    margin-bottom: 0.6rem;
    display: block;
  }

  .cyber-card-title {
    font-family: var(--font-head);
    font-size: 0.95rem;
    font-weight: 600;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--blue);
    margin-bottom: 0.5rem;
  }

  .cyber-card-text {
    font-size: 0.78rem;
    color: var(--dim);
    line-height: 1.7;
  }

  /* ── CONTACT ── */
  .contact-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: start;
  }

  .contact-form {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .form-group {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
  }

  .form-label {
    font-family: var(--font-mono);
    font-size: 0.62rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--dim);
  }

  .form-input, .form-textarea {
    background: rgba(13, 18, 25, 0.8);
    border: 1px solid var(--line);
    color: var(--white);
    font-family: var(--font-mono);
    font-size: 0.82rem;
    padding: 0.7rem 1rem;
    outline: none;
    transition: border-color 0.2s;
    width: 100%;
  }

  .form-input:focus, .form-textarea:focus {
    border-color: var(--cyan);
  }

  .form-textarea {
    min-height: 120px;
    resize: vertical;
  }

  .btn-submit {
    background: transparent;
    border: 1px solid var(--cyan);
    color: var(--cyan);
    font-family: var(--font-mono);
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    padding: 0.9rem 2rem;
    cursor: pointer;
    transition: background 0.2s, color 0.2s;
    align-self: flex-start;
  }

  .btn-submit:hover {
    background: var(--cyan);
    color: var(--bg);
  }

  .contact-info {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .contact-item {
    display: flex;
    flex-direction: column;
    gap: 0.2rem;
    border-left: 2px solid var(--blue-dim);
    padding-left: 1rem;
  }

  .contact-item-label {
    font-family: var(--font-mono);
    font-size: 0.58rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--dim);
  }

  .contact-item-val {
    font-family: var(--font-mono);
    font-size: 0.82rem;
    color: var(--blue);
  }

  .availability {
    margin-top: 2rem;
    border: 1px solid var(--line);
    padding: 1.2rem;
    position: relative;
  }

  .availability::before {
    content: 'CURRENT STATUS';
    position: absolute;
    top: -0.5rem;
    left: 1rem;
    background: var(--bg);
    font-family: var(--font-mono);
    font-size: 0.58rem;
    letter-spacing: 0.15em;
    color: var(--blue-dim);
    padding: 0 0.4rem;
  }

  .avail-status {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    font-family: var(--font-mono);
    font-size: 0.75rem;
    color: var(--cyan);
  }

  /* ── FOOTER ── */
  footer {
    position: relative;
    z-index: 1;
    border-top: 1px solid var(--line);
    padding: 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    max-width: 1400px;
    margin: 0 auto;
  }

  .footer-left {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    letter-spacing: 0.1em;
    color: var(--blue-dim);
    line-height: 1.8;
  }

  .footer-right {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    color: var(--blue-dim);
    text-align: right;
    line-height: 1.8;
  }

  /* ── DRAWING ANNOTATIONS ── */
  .annotation {
    position: absolute;
    font-family: var(--font-mono);
    font-size: 0.58rem;
    color: var(--blue-dim);
    display: flex;
    align-items: center;
    gap: 0.4rem;
    pointer-events: none;
  }

  .annotation::before {
    content: '▶';
    font-size: 0.4rem;
  }

  /* ── SECTION DIVIDER ── */
  .divider {
    position: relative;
    z-index: 1;
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 2rem;
    display: flex;
    align-items: center;
    gap: 1rem;
  }

  .divider-line {
    flex: 1;
    height: 1px;
    background: var(--line);
  }

  .divider-mark {
    font-family: var(--font-mono);
    font-size: 0.58rem;
    letter-spacing: 0.1em;
    color: var(--blue-dim);
  }

  /* ── SCROLL INDICATOR ── */
  .scroll-hint {
    position: absolute;
    bottom: 2rem;
    left: 50%;
    transform: translateX(-50%);
    font-family: var(--font-mono);
    font-size: 0.58rem;
    letter-spacing: 0.15em;
    color: var(--dim);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.4rem;
    animation: float 2.5s ease-in-out infinite;
  }

  .scroll-hint::after {
    content: '';
    width: 1px;
    height: 30px;
    background: linear-gradient(to bottom, var(--dim), transparent);
  }

  @keyframes float {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(6px); }
  }

  /* ── TOAST ── */
  .toast {
    position: fixed;
    bottom: 2rem;
    right: 2rem;
    background: var(--paper);
    border: 1px solid var(--cyan);
    font-family: var(--font-mono);
    font-size: 0.68rem;
    letter-spacing: 0.08em;
    color: var(--cyan);
    padding: 0.8rem 1.2rem;
    z-index: 999;
    transform: translateY(4rem);
    opacity: 0;
    transition: transform 0.3s, opacity 0.3s;
  }

  .toast.show { transform: translateY(0); opacity: 1; }

  /* ── RESPONSIVE ── */
  @media (max-width: 768px) {
    .nav-links { display: none; }
    .about-grid, .contact-grid { grid-template-columns: 1fr; gap: 2rem; }
    .hero-name { font-size: clamp(2.5rem, 10vw, 4rem); }
  }

  /* ── FADE IN ANIMATIONS ── */
  .fade-up {
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .fade-up.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .fade-up:nth-child(2) { transition-delay: 0.1s; }
  .fade-up:nth-child(3) { transition-delay: 0.2s; }
  .fade-up:nth-child(4) { transition-delay: 0.3s; }

  /* title bar mimicry */
  .titlebar {
    background: rgba(8,12,18,0.95);
    border-bottom: 1px solid rgba(62,184,240,0.1);
    padding: 0.3rem 2rem;
    display: flex;
    align-items: center;
    gap: 2rem;
    position: relative;
    z-index: 1;
    font-family: var(--font-mono);
    font-size: 0.58rem;
    letter-spacing: 0.1em;
    color: var(--blue-dim);
    flex-wrap: wrap;
  }

  .titlebar-item { display: flex; gap: 0.4rem; }
  .titlebar-key { color: var(--dim); }
  .titlebar-val { color: var(--blue); }
</style>
</head>
<body>

<div class="grid-bg"></div>

<!-- TOP TITLEBAR -->
<div class="titlebar">
  <div class="titlebar-item"><span class="titlebar-key">PROJ:</span><span class="titlebar-val">FREEMANI_PORTFOLIO</span></div>
  <div class="titlebar-item"><span class="titlebar-key">REV:</span><span class="titlebar-val">001</span></div>
  <div class="titlebar-item"><span class="titlebar-key">SCALE:</span><span class="titlebar-val">1:1</span></div>
  <div class="titlebar-item"><span class="titlebar-key">DATE:</span><span class="titlebar-val" id="today-date"></span></div>
  <div class="titlebar-item"><span class="titlebar-key">DRAWN BY:</span><span class="titlebar-val">T.FREEMAN / </span></div>
  <div class="titlebar-item"><span class="titlebar-key">SHEET:</span><span class="titlebar-val">1 OF 1</span></div>
</div>

<!-- HEADER -->
<header>
  <div class="header-inner">
    <div class="logo">
      <span class="logo-handle"></span>
      <span class="logo-sub">// Terry Freeman</span>
    </div>
    <ul class="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#software">Software</a></li>
      <li><a href="#cyber">Cyber</a></li>
      <li><a href="#engineering">Engineering</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <span class="nav-indicator">OPEN TO WORK</span>
  </div>
</header>

<!-- HERO -->
<section id="hero">
  <div class="corner-mark tl"></div>
  <div class="corner-mark tr"></div>
  <div class="corner-mark bl"></div>
  <div class="corner-mark br"></div>

  <div class="hero-tag">PORTFOLIO // CYBER ARCHITECT + ENGINEER + DEVELOPER</div>
  <div class="hero-name">Terry<br>Freeman</div>
  <div class="hero-handle"></div>
  <p class="hero-desc">
    Designing systems that are both impenetrable and intelligible. Building at the intersection of cybersecurity architecture, software development, and mechanical engineering — where structure meets strategy.
  </p>
  <div class="hero-stats">
    <div class="stat"><span class="stat-num">3</span><span class="stat-label">Core Disciplines</span></div>
    <div class="stat"><span class="stat-num">∞</span><span class="stat-label">Lines of Intent</span></div>
    <div class="stat"><span class="stat-num">01</span><span class="stat-label">End Goal: Cyber Architect</span></div>
  </div>

  <div class="hero-corner">
    FREEMAN PORTFOLIO SYSTEM<br>
    BLUEPRINT EDITION<br>
    ALL RIGHTS RESERVED
  </div>

  <div class="scroll-hint">SCROLL</div>
</section>

<!-- DIVIDER -->
<div class="divider"><div class="divider-line"></div><div class="divider-mark">§ 01 — ABOUT</div><div class="divider-line"></div></div>

<!-- ABOUT -->
<section id="about">
  <div class="section-label">About</div>
  <h2 class="section-title">Who Is <span>Terry Freeman</span></h2>
  <div class="section-rule"></div>

  <div class="about-grid">
    <div class="about-text fade-up">
      <p>
        I'm Terry Freeman — a multi-disciplinary builder with a singular long-term goal: becoming a Cyber Security Architect. I approach security the way an engineer approaches a structure: every component must be intentional, load-bearing, and failure-tolerant.
      </p>
      <p>
        My background spans software development, application design, and mechanical/CAD engineering. I believe the best security architects understand not just code and networks, but physical systems, design constraints, and the human factors that run through all of them.
      </p>
      <p>
        Whether I'm designing a network topology, building a GUI application, or modeling a mechanical assembly — I'm always thinking about architecture: how pieces fit, where failure lives, and how to make the whole more resilient than its parts.
      </p>

      <!-- =====================================================
           SKILL BARS — EDIT HERE
           To change a skill: update BOTH the % in the <span>
           AND the width:XX% in the style on the same bar.
           Example: change 75% to 90% in both spots.
           ===================================================== -->
      <div class="skill-bar-wrap" style="margin-top:2rem;">

        <!-- SKILL 1 — change "xx%" in both places below -->
        <div class="skill-item">
          <div class="skill-header"><span class="skill-name">Software Development</span><span class="skill-pct">70%</span></div>
          <div class="skill-track"><div class="skill-fill" style="width:70%"></div></div>
        </div>

        <!-- SKILL 2 — change "xx%" in both places below -->
        <div class="skill-item">
          <div class="skill-header"><span class="skill-name">Cybersecurity Concepts</span><span class="skill-pct">75%</span></div>
          <div class="skill-track"><div class="skill-fill" style="width:75%"></div></div>
        </div>

        <!-- SKILL 3 — change "xx%" in both places below -->
        <div class="skill-item">
          <div class="skill-header"><span class="skill-name">SolidWorks / CAD</span><span class="skill-pct">13%</span></div>
          <div class="skill-track"><div class="skill-fill" style="width:13%"></div></div>
        </div>

        <!-- SKILL 4 — change "xx%" in both places below -->
        <div class="skill-item">
          <div class="skill-header"><span class="skill-name">GUI / App Design</span><span class="skill-pct">55%</span></div>
          <div class="skill-track"><div class="skill-fill" style="width:55%"></div></div>
        </div>

        <!-- SKILL 5 — change "xx%" in both places below -->
        <div class="skill-item">
          <div class="skill-header"><span class="skill-name">Network Architecture</span><span class="skill-pct">85%</span></div>
          <div class="skill-track"><div class="skill-fill" style="width:63%"></div></div>
        </div>

        <!-- ADD MORE SKILLS: copy any block above and paste here -->

      </div>
    </div>

    <div class="spec-sheet fade-up">
      <div class="spec-row"><span class="spec-key">Full Name</span><span class="spec-val">Terry Freeman</span></div>
      <div class="spec-row"><span class="spec-key">Handle</span><span class="spec-val">AzAbove</span></div>
      <div class="spec-row"><span class="spec-key">Target Role</span><span class="spec-val">Cyber Architect</span></div>
      <div class="spec-row"><span class="spec-key">CAD Tool</span><span class="spec-val">SolidWorks (Primary)</span></div>
      <div class="spec-row"><span class="spec-key">Also Explored</span><span class="spec-val">AutoCAD, Inventor, Fusion, Revit, Other CAD applications.</span></div>
      <div class="spec-row"><span class="spec-key">Status</span><span class="spec-val" style="color:var(--cyan)">Active // Building</span></div>
      <div class="spec-row"><span class="spec-key">Focus</span><span class="spec-val">Security Architecture</span></div>
      <div class="spec-row"><span class="spec-key">Mindset</span><span class="spec-val">Systems Thinker</span></div>
      <div class="spec-row"><span class="spec-key">Longterm Goal</span><span class="spec-val" style="color:var(--orange)">3D CAD Portfolio World</span></div>
    </div>
  </div>
</section>

<!-- DIVIDER -->
<div class="divider"><div class="divider-line"></div><div class="divider-mark">§ 02 — SOFTWARE</div><div class="divider-line"></div></div>

<!-- SOFTWARE -->
<section id="software">
  <div class="section-label">Software Development</div>
  <h2 class="section-title">Code & <span>Applications</span></h2>
  <div class="section-rule"></div>

  <div class="projects-grid">
    <div class="project-card fade-up">
      <span class="card-stamp">ACTIVE</span>
      <div class="card-id">SW-001</div>
      <div class="card-title">Project Placeholder One</div>
      <div class="card-desc">Add your project description here. What problem does it solve? What stack did you use? What were the interesting challenges?</div>
      <div class="card-tags">
        <span class="tag">Python</span>
        <span class="tag">GUI</span>
        <span class="tag">Add Tags</span>
      </div>
      <div class="card-footer">
        <div class="card-status"><div class="status-dot"></div><span style="color:var(--dim)">LIVE</span></div>
        <a href="#" class="card-link">VIEW →</a>
      </div>
    </div>

    <div class="project-card fade-up">
      <span class="card-stamp">WIP</span>
      <div class="card-id">SW-002</div>
      <div class="card-title">Project Placeholder Two</div>
      <div class="card-desc">Your second software project. Replace all placeholder cards with your real work — tools, scripts, apps, dashboards, anything you've built.</div>
      <div class="card-tags">
        <span class="tag">JavaScript</span>
        <span class="tag">React</span>
        <span class="tag">Node</span>
      </div>
      <div class="card-footer">
        <div class="card-status"><div class="status-dot wip"></div><span style="color:var(--dim)">IN PROGRESS</span></div>
        <a href="#" class="card-link">VIEW →</a>
      </div>
    </div>

    <div class="project-card fade-up">
      <span class="card-stamp">COMPLETE</span>
      <div class="card-id">SW-003</div>
      <div class="card-title">GUI Application</div>
      <div class="card-desc">Showcase your GUI work here. Screenshots, demo links, or embed a video. This slot is for any desktop or web app interface you've designed and built.</div>
      <div class="card-tags">
        <span class="tag">Tkinter</span>
        <span class="tag">Electron</span>
        <span class="tag">UX</span>
      </div>
      <div class="card-footer">
        <div class="card-status"><div class="status-dot inactive"></div><span style="color:var(--dim)">ARCHIVED</span></div>
        <a href="#" class="card-link">VIEW →</a>
      </div>
    </div>

    <div class="project-card fade-up" style="border-style: dashed; opacity: 0.5;">
      <div class="card-id">SW-00X</div>
      <div class="card-title">+ Add Project</div>
      <div class="card-desc">Slot reserved for your next project. Drop in anything — scripts, apps, tools, experiments. Nothing is too small to show.</div>
      <div class="card-tags"><span class="tag">???</span></div>
      <div class="card-footer">
        <div class="card-status"><div class="status-dot" style="background:var(--dim);box-shadow:none;animation:none;"></div><span style="color:var(--dim)">PENDING</span></div>
      </div>
    </div>
  </div>
</section>

<!-- DIVIDER -->
<div class="divider"><div class="divider-line"></div><div class="divider-mark">§ 03 — CYBER ARCHITECTURE</div><div class="divider-line"></div></div>

<!-- CYBER -->
<section id="cyber">
  <div class="section-label">Cybersecurity Architecture</div>
  <h2 class="section-title">Security <span>Design</span></h2>
  <div class="section-rule"></div>

  <!-- Architecture Diagram SVG -->
  <div class="arch-diagram fade-up">
    <svg class="arch-svg" viewBox="0 0 760 300" xmlns="http://www.w3.org/2000/svg">
      <!-- External lines -->
      <line x1="60" y1="150" x2="130" y2="150" class="arch-line"/>
      <line x1="290" y1="150" x2="340" y2="150" class="arch-line encrypted"/>
      <line x1="420" y1="150" x2="470" y2="150" class="arch-line encrypted"/>
      <line x1="630" y1="150" x2="700" y2="150" class="arch-line"/>
      <!-- Vertical branches -->
      <line x1="205" y1="90" x2="205" y2="120" class="arch-line"/>
      <line x1="205" y1="180" x2="205" y2="210" class="arch-line"/>
      <line x1="545" y1="90" x2="545" y2="120" class="arch-line encrypted"/>
      <line x1="545" y1="180" x2="545" y2="210" class="arch-line"/>

      <!-- INTERNET node -->
      <rect x="10" y="130" width="50" height="40" rx="2" class="arch-node external"/>
      <text x="35" y="148" class="arch-text">INET</text>
      <text x="35" y="160" class="arch-label">EXTERNAL</text>

      <!-- FIREWALL -->
      <rect x="130" y="120" width="80" height="60" rx="2" class="arch-node critical"/>
      <text x="170" y="148" class="arch-text">FIREWALL</text>
      <text x="170" y="162" class="arch-label">PERIMETER</text>

      <!-- DMZ branch -->
      <rect x="160" y="60" width="90" height="35" rx="2" class="arch-node"/>
      <text x="205" y="76" class="arch-text">DMZ</text>
      <text x="205" y="87" class="arch-label">WEB SERVERS</text>

      <!-- IDS/IPS branch -->
      <rect x="155" y="210" width="100" height="35" rx="2" class="arch-node"/>
      <text x="205" y="226" class="arch-text">IDS / IPS</text>
      <text x="205" y="237" class="arch-label">INTRUSION DET.</text>

      <!-- ROUTER -->
      <rect x="340" y="125" width="80" height="50" rx="2" class="arch-node"/>
      <text x="380" y="148" class="arch-text">CORE</text>
      <text x="380" y="162" class="arch-label">ROUTER</text>

      <!-- SIEM -->
      <rect x="470" y="125" width="80" height="50" rx="2" class="arch-node critical"/>
      <text x="510" y="148" class="arch-text">SIEM</text>
      <text x="510" y="162" class="arch-label">LOG / MONITOR</text>

      <!-- VPN branch -->
      <rect x="495" y="60" width="100" height="35" rx="2" class="arch-node"/>
      <text x="545" y="76" class="arch-text">VPN GATEWAY</text>
      <text x="545" y="87" class="arch-label">ENCRYPTED TUNNEL</text>

      <!-- ENDPOINT branch -->
      <rect x="490" y="210" width="110" height="35" rx="2" class="arch-node"/>
      <text x="545" y="226" class="arch-text">ENDPOINT MGR</text>
      <text x="545" y="237" class="arch-label">EDR / COMPLIANCE</text>

      <!-- LAN -->
      <rect x="700" y="130" width="55" height="40" rx="2" class="arch-node"/>
      <text x="727" y="148" class="arch-text">LAN</text>
      <text x="727" y="160" class="arch-label">INTERNAL</text>

      <!-- Legend -->
      <line x1="20" y1="280" x2="50" y2="280" style="stroke:#1a6a96;stroke-width:1"/>
      <text x="56" y="283" class="arch-label">STANDARD</text>
      <line x1="120" y1="280" x2="150" y2="280" style="stroke:#00e5ff;stroke-width:1;stroke-dasharray:4,2"/>
      <text x="156" y="283" class="arch-label">ENCRYPTED</text>
      <rect x="230" y="273" width="12" height="12" style="fill:none;stroke:#ff6b2b;stroke-width:1"/>
      <text x="248" y="283" class="arch-label">CRITICAL NODE</text>
    </svg>
  </div>

  <div class="cyber-cards">
    <div class="cyber-card fade-up">
      <span class="cyber-card-icon">🔐</span>
      <div class="cyber-card-title">Zero Trust Architecture</div>
      <div class="cyber-card-text">Studying and applying Zero Trust principles — never assume, always verify. Document your work with network segmentation models and access control designs.</div>
    </div>
    <div class="cyber-card fade-up">
      <span class="cyber-card-icon">🛡️</span>
      <div class="cyber-card-title">Threat Modeling</div>
      <div class="cyber-card-text">STRIDE, PASTA, and attack tree methodologies. Add your threat models, CTF writeups, or pen test notes here as you build your portfolio.</div>
    </div>
    <div class="cyber-card fade-up">
      <span class="cyber-card-icon">📡</span>
      <div class="cyber-card-title">Network Architecture</div>
      <div class="cyber-card-text">Designing layered defenses — perimeter, DMZ, internal segmentation. Drop in Visio exports, hand-drawn topologies, or diagrammed case studies.</div>
    </div>
    <div class="cyber-card fade-up">
      <span class="cyber-card-icon">📋</span>
      <div class="cyber-card-title">Compliance & Frameworks</div>
      <div class="cyber-card-text">NIST, ISO 27001, CIS Controls. Placeholder for any compliance research, framework mappings, or policy documentation you produce.</div>
    </div>
    <div class="cyber-card fade-up">
      <span class="cyber-card-icon">⚙️</span>
      <div class="cyber-card-title">Security Tooling</div>
      <div class="cyber-card-text">Tools you've worked with: Wireshark, Nmap, Metasploit, Burp Suite, Snort — document your hands-on tool experience with screenshots and notes.</div>
    </div>
    <div class="cyber-card fade-up" style="border-style:dashed;opacity:0.5;">
      <span class="cyber-card-icon">+</span>
      <div class="cyber-card-title">Add Area</div>
      <div class="cyber-card-text">Reserve this slot for certifications (CompTIA Sec+, CISSP path), CTF achievements, or lab writeups as you earn them.</div>
    </div>
  </div>
</section>

<!-- DIVIDER -->
<div class="divider"><div class="divider-line"></div><div class="divider-mark">§ 04 — ENGINEERING</div><div class="divider-line"></div></div>

<!-- ENGINEERING -->
<section id="engineering">
  <div class="section-label">Mechanical Engineering & CAD</div>
  <h2 class="section-title">Design & <span>Fabrication</span></h2>
  <div class="section-rule"></div>

  <div class="projects-grid" style="margin-bottom:3rem;">
    <div class="project-card fade-up">
      <span class="card-stamp">CAD</span>
      <div class="card-id">ENG-001</div>
      <div class="card-title">SolidWorks Model</div>
      <div class="card-desc">Add a SolidWorks model here. Export a screenshot or render, describe the design challenge, the constraints, and how you solved them.</div>
      <div class="card-tags">
        <span class="tag">SolidWorks</span>
        <span class="tag">3D Model</span>
        <span class="tag">Assembly</span>
      </div>
      <div class="card-footer">
        <div class="card-status"><div class="status-dot"></div><span style="color:var(--dim)">COMPLETE</span></div>
        <a href="#" class="card-link">VIEW →</a>
      </div>
    </div>

    <div class="project-card fade-up">
      <span class="card-stamp">DRAWING</span>
      <div class="card-id">ENG-002</div>
      <div class="card-title">Technical Drawing</div>
      <div class="card-desc">Upload your best technical drawing — dimensions, tolerances, section views. This is where your drafting knowledge makes an impression.</div>
      <div class="card-tags">
        <span class="tag">AutoCAD</span>
        <span class="tag">GD&T</span>
        <span class="tag">Drafting</span>
      </div>
      <div class="card-footer">
        <div class="card-status"><div class="status-dot wip"></div><span style="color:var(--dim)">IN PROGRESS</span></div>
        <a href="#" class="card-link">VIEW →</a>
      </div>
    </div>

    <div class="project-card fade-up">
      <span class="card-stamp">FEA</span>
      <div class="card-id">ENG-003</div>
      <div class="card-title">Simulation / Analysis</div>
      <div class="card-desc">FEA results, stress analysis, flow simulation — if you've run it, show it. Simulation outputs are strong portfolio evidence for engineering roles.</div>
      <div class="card-tags">
        <span class="tag">FEA</span>
        <span class="tag">Simulation</span>
        <span class="tag">Stress</span>
      </div>
      <div class="card-footer">
        <div class="card-status"><div class="status-dot inactive"></div><span style="color:var(--dim)">PENDING</span></div>
        <a href="#" class="card-link">VIEW →</a>
      </div>
    </div>
  </div>

  <!-- FILE UPLOAD -->
  <div class="upload-section fade-up">
    <div class="upload-zone" id="drop-zone" onclick="document.getElementById('file-input').click()">
      <input type="file" id="file-input" multiple accept=".sldprt,.sldasm,.slddrw,.dwg,.dxf,.iam,.ipt,.idw,.step,.stp,.iges,.igs,.stl,.obj,.pdf,.png,.jpg,.jpeg,.mp4,.zip">
      <div class="upload-icon">⬆</div>
      <div class="upload-label">DROP FILES OR CLICK TO UPLOAD</div>
      <div class="upload-types">Accepted: .SLDPRT · .SLDASM · .DWG · .DXF · .IAM · .IPT · .STEP · .IGES · .STL · .OBJ · .PDF · .PNG · .JPG</div>
    </div>
    <div class="uploaded-files" id="uploaded-files"></div>
  </div>
</section>

<!-- DIVIDER -->
<div class="divider"><div class="divider-line"></div><div class="divider-mark">§ 05 — CONTACT</div><div class="divider-line"></div></div>

<!-- CONTACT -->
<section id="contact">
  <div class="section-label">Contact</div>
  <h2 class="section-title">Get In <span>Touch</span></h2>
  <div class="section-rule"></div>

  <div class="contact-grid">
    <div class="contact-form fade-up">
      <div class="form-group">
        <label class="form-label">// Name</label>
        <input type="text" class="form-input" placeholder="Your name">
      </div>
      <div class="form-group">
        <label class="form-label">// Email</label>
        <input type="email" class="form-input" placeholder="your@email.com">
      </div>
      <div class="form-group">
        <label class="form-label">// Subject</label>
        <input type="text" class="form-input" placeholder="Re: Opportunity / Collaboration / etc.">
      </div>
      <div class="form-group">
        <label class="form-label">// Message</label>
        <textarea class="form-textarea" placeholder="Describe your inquiry..."></textarea>
      </div>
      <button class="btn-submit" onclick="handleSubmit()">TRANSMIT →</button>
    </div>

    <div class="contact-info fade-up">
      <div class="contact-item">
        <span class="contact-item-label">Email</span>
        <span class="contact-item-val">your@email.com</span>
      </div>
      <div class="contact-item">
        <span class="contact-item-label">GitHub</span>
        <span class="contact-item-val">github.com/AzAbove</span>
      </div>
      <div class="contact-item">
        <span class="contact-item-label">LinkedIn</span>
        <span class="contact-item-val">linkedin.com/in/terryfreemani</span>
      </div>
      <div class="contact-item">
        <span class="contact-item-label">Location</span>
        <span class="contact-item-val">Add your location</span>
      </div>

      <div class="availability">
        <div class="avail-status">
          <div class="status-dot"></div>
          OPEN TO OPPORTUNITIES
        </div>
        <p style="font-family:var(--font-mono);font-size:0.65rem;color:var(--dim);margin-top:0.6rem;line-height:1.8;">
          Actively pursuing cybersecurity architecture roles.<br>
          Open to internships, projects, and collaboration.
        </p>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-left">
    AZABOVE — TERRY FREEMANI PORTFOLIO<br>
    BLUEPRINT EDITION // ALL RIGHTS RESERVED
  </div>
  <div class="footer-right">
    DRAWN IN: HTML / CSS / JS<br>
    LONGTERM TARGET: 3D CAD WORLD<br>
    REV: 001 // <span id="year"></span>
  </div>
</footer>

<!-- TOAST -->
<div class="toast" id="toast">TRANSMISSION SENT //</div>

<script>
  // Date stamp
  const now = new Date();
  document.getElementById('today-date').textContent =
    now.toISOString().slice(0,10).replace(/-/g, '.');
  document.getElementById('year').textContent = now.getFullYear();

  // Fade in on scroll — also triggers immediately for elements already in view
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
        observer.unobserve(e.target);
      }
    });
  }, { threshold: 0.05, rootMargin: '0px 0px -20px 0px' });

  document.querySelectorAll('.fade-up').forEach(el => observer.observe(el));

  // Fallback: if nothing has become visible after 600ms (e.g. VS Code preview), show everything
  setTimeout(() => {
    document.querySelectorAll('.fade-up:not(.visible)').forEach(el => {
      el.classList.add('visible');
    });
  }, 600);

  // File upload
  const dropZone = document.getElementById('drop-zone');
  const fileInput = document.getElementById('file-input');
  const fileList = document.getElementById('uploaded-files');

  function formatSize(bytes) {
    if (bytes < 1024) return bytes + ' B';
    if (bytes < 1048576) return (bytes/1024).toFixed(1) + ' KB';
    return (bytes/1048576).toFixed(1) + ' MB';
  }

  function addFile(file) {
    const ext = file.name.split('.').pop().toUpperCase();
    const div = document.createElement('div');
    div.className = 'file-entry';
    div.innerHTML = `
      <span class="file-name">${file.name}</span>
      <span class="file-type">.${ext}</span>
      <span class="file-size">${formatSize(file.size)}</span>
    `;
    fileList.appendChild(div);
  }

  fileInput.addEventListener('change', () => {
    [...fileInput.files].forEach(addFile);
  });

  dropZone.addEventListener('dragover', (e) => {
    e.preventDefault();
    dropZone.classList.add('dragover');
  });

  dropZone.addEventListener('dragleave', () => dropZone.classList.remove('dragover'));

  dropZone.addEventListener('drop', (e) => {
    e.preventDefault();
    dropZone.classList.remove('dragover');
    [...e.dataTransfer.files].forEach(addFile);
  });

  // Form submit toast
  function handleSubmit() {
    const toast = document.getElementById('toast');
    toast.classList.add('show');
    setTimeout(() => toast.classList.remove('show'), 3000);
  }

  // Active nav highlight
  const sections = document.querySelectorAll('section[id]');
  const navLinks = document.querySelectorAll('.nav-links a');

  window.addEventListener('scroll', () => {
    let current = '';
    sections.forEach(s => {
      if (window.scrollY >= s.offsetTop - 100) current = s.id;
    });
    navLinks.forEach(a => {
      a.style.color = a.getAttribute('href') === '#' + current
        ? 'var(--cyan)' : '';
    });
  });
</script>
</body>
</html>
