<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Estilo & Elegância | Boutique Feminina — Barreiras BA</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Jost:wght@200;300;400;500&display=swap" rel="stylesheet">
  <style>
    :root {
      --black: #0a0a0a;
      --white: #fdfaf6;
      --gold: #c8a96e;
      --gold-light: #e8d5a3;
      --red: #b5202e;
      --red-dark: #8a1520;
      --gray: #2a2a2a;
      --gray-mid: #6b6b6b;
      --gray-light: #e8e3dc;
    }

    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      background: var(--black);
      color: var(--white);
      font-family: 'Jost', sans-serif;
      font-weight: 300;
      overflow-x: hidden;
    }

    /* ─── SCROLLBAR ─── */
    ::-webkit-scrollbar { width: 4px; }
    ::-webkit-scrollbar-track { background: var(--black); }
    ::-webkit-scrollbar-thumb { background: var(--gold); }

    /* ─── NAV ─── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; justify-content: space-between; align-items: center;
      padding: 1.4rem 4vw;
      background: linear-gradient(to bottom, rgba(10,10,10,0.95) 0%, transparent 100%);
      backdrop-filter: blur(2px);
      border-bottom: 1px solid rgba(200,169,110,0.08);
      transition: background 0.4s;
    }
    nav.scrolled {
      background: rgba(10,10,10,0.97);
      border-bottom-color: rgba(200,169,110,0.2);
    }
    .nav-logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.35rem;
      font-weight: 400;
      letter-spacing: 0.18em;
      color: var(--gold);
      text-decoration: none;
      text-transform: uppercase;
    }
    .nav-logo span { color: var(--white); }
    .nav-links {
      display: flex; gap: 2.5rem;
      list-style: none;
    }
    .nav-links a {
      color: rgba(253,250,246,0.7);
      text-decoration: none;
      font-size: 0.72rem;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      transition: color 0.3s;
    }
    .nav-links a:hover { color: var(--gold); }
    .nav-whatsapp {
      background: var(--gold);
      color: var(--black) !important;
      padding: 0.55rem 1.3rem;
      font-weight: 500 !important;
      transition: background 0.3s !important;
    }
    .nav-whatsapp:hover { background: var(--gold-light) !important; color: var(--black) !important; }
    .hamburger {
      display: none; flex-direction: column; gap: 5px; cursor: pointer; padding: 4px;
    }
    .hamburger span {
      display: block; width: 24px; height: 1px;
      background: var(--gold); transition: all 0.3s;
    }

    /* ─── HERO ─── */
    #hero {
      position: relative; min-height: 100svh;
      display: flex; align-items: center;
      overflow: hidden;
    }
    .hero-bg {
      position: absolute; inset: 0;
      background:
        radial-gradient(ellipse 80% 60% at 70% 40%, rgba(181,32,46,0.12) 0%, transparent 60%),
        radial-gradient(ellipse 50% 80% at 85% 80%, rgba(200,169,110,0.08) 0%, transparent 50%),
        linear-gradient(135deg, #0a0a0a 0%, #1a1008 100%);
    }
    .hero-grid {
      position: absolute; inset: 0;
      background-image:
        linear-gradient(rgba(200,169,110,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(200,169,110,0.03) 1px, transparent 1px);
      background-size: 60px 60px;
    }
    .hero-content {
      position: relative; z-index: 2;
      padding: 0 4vw;
      max-width: 700px;
      animation: fadeUp 1.2s ease both;
    }
    .hero-tag {
      display: inline-block;
      font-size: 0.65rem;
      letter-spacing: 0.35em;
      text-transform: uppercase;
      color: var(--gold);
      border: 1px solid rgba(200,169,110,0.4);
      padding: 0.45rem 1rem;
      margin-bottom: 2rem;
      animation: fadeUp 1s 0.2s ease both;
    }
    .hero-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(3rem, 8vw, 7rem);
      font-weight: 300;
      line-height: 0.95;
      margin-bottom: 1.5rem;
      animation: fadeUp 1s 0.35s ease both;
    }
    .hero-title em {
      font-style: italic;
      color: var(--gold);
      display: block;
    }
    .hero-subtitle {
      font-size: clamp(0.85rem, 1.5vw, 1rem);
      color: rgba(253,250,246,0.65);
      letter-spacing: 0.06em;
      line-height: 1.8;
      max-width: 420px;
      margin-bottom: 2.5rem;
      animation: fadeUp 1s 0.5s ease both;
    }
    .hero-btns {
      display: flex; gap: 1rem; flex-wrap: wrap;
      animation: fadeUp 1s 0.65s ease both;
    }
    .btn-primary {
      background: var(--red);
      color: var(--white);
      padding: 0.95rem 2.2rem;
      text-decoration: none;
      font-size: 0.72rem;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      font-weight: 400;
      transition: background 0.3s, transform 0.2s;
      display: inline-flex; align-items: center; gap: 0.6rem;
    }
    .btn-primary:hover { background: var(--red-dark); transform: translateY(-2px); }
    .btn-outline {
      border: 1px solid rgba(200,169,110,0.5);
      color: var(--gold);
      padding: 0.95rem 2.2rem;
      text-decoration: none;
      font-size: 0.72rem;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      transition: border-color 0.3s, background 0.3s, transform 0.2s;
      display: inline-flex; align-items: center; gap: 0.6rem;
    }
    .btn-outline:hover { border-color: var(--gold); background: rgba(200,169,110,0.08); transform: translateY(-2px); }
    .hero-visual {
      position: absolute; right: 0; top: 0; bottom: 0; width: 48%;
      overflow: hidden;
      animation: slideIn 1.2s 0.3s ease both;
    }
    .hero-visual::before {
      content: '';
      position: absolute; inset: 0; z-index: 1;
      background: linear-gradient(to right, var(--black) 0%, transparent 30%),
                  linear-gradient(to top, var(--black) 0%, transparent 30%);
    }
    .hero-image-placeholder {
      width: 100%; height: 100%;
      background:
        linear-gradient(160deg, #1a0e0e 0%, #2d1a0a 40%, #1a1a1a 100%);
      display: flex; align-items: center; justify-content: center;
      position: relative; overflow: hidden;
    }
    .hero-image-placeholder::after {
      content: '';
      position: absolute; inset: 0;
      background:
        repeating-linear-gradient(
          45deg,
          rgba(200,169,110,0.03) 0px,
          rgba(200,169,110,0.03) 1px,
          transparent 1px,
          transparent 20px
        );
    }
    .hero-model-icon {
      font-size: 12rem;
      opacity: 0.06;
      line-height: 1;
    }
    .hero-ornament {
      position: absolute; right: 4vw; bottom: 8vh;
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.6rem;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: rgba(200,169,110,0.4);
      writing-mode: vertical-rl;
    }
    .scroll-hint {
      position: absolute; bottom: 2.5rem; left: 4vw;
      display: flex; align-items: center; gap: 1rem;
      font-size: 0.6rem; letter-spacing: 0.25em;
      text-transform: uppercase; color: rgba(200,169,110,0.5);
      animation: fadeUp 1s 1s ease both;
    }
    .scroll-line {
      width: 50px; height: 1px; background: rgba(200,169,110,0.3);
      animation: pulse-line 2s infinite;
    }

    /* ─── DIVIDER ─── */
    .divider {
      display: flex; align-items: center; gap: 1.5rem;
      padding: 0 4vw;
    }
    .divider-line { flex: 1; height: 1px; background: rgba(200,169,110,0.15); }
    .divider-icon {
      color: var(--gold); font-size: 1rem; opacity: 0.5;
    }

    /* ─── SECTION BASE ─── */
    section { padding: 6rem 4vw; }
    .section-label {
      font-size: 0.6rem;
      letter-spacing: 0.4em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 1rem;
    }
    .section-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2rem, 4vw, 3.5rem);
      font-weight: 300;
      line-height: 1.1;
      margin-bottom: 1.5rem;
    }
    .section-title em { font-style: italic; color: var(--gold); }

    /* ─── MARQUEE BAND ─── */
    .marquee-band {
      background: var(--gold);
      color: var(--black);
      padding: 0.85rem 0;
      overflow: hidden;
      white-space: nowrap;
    }
    .marquee-track {
      display: inline-flex; gap: 3rem;
      animation: marquee 20s linear infinite;
    }
    .marquee-item {
      font-size: 0.65rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      font-weight: 500;
      display: inline-flex; align-items: center; gap: 1.2rem;
    }
    .marquee-dot { width: 4px; height: 4px; background: var(--black); border-radius: 50%; opacity: 0.4; }

    /* ─── SOBRE ─── */
    #sobre {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6rem;
      align-items: center;
      background: var(--black);
    }
    .sobre-visual {
      position: relative;
      height: 600px;
    }
    .sobre-img-main {
      width: 75%; height: 80%;
      position: absolute; bottom: 0; right: 0;
      background: linear-gradient(145deg, #1a0e0e, #2d1a0a, #1a1510);
      display: flex; align-items: center; justify-content: center;
      overflow: hidden;
    }
    .sobre-img-main::before {
      content: '';
      position: absolute; inset: 0;
      background: repeating-linear-gradient(
        -45deg,
        rgba(200,169,110,0.03) 0px, rgba(200,169,110,0.03) 1px,
        transparent 1px, transparent 25px
      );
    }
    .sobre-img-accent {
      width: 55%; height: 55%;
      position: absolute; top: 0; left: 0;
      background: linear-gradient(135deg, #1a1a1a, #2a1a1a);
      border: 1px solid rgba(200,169,110,0.15);
      display: flex; align-items: center; justify-content: center;
    }
    .sobre-img-main .img-icon,
    .sobre-img-accent .img-icon {
      font-size: 5rem; opacity: 0.07;
    }
    .sobre-gold-tag {
      position: absolute; top: 50%; right: -2rem;
      transform: translateY(-50%);
      background: var(--red);
      color: var(--white);
      padding: 1.5rem 1rem;
      writing-mode: vertical-rl;
      font-size: 0.6rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
    }
    .sobre-text p {
      color: rgba(253,250,246,0.65);
      line-height: 1.9;
      margin-bottom: 1.5rem;
      font-size: 0.95rem;
    }
    .sobre-stats {
      display: flex; gap: 2.5rem; margin-top: 2.5rem;
    }
    .stat-item { }
    .stat-number {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.5rem;
      font-weight: 300;
      color: var(--gold);
      line-height: 1;
    }
    .stat-label {
      font-size: 0.65rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: rgba(253,250,246,0.4);
      margin-top: 0.3rem;
    }

    /* ─── COLECAO ─── */
    #colecao {
      background: #0d0d0d;
    }
    .colecao-header {
      display: flex; justify-content: space-between; align-items: flex-end;
      margin-bottom: 3.5rem;
    }
    .colecao-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: auto;
      gap: 1.5rem;
    }
    .produto-card {
      position: relative; overflow: hidden; cursor: pointer;
      background: var(--gray);
      transition: transform 0.4s;
    }
    .produto-card:hover { transform: translateY(-6px); }
    .produto-card:nth-child(1) { grid-row: span 2; }
    .produto-img {
      width: 100%;
      aspect-ratio: 3/4;
      background: linear-gradient(145deg, #1a1010, #2a1a0e, #1a1a1a);
      display: flex; align-items: center; justify-content: center;
      overflow: hidden; position: relative;
    }
    .produto-card:nth-child(1) .produto-img { aspect-ratio: unset; height: 100%; }
    .produto-img::before {
      content: '';
      position: absolute; inset: 0;
      background: repeating-linear-gradient(
        45deg,
        rgba(200,169,110,0.02) 0px, rgba(200,169,110,0.02) 1px,
        transparent 1px, transparent 30px
      );
    }
    .produto-img .p-icon { font-size: 5rem; opacity: 0.07; }
    .produto-overlay {
      position: absolute; inset: 0;
      background: linear-gradient(to top, rgba(10,10,10,0.85) 0%, transparent 50%);
      display: flex; flex-direction: column;
      justify-content: flex-end;
      padding: 1.8rem 1.5rem;
      opacity: 0; transition: opacity 0.3s;
    }
    .produto-card:hover .produto-overlay { opacity: 1; }
    .produto-info {
      padding: 1.2rem 1.5rem;
      border-top: 1px solid rgba(200,169,110,0.1);
    }
    .produto-cat {
      font-size: 0.58rem;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 0.4rem;
    }
    .produto-nome {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.1rem;
      font-weight: 300;
      color: var(--white);
    }
    .produto-badge {
      position: absolute; top: 1rem; left: 1rem;
      background: var(--red);
      color: var(--white);
      font-size: 0.55rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      padding: 0.3rem 0.7rem;
    }
    .overlay-btn {
      background: var(--gold);
      color: var(--black);
      padding: 0.7rem 1.5rem;
      font-size: 0.65rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      font-weight: 500;
      text-decoration: none;
      display: inline-block;
      transition: background 0.3s;
    }
    .overlay-btn:hover { background: var(--gold-light); }

    /* ─── AVALIAÇÕES ─── */
    #avaliacoes {
      background: var(--black);
      position: relative; overflow: hidden;
    }
    #avaliacoes::before {
      content: '';
      position: absolute; inset: 0;
      background:
        radial-gradient(ellipse 60% 60% at 50% 50%, rgba(200,169,110,0.04) 0%, transparent 70%);
    }
    .avaliacoes-header {
      text-align: center;
      margin-bottom: 4rem;
      position: relative;
    }
    .rating-hero {
      display: flex; flex-direction: column; align-items: center;
      margin-bottom: 1.5rem;
    }
    .rating-stars {
      font-size: 1.8rem;
      letter-spacing: 0.2rem;
      color: var(--gold);
      margin-bottom: 0.5rem;
    }
    .rating-number {
      font-family: 'Cormorant Garamond', serif;
      font-size: 5rem;
      font-weight: 300;
      color: var(--gold);
      line-height: 1;
    }
    .rating-label {
      font-size: 0.6rem;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: rgba(200,169,110,0.6);
    }
    .reviews-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1.5rem;
      max-width: 900px;
      margin: 0 auto;
    }
    .review-card {
      background: rgba(255,255,255,0.02);
      border: 1px solid rgba(200,169,110,0.1);
      padding: 2rem;
      position: relative;
      transition: border-color 0.3s, background 0.3s;
    }
    .review-card:hover {
      border-color: rgba(200,169,110,0.3);
      background: rgba(200,169,110,0.03);
    }
    .review-card::before {
      content: '"';
      font-family: 'Cormorant Garamond', serif;
      font-size: 6rem;
      color: rgba(200,169,110,0.1);
      position: absolute; top: -1rem; left: 1.5rem;
      line-height: 1;
    }
    .review-stars { color: var(--gold); font-size: 0.85rem; letter-spacing: 0.1rem; margin-bottom: 1rem; }
    .review-text {
      font-size: 0.92rem;
      line-height: 1.8;
      color: rgba(253,250,246,0.75);
      font-style: italic;
      font-family: 'Cormorant Garamond', serif;
      margin-bottom: 1.2rem;
    }
    .review-author {
      font-size: 0.65rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--gold);
    }
    .review-date { color: rgba(253,250,246,0.3); font-size: 0.6rem; margin-top: 0.2rem; }

    /* ─── CTA STRIP ─── */
    .cta-strip {
      background: var(--red);
      padding: 4rem 4vw;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 2rem;
      flex-wrap: wrap;
    }
    .cta-text h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1.8rem, 3.5vw, 3rem);
      font-weight: 300;
      margin-bottom: 0.5rem;
    }
    .cta-text p {
      font-size: 0.85rem;
      color: rgba(253,250,246,0.75);
      letter-spacing: 0.05em;
    }
    .btn-white {
      background: var(--white);
      color: var(--red);
      padding: 1rem 2.5rem;
      text-decoration: none;
      font-size: 0.72rem;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      font-weight: 500;
      display: inline-flex; align-items: center; gap: 0.6rem;
      transition: transform 0.2s, box-shadow 0.3s;
      flex-shrink: 0;
    }
    .btn-white:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(0,0,0,0.3); }

    /* ─── CONTATO ─── */
    #contato {
      background: #0d0d0d;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 5rem;
      align-items: start;
    }
    .contato-info { }
    .contato-item {
      display: flex; gap: 1.5rem; align-items: flex-start;
      padding: 1.5rem 0;
      border-bottom: 1px solid rgba(200,169,110,0.1);
    }
    .contato-item:last-of-type { border-bottom: none; }
    .contato-icon {
      width: 44px; height: 44px;
      border: 1px solid rgba(200,169,110,0.3);
      display: flex; align-items: center; justify-content: center;
      color: var(--gold); font-size: 1.1rem;
      flex-shrink: 0;
    }
    .contato-item-label {
      font-size: 0.6rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 0.4rem;
    }
    .contato-item-value {
      font-size: 0.9rem;
      color: rgba(253,250,246,0.8);
      line-height: 1.6;
    }
    .contato-map {
      background: linear-gradient(145deg, #1a1a1a, #1a1010);
      border: 1px solid rgba(200,169,110,0.1);
      height: 100%;
      min-height: 400px;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      gap: 1.5rem;
      padding: 3rem;
      text-align: center;
      position: relative; overflow: hidden;
    }
    .contato-map::before {
      content: '';
      position: absolute; inset: 0;
      background: repeating-linear-gradient(
        0deg,
        rgba(200,169,110,0.02) 0px, rgba(200,169,110,0.02) 1px,
        transparent 1px, transparent 40px
      ),
      repeating-linear-gradient(
        90deg,
        rgba(200,169,110,0.02) 0px, rgba(200,169,110,0.02) 1px,
        transparent 1px, transparent 40px
      );
    }
    .map-icon { font-size: 3rem; color: var(--gold); opacity: 0.6; }
    .map-address {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.2rem;
      font-weight: 300;
      text-align: center;
      line-height: 1.6;
      color: rgba(253,250,246,0.8);
    }
    .btn-map {
      background: transparent;
      border: 1px solid var(--gold);
      color: var(--gold);
      padding: 0.85rem 2rem;
      text-decoration: none;
      font-size: 0.7rem;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      transition: all 0.3s;
      display: inline-flex; align-items: center; gap: 0.6rem;
    }
    .btn-map:hover { background: var(--gold); color: var(--black); }

    /* ─── FOOTER ─── */
    footer {
      background: var(--black);
      border-top: 1px solid rgba(200,169,110,0.12);
      padding: 3rem 4vw;
    }
    .footer-top {
      display: grid;
      grid-template-columns: 1.5fr 1fr 1fr;
      gap: 3rem;
      padding-bottom: 2.5rem;
      border-bottom: 1px solid rgba(200,169,110,0.08);
      margin-bottom: 2rem;
    }
    .footer-brand .brand-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.4rem;
      color: var(--gold);
      letter-spacing: 0.15em;
      text-transform: uppercase;
      margin-bottom: 0.8rem;
    }
    .footer-brand p {
      font-size: 0.82rem;
      line-height: 1.8;
      color: rgba(253,250,246,0.4);
    }
    .footer-col h4 {
      font-size: 0.6rem;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 1.3rem;
    }
    .footer-col ul { list-style: none; }
    .footer-col ul li {
      margin-bottom: 0.7rem;
      font-size: 0.82rem;
      color: rgba(253,250,246,0.45);
    }
    .footer-col ul li a {
      color: inherit;
      text-decoration: none;
      transition: color 0.3s;
    }
    .footer-col ul li a:hover { color: var(--gold); }
    .footer-bottom {
      display: flex; justify-content: space-between; align-items: center;
      font-size: 0.65rem;
      color: rgba(253,250,246,0.25);
      letter-spacing: 0.1em;
      flex-wrap: wrap; gap: 1rem;
    }

    /* ─── WHATSAPP FLOAT ─── */
    .whatsapp-float {
      position: fixed; bottom: 2rem; right: 2rem; z-index: 200;
      width: 58px; height: 58px;
      background: #25d366;
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 4px 20px rgba(37,211,102,0.4);
      text-decoration: none;
      animation: float 3s ease-in-out infinite;
      transition: transform 0.2s;
    }
    .whatsapp-float:hover { transform: scale(1.1); }
    .whatsapp-float svg { width: 28px; height: 28px; fill: white; }
    .whatsapp-tooltip {
      position: absolute; right: 70px;
      background: var(--black);
      border: 1px solid rgba(200,169,110,0.3);
      color: var(--white);
      padding: 0.5rem 1rem;
      font-size: 0.7rem;
      letter-spacing: 0.1em;
      white-space: nowrap;
      opacity: 0; pointer-events: none;
      transition: opacity 0.3s;
    }
    .whatsapp-float:hover .whatsapp-tooltip { opacity: 1; }

    /* ─── MOBILE NAV ─── */
    .mobile-menu {
      display: none;
      position: fixed; top: 0; right: -100%; bottom: 0; width: 75%;
      background: rgba(10,10,10,0.98);
      border-left: 1px solid rgba(200,169,110,0.15);
      z-index: 300;
      padding: 6rem 2.5rem;
      transition: right 0.4s ease;
      backdrop-filter: blur(20px);
    }
    .mobile-menu.open { right: 0; display: flex; flex-direction: column; gap: 1.5rem; }
    .mobile-menu a {
      color: var(--white);
      text-decoration: none;
      font-size: 1.2rem;
      font-family: 'Cormorant Garamond', serif;
      letter-spacing: 0.05em;
      padding-bottom: 1rem;
      border-bottom: 1px solid rgba(200,169,110,0.08);
      transition: color 0.3s;
    }
    .mobile-menu a:hover { color: var(--gold); }
    .menu-overlay {
      display: none;
      position: fixed; inset: 0; z-index: 250;
      background: rgba(0,0,0,0.7);
    }
    .menu-overlay.open { display: block; }

    /* ─── ANIMATIONS ─── */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateX(60px); }
      to { opacity: 1; transform: translateX(0); }
    }
    @keyframes marquee {
      from { transform: translateX(0); }
      to { transform: translateX(-50%); }
    }
    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-8px); }
    }
    @keyframes pulse-line {
      0%, 100% { opacity: 0.3; }
      50% { opacity: 0.8; }
    }

    /* ─── REVEAL ON SCROLL ─── */
    .reveal {
      opacity: 0;
      transform: translateY(40px);
      transition: opacity 0.8s ease, transform 0.8s ease;
    }
    .reveal.visible {
      opacity: 1;
      transform: none;
    }

    /* ─── RESPONSIVE ─── */
    @media (max-width: 1024px) {
      #sobre { grid-template-columns: 1fr; }
      .sobre-visual { height: 400px; }
      #contato { grid-template-columns: 1fr; }
      .colecao-grid { grid-template-columns: repeat(2, 1fr); }
      .produto-card:nth-child(1) { grid-row: span 1; }
      .produto-card:nth-child(1) .produto-img { aspect-ratio: 3/4; }
      .footer-top { grid-template-columns: 1fr 1fr; }
    }
    @media (max-width: 768px) {
      .nav-links { display: none; }
      .hamburger { display: flex; }
      .hero-visual { width: 100%; opacity: 0.2; }
      .hero-content { max-width: 100%; }
      #hero { min-height: 100svh; }
      .colecao-header { flex-direction: column; gap: 1rem; }
      .colecao-grid { grid-template-columns: 1fr; }
      .reviews-grid { grid-template-columns: 1fr; }
      .cta-strip { flex-direction: column; text-align: center; }
      .footer-top { grid-template-columns: 1fr; }
      .footer-bottom { flex-direction: column; text-align: center; }
      .sobre-stats { gap: 1.5rem; }
    }
  </style>
