<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>PT KAI Daop 8 — Profil</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

  <!-- Main CSS -->
  <link rel="stylesheet" href="style.css">

  <!-- Meta -->
  <meta name="description" content="Website profil PT KAI Daop 8 — project magang. Informasi, galeri, dan kontak.">
</head>
<body>
  <!-- NAVBAR -->
  <header class="site-header" id="top">
    <div class="container header-inner">
      <a class="brand" href="#top">
        <img src="assets/images/logo-placeholder.png" alt="Logo Daop 8" class="logo"> Daop 8
      </a>

      <nav class="nav" aria-label="Main navigation">
        <a href="#home">Home</a>
        <a href="#about">Tentang</a>
        <a href="#services">Layanan</a>
        <a href="#gallery">Galeri</a>
        <a href="#contact">Kontak</a>
      </nav>

      <button class="btn-cta" onclick="location.href='#contact'">Hubungi</button>

      <!-- mobile menu button -->
      <button class="nav-toggle" aria-label="Open menu" aria-expanded="false">
        <span class="hamburger"></span>
      </button>
    </div>
  </header>

  <!-- HERO -->
  <main>
    <section id="home" class="hero">
      <div class="container hero-inner">
        <div class="hero-left">
          <h1>PT KAI Daop 8 — Mengenalkan Layanan & Wilayah Kerja</h1>
          <p class="lead">Website profil sederhana yang menyajikan sejarah, wilayah kerja, layanan, dan dokumentasi visual Daerah Operasi 8 PT Kereta Api Indonesia.</p>

          <div class="hero-actions">
            <a class="btn btn-primary" href="#about">Pelajari</a>
            <a class="btn btn-outline" href="#gallery">Lihat Galeri</a>
          </div>

          <ul class="stats">
            <li><strong>50+</strong><span>Stasiun</span></li>
            <li><strong>100+</strong><span>Rute Harian</span></li>
            <li><strong>10K+</strong><span>Penumpang / hari (estimasi)</span></li>
          </ul>
        </div>

        <div class="hero-right">
          <!-- Ganti src dengan ilustrasi SVG/PNG dari Canva/Figma -->
          <img src="assets/images/hero-illustration.png" alt="Ilustrasi Kereta Daop 8" class="hero-illus">
        </div>
      </div>
    </section>

    <!-- ABOUT -->
    <section id="about" class="section about">
      <div class="container">
        <h2 class="section-title">Tentang Daop 8</h2>
        <p class="section-desc">Daerah Operasi 8 bertanggung jawab atas pengelolaan operasional kereta api di wilayah ... (isi sesuai data). Website ini menjadi media informasi publik dan dokumentasi kegiatan operasional Daop 8.</p>

        <div class="cards">
          <article class="card">
            <img src="assets/images/icon-history.svg" alt="" class="card-icon">
            <h3>Sejarah</h3>
            <p>Ringkasan sejarah singkat Daop 8 dan milestone penting.</p>
          </article>

          <article class="card">
            <img src="assets/images/icon-map.svg" alt="" class="card-icon">
            <h3>Wilayah Kerja</h3>
            <p>Daftar stasiun utama, jaringan, dan cakupan operasional.</p>
          </article>

          <article class="card">
            <img src="assets/images/icon-service.svg" alt="" class="card-icon">
            <h3>Layanan</h3>
            <p>Informasi layanan penumpang, manajemen stasiun, dan fasilitas.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- SERVICES -->
    <section id="services" class="section services">
      <div class="container">
        <h2 class="section-title">Layanan Utama</h2>
        <div class="services-grid">
          <div class="service">
            <h4>Operasional Kereta Penumpang</h4>
            <p>Koordinasi jadwal, operasional loko, dan keselamatan perjalanan.</p>
          </div>
          <div class="service">
            <h4>Manajemen Stasiun</h4>
            <p>Pengelolaan fasilitas stasiun dan pelayanan publik.</p>
          </div>
          <div class="service">
            <h4>Informasi & Layanan Pelanggan</h4>
            <p>Penyediaan informasi jadwal, tiket, dan aduan penumpang.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- GALLERY -->
    <section id="gallery" class="section gallery">
      <div class="container">
        <h2 class="section-title">Galeri</h2>
        <p class="section-desc">Dokumentasi foto kegiatan, stasiun, dan armada kereta di Daop 8.</p>

        <div class="grid gallery-grid">
          <figure class="grid-item"><img src="assets/images/photo1.jpg" alt="Foto 1"></figure>
          <figure class="grid-item"><img src="assets/images/photo2.jpg" alt="Foto 2"></figure>
          <figure class="grid-item"><img src="assets/images/photo3.jpg" alt="Foto 3"></figure>
          <figure class="grid-item"><img src="assets/images/photo4.jpg" alt="Foto 4"></figure>
        </div>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="section contact">
      <div class="container contact-inner">
        <div class="contact-left">
          <h2 class="section-title">Kontak & Lokasi</h2>
          <p>Alamat kantor Daop 8: (isi alamat lengkap). Untuk informasi resmi kunjungi <a href="https://kai.id" target="_blank" rel="noopener">kai.id</a>.</p>

          <ul class="contact-info">
            <li><strong>Email:</strong> info@daop8.kai.id</li>
            <li><strong>Telepon:</strong> (xxx) xxx-xxxx</li>
            <li><strong>Jam Operasi:</strong> Senin–Jumat 08.00–16.00</li>
          </ul>
        </div>

        <div class="contact-right">
          <form class="contact-form" onsubmit="event.preventDefault(); alert('Terima kasih — form ini contoh.');">
            <input type="text" name="name" placeholder="Nama" required>
            <input type="email" name="email" placeholder="Email" required>
            <textarea name="message" placeholder="Pesan" required></textarea>
            <button class="btn btn-primary" type="submit">Kirim Pesan</button>
          </form>
        </div>
      </div>
    </section>
  </main>

  <!-- FOOTER -->
  <footer class="site-footer">
    <div class="container footer-inner">
      <div class="footer-left">
        <p>© PT KAI Daop 8 • Project Magang</p>
      </div>
      <div class="footer-right">
        <a href="#top">Kembali ke atas ↑</a>
      </div>
    </div>
  </footer>

  <!-- Minimal JS untuk toggling mobile menu -->
  <script>
    const btn = document.querySelector('.nav-toggle');
    const nav = document.querySelector('.nav');
    btn.addEventListener('click', () => {
      const expanded = btn.getAttribute('aria-expanded') === 'true' || false;
      btn.setAttribute('aria-expanded', !expanded);
      nav.classList.toggle('nav-open');
    });
  </script>
</body>
</html>

