<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Marcus Dias – Film Producer portfolio showcasing short films, production experience, and industry aspirations.">
  <meta property="og:title" content="Marcus Dias — Film Producer">
  <meta property="og:description" content="Producer portfolio of Marcus Dias, BA Filmmaking student at Nottingham Trent University.">
  <meta property="og:image" content="https://live.staticflickr.com/65535/55168616302_de7e4b6ea0_b.jpg">
  <meta property="og:type" content="website">
  <meta name="twitter:card" content="summary_large_image">
  <title>Marcus Dias — Film Producer Portfolio</title>
  <link rel="icon" type="image/x-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🎬</text></svg>">
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700;900&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400;1,500&family=Barlow:wght@300;400;500&family=Barlow+Condensed:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    :root {
      --black: #070707;
      --dark: #0d0d0d;
      --card: #111111;
      --cream: #e8e1d3;
      --muted: #7a7570;
      --gold: #b8935a;
      --gold-light: #d4a96a;
      --red: #8c1f1f;
      --border: rgba(184,147,90,0.15);
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--black);
      color: var(--cream);
      font-family: 'Barlow', sans-serif;
      font-weight: 300;
      overflow-x: hidden;
    }

    /* GRAIN OVERLAY */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='1'/%3E%3C/svg%3E");
      opacity: 0.028;
      pointer-events: none;
      z-index: 9999;
    }

    /* NAV */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 28px 60px;
      transition: background 0.4s, padding 0.4s;
    }
    nav.scrolled {
      background: rgba(7,7,7,0.95);
      backdrop-filter: blur(12px);
      padding: 18px 60px;
      border-bottom: 1px solid var(--border);
    }
    .nav-logo {
      font-family: 'Cinzel', serif;
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 0.25em;
      color: var(--gold);
      text-decoration: none;
    }
    .nav-links {
      display: flex;
      gap: 40px;
      list-style: none;
    }
    .nav-links a {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 12px;
      font-weight: 400;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--muted);
      text-decoration: none;
      transition: color 0.3s;
    }
    .nav-links a:hover { color: var(--cream); }

    /* Hamburger menu */
    .hamburger {
      display: none;
      background: none;
      border: none;
      cursor: pointer;
      padding: 0;
      width: 30px;
      height: 24px;
      position: relative;
      z-index: 101;
    }
    .hamburger span {
      display: block;
      position: absolute;
      height: 2px;
      width: 100%;
      background: var(--cream);
      border-radius: 2px;
      opacity: 1;
      left: 0;
      transition: transform 0.25s ease-in-out, opacity 0.25s ease-in-out;
    }
    .hamburger span:nth-child(1) { top: 0; }
    .hamburger span:nth-child(2) { top: 10px; }
    .hamburger span:nth-child(3) { top: 20px; }
    .hamburger.active span:nth-child(1) {
      transform: rotate(45deg);
      top: 10px;
    }
    .hamburger.active span:nth-child(2) {
      opacity: 0;
    }
    .hamburger.active span:nth-child(3) {
      transform: rotate(-45deg);
      top: 10px;
    }

    /* HERO */
    #hero {
      position: relative;
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: flex-start;
      padding: 0 60px;
      overflow: hidden;
    }
    .hero-bg {
      position: absolute;
      inset: 0;
      z-index: 0;
      overflow: hidden;
    }
    .hero-bg a,
    .hero-bg img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .hero-bg::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(
        to right,
        rgba(7,7,7,0.9) 0%,
        rgba(7,7,7,0.65) 55%,
        rgba(7,7,7,0.4) 100%
      );
      pointer-events: none;
    }
    #hero > *:not(.hero-bg) {
      position: relative;
      z-index: 1;
    }
    .hero-line {
      position: absolute;
      top: 0; bottom: 0;
      right: 180px;
      width: 1px;
      background: var(--border);
    }
    .hero-eyebrow {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 11px;
      font-weight: 400;
      letter-spacing: 0.4em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 24px;
      opacity: 0;
      transform: translateY(20px);
      animation: fadeUp 0.8s 0.3s forwards;
    }
    .hero-name {
      font-family: 'Cinzel', serif;
      font-size: clamp(64px, 10vw, 130px);
      font-weight: 700;
      line-height: 0.9;
      letter-spacing: -0.01em;
      color: var(--cream);
      opacity: 0;
      transform: translateY(30px);
      animation: fadeUp 1s 0.5s forwards;
    }
    .hero-name span {
      display: block;
      color: transparent;
      -webkit-text-stroke: 1px rgba(232,225,211,0.3);
    }
    .hero-role {
      margin-top: 32px;
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(18px, 2.5vw, 28px);
      font-weight: 300;
      font-style: italic;
      letter-spacing: 0.08em;
      color: var(--muted);
      opacity: 0;
      transform: translateY(20px);
      animation: fadeUp 0.8s 0.8s forwards;
    }
    .hero-divider {
      margin-top: 48px;
      width: 60px;
      height: 1px;
      background: var(--gold);
      opacity: 0;
      animation: fadeUp 0.8s 1s forwards;
    }
    .hero-sub {
      margin-top: 24px;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 12px;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--muted);
      opacity: 0;
      animation: fadeUp 0.8s 1.1s forwards;
    }
    .hero-scroll {
      position: absolute;
      bottom: 48px;
      left: 60px;
      display: flex;
      align-items: center;
      gap: 16px;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 10px;
      letter-spacing: 0.35em;
      text-transform: uppercase;
      color: var(--muted);
      opacity: 0;
      animation: fadeUp 0.8s 1.4s forwards;
    }
    .hero-scroll::before {
      content: '';
      width: 40px;
      height: 1px;
      background: var(--muted);
    }
    .hero-year {
      position: absolute;
      right: 60px;
      bottom: 48px;
      font-family: 'Cinzel', serif;
      font-size: 11px;
      letter-spacing: 0.3em;
      color: var(--muted);
      opacity: 0;
      animation: fadeUp 0.8s 1.4s forwards;
    }

    @keyframes fadeUp {
      to { opacity: 1; transform: translateY(0); }
    }

    /* SECTIONS */
    section { padding: 120px 60px; }

    .section-label {
      display: flex;
      align-items: center;
      gap: 20px;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 10px;
      font-weight: 500;
      letter-spacing: 0.45em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 60px;
    }
    .section-label::after {
      content: '';
      flex: 1;
      max-width: 60px;
      height: 1px;
      background: var(--gold);
      opacity: 0.4;
    }

    /* SHOWREEL */
    #showreel {
      background: var(--dark);
      padding: 100px 0;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }
    .showreel-header {
      padding: 0 60px;
      margin-bottom: 50px;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
    }
    .showreel-title {
      font-family: 'Cinzel', serif;
      font-size: clamp(36px, 5vw, 64px);
      font-weight: 600;
      letter-spacing: 0.05em;
      color: var(--cream);
    }
    .showreel-title span {
      color: var(--gold);
    }
    .showreel-meta {
      font-family: 'Cormorant Garamond', serif;
      font-size: 16px;
      font-style: italic;
      color: var(--muted);
    }
    .showreel-container {
      position: relative;
      width: 100%;
      padding-bottom: 56.25%;
      background: #000;
    }
    .showreel-container iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
    }

    /* ABOUT */
    #about {
      border-bottom: 1px solid var(--border);
    }
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: start;
    }
    .about-heading {
      font-family: 'Cinzel', serif;
      font-size: clamp(32px, 4vw, 54px);
      font-weight: 600;
      line-height: 1.1;
      margin-bottom: 36px;
      color: var(--cream);
    }
    .about-heading em {
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      color: var(--gold);
      font-weight: 300;
    }
    .about-body {
      font-size: 15px;
      line-height: 1.9;
      color: rgba(232,225,211,0.65);
      margin-bottom: 24px;
    }
    .about-body strong {
      color: var(--cream);
      font-weight: 400;
    }
    .about-image {
      position: relative;
    }
    .about-image a,
    .about-image img {
      width: 100%;
      display: block;
    }
    .about-image img {
      aspect-ratio: 673 / 1024;
      object-fit: cover;
      filter: grayscale(20%);
    }
    .about-image-caption {
      margin-top: 16px;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 10px;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--muted);
    }
    .about-stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 30px;
      margin-top: 48px;
      padding-top: 48px;
      border-top: 1px solid var(--border);
    }
    .stat-number {
      font-family: 'Cinzel', serif;
      font-size: 36px;
      font-weight: 600;
      color: var(--gold);
      display: block;
    }
    .stat-label {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 10px;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--muted);
      margin-top: 6px;
      display: block;
    }

    /* WORK */
    .work-section {
      border-bottom: 1px solid var(--border);
      position: relative;
      overflow: hidden;
    }
    .year-bg {
      position: absolute;
      top: 50%;
      right: -20px;
      transform: translateY(-50%);
      font-family: 'Cinzel', serif;
      font-size: clamp(180px, 22vw, 280px);
      font-weight: 700;
      color: transparent;
      -webkit-text-stroke: 1px rgba(184,147,90,0.05);
      pointer-events: none;
      line-height: 1;
      user-select: none;
    }
    .work-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      margin-bottom: 60px;
    }
    .work-title {
      font-family: 'Cinzel', serif;
      font-size: clamp(28px, 3.5vw, 48px);
      font-weight: 600;
      color: var(--cream);
    }
    .work-count {
      font-family: 'Cormorant Garamond', serif;
      font-size: 16px;
      font-style: italic;
      color: var(--muted);
    }
    .films-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
      gap: 2px;
    }
    .film-card {
      background: var(--card);
      position: relative;
      overflow: hidden;
      transition: transform 0.4s cubic-bezier(0.25,0.46,0.45,0.94), box-shadow 0.3s ease;
    }
    .film-card:hover {
      transform: translateY(-6px) scale(1.01);
      box-shadow: 0 12px 24px rgba(0,0,0,0.3);
    }
    .film-card:hover .film-overlay { opacity: 1; }
    .film-embed {
      position: relative;
      padding-bottom: 56.25%;
      background: #000;
    }
    .film-embed iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
    }
    .film-info {
      padding: 20px 24px 24px;
      border-top: 1px solid var(--border);
    }
    .film-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 20px;
      font-weight: 500;
      color: var(--cream);
      margin-bottom: 6px;
    }
    .film-role {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 10px;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 8px;
    }
    .film-desc {
      font-size: 13px;
      line-height: 1.5;
      color: rgba(232,225,211,0.7);
      margin-top: 8px;
    }
    .film-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(7,7,7,0.8) 0%, transparent 60%);
      opacity: 0;
      transition: opacity 0.4s;
      pointer-events: none;
    }

    /* YEAR 3 PLACEHOLDER (normal card) */
    .coming-soon-card {
      background: var(--card);
      border: 1px solid var(--border);
      aspect-ratio: 16/9;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 16px;
    }
    .coming-soon-label {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 10px;
      letter-spacing: 0.45em;
      text-transform: uppercase;
      color: var(--gold);
    }
    .coming-soon-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 28px;
      font-weight: 500;
      font-style: italic;
      color: var(--cream);
      text-align: center;
    }
    .coming-soon-sub {
      font-family: 'Barlow', sans-serif;
      font-size: 12px;
      color: var(--muted);
    }

    /* CAREER & SKILLS */
    #career, #skills {
      border-bottom: 1px solid var(--border);
    }
    #career { background: var(--dark); }
    .career-grid {
      display: grid;
      grid-template-columns: 1fr 2fr;
      gap: 80px;
    }
    .career-heading {
      font-family: 'Cinzel', serif;
      font-size: clamp(28px, 3.5vw, 48px);
      font-weight: 600;
      color: var(--cream);
      line-height: 1.1;
    }
    .career-heading em {
      display: block;
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      font-weight: 300;
      font-size: 0.75em;
      color: var(--gold);
      margin-top: 8px;
    }
    .career-columns {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 48px;
    }
    .career-block h3 {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 10px;
      letter-spacing: 0.4em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 20px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border);
    }
    .career-block p, .career-block .text-block {
      font-size: 14px;
      line-height: 1.8;
      color: rgba(232,225,211,0.6);
      margin-bottom: 12px;
    }
    .target-list {
      list-style: none;
    }
    .target-list li {
      font-size: 14px;
      line-height: 2;
      color: rgba(232,225,211,0.6);
      padding-left: 16px;
      position: relative;
    }
    .target-list li::before {
      content: '—';
      position: absolute;
      left: 0;
      color: var(--gold);
      font-size: 12px;
    }

    /* CV SECTION */
    #cv {
      text-align: center;
      padding: 80px 60px;
      border-bottom: 1px solid var(--border);
      background: var(--dark);
    }
    .cv-button {
      display: inline-block;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 14px;
      font-weight: 500;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--cream);
      background: transparent;
      border: 1px solid var(--gold);
      padding: 16px 48px;
      text-decoration: none;
      transition: all 0.3s ease;
      margin-top: 24px;
    }
    .cv-button:hover {
      background: var(--gold);
      color: var(--black);
      border-color: var(--gold);
    }

    /* CONTACT */
    #contact {
      text-align: center;
      padding: 120px 60px;
      position: relative;
      overflow: hidden;
    }
    .contact-bg-text {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      font-family: 'Cinzel', serif;
      font-size: clamp(80px, 14vw, 200px);
      font-weight: 700;
      color: transparent;
      -webkit-text-stroke: 1px rgba(184,147,90,0.04);
      pointer-events: none;
      white-space: nowrap;
      user-select: none;
    }
    .contact-eyebrow {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 10px;
      letter-spacing: 0.45em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 24px;
    }
    .contact-heading {
      font-family: 'Cinzel', serif;
      font-size: clamp(36px, 5vw, 72px);
      font-weight: 600;
      color: var(--cream);
      margin-bottom: 16px;
    }
    .contact-sub {
      font-family: 'Cormorant Garamond', serif;
      font-size: 20px;
      font-style: italic;
      color: var(--muted);
      margin-bottom: 56px;
    }
    .contact-email {
      display: inline-block;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: clamp(18px, 2.5vw, 28px);
      letter-spacing: 0.15em;
      color: var(--cream);
      text-decoration: none;
      border-bottom: 1px solid var(--gold);
      padding-bottom: 4px;
      transition: color 0.3s, border-color 0.3s;
    }
    .contact-email:hover {
      color: var(--gold);
    }
    .contact-details {
      margin-top: 32px;
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 12px;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--muted);
      display: flex;
      gap: 32px;
      justify-content: center;
      flex-wrap: wrap;
    }
    .contact-details a {
      color: var(--muted);
      text-decoration: none;
      transition: color 0.3s;
    }
    .contact-details a:hover {
      color: var(--gold);
    }

    /* FOOTER */
    footer {
      padding: 28px 60px;
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .footer-logo {
      font-family: 'Cinzel', serif;
      font-size: 11px;
      letter-spacing: 0.25em;
      color: var(--muted);
    }
    .footer-copy {
      font-family: 'Barlow', sans-serif;
      font-size: 11px;
      color: rgba(122,117,112,0.5);
    }

    /* SCROLL ANIMATIONS */
    .reveal {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity 0.8s cubic-bezier(0.25,0.46,0.45,0.94), transform 0.8s cubic-bezier(0.25,0.46,0.45,0.94);
    }
    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }
    .reveal-delay-1 { transition-delay: 0.1s; }
    .reveal-delay-2 { transition-delay: 0.2s; }
    .reveal-delay-3 { transition-delay: 0.3s; }
    .reveal-delay-4 { transition-delay: 0.4s; }

    /* RESPONSIVE */
    @media (max-width: 768px) {
      nav { padding: 20px 24px; }
      nav.scrolled { padding: 14px 24px; }
      .hamburger {
        display: block;
      }
      .nav-links {
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        background: rgba(7,7,7,0.98);
        backdrop-filter: blur(16px);
        flex-direction: column;
        align-items: center;
        justify-content: center;
        gap: 32px;
        padding: 100px 24px 48px;
        transform: translateY(-100%);
        transition: transform 0.4s cubic-bezier(0.25,0.46,0.45,0.94);
        z-index: 99;
        border-bottom: 1px solid var(--border);
      }
      .nav-links.open {
        transform: translateY(0);
      }
      .nav-links a {
        font-size: 14px;
      }
      section { padding: 80px 24px; }
      #hero { padding: 0 24px; }
      .about-grid, .career-grid, .career-columns { grid-template-columns: 1fr; gap: 40px; }
      .films-grid { grid-template-columns: 1fr; }
      .hero-scroll, .hero-year, .hero-line { display: none; }
      #contact { padding: 80px 24px; }
      footer { padding: 20px 24px; flex-direction: column; gap: 12px; text-align: center; }
      .showreel-header { padding: 0 24px; flex-direction: column; align-items: flex-start; gap: 8px; }
      .contact-details { flex-direction: column; gap: 16px; }
      #cv { padding: 60px 24px; }
      .year-bg {
        font-size: clamp(120px, 15vw, 180px);
        right: -10px;
      }
    }
  </style>