</head>
<body>

<!-- NAV -->
<nav id="navbar">
  <a href="#" class="nav-logo">Estilo <span>&</span> Elegância</a>
  <ul class="nav-links">
    <li><a href="#sobre">Sobre</a></li>
    <li><a href="#colecao">Coleção</a></li>
    <li><a href="#avaliacoes">Avaliações</a></li>
    <li><a href="#contato">Contato</a></li>
    <li><a href="https://wa.me/5577998595783" target="_blank" class="nav-whatsapp">WhatsApp</a></li>
  </ul>
  <div class="hamburger" id="hamburger" onclick="toggleMenu()">
    <span></span><span></span><span></span>
  </div>
</nav>

<!-- MOBILE MENU -->
<div class="menu-overlay" id="menuOverlay" onclick="toggleMenu()"></div>
<div class="mobile-menu" id="mobileMenu">
  <a href="#sobre" onclick="toggleMenu()">Sobre</a>
  <a href="#colecao" onclick="toggleMenu()">Coleção</a>
  <a href="#avaliacoes" onclick="toggleMenu()">Avaliações</a>
  <a href="#contato" onclick="toggleMenu()">Contato</a>
  <a href="https://wa.me/5577998595783" target="_blank">WhatsApp ↗</a>
</div>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="hero-content">
    <div class="hero-tag">✦ Nova Coleção 2025</div>
    <h1 class="hero-title">
      Elegância,<br>
      <em>Estilo</em><br>
      e Encanto
    </h1>
    <p class="hero-subtitle">
      Elegância, estilo e atendimento que encantam.<br>
      Boutique feminina no coração de Barreiras — BA.
    </p>
    <div class="hero-btns">
      <a href="#colecao" class="btn-primary">
        <span>Ver Coleção</span>
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
      </a>
      <a href="https://wa.me/5577998595783" target="_blank" class="btn-outline">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
        <span>Fale no WhatsApp</span>
      </a>
    </div>
  </div>
  <div class="hero-visual">
    <div class="hero-image-placeholder">
      <div class="hero-model-icon">👗</div>
    </div>
  </div>
  <div class="hero-ornament">Barreiras · Bahia · Brasil</div>
  <div class="scroll-hint">
    <span class="scroll-line"></span>
    <span>Explorar</span>
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee-band" aria-hidden="true">
  <div class="marquee-track">
    <span class="marquee-item">Vestidos<span class="marquee-dot"></span></span>
    <span class="marquee-item">Conjuntos<span class="marquee-dot"></span></span>
    <span class="marquee-item">Looks Elegantes<span class="marquee-dot"></span></span>
    <span class="marquee-item">Moda Feminina<span class="marquee-dot"></span></span>
    <span class="marquee-item">Barreiras BA<span class="marquee-dot"></span></span>
    <span class="marquee-item">Atendimento Especial<span class="marquee-dot"></span></span>
    <span class="marquee-item">Boutique Exclusiva<span class="marquee-dot"></span></span>
    <span class="marquee-item">Nova Coleção<span class="marquee-dot"></span></span>
    <!-- Duplicado para loop contínuo -->
    <span class="marquee-item">Vestidos<span class="marquee-dot"></span></span>
    <span class="marquee-item">Conjuntos<span class="marquee-dot"></span></span>
    <span class="marquee-item">Looks Elegantes<span class="marquee-dot"></span></span>
    <span class="marquee-item">Moda Feminina<span class="marquee-dot"></span></span>
    <span class="marquee-item">Barreiras BA<span class="marquee-dot"></span></span>
    <span class="marquee-item">Atendimento Especial<span class="marquee-dot"></span></span>
    <span class="marquee-item">Boutique Exclusiva<span class="marquee-dot"></span></span>
    <span class="marquee-item">Nova Coleção<span class="marquee-dot"></span></span>
  </div>
