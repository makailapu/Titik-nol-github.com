<!doctype html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>TITIK NOL COFFEE Kuwarasan</title>

    <!-- Favicon -->
    <link rel="icon" type="image/jpeg" href="img/logotitiknol.jpeg" />

    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap"
      rel="stylesheet"
    />

    <!-- Feather Icons -->
    <script src="https://unpkg.com/feather-icons"></script>

    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        text-decoration: none;
      }

      html {
        scroll-behavior: smooth;
      }

      body {
        font-family: "Poppins", sans-serif;
        background-color: #111827;
        color: #f9fafb;
      }

      /* Navbar */
      .navbar {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 1rem 5%;
        background-color: #9d0d0d;
        border-bottom: 1px solid rgba(255, 255, 255, 0.15);
        position: sticky;
        top: 0;
        z-index: 100;
      }

      .navbar-logo {
        display: inline-flex;
        align-items: center;
        gap: 0.6rem;
        font-size: 1.25rem;
        font-weight: 700;
        color: #ffffff;
      }

      .navbar-logo img {
        height: 40px;
        width: auto;
        border-radius: 6px;
        object-fit: cover;
      }

      .navbar-logo span {
        color: #fb923c;
      }

      .navbar-nav {
        display: flex;
        align-items: center;
        gap: 1.5rem;
      }

      .navbar-nav a {
        color: #ffffff;
        font-size: 0.95rem;
        transition: color 0.2s ease;
      }

      .navbar-nav a:hover {
        color: #fed7aa;
      }

      .navbar-extra {
        display: flex;
        align-items: center;
        gap: 1rem;
      }

      .navbar-extra a {
        color: #ffffff;
        display: inline-flex;
        align-items: center;
      }

      /* Hero */
      .hero {
        position: relative;
        min-height: 82vh;
        display: flex;
        align-items: center;
        padding: 3rem 5%;
        background-color: #2c0303;
        background-image:
          linear-gradient(
            90deg,
            rgba(11, 15, 25, 0.92) 0%,
            rgba(11, 15, 25, 0.72) 45%,
            rgba(11, 15, 25, 0.18) 100%
          ),
          url("img/header-bg.jpeg.jpg");
        background-size: cover;
        background-position: right center;
        background-repeat: no-repeat;
      }

      .hero::after {
        content: "";
        position: absolute;
        left: 0;
        right: 0;
        bottom: 0;
        height: 90px;
        pointer-events: none;
        background: linear-gradient(to bottom, transparent, #161f30);
      }

      .hero .content {
        position: relative;
        z-index: 1;
        max-width: 36rem;
      }

      .hero h1 {
        font-size: 2.5rem;
        line-height: 1.2;
        margin-bottom: 0.75rem;
      }

      .hero h1 span {
        color: #fb923c;
      }

      .hero p {
        color: #e5e7eb;
        margin-bottom: 1.5rem;
      }

      .cta {
        display: inline-block;
        padding: 0.75rem 1.5rem;
        background-color: #ea580c;
        color: #ffffff;
        border-radius: 8px;
        font-weight: 600;
        border: none;
        cursor: pointer;
        transition: background-color 0.2s ease;
      }

      .cta:hover {
        background-color: #c2410c;
      }

      /* Shared Section Styling */
      .about,
      .menu,
      .contact {
        padding: 4.5rem 5%;
      }

      .section-header {
        text-align: center;
        margin-bottom: 2.5rem;
      }

      .section-header h2 {
        font-size: 2rem;
        margin-bottom: 0.5rem;
      }

      .section-header h2 span {
        color: #fb923c;
      }

      .section-header p {
        color: #d1d5db;
        max-width: 42rem;
        margin: 0 auto;
      }

      /* Tentang Kami */
      .about {
        background-color: #161f30;
      }

      .about-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
        gap: 2rem;
        align-items: center;
        max-width: 1040px;
        margin: 0 auto;
      }

      .about-img {
        width: 100%;
        height: 320px;
        object-fit: cover;
        border-radius: 12px;
        border: 1px solid rgba(255, 255, 255, 0.12);
      }

      .about-content h3 {
        font-size: 1.4rem;
        margin-bottom: 0.75rem;
        color: #ffffff;
      }

      .about-content p {
        color: #d1d5db;
        line-height: 1.7;
        margin-bottom: 1rem;
      }

      .about-highlights {
        list-style: none;
        display: grid;
        gap: 0.6rem;
      }

      .about-highlights li {
        display: flex;
        align-items: center;
        gap: 0.6rem;
        color: #fed7aa;
        font-size: 0.92rem;
      }

      /* Menu */
      .menu {
        text-align: center;
      }

      .row {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
        gap: 1.5rem;
        max-width: 800px;
        margin: 0 auto;
      }

      .menu-card {
        background-color: #1f2937;
        padding: 1rem;
        border-radius: 12px;
        border: 1px solid rgba(255, 255, 255, 0.08);
      }

      .menu-card-img {
        width: 100%;
        height: 180px;
        object-fit: cover;
        border-radius: 8px;
        margin-bottom: 0.75rem;
      }

      .menu-card-title {
        font-size: 1.05rem;
        margin-bottom: 0.25rem;
      }

      .menu-card-price {
        color: #fb923c;
        font-weight: 600;
      }

      /* Kontak */
      .contact {
        background-color: #161f30;
      }

      .contact-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        gap: 2rem;
        max-width: 1040px;
        margin: 0 auto;
      }

      .contact-card,
      .contact-form {
        background-color: #1f2937;
        padding: 1.5rem;
        border-radius: 12px;
        border: 1px solid rgba(255, 255, 255, 0.08);
      }

      .contact-map {
        width: 100%;
        height: 230px;
        border: 0;
        border-radius: 8px;
        margin-bottom: 1.25rem;
      }

      .contact-info {
        display: grid;
        gap: 0.85rem;
      }

      .contact-item {
        display: flex;
        align-items: flex-start;
        gap: 0.75rem;
        color: #e5e7eb;
        font-size: 0.92rem;
      }

      .contact-item i {
        color: #fb923c;
        flex-shrink: 0;
        margin-top: 2px;
      }

      .form-group {
        margin-bottom: 1rem;
      }

      .form-group label {
        display: block;
        font-size: 0.9rem;
        margin-bottom: 0.35rem;
        color: #e5e7eb;
      }

      .form-group input,
      .form-group textarea {
        width: 100%;
        padding: 0.75rem 0.9rem;
        border-radius: 8px;
        border: 1px solid #374151;
        background-color: #111827;
        color: #f9fafb;
        font-family: inherit;
        font-size: 0.95rem;
      }

      .form-group input:focus,
      .form-group textarea:focus {
        outline: none;
        border-color: #fb923c;
      }

      .form-status {
        margin-top: 0.75rem;
        font-size: 0.88rem;
        color: #fed7aa;
        min-height: 1.25rem;
      }

      /* Footer */
      .footer {
        background-color: #9d0d0d;
        text-align: center;
        padding: 1.75rem 5%;
        border-top: 1px solid rgba(255, 255, 255, 0.15);
      }

      .footer-links {
        display: flex;
        justify-content: center;
        flex-wrap: wrap;
        gap: 1.25rem;
        margin-bottom: 0.75rem;
      }

      .footer-links a {
        color: #ffffff;
        font-size: 0.9rem;
      }

      .footer p {
        color: #fee2e2;
        font-size: 0.85rem;
      }

      /* Responsive mobile menu */
      @media (max-width: 768px) {
        .navbar-nav {
          display: none;
          position: absolute;
          top: 100%;
          right: 0;
          background-color: #7f0a0a;
          flex-direction: column;
          width: 14rem;
          padding: 1rem;
        }

        .navbar-nav.active {
          display: flex;
        }
      }
    </style>
  </head>
  <body>
    <!-- Navbar Start -->
    <nav class="navbar">
      <a href="#home" class="navbar-logo">
        <img src="img/logotitiknol.jpeg" alt="Logo Titik Nol Coffee" />
        TITIK<span>NOL</span>COFFEE
      </a>

      <div class="navbar-nav" id="navbarNav">
        <a href="#home">Home</a>
        <a href="#about">Tentang Kami</a>
        <a href="#menu">Menu</a>
        <a href="#contact">Kontak</a>
      </div>

      <div class="navbar-extra">
        <a href="#menu" id="search-btn" aria-label="Cari Menu">
          <i data-feather="search"></i>
        </a>
        <a href="#contact" id="cart-btn" aria-label="Keranjang">
          <i data-feather="shopping-cart"></i>
        </a>
        <a href="#hamburger-menu" id="hamburger-menu" aria-label="Menu">
          <i data-feather="menu"></i>
        </a>
      </div>
    </nav>
    <!-- Navbar End -->

    <!-- Hero Section Start -->
    <section class="hero" id="home">
      <div class="content">
        <h1>𝗖𝗮𝗿𝗶 𝘁𝗶𝘁𝗶𝗸 <span>𝗻𝗼𝗹𝗺𝘂!</span></h1>
        <p>Temukan Energi Barumu</p>
        <a href="#menu" class="cta">Beli Sekarang</a>
      </div>
    </section>
    <!-- Hero Section End -->

    <!-- About Section Start -->
    <section id="about" class="about">
      <div class="section-header">
        <h2><span>Tentang</span> Kami</h2>
        <p>
          Ruang singgah hangat untuk menikmati karakter kopi Nusantara yang
          jujur dan konsisten.
        </p>
      </div>

      <div class="about-grid">
        <img
          src="img/header-bg.jpeg.jpg"
          alt="Proses penyeduhan kopi di Titik Nol"
          class="about-img"
        />

        <div class="about-content">
          <h3>Dari Titik Awal, Untuk Setiap Cerita</h3>
          <p>
            Titik Nol lahir dari kecintaan pada proses: memilih biji kopi
            berkualitas dari petani lokal, menjaga profil sangrai, dan
            menyeduhnya dengan takaran yang presisi.
          </p>
          <p>
            Baik untuk memulai pagi yang fokus maupun melepas penat sore hari,
            setiap cangkir dirancang agar terasa akrab dan berkesan.
          </p>
          <ul class="about-highlights">
            <li>
              <i data-feather="check-circle"></i> 100% biji kopi pilihan &amp;
              sangrai segar
            </li>
            <li>
              <i data-feather="check-circle"></i> Racikan signature &amp; manual
              brew terukur
            </li>
            <li>
              <i data-feather="check-circle"></i> Suasana nyaman untuk kerja
              maupun ngobrol
            </li>
          </ul>
        </div>
      </div>
    </section>
    <!-- About Section End -->

    <!-- Menu Section Start -->
    <section id="menu" class="menu">
      <div class="section-header">
        <h2><span>Menu</span> Kami</h2>
        <p>
          Pilihan racikan kopi spesial untuk menemani waktu santai maupun
          produktif Anda.
        </p>
      </div>

      <div class="row">
        <div class="menu-card">
          <img
            src="img/kopi.jpeg"
            alt="Es Kopi Susu Titik Nol"
            class="menu-card-img"
          />
          <h3 class="menu-card-title">- Es Kopi Susu Titik Nol -</h3>
          <p class="menu-card-price">IDR 7K</p>
        </div>
        <div class="menu-card">
          <img
            src="img/kopilate.jpeg"
            alt="Kopi Gula Aren"
            class="menu-card-img"
          />
          <h3 class="menu-card-title">- Kopi Gula Aren -</h3>
          <p class="menu-card-price">IDR 12K</p>
        </div>
      </div>
    </section>
    <!-- Menu Section End -->

    <!-- Contact Section Start -->
    <section id="contact" class="contact">
      <div class="section-header">
        <h2><span>Kontak</span> Kami</h2>
        <p>
          Punya pertanyaan, pesanan acara, atau ingin mampir langsung ke kedai?
          Hubungi kami.
        </p>
      </div>

      <div class="contact-grid">
        <div class="contact-card">
          <iframe
            class="contact-map"
            src="https://www.openstreetmap.org/export/embed.html?bbox=109.45%2C-7.65%2C109.55%2C-7.55&layer=mapnik"
            title="Peta lokasi Titik Nol"
            loading="lazy"
          ></iframe>

          <div class="contact-info">
            <div class="contact-item">
              <i data-feather="map-pin"></i>
              <span>
                Jl. Puring - Gombong, Kalibuntu, Mangli, Kec. Kuwarasan,
                Kabupaten Kebumen, Jawa Tengah 54366 (area perempatan Mangli /
                utara Masjid Addin).
              </span>
            </div>
            <div class="contact-item">
              <i data-feather="clock"></i>
              <span>Setiap hari: 07.00 – 21.00 WIB</span>
            </div>
            <div class="contact-item">
              <i data-feather="phone"></i>
              <span>+62 877-3289-4397</span>
            </div>
            <div class="contact-item">
              <i data-feather="mail"></i>
              <span>halo@titiknolkopi.id</span>
            </div>
          </div>
        </div>

        <form class="contact-form" id="contactForm">
          <div class="form-group">
            <label for="name">Nama</label>
            <input
              type="text"
              id="name"
              name="name"
              placeholder="Masukkan nama Anda"
              required
            />
          </div>

          <div class="form-group">
            <label for="email">Email atau No. WhatsApp</label>
            <input
              type="text"
              id="email"
              name="email"
              placeholder="contoh@email.com / 08xx"
              required
            />
          </div>

          <div class="form-group">
            <label for="message">Pesan</label>
            <textarea
              id="message"
              name="message"
              rows="4"
              placeholder="Tulis pesan atau pesanan Anda..."
              required
            ></textarea>
          </div>

          <button type="submit" class="cta">Kirim Pesan</button>
          <p
            class="form-status"
            id="formStatus"
            role="status"
            aria-live="polite"
          ></p>
        </form>
      </div>
    </section>
    <!-- Contact Section End -->

    <!-- Footer Start -->
    <footer class="footer">
      <div class="footer-links">
        <a href="#home">Home</a>
        <a href="#about">Tentang Kami</a>
        <a href="#menu">Menu</a>
        <a href="#contact">Kontak</a>
      </div>
      <p>&copy; 2026 TITIK NOL. Dibuat dengan secangkir kopi.</p>
    </footer>
    <!-- Footer End -->

    <script>
      feather.replace();

      const hamburgerMenu = document.querySelector("#hamburger-menu");
      const navbarNav = document.querySelector("#navbarNav");

      hamburgerMenu.addEventListener("click", function (e) {
        e.preventDefault();
        navbarNav.classList.toggle("active");
      });

      const contactForm = document.querySelector("#contactForm");
      const formStatus = document.querySelector("#formStatus");

      contactForm.addEventListener("submit", function (e) {
        e.preventDefault();
        const name = document.querySelector("#name").value.trim();
        formStatus.textContent = `Terima kasih, ${name}. Pesan Anda sudah tercatat (hubungkan ke backend/WhatsApp untuk pengiriman langsung).`;
        contactForm.reset();
      });
    </script>
  </body>
</html>
