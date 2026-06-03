# Rock
My webDOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VESPER — New Season</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Bebas+Neue&family=DM+Sans:wght@300;400&display=swap" rel="stylesheet">
<style>
  :root {
    --cream: #F5F0E8;
    --ink: #1A1510;
    --rust: #B8532A;
    --sand: #D4C5A9;
    --fog: #E8E0D0;
    --warm-white: #FAF7F2;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--cream);
    color: var(--ink);
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom cursor */
  .cursor {
    width: 10px; height: 10px;
    background: var(--rust);
    border-radius: 50%;
    position: fixed;
    pointer-events: none;
    z-index: 9999;
    transition: transform 0.15s ease, width 0.2s, height 0.2s;
    mix-blend-mode: multiply;
  }
  .cursor-ring {
    width: 36px; height: 36px;
    border: 1px solid var(--ink);
    border-radius: 50%;
    position: fixed;
    pointer-events: none;
    z-index: 9998;
    transition: transform 0.35s cubic-bezier(.22,.68,0,1.2);
    mix-blend-mode: multiply;
  }
  body:hover .cursor { opacity: 1; }
  a:hover ~ .cursor, button:hover ~ .cursor { width: 20px; height: 20px; }

  /* Scrollbar */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--cream); }
  ::-webkit-scrollbar-thumb { background: var(--sand); }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; justify-content: space-between; align-items: center;
    padding: 28px 48px;
    mix-blend-mode: multiply;
  }
  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 28px;
    letter-spacing: 0.15em;
    color: var(--ink);
    text-decoration: none;
  }
  .nav-links {
    display: flex; gap: 40px; list-style: none;
  }
  .nav-links a {
    text-decoration: none; color: var(--ink);
    font-size: 11px; letter-spacing: 0.2em; text-transform: uppercase;
    position: relative;
  }
  .nav-links a::after {
    content: ''; position: absolute; bottom: -3px; left: 0;
    width: 0; height: 1px; background: var(--rust);
    transition: width 0.3s ease;
  }
  .nav-links a:hover::after { width: 100%; }
  .nav-actions {
    display: flex; gap: 24px; align-items: center;
  }
  .nav-icon {
    font-size: 11px; letter-spacing: 0.15em; text-transform: uppercase;
    text-decoration: none; color: var(--ink);
    cursor: none;
  }
  .bag-count {
    display: inline-flex; align-items: center; justify-content: center;
    width: 16px; height: 16px; background: var(--rust); color: white;
    border-radius: 50%; font-size: 9px; margin-left: 4px;
  }

  /* ── HERO ── */
  .hero {
    height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
    overflow: hidden;
  }
  .hero-left {
    background: var(--ink);
    display: flex; flex-direction: column;
    justify-content: flex-end;
    padding: 80px 64px;
    position: relative;
    overflow: hidden;
  }
  .hero-left::before {
    content: '';
    position: absolute; inset: 0;
    background: url('https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=800&q=80') center/cover;
    opacity: 0.35;
    animation: heroZoom 12s ease-in-out infinite alternate;
  }
  @keyframes heroZoom {
    from { transform: scale(1); }
    to { transform: scale(1.06); }
  }
  .hero-left-content { position: relative; z-index: 2; }
  .hero-season {
    font-size: 10px; letter-spacing: 0.4em; text-transform: uppercase;
    color: var(--sand); margin-bottom: 20px;
  }
  .hero-headline {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(56px, 8vw, 96px);
    font-weight: 300;
    color: var(--warm-white);
    line-height: 0.9;
    margin-bottom: 32px;
    letter-spacing: -0.02em;
  }
  .hero-headline em { font-style: italic; color: var(--sand); }
  .hero-cta {
    display: inline-flex; align-items: center; gap: 16px;
    font-size: 11px; letter-spacing: 0.25em; text-transform: uppercase;
    color: var(--warm-white); text-decoration: none;
    padding-bottom: 8px;
    border-bottom: 1px solid rgba(255,255,255,0.3);
    transition: border-color 0.3s, gap 0.3s;
  }
  .hero-cta:hover { border-color: var(--rust); gap: 24px; }
  .hero-cta-arrow { font-size: 18px; }

  .hero-right {
    background: var(--fog);
    display: flex; flex-direction: column;
    justify-content: space-between;
    padding: 120px 64px 80px;
    position: relative;
  }
  .hero-right-img {
    position: absolute; inset: 0;
    background: url('https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?w=800&q=80') center 20%/cover;
    opacity: 0.6;
  }
  .hero-right-content { position: relative; z-index: 2; }
  .hero-sub {
    font-family: 'Cormorant Garamond', serif;
    font-size: 14px; font-style: italic;
    color: var(--ink); opacity: 0.6;
    letter-spacing: 0.05em;
    max-width: 200px; line-height: 1.6;
  }
  .hero-scrolltag {
    position: relative; z-index: 2;
    writing-mode: vertical-rl;
    font-size: 9px; letter-spacing: 0.3em; text-transform: uppercase;
    color: var(--ink); opacity: 0.4;
    display: flex; align-items: center; gap: 12px;
    align-self: flex-end;
  }
  .hero-scrolltag::before {
    content: '';
    width: 1px; height: 40px; background: var(--ink); opacity: 0.4;
    animation: scrollLine 2s ease-in-out infinite;
  }
  @keyframes scrollLine {
    0%, 100% { transform: scaleY(1); }
    50% { transform: scaleY(0.3); }
  }

  /* Marquee */
  .marquee-strip {
    background: var(--ink);
    color: var(--cream);
    padding: 14px 0;
    overflow: hidden;
    white-space: nowrap;
  }
  .marquee-inner {
    display: inline-flex; gap: 0;
    animation: marquee 25s linear infinite;
  }
  .marquee-item {
    font-size: 10px; letter-spacing: 0.4em; text-transform: uppercase;
    padding: 0 40px;
  }
  .marquee-dot { color: var(--rust); }
  @keyframes marquee {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }

  /* ── CATEGORIES ── */
  .section-label {
    font-size: 9px; letter-spacing: 0.5em; text-transform: uppercase;
    color: var(--rust); margin-bottom: 12px;
  }
  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(36px, 5vw, 64px);
    font-weight: 300; line-height: 1.05;
    letter-spacing: -0.01em;
  }

  .categories {
    padding: 100px 48px;
    background: var(--warm-white);
  }
  .categories-header {
    display: flex; justify-content: space-between; align-items: flex-end;
    margin-bottom: 60px;
  }
  .categories-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    grid-template-rows: auto auto;
    gap: 16px;
  }
  .cat-card {
    position: relative; overflow: hidden;
    background: var(--fog);
    cursor: none;
  }
  .cat-card:first-child {
    grid-row: 1 / 3;
    height: 600px;
  }
  .cat-card:not(:first-child) { height: 290px; }
  .cat-img {
    width: 100%; height: 100%;
    object-fit: cover;
    transition: transform 0.7s cubic-bezier(.22,.68,0,1);
    filter: saturate(0.8);
  }
  .cat-card:hover .cat-img { transform: scale(1.05); filter: saturate(1); }
  .cat-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(26,21,16,0.7) 0%, transparent 60%);
    display: flex; flex-direction: column;
    justify-content: flex-end;
    padding: 32px;
  }
  .cat-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 32px; font-weight: 300;
    color: var(--warm-white);
    letter-spacing: 0.02em;
    margin-bottom: 8px;
  }
  .cat-link {
    font-size: 10px; letter-spacing: 0.3em; text-transform: uppercase;
    color: var(--sand); text-decoration: none;
    opacity: 0; transform: translateY(8px);
    transition: opacity 0.3s, transform 0.3s;
  }
  .cat-card:hover .cat-link { opacity: 1; transform: translateY(0); }

  /* ── FEATURED PRODUCTS ── */
  .featured {
    padding: 100px 48px;
    background: var(--cream);
  }
  .featured-header {
    display: flex; justify-content: space-between; align-items: flex-end;
    margin-bottom: 60px;
  }
  .view-all {
    font-size: 10px; letter-spacing: 0.3em; text-transform: uppercase;
    text-decoration: none; color: var(--ink);
    border-bottom: 1px solid var(--sand);
    padding-bottom: 4px;
    transition: border-color 0.3s;
  }
  .view-all:hover { border-color: var(--rust); }

  .products-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 32px;
  }
  .product-card { cursor: none; }
  .product-img-wrap {
    position: relative; overflow: hidden;
    background: var(--fog);
    aspect-ratio: 3/4;
    margin-bottom: 16px;
  }
  .product-img {
    width: 100%; height: 100%; object-fit: cover;
    transition: transform 0.6s cubic-bezier(.22,.68,0,1);
    filter: saturate(0.75);
  }
  .product-card:hover .product-img { transform: scale(1.04); filter: saturate(1); }
  .product-badge {
    position: absolute; top: 16px; left: 16px;
    font-size: 8px; letter-spacing: 0.25em; text-transform: uppercase;
    background: var(--rust); color: white;
    padding: 5px 10px;
  }
  .product-wishlist {
    position: absolute; top: 16px; right: 16px;
    width: 32px; height: 32px;
    background: white; border: none;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px; cursor: none;
    opacity: 0; transform: translateY(-4px);
    transition: opacity 0.3s, transform 0.3s;
  }
  .product-card:hover .product-wishlist { opacity: 1; transform: translateY(0); }
  .product-add {
    position: absolute; bottom: 0; left: 0; right: 0;
    background: var(--ink); color: var(--cream);
    border: none; padding: 14px;
    font-size: 9px; letter-spacing: 0.3em; text-transform: uppercase;
    cursor: none;
    transform: translateY(100%);
    transition: transform 0.3s cubic-bezier(.22,.68,0,1.2);
  }
  .product-card:hover .product-add { transform: translateY(0); }
  .product-brand {
    font-size: 9px; letter-spacing: 0.25em; text-transform: uppercase;
    color: var(--rust); margin-bottom: 4px;
  }
  .product-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 18px; font-weight: 400;
    line-height: 1.3; margin-bottom: 8px;
  }
  .product-price {
    font-size: 13px; letter-spacing: 0.05em;
    display: flex; gap: 12px; align-items: center;
  }
  .price-original { text-decoration: line-through; color: var(--sand); }
  .price-sale { color: var(--rust); }

  /* ── EDITORIAL BANNER ── */
  .editorial {
    display: grid; grid-template-columns: 1fr 1fr;
    height: 500px;
    position: relative;
  }
  .editorial-img {
    background: url('https://images.unsplash.com/photo-1469334031218-e382a71b716b?w=900&q=80') center/cover;
    position: relative;
  }
  .editorial-img::after {
    content: '';
    position: absolute; inset: 0;
    background: rgba(26,21,16,0.2);
  }
  .editorial-content {
    background: var(--ink);
    display: flex; flex-direction: column;
    justify-content: center;
    padding: 80px;
    position: relative;
    overflow: hidden;
  }
  .editorial-content::before {
    content: 'SS26';
    position: absolute; right: -20px; bottom: -40px;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 180px; color: rgba(255,255,255,0.03);
    line-height: 1;
  }
  .editorial-label {
    font-size: 9px; letter-spacing: 0.5em; text-transform: uppercase;
    color: var(--rust); margin-bottom: 24px;
  }
  .editorial-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(40px, 4vw, 60px);
    font-weight: 300; font-style: italic;
    color: var(--cream);
    line-height: 1.1;
    margin-bottom: 24px;
  }
  .editorial-body {
    font-size: 13px; line-height: 1.8;
    color: var(--sand);
    margin-bottom: 40px;
    max-width: 360px;
  }
  .btn-ghost {
    display: inline-flex; align-items: center; gap: 16px;
    border: 1px solid rgba(255,255,255,0.25);
    color: var(--cream);
    padding: 14px 28px;
    font-size: 10px; letter-spacing: 0.25em; text-transform: uppercase;
    text-decoration: none; cursor: none;
    width: fit-content;
    transition: background 0.3s, border-color 0.3s, gap 0.3s;
  }
  .btn-ghost:hover { background: var(--rust); border-color: var(--rust); gap: 24px; }

  /* ── NEW ARRIVALS STRIP ── */
  .arrivals {
    padding: 100px 48px;
    background: var(--fog);
  }
  .arrivals-header {
    display: flex; justify-content: space-between; align-items: flex-end;
    margin-bottom: 60px;
  }
  .arrivals-scroll {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }
  .arrival-card {
    display: grid; grid-template-columns: 140px 1fr;
    gap: 24px; align-items: center;
    padding: 24px;
    background: var(--warm-white);
    cursor: none;
    transition: box-shadow 0.3s;
  }
  .arrival-card:hover { box-shadow: 0 12px 40px rgba(26,21,16,0.08); }
  .arrival-img {
    width: 140px; height: 180px;
    object-fit: cover;
    filter: saturate(0.8);
    transition: filter 0.3s;
  }
  .arrival-card:hover .arrival-img { filter: saturate(1); }
  .arrival-tag {
    font-size: 8px; letter-spacing: 0.3em; text-transform: uppercase;
    color: var(--rust); margin-bottom: 8px;
  }
  .arrival-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 22px; font-weight: 400;
    line-height: 1.2; margin-bottom: 8px;
  }
  .arrival-color {
    font-size: 11px; color: var(--sand); margin-bottom: 16px;
  }
  .arrival-price {
    font-size: 14px; letter-spacing: 0.05em;
    font-weight: 400;
  }

  /* ── NEWSLETTER ── */
  .newsletter {
    padding: 120px 48px;
    background: var(--ink);
    text-align: center;
    position: relative; overflow: hidden;
  }
  .newsletter::before {
    content: 'VESPER';
    position: absolute; top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    font-family: 'Bebas Neue', sans-serif;
    font-size: 300px; color: rgba(255,255,255,0.02);
    white-space: nowrap; pointer-events: none;
  }
  .newsletter-label {
    font-size: 9px; letter-spacing: 0.5em; text-transform: uppercase;
    color: var(--rust); margin-bottom: 24px;
  }
  .newsletter-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(40px, 5vw, 72px);
    font-weight: 300; font-style: italic;
    color: var(--cream);
    line-height: 1.1; margin-bottom: 16px;
  }
  .newsletter-sub {
    font-size: 13px; color: var(--sand);
    margin-bottom: 48px; line-height: 1.7;
  }
  .newsletter-form {
    display: flex; max-width: 480px; margin: 0 auto;
    border-bottom: 1px solid rgba(255,255,255,0.2);
    position: relative; z-index: 2;
  }
  .newsletter-input {
    flex: 1; background: none; border: none; outline: none;
    color: var(--cream);
    font-family: 'DM Sans', sans-serif;
    font-size: 13px; letter-spacing: 0.05em;
    padding: 16px 0;
  }
  .newsletter-input::placeholder { color: rgba(245,240,232,0.3); }
  .newsletter-submit {
    background: none; border: none; cursor: none;
    font-size: 10px; letter-spacing: 0.25em; text-transform: uppercase;
    color: var(--rust); padding: 16px 0 16px 24px;
    transition: letter-spacing 0.3s;
  }
  .newsletter-submit:hover { letter-spacing: 0.35em; }

  /* ── FOOTER ── */
  footer {
    background: var(--ink);
    border-top: 1px solid rgba(255,255,255,0.08);
    padding: 64px 48px 40px;
    color: var(--sand);
  }
  .footer-grid {
    display: grid; grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 48px; margin-bottom: 64px;
  }
  .footer-brand .nav-logo { color: var(--cream); display: block; margin-bottom: 20px; }
  .footer-tagline {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 15px; line-height: 1.7;
    color: var(--sand); max-width: 240px;
  }
  .footer-col h4 {
    font-size: 9px; letter-spacing: 0.4em; text-transform: uppercase;
    color: var(--cream); margin-bottom: 20px;
  }
  .footer-col ul { list-style: none; }
  .footer-col li { margin-bottom: 10px; }
  .footer-col a {
    font-size: 12px; text-decoration: none; color: var(--sand);
    transition: color 0.2s;
  }
  .footer-col a:hover { color: var(--cream); }
  .footer-bottom {
    display: flex; justify-content: space-between; align-items: center;
    padding-top: 24px;
    border-top: 1px solid rgba(255,255,255,0.08);
    font-size: 10px; letter-spacing: 0.1em;
    color: rgba(212,197,169,0.4);
  }
  .footer-socials { display: flex; gap: 20px; }
  .footer-socials a {
    font-size: 10px; letter-spacing: 0.2em;
    text-transform: uppercase; text-decoration: none;
    color: rgba(212,197,169,0.5);
    transition: color 0.2s;
  }
  .footer-socials a:hover { color: var(--cream); }

  /* ── ANIMATIONS ── */
  .fade-up {
    opacity: 0; transform: translateY(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .fade-up.visible { opacity: 1; transform: translateY(0); }

  @media (max-width: 768px) {
    .hero { grid-template-columns: 1fr; }
    .hero-right { display: none; }
    .categories-grid { grid-template-columns: 1fr; }
    .cat-card:first-child { height: 400px; grid-row: auto; }
    .products-grid { grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .arrivals-scroll { grid-template-columns: 1fr; }
    .footer-grid { grid-template-columns: 1fr 1fr; }
    .editorial { grid-template-columns: 1fr; }
    .editorial-img { height: 300px; }
    nav { padding: 20px 24px; }
    .nav-links { display: none; }
    .categories, .featured, .arrivals { padding: 60px 24px; }
    footer { padding: 48px 24px 32px; }
  }
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">VESPER</a>
  <ul class="nav-links">
    <li><a href="#">Women</a></li>
    <li><a href="#">Men</a></li>
    <li><a href="#">New In</a></li>
    <li><a href="#">Collections</a></li>
    <li><a href="#">Sale</a></li>
  </ul>
  <div class="nav-actions">
    <a href="#" class="nav-icon">Search</a>
    <a href="#" class="nav-icon">Bag <span class="bag-count">2</span></a>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <div class="hero-left-content">
      <p class="hero-season">Spring / Summer 2026</p>
      <h1 class="hero-headline">Quiet<br><em>Luxury</em><br>Defined.</h1>
      <a href="#" class="hero-cta">Explore the Collection <span class="hero-cta-arrow">→</span></a>
    </div>
  </div>
  <div class="hero-right">
    <div class="hero-right-img"></div>
    <div class="hero-right-content">
      <p class="hero-sub">Effortless silhouettes for the modern wardrobe.</p>
    </div>
    <div class="hero-scrolltag">Scroll</div>
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee-strip">
  <div class="marquee-inner">
    <span class="marquee-item">New Season <span class="marquee-dot">✦</span></span>
    <span class="marquee-item">Free shipping over £150 <span class="marquee-dot">✦</span></span>
    <span class="marquee-item">SS26 Collection Now Live <span class="marquee-dot">✦</span></span>
    <span class="marquee-item">Slow fashion, lasting quality <span class="marquee-dot">✦</span></span>
    <span class="marquee-item">New Season <span class="marquee-dot">✦</span></span>
    <span class="marquee-item">Free shipping over £150 <span class="marquee-dot">✦</span></span>
    <span class="marquee-item">SS26 Collection Now Live <span class="marquee-dot">✦</span></span>
    <span class="marquee-item">Slow fashion, lasting quality <span class="marquee-dot">✦</span></span>
  </div>
</div>

<!-- CATEGORIES -->
<section class="categories">
  <div class="categories-header fade-up">
    <div>
      <p class="section-label">Shop by Category</p>
      <h2 class="section-title">The Edit</h2>
    </div>
  </div>
  <div class="categories-grid fade-up">
    <div class="cat-card">
      <img src="https://images.unsplash.com/photo-1490481651871-ab68de25d43d?w=700&q=80" alt="Women" class="cat-img">
      <div class="cat-overlay">
        <p class="cat-name">Women</p>
        <a href="#" class="cat-link">Shop Now →</a>
      </div>
    </div>
    <div class="cat-card">
      <img src="https://images.unsplash.com/photo-1617137968427-85924c800a22?w=500&q=80" alt="Men" class="cat-img">
      <div class="cat-overlay">
        <p class="cat-name">Men</p>
        <a href="#" class="cat-link">Shop Now →</a>
      </div>
    </div>
    <div class="cat-card">
      <img src="https://images.unsplash.com/photo-1592303637753-ce1e6b8a0ffb?w=500&q=80" alt="Accessories" class="cat-img">
      <div class="cat-overlay">
        <p class="cat-name">Accessories</p>
        <a href="#" class="cat-link">Shop Now →</a>
      </div>
    </div>
    <div class="cat-card">
      <img src="https://images.unsplash.com/photo-1543163521-1bf539c55dd2?w=500&q=80" alt="Footwear" class="cat-img">
      <div class="cat-overlay">
        <p class="cat-name">Footwear</p>
        <a href="#" class="cat-link">Shop Now →</a>
      </div>
    </div>
    <div class="cat-card">
      <img src="https://images.unsplash.com/photo-1608234808654-2a8875faa7fd?w=500&q=80" alt="Outerwear" class="cat-img">
      <div class="cat-overlay">
        <p class="cat-name">Outerwear</p>
        <a href="#" class="cat-link">Shop Now →</a>
      </div>
    </div>
  </div>
</section>

<!-- FEATURED PRODUCTS -->
<section class="featured">
  <div class="featured-header fade-up">
    <div>
      <p class="section-label">Curated Selection</p>
      <h2 class="section-title">Best Sellers</h2>
    </div>
    <a href="#" class="view-all">View All</a>
  </div>
  <div class="products-grid">

    <div class="product-card fade-up">
      <div class="product-img-wrap">
        <img src="https://images.unsplash.com/photo-1594938298603-c8148c4b4057?w=500&q=80" alt="Silk Slip Dress" class="product-img">
        <span class="product-badge">New In</span>
        <button class="product-wishlist">♡</button>
        <button class="product-add">Add to Bag</button>
      </div>
      <p class="product-brand">Vesper Essentials</p>
      <p class="product-name">Silk Slip Dress</p>
      <p class="product-price">£295</p>
    </div>

    <div class="product-card fade-up" style="transition-delay:0.1s">
      <div class="product-img-wrap">
        <img src="https://images.unsplash.com/photo-1591047139829-d91aecb6caea?w=500&q=80" alt="Linen Blazer" class="product-img">
        <button class="product-wishlist">♡</button>
        <button class="product-add">Add to Bag</button>
      </div>
      <p class="product-brand">Vesper Studio</p>
      <p class="product-name">Oversized Linen Blazer</p>
      <p class="product-price"><span class="price-original">£380</span> <span class="price-sale">£240</span></p>
    </div>

    <div class="product-card fade-up" style="transition-delay:0.2s">
      <div class="product-img-wrap">
        <img src="https://images.unsplash.com/photo-1562157873-818bc0726f68?w=500&q=80" alt="Wide Leg Trousers" class="product-img">
        <span class="product-badge">SS26</span>
        <button class="product-wishlist">♡</button>
        <button class="product-add">Add to Bag</button>
      </div>
      <p class="product-brand">Vesper Essentials</p>
      <p class="product-name">Wide Leg Trousers</p>
      <p class="product-price">£185</p>
    </div>

    <div class="product-card fade-up" style="transition-delay:0.3s">
      <div class="product-img-wrap">
        <img src="https://images.unsplash.com/photo-1576566588028-4147f3842f27?w=500&q=80" alt="Cotton Knit Sweater" class="product-img">
        <button class="product-wishlist">♡</button>
        <button class="product-add">Add to Bag</button>
      </div>
      <p class="product-brand">Vesper Knitwear</p>
      <p class="product-name">Cotton Ribbed Sweater</p>
      <p class="product-price">£155</p>
    </div>

  </div>
</section>

<!-- EDITORIAL BANNER -->
<section class="editorial">
  <div class="editorial-img"></div>
  <div class="editorial-content">
    <p class="editorial-label">The Campaign — SS26</p>
    <h2 class="editorial-title">In the Light<br>of Less</h2>
    <p class="editorial-body">Our Spring/Summer collection explores restraint as a form of expression. Natural fabrics. Considered cuts. Colour drawn from landscape.</p>
    <a href="#" class="btn-ghost">Explore the Campaign →</a>
  </div>
</section>

<!-- NEW ARRIVALS -->
<section class="arrivals">
  <div class="arrivals-header fade-up">
    <div>
      <p class="section-label">Just Landed</p>
      <h2 class="section-title">New Arrivals</h2>
    </div>
    <a href="#" class="view-all">See All</a>
  </div>
  <div class="arrivals-scroll">

    <div class="arrival-card fade-up">
      <img src="https://images.unsplash.com/photo-1523381210434-271e8be1f52b?w=300&q=80" alt="" class="arrival-img">
      <div>
        <p class="arrival-tag">Just In</p>
        <p class="arrival-name">Draped Midi Skirt</p>
        <p class="arrival-color">Ivory / Clay / Slate</p>
        <p class="arrival-price">£220</p>
      </div>
    </div>

    <div class="arrival-card fade-up" style="transition-delay:0.1s">
      <img src="https://images.unsplash.com/photo-1604644401890-0bd678c83788?w=300&q=80" alt="" class="arrival-img">
      <div>
        <p class="arrival-tag">New Season</p>
        <p class="arrival-name">Tailored Shorts</p>
        <p class="arrival-color">Chalk / Charcoal</p>
        <p class="arrival-price">£165</p>
      </div>
    </div>

    <div class="arrival-card fade-up" style="transition-delay:0.2s">
      <img src="https://images.unsplash.com/photo-1434389677669-e08b4cac3105?w=300&q=80" alt="" class="arrival-img">
      <div>
        <p class="arrival-tag">Limited</p>
        <p class="arrival-name">Wrap Linen Dress</p>
        <p class="arrival-color">Sand / Ecru</p>
        <p class="arrival-price">£340</p>
      </div>
    </div>

  </div>
</section>

<!-- NEWSLETTER -->
<section class="newsletter">
  <p class="newsletter-label fade-up">Stay Connected</p>
  <h2 class="newsletter-title fade-up">The Vesper<br>Dispatch</h2>
  <p class="newsletter-sub fade-up">New arrivals, editorial stories and exclusive access — direct to you.</p>
  <div class="newsletter-form fade-up">
    <input type="email" class="newsletter-input" placeholder="Your email address">
    <button class="newsletter-submit">Subscribe</button>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-grid">
    <div class="footer-brand">
      <a href="#" class="nav-logo">VESPER</a>
      <p class="footer-tagline">Considered clothing for the unhurried life.</p>
    </div>
    <div class="footer-col">
      <h4>Shop</h4>
      <ul>
        <li><a href="#">Women</a></li>
        <li><a href="#">Men</a></li>
        <li><a href="#">New In</a></li>
        <li><a href="#">Sale</a></li>
        <li><a href="#">Lookbook</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Help</h4>
      <ul>
        <li><a href="#">Sizing Guide</a></li>
        <li><a href="#">Shipping & Returns</a></li>
        <li><a href="#">Care Guide</a></li>
        <li><a href="#">Contact Us</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>About</h4>
      <ul>
        <li><a href="#">Our Story</a></li>
        <li><a href="#">Sustainability</a></li>
        <li><a href="#">Careers</a></li>
        <li><a href="#">Press</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2026 Vesper. All rights reserved.</span>
    <div class="footer-socials">
      <a href="#">Instagram</a>
      <a href="#">Pinterest</a>
      <a href="#">TikTok</a>
    </div>
  </div>
</footer>

<script>
  // Custom cursor
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  let mx = -100, my = -100, rx = -100, ry = -100;

  document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });

  function animateCursor() {
    cursor.style.left = mx - 5 + 'px';
    cursor.style.top = my - 5 + 'px';
    rx += (mx - rx) * 0.12;
    ry += (my - ry) * 0.12;
    ring.style.left = rx - 18 + 'px';
    ring.style.top = ry - 18 + 'px';
    requestAnimationFrame(animateCursor);
  }
  animateCursor();

  // Hover effects on cursor
  document.querySelectorAll('a, button').forEach(el => {
    el.addEventListener('mouseenter', () => { cursor.style.transform = 'scale(2)'; ring.style.transform = 'scale(1.4)'; });
    el.addEventListener('mouseleave', () => { cursor.style.transform = 'scale(1)'; ring.style.transform = 'scale(1)'; });
  });

  // Fade-up on scroll
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
  }, { threshold: 0.15 });
  document.querySelectorAll('.fade-up').forEach(el => obs.observe(el));

  // Wishlist toggle
  document.querySelectorAll('.product-wishlist').forEach(btn => {
    btn.addEventListener('click', () => {
      btn.textContent = btn.textContent === '♡' ? '♥' : '♡';
      btn.style.color = btn.textContent === '♥' ? '#B8532A' : '';
    });
  });
</script>
</body>
</html>