</div>

<!-- SOBRE -->
<section id="sobre" class="reveal">
  <div class="sobre-visual">
    <div class="sobre-img-main">
      <div class="img-icon">✦</div>
    </div>
    <div class="sobre-img-accent">
      <div class="img-icon">👗</div>
    </div>
    <div class="sobre-gold-tag">Estilo & Elegância</div>
  </div>
  <div class="sobre-text">
    <p class="section-label">Nossa História</p>
    <h2 class="section-title">
      Nascemos para<br>
      <em>valorizar você</em>
    </h2>
    <p>
      A <strong>Estilo & Elegância</strong> nasceu para valorizar a beleza e a autoestima da mulher, oferecendo peças sofisticadas e um atendimento especial para cada cliente. Cada detalhe da nossa boutique foi pensado com carinho para que você se sinta em casa.
    </p>
    <p>
      Aqui você encontra roupas femininas de alta qualidade — peças modernas, elegantes e de bom gosto, cuidadosamente selecionadas para a mulher contemporânea que valoriza estilo e conforto em cada momento.
    </p>
    <p>
      Nosso ambiente é aconchegante e bonito, com um atendimento personalizado que vai além da venda. Queremos que cada visita seja uma experiência memorável.
    </p>
    <div class="sobre-stats">
      <div class="stat-item">
        <div class="stat-number">5.0</div>
        <div class="stat-label">Avaliação Google</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">100%</div>
        <div class="stat-label">Clientes Satisfeitas</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">✦</div>
        <div class="stat-label">Boutique Premium</div>
      </div>
    </div>
  </div>
