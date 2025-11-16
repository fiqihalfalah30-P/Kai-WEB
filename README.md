<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DAOP 8 Surabaya</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --navy:#0A1A2F;
      --orange:#FF7A00;
      --text:#F5F7FA;
      --gray:#D9DCE1;
      --glass:rgba(255,255,255,0.06);
    }
    *{margin:0;padding:0;box-sizing:border-box;transition:0.25s ease;font-family:'Inter',sans-serif;}
    body{background:var(--navy);color:var(--text);}
    nav{
      display:flex;justify-content:space-between;align-items:center;
      padding:18px 40px;background:var(--glass);backdrop-filter:blur(12px);
      position:sticky;top:0;z-index:1000;border-bottom:1px solid rgba(255,255,255,0.08);
    }
    nav .logo{height:55px;}
    nav a{color:white;text-decoration:none;margin-left:22px;font-weight:500;}
    nav a:hover{color:var(--orange);}    

    .hero{
      display:flex;justify-content:space-between;align-items:center;
      padding:80px 40px;gap:40px;
    }
    .hero-text{max-width:520px;}
    .hero-text h1{font-size:48px;margin-bottom:20px;color:var(--orange);}    
    .hero-text p{font-size:18px;margin-bottom:28px;line-height:1.6;}    
    .btn-primary{
      display:inline-block;background:var(--orange);color:white;
      padding:14px 26px;border-radius:12px;text-decoration:none;font-weight:600;
    }
    .btn-primary:hover{background:#ffa44c;transform:translateY(-3px);
      box-shadow:0 8px 20px rgba(255,122,0,0.35);}

    .hero-img{width:100%;max-width:420px;border-radius:18px;
      box-shadow:0 10px 25px rgba(0,0,0,0.15);}    

    .section{padding:60px 40px;}
    .section h2{font-size:36px;margin-bottom:25px;color:var(--orange);}    
    .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px;}    
    .card{
      background:var(--glass);padding:22px;border-radius:18px;
      border:1px solid rgba(255,255,255,0.08);
    }
    .card:hover{transform:translateY(-5px);box-shadow:0 10px 25px rgba(0,0,0,0.2);}    

    footer{
      padding:35px;text-align:center;margin-top:60px;
      background:rgba(255,255,255,0.05);
      border-top:1px solid rgba(255,255,255,0.08);
    }

    @media(max-width:800px){
      .hero{flex-direction:column;text-align:center;}
    }
  </style>
</head>
<body>
  <nav>
    <img src="images/logo.png" class="logo" alt="Logo" />
    <div>
      <a href="#profil">Profil</a>
      <a href="#layanan">Layanan</a>
      <a href="#berita">Berita</a>
    </div>
  </nav>

  <section class="hero">
    <div class="hero-text">
      <h1>DAOP 8 Surabaya</h1>
      <p>Mengenal lebih dekat perjalanan, layanan, dan sejarah perkeretaapian di wilayah DAOP 8 Surabaya.</p>
      <a href="#profil" class="btn-primary">Mulai Jelajahi</a>
    </div>

    <img src="images/hero.jpg" alt="Foto Kereta" class="hero-img">
  </section>

  <section id="profil" class="section">
    <h2>Profil DAOP 8</h2>
    <p>Tambahkan penjelasan profil di sini.</p>
  </section>

  <section id="layanan" class="section">
    <h2>Layanan</h2>
    <div class="cards">
      <div class="card"><h3>Layanan 1</h3><p>Deskripsi layanan.</p></div>
      <div class="card"><h3>Layanan 2</h3><p>Deskripsi layanan.</p></div>
      <div class="card"><h3>Layanan 3</h3><p>Deskripsi layanan.</p></div>
    </div>
  </section>

  <section id="berita" class="section">
    <h2>Berita Terkini</h2>
    <div class="cards">
      <div class="card"><h3>Judul Berita</h3><p>Ringkasan berita.</p></div>
      <div class="card"><h3>Judul Berita</h3><p>Ringkasan berita.</p></div>
      <div class="card"><h3>Judul Berita</h3><p>Ringkasan berita.</p></div>
    </div>
  </section>

  <footer>
    © 2025 DAOP 8 Surabaya — Magang Project
  </footer>
</body>
</html>