</head>
<body>

  <!-- NAV -->
  <nav id="navbar">
    <a href="#hero" class="nav-logo">DFC</a>
    <button class="hamburger" id="hamburger" aria-label="Menu" aria-expanded="false">
      <span></span>
      <span></span>
      <span></span>
    </button>
    <ul class="nav-links" id="navLinks">
      <li><a href="#showreel">Showreel</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#work">Work</a></li>
      <li><a href="#career">Career</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#cv">CV</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <!-- HERO -->
  <section id="hero">
    <div class="hero-bg">
      <a href="https://www.flickr.com/photos/204420595@N06/55168616302/in/dateposted" target="_blank" rel="noopener noreferrer">
        <img src="https://live.staticflickr.com/65535/55168616302_de7e4b6ea0_b.jpg"
             srcset="https://live.staticflickr.com/65535/55168616302_de7e4b6ea0_b.jpg 1024w, https://live.staticflickr.com/65535/55168616302_de7e4b6ea0_b.jpg 2048w"
             sizes="100vw"
             alt="Cinematic background">
      </a>
    </div>
    <p class="hero-eyebrow">Dias Film Co.</p>
    <h1 class="hero-name">
      Marcus
      <span>Dias</span>
    </h1>
    <p class="hero-role">Film Producer</p>
    <div class="hero-divider"></div>
    <p class="hero-sub">Nottingham Trent University &nbsp;·&nbsp; BA Filmmaking</p>
  </section>

  <!-- SHOWREEL (now with your YouTube video) -->
  <section id="showreel">
    <div class="showreel-header">
      <h2 class="showreel-title">Show<span>reel</span></h2>
      <p class="showreel-meta">Producer · 2024–2026</p>
    </div>
    <div class="showreel-container">
      <iframe 
        src="https://www.youtube.com/embed/fmxzWRbEprs" 
        title="Marcus Dias Showreel" 
        frameborder="0" 
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
        allowfullscreen>
      </iframe>
    </div>
  </section>

  <!-- ABOUT -->
  <section id="about">
    <h2 class="section-label">About</h2>
    <div class="about-grid">
      <div>
        <h2 class="about-heading reveal">
          Producing is<br>
          <em>creative problem-solving</em>
        </h2>
        <p class="about-body reveal reveal-delay-1">
          I am a final-year BA Filmmaking student at Nottingham Trent University with a clear ambition: to work as a producer in the <strong>independent film industry</strong>. My practice is rooted in the belief that great producing is not just about managing logistics — it is about adaptive thinking and championing stories that deserve to be told.
        </p>
        <p class="about-body reveal reveal-delay-2">
          Throughout my degree I have developed a hands-on understanding of what it means to bring a project from concept to screen under real constraints. My short film <strong>The Final Contract</strong> reflects my approach to micro-budget filmmaking — resourceful, intentional, and production-led.
        </p>
        <p class="about-body reveal reveal-delay-3">
          My dissertation explores the producer as an <strong>iterative architect</strong>, examining how flexibility and strategic decision-making define successful independent production.
        </p>
        <div class="about-stats reveal reveal-delay-4">
          <div>
            <span class="stat-number">10+</span>
            <span class="stat-label">Productions</span>
          </div>
          <div>
            <span class="stat-number">3+</span>
            <span class="stat-label">Years</span>
          </div>
          <div>
            <span class="stat-number">∞</span>
            <span class="stat-label">Ambition</span>
          </div>
        </div>
      </div>
      <div class="about-image reveal reveal-delay-2">
        <a href="https://www.flickr.com/photos/204420595@N06/55169782766/in/dateposted" target="_blank" rel="noopener noreferrer">
          <img src="https://live.staticflickr.com/65535/55169782766_a1f4fcdba8_b.jpg" alt="Marcus Dias on set">
        </a>
        <p class="about-image-caption">On location · Derbyshire, 2025</p>
      </div>
    </div>
  </section>

  <!-- WORK (wrapper) -->
  <div id="work">
    <!-- YEAR 1 -->
    <section class="work-section">
      <div class="year-bg">01</div>
      <h2 class="section-label">Selected Work</h2>
      <div class="work-header reveal">
        <h2 class="work-title">Year One</h2>
        <p class="work-count">2023 — 2024</p>
      </div>
      <div class="films-grid">
        <div class="film-card reveal">
          <div class="film-embed">
            <iframe src="https://www.youtube.com/embed/KY_bOQ2G6tU?start=10" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy" title="Beyond the Frame – documentary short"></iframe>
          </div>
          <div class="film-overlay"></div>
          <div class="film-info">
            <h3 class="film-title">Beyond the Frame</h3>
            <p class="film-role">Camera Operator · Documentary</p>
            <p class="film-desc">Operated camera on a documentary examining Taylor Swift fandom in contemporary society. Captured observational and interview footage, adapting shooting style to spontaneous, emotion-driven moments. This project developed my ability to stay reactive and composed behind the camera, skills that now inform my production planning.</p>
          </div>
        </div>
        <div class="film-card reveal reveal-delay-1">
          <div class="film-embed">
            <iframe src="https://www.youtube.com/embed/dd8gidZ-cDU" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy" title="The Red Letter – short film"></iframe>
          </div>
          <div class="film-overlay"></div>
          <div class="film-info">
            <h3 class="film-title">The Red Letter</h3>
            <p class="film-role">Producer · Short Film</p>
            <p class="film-desc">Produced a narrative short exploring themes of memory and loss. Managed pre-production, scheduling, and on-set coordination. This project taught me how to balance creative vision with logistical constraints on a tight schedule.</p>
          </div>
        </div>
        <div class="film-card reveal reveal-delay-2">
          <div class="film-embed">
            <iframe src="https://www.youtube.com/embed/hbaBbmET2r8?start=1" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy" title="LGV Final Film – short film"></iframe>
          </div>
          <div class="film-overlay"></div>
          <div class="film-info">
            <h3 class="film-title">LGV Final Film</h3>
            <p class="film-role">Producer · Short Film</p>
            <p class="film-desc">Lead producer on a graduate-level narrative project. Responsible for budgeting, crew coordination, and post-production workflow. Delivered on time despite multiple location changes.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- YEAR 2 -->
    <section class="work-section">
      <div class="year-bg">02</div>
      <div class="work-header reveal">
        <h2 class="work-title">Year Two</h2>
        <p class="work-count">2024 — 2025</p>
      </div>
      <div class="films-grid">
        <div class="film-card reveal">
          <div class="film-embed">
            <iframe src="https://www.youtube.com/embed/aK6l1FVoJxI?start=2" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy" title="The Story of Us – documentary short"></iframe>
          </div>
          <div class="film-overlay"></div>
          <div class="film-info">
            <h3 class="film-title">The Story of Us</h3>
            <p class="film-role">Cinematographer · Documentary</p>
            <p class="film-desc">Shot a documentary exploring sustainability through a visual language inspired by Polaroid photography, translating an analogue aesthetic into digital. Responsible for framing, lighting, and maintaining a consistent visual tone across interview and observational footage.</p>
          </div>
        </div>
        <div class="film-card reveal reveal-delay-1">
          <div class="film-embed">
            <iframe src="https://www.youtube.com/embed/kicWa2nS3H4" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy" title="Blood Moon's Edge – short film"></iframe>
          </div>
          <div class="film-overlay"></div>
          <div class="film-info">
            <h3 class="film-title">Blood Moon's Edge</h3>
            <p class="film-role">Lead Actor · Short Film</p>
            <p class="film-desc">Performed the central role of a detective, working closely with the director to develop character and deliver a performance that drove the narrative. Gained first-hand experience of the actor-director relationship, which now shapes how I approach production and support talent on set.</p>
          </div>
        </div>
        <div class="film-card reveal reveal-delay-2">
          <div class="film-embed">
            <iframe src="https://www.youtube.com/embed/JBQ-DYQXGB0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy" title="MAYHEM Film Festival Trailer"></iframe>
          </div>
          <div class="film-overlay"></div>
          <div class="film-info">
            <h3 class="film-title">MAYHEM Film Festival</h3>
            <p class="film-role">Producer · Trailer Edit</p>
            <p class="film-desc">Produced and edited the festival trailer for MAYHEM, curating highlights from multiple shorts to create a high-energy promotional piece. Managed tight turnaround and stakeholder feedback.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- YEAR 3 -->
    <section class="work-section">
      <div class="year-bg">03</div>
      <div class="work-header reveal">
        <h2 class="work-title">Year Three</h2>
        <p class="work-count">2025 — 2026</p>
      </div>
      <div class="films-grid">
        <div class="film-card reveal">
          <div class="coming-soon-card">
            <p class="coming-soon-label">Final Year Project</p>
            <h3 class="coming-soon-title">The Final Contract</h3>
            <p class="coming-soon-sub">Trailer coming soon · Six-day micro-budget shoot</p>
          </div>
          <div class="film-info">
            <h3 class="film-title">The Final Contract</h3>
            <p class="film-role">Producer · Short Film · 2026</p>
            <p class="film-desc">My most ambitious production to date: a six‑day shoot planned and executed on a micro‑budget, requiring constant problem‑solving and adaptive decision‑making. This project is the clearest evidence of my production management capabilities.</p>
          </div>
        </div>
      </div>
    </section>
  </div>

  <!-- CAREER DIRECTION -->
  <section id="career">
    <h2 class="section-label">Direction</h2>
    <div class="career-grid">
      <div class="reveal">
        <h2 class="career-heading">
          Where I'm headed
          <em>Next chapter</em>
        </h2>
        <img src="https://live.staticflickr.com/65535/55167353207_5f21b5f7cb_z.jpg" alt="On location" style="width:100%;margin-top:28px;object-fit:cover;aspect-ratio:4/3;filter:grayscale(15%);">
      </div>
      <div class="career-columns">
        <div class="career-block reveal">
          <h3>Target Roles</h3>
          <p>Project Coordinator · Assistant Production Manager · Development Producer</p>
          <p>These entry points align with my core strength in production organisation and planning. They allow me to build practical industry experience while developing the professional credibility needed to step into a full producing position.</p>
        </div>
        <div class="career-block reveal reveal-delay-1">
          <h3>Why These Companies</h3>
          <p><strong>Rogue Films, Pulse Films, Stink Studios</strong> represent the kind of production companies I want to be part of. Rogue and Stink are globally recognised for commercial and music video work — environments where fast-turnaround, high-craft production is standard. Pulse Films appeals to me specifically because of its development model; they actively cultivate filmmaker talent across documentary, narrative, and branded content.</p>
        </div>
        <div class="career-block reveal reveal-delay-2">
          <h3>Further Education</h3>
          <p>I have accepted an offer from <strong>Royal Holloway, University of London</strong> to study an <strong>MA in Project Management</strong>. My aim is to bridge practical filmmaking experience with formal project management theory. Alongside the masters, I plan to complete PRINCE2 and Agile certifications.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- SKILLS AND DEVELOPMENT -->
  <section id="skills">
    <h2 class="section-label">Skills & Development</h2>
    <div class="career-grid" style="gap:60px;">
      <div class="reveal">
        <h2 class="career-heading">
          What I bring
          <em>And how I grow</em>
        </h2>
        <img src="https://live.staticflickr.com/65535/55168252412_1b10c61542_b.jpg" alt="Behind the scenes" style="width:100%;margin-top:28px;object-fit:cover;aspect-ratio:3/4;filter:grayscale(15%);">
      </div>
      <div>
        <div class="career-block reveal">
          <h3>Production management</h3>
          <p>I have produced student films with budgets up to <strong>£1,500</strong> and crews of 15+. My recent major project involved securing a barn location in Birmingham and coordinating complex equipment‑sharing across multiple productions. I organised fundraising events and implemented detailed scheduling systems to meet strict deadlines.</p>
          <p>On <strong><em>The Final Contract</em></strong> (£1,000 budget), I successfully recast a lead role within 48 hours after identifying performance issues, and managed two disparate locations (shooting range, apartment) while executing a necessary reshoot without delaying the schedule.</p>
          <p>For <strong><em>Blood Moon’s Edge</em></strong> (£1,000 budget, 9‑person crew), I secured logistically challenging locations (Druids Inn & Cave) and mitigated a critical risk when a lead actor was injured — adapting the shooting schedule and narrative to complete the film on time.</p>
        </div>
        <div class="career-block reveal reveal-delay-1">
          <h3>Where I’m still growing</h3>
          <p>My production experience to date has been entirely within short‑form, student‑level filmmaking. I have not yet managed a production with a professional crew, a union structure, or a commercial client — and I recognise that transition requires formal knowledge I am still building. My understanding of contract law, rights management, and distribution is developing rather than established.</p>
        </div>
        <div class="career-block reveal reveal-delay-2">
          <h3>How I’m addressing it</h3>
          <p>This is precisely why I have chosen to pursue an MA in Project Management at Royal Holloway. I want to convert practical instinct into formal, transferable methodology. PRINCE2 and Agile certifications will give me a structured framework for managing projects at scale. I see the gap between where I am and where I want to be not as a weakness, but as a clear training roadmap.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- CV DOWNLOAD SECTION -->
  <section id="cv">
    <h2 class="section-label" style="justify-content: center;">Curriculum Vitae</h2>
    <div class="reveal">
      <p style="font-family: 'Cormorant Garamond', serif; font-size: 18px; font-style: italic; color: var(--muted); max-width: 600px; margin: 0 auto;">
        Full production history, education, and professional experience — available as a PDF.
      </p>
      <a href="CV_Marcus_Dias.pdf" class="cv-button" download>Download CV (PDF)</a>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div class="contact-bg-text">CONTACT</div>
    <p class="contact-eyebrow reveal">Get in touch</p>
    <h2 class="contact-heading reveal">Let's work together</h2>
    <p class="contact-sub reveal">Open to opportunities, collaborations &amp; conversations</p>
    <a href="mailto:vinnydias2003@gmail.com" class="contact-email reveal">vinnydias2003@gmail.com</a>
    <div class="contact-details reveal">
      <span><a href="https://instagram.com/marcusdias24" target="_blank" rel="noopener noreferrer">@marcusdias24</a></span>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <span class="footer-logo">Dias Film Co.</span>
    <span class="footer-copy">© 2026 Marcus Dias. All rights reserved.</span>
  </footer>

  <script>
    // NAV scroll effect
    const navbar = document.getElementById('navbar');
    window.addEventListener('scroll', () => {
      navbar.classList.toggle('scrolled', window.scrollY > 60);
    });

    // Hamburger menu with aria-expanded
    const hamburger = document.getElementById('hamburger');
    const navLinks = document.getElementById('navLinks');
    hamburger.addEventListener('click', () => {
      const expanded = hamburger.getAttribute('aria-expanded') === 'true' ? false : true;
      hamburger.setAttribute('aria-expanded', expanded);
      hamburger.classList.toggle('active');
      navLinks.classList.toggle('open');
    });
    // Close menu when a link is clicked
    document.querySelectorAll('.nav-links a').forEach(link => {
      link.addEventListener('click', () => {
        hamburger.classList.remove('active');
        navLinks.classList.remove('open');
        hamburger.setAttribute('aria-expanded', 'false');
      });
    });

    // Reveal on scroll
    const reveals = document.querySelectorAll('.reveal');
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
        }
      });
    }, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });
    reveals.forEach(el => observer.observe(el));
  </script>
</body>
</html>