</section>

<div class="divider"><div class="divider-line"></div><div class="divider-icon">◆</div><div class="divider-line"></div></div>

<!-- COLEÇÃO -->
<section id="colecao">
  <div class="colecao-header reveal">
    <div>
      <p class="section-label">Nossa Coleção</p>
      <h2 class="section-title">Peças que<br><em>contam histórias</em></h2>
    </div>
    <a href="https://wa.me/5577998595783" target="_blank" class="btn-outline">
      Ver todas as peças
    </a>
  </div>
  <div class="colecao-grid reveal">

    <div class="produto-card">
      <div class="produto-img" style="background: linear-gradient(145deg, #2d0e10, #1a0a0a);">
        <div class="p-icon" style="font-size:8rem; opacity:0.08;">👗</div>
      </div>
      <div class="produto-badge">Destaque</div>
      <div class="produto-overlay">
        <a href="https://wa.me/5577998595783" target="_blank" class="overlay-btn">Consultar</a>
      </div>
      <div class="produto-info">
        <p class="produto-cat">Vestidos</p>
        <p class="produto-nome">Vestido Midi Elegante</p>
      </div>
    </div>

    <div class="produto-card">
      <div class="produto-img" style="background: linear-gradient(145deg, #1a1010, #2a1515);">
        <div class="p-icon">✨</div>
      </div>
      <div class="produto-overlay">
        <a href="https://wa.me/5577998595783" target="_blank" class="overlay-btn">Consultar</a>
      </div>
      <div class="produto-info">
        <p class="produto-cat">Conjuntos</p>
        <p class="produto-nome">Conjunto Social Premium</p>
      </div>
    </div>

    <div class="produto-card">
      <div class="produto-img" style="background: linear-gradient(145deg, #0e1a10, #1a2015);">
        <div class="p-icon">🌹</div>
      </div>
      <div class="produto-overlay">
        <a href="https://wa.me/5577998595783" target="_blank" class="overlay-btn">Consultar</a>
      </div>
      <div class="produto-info">
        <p class="produto-cat">Looks</p>
        <p class="produto-nome">Look Noite Perfeita</p>
      </div>
    </div>

    <div class="produto-card">
      <div class="produto-img" style="background: linear-gradient(145deg, #1a1208, #2a2010);">
        <div class="p-icon">💫</div>
      </div>
      <div class="produto-badge">Novo</div>
      <div class="produto-overlay">
        <a href="https://wa.me/5577998595783" target="_blank" class="overlay-btn">Consultar</a>
      </div>
      <div class="produto-info">
        <p class="produto-cat">Vestidos</p>
        <p class="produto-nome">Vestido Longo Sofisticado</p>
      </div>
    </div>

    <div class="produto-card">
      <div class="produto-img" style="background: linear-gradient(145deg, #10101a, #151520);">
        <div class="p-icon">⭐</div>
      </div>
      <div class="produto-overlay">
        <a href="https://wa.me/5577998595783" target="_blank" class="overlay-btn">Consultar</a>
      </div>
      <div class="produto-info">
        <p class="produto-cat">Conjuntos</p>
        <p class="produto-nome">Conjunto Casual Chic</p>
      </div>
    </div>

  </div>
