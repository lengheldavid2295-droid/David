<!DOCTYPE html>
<html lang="ro">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Modern Nest By David | Apartament (Regim Hotelier)</title>
  <style>
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    :root{
      --bg: #f6f7f4;
      --card: #ffffff;
      --text: #1f2a1f;
      --muted: #5a6b5a;
      --accent: #6f7f4d;
      --accent2:#2f3a2f;
      --border:#e6e9e3;
      --shadow: 0 10px 30px rgba(0,0,0,0.08);
      --radius: 14px;
    }

    body{
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    /* HEADER */
    header{
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(246,247,244,0.92);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
    }

    .container{
      max-width: 1100px;
      margin: 0 auto;
      padding: 0 18px;
    }

    .topbar{
      display:flex;
      align-items:center;
      justify-content:space-between;
      padding: 14px 0;
      gap: 12px;
    }

    .brand{
      display:flex;
      align-items:center;
      gap: 12px;
      min-width: 240px;
    }

    .brand img{
      width: 46px;
      height: 46px;
      border-radius: 10px;
      object-fit: cover;
      box-shadow: 0 6px 18px rgba(0,0,0,0.12);
    }

    .brand .name{
      display:flex;
      flex-direction:column;
      line-height: 1.1;
    }
    .brand .name strong{
      font-size: 14px;
      letter-spacing: 0.6px;
      color: var(--accent2);
      text-transform: uppercase;
    }
    .brand .name span{
      font-size: 12px;
      color: var(--muted);
    }

    nav{
      display:flex;
      gap: 16px;
      align-items:center;
    }

    nav a{
      text-decoration:none;
      color: var(--accent2);
      font-weight: 600;
      font-size: 14px;
      padding: 8px 10px;
      border-radius: 10px;
    }
    nav a:hover{
      background: #e9ede3;
    }

    .cta-header{
      display:flex;
      gap: 10px;
      align-items:center;
    }

    .btn{
      display:inline-block;
      text-decoration:none;
      font-weight: 700;
      padding: 10px 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      color: var(--accent2);
      background: #fff;
      transition: transform .08s ease, box-shadow .08s ease;
    }
    .btn:hover{
      transform: translateY(-1px);
      box-shadow: 0 8px 18px rgba(0,0,0,0.08);
    }

    .btn-primary{
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }
    .btn-primary:hover{
      box-shadow: 0 12px 24px rgba(111,127,77,0.28);
    }

    .btn-secondary{
      background: #ffffff;
      border-color: var(--border);
      color: var(--accent2);
    }

    .menu-toggle{
      display:none;
      flex-direction:column;
      cursor:pointer;
      padding: 8px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #fff;
    }
    .bar{
      width: 22px;
      height: 2px;
      background: var(--accent2);
      margin: 3px 0;
    }

    /* SECTIONS */
    section{
      padding: 40px 0;
    }

    .hero{
      padding-top: 28px;
    }

    .hero-grid{
      display:grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 18px;
      align-items: stretch;
    }

    .hero-card{
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow:hidden;
    }

    .hero-copy{
      padding: 26px;
    }

    .tag{
      display:inline-flex;
      align-items:center;
      gap: 8px;
      font-size: 12px;
      color: #fff;
      background: var(--accent2);
      padding: 6px 10px;
      border-radius: 999px;
      letter-spacing: .3px;
      margin-bottom: 12px;
    }

    h1{
      margin: 0 0 10px 0;
      font-size: 34px;
      line-height: 1.15;
      color: var(--accent2);
    }

    .lead{
      margin: 0 0 18px 0;
      color: var(--muted);
      font-size: 16px;
    }

    .hero-actions{
      display:flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 16px;
    }

    .hero-image{
      height: 100%;
      min-height: 280px;
    }

    .hero-image img{
      width: 100%;
      height: 100%;
      object-fit: cover;
      display:block;
    }

    .section-title{
      display:flex;
      align-items:flex-end;
      justify-content:space-between;
      gap: 12px;
      margin-bottom: 14px;
    }

    h2{
      margin: 0;
      font-size: 24px;
      color: var(--accent2);
    }

    .sub{
      margin: 0;
      color: var(--muted);
      font-size: 14px;
    }

    .grid-2{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
    }

    .card{
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 18px;
    }

    .card p{ margin: 0 0 10px 0; color: var(--muted); }
    .card p:last-child{ margin-bottom: 0; }

    .features{
      display:grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      margin-top: 14px;
    }

    .feature{
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      background: #fff;
    }

    .feature strong{
      display:block;
      margin-bottom: 6px;
      color: var(--accent2);
      font-size: 13px;
    }
    .feature span{
      display:block;
      color: var(--muted);
      font-size: 13px;
    }

    .gallery{
      display:grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 18px;
      align-items: stretch;
    }

    .photo{
      border-radius: var(--radius);
      overflow:hidden;
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
      background: #fff;
    }
    .photo img{
      width: 100%;
      height: 100%;
      object-fit: cover;
      display:block;
    }

    .photo-caption{
      padding: 12px 14px;
      border-top: 1px solid var(--border);
      color: var(--muted);
      font-size: 13px;
      background: #fff;
    }

    .bullets{
      margin: 12px 0 0 0;
      padding-left: 18px;
      color: var(--muted);
    }

    /* REVIEWS inside card */
    .review{
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      background: #fff;
      margin-top: 12px;
    }
    .review:first-of-type{ margin-top: 10px; }
    .review-title{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap: 10px;
      margin-bottom: 8px;
    }
    .badge{
      display:inline-block;
      padding: 4px 8px;
      border-radius: 10px;
      background:#e9ede3;
      color: var(--accent2);
      font-size: 12px;
      font-weight: 800;
      white-space: nowrap;
    }
    .review p{
      margin: 0 0 10px 0;
      color: var(--muted);
      font-style: italic;
    }
    .review p:last-child{ margin-bottom: 0; }

    /* CONTACT */
    .contact-box{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
      align-items: start;
    }

    .contact-buttons{
      display:flex;
      flex-direction:column;
      gap: 10px;
    }

    .contact-buttons a{
      text-decoration:none;
      font-weight: 800;
      text-align:center;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: #fff;
      color: var(--accent2);
    }

    .contact-buttons a:hover{
      background: #e9ede3;
    }

    footer{
      padding: 26px 0 40px 0;
      color: var(--muted);
      text-align:center;
      font-size: 13px;
    }

    /* MOBILE */
    @media (max-width: 860px){
      .hero-grid{ grid-template-columns: 1fr; }
      .grid-2{ grid-template-columns: 1fr; }
      .gallery{ grid-template-columns: 1fr; }
      .features{ grid-template-columns: 1fr 1fr; }
      .contact-box{ grid-template-columns: 1fr; }

      .menu-toggle{ display:flex; }
      nav{
        display:none;
        position: absolute;
        right: 18px;
        top: 66px;
        flex-direction: column;
        background: #fff;
        border: 1px solid var(--border);
        border-radius: 14px;
        padding: 10px;
        box-shadow: var(--shadow);
        width: min(260px, calc(100% - 36px));
      }
      nav.active{ display:flex; }
      .cta-header{ display:none; }
    }
  </style>
</head>

<body>
  <header>
    <div class="container">
      <div class="topbar">
        <div class="brand">
          <img src="https://res.cloudinary.com/dclduf7ag/image/upload/v1768932926/WhatsApp_Image_2025-11-17_at_21.37.05_qgd4k0.jpg" alt="Modern Nest By David Logo">
          <div class="name">
            <strong>Modern Nest</strong>
            <span>by David</span>
          </div>
        </div>

        <div class="menu-toggle" onclick="toggleMenu()" aria-label="Deschide meniul">
          <div class="bar"></div>
          <div class="bar"></div>
          <div class="bar"></div>
        </div>

        <nav id="navLinks">
          <a href="#acasa">Acasă</a>
          <a href="#despre">Despre</a>
          <a href="#galerie">Galerie</a>
          <a href="#detalii">Detalii</a>
          <a href="#contact">Rezervare</a>
        </nav>

        <div class="cta-header">
          <a class="btn" href="#galerie">Vezi pozele</a>
          <a class="btn btn-primary" href="https://www.booking.com/Pulse-Ne8iDt" target="_blank" rel="noopener">Rezervă acum</a>
        </div>
      </div>
    </div>
  </header>

  <!-- HERO -->
  <section class="hero" id="acasa">
    <div class="container">
      <div class="hero-grid">
        <div class="hero-card">
          <div class="hero-copy">
            <div class="tag">Regim hotelier • Stil modern • Confort</div>
            <h1>Apartament luminos, modern și echilibrat</h1>
            <p class="lead">
              Un spațiu gândit pentru un sejur plăcut: curat, aerisit și coerent.
              Paletă neutră, materiale calde și lumină naturală — totul pentru confort real, zi de zi.
            </p>

            <div class="features">
              <div class="feature">
                <strong>Open-space</strong>
                <span>zonare intuitivă</span>
              </div>
              <div class="feature">
                <strong>Stil modern</strong>
                <span>atemporal</span>
              </div>
              <div class="feature">
                <strong>Finisaje</strong>
                <span>curate & calde</span>
              </div>
              <div class="feature">
                <strong>Lumină</strong>
                <span>naturală + bună</span>
              </div>
            </div>

            <div class="hero-actions">
              <a class="btn btn-primary" href="https://www.booking.com/Pulse-Ne8iDt" target="_blank" rel="noopener">Rezervă acum</a>
              <a class="btn" href="#galerie">Vezi galeria</a>
              <a class="btn" href="#detalii">Facilități & beneficii</a>
            </div>
          </div>
        </div>

        <div class="hero-card hero-image">
          <img src="https://res.cloudinary.com/dclduf7ag/image/upload/v1768932926/LIVING_ACTUALIZAT_FAVORIT_mti11w.jpg" alt="Living & bucătărie - Modern Nest By David">
        </div>
      </div>
    </div>
  </section>

  <!-- DESPRE -->
  <section id="despre">
    <div class="container">
      <div class="section-title">
        <h2>Despre apartament</h2>
        <p class="sub">Confort, ordine, atmosferă calmă</p>
      </div>

      <div class="grid-2">
        <div class="card">
          <p>
            Apartamentul este amenajat într-un stil modern, cu un vibe cald și curat.
            Totul este ales astfel încât spațiul să fie ușor de folosit, ușor de întreținut și plăcut pentru un sejur.
          </p>
          <p>
            Design coerent în toate zonele: tonuri neutre, accente discrete, finisaje care adaugă textură fără să încarce vizual.
          </p>
        </div>

        <div class="card">
          <p><strong>Ideal pentru:</strong></p>
          <ul class="bullets">
            <li>cupluri / city break</li>
            <li>business travel</li>
            <li>persoane care apreciază curățenia, lumina și liniștea</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- GALERIE -->
  <section id="galerie">
    <div class="container">
      <div class="section-title">
        <h2>Galerie</h2>
        <p class="sub">Living • Dormitor • Baie</p>
      </div>

      <div class="gallery">
        <div class="photo">
          <img src="https://res.cloudinary.com/dclduf7ag/image/upload/v1768932926/LIVING_ACTUALIZAT_FAVORIT_mti11w.jpg" alt="Living & bucătărie open space">
          <div class="photo-caption"><strong>Living + bucătărie open-space</strong> — lumină naturală, zonare clară, atmosferă calmă.</div>
        </div>

        <div class="photo">
          <img src="https://res.cloudinary.com/dclduf7ag/image/upload/v1768932926/1-dormitor_plclhf.jpg" alt="Dormitor modern">
          <div class="photo-caption"><strong>Dormitor</strong> — tonuri neutre, panouri decorative, iluminat plăcut.</div>
        </div>
      </div>

      <div style="height:18px"></div>

      <!-- AICI: poza baie + card Recenzii (în locul „Ce vei găsi aici”) -->
      <div class="gallery">
        <div class="photo">
          <img src="https://res.cloudinary.com/dclduf7ag/image/upload/v1768932926/BAIE_ACTUALZIAT_sjwpp7.jpg" alt="Baie modernă cu duș walk-in">
          <div class="photo-caption"><strong>Baie</strong> — duș walk-in, finisaje tip lemn/piatră, soluții practice.</div>
        </div>

        <div class="card">
          <h3 style="margin:0 0 8px 0; color: var(--accent2);">Recenzii</h3>
          <p style="margin:0 0 10px 0; color: var(--muted);">
            Ce spun oaspeții care au stat aici:
          </p>

          <div class="review">
            <div class="review-title">
              <strong style="color:var(--accent2);">Minunat!</strong>
              <span class="badge">O experiență excelentă!</span>
            </div>

            <p>
              „Am avut parte de un sejur minunat în acest apartament! Totul a fost impecabil de la un capăt la altul. Spațiul este foarte curat, luminos și amenajat cu mult bun gust. Mobilierul este modern și confortabil. Gazda a fost deosebit de atentă, comunicativă și dispusă să ajute cu orice informație. Check-inul și check-outul au fost rapide și simple.
            </p>
            <p>
              Recomand cu mare încredere acest apartament! Este o alegere excelentă atât pentru un sejur scurt, cât și pentru unul mai lung. Cu siguranță voi reveni!”
            </p>
          </div>

          <div class="review">
            <div class="review-title">
              <strong style="color:var(--accent2);">Grecia</strong>
              <span class="badge">10</span>
            </div>

            <p>
              „Este recomandat pentru un sejur liniștit și frumos, puțin mai departe de centru, desigur.”
            </p>
            <p>
              „Apartamentul a fost impecabil de curat, nou-nouț și cu un decor modern și frumos! De asemenea, funcțional, deoarece avea tot ce aveam nevoie.”
            </p>
            <p style="font-style: normal; margin-top:10px; color:var(--muted); font-size:13px;">
              Sejur în decembrie 2025
            </p>
          </div>

          <div style="margin-top:14px; display:flex; gap:10px; flex-wrap:wrap;">
            <a class="btn btn-primary" href="https://www.booking.com/Pulse-Ne8iDt" target="_blank" rel="noopener">Rezervă acum</a>
            <a class="btn btn-secondary" href="https://www.airbnb.com/h/modernnestbydavid" target="_blank" rel="noopener">Vezi pe Airbnb</a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- DETALII -->
  <section id="detalii">
    <div class="container">
      <div class="section-title">
        <h2>Detalii & beneficii</h2>
        <p class="sub">Facilități și confort pentru sejur</p>
      </div>

      <div class="grid-2">
        <div class="card">
          <h3 style="margin:0 0 8px 0; color: var(--accent2);">Living / bucătărie</h3>
          <ul class="bullets">
            <li>open-space cu zonare intuitivă</li>
            <li>spațiu potrivit pentru relaxare</li>
            <li>atmosferă calmă, modernă</li>
          </ul>
        </div>

        <div class="card">
          <h3 style="margin:0 0 8px 0; color: var(--accent2);">Dormitor</h3>
          <ul class="bullets">
            <li>ambient plăcut, liniștit</li>
            <li>iluminat cald</li>
            <li>spațiu gândit pentru odihnă</li>
          </ul>
        </div>

        <div class="card">
          <h3 style="margin:0 0 8px 0; color: var(--accent2);">Baie</h3>
          <ul class="bullets">
            <li>duș walk-in + sticlă</li>
            <li>finisaje tip lemn / piatră</li>
            <li>look modern, curat, minimalist</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div class="container">
      <div class="section-title">
        <h2>Rezervare & contact</h2>
        <p class="sub">Alege platforma preferată sau scrie-ne direct</p>
      </div>

      <div class="contact-box">
        <div class="card">
          <h3 style="margin:0 0 8px 0; color: var(--accent2);">Rezervă online</h3>
          <p>
            Pentru disponibilitate, preț și rezervare instant, folosește platformele de mai jos.
          </p>
          <div style="margin-top:14px; display:flex; gap:10px; flex-wrap:wrap;">
            <a class="btn btn-primary" href="https://www.booking.com/Pulse-Ne8iDt" target="_blank" rel="noopener">Rezervă pe Booking</a>
            <a class="btn btn-secondary" href="https://www.airbnb.com/h/modernnestbydavid" target="_blank" rel="noopener">Rezervă pe Airbnb</a>
          </div>
          <p style="margin-top:12px; font-size: 13px; color: var(--muted);">
            Preferi să ne scrii direct? Folosește Facebook / Instagram / Email din dreapta.
          </p>
        </div>

        <div class="contact-buttons">
          <a href="https://www.facebook.com/share/1HedURqb6N/?mibextid=wwXIfr" target="_blank" rel="noopener">Facebook</a>
          <a href="https://www.instagram.com/modernnestbydavid?igsh=d29kN3A3dXVoNDVw" target="_blank" rel="noopener">Instagram</a>
          <a href="mailto:modernnestbydavid@gmail.com">Email</a>
        </div>
      </div>
    </div>
  </section>

  <footer>
    © <span id="year"></span> Modern Nest By David • Regim hotelier • Toate drepturile rezervate
  </footer>

  <script>
    function toggleMenu(){
      document.getElementById('navLinks').classList.toggle('active');
    }
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
