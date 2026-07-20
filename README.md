<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zaparzalnia — kawiarnia na rogu</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,600;1,9..144,500&family=Work+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>

  :root{
    --bg: #1b1410;
    --surface: #241a14;
    --surface-2: #2c2018;
    --cream: #f2e7d8;
    --cream-dim: #cbbba5;
    --copper: #c8824f;
    --copper-dim: #9c6238;
    --line: #4a392c;
    --moss: #7a8a5c;
    --radius: 2px;
  }

  *{ box-sizing: border-box; }
  html{ scroll-behavior: smooth; }

  body{
    margin:0;
    background: var(--bg);
    color: var(--cream);
    font-family:'Work Sans', sans-serif;
    line-height:1.5;
    -webkit-font-smoothing: antialiased;
  }

  body::before{
    content:"";
    position: fixed;
    inset:0;
    pointer-events:none;
    opacity:0.05;
    background-image: radial-gradient(circle at 1px 1px, #fff 1px, transparent 0);
    background-size: 3px 3px;
    z-index: 1;
  }

  a{ color: inherit; }

  .skip-link{
    position:absolute; left:-999px; top:0;
    background: var(--copper); color:#1b1410;
    padding: 10px 16px; z-index: 100;
  }
  .skip-link:focus{ left: 10px; top: 10px; }

  :focus-visible{
    outline: 2px solid var(--copper);
    outline-offset: 3px;
  }

  h1,h2,h3{
    font-family:'Fraunces', serif;
    font-weight: 600;
    margin: 0;
  }

  .eyebrow{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--copper);
  }

  .wrap{
    max-width: 960px;
    margin: 0 auto;
    padding: 0 24px;
  }

  /* ---------- NAV ---------- */
  header{
    position: sticky; top:0; z-index: 20;
    background: rgba(27,20,16,0.9);
    backdrop-filter: blur(6px);
    border-bottom: 1px solid var(--line);
  }
  nav.wrap{
    display:flex; align-items:center; justify-content:space-between;
    padding-top: 16px; padding-bottom:16px;
  }
  .brand{
    font-family:'Fraunces', serif;
    font-size: 1.25rem;
    font-weight:600;
    letter-spacing: 0.01em;
  }
  .brand span{ color: var(--copper); }
  nav ul{
    display:flex; gap: 28px;
    list-style:none; margin:0; padding:0;
    font-size:0.92rem;
  }
  nav ul a{ text-decoration:none; color: var(--cream-dim); }
  nav ul a:hover{ color: var(--cream); }
  .nav-toggle{ display:none; }

  @media (max-width: 640px){
    nav ul{ display:none; }
  }

  /* ---------- HERO ---------- */
  .hero{
    position: relative;
    padding: 96px 0 80px;
    overflow: hidden;
  }
  .hero .wrap{
    display:grid;
    grid-template-columns: 1.15fr 0.85fr;
    gap: 48px;
    align-items:center;
  }
  @media (max-width: 800px){
    .hero .wrap{ grid-template-columns: 1fr; }
    .hero{ padding: 56px 0 56px; }
  }

  .hero h1{
    font-size: clamp(2.4rem, 5vw, 3.6rem);
    line-height: 1.05;
    margin: 14px 0 20px;
  }
  .hero h1 em{
    font-style: italic;
    color: var(--copper);
  }
  .hero p.lede{
    color: var(--cream-dim);
    font-size: 1.05rem;
    max-width: 46ch;
    margin: 0 0 28px;
  }

  .hero-actions{ display:flex; gap:14px; flex-wrap:wrap; }
  .btn{
    display:inline-flex; align-items:center; gap:8px;
    padding: 12px 22px;
    border-radius: var(--radius);
    font-size: 0.92rem;
    text-decoration:none;
    border: 1px solid transparent;
    cursor:pointer;
    font-family:'Work Sans', sans-serif;
  }
  .btn-primary{ background: var(--copper); color:#1b1410; font-weight:600; }
  .btn-primary:hover{ background:#d69361; }
  .btn-ghost{ border-color: var(--line); color: var(--cream); }
  .btn-ghost:hover{ border-color: var(--copper); color: var(--copper); }

  /* steaming cup signature */
  .cup-scene{
    position: relative;
    height: 280px;
    display:flex; align-items:flex-end; justify-content:center;
  }
  .steam{
    position:absolute;
    bottom: 168px;
    width: 6px; border-radius: 6px;
    background: linear-gradient(to top, rgba(242,231,216,0.5), rgba(242,231,216,0));
    filter: blur(1px);
    animation: rise 4s ease-in-out infinite;
  }
  .steam.s1{ left: 46%; height: 90px; animation-delay: 0s; }
  .steam.s2{ left: 50%; height: 110px; animation-delay: 1.1s; }
  .steam.s3{ left: 54%; height: 80px; animation-delay: 2.2s; }

  @keyframes rise{
    0%{ transform: translateY(0) scaleX(1); opacity:0; }
    15%{ opacity:0.8; }
    50%{ transform: translateY(-40px) scaleX(1.6); opacity:0.5; }
    100%{ transform: translateY(-90px) scaleX(2.2); opacity:0; }
  }

  @media (prefers-reduced-motion: reduce){
    .steam{ animation: none; opacity:0.35; }
  }

  svg.cup{ display:block; }

  /* ---------- SECTION HEADS ---------- */
  section{ padding: 64px 0; }
  .section-head{ margin-bottom: 40px; max-width: 60ch; }
  .section-head h2{ font-size: clamp(1.7rem, 3vw, 2.3rem); margin-top:10px; }
  .section-head p{ color: var(--cream-dim); margin-top: 12px; }

  hr.rule{
    border:none; border-top: 1px solid var(--line);
    margin: 0;
  }

  /* ---------- MENU (receipt style) ---------- */
  .menu-block{
    background: var(--surface);
    border: 1px solid var(--line);
    padding: 40px clamp(20px, 5vw, 56px);
    position:relative;
  }
  .menu-block::before, .menu-block::after{
    content:"";
    position:absolute; left:0; right:0; height:10px;
    background-image: radial-gradient(circle at 10px 0, transparent 8px, var(--bg) 8.5px);
    background-size: 20px 10px;
  }
  .menu-block::before{ top:-1px; }
  .menu-block::after{ bottom:-1px; transform: scaleY(-1); }

  .menu-group + .menu-group{ margin-top: 34px; }
  .menu-group h3{
    font-size: 1.05rem;
    color: var(--copper);
    font-family:'IBM Plex Mono', monospace;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    font-weight:500;
    margin-bottom: 16px;
  }

  .menu-item{
    display:flex; align-items:baseline; gap: 10px;
    padding: 9px 0;
  }
  .menu-item .name{ font-size: 1.02rem; }
  .menu-item .name small{
    display:block; color: var(--cream-dim); font-size: 0.82rem; margin-top:2px;
  }
  .menu-item .dots{
    flex:1;
    border-bottom: 1.5px dotted var(--line);
    margin-bottom: 6px;
    min-width: 20px;
  }
  .menu-item .price{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.98rem;
    color: var(--cream);
    white-space: nowrap;
  }

  .menu-total{
    margin-top: 30px;
    padding-top: 18px;
    border-top: 1px solid var(--line);
    display:flex; justify-content:space-between;
    font-family:'IBM Plex Mono', monospace;
    color: var(--cream-dim);
    font-size: 0.85rem;
  }

  /* ---------- PROCESS ---------- */
  .process{
    display:grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 28px;
  }
  @media (max-width: 720px){ .process{ grid-template-columns: 1fr; } }
  .process-step{
    border-top: 2px solid var(--copper-dim);
    padding-top: 16px;
  }
  .process-step .num{
    font-family:'IBM Plex Mono', monospace;
    color: var(--copper);
    font-size: 0.85rem;
  }
  .process-step h3{ font-size: 1.15rem; margin: 8px 0 8px; }
  .process-step p{ color: var(--cream-dim); font-size: 0.94rem; margin:0; }

  /* ---------- CONTACT ---------- */
  .contact-grid{
    display:grid;
    grid-template-columns: 1fr 1fr;
    gap: 32px;
  }
  @media (max-width: 720px){ .contact-grid{ grid-template-columns: 1fr; } }

  .contact-card{
    background: var(--surface);
    border: 1px solid var(--line);
    padding: 28px;
  }
  .contact-card h3{
    font-size: 1rem;
    font-family:'IBM Plex Mono', monospace;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: var(--copper);
    margin-bottom: 14px;
  }
  .phone-row{
    display:flex; align-items:center; justify-content:space-between;
    padding: 12px 0;
    border-bottom: 1px solid var(--line);
  }
  .phone-row:last-child{ border-bottom:none; }
  .phone-row .label{ color: var(--cream-dim); font-size: 0.9rem; }
  .phone-row .number{
    font-family:'IBM Plex Mono', monospace;
    font-size: 1.05rem;
  }
  .phone-row a{ text-decoration:none; }
  .phone-row a:hover .number{ color: var(--copper); }

  address{ font-style:normal; color: var(--cream-dim); }

  .hours-table{ width:100%; border-collapse: collapse; font-size:0.94rem; }
  .hours-table td{ padding: 6px 0; }
  .hours-table td:last-child{ text-align:right; font-family:'IBM Plex Mono', monospace; color:var(--cream); }
  .hours-table tr{ border-bottom: 1px dashed var(--line); }
  .hours-table tr:last-child{ border-bottom:none; }

  footer{
    border-top: 1px solid var(--line);
    padding: 32px 0;
    color: var(--cream-dim);
    font-size: 0.85rem;
    display:flex; justify-content:space-between; flex-wrap:wrap; gap:10px;
  }

  .relative{ position:relative; z-index:2; }
</style>
</head>
<body>

<a href="#menu" class="skip-link">Przejdź do menu</a>

<div class="relative">

<header>
  <nav class="wrap">
    <div class="brand">zaparz<span>alnia</span></div>
    <ul>
      <li><a href="#o-nas">O nas</a></li>
      <li><a href="#menu">Menu</a></li>
      <li><a href="#kontakt">Kontakt</a></li>
    </ul>
  </nav>
</header>

<main id="main">

  <section class="hero">
    <div class="wrap">
      <div>
        <p class="eyebrow">Kawiarnia · ul. Ogrodowa 14, Kraków</p>
        <h1>Kawa parzona<br><em>tak długo, jak trzeba.</em></h1>
        <p class="lede">Zaparzalnia to kawiarnia na rogu Ogrodowej i Krupniczej — świeżo palona kawa, domowe ciasta i miejsce, w którym telefon do stolika wciąż działa lepiej niż aplikacja.</p>
        <div class="hero-actions">
          <a href="#menu" class="btn btn-primary">Zobacz menu</a>
          <a href="tel:+48123456789" class="btn btn-ghost">Zadzwoń: 12 345 67 89</a>
        </div>
      </div>
      <div class="cup-scene" aria-hidden="true">
        <span class="steam s1"></span>
        <span class="steam s2"></span>
        <span class="steam s3"></span>
        <svg class="cup" width="220" height="170" viewBox="0 0 220 170">
          <ellipse cx="90" cy="150" rx="86" ry="10" fill="#000" opacity="0.25"/>
          <path d="M20 40 H160 V95 C160 128 133 152 90 152 C47 152 20 128 20 95 Z" fill="#2c2018" stroke="#4a392c" stroke-width="2"/>
          <path d="M30 48 H150 V93 C150 120 126 140 90 140 C54 140 30 120 30 93 Z" fill="#c8824f"/>
          <path d="M160 60 C186 60 196 78 186 96 C178 110 160 110 156 100" fill="none" stroke="#4a392c" stroke-width="8" stroke-linecap="round"/>
        </svg>
      </div>
    </div>
  </section>

  <hr class="rule">

  <section id="o-nas">
    <div class="wrap">
      <div class="section-head">
        <p class="eyebrow">Jak parzymy</p>
        <h2>Trzy kroki, bez skrótów</h2>
        <p>Każda filiżanka przechodzi tę samą drogę — od ziarna do stolika.</p>
      </div>
      <div class="process">
        <div class="process-step">
          <div class="num">01 — mielenie</div>
          <h3>Świeże ziarno</h3>
          <p>Palimy w małych partiach co tydzień, mielimy dopiero po złożeniu zamówienia.</p>
        </div>
        <div class="process-step">
          <div class="num">02 — parzenie</div>
          <h3>Metoda dobrana do kawy</h3>
          <p>Espresso, przelew albo aeropress — dobieramy metodę do konkretnego ziarna.</p>
        </div>
        <div class="process-step">
          <div class="num">03 — podanie</div>
          <h3>Bez pośpiechu</h3>
          <p>Kawa trafia do Ciebie w ciągu 90 sekund od zaparzenia, na miejscu.</p>
        </div>
      </div>
    </div>
  </section>

  <hr class="rule">

  <section id="menu">
    <div class="wrap">
      <div class="section-head">
        <p class="eyebrow">Menu</p>
        <h2>Rachunek dnia</h2>
        <p>Ceny w złotówkach, podatek wliczony. Menu sezonowe zmienia się co kwartał.</p>
      </div>

      <div class="menu-block">

        <div class="menu-group">
          <h3>Kawa</h3>
          <div class="menu-item"><span class="name">Espresso<small>pojedyncze / podwójne</small></span><span class="dots"></span><span class="price">9 / 12 zł</span></div>
          <div class="menu-item"><span class="name">Americano</span><span class="dots"></span><span class="price">12 zł</span></div>
          <div class="menu-item"><span class="name">Flat white</span><span class="dots"></span><span class="price">15 zł</span></div>
          <div class="menu-item"><span class="name">Cappuccino</span><span class="dots"></span><span class="price">14 zł</span></div>
          <div class="menu-item"><span class="name">Latte<small>waniliowe lub klasyczne</small></span><span class="dots"></span><span class="price">16 zł</span></div>
          <div class="menu-item"><span class="name">Kawa przelewowa<small>zmienna, zapytaj o dzisiejsze ziarno</small></span><span class="dots"></span><span class="price">17 zł</span></div>
        </div>

        <div class="menu-group">
          <h3>Herbata i napoje</h3>
          <div class="menu-item"><span class="name">Herbata liściasta</span><span class="dots"></span><span class="price">11 zł</span></div>
          <div class="menu-item"><span class="name">Rooibos z pomarańczą</span><span class="dots"></span><span class="price">12 zł</span></div>
          <div class="menu-item"><span class="name">Lemoniada domowa</span><span class="dots"></span><span class="price">13 zł</span></div>
          <div class="menu-item"><span class="name">Woda gazowana / niegazowana</span><span class="dots"></span><span class="price">7 zł</span></div>
        </div>

        <div class="menu-group">
          <h3>Coś na ząb</h3>
          <div class="menu-item"><span class="name">Croissant maślany</span><span class="dots"></span><span class="price">10 zł</span></div>
          <div class="menu-item"><span class="name">Sernik na zimno</span><span class="dots"></span><span class="price">16 zł</span></div>
          <div class="menu-item"><span class="name">Szarlotka z lodami</span><span class="dots"></span><span class="price">18 zł</span></div>
          <div class="menu-item"><span class="name">Kanapka z hummusem<small>pieczywo na zakwasie</small></span><span class="dots"></span><span class="price">19 zł</span></div>
          <div class="menu-item"><span class="name">Kanapka z jajkiem i pastą z awokado</span><span class="dots"></span><span class="price">21 zł</span></div>
        </div>

        <div class="menu-total">
          <span>Mleko roślinne (owsiane, migdałowe)</span>
          <span>+ 3 zł</span>
        </div>

      </div>
    </div>
  </section>

  <hr class="rule">

  <section id="kontakt">
    <div class="wrap">
      <div class="section-head">
        <p class="eyebrow">Kontakt</p>
        <h2>Zadzwoń albo wpadnij</h2>
        <p>Rezerwacje stolików i zamówienia na wynos przyjmujemy telefonicznie codziennie do godziny zamknięcia.</p>
      </div>

      <div class="contact-grid">

        <div class="contact-card">
          <h3>Telefony</h3>
          <div class="phone-row">
            <span class="label">Rezerwacja stolika</span>
            <a href="tel:+48123456789"><span class="number">12 345 67 89</span></a>
          </div>
          <div class="phone-row">
            <span class="label">Zamówienia na wynos</span>
            <a href="tel:+48987654321"><span class="number">98 765 43 21</span></a>
          </div>
          <div class="phone-row">
            <span class="label">Catering i eventy</span>
            <a href="tel:+48501112233"><span class="number">501 112 233</span></a>
          </div>
        </div>

        <div class="contact-card">
          <h3>Adres i godziny</h3>
          <address>
            ul. Ogrodowa 14<br>
            31-001 Kraków
          </address>
          <table class="hours-table">
            <tr><td>Pon – Pt</td><td>7:00 – 19:00</td></tr>
            <tr><td>Sobota</td><td>8:00 – 20:00</td></tr>
            <tr><td>Niedziela</td><td>9:00 – 17:00</td></tr>
          </table>
        </div>

      </div>
    </div>
  </section>

</main>

<footer class="wrap">
  <span>© 2026 Zaparzalnia, ul. Ogrodowa 14, Kraków</span>
  <span>Menu i godziny mogą się zmieniać sezonowo</span>
</footer>

</div>

</body>
</html>