</section>

<!-- AVALIAÇÕES -->
<section id="avaliacoes">
  <div class="avaliacoes-header reveal">
    <p class="section-label">O que dizem nossas clientes</p>
    <h2 class="section-title" style="margin-bottom:2rem;">Experiências que<br><em>transformam</em></h2>
    <div class="rating-hero">
      <div class="rating-stars">★★★★★</div>
      <div class="rating-number">5.0</div>
      <div class="rating-label">Avaliação Perfeita · Google Maps</div>
    </div>
  </div>
  <div class="reviews-grid reveal">
    <div class="review-card">
      <div class="review-stars">★★★★★</div>
      <p class="review-text">Atendimento maravilhoso, peças de muito bom gosto. Encontrei exatamente o que procurava e ainda saí com muito mais! Ambiente lindo e equipe super atenciosa.</p>
      <p class="review-author">Ana Paula S.</p>
      <p class="review-date">Cliente fiel</p>
    </div>
    <div class="review-card">
      <div class="review-stars">★★★★★</div>
      <p class="review-text">Loja linda, produtos de qualidade e atendimento top! Cada peça é única e sofisticada. Com certeza voltarei muitas vezes. Recomendo de olhos fechados!</p>
      <p class="review-author">Fernanda C.</p>
      <p class="review-date">Cliente fiel</p>
    </div>
    <div class="review-card">
      <div class="review-stars">★★★★★</div>
      <p class="review-text">Ambiente aconchegante e atendimento impecável! Me senti especial desde o momento em que entrei. As roupas são de excelente qualidade. Adorei cada detalhe.</p>
      <p class="review-author">Mariana L.</p>
      <p class="review-date">Cliente fiel</p>
    </div>
    <div class="review-card">
      <div class="review-stars">★★★★★</div>
      <p class="review-text">Minha loja preferida em Barreiras! Sempre que preciso de algo especial, venho aqui. As peças são lindíssimas e o atendimento é como se fossem da família.</p>
      <p class="review-author">Carla R.</p>
      <p class="review-date">Cliente fiel</p>
    </div>
  </div>
