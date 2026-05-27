<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Move & Learn — Viaja. Aprende. Trabaja.</title>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet" />
  <style>
    /* ── RESET & BASE ────────────────────────────────── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --blue-deep:   #0B2C6E;
      --blue-main:   #1A56DB;
      --blue-light:  #3B82F6;
      --blue-pale:   #EFF6FF;
      --green-main:  #16A34A;
      --green-light: #DCFCE7;
      --white:       #FFFFFF;
      --gray-50:     #F8FAFC;
      --gray-100:    #F1F5F9;
      --gray-400:    #94A3B8;
      --gray-600:    #475569;
      --gray-800:    #1E293B;
      --ff-display:  'Syne', sans-serif;
      --ff-body:     'DM Sans', sans-serif;
      --radius:      14px;
      --shadow-sm:   0 1px 3px rgba(11,44,110,.08), 0 1px 2px rgba(11,44,110,.04);
      --shadow-md:   0 4px 20px rgba(11,44,110,.12);
      --shadow-lg:   0 12px 40px rgba(11,44,110,.18);
    }

    html { scroll-behavior: smooth; }
    body {
      font-family: var(--ff-body);
      color: var(--gray-800);
      background: var(--white);
      overflow-x: hidden;
    }

    /* ── NAV ─────────────────────────────────────────── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1rem 6%;
      background: rgba(255,255,255,.85);
      backdrop-filter: blur(16px);
      border-bottom: 1px solid rgba(26,86,219,.08);
      transition: box-shadow .3s;
    }
    nav.scrolled { box-shadow: var(--shadow-md); }
    .nav-logo {
      font-family: var(--ff-display);
      font-weight: 800;
      font-size: 1.35rem;
      color: var(--blue-deep);
      letter-spacing: -.5px;
      text-decoration: none;
    }
    .nav-logo span { color: var(--green-main); }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a {
      font-size: .9rem;
      font-weight: 500;
      color: var(--gray-600);
      text-decoration: none;
      transition: color .2s;
    }
    .nav-links a:hover { color: var(--blue-main); }
    .nav-cta {
      background: var(--blue-main);
      color: var(--white) !important;
      padding: .5rem 1.2rem;
      border-radius: 50px;
      transition: background .2s, transform .15s !important;
    }
    .nav-cta:hover { background: var(--blue-deep) !important; transform: translateY(-1px); }

    /* hamburger */
    .hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; background: none; border: none; }
    .hamburger span { display: block; width: 24px; height: 2px; background: var(--blue-deep); border-radius: 2px; transition: .3s; }
    .hamburger.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
    .hamburger.open span:nth-child(2) { opacity: 0; }
    .hamburger.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

    /* ── HERO ────────────────────────────────────────── */
    #hero {
      min-height: 100vh;
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      padding: 0 6%;
      padding-top: 80px;
      position: relative;
      overflow: hidden;
      background: linear-gradient(135deg, #EFF6FF 0%, #DBEAFE 40%, #F0FDF4 100%);
    }

    /* animated blobs */
    .blob {
      position: absolute;
      border-radius: 50%;
      filter: blur(70px);
      opacity: .45;
      animation: drift 8s ease-in-out infinite alternate;
    }
    .blob-1 { width: 520px; height: 520px; background: #93C5FD; top: -120px; right: -80px; animation-delay: 0s; }
    .blob-2 { width: 360px; height: 360px; background: #86EFAC; bottom: -80px; left: 10%; animation-delay: 2s; }
    .blob-3 { width: 260px; height: 260px; background: #BFDBFE; top: 50%; left: 45%; animation-delay: 4s; }
    @keyframes drift { from { transform: translateY(0) scale(1); } to { transform: translateY(-30px) scale(1.06); } }

    .hero-text { position: relative; z-index: 2; }
    .hero-badge {
      display: inline-flex; align-items: center; gap: .5rem;
      background: var(--green-light);
      color: var(--green-main);
      font-size: .8rem;
      font-weight: 600;
      padding: .35rem .9rem;
      border-radius: 50px;
      margin-bottom: 1.5rem;
      letter-spacing: .3px;
    }
    .hero-badge::before { content: '✈'; font-size: 1rem; }

    .hero-title {
      font-family: var(--ff-display);
      font-weight: 800;
      font-size: clamp(2.4rem, 4.5vw, 4rem);
      line-height: 1.1;
      color: var(--blue-deep);
      margin-bottom: 1.2rem;
    }
    .hero-title em {
      font-style: normal;
      background: linear-gradient(90deg, var(--blue-main), var(--green-main));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .hero-sub {
      font-size: 1.1rem;
      line-height: 1.7;
      color: var(--gray-600);
      max-width: 480px;
      margin-bottom: 2.2rem;
    }

    .hero-buttons { display: flex; gap: 1rem; flex-wrap: wrap; }
    .btn-primary {
      display: inline-flex; align-items: center; gap: .5rem;
      background: var(--blue-main);
      color: var(--white);
      font-family: var(--ff-body);
      font-size: 1rem;
      font-weight: 600;
      padding: .85rem 2rem;
      border-radius: 50px;
      text-decoration: none;
      border: none;
      cursor: pointer;
      box-shadow: 0 4px 16px rgba(26,86,219,.35);
      transition: transform .2s, background .2s, box-shadow .2s;
    }
    .btn-primary:hover { background: var(--blue-deep); transform: translateY(-2px); box-shadow: 0 8px 24px rgba(26,86,219,.4); }
    .btn-secondary {
      display: inline-flex; align-items: center; gap: .5rem;
      background: transparent;
      color: var(--blue-main);
      font-family: var(--ff-body);
      font-size: 1rem;
      font-weight: 600;
      padding: .85rem 2rem;
      border-radius: 50px;
      text-decoration: none;
      border: 2px solid var(--blue-main);
      cursor: pointer;
      transition: background .2s, color .2s, transform .2s;
    }
    .btn-secondary:hover { background: var(--blue-main); color: var(--white); transform: translateY(-2px); }

    /* hero visual */
    .hero-visual { position: relative; z-index: 2; display: flex; justify-content: center; align-items: center; }
    .hero-card-wrap {
      position: relative;
      width: 100%;
      max-width: 440px;
    }
    .hero-main-card {
      background: var(--white);
      border-radius: 24px;
      padding: 2rem;
      box-shadow: var(--shadow-lg);
      position: relative;
      z-index: 2;
    }
    .card-map {
      width: 100%;
      height: 200px;
      background: linear-gradient(135deg, #DBEAFE 0%, #E0F2FE 50%, #DCFCE7 100%);
      border-radius: 14px;
      margin-bottom: 1.2rem;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 4rem;
      position: relative;
      overflow: hidden;
    }
    .card-map::after {
      content: '';
      position: absolute; inset: 0;
      background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%231A56DB' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
    }
    .destination-pins { display: flex; gap: .6rem; flex-wrap: wrap; margin-bottom: .8rem; }
    .pin {
      display: flex; align-items: center; gap: .35rem;
      background: var(--blue-pale);
      color: var(--blue-main);
      font-size: .78rem;
      font-weight: 600;
      padding: .3rem .75rem;
      border-radius: 50px;
    }
    .pin span { font-size: 1rem; }
    .card-label {
      font-family: var(--ff-display);
      font-size: 1rem;
      font-weight: 700;
      color: var(--blue-deep);
    }
    .card-sub { font-size: .82rem; color: var(--gray-400); margin-top: .2rem; }

    /* floating cards */
    .float-card {
      position: absolute;
      background: var(--white);
      border-radius: var(--radius);
      padding: .8rem 1rem;
      box-shadow: var(--shadow-md);
      display: flex;
      align-items: center;
      gap: .6rem;
      font-size: .82rem;
      font-weight: 500;
      white-space: nowrap;
      animation: float-up 6s ease-in-out infinite alternate;
    }
    .float-card-1 { top: -20px; right: -30px; animation-delay: 0s; }
    .float-card-2 { bottom: 30px; left: -40px; animation-delay: 2s; }
    .float-icon { font-size: 1.3rem; }
    @keyframes float-up { from { transform: translateY(0); } to { transform: translateY(-12px); } }

    /* stats bar */
    .hero-stats {
      display: flex;
      gap: 2.5rem;
      margin-top: 3rem;
    }
    .stat-item { }
    .stat-num {
      font-family: var(--ff-display);
      font-size: 1.8rem;
      font-weight: 800;
      color: var(--blue-deep);
      line-height: 1;
    }
    .stat-label { font-size: .8rem; color: var(--gray-400); margin-top: .2rem; }

    /* ── SECTION SHARED ──────────────────────────────── */
    section { padding: 6rem 6%; }
    .section-tag {
      display: inline-block;
      font-size: .75rem;
      font-weight: 700;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      color: var(--blue-main);
      margin-bottom: .8rem;
    }
    .section-title {
      font-family: var(--ff-display);
      font-size: clamp(1.8rem, 3vw, 2.6rem);
      font-weight: 800;
      color: var(--blue-deep);
      line-height: 1.2;
      margin-bottom: 1rem;
    }
    .section-sub {
      font-size: 1.05rem;
      line-height: 1.7;
      color: var(--gray-600);
      max-width: 560px;
    }

    /* ── ABOUT ───────────────────────────────────────── */
    #about {
      background: var(--white);
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 5rem;
      align-items: center;
    }
    .about-visual { position: relative; }
    .about-img-bg {
      width: 100%;
      aspect-ratio: 4/3;
      background: linear-gradient(135deg, #DBEAFE, #DCFCE7);
      border-radius: 24px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 5rem;
      position: relative;
      overflow: hidden;
    }
    .about-img-bg::before {
      content: '';
      position: absolute; inset: 0;
      background: radial-gradient(circle at 30% 70%, rgba(26,86,219,.15) 0%, transparent 60%);
    }
    .about-badge-card {
      position: absolute;
      bottom: -20px;
      right: -20px;
      background: var(--blue-main);
      color: var(--white);
      border-radius: var(--radius);
      padding: 1.2rem 1.4rem;
      box-shadow: var(--shadow-md);
      text-align: center;
    }
    .about-badge-num {
      font-family: var(--ff-display);
      font-size: 2rem;
      font-weight: 800;
      line-height: 1;
    }
    .about-badge-txt { font-size: .75rem; opacity: .85; margin-top: .2rem; }

    .about-content .section-sub { max-width: 100%; }
    .pillars { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 2rem; }
    .pillar {
      background: var(--gray-50);
      border-radius: var(--radius);
      padding: 1.1rem;
      border-left: 3px solid var(--blue-light);
      transition: transform .2s, box-shadow .2s;
    }
    .pillar:hover { transform: translateY(-3px); box-shadow: var(--shadow-sm); }
    .pillar-icon { font-size: 1.4rem; margin-bottom: .4rem; }
    .pillar-title { font-weight: 700; font-size: .9rem; color: var(--blue-deep); }
    .pillar-desc { font-size: .8rem; color: var(--gray-600); margin-top: .2rem; line-height: 1.5; }

    /* ── SERVICES ────────────────────────────────────── */
    #services { background: var(--gray-50); }
    .services-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 3.5rem; flex-wrap: wrap; gap: 1.5rem; }
    .services-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem; }

    .service-card {
      background: var(--white);
      border-radius: 20px;
      padding: 2rem;
      box-shadow: var(--shadow-sm);
      border: 1px solid rgba(26,86,219,.06);
      transition: transform .3s, box-shadow .3s;
      position: relative;
      overflow: hidden;
    }
    .service-card::before {
      content: '';
      position: absolute; top: 0; left: 0; right: 0;
      height: 3px;
      background: linear-gradient(90deg, var(--blue-main), var(--green-main));
      transform: scaleX(0);
      transition: transform .3s;
      transform-origin: left;
    }
    .service-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-lg); }
    .service-card:hover::before { transform: scaleX(1); }

    .service-icon-wrap {
      width: 56px; height: 56px;
      border-radius: 14px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.6rem;
      margin-bottom: 1.2rem;
    }
    .icon-blue { background: var(--blue-pale); }
    .icon-green { background: var(--green-light); }
    .icon-mix { background: linear-gradient(135deg, var(--blue-pale), var(--green-light)); }

    .service-card h3 {
      font-family: var(--ff-display);
      font-size: 1.1rem;
      font-weight: 700;
      color: var(--blue-deep);
      margin-bottom: .6rem;
    }
    .service-card p { font-size: .9rem; line-height: 1.65; color: var(--gray-600); }
    .service-tag {
      display: inline-block;
      margin-top: 1rem;
      font-size: .72rem;
      font-weight: 700;
      letter-spacing: .5px;
      text-transform: uppercase;
      color: var(--blue-main);
      background: var(--blue-pale);
      padding: .25rem .65rem;
      border-radius: 50px;
    }

    /* featured service */
    .service-card.featured {
      background: linear-gradient(135deg, var(--blue-deep) 0%, #1A56DB 100%);
      color: var(--white);
      border: none;
    }
    .service-card.featured::before { display: none; }
    .service-card.featured h3 { color: var(--white); }
    .service-card.featured p { color: rgba(255,255,255,.75); }
    .service-card.featured .service-tag { background: rgba(255,255,255,.2); color: var(--white); }

    /* ── CONTACT ─────────────────────────────────────── */
    #contact {
      background: linear-gradient(135deg, var(--blue-deep) 0%, #1A3C8B 100%);
      color: var(--white);
      position: relative;
      overflow: hidden;
    }
    #contact::before {
      content: '';
      position: absolute; inset: 0;
      background: url("data:image/svg+xml,%3Csvg width='80' height='80' viewBox='0 0 80 80' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M0 0h80v80H0z'/%3E%3Cpath d='M20 20h40v40H20z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
    }
    .contact-inner { position: relative; z-index: 1; display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; align-items: start; }
    #contact .section-tag { color: #93C5FD; }
    #contact .section-title { color: var(--white); }
    #contact .section-sub { color: rgba(255,255,255,.7); }

    .contact-info { margin-top: 2.5rem; display: flex; flex-direction: column; gap: 1.2rem; }
    .contact-item {
      display: flex;
      align-items: center;
      gap: 1rem;
      padding: 1rem 1.2rem;
      background: rgba(255,255,255,.07);
      border-radius: var(--radius);
      border: 1px solid rgba(255,255,255,.1);
      backdrop-filter: blur(8px);
      transition: background .2s;
    }
    .contact-item:hover { background: rgba(255,255,255,.12); }
    .contact-item-icon { font-size: 1.3rem; }
    .contact-item-text { }
    .contact-item-label { font-size: .75rem; color: rgba(255,255,255,.5); font-weight: 500; }
    .contact-item-val { font-size: .95rem; color: var(--white); font-weight: 600; }

    /* form */
    .contact-form {
      background: var(--white);
      border-radius: 24px;
      padding: 2.5rem;
    }
    .form-title {
      font-family: var(--ff-display);
      font-size: 1.3rem;
      font-weight: 700;
      color: var(--blue-deep);
      margin-bottom: 1.5rem;
    }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
    .form-group { display: flex; flex-direction: column; gap: .4rem; margin-bottom: 1rem; }
    .form-group label { font-size: .82rem; font-weight: 600; color: var(--gray-600); }
    .form-group input,
    .form-group select,
    .form-group textarea {
      font-family: var(--ff-body);
      font-size: .9rem;
      color: var(--gray-800);
      background: var(--gray-50);
      border: 1.5px solid var(--gray-100);
      border-radius: 10px;
      padding: .75rem 1rem;
      outline: none;
      transition: border-color .2s, box-shadow .2s;
      resize: vertical;
    }
    .form-group input:focus,
    .form-group select:focus,
    .form-group textarea:focus {
      border-color: var(--blue-main);
      box-shadow: 0 0 0 3px rgba(26,86,219,.1);
      background: var(--white);
    }
    .form-submit {
      width: 100%;
      background: var(--blue-main);
      color: var(--white);
      font-family: var(--ff-body);
      font-size: 1rem;
      font-weight: 700;
      padding: .9rem;
      border-radius: 50px;
      border: none;
      cursor: pointer;
      box-shadow: 0 4px 14px rgba(26,86,219,.35);
      transition: background .2s, transform .2s;
      margin-top: .5rem;
    }
    .form-submit:hover { background: var(--blue-deep); transform: translateY(-1px); }
    .form-submit.success { background: var(--green-main); }

    /* ── FOOTER ──────────────────────────────────────── */
    footer {
      background: #070F24;
      color: rgba(255,255,255,.45);
      text-align: center;
      padding: 2rem 6%;
      font-size: .85rem;
    }
    footer a { color: rgba(255,255,255,.6); text-decoration: none; }
    footer a:hover { color: var(--white); }
    .footer-inner { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 1rem; }
    .footer-logo {
      font-family: var(--ff-display);
      font-size: 1.1rem;
      font-weight: 800;
      color: var(--white);
    }
    .footer-logo span { color: #4ADE80; }
    .footer-links { display: flex; gap: 1.5rem; }

    /* ── ANIMATIONS ──────────────────────────────────── */
    .reveal {
      opacity: 0;
      transform: translateY(28px);
      transition: opacity .6s ease, transform .6s ease;
    }
    .reveal.visible { opacity: 1; transform: translateY(0); }
    .reveal-delay-1 { transition-delay: .1s; }
    .reveal-delay-2 { transition-delay: .2s; }
    .reveal-delay-3 { transition-delay: .3s; }
    .reveal-delay-4 { transition-delay: .4s; }
    .reveal-delay-5 { transition-delay: .5s; }

    /* ── RESPONSIVE ──────────────────────────────────── */
    @media (max-width: 900px) {
      #hero { grid-template-columns: 1fr; text-align: center; gap: 3rem; padding-top: 100px; padding-bottom: 4rem; }
      .hero-buttons { justify-content: center; }
      .hero-stats { justify-content: center; }
      .hero-visual { display: none; }

      #about { grid-template-columns: 1fr; gap: 3rem; }
      .services-grid { grid-template-columns: 1fr 1fr; }
      .contact-inner { grid-template-columns: 1fr; gap: 3rem; }
      .services-header { flex-direction: column; align-items: flex-start; }
      .nav-links { display: none; flex-direction: column; position: absolute; top: 100%; left: 0; right: 0; background: var(--white); padding: 1.5rem 6%; gap: 1rem; box-shadow: var(--shadow-md); }
      .nav-links.open { display: flex; }
      .hamburger { display: flex; }
      .pillars { grid-template-columns: 1fr; }
    }
    @media (max-width: 560px) {
      section { padding: 4rem 5%; }
      .services-grid { grid-template-columns: 1fr; }
      .form-row { grid-template-columns: 1fr; }
      .footer-inner { flex-direction: column; text-align: center; }
    }
  </style>
</head>
<body>

  <!-- ── NAV ──────────────────────────────────────── -->
  <nav id="navbar">
    <a href="#" class="nav-logo">Move<span>&</span>Learn</a>
    <ul class="nav-links" id="navLinks">
      <li><a href="#about">Nosotros</a></li>
      <li><a href="#services">Servicios</a></li>
      <li><a href="#contact" class="nav-cta">Comienza ahora →</a></li>
    </ul>
    <button class="hamburger" id="hamburger" aria-label="Menú">
      <span></span><span></span><span></span>
    </button>
  </nav>

  <!-- ── HERO ─────────────────────────────────────── -->
  <section id="hero">
    <!-- blobs -->
    <div class="blob blob-1"></div>
    <div class="blob blob-2"></div>
    <div class="blob blob-3"></div>

    <div class="hero-text">
      <div class="hero-badge">Para jóvenes que no se conforman</div>
      <h1 class="hero-title">
        Viaja.<br>
        Aprende.<br>
        <em>Trabaja el mundo.</em>
      </h1>
      <p class="hero-sub">
        Conectamos a jóvenes entre 18 y 30 años con experiencias internacionales reales: trabajo flexible, aprendizaje auténtico y aventura sin límites, todo en un solo lugar.
      </p>
      <div class="hero-buttons">
        <a href="#services" class="btn-primary">Explora nuestros planes ✦</a>
        <a href="#about" class="btn-secondary">¿Cómo funciona?</a>
      </div>
      <div class="hero-stats">
        <div class="stat-item">
          <div class="stat-num">+200</div>
          <div class="stat-label">Jóvenes asesorados</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">15+</div>
          <div class="stat-label">Destinos activos</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">96%</div>
          <div class="stat-label">Satisfacción</div>
        </div>
      </div>
    </div>

    <div class="hero-visual">
      <div class="hero-card-wrap">
        <!-- floating badges -->
        <div class="float-card float-card-1">
          <span class="float-icon">💼</span>
          <div>
            <div style="font-weight:700;color:var(--blue-deep);font-size:.85rem;">Empleo remoto</div>
            <div style="color:var(--gray-400);font-size:.75rem;">Desde cualquier destino</div>
          </div>
        </div>
        <div class="float-card float-card-2">
          <span class="float-icon">🎓</span>
          <div>
            <div style="font-weight:700;color:var(--blue-deep);font-size:.85rem;">Cursos internacionales</div>
            <div style="color:var(--gray-400);font-size:.75rem;">Certificados reconocidos</div>
          </div>
        </div>

        <!-- main card -->
        <div class="hero-main-card">
          <div class="card-map">🌍</div>
          <div class="destination-pins">
            <div class="pin"><span>🇩🇪</span> Berlín</div>
            <div class="pin"><span>🇨🇦</span> Toronto</div>
            <div class="pin"><span>🇦🇺</span> Melbourne</div>
            <div class="pin"><span>🇳🇱</span> Ámsterdam</div>
            <div class="pin"><span>🇯🇵</span> Tokio</div>
          </div>
          <div class="card-label">Tu próximo destino te espera</div>
          <div class="card-sub">Asesoría personalizada · Visas · Trabajo · Comunidad</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ── ABOUT ─────────────────────────────────────── -->
  <section id="about">
    <div class="about-visual reveal">
      <div class="about-img-bg">🌐</div>
      <div class="about-badge-card">
        <div class="about-badge-num">3 en 1</div>
        <div class="about-badge-txt">Viaje · Trabajo · Aprendizaje</div>
      </div>
    </div>

    <div class="about-content">
      <span class="section-tag reveal">Sobre Nosotros</span>
      <h2 class="section-title reveal reveal-delay-1">Más que un viaje,<br>una transformación real.</h2>
      <p class="section-sub reveal reveal-delay-2">
        Move and Learn nació para romper la idea de que viajar, estudiar y trabajar son cosas separadas. Somos un equipo apasionado por conectar a jóvenes latinoamericanos con oportunidades que los hagan crecer en todos los sentidos.
      </p>
      <p class="section-sub reveal reveal-delay-3" style="margin-top:1rem;">
        No somos una agencia de viajes tradicional. Somos tus aliados estratégicos: te acompañamos desde la decisión hasta que aterrizas y más allá.
      </p>

      <div class="pillars">
        <div class="pillar reveal reveal-delay-1">
          <div class="pillar-icon">✈️</div>
          <div class="pillar-title">Asesoría integral de viaje</div>
          <div class="pillar-desc">Planificación completa adaptada a tu presupuesto y objetivos.</div>
        </div>
        <div class="pillar reveal reveal-delay-2">
          <div class="pillar-icon">💡</div>
          <div class="pillar-title">Conexión con empleos reales</div>
          <div class="pillar-desc">Acceso a oportunidades laborales flexibles y remotas.</div>
        </div>
        <div class="pillar reveal reveal-delay-3">
          <div class="pillar-icon">📚</div>
          <div class="pillar-title">Aprendizaje continuo</div>
          <div class="pillar-desc">Idiomas, habilidades digitales y más en destino.</div>
        </div>
        <div class="pillar reveal reveal-delay-4">
          <div class="pillar-icon">🤝</div>
          <div class="pillar-title">Comunidad activa</div>
          <div class="pillar-desc">Red de jóvenes viajeros que se apoyan mutuamente.</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ── SERVICES ───────────────────────────────────── -->
  <section id="services">
    <div class="services-header">
      <div>
        <span class="section-tag reveal">Servicios</span>
        <h2 class="section-title reveal reveal-delay-1">Todo lo que necesitas<br>en un solo lugar.</h2>
      </div>
      <p class="section-sub reveal reveal-delay-2" style="max-width:340px;">
        Diseñamos el camino completo para que tu aventura internacional sea exitosa, segura y transformadora.
      </p>
    </div>

    <div class="services-grid">
      <div class="service-card reveal reveal-delay-1">
        <div class="service-icon-wrap icon-blue">🗺️</div>
        <h3>Planificación de Viaje</h3>
        <p>Itinerarios personalizados según tus metas, fechas y presupuesto. Vuelos, alojamiento y seguros, todo coordinado para ti.</p>
        <span class="service-tag">Planeación</span>
      </div>

      <div class="service-card featured reveal reveal-delay-2">
        <div class="service-icon-wrap" style="background:rgba(255,255,255,.15)">💼</div>
        <h3>Conexión Laboral Internacional</h3>
        <p>Te vinculamos con empleos remotos y flexibles en empresas internacionales que buscan talento joven latinoamericano.</p>
        <span class="service-tag">⭐ Más popular</span>
      </div>

      <div class="service-card reveal reveal-delay-3">
        <div class="service-icon-wrap icon-green">🎓</div>
        <h3>Programas de Idiomas</h3>
        <p>Accede a cursos de inglés, alemán, francés y más en academias reconocidas internacionalmente durante tu estadía.</p>
        <span class="service-tag">Aprendizaje</span>
      </div>

      <div class="service-card reveal reveal-delay-1">
        <div class="service-icon-wrap icon-green">📋</div>
        <h3>Gestión de Visas y Docs</h3>
        <p>Te guiamos paso a paso en el proceso de visa de trabajo o estudiante. Checklist, documentos y acompañamiento experto.</p>
        <span class="service-tag">Legal</span>
      </div>

      <div class="service-card reveal reveal-delay-2">
        <div class="service-icon-wrap icon-blue">🏠</div>
        <h3>Alojamiento Temporal</h3>
        <p>Redes de hospedaje seguro con otros jóvenes viajeros o alojamientos verificados cerca de centros de trabajo o estudio.</p>
        <span class="service-tag">Logística</span>
      </div>

      <div class="service-card reveal reveal-delay-3">
        <div class="service-icon-wrap icon-mix">👥</div>
        <h3>Comunidad Move & Learn</h3>
        <p>Únete a una comunidad activa de jóvenes que comparten recursos, consejos, oportunidades y experiencias en tiempo real.</p>
        <span class="service-tag">Comunidad</span>
      </div>
    </div>
  </section>

  <!-- ── CONTACT ────────────────────────────────────── -->
  <section id="contact">
    <div class="contact-inner">
      <div>
        <span class="section-tag reveal">Contacto</span>
        <h2 class="section-title reveal reveal-delay-1">¿Listo para dar el<br>primer paso?</h2>
        <p class="section-sub reveal reveal-delay-2">
          Cuéntanos tu sueño de viaje y nuestro equipo te responderá en menos de 24 horas con un plan personalizado.
        </p>

        <div class="contact-info">
          <div class="contact-item reveal reveal-delay-2">
            <span class="contact-item-icon">📍</span>
            <div class="contact-item-text">
              <div class="contact-item-label">Ubicación</div>
              <div class="contact-item-val">Colombia · Atención 100% online</div>
            </div>
          </div>
          <div class="contact-item reveal reveal-delay-3" style="cursor:pointer;" onclick="window.open('https://wa.me/573145529919?text=Hola%20Move%20%26%20Learn%2C%20quiero%20m%C3%A1s%20informaci%C3%B3n%20%F0%9F%8C%8D','_blank')">
            <span class="contact-item-icon">💬</span>
            <div class="contact-item-text">
              <div class="contact-item-label">WhatsApp</div>
              <div class="contact-item-val">+57 314 552 9919</div>
            </div>
          </div>
          <div class="contact-item reveal reveal-delay-5">
            <span class="contact-item-icon">🕐</span>
            <div class="contact-item-text">
              <div class="contact-item-label">Horario</div>
              <div class="contact-item-val">Lun–Vie · 8 am – 6 pm (COT)</div>
            </div>
          </div>
        </div>
      </div>

      <div class="contact-form reveal reveal-delay-2">
        <div class="form-title">Cuéntanos tu aventura ✈️</div>
        <div class="form-row">
          <div class="form-group">
            <label for="fname">Nombre</label>
            <input type="text" id="fname" placeholder="Tu nombre" />
          </div>
          <div class="form-group">
            <label for="lname">Apellido</label>
            <input type="text" id="lname" placeholder="Tu apellido" />
          </div>
        </div>
        <div class="form-group">
          <label for="email">Correo electrónico</label>
          <input type="email" id="email" placeholder="tu@email.com" />
        </div>
        <div class="form-group">
          <label for="destino">¿A dónde quieres ir?</label>
          <select id="destino">
            <option value="" disabled selected>Selecciona un destino</option>
            <option>Europa (Alemania, Países Bajos, España…)</option>
            <option>Norteamérica (Canadá, EE.UU.)</option>
            <option>Oceanía (Australia, Nueva Zelanda)</option>
            <option>Asia (Japón, Corea, Tailandia…)</option>
            <option>No sé aún, quiero asesoría</option>
          </select>
        </div>
        <div class="form-group">
          <label for="mensaje">Cuéntanos más sobre tus planes</label>
          <textarea id="mensaje" rows="4" placeholder="¿Cuándo quieres viajar? ¿Qué esperas lograr? ¿Qué preguntas tienes?"></textarea>
        </div>
        <button class="form-submit" id="formSubmit">Enviar mensaje →</button>
      </div>
    </div>
  </section>

  <!-- ── FOOTER ─────────────────────────────────────── -->
  <footer>
    <div class="footer-inner">
      <span class="footer-logo">Move<span>&</span>Learn</span>
      <span>© 2026 Move and Learn. Hecho con ❤️ para los que se atreven.</span>
      <div class="footer-links">
        <a href="#hero">Inicio</a>
        <a href="#about">Nosotros</a>
        <a href="#services">Servicios</a>
        <a href="#contact">Contacto</a>
      </div>
    </div>
  </footer>

  <!-- ── SCRIPTS ─────────────────────────────────────── -->
  <script>
    // Navbar scroll shadow
    const navbar = document.getElementById('navbar');
    window.addEventListener('scroll', () => {
      navbar.classList.toggle('scrolled', window.scrollY > 20);
    });

    // Hamburger
    const hamburger = document.getElementById('hamburger');
    const navLinks = document.getElementById('navLinks');
    hamburger.addEventListener('click', () => {
      hamburger.classList.toggle('open');
      navLinks.classList.toggle('open');
    });
    navLinks.querySelectorAll('a').forEach(a => {
      a.addEventListener('click', () => {
        hamburger.classList.remove('open');
        navLinks.classList.remove('open');
      });
    });

    // Reveal on scroll
    const reveals = document.querySelectorAll('.reveal');
    const observer = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          e.target.classList.add('visible');
          observer.unobserve(e.target);
        }
      });
    }, { threshold: 0.12 });
    reveals.forEach(r => observer.observe(r));

    // Form submit
    const btn = document.getElementById('formSubmit');
    btn.addEventListener('click', () => {
      const name = document.getElementById('fname').value.trim();
      const email = document.getElementById('email').value.trim();
      if (!name || !email) {
        btn.style.background = '#EF4444';
        btn.textContent = '¡Completa nombre y correo!';
        setTimeout(() => {
          btn.style.background = '';
          btn.textContent = 'Enviar mensaje →';
        }, 2000);
        return;
      }
      btn.classList.add('success');
      btn.textContent = '✓ Mensaje enviado — te escribimos pronto';
      setTimeout(() => {
        btn.classList.remove('success');
        btn.textContent = 'Enviar mensaje →';
      }, 4000);
    });
  </script>

  <!-- ── BOTONES FLOTANTES WHATSAPP & INSTAGRAM ──────── -->
  <style>
    .float-social {
      position: fixed;
      bottom: 28px;
      right: 24px;
      z-index: 999;
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 12px;
    }

    .float-btn {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 0 18px 0 14px;
      height: 52px;
      border-radius: 50px;
      text-decoration: none;
      font-family: var(--ff-body);
      font-size: .88rem;
      font-weight: 600;
      color: #fff;
      box-shadow: 0 4px 18px rgba(0,0,0,.22);
      transition: transform .2s, box-shadow .2s, width .3s;
      overflow: hidden;
      white-space: nowrap;
    }

    .float-btn svg {
      flex-shrink: 0;
      width: 24px;
      height: 24px;
    }

    .float-btn .btn-label {
      max-width: 0;
      overflow: hidden;
      opacity: 0;
      transition: max-width .35s ease, opacity .25s ease;
    }

    .float-btn:hover .btn-label {
      max-width: 160px;
      opacity: 1;
    }

    .float-btn:hover {
      transform: translateY(-3px);
      box-shadow: 0 8px 28px rgba(0,0,0,.28);
    }

    .float-wa  { background: #25D366; }
    .float-wa:hover  { background: #1ebe5a; }
    .float-ig  { background: linear-gradient(135deg, #f09433, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888); }

    /* tooltip pulse ring on whatsapp */
    .float-wa::after {
      content: '';
      position: absolute;
      width: 52px; height: 52px;
      border-radius: 50%;
      background: rgba(37,211,102,.35);
      animation: pulse-ring 2.5s ease-out infinite;
      pointer-events: none;
    }
    @keyframes pulse-ring {
      0%   { transform: scale(.9); opacity: .7; }
      70%  { transform: scale(1.5); opacity: 0; }
      100% { opacity: 0; }
    }
  </style>

  <div class="float-social">
    <!-- Instagram -->
    <a class="float-btn float-ig"
       href="https://www.instagram.com/move.learn_"
       target="_blank"
       rel="noopener"
       aria-label="Instagram Move and Learn">
      <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
        <rect x="2" y="2" width="20" height="20" rx="5" ry="5" stroke="#fff" stroke-width="2"/>
        <circle cx="12" cy="12" r="4.5" stroke="#fff" stroke-width="2"/>
        <circle cx="17.5" cy="6.5" r="1.2" fill="#fff"/>
      </svg>
      <span class="btn-label">@move.learn_</span>
    </a>

    <!-- WhatsApp -->
    <a class="float-btn float-wa"
       href="https://wa.me/573145529919?text=Hola%20Move%20%26%20Learn%2C%20quiero%20m%C3%A1s%20informaci%C3%B3n%20%F0%9F%8C%8D"
       target="_blank"
       rel="noopener"
       aria-label="WhatsApp Move and Learn">
      <svg viewBox="0 0 24 24" fill="#fff" xmlns="http://www.w3.org/2000/svg">
        <path d="M20.52 3.48A11.93 11.93 0 0 0 12 0C5.37 0 0 5.37 0 12c0 2.11.55 4.16 1.6 5.97L0 24l6.22-1.57A11.96 11.96 0 0 0 12 24c6.63 0 12-5.37 12-12 0-3.21-1.25-6.22-3.48-8.52zM12 22c-1.85 0-3.66-.5-5.24-1.43l-.37-.22-3.89.98.99-3.77-.24-.39A9.94 9.94 0 0 1 2 12C2 6.49 6.49 2 12 2c2.67 0 5.17 1.04 7.05 2.95A9.93 9.93 0 0 1 22 12c0 5.51-4.49 10-10 10zm5.47-7.4c-.3-.15-1.77-.87-2.04-.97-.28-.1-.48-.15-.68.15-.2.3-.77.97-.94 1.17-.17.2-.35.22-.65.07-.3-.15-1.26-.46-2.4-1.47-.89-.79-1.49-1.76-1.66-2.06-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.07-.15-.68-1.63-.93-2.23-.24-.58-.49-.5-.68-.51h-.58c-.2 0-.52.07-.79.37-.27.3-1.04 1.01-1.04 2.47s1.07 2.87 1.21 3.07c.15.2 2.1 3.2 5.08 4.49.71.31 1.27.49 1.7.63.71.22 1.36.19 1.87.12.57-.08 1.77-.72 2.02-1.42.25-.7.25-1.3.17-1.42-.07-.12-.27-.19-.57-.34z"/>
      </svg>
      <span class="btn-label">Escríbenos</span>
    </a>
  </div>

</body>
</html>
