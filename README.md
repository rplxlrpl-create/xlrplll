<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>XI RPL</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  /* ===========================================================
     PANDUAN EDIT CEPAT
     1. Foto latar belakang "XI RPL" -> id="hero", class="hero-bg" (ganti src img)
     2. Link Instagram / WA / Website lama / Pesan anonim -> id="links"
     3. Foto galeri -> id="gallery" (ganti src img, boleh tambah/kurang slide)
     4. Teks "Tentang" & sorotan/highlight -> id="about" & id="highlights"
     =========================================================== */
  :root{
    --bg:#17141f;
    --bg-soft:#1c1826;
    --card:#241f31;
    --card-hover:#2b2439;
    --line:#332c42;
    --text:#f5f1ea;
    --muted:#a79dc2;
    --dim:#6f6688;
    --coral:#ff7a5c;
    --teal:#3fd9c7;
    --coral-soft:rgba(255,122,92,.14);
    --teal-soft:rgba(63,217,199,.14);
    --display:'Space Grotesk', sans-serif;
    --body:'Inter', sans-serif;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  @media (prefers-reduced-motion: reduce){ html{scroll-behavior:auto;} *{animation-duration:.01ms !important; transition-duration:.01ms !important;} }
  body{
    background:var(--bg);
    color:var(--text);
    font-family:var(--body);
    line-height:1.6;
    overflow-x:hidden;
  }
  a{color:inherit; text-decoration:none;}
  img{display:block; max-width:100%;}
  ::selection{background:var(--coral); color:#17141f;}

  .wrap{max-width:640px; margin:0 auto; padding:0 22px;}

  /* ---------- hero ---------- */
  .hero{
    position:relative;
    padding:96px 22px 46px;
    overflow:hidden;
    min-height:420px;
    display:flex;
    flex-direction:column;
    justify-content:flex-end;
  }
  .hero-bg{
    position:absolute;
    inset:0;
    z-index:0;
  }
  .hero-bg img{
    width:100%;
    height:100%;
    object-fit:cover;
    object-position:center 30%;
    /* GANTI DI SINI: ganti src foto di HTML dengan foto bersama teman-temanmu */
  }
  .hero-overlay{
    position:absolute;
    inset:0;
    z-index:1;
    background:
      linear-gradient(to top, var(--bg) 0%, rgba(23,20,31,.75) 38%, rgba(23,20,31,.35) 62%, rgba(23,20,31,.55) 100%),
      linear-gradient(to right, rgba(23,20,31,.35), rgba(23,20,31,.1) 55%);
  }
  .blob{
    position:absolute;
    border-radius:50%;
    filter:blur(60px);
    opacity:.35;
    pointer-events:none;
    z-index:1;
  }
  .blob-1{ width:280px; height:280px; background:var(--coral); top:-120px; right:-80px; opacity:.25; }
  .blob-2{ width:220px; height:220px; background:var(--teal); bottom:-100px; left:-60px; opacity:.16; }

  .eyebrow{
    position:relative;
    z-index:2;
    font-family:var(--body);
    font-size:12.5px;
    font-weight:600;
    letter-spacing:.14em;
    text-transform:uppercase;
    color:var(--muted);
    display:flex; align-items:center; gap:8px;
  }
  .eyebrow .dot{ width:6px; height:6px; border-radius:50%; background:var(--coral); }

  .hero-title{
    position:relative;
    z-index:2;
    font-family:var(--display);
    text-shadow:0 2px 20px rgba(0,0,0,.35);
    font-weight:700;
    font-size:clamp(52px, 15vw, 84px);
    line-height:.95;
    letter-spacing:-.02em;
    margin:14px 0 16px;
  }
  .hero-title .hi{ color:var(--coral); }

  .hero-desc{
    position:relative;
    z-index:2;
    color:var(--muted);
    font-size:15.5px;
    max-width:46ch;
    margin-bottom:26px;
  }

  .pills{ position:relative; z-index:2; display:flex; gap:10px; flex-wrap:wrap; }
  .pill{
    display:flex; flex-direction:column;
    background:rgba(36,31,49,.65);
    backdrop-filter:blur(8px);
    -webkit-backdrop-filter:blur(8px);
    border:1px solid rgba(255,255,255,.1);
    border-radius:14px;
    padding:12px 16px;
    min-width:84px;
  }
  .pill b{ font-family:var(--display); font-size:22px; font-weight:700; }
  .pill span{ font-size:11px; color:var(--dim); margin-top:2px; }
  .pill.coral b{ color:var(--coral); }
  .pill.teal b{ color:var(--teal); }

  /* ---------- section heading ---------- */
  .sec{ padding:44px 22px; }
  .sec-head{ margin-bottom:22px; }
  .sec-label{
    font-size:12px; font-weight:600; letter-spacing:.12em; text-transform:uppercase;
    color:var(--dim); margin-bottom:6px;
  }
  .sec-title{
    font-family:var(--display);
    font-weight:600;
    font-size:26px;
  }

  /* ---------- reveal-on-scroll (per elemen, dengan jeda bertahap) ---------- */
  .reveal{
    --d:0;
    opacity:0;
    transform:translateY(28px) scale(.98);
    transition:opacity .65s cubic-bezier(.16,.8,.3,1), transform .65s cubic-bezier(.16,.8,.3,1);
    transition-delay:calc(var(--d) * 1ms);
    will-change:opacity, transform;
  }
  .reveal.in{ opacity:1; transform:translateY(0) scale(1); }

  /* ---------- quick links ---------- */
  .links-grid{
    display:grid;
    grid-template-columns:1.15fr 1fr;
    grid-template-rows:auto auto;
    gap:12px;
    max-width:640px;
    margin:0 auto;
  }
  .link-card{
    background:var(--card);
    border:1px solid var(--line);
    border-radius:20px;
    padding:20px;
    display:flex; flex-direction:column; justify-content:space-between;
    transition:transform .2s ease, background .2s ease, border-color .2s ease;
  }
  .link-card:hover{ transform:translateY(-3px); background:var(--card-hover); border-color:var(--coral); }
  .link-card.big{ grid-row:span 2; min-height:230px; }
  .link-card.small{ min-height:104px; }

  .link-icon-wrap{
    width:42px; height:42px; border-radius:12px;
    display:flex; align-items:center; justify-content:center;
    background:var(--coral-soft);
    color:var(--coral);
  }
  .link-icon-wrap.teal{ background:var(--teal-soft); color:var(--teal); }
  .link-icon-wrap svg{ width:21px; height:21px; }

  .link-top{ display:flex; justify-content:space-between; align-items:flex-start; }
  .link-arrow{ color:var(--dim); font-size:16px; transition:transform .2s ease, color .2s ease; }
  .link-card:hover .link-arrow{ transform:translateX(3px); color:var(--coral); }
  .link-name{ font-family:var(--display); font-weight:600; font-size:17px; margin-top:16px; }
  .link-sub{ font-size:12.5px; color:var(--dim); margin-top:3px; }

  /* ---------- about ---------- */
  .about-card{
    background:var(--card);
    border:1px solid var(--line);
    border-radius:20px;
    padding:24px;
  }
  .about-card p{ color:var(--muted); font-size:15px; }
  .about-card p + p{ margin-top:12px; }
  .about-card b{ color:var(--text); }

  /* ---------- highlights ---------- */
  .hl-list{ display:flex; flex-direction:column; gap:10px; }
  .hl-item{
    display:flex; align-items:center; gap:14px;
    background:var(--card);
    border:1px solid var(--line);
    border-radius:16px;
    padding:14px 16px;
  }
  .hl-badge{
    width:38px; height:38px; border-radius:10px;
    background:var(--teal-soft); color:var(--teal);
    display:flex; align-items:center; justify-content:center;
    font-family:var(--display); font-weight:700; font-size:14px;
    flex-shrink:0;
  }
  .hl-item:nth-child(even) .hl-badge{ background:var(--coral-soft); color:var(--coral); }
  .hl-text b{ display:block; font-size:14.5px; font-weight:600; }
  .hl-text span{ font-size:12px; color:var(--dim); }

  /* ---------- gallery peek carousel ---------- */
  .gallery-scroll{
    display:flex;
    gap:14px;
    overflow-x:auto;
    scroll-snap-type:x mandatory;
    padding:6px 22px 18px calc((100vw - min(640px,100vw - 44px) - 14px) / 2 + 22px);
    margin:0 -22px;
    scrollbar-width:none;
  }
  .gallery-scroll::-webkit-scrollbar{ display:none; }
  .g-slide{
    flex:0 0 auto;
    width:min(78vw, 300px);
    aspect-ratio:4/5;
    border-radius:22px;
    overflow:hidden;
    scroll-snap-align:center;
    position:relative;
    border:1px solid var(--line);
    background:var(--card);
  }
  .g-slide img{ width:100%; height:100%; object-fit:cover; }
  .g-caption{
    position:absolute; left:0; right:0; bottom:0;
    padding:16px 14px 14px;
    font-size:12.5px; color:#fff;
    background:linear-gradient(to top, rgba(0,0,0,.7), transparent);
  }
  .g-dots{ display:flex; justify-content:center; gap:6px; margin-top:6px; }
  .g-dot{ width:6px; height:6px; border-radius:50%; background:var(--line); transition:background .2s ease, transform .2s ease; }
  .g-dot.active{ background:var(--coral); transform:scale(1.3); }

  /* ---------- footer ---------- */
  footer{ padding:50px 22px 64px; max-width:640px; margin:0 auto; }
  .footer-title{ font-family:var(--display); font-weight:600; font-size:19px; margin-bottom:14px; }
  .foot-links{ display:flex; flex-wrap:wrap; gap:10px; }
  .foot-chip{
    font-size:13px; padding:9px 14px; border-radius:100px;
    background:var(--card); border:1px solid var(--line); color:var(--muted);
    transition:border-color .2s ease, color .2s ease;
  }
  .foot-chip:hover{ border-color:var(--coral); color:var(--text); }
  .foot-note{ margin-top:26px; font-size:12px; color:var(--dim); }

  /* ---------- struktur kelas (org chart) ---------- */
  .org{ display:flex; flex-direction:column; align-items:center; padding:6px 0 2px; }
  .org-node-solo{ display:flex; flex-direction:column; align-items:center; gap:8px; }
  .org-stem{ width:2px; height:22px; background:var(--line); flex-shrink:0; }
  .org-branch{ position:relative; display:flex; width:100%; }
  .org-branch::before{
    content:''; position:absolute; top:0; left:25%; right:25%; height:2px; background:var(--line);
  }
  .org-branch .org-dot{
    position:absolute; top:-4px; width:9px; height:9px; border-radius:50%;
    background:var(--coral); border:2px solid var(--bg); z-index:2;
  }
  .org-branch.teal .org-dot{ background:var(--teal); }
  .org-branch .org-dot.l{ left:25%; transform:translateX(-50%); }
  .org-branch .org-dot.r{ left:75%; transform:translateX(-50%); }
  .org-col{
    flex:1; display:flex; flex-direction:column; align-items:center; gap:7px;
    padding-top:22px; position:relative;
  }
  .org-col::before{
    content:''; width:2px; height:22px; background:var(--line);
    position:absolute; top:0; left:50%; transform:translateX(-50%);
  }
  .org-role{
    font-size:10.5px; color:var(--dim); font-weight:700;
    letter-spacing:.06em; text-transform:uppercase;
  }
  .org-pill{
    background:var(--card); border:1px solid var(--line);
    padding:9px 16px; border-radius:100px;
    font-family:var(--display); font-weight:600; font-size:13.5px;
    white-space:nowrap;
  }

  /* ---------- jadwal & piket (tab interaktif) ---------- */
  .toggle-group{
    display:flex; gap:8px; background:var(--card); border:1px solid var(--line);
    border-radius:100px; padding:5px; margin-bottom:18px;
  }
  .toggle-btn{
    flex:1; border:none; background:transparent; color:var(--muted);
    font-family:var(--display); font-weight:600; font-size:13.5px;
    padding:10px 14px; border-radius:100px; cursor:pointer;
    transition:background .2s ease, color .2s ease;
  }
  .toggle-btn.active{ background:var(--coral); color:#17141f; }

  .view-panel{ display:none; }
  .view-panel.active{ display:block; }

  .day-chips{
    display:flex; gap:8px; overflow-x:auto; padding-bottom:4px; margin-bottom:16px;
    scrollbar-width:none;
  }
  .day-chips::-webkit-scrollbar{ display:none; }
  .day-chip{
    flex-shrink:0; border:1px solid var(--line); background:var(--card); color:var(--muted);
    font-family:var(--body); font-weight:600; font-size:12.5px;
    padding:8px 15px; border-radius:100px; cursor:pointer;
    transition:border-color .2s ease, color .2s ease, background .2s ease;
  }
  .day-chip.active{ border-color:var(--teal); color:var(--text); background:var(--teal-soft); }

  .day-content{ display:none; }
  .day-content.active{ display:block; }

  .jadwal-card{
    background:var(--card); border:1px solid var(--line); border-radius:20px; padding:6px 20px;
  }
  .jadwal-row{
    display:flex; justify-content:space-between; align-items:center;
    padding:13px 0; border-bottom:1px solid var(--line); gap:10px;
  }
  .jadwal-row:last-child{ border-bottom:none; }
  .jadwal-row .mapel{ font-size:14px; font-weight:600; }
  .jadwal-row .mapel.istirahat{ color:var(--dim); font-weight:500; font-style:italic; }
  .jadwal-row .waktu{ color:var(--dim); font-family:var(--display); font-size:12px; white-space:nowrap; }

  .piket-card{
    background:var(--card); border:1px solid var(--line); border-radius:20px; padding:20px;
    display:flex; align-items:center; gap:14px;
  }
  .piket-icon{
    width:40px; height:40px; border-radius:12px; flex-shrink:0;
    background:var(--coral-soft); color:var(--coral);
    display:flex; align-items:center; justify-content:center;
  }
  .piket-icon svg{ width:20px; height:20px; }
  .piket-names{ display:flex; flex-wrap:wrap; gap:8px; margin-top:6px; }
  .piket-chip{
    font-size:12.5px; font-weight:600; padding:6px 12px; border-radius:100px;
    background:var(--teal-soft); color:var(--teal);
  }
  .piket-label{ font-size:11px; color:var(--dim); text-transform:uppercase; letter-spacing:.05em; font-weight:700; }

  /* ---------- music player (muncul saat scroll) ---------- */
  .music-player{
    position:fixed;
    left:16px; right:16px;
    bottom:16px;
    max-width:596px;
    margin:0 auto;
    background:rgba(36,31,49,.88);
    backdrop-filter:blur(14px);
    -webkit-backdrop-filter:blur(14px);
    border:1px solid var(--line);
    border-radius:22px;
    padding:14px 16px 12px;
    box-shadow:0 16px 36px rgba(0,0,0,.4);
    z-index:80;
    transform:translateY(160%);
    opacity:0;
    transition:transform .5s cubic-bezier(.16,.8,.3,1), opacity .5s ease;
  }
  .music-player.show{ transform:translateY(0); opacity:1; }

  .mp-top{ display:flex; align-items:center; gap:12px; }
  .mp-icon{
    width:38px; height:38px; border-radius:11px; flex-shrink:0;
    background:var(--coral-soft); color:var(--coral);
    display:flex; align-items:center; justify-content:center;
    transition:background .3s ease, color .3s ease;
  }
  .mp-icon svg{ width:18px; height:18px; }
  .music-player.playing .mp-icon{ background:var(--teal-soft); color:var(--teal); }

  .mp-info{ flex:1; min-width:0; }
  .mp-title{ font-family:var(--display); font-weight:600; font-size:14px; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
  .mp-artist{ font-size:11.5px; color:var(--dim); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; margin-top:1px; }

  .mp-play{
    width:36px; height:36px; border-radius:50%; flex-shrink:0;
    background:var(--coral); color:#17141f; border:none; cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    transition:transform .15s ease;
  }
  .mp-play:active{ transform:scale(.92); }
  .mp-play svg{ width:16px; height:16px; }

  .mp-wave{
    display:flex; align-items:center; justify-content:center;
    gap:2.5px; height:30px; margin:10px 0 6px;
  }
  .mp-wave span{
    display:block; width:2.5px; border-radius:2px;
    background:var(--teal);
    height:6px;
    opacity:.55;
    transition:opacity .3s ease;
  }
  .music-player.playing .mp-wave span{
    opacity:1;
    animation:mp-bounce .9s ease-in-out infinite;
  }

  @keyframes mp-bounce{
    0%, 100%{ height:6px; }
    50%{ height:var(--h, 22px); }
  }

  .mp-progress{ display:flex; align-items:center; gap:9px; }
  .mp-time{ font-family:var(--display); font-size:10.5px; color:var(--dim); width:30px; flex-shrink:0; }
  .mp-time.right{ text-align:right; }

  .mp-seek{
    -webkit-appearance:none; appearance:none;
    flex:1; height:3px; border-radius:3px;
    background:var(--line);
    outline:none; cursor:pointer;
  }
  .mp-seek::-webkit-slider-thumb{
    -webkit-appearance:none; appearance:none;
    width:12px; height:12px; border-radius:50%;
    background:var(--coral); cursor:pointer;
    box-shadow:0 0 0 3px rgba(255,122,92,.2);
  }
  .mp-seek::-moz-range-thumb{
    width:12px; height:12px; border-radius:50%; border:none;
    background:var(--coral); cursor:pointer;
    box-shadow:0 0 0 3px rgba(255,122,92,.2);
  }

  /* kasih jarak bawah biar footer nggak ketutup player */
  footer{ padding-bottom:110px; }
</style>
</head>
<body>

  <!-- ============ HERO ============ -->
  <header class="hero">
    <div class="hero-bg">
      <!-- GANTI DI SINI: ganti src di bawah ini dengan foto bersama teman-temanmu -->
      <img src="foto1.png" alt="codingan website kelas xl rpl v2">
    </div>
    <div class="hero-overlay"></div>
    <div class="blob blob-1"></div>
    <div class="blob blob-2"></div>
    <div class="eyebrow"><span class="dot"></span>SMK N 1 KAMAL · Rekayasa Perangkat Lunak</div>
    <h1 class="hero-title">XI<br><span class="hi">RPL</span></h1>
    <p class="hero-desc">Satu kelas, satu tim. Tempat kami belajar membangun sesuatu dari nol — baris demi baris.</p>
    <div class="pills">
      <div class="pill coral"><b>23</b><span>siswa</span></div>
      <div class="pill teal"><b>6</b><span>bahasa kode</span></div>
      <div class="pill coral"><b>12</b><span>proyek</span></div>
    </div>
  </header>

  <!-- ============ QUICK LINKS ============ -->
  <section class="sec" id="links">
    <div class="wrap">
      <div class="sec-head reveal" style="--d:0">
        <div class="sec-label">akses cepat</div>
        <div class="sec-title">Tautan Kelas</div>
      </div>
<div class="links-grid">
  <a class="link-card big reveal" style="--d:60" href="https://www.instagram.com/xl_rpll?igsh=ZGFqZjlmbzQzeXU=" target="_blank" rel="noopener">
    <div class="link-top">
      <div class="link-icon-wrap">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1"/></svg>
      </div>
      <span class="link-arrow">↗</span>
    </div>
    <div>
      <div class="link-name">Instagram Kelas</div>
      <div class="link-sub">Lihat keseharian kami</div>
    </div>
  </a>

  <a class="link-card small reveal" style="--d:140" href="https://www.tiktok.com/@user359139745?_r=1&_t=ZS-98Ucipx6goi" target="_blank" rel="noopener">
    <div class="link-top">
      <div class="link-icon-wrap teal">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M9 12a3 3 0 106 0V4a4 4 0 004 4"/></svg>
      </div>
      <span class="link-arrow">↗</span>
    </div>
    <div>
      <div class="link-name">TikTok</div>
    </div>
  </a>

  <a class="link-card small reveal" style="--d:220" href="https://www.tiktok.com/@user359139745?_r=1&_t=ZS-98Ucipx6goi" target="_blank" rel="noopener">
    <div class="link-top">
      <div class="link-icon-wrap">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M22 2 11 13"/><path d="M22 2 15 22l-4-9-9-4 20-7z"/></svg>
      </div>
      <span class="link-arrow">↗</span>
    </div>
    <div>
      <div class="link-name">Pesan Anonim</div>
    </div>
  </a>
</div>
    </div>
  </section>

  <!-- ============ ABOUT ============ -->
  <section class="sec" id="about">
    <div class="wrap">
      <div class="sec-head reveal" style="--d:0">
        <div class="sec-label">profil</div>
        <div class="sec-title">Tentang Kami</div>
      </div>
      <div class="about-card reveal" style="--d:80">
        <p><b>XI RPL</b> adalah kelas jurusan Rekayasa Perangkat Lunak. Kami belajar merancang, membangun, dan merawat aplikasi — dari tampilan yang dilihat pengguna sampai logika yang bekerja di baliknya.</p>
        <p>Wali kelas Ibu lastri: <b>Nama Wali Kelas IBU lastri</b>.</p>
      </div>
    </div>
  </section>

  <!-- ============ STRUKTUR KELAS ============ -->
  <section class="sec" id="struktur">
    <div class="wrap">
      <div class="sec-head reveal" style="--d:0">
        <div class="sec-label">or