</section>

<!-- CTA STRIP -->
<div class="cta-strip reveal">
  <div class="cta-text">
    <h2>Venha nos visitar em Barreiras</h2>
    <p>Ou fale agora pelo WhatsApp e descubra nossas peças exclusivas</p>
  </div>
  <a href="https://wa.me/5577998595783" target="_blank" class="btn-white">
    <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
    (77) 99859-5783
  </a>
</div>

<!-- CONTATO -->
<section id="contato" class="reveal">
  <div class="contato-info">
    <p class="section-label">Onde Estamos</p>
    <h2 class="section-title">Venha nos<br><em>visitar</em></h2>
    <div class="contato-item">
      <div class="contato-icon">📍</div>
      <div>
        <p class="contato-item-label">Endereço</p>
        <p class="contato-item-value">R. Cel. Magno — Renato Gonçalves<br>Barreiras — BA, 47806-088</p>
      </div>
    </div>
    <div class="contato-item">
      <div class="contato-icon">📱</div>
      <div>
        <p class="contato-item-label">WhatsApp</p>
        <p class="contato-item-value">(77) 99859-5783</p>
      </div>
    </div>
    <div class="contato-item">
      <div class="contato-icon">🕐</div>
      <div>
        <p class="contato-item-label">Horário de Funcionamento</p>
        <p class="contato-item-value">Seg–Sex: 09h às 18h<br>Sábado: 09h às 14h</p>
      </div>
    </div>
    <div class="contato-item">
      <div class="contato-icon">📸</div>
      <div>
        <p class="contato-item-label">Instagram</p>
        <p class="contato-item-value">@estiloeleganciabarreiras</p>
      </div>
    </div>
    <br>
    <a href="https://wa.me/5577998595783" target="_blank" class="btn-primary" style="margin-right:1rem; margin-bottom:1rem;">
      💬 Chamar no WhatsApp
    </a>
  </div>
  <div class="contato-map">
    <div class="map-icon">📍</div>
    <p class="map-address">
      R. Cel. Magno<br>
      Renato Gonçalves<br>
      Barreiras — BA<br>
      47806-088
    </p>
    <a href="https://www.google.com/maps/search/R.+Cel.+Magno+Renato+Gon%C3%A7alves+Barreiras+BA" target="_blank" class="btn-map">
      🗺 Como Chegar
    </a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <p class="brand-name">Estilo & Elegância</p>
      <p>Boutique feminina dedicada à sofisticação e ao bem-estar da mulher moderna. Peças exclusivas, atendimento especial.</p>
    </div>
    <div class="footer-col">
      <h4>Navegação</h4>
      <ul>
        <li><a href="#hero">Início</a></li>
        <li><a href="#sobre">Sobre a Loja</a></li>
        <li><a href="#colecao">Coleção</a></li>
        <li><a href="#avaliacoes">Avaliações</a></li>
        <li><a href="#contato">Contato</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Contato</h4>
      <ul>
        <li><a href="https://wa.me/5577998595783" target="_blank">(77) 99859-5783</a></li>
        <li>R. Cel. Magno — Renato Gonçalves</li>
        <li>Barreiras — BA, 47806-088</li>
        <li><a href="#">@estiloeleganciabarreiras</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2025 Estilo & Elegância — Todos os direitos reservados</span>
    <span>Barreiras · Bahia · Brasil</span>
  </div>
</footer>

<!-- WHATSAPP FLOAT -->
<a href="https://wa.me/5577998595783" target="_blank" class="whatsapp-float" aria-label="WhatsApp">
  <span class="whatsapp-tooltip">Fale conosco!</span>
  <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
  </svg>
</a>

<script>
  // Nav scroll effect
  const navbar = document.getElementById('navbar');
  window.addEventListener('scroll', () => {
    navbar.classList.toggle('scrolled', window.scrollY > 60);
  });

  // Mobile menu
  function toggleMenu() {
    const menu = document.getElementById('mobileMenu');
    const overlay = document.getElementById('menuOverlay');
    const isOpen = menu.classList.contains('open');
    if (isOpen) {
      menu.classList.remove('open');
      overlay.classList.remove('open');
    } else {
      menu.style.display = 'flex';
      menu.classList.add('open');
      overlay.classList.add('open');
    }
  }

  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.1, rootMargin: '0px 0px -60px 0px' });
  reveals.forEach(el => observer.observe(el));

  // Smooth active nav link highlight
  const sections = document.querySelectorAll('section[id], div[id]');
  const navLinks = document.querySelectorAll('.nav-links a');
  window.addEventListener('scroll', () => {
    let current = '';
    sections.forEach(section => {
      if (window.scrollY >= section.offsetTop - 120) current = section.id;
    });
    navLinks.forEach(link => {
      link.style.color = link.getAttribute('href') === `#${current}`
        ? 'var(--gold)' : '';
    });
  });
</script>
</body>
</html>
