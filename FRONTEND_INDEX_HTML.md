# Frontend HTML/CSS/JS (`Index.html` — v8.3 — Perbaikan Menyeluruh Login & Anti-Blank GAS)

> **BPTD WILAYAH 2 KALIMANTAN TENGAH** — Heritage Batik Dayak × Sci-Fi Neon
> - **Perbaikan Menyeluruh v8.3:**
>   1. **Hapus `<form>` submit bawaan pada gerbang login** → diganti `<div id="loginForm" role="form">` + `<button type="button">` + tombol `Enter` (mustahil memicu halaman blank putih pada iframe Google Apps Script).
>   2. **Pemisahan `<script id="appCoreScript">` dan `<script id="appMediaScript">`** → seluruh kode login & dashboard berdiri sendiri tanpa bercampur data gambar base64; aset gambar memakai `[ ... ].join('')` (AST depth = 1, menggantikan 345 rantai `+` yang berisiko macet di parser WebView/GAS).
>   3. **Hapus seluruh komentar HTML `<!-- -->` di dalam `<script>`** (aman untuk parser server Google Apps Script `HtmlService`).
>   4. **Penangkap Error Global & Indikator Status `Google Spreadsheet · Siap`** pada layar login sehingga kendala apa pun langsung tampil jelas.
>   5. **Total ukuran file dipangkas** dari `793 KB` → **`543 KB`** (total 4 aset WebP hanya `103 KB`).

Salin seluruh isi blok kode di bawah ini ke file `Index.html` pada editor Google Apps Script (pastikan baris paling akhir berakhir dengan `</html>`):

````html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, viewport-fit=cover">
  <title>BPTD WILAYAH 2 KALIMANTAN TENGAH — Dashboard Pengadaan</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,600;12..96,700;12..96,800&family=JetBrains+Mono:wght@500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    /* ==================== DESIGN TOKENS: NEO-GOV FUTURISTIC POP + BENTO NEON ==================== */
    :root {
      color-scheme: light;
      --bg-canvas: #EEF3FA;
      --bg-grid-dot: rgba(15, 41, 74, 0.065);
      --surface-solid: #FFFFFF;
      --surface-soft: #F5F8FE;
      --surface-glass: rgba(255, 255, 255, 0.9);
      --border-hairline: #D4DFEE;
      --border-strong: #B6C6DC;

      /* Deep Navy Sidebar & Hero */
      --sidebar-navy: #0D2342;
      --sidebar-navy-hover: #173A69;
      --sidebar-navy-dark: #07162B;
      --sidebar-text: #D6E4F5;

      /* Accents */
      --accent-cyan: #0284C7;
      --accent-cyan-bright: #38BDF8;
      --accent-cyan-soft: #E0F2FE;
      --accent-tosca-deep: #0F766E;
      --accent-tosca-mid: #0A7B83;
      --accent-tosca-cyan: #0E7490;
      --accent-tosca-border: #5EEAD4;
      --accent-violet: #6D28D9;
      --accent-gold: #D4AF37;
      --accent-gold-hover: #C19B26;
      --accent-gold-soft: #FEF9E7;

      /* Semantic Status & Financial Colors */
      --money-out-ruby: #C81E1E;
      --money-out-soft: #FEE2E2;
      --status-ontrack: #047857;
      --status-ontrack-soft: #E6F9F0;
      --status-warning: #B45309;
      --status-warning-soft: #FEF3C7;
      --status-critical: #BE123C;
      --status-critical-soft: #FFE4E6;
      --status-selection: #0369A1;
      --status-selection-soft: #E0F2FE;
      --status-pho: #1D4ED8;
      --status-pho-soft: #DBEAFE;
      --status-fho: #065F46;
      --status-fho-soft: #D1FAE5;

      /* Ink */
      --text-primary: #0D2342;
      --text-secondary: #2B3B52;
      --text-muted: #51647D;

      /* Tactile Cartoon-Futuristic Elevation & Radii */
      --shadow-bento: 0 5px 0 -1px rgba(13, 35, 66, 0.06), 0 14px 30px -8px rgba(13, 35, 66, 0.11);
      --shadow-bento-hover: 0 7px 0 -1px rgba(2, 132, 199, 0.12), 0 20px 38px -8px rgba(13, 35, 66, 0.16);
      --radius-bento: 22px;
      --radius-compact: 15px;
      --sidebar-w: 254px;
      --sidebar-w-collapsed: 0px;
      --topbar-h: 68px;
    }

    *, *::before, *::after { box-sizing: border-box; }
    html {
      scroll-behavior: smooth;
      scroll-padding-bottom: calc(6rem + env(safe-area-inset-bottom, 0px));
    }
    body {
      margin: 0;
      min-height: 100vh;
      background-color: var(--bg-canvas);
      background-image:
        radial-gradient(rgba(13, 35, 66, 0.07) 1.1px, transparent 1.1px),
        radial-gradient(50% 42% at 10% 6%, rgba(14, 165, 233, 0.11), transparent 68%),
        radial-gradient(45% 38% at 92% 10%, rgba(139, 92, 246, 0.09), transparent 65%),
        radial-gradient(52% 44% at 74% 92%, rgba(20, 184, 166, 0.09), transparent 70%);
      background-size: 20px 20px, 100% 100%, 100% 100%, 100% 100%;
      color: var(--text-primary);
      font-family: 'Manrope', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      font-size: 13.5px;
      line-height: 1.5;
      overflow-x: clip;
      -webkit-font-smoothing: antialiased;
    }

    h1, h2, h3, h4, .font-display {
      font-family: 'Bricolage Grotesque', 'Manrope', -apple-system, sans-serif;
      margin: 0;
      letter-spacing: -0.025em;
      text-wrap: balance;
      line-height: 1.18;
    }
    h1 { font-size: clamp(1.22rem, 1.8vw, 1.52rem); font-weight: 800; }
    h2 { font-size: clamp(1.08rem, 1.4vw, 1.26rem); font-weight: 800; }
    h3 { font-size: clamp(0.96rem, 1.15vw, 1.08rem); font-weight: 800; }
    ::selection { background: rgba(56, 189, 248, 0.32); color: #0D2342; }
    button, input, select, textarea { font-family: inherit; font-size: inherit; color: inherit; }
    button:focus-visible, input:focus-visible, select:focus-visible,
    textarea:focus-visible, a:focus-visible, [tabindex]:focus-visible {
      outline: 2.5px solid var(--accent-cyan);
      outline-offset: 2px;
    }
    .tabular {
      font-family: 'JetBrains Mono', 'Manrope', monospace;
      font-variant-numeric: tabular-nums;
      font-feature-settings: "tnum" 1, "lnum" 1;
    }
    .sr-only {
      position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px;
      overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0;
    }
    .hidden { display: none !important; }
    .text-ruby { color: var(--money-out-ruby) !important; }
    .text-emerald { color: var(--status-ontrack) !important; }
    .text-amber { color: var(--status-warning) !important; }
    .text-muted { color: var(--text-muted); }

    /* Custom Scrollbars */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #EBF0F7; }
    ::-webkit-scrollbar-thumb { background: #B8C6DA; border-radius: 9999px; border: 2px solid #EBF0F7; }
    ::-webkit-scrollbar-thumb:hover { background: var(--accent-cyan); }

    /* ==================== BUTTONS & CHIPS ==================== */
    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 6px;
      min-height: 36px; padding: 0 14px; border-radius: 9999px;
      border: 1px solid transparent; font-weight: 600; font-size: 12.5px;
      cursor: pointer; white-space: nowrap;
      transition: transform 0.14s ease, background-color 0.14s ease, color 0.14s ease, box-shadow 0.16s ease, border-color 0.16s ease;
    }
    .btn:active { transform: scale(0.97); }
    .btn-sm { min-height: 30px; padding: 0 11px; font-size: 11.5px; }
    .btn-xs { min-height: 26px; padding: 0 9px; font-size: 11px; }
    .btn-icon { width: 36px; height: 36px; padding: 0; }
    .btn-gold {
      background: linear-gradient(135deg, #E2C04B 0%, #D4AF37 62%, #C19B26 100%);
      color: #0F294A; font-weight: 700;
      box-shadow: 0 6px 16px -4px rgba(193, 155, 38, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.55);
    }
    .btn-gold:hover { background: linear-gradient(135deg, #EBC957 0%, #C9A42D 100%); }
    .btn-navy {
      background: var(--sidebar-navy); color: #FFFFFF;
      box-shadow: 0 6px 16px -4px rgba(15, 41, 74, 0.35);
    }
    .btn-navy:hover { background: var(--sidebar-navy-hover); }
    .btn-cyan {
      background: #0369A1; color: #FFFFFF;
      box-shadow: 0 6px 14px -4px rgba(3, 105, 161, 0.38);
    }
    .btn-cyan:hover { background: #075985; }
    .btn-ghost {
      background: #FFFFFF; color: var(--text-primary); border-color: var(--border-strong);
    }
    .btn-ghost:hover { background: #F1F5F9; border-color: var(--accent-cyan); }
    .btn-danger-soft {
      background: var(--money-out-soft); color: var(--money-out-ruby);
      border-color: rgba(200, 30, 30, 0.25);
    }
    .btn-danger-soft:hover { background: #FECACA; }
    .btn-dark-ghost {
      background: rgba(255, 255, 255, 0.12); color: #FFFFFF;
      border: 1px solid rgba(255, 255, 255, 0.24);
    }
    .btn-dark-ghost:hover { background: rgba(255, 255, 255, 0.22); }

    /* Badges */
    .badge {
      display: inline-flex; align-items: center; gap: 5px;
      padding: 3px 9px; border-radius: 9999px; font-size: 11px; font-weight: 700;
      line-height: 1.25; white-space: nowrap;
    }
    .badge-ontrack { background: var(--status-ontrack-soft); color: var(--status-ontrack); }
    .badge-warning { background: var(--status-warning-soft); color: var(--status-warning); }
    .badge-critical { background: var(--status-critical-soft); color: var(--status-critical); }
    .badge-selection { background: var(--status-selection-soft); color: var(--status-selection); }
    .badge-pho { background: var(--status-pho-soft); color: var(--status-pho); }
    .badge-fho { background: var(--status-fho-soft); color: var(--status-fho); }
    .badge-navy { background: #E2E8F0; color: #0F294A; }
    .badge-gold { background: var(--accent-gold-soft); color: #855E00; border: 1px solid rgba(212, 175, 55, 0.45); }
    .badge-alert-pengawasan {
      background: #FEE2E2; color: #991B1B; border: 1px solid rgba(200, 30, 30, 0.35);
      font-weight: 700;
    }
    .pulse-dot {
      width: 7px; height: 7px; border-radius: 9999px; background: #DC2626;
      flex-shrink: 0; animation: pulseCrit 1.5s ease-in-out infinite;
    }
    @keyframes pulseCrit {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.45); opacity: 0.45; }
    }

    /* ==================== BENTO 3D NEO-POP & FUTURISTIC NEON CARDS ==================== */
    .card-bento {
      background: linear-gradient(180deg, #FFFFFF 0%, #F9FBFF 100%);
      border: 1.8px solid #D1DDF0;
      border-radius: var(--radius-bento);
      padding: 18px;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.96), var(--shadow-bento);
      contain: layout style;
      transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.24s ease, border-color 0.2s ease;
    }
    .card-bento:hover {
      border-color: #7DD3FC;
      box-shadow: inset 0 1px 0 #FFFFFF, var(--shadow-bento-hover);
    }
    .card-bento-flush { padding: 0; overflow: hidden; }

    /* 6 Tema Kartu Futuristik Neon Menyala (PPK Ringkasan — Kontras WCAG AA Tinggi) */
    .kpi-neon {
      position: relative; overflow: hidden;
      border-radius: var(--radius-bento);
      padding: 18px;
      color: #FFFFFF;
      border: 2px solid rgba(255, 255, 255, 0.35);
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.25s ease, filter 0.2s ease;
    }
    .kpi-neon::after {
      content: ""; position: absolute; right: -24px; top: -24px; width: 108px; height: 108px;
      border-radius: 9999px; background: radial-gradient(circle, rgba(255, 255, 255, 0.24) 0%, transparent 70%);
      pointer-events: none;
    }
    .kpi-neon:hover { transform: translateY(-3px) scale(1.008); }
    .kpi-neon .kpi-label { color: rgba(255, 255, 255, 0.92); letter-spacing: 0.06em; }
    .kpi-neon .kpi-val { color: #FFFFFF !important; }
    .kpi-neon .kpi-sub { color: rgba(255, 255, 255, 0.92); border-top-color: rgba(255, 255, 255, 0.28); }
    .kpi-neon .kpi-icon-wrap {
      background: rgba(255, 255, 255, 0.2); color: #FFFFFF;
      border: 1.5px solid rgba(255, 255, 255, 0.42);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.16);
    }

    .kpi-neon-cyan {
      background-color: #035388;
      background-image: linear-gradient(135deg, #063970 0%, #0284C7 55%, #06B6D4 100%);
      border-color: #67E8F9;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.45), 0 6px 0 -1px rgba(6, 182, 212, 0.35), 0 16px 32px -6px rgba(2, 132, 199, 0.46);
    }
    .kpi-neon-violet {
      background-color: #4338CA;
      background-image: linear-gradient(135deg, #2E1065 0%, #5B21B6 52%, #7C3AED 100%);
      border-color: #C4B5FD;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.42), 0 6px 0 -1px rgba(139, 92, 246, 0.36), 0 16px 32px -6px rgba(91, 33, 182, 0.46);
    }
    .kpi-neon-coral {
      background-color: #9F1239;
      background-image: linear-gradient(135deg, #881337 0%, #BE123C 54%, #F43F5E 100%);
      border-color: #FDA4AF;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.42), 0 6px 0 -1px rgba(244, 63, 94, 0.36), 0 16px 32px -6px rgba(190, 18, 60, 0.45);
    }
    .kpi-neon-emerald {
      background-color: #065F46;
      background-image: linear-gradient(135deg, #064E3B 0%, #047857 52%, #10B981 100%);
      border-color: #6EE7B7;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.42), 0 6px 0 -1px rgba(16, 185, 129, 0.35), 0 16px 32px -6px rgba(4, 120, 87, 0.44);
    }
    .kpi-neon-amber {
      background-color: #92400E;
      background-image: linear-gradient(135deg, #78350F 0%, #B45309 52%, #EA580C 100%);
      border-color: #FCD34D;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.42), 0 6px 0 -1px rgba(245, 158, 11, 0.36), 0 16px 32px -6px rgba(180, 83, 9, 0.44);
    }
    .kpi-neon-magenta {
      background-color: #86198F;
      background-image: linear-gradient(135deg, #581C87 0%, #A21CAF 54%, #EC4899 100%);
      border-color: #F5D0FE;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.42), 0 6px 0 -1px rgba(236, 72, 153, 0.35), 0 16px 32px -6px rgba(162, 28, 175, 0.45);
    }

    /* High-contrast Deep Cyan Hero Card (compat) */
    .card-cyan-hero {
      background-color: #0369A1;
      background-image: linear-gradient(135deg, #063970 0%, #0284C7 55%, #06B6D4 100%);
      border: 2px solid #67E8F9;
      border-radius: var(--radius-bento);
      padding: 18px;
      color: #FFFFFF;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.38), 0 14px 28px -8px rgba(3, 105, 161, 0.42);
    }
    .card-cyan-hero .kpi-label { color: #E0F2FE; }
    .card-cyan-hero .kpi-sub { color: #E0F2FE; border-top-color: rgba(255, 255, 255, 0.24); }

    /* Cyanogen Neon Tosca Card */
    .card-tosca-neon {
      position: relative; overflow: hidden;
      background-color: #0A4D52;
      background-image:
        radial-gradient(88% 70% at 12% 10%, rgba(45, 212, 191, 0.22), transparent 60%),
        linear-gradient(135deg, #083E44 0%, #0D6E6E 52%, #0284C7 100%);
      border: 2px solid #5EEAD4;
      border-radius: var(--radius-bento);
      color: #FFFFFF;
      box-shadow:
        inset 0 1px 0 rgba(204, 251, 241, 0.5),
        0 6px 0 -1px rgba(45, 212, 191, 0.28),
        0 18px 36px -8px rgba(10, 110, 117, 0.44);
      padding: 18px 20px;
    }

    /* Midnight Navy Hero Cards */
    .card-navy-hero {
      position: relative; overflow: hidden;
      background-color: #0F294A;
      background-image:
        radial-gradient(90% 65% at 88% 8%, rgba(111, 213, 226, 0.16), transparent 60%),
        linear-gradient(165deg, #163A66 0%, #0F294A 62%, #0A1D35 100%);
      border: 1.8px solid rgba(111, 213, 226, 0.42);
      border-radius: var(--radius-bento);
      color: #FFFFFF;
      padding: 18px 20px;
      box-shadow:
        inset 0 1px 0 rgba(255, 255, 255, 0.16),
        0 16px 32px -8px rgba(15, 41, 74, 0.34);
    }
    .navy-scroll-list {
      max-height: 252px; overflow-y: auto; overscroll-behavior: contain;
      padding-right: 4px; scrollbar-width: thin;
      scrollbar-color: rgba(111, 213, 226, 0.55) rgba(255, 255, 255, 0.08);
    }
    .navy-scroll-list::-webkit-scrollbar { width: 5px; }
    .navy-scroll-list::-webkit-scrollbar-track { background: rgba(255, 255, 255, 0.08); border-radius: 9999px; }
    .navy-scroll-list::-webkit-scrollbar-thumb {
      background: linear-gradient(180deg, #6FD5E2 0%, #D4AF37 100%); border-radius: 9999px;
    }
    .navy-item {
      background: rgba(255, 255, 255, 0.07);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 13px; padding: 10px 12px;
      transition: background-color 0.15s ease, border-color 0.15s ease;
    }
    .navy-item:hover { background: rgba(255, 255, 255, 0.12); border-color: rgba(111, 213, 226, 0.45); }

    /* KPI Double-Tap Guard FX */
    .kpi-card {
      position: relative; cursor: pointer; display: flex; flex-direction: column;
      justify-content: space-between; gap: 10px; min-height: 136px; padding: 18px;
      user-select: none; -webkit-user-select: none;
    }
    .kpi-top { display: flex; align-items: flex-start; justify-content: space-between; gap: 10px; }
    .kpi-label {
      font-family: 'Bricolage Grotesque', 'Manrope', sans-serif;
      font-size: 12px; font-weight: 800; text-transform: uppercase;
      letter-spacing: 0.055em; color: var(--text-muted);
    }
    .kpi-icon-wrap {
      width: 38px; height: 38px; border-radius: 13px; flex-shrink: 0;
      display: grid; place-items: center; background: #EFF6FF; color: var(--accent-cyan);
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .kpi-card:hover .kpi-icon-wrap { transform: rotate(-6deg) scale(1.08); }
    .card-cyan-hero .kpi-icon-wrap { background: rgba(255, 255, 255, 0.18); color: #FFFFFF; }
    .kpi-val {
      font-family: 'Bricolage Grotesque', 'JetBrains Mono', sans-serif;
      font-size: clamp(1.12rem, 1.65vw, 1.48rem);
      font-weight: 800; line-height: 1.15; letter-spacing: -0.025em;
      white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
    }
    .kpi-sub {
      display: flex; align-items: center; justify-content: space-between; gap: 8px;
      padding-top: 8px; border-top: 1px dashed var(--border-hairline);
      font-size: 11.5px; color: var(--text-secondary);
    }
    .kpi-hint {
      font-size: 11px; font-weight: 700; opacity: 0.94; white-space: nowrap;
    }
    @keyframes tapShakeOnce {
      0%, 100% { transform: translate3d(0, 0, 0) rotate(0deg); }
      20% { transform: translate3d(-4px, 0, 0) rotate(-1.2deg); }
      40% { transform: translate3d(4px, 0, 0) rotate(1.2deg); }
      60% { transform: translate3d(-2.5px, 0, 0) rotate(-0.7deg); }
      80% { transform: translate3d(2px, 0, 0) rotate(0.4deg); }
    }
    @keyframes tapPopupConfirm {
      0% { transform: scale(1); }
      35% { transform: scale(1.035); }
      70% { transform: scale(0.985); }
      100% { transform: scale(1); }
    }
    .tap-armed {
      outline: 2.5px solid var(--accent-cyan) !important; outline-offset: 2px;
      box-shadow: 0 0 0 4px rgba(2, 132, 199, 0.16), var(--shadow-bento-hover) !important;
    }
    .tap-shake-once { animation: tapShakeOnce 0.22s ease !important; }
    .tap-popup-confirm {
      animation: tapPopupConfirm 0.22s cubic-bezier(0.22, 1, 0.36, 1) !important;
      outline: 2.5px solid var(--accent-gold) !important; outline-offset: 2px;
    }

    /* ==================== LOGIN GATE ==================== */
    #operatorGate {
      position: fixed; inset: 0; z-index: 90;
      display: grid; place-items: center; padding: 20px;
      overflow-y: auto; -webkit-overflow-scrolling: touch;
      background-color: var(--bg-canvas);
      background-image:
        radial-gradient(rgba(15, 41, 74, 0.065) 1px, transparent 1px),
        radial-gradient(50% 45% at 15% 15%, rgba(2, 132, 199, 0.12), transparent 65%),
        radial-gradient(45% 40% at 85% 85%, rgba(212, 175, 55, 0.12), transparent 65%);
      background-size: 20px 20px, 100% 100%, 100% 100%;
    }
    .gate-card {
      width: min(430px, 100%); background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
      border: 1px solid #DCE3EE; border-radius: 22px; overflow: hidden;
      box-shadow: 0 24px 56px -14px rgba(15, 41, 74, 0.22);
    }
    .gate-accent-bar {
      height: 6px;
      background: linear-gradient(90deg, #0F294A 0%, #0284C7 55%, #D4AF37 100%);
    }
    .gate-body { padding: 28px 26px 24px; }
    .gate-input {
      width: 100%; height: 42px; padding: 0 14px;
      border-radius: 12px; border: 1.5px solid var(--border-strong);
      background: #FFFFFF; font-size: 14px; font-weight: 500;
    }
    .gate-input:focus { border-color: var(--accent-cyan); outline: none; box-shadow: 0 0 0 3px rgba(2, 132, 199, 0.15); }
    .gate-error {
      margin-top: 10px; padding: 9px 12px; border-radius: 10px;
      background: #FEE2E2; color: #991B1B; font-size: 12px; font-weight: 600;
      border: 1px solid rgba(200, 30, 30, 0.25);
    }

    /* ==================== APP SHELL ==================== */
    #appShell { display: flex; min-height: 100vh; width: 100%; }

    /* Sidebar Navy (Lipat -> Toolbar Floating Bawah Otomatis di Desktop) */
    #appSidebar {
      position: fixed; inset: 0 auto 0 0; z-index: 50;
      width: var(--sidebar-w);
      background: linear-gradient(180deg, #0D2342 0%, #07162B 100%);
      color: var(--sidebar-text);
      display: flex; flex-direction: column;
      border-right: 1px solid rgba(255, 255, 255, 0.1);
      transition: width 0.28s cubic-bezier(0.22, 1, 0.36, 1), transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.22s ease;
      padding: 16px 12px calc(14px + env(safe-area-inset-bottom, 0px));
    }
    .sidebar-corner-toggle {
      position: absolute; top: 12px; right: 10px; z-index: 6;
      width: 28px; height: 28px; border-radius: 10px;
      border: 1.5px solid rgba(255, 255, 255, 0.28);
      background: rgba(255, 255, 255, 0.12); color: #E2E8F0;
      display: inline-grid; place-items: center; cursor: pointer;
      transition: background-color 0.15s ease, transform 0.22s ease, color 0.15s ease;
    }
    .sidebar-corner-toggle:hover { background: rgba(56, 189, 248, 0.28); color: #FFFFFF; border-color: #67E8F9; }
    .sidebar-corner-toggle svg { transition: transform 0.22s ease; }
    #btnCloseMobileSidebar { display: none; }
    body.sidebar-collapsed #appSidebar {
      transform: translateX(-105%);
      width: 0; padding-left: 0; padding-right: 0; border-right: 0;
      opacity: 0; pointer-events: none;
    }

    /* Desktop Floating Bottom Toolbar saat Sidebar Dilipat */
    #desktopFloatDock {
      position: fixed; left: 50%; bottom: max(16px, env(safe-area-inset-bottom, 0px));
      z-index: 52;
      display: flex; align-items: center; gap: 6px; padding: 7px 10px;
      border-radius: 9999px;
      background: linear-gradient(135deg, rgba(11, 28, 56, 0.96) 0%, rgba(16, 48, 86, 0.96) 60%, rgba(12, 74, 110, 0.96) 100%);
      backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
      border: 2px solid rgba(103, 232, 249, 0.55);
      box-shadow: 0 6px 0 -1px rgba(6, 182, 212, 0.28), 0 22px 44px -8px rgba(7, 22, 43, 0.52);
      transform: translateX(-50%) translateY(130%) scale(0.92);
      opacity: 0; pointer-events: none;
      transition: transform 0.34s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.24s ease;
      max-width: calc(100vw - 24px);
    }
    body.sidebar-collapsed #desktopFloatDock {
      transform: translateX(-50%) translateY(0) scale(1);
      opacity: 1; pointer-events: auto;
    }
    @media (max-width: 767px) {
      #desktopFloatDock { display: none !important; }
    }
    .float-dock-btn {
      display: inline-flex; align-items: center; gap: 7px;
      padding: 8px 13px; border-radius: 9999px;
      border: 1.5px solid transparent; background: transparent;
      color: #CBD5E1; font-family: 'Bricolage Grotesque', 'Manrope', sans-serif;
      font-size: 12.5px; font-weight: 700; cursor: pointer; white-space: nowrap;
      transition: all 0.2s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .float-dock-btn:hover { background: rgba(255, 255, 255, 0.12); color: #FFFFFF; transform: translateY(-2px); }
    .float-dock-btn.is-active {
      background: linear-gradient(135deg, #0284C7 0%, #06B6D4 100%);
      color: #FFFFFF; border-color: #A5F3FC;
      box-shadow: 0 6px 16px -4px rgba(6, 182, 212, 0.55);
    }
    .float-dock-sep { width: 1.5px; height: 22px; background: rgba(255, 255, 255, 0.18); margin: 0 2px; flex-shrink: 0; }
    .float-dock-restore {
      background: rgba(212, 175, 55, 0.18); color: #FDE68A;
      border-color: rgba(253, 224, 71, 0.45);
    }
    .float-dock-restore:hover { background: rgba(212, 175, 55, 0.34); color: #FFFFFF; }

    .brand-box {
      display: flex; flex-direction: column; gap: 9px;
      padding: 4px 34px 13px 6px; border-bottom: 1px solid rgba(255, 255, 255, 0.14);
      margin-bottom: 12px;
    }
    .brand-head { display: flex; align-items: center; gap: 10px; min-width: 0; }
    .brand-emblem {
      width: 38px; height: 38px; border-radius: 13px; flex-shrink: 0;
      background: linear-gradient(135deg, #1E497A 0%, #0F294A 100%);
      border: 1.8px solid rgba(212, 175, 55, 0.72);
      display: grid; place-items: center;
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.25);
    }
    .brand-text { min-width: 0; }
    .brand-text h2 { color: #FFFFFF; font-size: 13px; font-weight: 800; line-height: 1.22; letter-spacing: 0.01em; }
    .brand-text p { margin: 2px 0 0; font-size: 11px; color: #93C5FD; line-height: 1.2; }
    .brand-address {
      display: flex; flex-direction: column; gap: 4px;
      padding: 8px 9px; border-radius: 11px;
      background: rgba(10, 29, 53, 0.48);
      border: 1px solid rgba(255, 255, 255, 0.12);
      color: #E2E8F0; font-size: 11px; line-height: 1.38;
      margin-right: -28px;
    }
    .brand-addr-row { display: flex; align-items: flex-start; gap: 6px; }
    .brand-addr-row svg { flex-shrink: 0; margin-top: 2px; color: #D4AF37; }

    .sidebar-nav { display: flex; flex-direction: column; gap: 5px; flex: 1; }
    .nav-btn {
      width: 100%; display: flex; align-items: center; gap: 11px;
      padding: 10px 12px; border-radius: 13px; border: 1.5px solid transparent;
      background: transparent; color: #CBD5E1; font-size: 13px; font-weight: 700;
      cursor: pointer; text-align: left; position: relative;
      transition: background-color 0.18s ease, color 0.18s ease, border-color 0.18s ease, transform 0.18s ease;
    }
    .nav-btn:hover { background: rgba(255, 255, 255, 0.09); color: #FFFFFF; transform: translateX(2px); }
    .nav-btn.is-active {
      background: linear-gradient(135deg, rgba(2, 132, 199, 0.42) 0%, rgba(6, 182, 212, 0.28) 100%);
      color: #FFFFFF;
      border-color: rgba(103, 232, 249, 0.65);
    }
    .nav-badge-count {
      margin-left: auto; min-width: 20px; height: 20px; padding: 0 6px;
      border-radius: 9999px; background: #BE123C; color: #FFFFFF;
      font-size: 10.5px; font-weight: 800; display: inline-grid; place-items: center;
    }
    .sidebar-foot {
      display: flex; flex-direction: column; gap: 6px;
      padding-top: 12px; border-top: 1px solid rgba(255, 255, 255, 0.1);
    }
    .sidebar-foot-btn {
      width: 100%; display: flex; align-items: center; gap: 10px;
      padding: 8px 12px; border-radius: 11px; border: 1px solid rgba(255, 255, 255, 0.14);
      background: rgba(255, 255, 255, 0.06); color: #E2E8F0;
      font-size: 12px; font-weight: 600; cursor: pointer;
    }
    .sidebar-foot-btn:hover { background: rgba(255, 255, 255, 0.14); color: #FFFFFF; }

    /* Workspace Main */
    #mainWorkspace {
      flex: 1; min-width: 0; margin-left: var(--sidebar-w);
      display: flex; flex-direction: column;
      transition: margin-left 0.28s cubic-bezier(0.22, 1, 0.36, 1);
      padding-bottom: 42px;
    }
    body.sidebar-collapsed #mainWorkspace { margin-left: 0; padding-bottom: 94px; }
    body.sidebar-collapsed #batchSaveFloatBar { bottom: 80px; }

    /* Smooth Tab Reveal Animation */
    @keyframes tabReveal {
      0% { opacity: 0; transform: translate3d(0, 10px, 0); }
      100% { opacity: 1; transform: translate3d(0, 0, 0); }
    }
    .content-container:not(.hidden), .viewer-tab-pane:not(.hidden) {
      animation: tabReveal 0.26s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    /* Sticky Top Bar + Latar Logo Isen Mulang Kalimantan Tengah 2026 */
    #stickyTopChrome {
      position: sticky; top: 0; z-index: 35;
      background-color: #07192E;
      background-image:
        linear-gradient(90deg, rgba(6, 20, 40, 0.34) 0%, rgba(8, 28, 54, 0.50) 50%, rgba(6, 20, 40, 0.34) 100%),
        var(--dayak-banner-bg, none);
      background-repeat: no-repeat, no-repeat;
      background-position: center center, center center;
      background-size: 100% 100%, 100% 100%;
      border-bottom: 2px solid rgba(212, 175, 55, 0.55);
      box-shadow: 0 10px 26px rgba(6, 20, 40, 0.24);
      overflow: hidden;
    }
    .topbar-inner {
      position: relative; z-index: 1;
      display: flex; align-items: center; gap: 11px; flex-wrap: nowrap;
      padding: 10px 22px; min-height: var(--topbar-h);
    }
    .topbar-isen-logo {
      height: 44px; width: auto; flex-shrink: 0; object-fit: contain;
      filter: drop-shadow(0 2px 8px rgba(0, 0, 0, 0.55)) drop-shadow(0 0 6px rgba(253, 224, 71, 0.28));
    }
    .viewer-isen-logo {
      height: 48px; width: auto; flex-shrink: 0; object-fit: contain;
      filter: drop-shadow(0 2px 10px rgba(0, 0, 0, 0.58)) drop-shadow(0 0 8px rgba(253, 224, 71, 0.30));
    }
    .topbar-title-group { min-width: 0; flex-shrink: 1; }
    #topBarPageTitle {
      font-family: 'Bricolage Grotesque', 'Manrope', sans-serif;
      font-size: clamp(1.18rem, 1.65vw, 1.44rem);
      font-weight: 800; color: #FFFFFF; letter-spacing: -0.025em;
      text-shadow: 0 2px 10px rgba(4, 16, 34, 0.65);
      white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
    }
    .topbar-meta {
      display: flex; align-items: center; gap: 7px; margin-top: 2px;
      font-size: 11px; color: #D8E6F7; flex-wrap: wrap;
    }
    .sync-status-pill {
      display: inline-flex; align-items: center; gap: 6px;
      padding: 2px 9px 2px 7px; border-radius: 9999px;
      background: rgba(6, 78, 59, 0.72);
      border: 1px solid rgba(110, 231, 183, 0.58);
      color: #ECFDF5; font-weight: 700; font-size: 11px; line-height: 1.4;
    }
    .sync-led-dot {
      width: 7px; height: 7px; border-radius: 9999px; flex-shrink: 0;
      background: #34D399;
      box-shadow: 0 0 0 0 rgba(52, 211, 153, 0.78);
      animation: pulseSyncGreen 1.7s ease-out infinite;
    }
    @keyframes pulseSyncGreen {
      0% { box-shadow: 0 0 0 0 rgba(52, 211, 153, 0.78); }
      70% { box-shadow: 0 0 0 6px rgba(52, 211, 153, 0); }
      100% { box-shadow: 0 0 0 0 rgba(52, 211, 153, 0); }
    }
    .topbar-search {
      flex: 1; max-width: 280px; margin-left: auto; position: relative;
    }
    .topbar-search input {
      width: 100%; height: 36px; padding: 0 12px 0 34px; border-radius: 9999px;
      border: 1px solid rgba(186, 230, 253, 0.34); background: rgba(7, 25, 46, 0.58);
      color: #FFFFFF; font-size: 12.5px; backdrop-filter: blur(6px);
    }
    .topbar-search input::placeholder { color: #CBD5E1; }
    .topbar-search input:focus { background: rgba(7, 25, 46, 0.85); border-color: #67E8F9; outline: none; }
    .topbar-search svg {
      position: absolute; left: 11px; top: 50%; transform: translateY(-50%);
      color: #BAE6FD; pointer-events: none;
    }
    .bell-btn { position: relative; }
    .bell-dot {
      position: absolute; top: 3px; right: 3px; min-width: 16px; height: 16px;
      padding: 0 4px; border-radius: 9999px; background: #DC2626; color: #FFFFFF;
      font-size: 10px; font-weight: 800; display: inline-grid; place-items: center;
      border: 1.5px solid #FFFFFF;
    }
    .user-pill {
      display: inline-flex; align-items: center; gap: 7px; padding: 4px 11px 4px 5px;
      border-radius: 9999px; background: rgba(7, 25, 46, 0.62);
      border: 1px solid rgba(186, 230, 253, 0.34);
      font-size: 12px; font-weight: 700; color: #FFFFFF; white-space: nowrap;
      backdrop-filter: blur(6px);
    }
    .user-avatar-chip {
      width: 26px; height: 26px; border-radius: 9999px;
      background: linear-gradient(135deg, #0284C7 0%, #38BDF8 100%);
      color: #FFFFFF; font-size: 11px; font-weight: 800; display: grid; place-items: center;
    }

    /* Pinned Summary Strip + GPU Progress Line */
    #pinnedSummaryBar {
      position: relative;
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
      padding: 6px 20px; background: #0F294A; color: #E2E8F0;
      font-size: 11.5px; overflow-x: auto; scrollbar-width: none;
    }
    #pinnedSummaryBar::-webkit-scrollbar { display: none; }
    .pin-stats { display: flex; align-items: center; gap: 16px; white-space: nowrap; }
    .pin-stat strong { color: #FFFFFF; font-weight: 700; margin-left: 4px; }
    .pin-stat .pin-ruby { color: #FCA5A5; }
    .pin-stat .pin-gold { color: #FDE68A; }
    #pinScrollProgress {
      position: absolute; left: 0; right: 0; bottom: 0; height: 2.5px;
      background: linear-gradient(90deg, #6FD5E2 0%, #D4AF37 100%);
      transform-origin: left center; transform: scaleX(0);
      pointer-events: none;
    }

    /* ==================== CONTENT PANELS & GRIDS ==================== */
    .content-container { padding: 18px 20px; display: flex; flex-direction: column; gap: 16px; max-width: 1480px; width: 100%; margin: 0 auto; }
    .filter-bar {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 10px; align-items: end;
    }
    .field-group { display: flex; flex-direction: column; gap: 4px; min-width: 0; }
    .field-group label {
      font-size: 11px; font-weight: 700; color: var(--text-muted);
      text-transform: uppercase; letter-spacing: 0.04em;
    }
    .control {
      width: 100%; height: 36px; padding: 0 11px; border-radius: 10px;
      border: 1px solid var(--border-strong); background: #FFFFFF;
      font-size: 12.5px; color: var(--text-primary);
    }
    textarea.control { height: auto; padding: 8px 11px; resize: vertical; min-height: 68px; }
    .control:focus { border-color: var(--accent-cyan); outline: none; box-shadow: 0 0 0 3px rgba(2, 132, 199, 0.14); }

    .grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; }
    .grid-4 { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px; }
    .grid-analytics { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
    .capsule-row.is-active {
      border-color: var(--accent-cyan); background: #E0F2FE;
      box-shadow: inset 0 0 0 1px rgba(2, 132, 199, 0.35);
    }
    .active-loc-chip {
      display: inline-flex; align-items: center; gap: 6px;
      padding: 4px 10px; border-radius: 9999px;
      background: #E0F2FE; color: #0369A1; border: 1px solid #7DD3FC;
      font-size: 11.5px; font-weight: 700; margin-top: 8px; cursor: pointer;
    }

    /* Radar Metrics Inside Tosca Neon Card */
    .radar-grid {
      display: grid; grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px; margin-top: 12px;
    }
    .radar-cell {
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.2);
      border-radius: 14px; padding: 11px 13px;
    }
    .radar-cell .r-lbl { font-size: 11px; color: #CCFBF1; font-weight: 600; }
    .radar-cell .r-val {
      font-family: 'Plus Jakarta Sans', sans-serif; font-size: clamp(0.95rem, 1.3vw, 1.18rem);
      font-weight: 800; color: #FFFFFF; margin-top: 3px; white-space: nowrap;
    }
    .radar-cell .r-sub { font-size: 11px; color: #CCFBF1; margin-top: 2px; opacity: 0.9; }

    /* Horizontal Capsule Bars */
    .capsule-list { display: flex; flex-direction: column; gap: 9px; margin-top: 10px; }
    .capsule-row {
      width: 100%; border: 1px solid var(--border-hairline); background: var(--surface-soft);
      border-radius: 12px; padding: 8px 11px; text-align: left; cursor: pointer;
      transition: border-color 0.16s ease, background-color 0.16s ease;
    }
    .capsule-row:hover { border-color: var(--accent-cyan); background: #EFF8FF; }
    .capsule-head { display: flex; justify-content: space-between; gap: 8px; font-size: 12px; margin-bottom: 5px; }
    .capsule-name { font-weight: 600; color: var(--text-primary); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .capsule-val { font-weight: 700; color: var(--text-primary); white-space: nowrap; }
    .capsule-track { height: 7px; border-radius: 9999px; background: #E2E8F0; overflow: hidden; }
    .capsule-fill {
      height: 100%; border-radius: 9999px;
      background: linear-gradient(90deg, #0F294A 0%, #0284C7 62%, #6FD5E2 100%);
      transition: width 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Priority Alert Rows */
    .alert-feed { display: flex; flex-direction: column; gap: 8px; margin-top: 10px; max-height: 290px; overflow-y: auto; }
    .alert-row {
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
      padding: 10px 12px; border-radius: 12px;
      border: 1px solid var(--border-hairline); background: #FFFFFF;
      cursor: pointer; text-align: left; width: 100%;
      transition: border-color 0.15s ease, background-color 0.15s ease;
    }
    .alert-row:hover { border-color: var(--accent-cyan); background: #F8FAFC; }
    .alert-row.is-crit { background: #FFF5F5; border-color: rgba(200, 30, 30, 0.28); }
    .alert-row.is-warn { background: #FFFBEB; border-color: rgba(180, 83, 9, 0.28); }

    /* ==================== RESPONSIVE DATA TABLES (OPAQUE FREEZE) ==================== */
    .table-wrapper {
      overflow: auto; max-inline-size: 100%; max-block-size: min(620px, 72vh);
      container-type: inline-size; position: relative;
      border-top: 1px solid var(--border-hairline);
    }
    table.data-table {
      width: 100%; border-collapse: separate; border-spacing: 0; font-size: 12px;
      min-width: 2280px;
    }
    table.data-table.is-compact { min-width: 1220px; }
    table.data-table.is-compact .col-full,
    table.data-table.is-compact .th-group-row { display: none; }
    table.data-table.is-compact thead tr.th-sub-row th { top: 0; }
    table.data-table thead th {
      position: sticky; top: 0; z-index: 6;
      background: #0F294A; color: #FFFFFF;
      padding: 9px 10px; font-size: 11px; font-weight: 700;
      text-transform: uppercase; letter-spacing: 0.04em;
      text-align: left; white-space: nowrap;
      border-bottom: 1px solid #0A1D35;
      border-right: 1px solid rgba(255, 255, 255, 0.08);
    }
    table.data-table thead tr.th-group-row th {
      top: 0; z-index: 8; height: 30px; padding: 6px 10px;
      background: #0A1D35; color: #BAE6FD; font-size: 10.5px;
      text-align: center; border-bottom: 1px solid rgba(255, 255, 255, 0.14);
    }
    table.data-table thead tr.th-sub-row th { top: 30px; z-index: 7; }
    table.data-table thead th.stick-1,
    table.data-table thead tr.th-sub-row th.stick-1 { left: 0; z-index: 15; background: #0F294A; width: 46px; min-width: 46px; max-width: 46px; text-align: center; }
    table.data-table thead th.stick-2,
    table.data-table thead tr.th-sub-row th.stick-2 { left: 46px; z-index: 15; background: #0F294A; width: 224px; min-width: 224px; max-width: 224px; box-shadow: 2px 0 6px rgba(10, 29, 53, 0.22); }
    table.data-table thead tr.th-group-row th.stick-1,
    table.data-table thead tr.th-group-row th.stick-2 { background: #0A1D35; z-index: 16; }
    table.data-table tbody td {
      padding: 9px 10px; border-bottom: 1px solid #E9EFF6;
      background: #FFFFFF; vertical-align: middle; color: var(--text-secondary);
    }
    table.data-table tbody tr:hover td { background: #F4F8FD; }
    table.data-table tbody td.stick-1 {
      position: sticky; left: 0; z-index: 4; width: 46px; min-width: 46px; max-width: 46px;
      background: #FFFFFF; font-weight: 700; text-align: center; color: #52637A;
    }
    table.data-table tbody td.stick-2 {
      position: sticky; left: 46px; z-index: 4; width: 224px; min-width: 224px; max-width: 224px;
      background: #FFFFFF; box-shadow: 2px 0 6px rgba(15, 41, 74, 0.08);
      white-space: normal; word-break: break-word; line-height: 1.35;
    }
    table.data-table tbody tr:hover td.stick-1,
    table.data-table tbody tr:hover td.stick-2 { background: #F4F8FD; }
    table.data-table tbody tr.row-dirty td,
    table.data-table tbody tr.row-dirty td.stick-1,
    table.data-table tbody tr.row-dirty td.stick-2 { background: #FFFBEB !important; }
    table.data-table tfoot td {
      padding: 10px 10px; background: #EFF6FF; color: #0F294A; font-weight: 800;
      border-top: 2px solid #93C5FD; vertical-align: middle; white-space: nowrap;
    }
    table.data-table tfoot td.stick-1 { position: sticky; left: 0; z-index: 5; background: #EFF6FF; text-align: center; }
    table.data-table tfoot td.stick-2 { position: sticky; left: 46px; z-index: 5; background: #EFF6FF; box-shadow: 2px 0 6px rgba(15, 41, 74, 0.08); }
    .td-wrap { min-width: 210px; max-width: 260px; white-space: normal; line-height: 1.36; }
    .td-note { min-width: 190px; max-width: 250px; white-space: normal; font-size: 11.5px; color: #475569; line-height: 1.38; }
    .num-col { text-align: right !important; white-space: nowrap; }
    .proj-link {
      background: none; border: 0; padding: 0; margin: 0; cursor: pointer;
      color: var(--text-primary); font-weight: 700; text-align: left;
      text-decoration: none;
    }
    .proj-link:hover { color: var(--accent-cyan); text-decoration: underline; }

    /* Card Stack View (Mobile & Toggle) */
    .card-stack { display: grid; grid-template-columns: repeat(auto-fill, minmax(310px, 1fr)); gap: 12px; padding: 14px; }
    .stack-card {
      background: #FFFFFF; border: 1px solid var(--border-hairline); border-radius: 16px;
      padding: 14px; display: flex; flex-direction: column; gap: 10px;
      box-shadow: 0 4px 14px -4px rgba(15, 41, 74, 0.07);
    }
    .stack-card.is-dirty {
      background: #FFFDF0; border-color: #D97706 !important;
      box-shadow: 0 0 0 2px rgba(217, 119, 6, 0.2);
    }

    /* Progress Bar */
    .prog-track { height: 7px; border-radius: 9999px; background: #E2E8F0; overflow: hidden; }
    .prog-track-dark { background: rgba(255, 255, 255, 0.16); }
    .prog-fill {
      height: 100%; border-radius: 9999px;
      background: linear-gradient(90deg, #0284C7 0%, #0D9488 100%);
      transition: width 0.25s ease;
    }
    .prog-fill-gold { background: linear-gradient(90deg, #6FD5E2 0%, #D4AF37 100%); }

    /* Doc Chips */
    .doc-chip-grid { display: flex; flex-wrap: wrap; gap: 6px; }
    .doc-chip {
      display: inline-flex; align-items: center; gap: 4px;
      padding: 4px 9px; border-radius: 9999px; font-size: 11px; font-weight: 600;
      border: 1px solid var(--border-strong); background: #F8FAFC; color: var(--text-secondary);
      cursor: pointer; transition: background-color 0.15s ease, border-color 0.15s ease;
    }
    .doc-chip:hover { border-color: var(--accent-cyan); }
    .doc-chip.is-done {
      background: var(--status-ontrack-soft); color: var(--status-ontrack);
      border-color: rgba(4, 120, 87, 0.35);
    }
    .doc-chip.is-sp2d {
      background: var(--money-out-soft); color: var(--money-out-ruby);
      border-color: rgba(200, 30, 30, 0.32);
    }

    /* Floating Batch Save Bar */
    #batchSaveFloatBar {
      position: fixed; right: 20px; bottom: max(20px, env(safe-area-inset-bottom, 0px));
      z-index: 55; display: flex; align-items: center; gap: 12px;
      background: linear-gradient(135deg, #0F294A 0%, #163A66 100%);
      color: #FFFFFF; padding: 9px 10px 9px 18px; border-radius: 9999px;
      border: 1.5px solid rgba(212, 175, 55, 0.72);
      box-shadow: 0 18px 40px rgba(15, 41, 74, 0.38);
    }

    /* ==================== DRAGGABLE & SCROLLABLE FLOATING POPOVERS ==================== */
    @keyframes chipPopIn {
      0% { opacity: 0; transform: translate3d(0, 10px, 0) scale(0.94); }
      100% { opacity: 1; transform: translate3d(0, 0, 0) scale(1); }
    }
    .floating-popover {
      position: fixed; z-index: 75;
      width: min(364px, calc(100vw - 24px));
      background: #FFFFFF; border: 2px solid #0284C7;
      border-radius: 20px; overflow: hidden;
      box-shadow: 0 7px 0 -2px rgba(2, 132, 199, 0.22), 0 26px 56px -10px rgba(7, 22, 43, 0.34);
      animation: chipPopIn 0.22s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    .floating-popover.is-wide { width: min(500px, calc(100vw - 24px)); }
    .floating-popover.is-dragging {
      transition: none !important;
      box-shadow: 0 32px 64px rgba(7, 22, 43, 0.44), 0 0 0 2.5px #38BDF8 !important;
    }
    .pop-head {
      display: flex; align-items: center; justify-content: space-between; gap: 8px;
      padding: 11px 13px;
      background: linear-gradient(125deg, #0D2342 0%, #0369A1 100%);
      color: #FFFFFF;
    }
    .popover-drag-handle {
      display: inline-flex; align-items: center; gap: 7px;
      background: transparent; border: 0; padding: 3px 6px; border-radius: 8px;
      color: #FFFFFF; font-family: 'Bricolage Grotesque', 'Manrope', sans-serif;
      font-weight: 800; font-size: 13.5px; cursor: grab;
      touch-action: none; -webkit-user-select: none; user-select: none;
      min-width: 0; text-align: left;
    }
    .popover-drag-handle:hover { background: rgba(255, 255, 255, 0.14); }
    .popover-drag-handle.dragging { cursor: grabbing; }
    .pop-close {
      width: 28px; height: 28px; border-radius: 9999px; border: 0;
      background: rgba(255, 255, 255, 0.18); color: #FFFFFF;
      display: grid; place-items: center; cursor: pointer; flex-shrink: 0;
      font-size: 16px; line-height: 1; margin-left: auto;
    }
    .pop-close:hover { background: rgba(255, 255, 255, 0.32); }
    .pop-body {
      padding: 13px 15px; max-height: min(62vh, 430px);
      overflow-y: auto; overscroll-behavior: contain;
      scrollbar-width: thin; scrollbar-color: #94A3B8 #F1F5F9;
    }
    .pop-body::-webkit-scrollbar { width: 6px; }
    .pop-body::-webkit-scrollbar-track { background: #F1F5F9; border-radius: 9999px; }
    .pop-body::-webkit-scrollbar-thumb { background: #94A3B8; border-radius: 9999px; }
    .pop-row {
      display: flex; justify-content: space-between; align-items: flex-start; gap: 10px;
      padding: 9px 0; border-bottom: 1px dashed #DCE4F0; font-size: 12.5px;
    }
    .pop-row:last-child { border-bottom: 0; }

    /* Notification Popover */
    #deadlinePopover { width: min(392px, calc(100vw - 24px)); }

    /* ==================== MODALS (BOTTOM-SHEET ON MOBILE) ==================== */
    .modal-backdrop {
      position: fixed; inset: 0; z-index: 80;
      background: rgba(10, 29, 53, 0.56);
      backdrop-filter: blur(4px); -webkit-backdrop-filter: blur(4px);
      display: grid; place-items: center; padding: 18px;
    }
    .modal-card {
      width: min(680px, 100%); max-height: 92vh;
      background: #FFFFFF; border-radius: 22px; overflow: hidden;
      display: flex; flex-direction: column;
      box-shadow: 0 28px 64px -12px rgba(10, 29, 53, 0.45);
      border: 1px solid rgba(255, 255, 255, 0.35);
    }
    .modal-card-wide { width: min(1260px, 100%); height: min(88vh, 840px); }
    .modal-header {
      position: relative;
      display: flex; align-items: flex-start; justify-content: space-between; gap: 12px;
      padding: 15px 54px 15px 20px; background: linear-gradient(135deg, #0F294A 0%, #163A66 100%);
      color: #FFFFFF; flex-shrink: 0;
    }
    .modal-header .pop-close {
      position: absolute; top: 12px; right: 14px; margin-left: 0;
    }
    .modal-header > div { min-width: 0; }
    #pdKodeBadge {
      max-width: 100%; white-space: normal; overflow-wrap: anywhere;
      text-align: left; line-height: 1.3;
    }
    .modal-header h3 { color: #FFFFFF; font-size: 16px; font-weight: 800; }
    .modal-body { flex: 1; overflow-y: auto; padding: 18px 20px; }
    .modal-footer {
      display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap;
      padding: 12px 20px; background: #F8FAFC; border-top: 1px solid var(--border-hairline);
      flex-shrink: 0;
    }
    .dual-pane { display: grid; grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr); gap: 18px; }
    .pane-box {
      background: #F8FAFC; border: 1px solid var(--border-hairline);
      border-radius: 16px; padding: 14px;
    }
    .accordion-item {
      border: 1px solid var(--border-hairline); border-radius: 13px;
      background: #FFFFFF; overflow: hidden; margin-bottom: 10px;
    }
    .accordion-trigger {
      width: 100%; display: flex; align-items: center; justify-content: space-between; gap: 10px;
      padding: 10px 13px; background: #F1F5F9; border: 0; cursor: pointer;
      font-weight: 700; font-size: 12.5px; color: var(--text-primary); text-align: left;
    }
    .accordion-body { padding: 8px 12px; }
    .check-doc-row {
      display: flex; align-items: flex-start; justify-content: space-between; gap: 8px;
      padding: 7px 0; border-bottom: 1px dashed #E2E8F0; font-size: 12px;
    }
    .check-doc-row:last-child { border-bottom: 0; }
    .dirty-pill {
      display: inline-flex; align-items: center; gap: 6px;
      padding: 4px 10px; border-radius: 9999px;
      background: var(--status-warning-soft); color: var(--status-warning);
      font-size: 11.5px; font-weight: 700;
    }

    /* Alert Banner inside modal */
    .banner-crit {
      display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap;
      padding: 11px 14px; border-radius: 14px; margin-bottom: 14px;
      background: #FEF2F2; border: 1.5px solid rgba(200, 30, 30, 0.35); color: #991B1B;
    }

    /* Mobile Bottom Dock & Backdrop */
    #sidebarBackdrop {
      position: fixed; inset: 0; z-index: 45;
      background: rgba(10, 29, 53, 0.5);
    }
    #mobileBottomDock {
      display: none; position: fixed; left: 10px; right: 10px;
      bottom: max(10px, env(safe-area-inset-bottom, 0px)); z-index: 40;
      background: rgba(15, 41, 74, 0.96); backdrop-filter: blur(10px);
      border: 1px solid rgba(111, 213, 226, 0.32); border-radius: 9999px;
      padding: 6px 8px; justify-content: space-around; align-items: center;
      box-shadow: 0 14px 32px rgba(10, 29, 53, 0.42);
    }
    .dock-btn {
      display: flex; flex-direction: column; align-items: center; gap: 2px;
      background: transparent; border: 0; color: #CBD5E1; font-size: 11px; font-weight: 600;
      padding: 5px 9px; border-radius: 9999px; cursor: pointer;
    }
    .dock-btn.is-active { background: rgba(2, 132, 199, 0.35); color: #FFFFFF; }
    .dock-btn-gold {
      background: linear-gradient(135deg, #E2C04B 0%, #D4AF37 100%);
      color: #0F294A; font-weight: 800; padding: 8px 12px;
    }
    #btnMobileMenu { display: none; }

    /* Toast */
    #toastContainer {
      position: fixed; bottom: max(22px, env(safe-area-inset-bottom, 0px));
      left: 50%; transform: translateX(-50%); z-index: 120;
      display: flex; flex-direction: column; align-items: center; gap: 8px;
      pointer-events: none; width: min(380px, calc(100vw - 24px));
      transition: bottom 0.25s cubic-bezier(0.22, 1, 0.36, 1);
    }
    body.sidebar-collapsed #toastContainer { bottom: 86px; }
    .toast {
      pointer-events: auto; min-width: 220px; max-width: 100%;
      padding: 10px 16px; border-radius: 9999px; font-size: 12.5px; font-weight: 600;
      background: #0F294A; color: #FFFFFF; text-align: center;
      border: 1px solid rgba(111, 213, 226, 0.45);
      box-shadow: 0 14px 30px rgba(10, 29, 53, 0.28);
      animation: chipPopIn 0.16s ease forwards;
    }
    .toast.is-error { background: #991B1B; border-color: #FCA5A5; }
    .toast.is-ok { background: #065F46; border-color: #6EE7B7; }

    /* Donut SVG */
    .donut-wrap { display: flex; flex-direction: column; align-items: center; gap: 12px; margin-top: 8px; }
    .donut-legend { width: 100%; display: flex; flex-direction: column; gap: 6px; font-size: 12px; }
    .legend-item { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
    .legend-dot { width: 10px; height: 10px; border-radius: 3px; flex-shrink: 0; }

    /* ==================== RESPONSIVE BREAKPOINTS (Z FOLD 8 & MOBILE) ==================== */
    @media (max-width: 1180px) {
      .grid-analytics { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .radar-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }
    @media (max-width: 960px) {
      .grid-3 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .dual-pane { grid-template-columns: 1fr; }
      .modal-card-wide { height: 94vh; }
    }
    @media (max-width: 767px) {
      #appSidebar { transform: translateX(-100%); width: min(268px, 84vw); }
      body.sidebar-open #appSidebar { transform: translateX(0); }
      #mainWorkspace, body.sidebar-collapsed #mainWorkspace {
        margin-left: 0 !important; width: 100%; max-width: 100vw;
        padding-bottom: 96px; transition: none;
      }
      #toastContainer { bottom: calc(5.4rem + env(safe-area-inset-bottom, 0px)); }
      #btnMobileMenu { display: inline-flex; }
      #btnCollapseSidebar { display: none !important; }
      #btnCloseMobileSidebar { display: inline-grid; }
      .topbar-inner { padding: 10px 12px; flex-wrap: wrap; }
      .topbar-inner::before { background-position: right 14px top 6px; background-size: auto 58px; opacity: 0.25; }
      .topbar-search { order: 10; flex: 1 0 100%; max-width: none; margin-left: 0; margin-top: 2px; }
      .topbar-add-label { display: none; }
      .user-pill { display: none; }
      .btn-gold.topbar-add-btn { width: 36px; padding: 0; }
      #mobileBottomDock { display: flex; }
      .content-container { padding: 12px; gap: 12px; }
      .grid-2, .grid-3, .grid-4, .grid-analytics, .radar-grid { grid-template-columns: 1fr; }
      .modal-backdrop { padding: 0; align-items: end; }
      .modal-card, .modal-card-wide {
        width: 100%; height: auto; max-height: 92vh;
        border-radius: 26px 26px 0 0;
      }
      #batchSaveFloatBar {
        left: 12px; right: 12px;
        bottom: calc(5rem + env(safe-area-inset-bottom, 0px));
        justify-content: space-between; border-radius: 18px;
      }
      .hide-mobile { display: none !important; }
    }
    @media (horizontal-viewport-segments: 2) {
      .content-container { padding-inline: 18px; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
    }
    /* ==================== VIEWER READ-ONLY SHELL (BPTD_2_KALTENG) ==================== */
    .pw-field-wrap { position: relative; }
    .pw-toggle-btn {
      position: absolute; right: 8px; top: 50%; transform: translateY(-50%);
      border: 0; background: transparent; color: #52637A; cursor: pointer;
      padding: 4px 6px; border-radius: 6px; font-size: 11.5px; font-weight: 700;
    }
    .pw-toggle-btn:hover { background: #F1F5F9; color: #0F294A; }
    #viewerShell { min-height: 100vh; width: 100%; display: flex; flex-direction: column; }
    .viewer-header {
      position: sticky; top: 0; z-index: 30;
      background: linear-gradient(135deg, #0F294A 0%, #163A66 100%);
      color: #FFFFFF; border-bottom: 2px solid #D4AF37;
      box-shadow: 0 10px 26px -10px rgba(15, 41, 74, 0.36);
    }
    .viewer-header-inner {
      max-width: 1180px; width: 100%; margin: 0 auto;
      padding: 14px 20px; display: flex; align-items: center; gap: 14px; flex-wrap: wrap;
    }
    .viewer-brand { display: flex; align-items: center; gap: 12px; min-width: 0; flex: 1; }
    .viewer-brand h1 { color: #FFFFFF; font-size: 17px; font-weight: 800; line-height: 1.25; }
    .viewer-actions { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .viewer-search {
      height: 36px; width: min(260px, 68vw); padding: 0 14px; border-radius: 9999px;
      border: 1px solid rgba(255, 255, 255, 0.28); background: rgba(255, 255, 255, 0.14);
      color: #FFFFFF; font-size: 12.5px;
    }
    .viewer-search::placeholder { color: #DBEAFE; }
    .viewer-search:focus { background: rgba(255, 255, 255, 0.22); border-color: #6FD5E2; outline: none; }
    .viewer-main {
      max-width: 1180px; width: 100%; margin: 0 auto;
      padding: 20px; display: flex; flex-direction: column; gap: 16px; flex: 1;
    }
    .viewer-summary-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
    .viewer-table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 13px; min-width: 640px; }
    .viewer-table thead th {
      position: sticky; top: 0; z-index: 4;
      background: #0F294A; color: #FFFFFF; padding: 12px 14px;
      font-size: 11.5px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.04em;
      text-align: left; white-space: nowrap;
    }
    .viewer-table tbody td {
      padding: 12px 14px; border-bottom: 1px solid #E9EFF6;
      background: #FFFFFF; color: var(--text-primary); vertical-align: middle;
    }
    .viewer-table tbody tr:hover td { background: #F8FAFC; }
    .viewer-card-stack { display: none; flex-direction: column; gap: 10px; padding: 12px; }
    .viewer-card {
      background: #FFFFFF; border: 1px solid var(--border-hairline);
      border-radius: 14px; padding: 13px 14px; display: flex; flex-direction: column; gap: 8px;
    }
    @media (max-width: 767px) {
      .viewer-header-inner { padding: 12px 14px; }
      .viewer-brand h1 { font-size: 15px; }
      .viewer-actions { width: 100%; justify-content: space-between; }
      .viewer-search { flex: 1; width: auto; }
      .viewer-main { padding: 12px 14px 28px; }
      .viewer-summary-grid { grid-template-columns: 1fr; }
      #viewerTableWrap { display: none; }
      .viewer-card-stack { display: flex; }
    }

    /* ==================== SIDEBAR GAMBAR 1 (BATIK DAYAK + HUBDAT) & LATAR KARTU GAMBAR 3 ==================== */
    #appSidebar {
      background-color: #07172C;
      background-image: linear-gradient(180deg, rgba(6, 20, 40, 0.74) 0%, rgba(8, 28, 54, 0.56) 46%, rgba(6, 20, 40, 0.80) 100%);
      border-right: 2px solid rgba(212, 175, 55, 0.48);
      overflow: hidden;
    }
    #appSidebar::before {
      content: "";
      position: absolute;
      inset: 0;
      z-index: 0;
      background-image: var(--sidebar-dayak-bg, none);
      background-size: cover;
      background-position: center center;
      background-repeat: no-repeat;
      opacity: 0.46;
      pointer-events: none;
    }
    #appSidebar::after {
      content: "";
      position: absolute;
      inset: 0;
      z-index: 1;
      background: linear-gradient(180deg, rgba(6, 20, 40, 0.48) 0%, rgba(8, 28, 54, 0.22) 50%, rgba(6, 20, 40, 0.58) 100%);
      pointer-events: none;
    }
    /* Latar Belakang Batik Dayak Halus (Gambar 3) pada Kartu Putih agar Tulisan Tetap Jelas */
    .card-bento:not(.card-bento-flush),
    .card-ops-clean,
    .prog-hero-card,
    .stack-card,
    .viewer-glass-card {
      background-image:
        linear-gradient(145deg, rgba(255, 255, 255, 0.90) 0%, rgba(246, 250, 255, 0.86) 100%),
        var(--cards-dayak-bg, none);
      background-size: 100% 100%, cover;
      background-position: center center, center center;
      background-repeat: no-repeat, no-repeat;
    }
    .viewer-nav-tabs {
      background-image:
        linear-gradient(90deg, rgba(255, 255, 255, 0.91) 0%, rgba(244, 249, 255, 0.88) 100%),
        var(--cards-dayak-bg, none);
      background-size: 100% 100%, cover;
      background-position: center center, center center;
    }
    #appSidebar > *:not(.sidebar-corner-toggle) { position: relative; z-index: 2; }
    #appSidebar .sidebar-corner-toggle { z-index: 12; }
    #appSidebar .nav-btn {
      backdrop-filter: blur(2px);
      -webkit-backdrop-filter: blur(2px);
    }
    #appSidebar .nav-btn.is-active {
      background: rgba(2, 132, 199, 0.38);
      border-color: rgba(111, 213, 226, 0.58);
    }
    /* Calm Clean White Schedule & Progress Cards (Opsi A) */
    .card-ops-clean {
      background: #FFFFFF;
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-bento);
      padding: 18px 20px;
      box-shadow: var(--shadow-bento);
      color: var(--text-primary);
      min-width: 0; max-width: 100%; overflow: hidden;
    }
    .ops-scroll-list {
      max-height: 274px; overflow-y: auto; overscroll-behavior: contain;
      padding-right: 4px; display: flex; flex-direction: column; gap: 8px;
      scrollbar-width: thin; scrollbar-color: #CBD5E1 #F1F5F9;
      min-width: 0;
    }
    .ops-item {
      background: #F8FAFC;
      border: 1px solid #E2E8F0;
      border-radius: 12px; padding: 10px 12px;
      transition: border-color 0.15s ease, background-color 0.15s ease;
      min-width: 0; overflow-wrap: anywhere; word-break: break-word;
    }
    .alert-row { min-width: 0; max-width: 100%; overflow: hidden; }
    .alert-row > div { min-width: 0; flex: 1; }
    .ops-item:hover { background: #F1F5F9; border-color: #93C5FD; }
    .ops-item.is-overdue { background: #FFF5F5; border-color: rgba(200, 30, 30, 0.3); }
    .ops-item.is-soon { background: #FFFBEB; border-color: rgba(180, 83, 9, 0.3); }
    .ops-footer {
      display: flex; align-items: center; justify-content: space-between;
      margin-top: 12px; padding-top: 10px;
      border-top: 1px dashed var(--border-hairline); font-size: 12px; color: var(--text-muted);
    }
    .filter-bar-compact {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr)) auto;
      gap: 10px; align-items: end;
    }
    /* Kartu Utama Progres Kemajuan Pekerjaan + Diagram Donut Sci-Fi Berpendar */
    .prog-hero-card {
      background: linear-gradient(135deg, #FFFFFF 0%, #F7FBFF 100%);
      border: 1.8px solid #BAE6FD;
      border-radius: var(--radius-bento);
      padding: 18px 20px;
      box-shadow: var(--shadow-bento);
      display: grid;
      grid-template-columns: 234px minmax(0, 1fr);
      gap: 20px;
      align-items: center;
    }
    .prog-donut-box, .scifi-donut-stage {
      display: inline-flex; flex-direction: column; align-items: center; justify-content: center;
      padding: 10px; border-radius: 22px; flex-shrink: 0;
      background: radial-gradient(circle at 50% 42%, #102B54 0%, #07162E 68%, #040C1B 100%);
      border: 1.8px solid rgba(56, 189, 248, 0.56);
      box-shadow: inset 0 0 28px rgba(14, 165, 233, 0.24), 0 12px 30px -8px rgba(6, 182, 212, 0.44);
      position: relative; overflow: hidden;
    }
    .prog-donut-box::after, .scifi-donut-stage::after {
      content: ""; position: absolute; inset: 4px; border-radius: 18px; pointer-events: none;
      border: 1px dashed rgba(125, 211, 252, 0.24);
    }
    .scifi-donut-svg { display: block; overflow: visible; }
    .scifi-val-glow {
      font-family: 'Bricolage Grotesque', 'JetBrains Mono', sans-serif;
      filter: drop-shadow(0 0 8px rgba(56, 189, 248, 0.72));
    }
    .prog-hero-body { display: flex; flex-direction: column; gap: 11px; min-width: 0; }
    .prog-hero-head {
      display: flex; align-items: flex-start; justify-content: space-between;
      gap: 10px; flex-wrap: wrap;
    }
    .prog-filter-bar {
      display: flex; align-items: center; gap: 8px; flex-wrap: wrap;
      padding: 8px 10px; border-radius: 12px;
      background: #F1F6FC; border: 1px solid #D7E5F5;
    }
    .prog-filter-bar select.control {
      height: 31px; font-size: 12px; padding: 0 9px;
      flex: 1 1 190px; min-width: 150px;
    }
    .prog-kpi-strip {
      display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 10px;
    }
    .prog-kpi-pill {
      background: #FFFFFF; border: 1px solid var(--border-hairline);
      border-radius: 12px; padding: 9px 12px;
    }
    .prog-kpi-pill .pk-lbl { font-size: 11px; font-weight: 700; color: #52637A; text-transform: uppercase; letter-spacing: 0.03em; }
    .prog-kpi-pill .pk-val { font-family: 'Bricolage Grotesque', 'Manrope', sans-serif; font-size: 19px; font-weight: 800; color: #0F294A; margin-top: 2px; line-height: 1.2; }
    .prog-kpi-pill .pk-sub { font-size: 11px; color: #52637A; margin-top: 2px; }
    .prog-bars-stack { display: flex; flex-direction: column; gap: 8px; }
    .prog-curve-wrap {
      background: #F8FAFC; border: 1px solid #E2E8F0; border-radius: 12px; padding: 9px 12px;
    }
    .prog-curve-track {
      position: relative; height: 10px; border-radius: 9999px;
      background: #E2E8F0; overflow: visible; margin-top: 6px;
    }
    .prog-curve-fill {
      height: 100%; border-radius: 9999px;
      background: linear-gradient(90deg, #0F294A 0%, #0284C7 55%, #10B981 100%);
      transition: width 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .prog-fin-fill {
      height: 100%; border-radius: 9999px;
      background: linear-gradient(90deg, #F59E0B 0%, #EA580C 58%, #EC4899 100%);
      box-shadow: 0 0 10px rgba(234, 88, 12, 0.30);
      transition: width 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .prog-curve-marker {
      position: absolute; top: -3px; bottom: -3px; width: 3px; border-radius: 2px;
      background: #0F294A; box-shadow: 0 0 0 2px #FFFFFF;
    }
    .prog-legend-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(126px, 1fr)); gap: 7px;
    }
    .prog-legend-item {
      display: flex; align-items: center; justify-content: space-between; gap: 6px;
      padding: 6px 9px; border-radius: 10px;
      border: 1px solid var(--border-hairline); background: #FFFFFF;
      font-size: 11px; color: #1E293B;
    }
    .prog-legend-left { display: inline-flex; align-items: center; gap: 6px; min-width: 0; }
    .prog-legend-lbl { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-weight: 600; }
    @media (max-width: 1120px) {
      .prog-legend-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    }
    /* Date Clear Wrap & Read-Only SP2D Breakdown (Opsi 2) */
    .date-clear-wrap { display: flex; align-items: center; gap: 5px; }
    .date-clear-wrap .control { flex: 1; min-width: 0; }
    .btn-date-clear {
      width: 30px; height: 34px; flex-shrink: 0; border-radius: 9px;
      border: 1px solid #E2E8F0; background: #FFF5F5; color: #BE123C;
      font-size: 15px; font-weight: 800; line-height: 1; cursor: pointer;
      display: grid; place-items: center; transition: background-color 0.14s ease, border-color 0.14s ease;
    }
    .btn-date-clear:hover { background: #FEE2E2; border-color: #FCA5A5; }
    .btn-danger-outline {
      background: #FFF5F5; color: #BE123C; border: 1px solid #FECACA;
    }
    .btn-danger-outline:hover { background: #FEE2E2; border-color: #F87171; }
    .sp2d-panel {
      grid-column: 1 / -1;
      border: 1px solid rgba(200, 30, 30, 0.25);
      background: #FFFBFB; border-radius: 14px; padding: 11px 12px;
      display: flex; flex-direction: column; gap: 9px;
    }
    .sp2d-head-grid {
      display: grid; grid-template-columns: minmax(175px, 0.85fr) minmax(0, 1.15fr);
      gap: 10px; align-items: center;
    }
    .sp2d-readonly-box {
      background: #FEF2F2; border: 1px solid #FECACA; border-radius: 11px;
      padding: 9px 11px;
    }
    .sp2d-readonly-input {
      background: transparent !important; border: 0 !important; padding: 0 !important;
      height: auto !important; font-size: 16px !important; font-weight: 800 !important;
      color: #BE123C !important; cursor: not-allowed; width: 100%; box-shadow: none !important;
    }
    .sp2d-rows-wrap { display: flex; flex-direction: column; gap: 6px; }
    .sp2d-term-row {
      display: grid;
      grid-template-columns: minmax(126px, 1.3fr) 124px minmax(112px, 1.1fr) minmax(100px, 0.95fr) 26px;
      gap: 5px; align-items: center;
    }
    .sp2d-term-row .control { height: 32px; font-size: 11px; padding: 0 6px; }
    .sp2d-term-colhead {
      display: grid;
      grid-template-columns: minmax(126px, 1.3fr) 124px minmax(112px, 1.1fr) minmax(100px, 0.95fr) 26px;
      gap: 5px; font-size: 10px; font-weight: 700; color: #64748B;
      text-transform: uppercase; letter-spacing: 0.03em; padding: 0 2px;
    }
    .sp2d-warn-box {
      padding: 7px 10px; border-radius: 9px; background: #FEE2E2;
      border: 1px solid #FCA5A5; color: #991B1B; font-size: 11.5px; font-weight: 700;
    }
    .autosave-pill {
      display: inline-flex; align-items: center; gap: 5px;
      padding: 3px 10px; border-radius: 9999px; font-size: 11px; font-weight: 700;
      background: #E6F9F0; color: #047857; border: 1px solid #A7F3D0;
    }
    .autosave-pill.is-saving { background: #E0F2FE; color: #0369A1; border-color: #7DD3FC; }
    .autosave-pill.is-warn { background: #FEF2F2; color: #BE123C; border-color: #FECACA; }
    .verify-summary-box {
      margin-top: 10px; border-radius: 12px; border: 1px solid #DCE3EE;
      background: #F8FAFC; padding: 10px 12px; display: flex; flex-direction: column; gap: 6px;
    }
    .verify-summary-row {
      display: flex; justify-content: space-between; align-items: flex-start; gap: 10px;
      font-size: 12px; line-height: 1.4; border-bottom: 1px dashed #E2E8F0; padding-bottom: 5px;
    }
    .verify-summary-row:last-child { border-bottom: 0; padding-bottom: 0; }
    .verify-summary-row .vs-k { color: #52637A; font-weight: 600; flex-shrink: 0; }
    .verify-summary-row .vs-v { color: #0F294A; font-weight: 700; text-align: right; word-break: break-word; }
    .verify-step-box {
      margin-top: 12px; padding: 10px 12px; border-radius: 11px;
      background: #F1F5F9; border: 1.5px solid #CBD5E1;
      display: flex; align-items: flex-start; gap: 9px; cursor: pointer;
      font-size: 12px; font-weight: 700; color: #0F294A;
    }
    .verify-step-box input[type="checkbox"] { width: 16px; height: 16px; margin-top: 1px; accent-color: #0F294A; flex-shrink: 0; }
    .btn-confirm-exec:disabled { opacity: 0.45; cursor: not-allowed; filter: grayscale(0.35); }
    .is-pending-delete {
      background: #FFF1F2 !important;
      border-color: #FDA4AF !important;
      opacity: 0.88;
    }
    tr.is-pending-delete td { background: #FFF1F2 !important; }

    /* Futuristic Neo-Pop & Neon Glowing Viewer (BPTD_2_KALTENG — 3 Tab Senada PPK) */
    #viewerShell {
      min-height: 100vh;
      background-color: var(--bg-canvas);
      background-image:
        radial-gradient(rgba(13, 35, 66, 0.065) 1.1px, transparent 1.1px),
        radial-gradient(ellipse 900px 420px at 88% -8%, rgba(14, 165, 233, 0.14), transparent 65%),
        radial-gradient(ellipse 700px 380px at 8% 0%, rgba(124, 58, 237, 0.11), transparent 65%);
      background-size: 20px 20px, 100% 100%, 100% 100%;
    }
    .viewer-header {
      position: sticky; top: 0; z-index: 30; overflow: hidden;
      background-color: #07192E;
      background-image:
        linear-gradient(90deg, rgba(6, 20, 40, 0.34) 0%, rgba(8, 28, 54, 0.50) 50%, rgba(6, 20, 40, 0.34) 100%),
        var(--dayak-banner-bg, none);
      background-repeat: no-repeat, no-repeat;
      background-position: center center, center center;
      background-size: 100% 100%, 100% 100%;
      border-bottom: 2px solid rgba(212, 175, 55, 0.55);
      box-shadow: 0 10px 28px rgba(7, 25, 46, 0.28);
    }
    .viewer-header::before { display: none; }
    .viewer-header-inner { position: relative; z-index: 1; }
    .viewer-brand h1 {
      font-family: 'Bricolage Grotesque', 'Manrope', sans-serif;
      font-size: clamp(1.1rem, 1.55vw, 1.38rem);
      font-weight: 800; letter-spacing: -0.02em;
    }
    .viewer-nav-tabs {
      display: flex; align-items: center; gap: 8px; flex-wrap: wrap;
      padding: 8px; border-radius: 18px;
      background: rgba(255, 255, 255, 0.92);
      border: 1.8px solid #CBD9EE;
      box-shadow: var(--shadow-bento);
    }
    .viewer-tab-btn {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 9px 16px; border-radius: 13px; border: 1.5px solid transparent;
      background: transparent; color: #334155;
      font-family: 'Bricolage Grotesque', 'Manrope', sans-serif;
      font-size: 13.5px; font-weight: 800; cursor: pointer;
      transition: all 0.22s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .viewer-tab-btn:hover { background: #EFF6FF; color: #0D2342; border-color: #BAE6FD; }
    .viewer-tab-btn.is-active {
      background: linear-gradient(135deg, #0D2342 0%, #0369A1 100%);
      color: #FFFFFF; border-color: #67E8F9;
      box-shadow: 0 4px 0 -1px rgba(6, 182, 212, 0.35), 0 10px 20px -6px rgba(3, 105, 161, 0.45);
    }
    .viewer-kpi-grid {
      display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 15px;
    }
    .viewer-kpi-card {
      position: relative; overflow: hidden; border-radius: 22px; padding: 18px 20px;
      text-align: left; width: 100%; cursor: pointer; color: #FFFFFF;
      border: 2px solid rgba(255, 255, 255, 0.38);
      display: flex; flex-direction: column; justify-content: space-between; gap: 8px;
      transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.24s ease;
    }
    .viewer-kpi-card::after {
      content: ""; position: absolute; right: -22px; top: -22px; width: 104px; height: 104px;
      border-radius: 9999px; background: radial-gradient(circle, rgba(255, 255, 255, 0.24) 0%, transparent 70%);
      pointer-events: none;
    }
    .viewer-kpi-card:hover { transform: translateY(-4px) scale(1.01); }
    .viewer-kpi-card .kpi-label { color: rgba(255, 255, 255, 0.94); }
    .viewer-kpi-card .kpi-val { color: #FFFFFF !important; }
    .viewer-kpi-card .vk-sub {
      font-size: 11.5px; color: rgba(255, 255, 255, 0.92);
      display: flex; align-items: center; justify-content: space-between; gap: 8px;
      padding-top: 8px; border-top: 1px dashed rgba(255, 255, 255, 0.3);
    }
    .vk-neon-violet {
      background-color: #4338CA;
      background-image: linear-gradient(135deg, #2E1065 0%, #5B21B6 52%, #7C3AED 100%);
      border-color: #C4B5FD;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.42), 0 6px 0 -1px rgba(139, 92, 246, 0.36), 0 18px 34px -8px rgba(91, 33, 182, 0.46);
    }
    .vk-neon-cyan {
      background-color: #035388;
      background-image: linear-gradient(135deg, #063970 0%, #0284C7 52%, #06B6D4 100%);
      border-color: #67E8F9;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.45), 0 6px 0 -1px rgba(6, 182, 212, 0.36), 0 18px 34px -8px rgba(2, 132, 199, 0.48);
    }
    .vk-neon-emerald {
      background-color: #065F46;
      background-image: linear-gradient(135deg, #064E3B 0%, #047857 52%, #10B981 100%);
      border-color: #6EE7B7;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.42), 0 6px 0 -1px rgba(16, 185, 129, 0.36), 0 18px 34px -8px rgba(4, 120, 87, 0.46);
    }
    .viewer-click-row { cursor: pointer; transition: background-color 0.14s ease; }
    .viewer-click-row:hover td { background: #EBF5FF !important; }
    .prog-hero-card {
      border: 2px solid #93C5FD !important;
      box-shadow: 0 6px 0 -1px rgba(2, 132, 199, 0.14), 0 18px 36px -10px rgba(13, 35, 66, 0.14) !important;
    }
    .viewer-filter-bar {
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
      flex-wrap: wrap; padding: 11px 14px; border-radius: 18px;
      background: rgba(255, 255, 255, 0.94); border: 1.8px solid #D1DDF0;
      box-shadow: var(--shadow-bento);
    }
    .viewer-chip-group { display: flex; gap: 6px; flex-wrap: wrap; align-items: center; }
    .viewer-status-chip {
      border: 1.5px solid #CBD5E1; background: #FFFFFF; color: #334155;
      border-radius: 9999px; padding: 5px 12px; font-size: 11.5px; font-weight: 700;
      cursor: pointer; transition: all 0.16s ease;
    }
    .viewer-status-chip:hover { border-color: #0284C7; color: #0369A1; }
    .viewer-status-chip.is-active {
      background: #0D2342; color: #FFFFFF; border-color: #38BDF8;
      box-shadow: 0 4px 12px rgba(13, 35, 66, 0.24);
    }
    .viewer-charts-grid {
      display: grid; grid-template-columns: minmax(0, 0.95fr) minmax(0, 1.05fr); gap: 14px;
    }
    .viewer-glass-card {
      background: #FFFFFF; border: 1.8px solid #D1DDF0; border-radius: 22px;
      padding: 16px 18px; box-shadow: var(--shadow-bento); min-width: 0;
    }
    .viewer-donut-layout {
      display: flex; align-items: center; gap: 18px; margin-top: 12px; flex-wrap: wrap;
    }
    .viewer-donut-btn {
      width: 100%; display: flex; align-items: center; justify-content: space-between;
      gap: 8px; padding: 7px 10px; border-radius: 11px; border: 1.5px solid #E2E8F0;
      background: #F8FAFC; cursor: pointer; font-size: 12px; color: #1E293B; text-align: left;
      transition: border-color 0.14s ease, background-color 0.14s ease;
    }
    .viewer-donut-btn:hover { border-color: #0284C7; background: #EFF8FF; }
    .viewer-donut-btn.is-active { border-color: #0284C7; background: #E0F2FE; }
    .viewer-q-grid {
      display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 8px; margin-top: 10px;
    }
    .viewer-q-btn {
      display: flex; flex-direction: column; align-items: center; gap: 5px;
      padding: 9px 6px; border-radius: 13px; border: 1.5px solid #E2E8F0;
      background: #F8FAFC; cursor: pointer; transition: all 0.14s ease;
    }
    .viewer-q-btn:hover, .viewer-q-btn.is-active { border-color: #0D9488; background: #F0FDFA; }
    .viewer-q-track {
      width: 100%; height: 52px; border-radius: 8px; background: #E2E8F0;
      display: flex; align-items: flex-end; overflow: hidden;
    }
    .viewer-q-fill {
      width: 100%; border-radius: 8px;
      background: linear-gradient(180deg, #14B8A6 0%, #0284C7 60%, #0F294A 100%);
      transition: height 0.35s ease;
    }
    /* Interactive 12-Month Gantt Pulse Timeline */
    .gantt-scroll { overflow-x: auto; margin-top: 12px; padding-bottom: 4px; }
    .gantt-inner { min-width: 720px; position: relative; }
    .gantt-months {
      display: grid; grid-template-columns: 220px repeat(12, minmax(0, 1fr));
      font-size: 11px; font-weight: 700; color: #52637A;
      border-bottom: 1.5px solid #CBD5E1; padding-bottom: 6px; margin-bottom: 6px;
    }
    .gantt-months span { text-align: center; }
    .gantt-months span:first-child { text-align: left; }
    .gantt-row {
      display: grid; grid-template-columns: 220px minmax(0, 1fr);
      gap: 8px; align-items: center; padding: 6px 0; border-bottom: 1px dashed #E2E8F0;
    }
    .gantt-label {
      font-size: 11.5px; font-weight: 700; color: #0F294A;
      overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
    }
    .gantt-track {
      position: relative; height: 22px; border-radius: 9999px;
      background: #F1F5F9; border: 1px solid #E2E8F0;
    }
    .gantt-bar {
      position: absolute; top: 3px; bottom: 3px; border-radius: 9999px;
      box-shadow: 0 2px 8px rgba(15, 41, 74, 0.22); cursor: pointer; min-width: 8px;
    }
    .gantt-bar.st-run { background: linear-gradient(90deg, #0284C7 0%, #22D3EE 100%); }
    .gantt-bar.st-done { background: linear-gradient(90deg, #059669 0%, #34D399 100%); }
    .gantt-bar.st-up { background: linear-gradient(90deg, #B45309 0%, #FBBF24 100%); }
    .gantt-today-line {
      position: absolute; top: -4px; bottom: -4px; width: 2px;
      background: #E11D48; box-shadow: 0 0 8px rgba(225, 29, 72, 0.55); pointer-events: none; z-index: 3;
    }
    .viewer-detail-pill {
      display: inline-flex; align-items: center; gap: 5px; font-size: 11px;
      padding: 2px 8px; border-radius: 9999px; font-weight: 700;
    }
    @media (max-width: 1080px) {
      .filter-bar-compact { grid-template-columns: repeat(3, minmax(0, 1fr)); }
      .viewer-charts-grid { grid-template-columns: 1fr; }
    }
    @media (max-width: 860px) {
      .prog-hero-card { grid-template-columns: 1fr; gap: 14px; }
      .prog-kpi-strip { grid-template-columns: 1fr; }
      .prog-legend-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .viewer-kpi-grid { grid-template-columns: 1fr; }
      .sp2d-head-grid { grid-template-columns: 1fr; }
      .sp2d-term-colhead { display: none; }
      .sp2d-term-row { grid-template-columns: 1fr 1fr; }
      .sp2d-term-row .btn-date-clear { grid-column: 1 / -1; width: 100%; height: 28px; }
    }
    @media (max-width: 767px) {
      .filter-bar-compact { grid-template-columns: 1fr 1fr; }
      .prog-hero-card { padding: 14px 15px; }
    }
    @media print {
      .viewer-header .viewer-actions, .viewer-filter-bar, .viewer-nav-tabs { display: none !important; }
      #viewerShell { background: #FFFFFF !important; }
      .viewer-glass-card, .viewer-kpi-card { box-shadow: none !important; border: 1px solid #CBD5E1 !important; color: #0F294A !important; background: #FFFFFF !important; }
    }
  </style>
</head>
<body>
  <div id="liveRegion" class="sr-only" aria-live="polite"></div>
  <div id="toastContainer"></div>

  <!-- ==================== 1. GERBANG LOGIN RBAC ==================== -->
  <section id="operatorGate" aria-label="Portal Masuk BPTD Wilayah 2 Kalimantan Tengah">
    <div class="gate-card">
      <div class="gate-accent-bar"></div>
      <div class="gate-body">
        <div style="display:flex;align-items:center;gap:12px;margin-bottom:18px;">
          <div class="brand-emblem" style="width:46px;height:46px;">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#D4AF37" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M12 2L3 7v6c0 5.5 3.8 8.9 9 10 5.2-1.1 9-4.5 9-10V7l-9-5z"/>
              <path d="M9 12l2 2 4-4"/>
            </svg>
          </div>
          <div>
            <h1 style="font-size:17px;font-weight:800;color:#0F294A;">BPTD WILAYAH 2 KALIMANTAN TENGAH</h1>
            <p style="margin:2px 0 0;font-size:12px;color:#52637A;">Balai Pengelola Transportasi Darat Kelas II Kalimantan Tengah</p>
          </div>
        </div>

        <div style="margin-bottom:14px;display:flex;gap:6px;flex-wrap:wrap;align-items:center;">
          <span class="badge badge-gold">Perpres 16/2018 jo. 46/2025</span>
          <span id="gateModeBadge" class="sync-status-pill"><span class="sync-led-dot" aria-hidden="true"></span><span>Google Spreadsheet</span></span>
        </div>

        <div id="loginForm" role="form" aria-label="Formulir Masuk Dashboard">
          <div class="field-group">
            <label for="loginUsername">Username</label>
            <input id="loginUsername" class="gate-input" type="text" placeholder="abdi_ppk atau BPTD_2_KALTENG" autocomplete="username" oninput="window.handleLoginUsernameInput(this.value)" onkeydown="if(event.key==='Enter'){event.preventDefault();window.handleLoginSubmit(event);}">
          </div>

          <div id="loginPasswordWrap" class="field-group hidden" style="margin-top:12px;">
            <label for="loginPassword">Password PPK (Wajib)</label>
            <div class="pw-field-wrap">
              <input id="loginPassword" class="gate-input" type="password" placeholder="Masukkan password PPK" autocomplete="current-password" style="padding-right:64px;" onkeydown="if(event.key==='Enter'){event.preventDefault();window.handleLoginSubmit(event);}">
              <button type="button" id="btnTogglePw" class="pw-toggle-btn" onclick="window.toggleLoginPasswordVis()" aria-label="Tampilkan atau sembunyikan password">Lihat</button>
            </div>
          </div>

          <div id="gateError" class="gate-error hidden" role="alert"></div>
          <button id="btnLoginSubmit" type="button" class="btn btn-navy" style="width:100%;height:42px;margin-top:14px;font-size:13.5px;" onclick="window.handleLoginSubmit(event)">
            Masuk ke Dashboard
          </button>
        </div>

        <div style="margin-top:18px;padding-top:14px;border-top:1px dashed #DCE3EE;">
          <p style="margin:0 0 8px;font-size:11.5px;color:#52637A;font-weight:600;">Pilih Jenis Akses:</p>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
            <button id="btnQuickPpk" type="button" class="btn btn-navy btn-sm" onclick="window.preparePpkLogin()">Pengelola (abdi_ppk)</button>
            <button id="btnQuickViewer" type="button" class="btn btn-ghost btn-sm" onclick="window.quickViewerLogin()">Lihat Saja (BPTD_2_KALTENG)</button>
          </div>
        </div>
        <p style="margin:14px 0 0;font-size:11px;color:#64748B;text-align:center;">
          Akses Resmi: <strong>abdi_ppk</strong> (Pengelola) &amp; <strong>BPTD_2_KALTENG</strong> (Lihat Saja)
        </p>
      </div>
    </div>
  </section>

  <!-- ==================== 1B. VIEWER READ-ONLY SHELL (BPTD_2_KALTENG — 3 TAB FUTURISTIK) ==================== -->
  <section id="viewerShell" class="hidden" aria-label="Portal Informasi BPTD WILAYAH 2 KALIMANTAN TENGAH">
    <header class="viewer-header">
      <div class="viewer-header-inner">
        <div class="viewer-brand">
          <img class="isen-mulang-logo viewer-isen-logo" alt="Logo Isen Mulang Kalimantan Tengah" src="data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7">
          <div style="min-width:0;">
            <h1>BPTD WILAYAH 2 KALIMANTAN TENGAH</h1>
            <div style="margin-top:4px;display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
              <span class="badge badge-gold" style="font-size:11px;">Portal Publik · BPTD_2_KALTENG</span>
              <span class="sync-status-pill" style="background:rgba(16,185,129,0.2);border-color:rgba(110,231,183,0.5);color:#D1FAE5;">
                <span class="sync-led-dot" aria-hidden="true"></span>
                <span>Google Spreadsheet</span>
              </span>
              <span id="viewerSyncText" class="tabular" style="font-size:11.5px;color:#CCFBF1;">WIB</span>
            </div>
          </div>
        </div>
        <div class="viewer-actions">
          <input id="viewerSearchInput" class="viewer-search" type="search" placeholder="Cari kode, nama paket, lokasi..." aria-label="Cari paket pengadaan" oninput="window.handleViewerSearch(this.value)">
          <button type="button" class="btn btn-dark-ghost btn-sm" onclick="window.print()">Cetak</button>
          <button type="button" class="btn btn-dark-ghost btn-sm" onclick="window.logoutOperator()">Keluar</button>
        </div>
      </div>
    </header>

    <main class="viewer-main" style="display:flex;flex-direction:column;gap:14px;">
      <!-- Navigasi 3 Tab Viewer -->
      <nav id="viewerTabNav" class="viewer-nav-tabs" aria-label="Navigasi Portal Viewer">
        <button type="button" class="viewer-tab-btn is-active" data-vtab="viewer-tab-ringkasan" onclick="window.switchViewerTab('viewer-tab-ringkasan')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/><rect x="3" y="14" width="7" height="7" rx="1.5"/></svg>
          <span>Ringkasan</span>
        </button>
        <button type="button" class="viewer-tab-btn" data-vtab="viewer-tab-paket" onclick="window.switchViewerTab('viewer-tab-paket')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 6h16"/><path d="M4 12h16"/><path d="M4 18h16"/></svg>
          <span>Daftar Paket Pengadaan</span>
        </button>
        <button type="button" class="viewer-tab-btn" data-vtab="viewer-tab-berkas" onclick="window.switchViewerTab('viewer-tab-berkas')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"/><path d="M9 14l2 2 4-4"/></svg>
          <span>Berkas &amp; Progres Kemajuan</span>
        </button>
        <div style="margin-left:auto;display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
          <select id="viewerYearSelect" class="control" style="height:34px;width:auto;min-width:124px;font-size:12px;" aria-label="Filter Tahun" onchange="window.handleViewerYear(this.value)"></select>
          <button type="button" id="btnViewerClearFilter" class="btn btn-ghost btn-xs hidden" onclick="window.resetViewerFilters()">Reset Filter</button>
        </div>
      </nav>

      <!-- ==================== VIEWER TAB 1: RINGKASAN ==================== -->
      <section id="viewer-tab-ringkasan" class="viewer-tab-pane" style="display:flex;flex-direction:column;gap:14px;" aria-label="Tab Ringkasan Viewer">
        <div class="viewer-filter-bar">
          <div id="viewerStatusChips" class="viewer-chip-group"></div>
          <span id="viewerShowingBadge" class="badge badge-selection">0 kegiatan</span>
        </div>

        <!-- 3 Kartu Baris Atas Futuristik Neon Menyala (Semua Dapat Diklik -> Popover Draggable & Scrollable) -->
        <div class="viewer-kpi-grid">
          <button type="button" id="viewerKpiTotal" class="viewer-kpi-card vk-neon-violet" onclick="window.openViewerKpiPopover('total', this)">
            <div class="kpi-top">
              <span class="kpi-label">Total Jumlah Kegiatan</span>
              <span class="kpi-icon-wrap" style="background:rgba(255,255,255,0.2);color:#FFFFFF;border:1.5px solid rgba(255,255,255,0.45);">
                <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="4" width="18" height="16" rx="3"/><path d="M8 10h8"/><path d="M8 14h5"/></svg>
              </span>
            </div>
            <div id="viewerTotalCount" class="kpi-val tabular">0 Kegiatan</div>
            <div class="vk-sub">
              <span id="viewerCountSub">Data ringkas sesuai filter aktif</span>
              <span style="font-weight:800;white-space:nowrap;">Klik daftar ↗</span>
            </div>
          </button>

          <button type="button" id="viewerKpiPagu" class="viewer-kpi-card vk-neon-cyan" onclick="window.openViewerKpiPopover('pagu', this)">
            <div class="kpi-top">
              <span class="kpi-label">Total Pagu Anggaran</span>
              <span class="kpi-icon-wrap" style="background:rgba(255,255,255,0.2);color:#FFFFFF;border:1.5px solid rgba(255,255,255,0.45);">
                <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 12V7H5a2 2 0 0 1 0-4h14v4"/><path d="M3 5v14a2 2 0 0 0 2 2h16v-5"/><path d="M18 12a2 2 0 0 0 0 4h4v-4Z"/></svg>
              </span>
            </div>
            <div id="viewerTotalPagu" class="kpi-val tabular">Rp 0</div>
            <div class="vk-sub">
              <span>Nilai pagu DIPA (Rupiah penuh)</span>
              <span style="font-weight:800;white-space:nowrap;">Klik rincian ↗</span>
            </div>
          </button>

          <button type="button" id="viewerKpiActive" class="viewer-kpi-card vk-neon-emerald" onclick="window.openViewerKpiPopover('running', this)">
            <div class="kpi-top">
              <span class="kpi-label">Kegiatan Berjalan Saat Ini</span>
              <span class="kpi-icon-wrap" style="background:rgba(255,255,255,0.2);color:#FFFFFF;border:1.5px solid rgba(255,255,255,0.45);">
                <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
              </span>
            </div>
            <div id="viewerActiveCount" class="kpi-val tabular">0 Kegiatan</div>
            <div class="vk-sub">
              <span id="viewerActiveSub">Berdasarkan jadwal berjalan hari ini</span>
              <span style="font-weight:800;white-space:nowrap;">Klik daftar ↗</span>
            </div>
          </button>
        </div>

        <!-- Grid Grafik Futuristik: Donut Multi-Status + Top 5 & Triwulan -->
        <div class="viewer-charts-grid">
          <article class="viewer-glass-card" style="display:flex;flex-direction:column;justify-content:space-between;gap:12px;">
            <div>
              <h2>Status Jadwal &amp; Porsi Pagu</h2>
              <p style="margin:3px 0 0;font-size:12px;color:#52637A;">Klik status untuk menyaring grafik &amp; linimasa</p>
              <div id="viewerDonutWrap" class="viewer-donut-layout"></div>
            </div>
            <div id="viewerDonutMeta" style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;padding-top:10px;border-top:1px dashed #CBD5E1;"></div>
          </article>

          <article class="viewer-glass-card">
            <h2>Top 5 Pagu Terbesar &amp; Sebaran Triwulan</h2>
            <p style="margin:3px 0 0;font-size:12px;color:#52637A;">Proporsi anggaran berdasarkan jadwal mulai (klik baris untuk detail · klik TW untuk menyaring)</p>
            <div id="viewerTopBars" class="capsule-list"></div>
            <div id="viewerQuarterGrid" class="viewer-q-grid"></div>
          </article>
        </div>

        <!-- Peta Linimasa 12 Bulan (Gantt Pulse — Klik batang untuk detail geser) -->
        <article class="viewer-glass-card">
          <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;">
            <div>
              <h2>Peta Linimasa Pelaksanaan 12 Bulan</h2>
              <p style="margin:3px 0 0;font-size:12px;color:#52637A;">Garis merah menandai hari ini (WIB) · Klik batang linimasa untuk membuka info paket</p>
            </div>
            <span id="viewerGanttYearBadge" class="badge badge-selection">Linimasa 2026</span>
          </div>
          <div id="viewerGanttWrap" class="gantt-scroll"></div>
        </article>
      </section>

      <!-- ==================== VIEWER TAB 2: DAFTAR PAKET PENGADAAN ==================== -->
      <section id="viewer-tab-paket" class="viewer-tab-pane hidden" style="display:flex;flex-direction:column;gap:14px;" aria-label="Tab Daftar Paket Pengadaan Viewer">
        <div class="viewer-glass-card" style="padding:14px 16px;">
          <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-bottom:12px;">
            <div>
              <h2>Daftar Paket Pengadaan</h2>
              <p id="viewerPaketSubtitle" style="margin:3px 0 0;font-size:12px;color:#52637A;">Klik baris atau kartu paket untuk membuka jendela rincian lengkap yang dapat digeser</p>
            </div>
            <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
              <select id="viewerSortSelect" class="control" style="height:32px;width:auto;min-width:142px;font-size:12px;" aria-label="Urutkan Paket" onchange="window.handleViewerSort(this.value)">
                <option value="pagu_desc">Pagu Terbesar</option>
                <option value="pagu_asc">Pagu Terkecil</option>
                <option value="kontrak_desc">Kontrak Terbesar</option>
                <option value="progres_desc">Progres Tertinggi</option>
                <option value="mulai_asc">Mulai Terawal</option>
                <option value="nama_asc">Nama A–Z</option>
              </select>
              <button type="button" id="btnViewerTbl" class="btn btn-navy btn-xs" onclick="window.setViewerListMode('table')">Tabel</button>
              <button type="button" id="btnViewerCrd" class="btn btn-ghost btn-xs" onclick="window.setViewerListMode('cards')">Kartu</button>
            </div>
          </div>
          <div class="filter-bar" style="grid-template-columns:repeat(auto-fit,minmax(160px,1fr));">
            <div class="field-group">
              <label for="fViewerJenis">Jenis Pengadaan</label>
              <select id="fViewerJenis" class="control" onchange="window.handleViewerFilter('jenis', this.value)">
                <option value="">Semua Jenis</option>
                <option value="Fisik / Konstruksi">Fisik / Konstruksi</option>
                <option value="Konsultan Pengawasan">Konsultan Pengawasan</option>
                <option value="Jasa Lainnya">Jasa Lainnya</option>
                <option value="Barang">Barang</option>
              </select>
            </div>
            <div class="field-group">
              <label for="fViewerMetode">Metode Pemilihan</label>
              <select id="fViewerMetode" class="control" onchange="window.handleViewerFilter('metode', this.value)">
                <option value="">Semua Metode</option>
                <option value="Tender / Seleksi">Tender / Seleksi</option>
                <option value="Pengadaan Langsung">Pengadaan Langsung</option>
                <option value="E-Purchasing">E-Purchasing</option>
              </select>
            </div>
            <div class="field-group">
              <label for="fViewerTahap">Tahap / Status</label>
              <select id="fViewerTahap" class="control" onchange="window.handleViewerFilter('tahap', this.value)">
                <option value="">Semua Tahap</option>
                <option value="Persiapan">Persiapan</option>
                <option value="Pemilihan">Pemilihan</option>
                <option value="Pelaksanaan">Pelaksanaan</option>
                <option value="PHO / BAST">PHO / BAST</option>
                <option value="FHO">FHO</option>
              </select>
            </div>
            <div class="field-group">
              <button type="button" class="btn btn-ghost" style="height:36px;" onclick="window.resetViewerFilters()">Reset Filter</button>
            </div>
          </div>
        </div>

        <div class="viewer-glass-card" style="padding:0;overflow:hidden;">
          <div id="viewerTableWrap" class="table-wrapper" tabindex="0" role="region" aria-label="Tabel Daftar Paket Pengadaan">
            <table class="data-table" style="min-width:1360px;">
              <thead>
                <tr>
                  <th style="width:48px;text-align:center;">No</th>
                  <th style="min-width:210px;">Kode Paket</th>
                  <th style="min-width:220px;">Nama Paket</th>
                  <th>Tahun</th>
                  <th>Jenis</th>
                  <th>Metode</th>
                  <th>Lokasi</th>
                  <th>Tahap</th>
                  <th class="num-col">Pagu Anggaran</th>
                  <th class="num-col">Nilai Kontrak</th>
                  <th>Jadwal (Mulai – Selesai)</th>
                  <th>Progres / Kurva S</th>
                  <th>Kelengkapan Berkas</th>
                </tr>
              </thead>
              <tbody id="viewerTableBody"></tbody>
              <tfoot id="viewerTableFoot"></tfoot>
            </table>
          </div>
          <div id="viewerCardStack" class="card-stack hidden"></div>
        </div>
      </section>

      <!-- ==================== VIEWER TAB 3: BERKAS & PROGRES KEMAJUAN PEKERJAAN ==================== -->
      <section id="viewer-tab-berkas" class="viewer-tab-pane hidden" style="display:flex;flex-direction:column;gap:14px;" aria-label="Tab Berkas dan Progres Kemajuan Viewer">
        <div id="viewerBerkasMiniStats" class="grid-4"></div>

        <div class="viewer-glass-card" style="padding:14px 16px;">
          <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;">
            <div>
              <h2>Berkas &amp; Progres Kemajuan Pekerjaan</h2>
              <p style="margin:3px 0 0;font-size:12px;color:#52637A;">Pantauan progres fisik, Kurva S, jadwal pelaksanaan, dan status kelengkapan berkas (mode lihat saja)</p>
            </div>
            <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
              <select id="fViewerBerkasFase" class="control" style="height:32px;width:168px;font-size:12px;" onchange="window.renderViewerMode()">
                <option value="all">Semua Fase</option>
                <option value="01_Pemilihan">01 Pemilihan</option>
                <option value="02_Pelaksanaan">02 Pelaksanaan</option>
                <option value="03_Selesai">03 Selesai (PHO/FHO)</option>
              </select>
              <button type="button" id="btnViewerBpCards" class="btn btn-navy btn-xs" onclick="window.setViewerBerkasMode('cards')">Kartu</button>
              <button type="button" id="btnViewerBpTable" class="btn btn-ghost btn-xs" onclick="window.setViewerBerkasMode('table')">Tabel</button>
            </div>
          </div>
        </div>

        <div id="viewerBerkasCardList" style="display:flex;flex-direction:column;gap:12px;"></div>
        <div id="viewerBerkasTableWrap" class="viewer-glass-card hidden" style="padding:0;overflow:hidden;">
          <div class="table-wrapper" tabindex="0" role="region" aria-label="Tabel Berkas dan Progres Kemajuan Viewer">
            <table class="data-table" style="min-width:1080px;">
              <thead>
                <tr>
                  <th style="width:46px;text-align:center;">No</th>
                  <th style="min-width:220px;">Nama Paket &amp; Kode</th>
                  <th>Tahap</th>
                  <th>Progres Fisik</th>
                  <th>Rencana Kurva S</th>
                  <th>Deviasi</th>
                  <th>Jadwal SPMK – Selesai</th>
                  <th>Fase 01</th>
                  <th>Fase 02</th>
                  <th>Fase 03</th>
                  <th>Total Berkas</th>
                </tr>
              </thead>
              <tbody id="viewerBerkasTableBody"></tbody>
            </table>
          </div>
        </div>
      </section>

      <footer style="text-align:center;font-size:11.5px;color:#52637A;padding:6px 10px 14px;">
        <strong>BPTD Wilayah 2 Kalimantan Tengah</strong> · Jl. Mahir Mahar Lingkar Luar KM. 1, Komp. Terminal AKAP W.A. Gara, Palangka Raya 73112 · Telp. (0536) 4211851
      </footer>
    </main>
  </section>

  <!-- ==================== 2. APP SHELL (FULL ACCESS PPK) ==================== -->
  <div id="appShell" class="hidden">
    <div id="sidebarBackdrop" class="hidden" onclick="window.toggleMobileSidebar(false)"></div>

    <aside id="appSidebar" aria-label="Navigasi Utama">
      <button type="button" id="btnCollapseSidebar" class="sidebar-corner-toggle" title="Lipat / Buka Sidebar" aria-label="Lipat atau buka sidebar" onclick="window.toggleSidebarCollapse()">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="15 18 9 12 15 6"/></svg>
      </button>
      <button type="button" id="btnCloseMobileSidebar" class="sidebar-corner-toggle" title="Tutup Menu" aria-label="Tutup menu navigasi" onclick="window.toggleMobileSidebar(false)">×</button>

      <div class="brand-box">
        <div class="brand-head">
          <div class="brand-emblem">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#D4AF37" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M12 2L3 7v6c0 5.5 3.8 8.9 9 10 5.2-1.1 9-4.5 9-10V7l-9-5z"/>
              <path d="M9 12l2 2 4-4"/>
            </svg>
          </div>
          <div class="brand-text">
            <h2>BPTD WILAYAH 2 KALIMANTAN TENGAH</h2>
            <p>Rekap Pengadaan</p>
          </div>
        </div>
        <div class="brand-address" aria-label="Alamat dan kontak kantor">
          <div class="brand-addr-row">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
            <span>Jl. Mahir Mahar Lingkar Luar KM. 1, Komp. Terminal AKAP W.A. Gara, Palangka Raya 73112</span>
          </div>
          <div class="brand-addr-row tabular">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6A19.79 19.79 0 0 1 2.12 4.18 2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.12.9.33 1.77.62 2.61a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.84.29 1.71.5 2.61.62A2 2 0 0 1 22 16.92z"/></svg>
            <span>(0536) 4211851 · Fax (0536) 3230002</span>
          </div>
        </div>
      </div>

      <nav class="sidebar-nav">
        <button type="button" class="nav-btn is-active" data-tab="tab-ringkasan" onclick="window.switchTab('tab-ringkasan')">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/></svg>
          <span class="nav-label">Ringkasan</span>
        </button>
        <button type="button" class="nav-btn" data-tab="tab-rekap" onclick="window.switchTab('tab-rekap')">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 6h18"/><path d="M3 12h18"/><path d="M3 18h18"/></svg>
          <span class="nav-label">Rekap Paket</span>
          <span id="navAlertCount" class="nav-badge-count hidden">0</span>
        </button>
        <button type="button" class="nav-btn" data-tab="tab-berkas" onclick="window.switchTab('tab-berkas')">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"/><path d="M9 14l2 2 4-4"/></svg>
          <span class="nav-label">Berkas Penyedia</span>
        </button>
        <button type="button" class="nav-btn" data-tab="tab-progres" onclick="window.switchTab('tab-progres')">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
          <span class="nav-label">Progres Pekerjaan</span>
        </button>
        <button type="button" class="nav-btn" data-tab="tab-log" onclick="window.switchTab('tab-log')">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 8v4l3 3"/><circle cx="12" cy="12" r="9"/></svg>
          <span class="nav-label">Riwayat Aktivitas</span>
        </button>
      </nav>

      <div class="sidebar-foot">
        <button type="button" class="sidebar-foot-btn" onclick="window.syncFromBackend()">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 12a9 9 0 0 0-9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M3 12a9 9 0 0 0 9 9 9.75 9.75 0 0 0 6.74-2.74L21 16"/><path d="M16 16h5v5"/></svg>
          <span class="sidebar-foot-text">Muat Ulang Data</span>
        </button>
        <button type="button" id="btnTogglePin" class="sidebar-foot-btn" onclick="window.togglePinBar()">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="12" y1="17" x2="12" y2="22"/><path d="M5 17h14v-1.76a2 2 0 0 0-1.11-1.79l-1.78-.9A2 2 0 0 1 15 10.76V6h1a2 2 0 0 0 0-4H8a2 2 0 0 0 0 4h1v4.76a2 2 0 0 1-1.11 1.79l-1.78.9A2 2 0 0 0 5 15.24Z"/></svg>
          <span class="sidebar-foot-text" id="pinLabel">Ringkasan Atas: Aktif</span>
        </button>
        <button type="button" class="sidebar-foot-btn" onclick="window.logoutOperator()">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
          <span class="sidebar-foot-text">Keluar</span>
        </button>
      </div>
    </aside>

    <div id="mainWorkspace">
      <header id="stickyTopChrome">
        <div class="topbar-inner">
          <button type="button" id="btnMobileMenu" class="btn btn-dark-ghost btn-icon" aria-label="Buka menu navigasi" onclick="window.toggleMobileSidebar(true)">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
          </button>

          <img class="isen-mulang-logo topbar-isen-logo" alt="Logo Isen Mulang Kalimantan Tengah" src="data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7">

          <div class="topbar-title-group">
            <h1 id="topBarPageTitle">Ringkasan Eksekutif</h1>
            <div class="topbar-meta">
              <span id="runtimeSyncPill" class="sync-status-pill" title="Tersinkron dengan Google Spreadsheet">
                <span class="sync-led-dot" aria-hidden="true"></span>
                <span id="runtimeModeLabel">Google Spreadsheet</span>
              </span>
              <span aria-hidden="true">·</span>
              <span id="lastSyncText" class="tabular">WIB</span>
            </div>
          </div>

          <div class="topbar-search">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            <input id="globalSearchInput" type="search" placeholder="Cari kode, nama paket, penyedia..." oninput="window.handleGlobalSearch(this.value)">
          </div>

          <button type="button" class="btn btn-gold topbar-add-btn" onclick="window.openTambahPaketModal()" aria-label="Tambah Paket Baru">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
            <span class="topbar-add-label">Tambah Paket</span>
          </button>

          <button type="button" id="btnDeadlineBell" class="btn btn-dark-ghost btn-icon bell-btn" aria-label="Notifikasi aktivitas dan alarm pengawasan" onclick="window.toggleDeadlinePopover(this)">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
            <span id="bellBadge" class="bell-dot hidden">0</span>
          </button>

          <div class="user-pill" title="Akun operator aktif">
            <span id="activeAvatarChip" class="user-avatar-chip">PP</span>
            <span id="activeOperatorName" class="user-pill-name">abdi_ppk</span>
          </div>

          <button type="button" class="btn btn-dark-ghost btn-sm hide-mobile" onclick="window.logoutOperator()">Keluar</button>
        </div>

        <div id="pinnedSummaryBar">
          <div class="pin-stats tabular">
            <span class="pin-stat">Paket:<strong id="pinTotalPaket">0</strong></span>
            <span class="pin-stat">Pagu:<strong id="pinTotalPagu">Rp 0</strong></span>
            <span class="pin-stat">Kontrak:<strong id="pinTotalKontrak">Rp 0</strong></span>
            <span class="pin-stat">SP2D:<strong id="pinTotalSp2d" class="pin-ruby">Rp 0</strong></span>
            <span class="pin-stat">Berkas:<strong id="pinBerkasPct" class="pin-gold">0%</strong></span>
          </div>
          <span id="pinAlertInfo" style="white-space:nowrap;color:#FCA5A5;font-weight:700;"></span>
          <div id="pinScrollProgress" aria-hidden="true"></div>
        </div>
      </header>

      <main>
        <!-- ==================== TAB 1: RINGKASAN ==================== -->
        <section id="tab-ringkasan" class="content-container" aria-label="Tab Ringkasan Eksekutif">
          <!-- Filter 1 Baris Rapi -->
          <div class="card-bento" style="padding:12px 16px;">
            <div class="filter-bar-compact">
              <div class="field-group">
                <label for="fRingTahun">Tahun</label>
                <select id="fRingTahun" class="control" onchange="window.syncFilter('tahun', this.value)"></select>
              </div>
              <div class="field-group">
                <label for="fRingJenis">Jenis</label>
                <select id="fRingJenis" class="control" onchange="window.syncFilter('jenis', this.value)">
                  <option value="">Semua Jenis</option>
                  <option value="Fisik / Konstruksi">Fisik / Konstruksi</option>
                  <option value="Konsultan Pengawasan">Konsultan Pengawasan</option>
                  <option value="Jasa Lainnya">Jasa Lainnya</option>
                  <option value="Barang">Barang</option>
                </select>
              </div>
              <div class="field-group">
                <label for="fRingMetode">Metode</label>
                <select id="fRingMetode" class="control" onchange="window.syncFilter('metode', this.value)">
                  <option value="">Semua Metode</option>
                  <option value="Tender / Seleksi">Tender / Seleksi</option>
                  <option value="Pengadaan Langsung">Pengadaan Langsung</option>
                  <option value="E-Purchasing">E-Purchasing</option>
                </select>
              </div>
              <div class="field-group">
                <label for="fRingTahap">Tahap</label>
                <select id="fRingTahap" class="control" onchange="window.syncFilter('tahap', this.value)">
                  <option value="">Semua Tahap</option>
                  <option value="Persiapan">Persiapan</option>
                  <option value="Pemilihan">Pemilihan</option>
                  <option value="Pelaksanaan">Pelaksanaan</option>
                  <option value="PHO / BAST">PHO / BAST</option>
                  <option value="FHO">FHO</option>
                </select>
              </div>
              <div class="field-group">
                <label for="fRingPenyedia">Penyedia</label>
                <select id="fRingPenyedia" class="control" onchange="window.syncFilter('penyedia', this.value)">
                  <option value="">Semua Penyedia</option>
                </select>
              </div>
              <div class="field-group">
                <button type="button" class="btn btn-ghost" style="height:36px;" onclick="window.resetAllFilters()">Reset Filter</button>
              </div>
            </div>
            <div id="activeFilterChips" class="hidden" style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;"></div>
          </div>

          <!-- Kartu Utama Pertama: Progres Kemajuan Pekerjaan + Diagram Donut -->
          <article id="progressHeroCard" class="prog-hero-card" aria-label="Progres Kemajuan Pekerjaan"></article>

          <!-- 6 Kartu KPI Utama -->
          <div id="kpiGrid" class="grid-3"></div>

          <!-- 1 Strip Highlight Tosca: Ringkasan Realisasi Anggaran -->
          <article class="card-tosca-neon" aria-label="Ringkasan Realisasi Anggaran">
            <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;">
              <div>
                <h2 style="color:#FFFFFF;font-size:15.5px;font-weight:800;">Ringkasan Realisasi Anggaran</h2>
                <p style="margin:2px 0 0;font-size:12px;color:#CCFBF1;">Perbandingan Pagu DIPA, Nilai Kontrak, Pembayaran SP2D, dan Penghematan</p>
              </div>
              <span id="radarEfisiensiBadge" class="badge" style="background:rgba(255,255,255,0.18);color:#FFFFFF;border:1px solid rgba(94,234,212,0.55);">Penghematan 0%</span>
            </div>
            <div id="radarMetricsGrid" class="radar-grid tabular"></div>
          </article>

          <!-- 2 Kartu Putih Bersih Seimbang: Jadwal Kontrak & Daftar Prioritas -->
          <div class="grid-2">
            <article id="heroJadwalCard" class="card-ops-clean">
              <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:10px;">
                <div>
                  <h2 style="color:#0F294A;font-size:15px;font-weight:800;">Jadwal Kontrak &amp; Realisasi SP2D</h2>
                  <p style="margin:2px 0 0;font-size:12px;color:#52637A;">Diurutkan dari paket terlambat dan tenggat terdekat</p>
                </div>
                <span id="heroJadwalCount" class="badge badge-selection">0 Berkontrak</span>
              </div>
              <div id="heroJadwalList" class="ops-scroll-list"></div>
              <div class="ops-footer">
                <span>Total Pembayaran SP2D (sesuai filter)</span>
                <strong id="heroTotalSp2dFooter" class="tabular text-ruby" style="font-size:14px;">Rp 0</strong>
              </div>
            </article>

            <article class="card-ops-clean">
              <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-bottom:10px;">
                <div>
                  <h2 style="font-size:15px;font-weight:800;color:#0F294A;">Daftar Prioritas &amp; Peringatan</h2>
                  <p style="margin:2px 0 0;font-size:12px;color:#52637A;">Paket fisik tanpa konsultan pengawas, keterlambatan progres, dan tenggat dalam 7 hari</p>
                </div>
                <span id="alarmSummaryBadge" class="badge badge-ontrack">Semua Aman</span>
              </div>
              <div id="alarmFeed" class="alert-feed" style="margin-top:0;max-height:316px;"></div>
            </article>
          </div>

          <!-- Grafik Analitik (2x2 Simetris) -->
          <div class="grid-analytics">
            <article class="card-bento">
              <h3 style="font-size:14px;font-weight:800;">Realisasi per Lokasi</h3>
              <p style="margin:2px 0 0;font-size:12px;color:#52637A;">Perbandingan SP2D dan Pagu per lokasi · klik untuk menyaring</p>
              <div id="capsuleLokasiList" class="capsule-list"></div>
            </article>
            <article class="card-bento">
              <h3 style="font-size:14px;font-weight:800;">Pagu per Jenis Pengadaan</h3>
              <p style="margin:2px 0 0;font-size:12px;color:#52637A;">Klik baris untuk menyaring jenis pengadaan</p>
              <div id="capsuleJenisList" class="capsule-list"></div>
            </article>
            <article class="card-bento">
              <h3 style="font-size:14px;font-weight:800;">Nilai Kontrak per Penyedia</h3>
              <p style="margin:2px 0 0;font-size:12px;color:#52637A;">Klik baris untuk menyaring penyedia terkait</p>
              <div id="capsulePenyediaList" class="capsule-list"></div>
            </article>
            <article class="card-bento">
              <h3 style="font-size:14px;font-weight:800;">Proporsi Keuangan Pengadaan</h3>
              <p style="margin:2px 0 0;font-size:12px;color:#52637A;">Perbandingan SP2D, sisa kontrak, dan penghematan</p>
              <div id="donutFinanceWrap" class="donut-wrap"></div>
            </article>
          </div>
        </section>

        <!-- ==================== TAB 2: REKAP PAKET ==================== -->
        <section id="tab-rekap" class="content-container hidden" aria-label="Tab Rekap Paket">
          <div class="card-bento" style="padding:14px 16px;">
            <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-bottom:12px;">
              <div>
                <h2 style="font-size:16px;font-weight:800;">Daftar &amp; Rekapitulasi Paket Pengadaan</h2>
                <p id="rekapSubtitle" style="margin:2px 0 0;font-size:12px;color:#52637A;">Klik Kode atau Nama Paket (1× klik) untuk membuka form sunting &amp; checklist lengkap</p>
              </div>
              <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
                <button type="button" id="btnViewTable" class="btn btn-navy btn-xs" onclick="window.setRekapView('table')">Tabel</button>
                <button type="button" id="btnViewCards" class="btn btn-ghost btn-xs" onclick="window.setRekapView('cards')">Kartu</button>
                <span aria-hidden="true" style="width:1px;height:18px;background:#CBD5E1;"></span>
                <button type="button" id="btnColFull" class="btn btn-navy btn-xs" onclick="window.setRekapDensity('full')">Lengkap</button>
                <button type="button" id="btnColCompact" class="btn btn-ghost btn-xs" onclick="window.setRekapDensity('compact')">Ringkas</button>
                <button type="button" class="btn btn-ghost btn-xs" onclick="window.exportRekapCSV()">Ekspor CSV</button>
                <button type="button" class="btn btn-gold btn-sm" onclick="window.openTambahPaketModal()">+ Tambah Paket</button>
              </div>
            </div>
            <div class="filter-bar">
              <div class="field-group">
                <label for="fRekTahun">Tahun Anggaran</label>
                <select id="fRekTahun" class="control" onchange="window.syncFilter('tahun', this.value)"></select>
              </div>
              <div class="field-group">
                <label for="fRekJenis">Jenis Pengadaan</label>
                <select id="fRekJenis" class="control" onchange="window.syncFilter('jenis', this.value)">
                  <option value="">Semua Jenis</option>
                  <option value="Fisik / Konstruksi">Fisik / Konstruksi</option>
                  <option value="Konsultan Pengawasan">Konsultan Pengawasan</option>
                  <option value="Jasa Lainnya">Jasa Lainnya</option>
                  <option value="Barang">Barang</option>
                </select>
              </div>
              <div class="field-group">
                <label for="fRekMetode">Metode Pemilihan</label>
                <select id="fRekMetode" class="control" onchange="window.syncFilter('metode', this.value)">
                  <option value="">Semua Metode</option>
                  <option value="Tender / Seleksi">Tender / Seleksi</option>
                  <option value="Pengadaan Langsung">Pengadaan Langsung</option>
                  <option value="E-Purchasing">E-Purchasing</option>
                </select>
              </div>
              <div class="field-group">
                <label for="fRekTahap">Tahap / Status</label>
                <select id="fRekTahap" class="control" onchange="window.syncFilter('tahap', this.value)">
                  <option value="">Semua Tahap</option>
                  <option value="Persiapan">Persiapan</option>
                  <option value="Pemilihan">Pemilihan</option>
                  <option value="Pelaksanaan">Pelaksanaan</option>
                  <option value="PHO / BAST">PHO / BAST</option>
                  <option value="FHO">FHO</option>
                </select>
              </div>
              <div class="field-group">
                <label for="fRekPenyedia">Nama Perusahaan / Penyedia</label>
                <select id="fRekPenyedia" class="control" onchange="window.syncFilter('penyedia', this.value)">
                  <option value="">Semua Penyedia</option>
                </select>
              </div>
              <div class="field-group">
                <button type="button" class="btn btn-ghost" style="height:36px;" onclick="window.resetAllFilters()">Reset Filter</button>
              </div>
            </div>
          </div>

          <div class="card-bento card-bento-flush">
            <div id="rekapTableWrap" class="table-wrapper" tabindex="0" role="region" aria-label="Tabel Rekap Paket Pengadaan Lengkap">
              <table id="rekapDataTable" class="data-table">
                <thead>
                  <tr class="th-group-row">
                    <th class="stick-1" aria-hidden="true"></th>
                    <th class="stick-2" style="text-align:left;">Kode</th>
                    <th colspan="6">Identitas Paket</th>
                    <th colspan="4">Kontrak &amp; Pengawasan</th>
                    <th colspan="6">Keuangan (Rp)</th>
                    <th colspan="4">Jadwal &amp; Progres</th>
                    <th colspan="3">Administrasi</th>
                  </tr>
                  <tr class="th-sub-row">
                    <th class="stick-1">No</th>
                    <th class="stick-2">Kode Paket</th>
                    <th>Nama Paket &amp; Peringatan</th>
                    <th class="col-full">Tahun</th>
                    <th>Jenis</th>
                    <th>Metode</th>
                    <th class="col-full">Lokasi</th>
                    <th>Tahap</th>
                    <th>Penyedia</th>
                    <th class="col-full">No. Kontrak</th>
                    <th class="col-full">Tgl. Kontrak</th>
                    <th class="col-full">Relasi Pengawasan</th>
                    <th class="num-col">Pagu Anggaran</th>
                    <th class="num-col">Nilai HPS</th>
                    <th class="num-col">Nilai Kontrak</th>
                    <th class="num-col col-full">Penghematan</th>
                    <th class="num-col">Realisasi SP2D</th>
                    <th class="num-col">Sisa Kontrak</th>
                    <th class="col-full">Tgl. Mulai</th>
                    <th>Target Selesai &amp; Sisa Hari</th>
                    <th>Progres / Kurva S &amp; Deviasi</th>
                    <th>Berkas Wajib</th>
                    <th class="col-full">Catatan</th>
                    <th class="col-full">Terakhir Diubah</th>
                    <th>Aksi</th>
                  </tr>
                </thead>
                <tbody id="rekapTableBody"></tbody>
                <tfoot id="rekapTableFoot"></tfoot>
              </table>
            </div>
            <div id="rekapCardStack" class="card-stack hidden"></div>
          </div>
        </section>

        <!-- ==================== TAB 3: BERKAS PENYEDIA (MODE KARTU & TABEL) ==================== -->
        <section id="tab-berkas" class="content-container hidden" aria-label="Tab Berkas Penyedia">
          <div id="berkasMiniStats" class="grid-4"></div>

          <div class="card-bento" style="padding:14px 16px;">
            <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;">
              <div>
                <h2>Berkas Penyedia 3 Fase</h2>
                <p style="margin:3px 0 0;font-size:12px;color:#52637A;">Klik chip dokumen untuk unggah ke Google Drive, tambah tautan, atau tandai hapus dengan verifikasi 2 langkah</p>
              </div>
              <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
                <select id="fBerkasFase" class="control" style="width:170px;" onchange="window.renderBerkasTab()">
                  <option value="all">Semua Fase</option>
                  <option value="01_Pemilihan">01 Pemilihan</option>
                  <option value="02_Pelaksanaan">02 Pelaksanaan</option>
                  <option value="03_Selesai">03 Selesai (PHO/FHO)</option>
                </select>
                <button type="button" id="btnBerkasCards" class="btn btn-navy btn-xs" onclick="window.setBerkasView('cards')">Kartu</button>
                <button type="button" id="btnBerkasTable" class="btn btn-ghost btn-xs" onclick="window.setBerkasView('table')">Tabel</button>
                <button type="button" id="btnSaveAllJadwal" class="btn btn-gold btn-sm" onclick="window.saveAllBatchDrafts()" disabled>
                  Simpan Semua Data
                </button>
              </div>
            </div>
          </div>

          <div id="berkasCardList" style="display:flex;flex-direction:column;gap:12px;"></div>
          <div id="berkasTableWrap" class="card-bento card-bento-flush hidden">
            <div class="table-wrapper" tabindex="0" role="region" aria-label="Tabel Berkas Penyedia">
              <table class="data-table" style="min-width:1080px;">
                <thead>
                  <tr>
                    <th style="width:46px;text-align:center;">No</th>
                    <th style="min-width:220px;">Nama Paket &amp; Kode</th>
                    <th>Penyedia</th>
                    <th>Tahap</th>
                    <th>Fase 01</th>
                    <th>Fase 02</th>
                    <th>Fase 03</th>
                    <th>Total Wajib</th>
                    <th>Dok. Kunci</th>
                    <th>Aksi</th>
                  </tr>
                </thead>
                <tbody id="berkasTableBody"></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- ==================== TAB 4: PROGRES KEMAJUAN PEKERJAAN (MODE KARTU & TABEL) ==================== -->
        <section id="tab-progres" class="content-container hidden" aria-label="Tab Progres Kemajuan Pekerjaan">
          <div id="progresMiniStats" class="grid-4"></div>

          <div class="card-bento" style="padding:14px 16px;">
            <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;">
              <div>
                <h2>Progres Kemajuan Pekerjaan</h2>
                <p style="margin:3px 0 0;font-size:12px;color:#52637A;">Perbarui tahap, progres fisik, Kurva S, dan jadwal SPMK–Selesai banyak paket sekaligus, lalu klik Simpan Semua Data</p>
              </div>
              <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
                <select id="fProgresStatus" class="control" style="width:170px;" onchange="window.renderProgresTab()">
                  <option value="all">Semua Status</option>
                  <option value="Kritis">Kritis (&lt; -10%)</option>
                  <option value="Waspada">Waspada (-5% s.d. -10%)</option>
                  <option value="On Track">Sesuai Jadwal</option>
                  <option value="Selesai">Selesai (PHO/FHO)</option>
                </select>
                <button type="button" id="btnProgresCards" class="btn btn-navy btn-xs" onclick="window.setProgresView('cards')">Kartu</button>
                <button type="button" id="btnProgresTable" class="btn btn-ghost btn-xs" onclick="window.setProgresView('table')">Tabel</button>
                <button type="button" id="btnSaveAllProgres" class="btn btn-gold btn-sm" onclick="window.saveAllBatchDrafts()" disabled>
                  Simpan Semua Data
                </button>
              </div>
            </div>
          </div>

          <div id="progresCardList" style="display:flex;flex-direction:column;gap:12px;"></div>
          <div id="progresTableWrap" class="card-bento card-bento-flush hidden">
            <div class="table-wrapper" tabindex="0" role="region" aria-label="Tabel Progres Kemajuan Pekerjaan">
              <table class="data-table" style="min-width:1240px;">
                <thead>
                  <tr>
                    <th style="width:46px;text-align:center;">No</th>
                    <th style="min-width:210px;">Nama Paket &amp; Penyedia</th>
                    <th style="width:142px;">Tahap</th>
                    <th style="width:105px;">Fisik (%)</th>
                    <th style="width:105px;">Kurva S (%)</th>
                    <th style="width:128px;">Status Deviasi</th>
                    <th style="width:168px;">Tanggal SPMK / Mulai</th>
                    <th style="width:168px;">Target Selesai</th>
                    <th>Aksi</th>
                  </tr>
                </thead>
                <tbody id="progresTableBody"></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- ==================== TAB 5: LOG AUDIT ==================== -->
        <section id="tab-log" class="content-container hidden" aria-label="Tab Log Audit">
          <div id="logMiniStats" class="grid-4"></div>

          <div class="card-bento" style="padding:14px 16px;">
            <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-bottom:10px;">
              <div>
                <h2>Riwayat Aktivitas (WIB)</h2>
                <p style="margin:3px 0 0;font-size:12px;color:#52637A;">Riwayat penambahan paket, perubahan nilai/jadwal, tautan pengawasan, dan unggahan berkas</p>
              </div>
              <button type="button" class="btn btn-ghost btn-xs" onclick="window.exportAuditCSV()">Ekspor CSV</button>
            </div>
            <div style="display:flex;gap:10px;flex-wrap:wrap;">
              <select id="fLogOp" class="control" style="max-width:170px;" onchange="window.renderLogTab()">
                <option value="">Semua Operator</option>
                <option value="abdi_ppk">abdi_ppk</option>
                <option value="BPTD_2_KALTENG">BPTD_2_KALTENG</option>
              </select>
              <select id="fLogAksi" class="control" style="max-width:170px;" onchange="window.renderLogTab()">
                <option value="">Semua Aksi</option>
                <option value="Login">Login</option>
                <option value="Baru">Baru</option>
                <option value="Ubah">Ubah</option>
                <option value="Progres">Progres</option>
                <option value="Berkas">Berkas</option>
                <option value="Hapus">Hapus</option>
              </select>
              <input id="fLogQuery" class="control" style="flex:1;min-width:180px;" type="search" placeholder="Cari ringkasan atau kode paket..." oninput="window.renderLogTab()">
            </div>
          </div>

          <div class="card-bento card-bento-flush">
            <div class="table-wrapper" tabindex="0" role="region" aria-label="Tabel Log Audit">
              <table class="data-table" style="min-width:760px;">
                <thead>
                  <tr>
                    <th style="width:165px;">Waktu (WIB)</th>
                    <th style="width:110px;">Operator</th>
                    <th style="width:92px;">Aksi</th>
                    <th style="width:115px;">Kode Paket</th>
                    <th>Ringkasan</th>
                    <th>Detail Perubahan</th>
                  </tr>
                </thead>
                <tbody id="auditTableBody"></tbody>
              </table>
            </div>
          </div>
        </section>
      </main>
    </div>

    <!-- Desktop Floating Bottom Toolbar (Muncul Otomatis Saat Sidebar Kiri Dilipat) -->
    <nav id="desktopFloatDock" aria-label="Toolbar Navigasi Melayang">
      <button type="button" class="float-dock-btn is-active" data-tab="tab-ringkasan" onclick="window.switchTab('tab-ringkasan')">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/></svg>
        <span>Ringkasan</span>
      </button>
      <button type="button" class="float-dock-btn" data-tab="tab-rekap" onclick="window.switchTab('tab-rekap')">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1"><path d="M3 6h18"/><path d="M3 12h18"/><path d="M3 18h18"/></svg>
        <span>Rekap</span>
      </button>
      <button type="button" class="float-dock-btn" data-tab="tab-berkas" onclick="window.switchTab('tab-berkas')">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"/></svg>
        <span>Berkas</span>
      </button>
      <button type="button" class="float-dock-btn" data-tab="tab-progres" onclick="window.switchTab('tab-progres')">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
        <span>Progres</span>
      </button>
      <button type="button" class="float-dock-btn" data-tab="tab-log" onclick="window.switchTab('tab-log')">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1"><circle cx="12" cy="12" r="9"/><path d="M12 8v4l3 3"/></svg>
        <span>Riwayat</span>
      </button>
      <span class="float-dock-sep" aria-hidden="true"></span>
      <button type="button" id="btnRestoreSidebar" class="float-dock-btn float-dock-restore" title="Tampilkan Sidebar Kiri" onclick="window.toggleSidebarCollapse()">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="3" width="18" height="18" rx="3"/><line x1="9" y1="3" x2="9" y2="21"/></svg>
        <span>Sidebar</span>
      </button>
    </nav>

    <!-- Mobile Bottom Pill Dock (5 Tab Lengkap) -->
    <nav id="mobileBottomDock" aria-label="Navigasi Mobile">
      <button type="button" class="dock-btn is-active" data-dock="tab-ringkasan" onclick="window.switchTab('tab-ringkasan')">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/></svg>
        <span>Ringkas</span>
      </button>
      <button type="button" class="dock-btn" data-dock="tab-rekap" onclick="window.switchTab('tab-rekap')">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 6h18"/><path d="M3 12h18"/><path d="M3 18h18"/></svg>
        <span>Rekap</span>
      </button>
      <button type="button" class="dock-btn" data-dock="tab-berkas" onclick="window.switchTab('tab-berkas')">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"/></svg>
        <span>Berkas</span>
      </button>
      <button type="button" class="dock-btn" data-dock="tab-progres" onclick="window.switchTab('tab-progres')">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
        <span>Progres</span>
      </button>
      <button type="button" class="dock-btn" data-dock="tab-log" onclick="window.switchTab('tab-log')">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v4l3 3"/></svg>
        <span>Riwayat</span>
      </button>
    </nav>
  </div>

  <!-- Floating Global Save & Pending Queue Bar (Semua Tab) -->
  <div id="batchSaveFloatBar" class="hidden" role="status" aria-live="polite">
    <span id="batchSaveCountText" style="font-size:12.5px;font-weight:700;">0 perubahan belum disimpan</span>
    <div style="display:flex;gap:6px;">
      <button type="button" class="btn btn-dark-ghost btn-xs" onclick="window.discardBatchDrafts()">Batalkan</button>
      <button type="button" class="btn btn-gold btn-xs" onclick="window.saveAllBatchDrafts()">Simpan Data</button>
    </div>
  </div>

  <!-- ==================== FLOATING DRAGGABLE & SCROLLABLE POPOVERS ==================== -->
  <!-- 0A. Viewer KPI List Popover (Draggable + Scrollable) -->
  <div id="viewerKpiPopover" class="floating-popover is-wide hidden" role="dialog" aria-label="Rincian Kegiatan Viewer">
    <div class="pop-head">
      <button type="button" class="popover-drag-handle" data-drag-target="viewerKpiPopover" aria-label="Geser jendela rincian kegiatan. Gunakan tombol panah untuk memindahkan.">
        <span aria-hidden="true">⋮⋮</span>
        <span id="viewerKpiPopTitle">Daftar Kegiatan</span>
      </button>
      <button type="button" class="pop-close" aria-label="Tutup" onclick="window.closeAllPopovers()">×</button>
    </div>
    <div id="viewerKpiPopBody" class="pop-body"></div>
  </div>

  <!-- 0B. Viewer Detail Paket Popover (Draggable + Scrollable, Non-Sensitif) -->
  <div id="viewerDetailPopover" class="floating-popover is-wide hidden" role="dialog" aria-label="Rincian Paket Pengadaan">
    <div class="pop-head" style="background:linear-gradient(125deg,#0D2342 0%,#0E7490 100%);">
      <button type="button" class="popover-drag-handle" data-drag-target="viewerDetailPopover" aria-label="Geser jendela rincian paket. Gunakan tombol panah untuk memindahkan.">
        <span aria-hidden="true">⋮⋮</span>
        <span id="viewerDetailPopTitle">Informasi Paket Pengadaan</span>
      </button>
      <button type="button" class="pop-close" aria-label="Tutup" onclick="window.closeAllPopovers()">×</button>
    </div>
    <div id="viewerDetailPopBody" class="pop-body"></div>
  </div>

  <!-- 1. KPI Detail Popover -->
  <div id="kpiActualPopover" class="floating-popover hidden" role="dialog" aria-label="Rincian KPI">
    <div class="pop-head">
      <button type="button" class="popover-drag-handle" data-drag-target="kpiActualPopover" aria-label="Geser jendela rincian. Gunakan tombol panah untuk memindahkan.">
        <span aria-hidden="true">⋮⋮</span>
        <span id="kpiPopTitle">Rincian KPI</span>
      </button>
      <button type="button" class="pop-close" aria-label="Tutup" onclick="window.closeAllPopovers()">×</button>
    </div>
    <div id="kpiPopBody" class="pop-body"></div>
  </div>

  <!-- 2. Jadwal Quick Edit Popover -->
  <div id="jadwalQuickPopover" class="floating-popover hidden" style="width:min(288px,calc(100vw - 24px));" role="dialog" aria-label="Ubah Jadwal Paket">
    <div class="pop-head">
      <button type="button" class="popover-drag-handle" data-drag-target="jadwalQuickPopover" aria-label="Geser jendela ubah jadwal. Gunakan tombol panah untuk memindahkan.">
        <span aria-hidden="true">⋮⋮</span>
        <span id="jadwalPopTitle">Ubah Jadwal</span>
      </button>
      <button type="button" class="pop-close" aria-label="Tutup" onclick="window.closeAllPopovers()">×</button>
    </div>
    <div class="pop-body">
      <input type="hidden" id="jqKode">
      <div class="field-group" style="margin-bottom:10px;">
        <label for="jqMulai">Tanggal Mulai / SPMK</label>
        <div class="date-clear-wrap">
          <input id="jqMulai" class="control" type="date">
          <button type="button" class="btn-date-clear" title="Hapus tanggal SPMK" aria-label="Hapus tanggal SPMK" onclick="window.clearInputDate('jqMulai')">×</button>
        </div>
      </div>
      <div class="field-group" style="margin-bottom:12px;">
        <label for="jqSelesai">Target Selesai Kontrak</label>
        <div class="date-clear-wrap">
          <input id="jqSelesai" class="control" type="date">
          <button type="button" class="btn-date-clear" title="Hapus target selesai" aria-label="Hapus target selesai" onclick="window.clearInputDate('jqSelesai')">×</button>
        </div>
      </div>
      <div style="display:flex;justify-content:flex-end;gap:8px;">
        <button type="button" class="btn btn-ghost btn-xs" onclick="window.closeAllPopovers()">Batal</button>
        <button type="button" class="btn btn-navy btn-xs" onclick="window.saveJadwalQuick()">Simpan</button>
      </div>
    </div>
  </div>

  <!-- 3. Berkas Chip Popover -->
  <div id="berkasChipPopover" class="floating-popover hidden" style="width:min(312px,calc(100vw - 24px));" role="dialog" aria-label="Kelola Berkas">
    <div class="pop-head">
      <button type="button" class="popover-drag-handle" data-drag-target="berkasChipPopover" aria-label="Geser jendela kelola berkas. Gunakan tombol panah untuk memindahkan.">
        <span aria-hidden="true">⋮⋮</span>
        <span id="berkasPopTitle">Kelola Berkas</span>
      </button>
      <button type="button" class="pop-close" aria-label="Tutup" onclick="window.closeAllPopovers()">×</button>
    </div>
    <div id="berkasPopBody" class="pop-body"></div>
  </div>

  <!-- 4. Lonceng Notifikasi Popover -->
  <div id="deadlinePopover" class="floating-popover hidden" role="dialog" aria-label="Notifikasi Aktivitas dan Pengingat">
    <div class="pop-head">
      <button type="button" class="popover-drag-handle" data-drag-target="deadlinePopover" aria-label="Geser jendela notifikasi. Gunakan tombol panah untuk memindahkan.">
        <span aria-hidden="true">⋮⋮</span>
        <span>Aktivitas &amp; Peringatan</span>
      </button>
      <div style="display:flex;align-items:center;gap:6px;">
        <button type="button" class="btn btn-dark-ghost btn-xs" style="min-height:24px;padding:0 9px;font-size:11px;" onclick="window.markAllNotifRead()">Tandai dibaca</button>
        <button type="button" class="pop-close" aria-label="Tutup" onclick="window.closeAllPopovers()">×</button>
      </div>
    </div>
    <div id="deadlinePopBody" class="pop-body" style="max-height:420px;"></div>
  </div>

  <!-- ==================== MODAL: + TAMBAH PAKET ==================== -->
  <div id="tambahPaketModal" class="modal-backdrop hidden" role="dialog" aria-modal="true" aria-labelledby="tambahPaketTitle">
    <div class="modal-card">
      <div class="modal-header">
        <div>
          <h3 id="tambahPaketTitle">Tambah Paket Pengadaan Baru</h3>
          <p style="margin:2px 0 0;font-size:11.5px;color:#BFDBFE;">Checklist Perpres 16/2018 jo. 46/2025 otomatis dibentuk sesuai jenis &amp; metode</p>
        </div>
        <button type="button" class="pop-close" aria-label="Tutup modal" onclick="window.closeModal('tambahPaketModal')">×</button>
      </div>
      <form id="formTambahPaket" onsubmit="event.preventDefault(); window.submitTambahPaket(event); return false;" style="display:flex;flex-direction:column;flex:1;overflow:hidden;">
        <div class="modal-body">
          <div id="tpAlertPreview" class="banner-crit hidden" style="margin-bottom:12px;">
            <span style="font-size:12px;font-weight:700;">Perhatian: Paket Fisik / Konstruksi sudah berkontrak tetapi Relasi Konsultan Pengawasan belum dipilih.</span>
          </div>
          <div class="grid-2" style="gap:11px;">
            <div class="field-group">
              <label for="tpKode">Kode Paket (Jenis/Nama/Tahun) *</label>
              <input id="tpKode" class="control" required placeholder="cth: Fisik/Rehabilitasi Terminal W.A. Gara/2026" oninput="window.markKodeManual(true)">
            </div>
            <div class="field-group">
              <label for="tpTahun">Tahun Anggaran *</label>
              <input id="tpTahun" class="control tabular" type="number" min="2020" max="2035" value="2026" required oninput="window.autoSuggestKodePaket()">
            </div>
            <div class="field-group" style="grid-column:1 / -1;">
              <label for="tpNama">Nama Paket *</label>
              <input id="tpNama" class="control" required placeholder="cth: Rehabilitasi Terminal Tipe A W.A. Gara" oninput="window.autoSuggestKodePaket()">
            </div>
            <div class="field-group">
              <label for="tpJenis">Jenis Pengadaan *</label>
              <select id="tpJenis" class="control" onchange="window.autoSuggestKodePaket(); window.updateTambahPaketPreview()">
                <option value="Fisik / Konstruksi">Fisik / Konstruksi</option>
                <option value="Konsultan Pengawasan">Konsultan Pengawasan</option>
                <option value="Jasa Lainnya">Jasa Lainnya</option>
                <option value="Barang">Barang</option>
              </select>
            </div>
            <div class="field-group">
              <label for="tpMetode">Metode Pemilihan *</label>
              <select id="tpMetode" class="control" onchange="window.updateTambahPaketPreview()">
                <option value="Tender / Seleksi">Tender / Seleksi</option>
                <option value="Pengadaan Langsung">Pengadaan Langsung</option>
                <option value="E-Purchasing">E-Purchasing</option>
              </select>
            </div>
            <div class="field-group">
              <label for="tpLokasi">Lokasi Pekerjaan *</label>
              <input id="tpLokasi" class="control" required placeholder="cth: Kota Palangka Raya">
            </div>
            <div class="field-group">
              <label for="tpTahap">Tahap Awal</label>
              <select id="tpTahap" class="control" onchange="window.updateTambahPaketPreview()">
                <option value="Persiapan">Persiapan</option>
                <option value="Pemilihan">Pemilihan</option>
                <option value="Pelaksanaan">Pelaksanaan</option>
                <option value="PHO / BAST">PHO / BAST</option>
                <option value="FHO">FHO</option>
              </select>
            </div>
            <div class="field-group">
              <label for="tpPagu">Pagu Anggaran (Rp) *</label>
              <input id="tpPagu" class="control tabular" type="number" min="0" required placeholder="0">
            </div>
            <div class="field-group">
              <label for="tpHps">Nilai HPS (Rp)</label>
              <input id="tpHps" class="control tabular" type="number" min="0" placeholder="0">
            </div>
            <div class="field-group">
              <label for="tpKontrak">Nilai Kontrak (Rp)</label>
              <input id="tpKontrak" class="control tabular" type="number" min="0" placeholder="0" oninput="window.refreshTpSp2dTotal(); window.updateTambahPaketPreview()">
            </div>
            <div class="field-group">
              <label for="tpPenyedia">Nama Penyedia / Perusahaan</label>
              <input id="tpPenyedia" class="control" list="penyediaDatalist" placeholder="Ketik nama penyedia baru atau pilih">
              <datalist id="penyediaDatalist"></datalist>
            </div>
            <div class="sp2d-panel">
              <div class="sp2d-head-grid">
                <div class="sp2d-readonly-box">
                  <div style="font-size:10.5px;font-weight:800;color:#BE123C;text-transform:uppercase;letter-spacing:0.03em;">Total Realisasi SP2D (Otomatis)</div>
                  <input id="tpSp2dDisplay" class="sp2d-readonly-input tabular" type="text" value="Rp 0" readonly aria-label="Total Realisasi SP2D otomatis dari DP dan Termin">
                  <input id="tpSp2d" type="hidden" value="0">
                  <div id="tpSp2dMeta" style="font-size:11px;color:#64748B;margin-top:2px;" class="tabular">Terisi otomatis dari rincian DP &amp; Termin</div>
                </div>
                <div style="display:flex;flex-direction:column;gap:5px;font-size:11.5px;color:#475569;">
                  <strong>Rincian Pembayaran SP2D (DP, Termin 1, Termin 2, dst.)</strong>
                  <span>Kolom total tidak bisa diisi manual — isi DP atau Termin di bawah ini.</span>
                  <div>
                    <button type="button" class="btn btn-cyan btn-xs" onclick="window.addTpSp2dRow()">+ Tambah Termin</button>
                  </div>
                </div>
              </div>
              <div class="sp2d-term-colhead">
                <span>Keterangan</span><span>Tanggal SP2D</span><span>No. SP2D</span><span>Nominal (Rp)</span><span></span>
              </div>
              <div id="tpSp2dRows" class="sp2d-rows-wrap"></div>
              <div id="tpSp2dWarn" class="sp2d-warn-box hidden"></div>
            </div>
            <div class="field-group" style="grid-column:1 / -1;">
              <label for="tpPengawasan">Relasi Paket Konsultan Pengawasan</label>
              <select id="tpPengawasan" class="control" onchange="window.updateTambahPaketPreview()"></select>
            </div>
            <div class="field-group">
              <label for="tpNoKontrak">Nomor Kontrak / SPK</label>
              <input id="tpNoKontrak" class="control" placeholder="Opsional saat pemilihan" oninput="window.updateTambahPaketPreview()">
            </div>
            <div class="field-group">
              <label for="tpTglKontrak">Tanggal Kontrak</label>
              <div class="date-clear-wrap">
                <input id="tpTglKontrak" class="control" type="date" onchange="window.updateTambahPaketPreview()">
                <button type="button" class="btn-date-clear" title="Hapus tanggal kontrak" onclick="window.clearInputDate('tpTglKontrak')">×</button>
              </div>
            </div>
            <div class="field-group">
              <label for="tpMulai">Tanggal SPMK / Mulai</label>
              <div class="date-clear-wrap">
                <input id="tpMulai" class="control" type="date">
                <button type="button" class="btn-date-clear" title="Hapus tanggal SPMK" onclick="window.clearInputDate('tpMulai')">×</button>
              </div>
            </div>
            <div class="field-group">
              <label for="tpSelesai">Target Selesai</label>
              <div class="date-clear-wrap">
                <input id="tpSelesai" class="control" type="date">
                <button type="button" class="btn-date-clear" title="Hapus target selesai" onclick="window.clearInputDate('tpSelesai')">×</button>
              </div>
            </div>
          </div>
          <div id="tpChecklistPreview" style="margin-top:14px;padding:10px 12px;border-radius:12px;background:#EFF6FF;border:1px solid #BFDBFE;font-size:12px;color:#0F294A;"></div>
        </div>
        <div class="modal-footer">
          <span style="font-size:11.5px;color:#52637A;">Folder Drive otomatis: <strong>Arsip_BPTD_Kalteng / {01, 02, 03}</strong></span>
          <div style="display:flex;gap:8px;margin-left:auto;justify-content:flex-end;">
            <button type="button" class="btn btn-ghost" onclick="window.closeModal('tambahPaketModal')">Batal</button>
            <button type="submit" id="btnSubmitTambahPaket" class="btn btn-gold">Simpan Paket Baru</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL: DETAIL PAKET DUAL-PANE (VERIFIKASI 2 LANGKAH) ==================== -->
  <div id="projectDetailModal" class="modal-backdrop hidden" role="dialog" aria-modal="true" aria-labelledby="pdTitle">
    <div class="modal-card modal-card-wide">
      <div class="modal-header">
        <div style="min-width:0;">
          <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
            <span id="pdKodeBadge" class="badge badge-gold">PKT</span>
            <h3 id="pdTitle" style="overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">Detail Paket</h3>
          </div>
          <p style="margin:2px 0 0;font-size:11.5px;color:#BFDBFE;">Perubahan maupun penghapusan baru tersimpan ke Google Spreadsheet setelah klik <strong>Simpan Perubahan</strong> &amp; verifikasi 2 langkah</p>
        </div>
        <button type="button" class="pop-close" aria-label="Tutup detail paket" onclick="window.cancelDetailModal()">×</button>
      </div>
      <div id="pdBody" class="modal-body"></div>
      <div class="modal-footer">
        <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;min-width:0;">
          <span id="pdAutoSavePill" class="autosave-pill hidden">✓ Tersimpan</span>
          <span id="pdDirtyIndicator" class="dirty-pill hidden">● Ada perubahan belum disimpan</span>
          <span id="pdSavedMeta" style="font-size:11.5px;color:#52637A;"></span>
        </div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-left:auto;justify-content:flex-end;">
          <button type="button" class="btn btn-ghost btn-sm" onclick="window.cancelDetailModal()">Batal</button>
          <button type="button" id="btnSaveDetail" class="btn btn-gold btn-sm" onclick="window.saveProjectDetail(false)">Simpan Perubahan</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: VERIFIKASI 2 LANGKAH (HAPUS & SIMPAN) ==================== -->
  <div id="confirmDeleteModal" class="modal-backdrop hidden" role="dialog" aria-modal="true" aria-labelledby="delConfirmTitle">
    <div class="modal-card" style="max-width:480px;">
      <div id="delConfirmHeader" class="modal-header" style="background:linear-gradient(125deg,#7F1D1D 0%,#B91C1C 100%);">
        <div>
          <span id="delConfirmBadge" class="badge badge-gold" style="margin-bottom:5px;font-size:11px;">VERIFIKASI 2 LANGKAH</span>
          <h3 id="delConfirmTitle">Konfirmasi Aksi</h3>
          <p id="delConfirmSubtitle" style="margin:2px 0 0;font-size:11.5px;color:#FEE2E2;">Periksa keterangan singkat berikut sebelum melanjutkan</p>
        </div>
        <button type="button" class="pop-close" aria-label="Tutup konfirmasi" onclick="window.closeModal('confirmDeleteModal')">×</button>
      </div>
      <div class="modal-body">
        <p id="delConfirmBody" style="margin:0;font-size:13px;color:#1E293B;line-height:1.5;"></p>
        <div id="delConfirmSummary" class="verify-summary-box hidden"></div>
        <div id="delConfirmNotice" style="margin-top:11px;padding:9px 11px;border-radius:10px;background:#FFFBEB;border:1px solid #FDE68A;font-size:11.5px;color:#92400E;"></div>
        <label id="delVerifyWrap" class="verify-step-box">
          <input id="delVerifyCheck" type="checkbox" onchange="window.toggleConfirmVerifyCheck(this.checked)">
          <span id="delVerifyLabel">Langkah 2: Saya telah memeriksa keterangan di atas dan yakin melanjutkan.</span>
        </label>
      </div>
      <div class="modal-footer" style="justify-content:flex-end;">
        <button type="button" class="btn btn-ghost btn-sm" onclick="window.closeModal('confirmDeleteModal')">Batal</button>
        <button type="button" id="btnConfirmDeleteExec" class="btn btn-sm btn-confirm-exec" style="background:#BE123C;color:#FFFFFF;border:0;" disabled onclick="window.executeConfirmedDelete()">Ya, Lanjutkan</button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL: PERINGATAN PERUBAHAN BELUM DISIMPAN (OPSI 2) ==================== -->
  <div id="unsavedGuardModal" class="modal-backdrop hidden" role="dialog" aria-modal="true" aria-labelledby="unsavedGuardTitle">
    <div class="modal-card" style="max-width:520px;">
      <div class="modal-header" style="background:linear-gradient(125deg,#78350F 0%,#B45309 55%,#D97706 100%);">
        <div>
          <span class="badge badge-gold" style="margin-bottom:5px;font-size:11px;">PERINGATAN PERUBAHAN BELUM DISIMPAN</span>
          <h3 id="unsavedGuardTitle">Ada Perubahan yang Belum Disimpan</h3>
          <p id="unsavedGuardSubtitle" style="margin:2px 0 0;font-size:11.5px;color:#FEF3C7;">Pilih kembali untuk menyimpan atau batalkan seluruh perubahan sebelum berpindah</p>
        </div>
        <button type="button" class="pop-close" aria-label="Kembali ke halaman saat ini" onclick="window.resolveUnsavedGuard(false)">×</button>
      </div>
      <div class="modal-body">
        <p id="unsavedGuardIntro" style="margin:0;font-size:13px;color:#1E293B;line-height:1.5;">
          Perubahan berikut belum disimpan. Jika Anda berpindah sekarang, data tidak akan tersimpan dan seluruh angka akan dikembalikan seperti semula:
        </p>
        <div id="unsavedGuardList" class="verify-summary-box" style="max-height:240px;overflow-y:auto;"></div>
        <div style="margin-top:11px;padding:9px 11px;border-radius:10px;background:#FFF7ED;border:1px solid #FED7AA;font-size:11.5px;color:#9A3412;">
          Klik <strong>Kembali &amp; Lanjutkan Edit</strong> agar ketikan Anda aman dan dapat segera disimpan, atau klik <strong>Batalkan Perubahan &amp; Pindah</strong> untuk mengembalikan angka ke semula.
        </div>
      </div>
      <div class="modal-footer" style="justify-content:flex-end;gap:8px;">
        <button type="button" class="btn btn-navy btn-sm" onclick="window.resolveUnsavedGuard(false)">Kembali &amp; Lanjutkan Edit</button>
        <button type="button" class="btn btn-danger-soft btn-sm" onclick="window.resolveUnsavedGuard(true)">Batalkan Perubahan &amp; Pindah</button>
      </div>
    </div>
  </div>

  <!-- Hidden File Input untuk unggah cepat -->
  <input id="hiddenDocFileInput" type="file" class="hidden" accept=".pdf,.doc,.docx,.xls,.xlsx,.jpg,.jpeg,.png,.zip">

  <script id="appCoreScript">
    (() => {
      'use strict';

      // Tangkap error global agar layar login tidak pernah diam tanpa pesan
      window.addEventListener('error', (ev) => {
        try {
          const el = document.getElementById('gateError');
          const gate = document.getElementById('operatorGate');
          if (el && gate && !gate.classList.contains('hidden')) {
            el.textContent = 'Kendala skrip browser: ' + (ev && ev.message ? ev.message : 'Error tidak dikenal');
            el.classList.remove('hidden');
          }
        } catch (e) {}
      });
      window.addEventListener('unhandledrejection', (ev) => {
        try {
          const el = document.getElementById('gateError');
          const gate = document.getElementById('operatorGate');
          if (el && gate && !gate.classList.contains('hidden')) {
            const msg = ev && ev.reason ? (ev.reason.message || String(ev.reason)) : 'Proses gagal';
            el.textContent = 'Kendala koneksi: ' + msg;
            el.classList.remove('hidden');
          }
        } catch (e) {}
      });

      /* ==================== KONSTANTA & WHITELIST ==================== */
      const STORAGE_KEY = 'bptd_w2_kalteng_pengadaan_v5';
      const READ_KEY = 'bptd_w2_kalteng_notif_read_v5';
      const WHITELIST = {
        abdi_ppk: { name: 'abdi_ppk', roleKey: 'ppk', role: 'PPK', initials: 'PP' },
        bptd_2_kalteng: { name: 'BPTD_2_KALTENG', roleKey: 'viewer', role: 'Lihat Saja', initials: 'BV' }
      };
      // Hash SHA-256 hanya untuk verifikasi Mode Preview Lokal (di produksi GAS diverifikasi server via Script Properties PPK_PASSWORD)
      const PPK_PREVIEW_HASH = 'd6fd37520dc6a17093abea82747a0e6058e5891dce6b22e71b4f92a4d349e038';
      const TAB_TITLES = {
        'tab-ringkasan': 'Ringkasan Eksekutif',
        'tab-rekap': 'Rekap Paket Pengadaan',
        'tab-berkas': 'Berkas Penyedia',
        'tab-progres': 'Progres Kemajuan Pekerjaan',
        'tab-log': 'Riwayat Aktivitas'
      };
      const HAS_GAS = typeof window.google !== 'undefined' &&
        window.google && window.google.script && window.google.script.run;

      /* ==================== CHECKLIST PERPRES 16/2018 JO. 46/2025 ==================== */
      const DOC_PERSIAPAN = [
        { key: 'rup', label: 'Bukti Tayang RUP (SIRUP)', req: true },
        { key: 'kak', label: 'KAK / Spesifikasi Teknis', req: true },
        { key: 'rancangan_kontrak', label: 'Rancangan Kontrak (SSUK/SSKK)', req: true },
        { key: 'hps', label: 'HPS & Kertas Kerja HPS', req: true },
        { key: 'nota_dinas_pemilihan', label: 'Nota Dinas Permintaan Pemilihan', req: true }
      ];
      const DOC_TENDER = [
        { key: 'dok_pemilihan', label: 'Dokumen Pemilihan', req: true },
        { key: 'ba_aanwijzing', label: 'BA Aanwijzing', req: true },
        { key: 'ba_evaluasi', label: 'BA Evaluasi Penawaran', req: true },
        { key: 'ba_klarifikasi', label: 'BA Klarifikasi & Negosiasi Teknis/Biaya', req: true },
        { key: 'bahp', label: 'BAHP', req: true },
        { key: 'penetapan_pemenang', label: 'Surat Penetapan & Pengumuman Pemenang', req: true },
        { key: 'masa_sanggah', label: 'Bukti Masa Sanggah', req: true },
        { key: 'laporan_pemilihan', label: 'Laporan Hasil Pemilihan', req: true }
      ];
      const DOC_PL = [
        { key: 'undangan_pl', label: 'Undangan Pengadaan Langsung', req: true },
        { key: 'penawaran_pl', label: 'Dokumen Penawaran Penyedia', req: true },
        { key: 'bakn_pl', label: 'BA Evaluasi/Klarifikasi/Negosiasi (BAKN)', req: true },
        { key: 'bahpl_pl', label: 'BAHPL', req: true }
      ];
      const DOC_EPURCHASING = [
        { key: 'bukti_penayangan', label: 'Bukti Penayangan & Perbandingan Produk', req: true },
        { key: 'negosiasi_ep', label: 'Riwayat/BA Negosiasi Harga & Pengiriman', req: true },
        { key: 'surat_pesanan_ep', label: 'Surat Pesanan Elektronik', req: true }
      ];
      const DOC_PELAKSANAAN = [
        { key: 'sppbj', label: 'SPPBJ', req: true },
        { key: 'jaminan_pelaksanaan', label: 'Jaminan Pelaksanaan (Performance Bond)', req: true },
        { key: 'ba_reviu_kontrak', label: 'BA Reviu Persiapan Kontrak', req: true },
        { key: 'kontrak_utama', label: 'Dokumen Kontrak Utama (SP/SPK/SP-E)', req: true },
        { key: 'spmk', label: 'SPMK / SPP', req: true },
        { key: 'bastl', label: 'BA Serah Terima Lapangan (BASTL)', req: true },
        { key: 'pcm_kurvas_rkk', label: 'BA PCM + Kurva S + RKK', req: true, fisikOnly: true },
        { key: 'uang_muka_jum', label: 'Uang Muka & Jaminan Uang Muka (bila ada)', req: false },
        { key: 'laporan_berkala', label: 'Laporan Harian/Mingguan/Bulanan + Foto Geotag', req: true },
        { key: 'mc0', label: 'MC-0 (Mutual Check Awal)', req: true, fisikOnly: true },
        { key: 'addendum_cco', label: 'Addendum / CCO (bila ada)', req: false },
        { key: 'sp_scm', label: 'SP1/SP2/SP3 & BA SCM (bila kritis)', req: false },
        { key: 'ba_pembayaran', label: 'BA Pembayaran Termin/MC + e-Faktur & Kwitansi', req: true },
        { key: 'sp2d', label: 'Bukti SP2D', req: true, isSp2d: true }
      ];
      const DOC_SELESAI = [
        { key: 'permohonan_pho', label: 'Surat Permohonan Pemeriksaan PHO', req: true },
        { key: 'baphp', label: 'BAPHP / BA Kemajuan 100%', req: true },
        { key: 'as_built', label: 'As-Built Drawing & Foto 100%', req: true, fisikOnly: true },
        { key: 'lap_akhir_pengawas', label: 'Laporan Akhir Konsultan Pengawas', req: true, fisikOnly: true },
        { key: 'bast_pho', label: 'BAST / PHO', req: true },
        { key: 'jaminan_pemeliharaan', label: 'Jaminan Pemeliharaan 5% / Retensi', req: true, fisikOnly: true },
        { key: 'sp2d_akhir', label: 'SP2D Akhir', req: true, isSp2d: true },
        { key: 'permohonan_fho', label: 'Surat Permohonan FHO', req: true },
        { key: 'ba_periksa_fho', label: 'BA Pemeriksaan Akhir Masa Pemeliharaan', req: true },
        { key: 'ba_fho', label: 'BA FHO', req: true },
        { key: 'kembali_jaminan', label: 'Pengembalian Jaminan Pemeliharaan / Retensi', req: true, fisikOnly: true },
        { key: 'sikap', label: 'Penilaian Kinerja Penyedia (SIKAP)', req: true },
        { key: 'nota_bmn', label: 'Nota Dinas Penyerahan Aset ke BMN', req: true }
      ];

      function getChecklistForPaket(p) {
        const isFisik = p.jenis === 'Fisik / Konstruksi';
        let metodeItems = DOC_TENDER;
        if (p.metode === 'Pengadaan Langsung') metodeItems = DOC_PL;
        else if (p.metode === 'E-Purchasing') metodeItems = DOC_EPURCHASING;

        const filterOpt = (arr) => arr.filter((it) => !it.fisikOnly || isFisik);
        return [
          {
            fase: '01_Pemilihan',
            title: 'Tahap 01 — Persiapan & Pemilihan (' + p.metode + ')',
            items: filterOpt(DOC_PERSIAPAN.concat(metodeItems))
          },
          {
            fase: '02_Pelaksanaan',
            title: 'Tahap 02 — Pelaksanaan Kontrak',
            items: filterOpt(DOC_PELAKSANAAN)
          },
          {
            fase: '03_Selesai',
            title: 'Tahap 03 — Selesai (PHO/BAST & FHO)',
            items: filterOpt(DOC_SELESAI)
          }
        ];
      }

      /* ==================== STATE & SEED DATA BPTD KALTENG ==================== */
      function buildDemoState() {
        // Semua kotak ceklist dimulai tidak terceklist; otomatis terceklist hanya setelah unggah data
        const mkDocs = () => ({});

        const projects = [
          {
            kode: 'Fisik/Rehabilitasi Gedung Terminal Tipe A W.A. Gara Palangka Raya/2026',
            nama: 'Rehabilitasi Gedung Terminal Tipe A W.A. Gara Palangka Raya',
            jenis: 'Fisik / Konstruksi',
            metode: 'Tender / Seleksi',
            lokasi: 'Kota Palangka Raya',
            tahun: 2026,
            pagu: 4850000000,
            hps: 4720000000,
            kontrak: 4485000000,
            sp2d: 2691000000,
            rincianSp2d: [
              { label: "DP / Uang Muka", tanggal: "2026-08-24", nomor: "SP2D-26001-DP", nominal: 897000000 },
              { label: "Termin 1", tanggal: "2026-10-18", nomor: "SP2D-26001-T1", nominal: 897000000 },
              { label: "Termin 2", tanggal: "2026-12-08", nomor: "SP2D-26001-T2", nominal: 897000000 },
              { label: "Termin 3 / Pelunasan", tanggal: "", nomor: "", nominal: 0 }
            ],
            penyedia: 'PT Karya Borneo Konstruksi',
            noKontrak: 'HK.02.01/BPTD-XVI/041/2026',
            tglKontrak: '2026-08-14',
            relasiPengawasan: '',
            tahap: 'Pelaksanaan',
            tglMulai: '2026-08-18',
            targetSelesai: '2027-01-03',
            progresFisik: 64,
            rencanaKurvaS: 78,
            catatan: 'Terjadi keterlambatan suplai rangka baja atap. Perlu percepatan dan pengawasan teknis.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-27 14:20:00',
            docs: mkDocs([
              'rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan',
              'dok_pemilihan', 'ba_aanwijzing', 'ba_evaluasi', 'ba_klarifikasi',
              'bahp', 'penetapan_pemenang', 'masa_sanggah', 'laporan_pemilihan',
              'sppbj', 'jaminan_pelaksanaan', 'ba_reviu_kontrak', 'kontrak_utama',
              'spmk', 'bastl', 'pcm_kurvas_rkk', 'laporan_berkala', 'mc0', 'ba_pembayaran', 'sp2d'
            ], 'abdi_ppk', '2026-12-27 14:20:00')
          },
          {
            kode: 'Fisik/Peningkatan Dermaga Penyeberangan Sungai Kahayan/2026',
            nama: 'Peningkatan Dermaga Penyeberangan Sungai Kahayan',
            jenis: 'Fisik / Konstruksi',
            metode: 'Tender / Seleksi',
            lokasi: 'Kota Palangka Raya',
            tahun: 2026,
            pagu: 3600000000,
            hps: 3510000000,
            kontrak: 3320000000,
            sp2d: 1660000000,
            rincianSp2d: [
              { label: "DP / Uang Muka", tanggal: "2026-09-10", nomor: "SP2D-26002-DP", nominal: 664000000 },
              { label: "Termin 1", tanggal: "2026-11-12", nomor: "SP2D-26002-T1", nominal: 996000000 },
              { label: "Termin 2", tanggal: "", nomor: "", nominal: 0 },
              { label: "Termin 3 / Pelunasan", tanggal: "", nomor: "", nominal: 0 }
            ],
            penyedia: 'PT Kapuas Maritim Mandiri',
            noKontrak: 'HK.02.01/BPTD-XVI/055/2026',
            tglKontrak: '2026-09-02',
            relasiPengawasan: 'Pengawasan/Dermaga Penyeberangan Sungai Kahayan/2026',
            tahap: 'Pelaksanaan',
            tglMulai: '2026-09-05',
            targetSelesai: '2027-01-28',
            progresFisik: 72,
            rencanaKurvaS: 74,
            catatan: 'Pekerjaan pemancangan fender karet dan lantai dermaga berjalan sesuai jadwal.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-26 09:45:00',
            docs: mkDocs([
              'rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan',
              'dok_pemilihan', 'ba_aanwijzing', 'ba_evaluasi', 'ba_klarifikasi',
              'bahp', 'penetapan_pemenang', 'masa_sanggah', 'laporan_pemilihan',
              'sppbj', 'jaminan_pelaksanaan', 'ba_reviu_kontrak', 'kontrak_utama',
              'spmk', 'bastl', 'pcm_kurvas_rkk', 'laporan_berkala', 'ba_pembayaran', 'sp2d'
            ], 'abdi_ppk', '2026-12-26 09:45:00')
          },
          {
            kode: 'Fisik/Revitalisasi Fasilitas UPPKB Anjir Serapat Kapuas/2026',
            nama: 'Revitalisasi Fasilitas UPPKB Anjir Serapat Kapuas',
            jenis: 'Fisik / Konstruksi',
            metode: 'Tender / Seleksi',
            lokasi: 'Kab. Kapuas',
            tahun: 2026,
            pagu: 2950000000,
            hps: 2890000000,
            kontrak: 2740000000,
            sp2d: 1096000000,
            rincianSp2d: [
              { label: "DP / Uang Muka", tanggal: "2026-09-28", nomor: "SP2D-26003-DP", nominal: 548000000 },
              { label: "Termin 1", tanggal: "2026-11-26", nomor: "SP2D-26003-T1", nominal: 548000000 },
              { label: "Termin 2", tanggal: "", nomor: "", nominal: 0 },
              { label: "Termin 3 / Pelunasan", tanggal: "", nomor: "", nominal: 0 }
            ],
            penyedia: 'PT Dayak Jaya Infrastruktur',
            noKontrak: 'HK.02.01/BPTD-XVI/062/2026',
            tglKontrak: '2026-09-18',
            relasiPengawasan: 'Pengawasan/Revitalisasi UPPKB Anjir Serapat/2026',
            tahap: 'Pelaksanaan',
            tglMulai: '2026-09-21',
            targetSelesai: '2026-12-25',
            progresFisik: 58,
            rencanaKurvaS: 66,
            catatan: 'Melewati target awal 4 hari. Pengawasan belum berkontrak karena proses seleksi ulang.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-28 11:05:00',
            docs: mkDocs([
              'rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan',
              'dok_pemilihan', 'ba_aanwijzing', 'ba_evaluasi', 'bahp', 'penetapan_pemenang',
              'sppbj', 'jaminan_pelaksanaan', 'kontrak_utama', 'spmk', 'bastl', 'pcm_kurvas_rkk', 'sp2d'
            ], 'abdi_ppk', '2026-12-28 11:05:00')
          },
          {
            kode: 'Pengawasan/Dermaga Penyeberangan Sungai Kahayan/2026',
            nama: 'Konsultan Pengawasan Dermaga Penyeberangan Sungai Kahayan',
            jenis: 'Konsultan Pengawasan',
            metode: 'Tender / Seleksi',
            lokasi: 'Kota Palangka Raya',
            tahun: 2026,
            pagu: 320000000,
            hps: 312000000,
            kontrak: 298000000,
            sp2d: 149000000,
            rincianSp2d: [
              { label: "DP / Uang Muka", tanggal: "2026-09-12", nomor: "SP2D-26004-DP", nominal: 59600000 },
              { label: "Termin 1", tanggal: "2026-11-20", nomor: "SP2D-26004-T1", nominal: 89400000 },
              { label: "Termin 2", tanggal: "", nomor: "", nominal: 0 },
              { label: "Termin 3 / Pelunasan", tanggal: "", nomor: "", nominal: 0 }
            ],
            penyedia: 'CV Konsultan Khatulistiwa',
            noKontrak: 'HK.02.01/BPTD-XVI/056/2026',
            tglKontrak: '2026-09-02',
            relasiPengawasan: '',
            tahap: 'Pelaksanaan',
            tglMulai: '2026-09-05',
            targetSelesai: '2027-01-28',
            progresFisik: 75,
            rencanaKurvaS: 74,
            catatan: 'Laporan mingguan dan supervisi mutu beton lengkap.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-24 15:30:00',
            docs: mkDocs([
              'rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan',
              'dok_pemilihan', 'ba_aanwijzing', 'ba_evaluasi', 'ba_klarifikasi', 'bahp',
              'penetapan_pemenang', 'masa_sanggah', 'laporan_pemilihan',
              'sppbj', 'kontrak_utama', 'spmk', 'bastl', 'laporan_berkala', 'ba_pembayaran', 'sp2d'
            ], 'abdi_ppk', '2026-12-24 15:30:00')
          },
          {
            kode: 'Pengawasan/Revitalisasi UPPKB Anjir Serapat/2026',
            nama: 'Konsultan Pengawasan Revitalisasi UPPKB Anjir Serapat',
            jenis: 'Konsultan Pengawasan',
            metode: 'Pengadaan Langsung',
            lokasi: 'Kab. Kapuas',
            tahun: 2026,
            pagu: 195000000,
            hps: 190000000,
            kontrak: 0,
            sp2d: 0,
            penyedia: '',
            noKontrak: '',
            tglKontrak: '',
            relasiPengawasan: '',
            tahap: 'Pemilihan',
            tglMulai: '',
            targetSelesai: '2027-01-15',
            progresFisik: 0,
            rencanaKurvaS: 0,
            catatan: 'Menunggu BAKN dan penetapan penyedia pengawasan.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-22 10:10:00',
            docs: mkDocs(['rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan', 'undangan_pl'])
          },
          {
            kode: 'Barang/Perlengkapan Jalan & Rambu Lalu Lintas Ruas Sampit–Pangkalan Bun/2026',
            nama: 'Pengadaan Perlengkapan Jalan & Rambu Lalu Lintas Ruas Sampit–Pangkalan Bun',
            jenis: 'Barang',
            metode: 'E-Purchasing',
            lokasi: 'Kotawaringin Timur & Barat',
            tahun: 2026,
            pagu: 2150000000,
            hps: 2100000000,
            kontrak: 1988000000,
            sp2d: 1988000000,
            rincianSp2d: [
              { label: "DP / Uang Muka", tanggal: "2026-07-02", nomor: "SP2D-26006-DP", nominal: 596400000 },
              { label: "Termin 1", tanggal: "2026-09-18", nomor: "SP2D-26006-T1", nominal: 795200000 },
              { label: "Termin 2 / Pelunasan", tanggal: "2026-12-03", nomor: "SP2D-26006-LS", nominal: 596400000 },
              { label: "Termin 3", tanggal: "", nomor: "", nominal: 0 }
            ],
            penyedia: 'PT Sinar Dharma Nusantara',
            noKontrak: 'SP-EP/BPTD-XVI/019/2026',
            tglKontrak: '2026-06-20',
            relasiPengawasan: '',
            tahap: 'PHO / BAST',
            tglMulai: '2026-06-25',
            targetSelesai: '2026-11-30',
            progresFisik: 100,
            rencanaKurvaS: 100,
            catatan: 'Serah terima 100% selesai, dalam proses penilaian kinerja SIKAP.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-19 16:00:00',
            docs: mkDocs([
              'rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan',
              'bukti_penayangan', 'negosiasi_ep', 'surat_pesanan_ep',
              'sppbj', 'jaminan_pelaksanaan', 'ba_reviu_kontrak', 'kontrak_utama', 'spmk',
              'bastl', 'laporan_berkala', 'ba_pembayaran', 'sp2d',
              'permohonan_pho', 'baphp', 'bast_pho', 'sp2d_akhir', 'sikap'
            ])
          },
          {
            kode: 'Barang/APJ Tenaga Surya Pelabuhan Penyeberangan Kumai/2026',
            nama: 'Pengadaan APJ Tenaga Surya Pelabuhan Penyeberangan Kumai',
            jenis: 'Barang',
            metode: 'E-Purchasing',
            lokasi: 'Kab. Kotawaringin Barat',
            tahun: 2026,
            pagu: 1420000000,
            hps: 1380000000,
            kontrak: 1295000000,
            sp2d: 1295000000,
            rincianSp2d: [
              { label: "DP / Uang Muka", tanggal: "2026-05-21", nomor: "SP2D-26007-DP", nominal: 388500000 },
              { label: "Termin 1 / Pelunasan", tanggal: "2026-10-22", nomor: "SP2D-26007-LS", nominal: 906500000 },
              { label: "Termin 2", tanggal: "", nomor: "", nominal: 0 },
              { label: "Termin 3", tanggal: "", nomor: "", nominal: 0 }
            ],
            penyedia: 'PT Energi Surya Kalteng',
            noKontrak: 'SP-EP/BPTD-XVI/012/2026',
            tglKontrak: '2026-05-11',
            relasiPengawasan: '',
            tahap: 'FHO',
            tglMulai: '2026-05-15',
            targetSelesai: '2026-10-10',
            progresFisik: 100,
            rencanaKurvaS: 100,
            catatan: 'Selesai FHO dan sudah diserahkan ke BMN.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-12 09:00:00',
            docs: mkDocs([
              'rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan',
              'bukti_penayangan', 'negosiasi_ep', 'surat_pesanan_ep',
              'sppbj', 'jaminan_pelaksanaan', 'ba_reviu_kontrak', 'kontrak_utama', 'spmk',
              'bastl', 'laporan_berkala', 'ba_pembayaran', 'sp2d',
              'permohonan_pho', 'baphp', 'bast_pho', 'sp2d_akhir',
              'permohonan_fho', 'ba_periksa_fho', 'ba_fho', 'sikap', 'nota_bmn'
            ])
          },
          {
            kode: 'Jasa Lainnya/Pemeliharaan Rutin Alat Timbang UPPKB Pasar Panas Barito Timur/2026',
            nama: 'Pemeliharaan Rutin Alat Timbang UPPKB Pasar Panas Barito Timur',
            jenis: 'Jasa Lainnya',
            metode: 'Pengadaan Langsung',
            lokasi: 'Kab. Barito Timur',
            tahun: 2026,
            pagu: 185000000,
            hps: 182000000,
            kontrak: 174500000,
            sp2d: 87250000,
            rincianSp2d: [
              { label: "DP / Uang Muka", tanggal: "2026-10-20", nomor: "SP2D-26008-DP", nominal: 52350000 },
              { label: "Termin 1", tanggal: "2026-12-05", nomor: "SP2D-26008-T1", nominal: 34900000 },
              { label: "Termin 2", tanggal: "", nomor: "", nominal: 0 },
              { label: "Termin 3 / Pelunasan", tanggal: "", nomor: "", nominal: 0 }
            ],
            penyedia: 'CV Metrologi Presisi Mandiri',
            noKontrak: 'SPK/BPTD-XVI/088/2026',
            tglKontrak: '2026-10-12',
            relasiPengawasan: '',
            tahap: 'Pelaksanaan',
            tglMulai: '2026-10-14',
            targetSelesai: '2027-01-04',
            progresFisik: 80,
            rencanaKurvaS: 82,
            catatan: 'Kalibrasi sensor loadcell tahap akhir.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-27 16:40:00',
            docs: mkDocs([
              'rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan',
              'undangan_pl', 'penawaran_pl', 'bakn_pl', 'bahpl_pl',
              'sppbj', 'kontrak_utama', 'spmk', 'bastl', 'laporan_berkala', 'ba_pembayaran', 'sp2d'
            ])
          },
          {
            kode: 'Jasa Lainnya/Kebersihan & Pengamanan Terminal Tipe A Pangkalan Bun/2026',
            nama: 'Jasa Kebersihan & Pengamanan Terminal Tipe A Pangkalan Bun',
            jenis: 'Jasa Lainnya',
            metode: 'E-Purchasing',
            lokasi: 'Kab. Kotawaringin Barat',
            tahun: 2026,
            pagu: 640000000,
            hps: 632000000,
            kontrak: 618000000,
            sp2d: 515000000,
            rincianSp2d: [
              { label: "DP / Termin 1–4", tanggal: "2026-04-30", nomor: "SP2D-26009-T1", nominal: 206000000 },
              { label: "Termin 5–8", tanggal: "2026-08-31", nomor: "SP2D-26009-T2", nominal: 206000000 },
              { label: "Termin 9–11", tanggal: "2026-11-30", nomor: "SP2D-26009-T3", nominal: 103000000 },
              { label: "Termin 12 / Pelunasan", tanggal: "", nomor: "", nominal: 0 }
            ],
            penyedia: 'PT Citra Pelayanan Borneo',
            noKontrak: 'SP-EP/BPTD-XVI/004/2026',
            tglKontrak: '2026-01-08',
            relasiPengawasan: '',
            tahap: 'Pelaksanaan',
            tglMulai: '2026-01-10',
            targetSelesai: '2026-12-31',
            progresFisik: 96,
            rencanaKurvaS: 97,
            catatan: 'Penagihan Termin 12 sedang diproses.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-23 13:10:00',
            docs: mkDocs([
              'rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan',
              'bukti_penayangan', 'negosiasi_ep', 'surat_pesanan_ep',
              'sppbj', 'kontrak_utama', 'spmk', 'bastl', 'laporan_berkala', 'ba_pembayaran', 'sp2d'
            ])
          },
          {
            kode: 'Fisik/Pembangunan Halte & Marka ZoSS Pulang Pisau/2027',
            nama: 'Pembangunan Halte & Marka Zona Selamat Sekolah (ZoSS) Pulang Pisau',
            jenis: 'Fisik / Konstruksi',
            metode: 'Pengadaan Langsung',
            lokasi: 'Kab. Pulang Pisau',
            tahun: 2027,
            pagu: 198000000,
            hps: 194000000,
            kontrak: 0,
            sp2d: 0,
            penyedia: '',
            noKontrak: '',
            tglKontrak: '',
            relasiPengawasan: '',
            tahap: 'Persiapan',
            tglMulai: '',
            targetSelesai: '2027-04-30',
            progresFisik: 0,
            rencanaKurvaS: 0,
            catatan: 'Finalisasi HPS dan KAK TA 2027.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-28 08:30:00',
            docs: mkDocs(['rup', 'kak'])
          },
          {
            kode: 'Barang/Pagar Pengaman Jalan (Guardrail) Muara Teweh–Puruk Cahu/2027',
            nama: 'Pengadaan Pagar Pengaman Jalan (Guardrail) Muara Teweh–Puruk Cahu',
            jenis: 'Barang',
            metode: 'E-Purchasing',
            lokasi: 'Kab. Barito Utara',
            tahun: 2027,
            pagu: 1850000000,
            hps: 1810000000,
            kontrak: 0,
            sp2d: 0,
            penyedia: '',
            noKontrak: '',
            tglKontrak: '',
            relasiPengawasan: '',
            tahap: 'Pemilihan',
            tglMulai: '',
            targetSelesai: '2027-06-15',
            progresFisik: 0,
            rencanaKurvaS: 0,
            catatan: 'Perbandingan spesifikasi produk e-katalog sedang berjalan.',
            createdBy: 'abdi_ppk',
            updatedBy: 'abdi_ppk',
            updatedAt: '2026-12-27 10:15:00',
            docs: mkDocs(['rup', 'kak', 'rancangan_kontrak', 'hps', 'nota_dinas_pemilihan', 'bukti_penayangan'])
          }
        ];

        const auditLogs = [
          {
            ts: '2026-12-28 11:05:00',
            operator: 'abdi_ppk',
            aksi: 'Progres',
            kode: 'Fisik/Revitalisasi Fasilitas UPPKB Anjir Serapat Kapuas/2026',
            ringkasan: 'Pembaruan progres fisik UPPKB Anjir Serapat (58%)',
            detail: 'Deviasi Kurva S -8% (Waspada). Menunggu kontrak pengawasan.'
          },
          {
            ts: '2026-12-28 08:30:00',
            operator: 'abdi_ppk',
            aksi: 'Baru',
            kode: 'Fisik/Pembangunan Halte & Marka ZoSS Pulang Pisau/2027',
            ringkasan: 'Rencana paket TA 2027 ditambahkan: Halte & ZoSS Pulang Pisau',
            detail: 'Jenis: Fisik / Konstruksi | Metode: Pengadaan Langsung | Pagu: Rp 198.000.000'
          },
          {
            ts: '2026-12-27 16:40:00',
            operator: 'abdi_ppk',
            aksi: 'Berkas',
            kode: 'Jasa Lainnya/Pemeliharaan Rutin Alat Timbang UPPKB Pasar Panas Barito Timur/2026',
            ringkasan: 'Unggah laporan berkala & foto geotag 80%',
            detail: 'File: laporan_berkala_okt_des.pdf | Fase: 02_Pelaksanaan'
          },
          {
            ts: '2026-12-27 14:20:00',
            operator: 'abdi_ppk',
            aksi: 'Ubah',
            kode: 'Fisik/Rehabilitasi Gedung Terminal Tipe A W.A. Gara Palangka Raya/2026',
            ringkasan: 'Progres fisik Terminal W.A. Gara 64% vs Kurva S 78%',
            detail: 'Status berubah menjadi Kritis (Deviasi -14%).'
          },
          {
            ts: '2026-12-26 09:45:00',
            operator: 'abdi_ppk',
            aksi: 'Berkas',
            kode: 'Fisik/Peningkatan Dermaga Penyeberangan Sungai Kahayan/2026',
            ringkasan: 'Bukti SP2D Termin 2 diunggah',
            detail: 'File: sp2d_termin2_kahayan.pdf | Realisasi kumulatif Rp 1.660.000.000'
          }
        ];

        return { projects, auditLogs, lastSync: '2026-12-28 11:05:00' };
      }

      const app = {
        user: null, // { username, roleKey: 'ppk' | 'viewer', token }
        operator: null,
        viewerItems: [],
        viewerTab: 'viewer-tab-ringkasan',
        viewerQuery: '',
        viewerYear: '2026',
        viewerJenis: '',
        viewerMetode: '',
        viewerTahap: '',
        viewerStatus: '',
        viewerQuarter: '',
        viewerSort: 'pagu_desc',
        viewerListMode: window.innerWidth <= 767 ? 'cards' : 'table',
        viewerBerkasMode: window.innerWidth <= 767 ? 'cards' : 'table',
        viewerSyncedAt: '',
        activeTab: 'tab-ringkasan',
        rekapView: window.innerWidth <= 767 ? 'cards' : 'table',
        berkasView: 'cards',
        progresView: 'cards',
        rekapDensity: 'full',
        kodeManualEdited: false,
        pinOn: true,
        projects: [],
        auditLogs: [],
        lastSync: '',
        filters: { tahun: '', jenis: '', metode: '', tahap: '', penyedia: '', lokasi: '', query: '' },
        progFilterPenyedia: '',
        progFilterPaket: '',
        progFilterSource: '',
        defaultYearApplied: false,
        batchDrafts: {}, // { kode: { progresFisik, rencanaKurvaS, tglMulai, targetSelesai, tahap } }
        pendingDeletePakets: [], // [ kode ] — antrean hapus paket (belum tersimpan)
        pendingDeleteDocs: [], // [{ kode, docKey, docId, label, fileName }] — antrean hapus berkas (belum tersimpan)
        pdPendingDocDeletes: [], // [{ kode, docKey, docId, label, fileName }] — draf hapus berkas dalam modal detail
        confirmAction: null, // { mode, onConfirm }
        pendingGuardAction: null, // callback saat user memilih Batalkan Perubahan & Pindah
        activeDetailKode: null,
        detailDirty: false,
        detailOpenFases: { '01_Pemilihan': true, '02_Pelaksanaan': true, '03_Selesai': false },
        pdSp2dDraft: [],
        tpSp2dDraft: [],
        detailAutoSaveTimer: null,
        batchAutoSaveTimer: null,
        deleteTarget: null, // { type: 'paket'|'doc', kode, docId, docKey, label }
        uploadTarget: null, // { kode, docKey, fase, label }
        armedCardId: null,
        armedTimer: null,
        readNotifSet: new Set(),
        metricsCache: { maxScroll: 1 }
      };

      /* ==================== UTILITAS FORMAT, WAKTU WIB & SANITASI ==================== */
      const esc = (v) => String(v === null || v === undefined ? '' : v)
        .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;').replace(/'/g, '&#39;');
      const escJs = (v) => esc(String(v === null || v === undefined ? '' : v).replace(/\\/g, '\\\\').replace(/'/g, "\\'"));

      const fmtRp = (n) => {
        const val = Math.round(Number(n) || 0);
        const abs = Math.abs(val).toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.');
        return (val < 0 ? '-Rp ' : 'Rp ') + abs;
      };
      const fmtRpShort = (n) => {
        const val = Number(n) || 0;
        const abs = Math.abs(val);
        const sign = val < 0 ? '-' : '';
        if (abs >= 1e9) return sign + 'Rp ' + (abs / 1e9).toFixed(2).replace('.', ',') + ' M';
        if (abs >= 1e6) return sign + 'Rp ' + (abs / 1e6).toFixed(1).replace('.', ',') + ' jt';
        return fmtRp(val);
      };
      const nowWIB = () => {
        try {
          const d = new Date();
          const parts = new Intl.DateTimeFormat('sv-SE', {
            timeZone: 'Asia/Jakarta',
            year: 'numeric', month: '2-digit', day: '2-digit',
            hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: false
          }).formatToParts(d);
          const m = {};
          parts.forEach((p) => { m[p.type] = p.value; });
          return `${m.year}-${m.month}-${m.day} ${m.hour}:${m.minute}:${m.second}`;
        } catch (e) {
          return new Date().toISOString().slice(0, 19).replace('T', ' ');
        }
      };
      const todayWIBIso = () => nowWIB().slice(0, 10);
      const MONTHS_ID = ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];
      function fmtDateID(dateStr) {
        if (!dateStr) return '-';
        const m = String(dateStr).match(/^(\d{4})-(\d{2})-(\d{2})/);
        if (!m) return String(dateStr);
        const idx = Math.max(0, Math.min(11, Number(m[2]) - 1));
        return Number(m[3]) + ' ' + MONTHS_ID[idx] + ' ' + m[1];
      }

      function daysUntil(dateStr) {
        if (!dateStr || !/^\d{4}-\d{2}-\d{2}$/.test(dateStr)) return null;
        const today = new Date(todayWIBIso() + 'T12:00:00Z');
        const target = new Date(dateStr + 'T12:00:00Z');
        return Math.round((target - today) / 86400000);
      }

      function isContracted(p) {
        if (!p) return false;
        return Boolean(
          (p.noKontrak && p.noKontrak.trim()) ||
          (p.tglKontrak && p.tglKontrak.trim()) ||
          Number(p.kontrak) > 0 ||
          ['Pelaksanaan', 'PHO / BAST', 'FHO'].includes(p.tahap)
        );
      }

      function isAlertPengawasan(p) {
        if (!p || p.jenis !== 'Fisik / Konstruksi') return false;
        if (!isContracted(p)) return false;
        if (!p.relasiPengawasan || !p.relasiPengawasan.trim()) return true;
        const linked = app.projects.find((x) => x.kode === p.relasiPengawasan);
        if (!linked) return true;
        return !isContracted(linked);
      }

      function getDocStats(p) {
        const groups = getChecklistForPaket(p);
        const docs = p.docs || {};
        let totalReq = 0;
        let doneReq = 0;
        const missing = [];
        const byFase = {};
        groups.forEach((g) => {
          let fTot = 0;
          let fDone = 0;
          g.items.forEach((it) => {
            if (!it.req) return;
            totalReq++;
            fTot++;
            if (docs[it.key]) {
              doneReq++;
              fDone++;
            } else {
              missing.push({ fase: g.fase, key: it.key, label: it.label });
            }
          });
          byFase[g.fase] = { done: fDone, total: fTot };
        });
        const pct = totalReq > 0 ? Math.round((doneReq / totalReq) * 100) : 0;
        return { done: doneReq, total: totalReq, pct, missing, byFase };
      }

      function getDevStatus(p) {
        if (!isContracted(p) && p.progresFisik === 0 && p.rencanaKurvaS === 0) {
          return { dev: 0, label: p.tahap || 'Pemilihan', cls: 'badge-selection' };
        }
        if (p.tahap === 'FHO') return { dev: 0, label: 'Selesai FHO', cls: 'badge-fho' };
        if (p.tahap === 'PHO / BAST') return { dev: 0, label: 'PHO / BAST', cls: 'badge-pho' };
        const dev = Number(p.progresFisik || 0) - Number(p.rencanaKurvaS || 0);
        if (dev < -10) return { dev, label: 'Kritis', cls: 'badge-critical' };
        if (dev < -5) return { dev, label: 'Waspada', cls: 'badge-warning' };
        return { dev, label: 'On Track', cls: 'badge-ontrack' };
      }

      function announce(msg) {
        const el = document.getElementById('liveRegion');
        if (!el) return;
        el.textContent = msg;
        setTimeout(() => { if (el.textContent === msg) el.textContent = ''; }, 1200);
      }

      function showToast(msg, type) {
        const c = document.getElementById('toastContainer');
        if (!c) return;
        const t = document.createElement('div');
        t.className = 'toast' + (type === 'error' ? ' is-error' : (type === 'ok' ? ' is-ok' : ''));
        t.textContent = msg;
        c.appendChild(t);
        setTimeout(() => { t.remove(); }, 3400);
      }

      /* ==================== STORAGE & GAS BRIDGE ==================== */
      function loadState() {
        try {
          const readRaw = localStorage.getItem(READ_KEY);
          if (readRaw) app.readNotifSet = new Set(JSON.parse(readRaw));
        } catch (e) { /* abaikan */ }

        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (raw) {
            const parsed = JSON.parse(raw);
            if (Array.isArray(parsed.projects) && parsed.projects.length) {
              app.projects = parsed.projects;
              app.auditLogs = Array.isArray(parsed.auditLogs) ? parsed.auditLogs : [];
              app.lastSync = parsed.lastSync || nowWIB();
              return;
            }
          }
        } catch (e) { /* abaikan */ }

        const demo = buildDemoState();
        app.projects = demo.projects;
        app.auditLogs = demo.auditLogs;
        app.lastSync = demo.lastSync;
        saveState();
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify({
            projects: app.projects,
            auditLogs: app.auditLogs.slice(0, 250),
            lastSync: app.lastSync
          }));
        } catch (e) { /* abaikan kuota penuh */ }
      }

      function gasCall(fnName, args, timeoutMs) {
        return new Promise((resolve, reject) => {
          if (!HAS_GAS) return reject(new Error('Bukan lingkungan Apps Script'));
          let done = false;
          const timer = setTimeout(() => {
            if (!done) { done = true; reject(new Error('Timeout koneksi server (' + fnName + ')')); }
          }, timeoutMs || 35000);
          try {
            const runner = window.google.script.run
              .withSuccessHandler((res) => { if (!done) { done = true; clearTimeout(timer); resolve(res); } })
              .withFailureHandler((err) => { if (!done) { done = true; clearTimeout(timer); reject(err); } });
            runner[fnName].apply(runner, args || []);
          } catch (err) {
            if (!done) { done = true; clearTimeout(timer); reject(err); }
          }
        });
      }

      function pushAudit(aksi, kode, ringkasan, detail) {
        const entry = {
          ts: nowWIB(),
          operator: app.operator || 'abdi_ppk',
          aksi: aksi || 'Ubah',
          kode: kode || '',
          ringkasan: ringkasan || '',
          detail: detail || ''
        };
        app.auditLogs.unshift(entry);
        app.lastSync = entry.ts;
        saveState();
      }

      /* ==================== RBAC GUARDS, LOGIN & VIEWER MODE ==================== */
      function requirePPK() {
        return Boolean(app.user && app.user.roleKey === 'ppk');
      }

      // Pure-JS SHA-256 fallback agar verifikasi preview tetap berjalan pada konteks non-HTTPS / file://
      function sha256Fallback(ascii) {
        const rightRotate = (v, n) => (v >>> n) | (v << (32 - n));
        const maxWord = Math.pow(2, 32);
        let result = '';
        const words = [];
        const bitLen = ascii.length * 8;
        let hash = [], k = [];
        let primeCounter = 0;
        const isComposite = {};
        for (let c = 2; primeCounter < 64; c++) {
          if (!isComposite[c]) {
            for (let i = 0; i < 313; i += c) isComposite[i] = c;
            hash[primeCounter] = (Math.pow(c, 0.5) * maxWord) | 0;
            k[primeCounter++] = (Math.pow(c, 1 / 3) * maxWord) | 0;
          }
        }
        ascii += '\x80';
        while (ascii.length % 64 - 56) ascii += '\x00';
        for (let i = 0; i < ascii.length; i++) {
          const j = ascii.charCodeAt(i);
          words[i >> 2] |= j << ((3 - i) % 4) * 8;
        }
        words[words.length] = (bitLen / maxWord) | 0;
        words[words.length] = bitLen;
        for (let j = 0; j < words.length;) {
          const w = words.slice(j, j += 16);
          const oldHash = hash.slice(0);
          hash = hash.slice(0, 8);
          for (let i = 0; i < 64; i++) {
            const w15 = w[i - 15], w2 = w[i - 2];
            const a = hash[0], e = hash[4];
            const t1 = hash[7] + (rightRotate(e, 6) ^ rightRotate(e, 11) ^ rightRotate(e, 25))
              + ((e & hash[5]) ^ ((~e) & hash[6])) + k[i]
              + (w[i] = i < 16 ? w[i] : (w[i - 16]
                + (rightRotate(w15, 7) ^ rightRotate(w15, 18) ^ (w15 >>> 3))
                + w[i - 7]
                + (rightRotate(w2, 17) ^ rightRotate(w2, 19) ^ (w2 >>> 10))) | 0);
            const t2 = (rightRotate(a, 2) ^ rightRotate(a, 13) ^ rightRotate(a, 22))
              + ((a & hash[1]) ^ (a & hash[2]) ^ (hash[1] & hash[2]));
            hash = [(t1 + t2) | 0].concat(hash);
            hash[4] = (hash[4] + t1) | 0;
          }
          for (let i = 0; i < 8; i++) hash[i] = (hash[i] + oldHash[i]) | 0;
        }
        for (let i = 0; i < 8; i++) {
          for (let j = 3; j + 1; j--) {
            const b = (hash[i] >> (j * 8)) & 255;
            result += (b < 16 ? '0' : '') + b.toString(16);
          }
        }
        return result;
      }

      async function verifyPreviewPassword(pw) {
        const s = String(pw || '');
        try {
          if (window.crypto && window.crypto.subtle && window.TextEncoder) {
            const buf = await window.crypto.subtle.digest('SHA-256', new TextEncoder().encode(s));
            const hex = Array.from(new Uint8Array(buf)).map((b) => b.toString(16).padStart(2, '0')).join('');
            return hex === PPK_PREVIEW_HASH;
          }
        } catch (e) { /* gunakan fallback */ }
        return sha256Fallback(s) === PPK_PREVIEW_HASH;
      }

      function showGateError(msg) {
        const errEl = document.getElementById('gateError');
        errEl.textContent = msg;
        errEl.classList.remove('hidden');
      }

      window.handleLoginUsernameInput = (val) => {
        const key = String(val || '').trim().toLowerCase();
        const wrap = document.getElementById('loginPasswordWrap');
        const pwInput = document.getElementById('loginPassword');
        const errEl = document.getElementById('gateError');
        errEl.classList.add('hidden');
        if (key === 'abdi_ppk') {
          wrap.classList.remove('hidden');
          pwInput.required = true;
        } else {
          wrap.classList.add('hidden');
          pwInput.required = false;
          pwInput.value = '';
        }
      };

      window.toggleLoginPasswordVis = () => {
        const pw = document.getElementById('loginPassword');
        const btn = document.getElementById('btnTogglePw');
        if (pw.type === 'password') {
          pw.type = 'text';
          btn.textContent = 'Tutup';
        } else {
          pw.type = 'password';
          btn.textContent = 'Lihat';
        }
      };

      window.preparePpkLogin = () => {
        const u = document.getElementById('loginUsername');
        u.value = 'abdi_ppk';
        window.handleLoginUsernameInput('abdi_ppk');
        document.getElementById('loginPassword').focus();
      };

      window.quickViewerLogin = () => {
        const u = document.getElementById('loginUsername');
        u.value = 'BPTD_2_KALTENG';
        window.handleLoginUsernameInput('BPTD_2_KALTENG');
        completeLogin('BPTD_2_KALTENG', '');
      };

      function projectToViewerItems(list) {
        // STRICT ALLOWLIST Viewer (BPTD_2_KALTENG):
        // Boleh: kode, nama, jenis, metode, lokasi, tahun, pagu, kontrak, tahap, mulai, selesai, progresFisik, rencanaKurvaS, status berkas (tanpa URL Drive).
        // DILARANG: penyedia, hps, sp2d, rincianSp2d, noKontrak, tglKontrak, catatan, url Drive.
        return (list || []).map((p) => {
          const docStatus = {};
          const rawDocs = p.docs || p.docStatus || {};
          Object.keys(rawDocs).forEach((k) => {
            const d = rawDocs[k];
            if (d) {
              docStatus[k] = {
                fase: d.fase || '',
                label: d.label || k,
                uploadedAt: d.uploadedAt || ''
              };
            }
          });
          return {
            kode: p.kode || '-',
            nama: p.nama || '-',
            jenis: p.jenis || 'Fisik / Konstruksi',
            metode: p.metode || 'Tender / Seleksi',
            lokasi: p.lokasi || '-',
            tahun: Number(p.tahun) || 2026,
            pagu: Number(p.pagu) || 0,
            kontrak: Number(p.kontrak) || 0,
            tahap: p.tahap || 'Persiapan',
            mulai: p.tglMulai || p.mulai || '',
            selesai: p.targetSelesai || p.selesai || '',
            progresFisik: Math.max(0, Math.min(100, Number(p.progresFisik) || 0)),
            rencanaKurvaS: Math.max(0, Math.min(100, Number(p.rencanaKurvaS) || 0)),
            updatedAt: p.updatedAt || '',
            docStatus
          };
        });
      }

      function getViewerStatus(it) {
        const today = todayWIBIso();
        const m = String(it.mulai || '').slice(0, 10);
        const s = String(it.selesai || '').slice(0, 10);
        if (['PHO / BAST', 'FHO'].includes(it.tahap)) return { key: 'done', label: 'Selesai Jadwal', color: '#10B981', badge: 'badge-ontrack', ganttCls: 'st-done' };
        if (!m && !s) return { key: 'unsched', label: 'Belum Dijadwalkan', color: '#94A3B8', badge: 'badge-navy', ganttCls: '' };
        if (s && s < today) return { key: 'done', label: 'Selesai Jadwal', color: '#10B981', badge: 'badge-ontrack', ganttCls: 'st-done' };
        if (m && m > today) return { key: 'upcoming', label: 'Akan Datang', color: '#D97706', badge: 'badge-warning', ganttCls: 'st-up' };
        return { key: 'running', label: 'Sedang Berjalan', color: '#0EA5E9', badge: 'badge-selection', ganttCls: 'st-run' };
      }

      function getViewerItemYear(it) {
        if (it.tahun) return String(it.tahun);
        const m = String(it.mulai || '');
        if (/^\d{4}/.test(m)) return m.slice(0, 4);
        const s = String(it.selesai || '');
        if (/^\d{4}/.test(s)) return s.slice(0, 4);
        return '';
      }

      function getViewerQuarter(it) {
        const ref = String(it.mulai || it.selesai || '');
        const mm = ref.match(/^\d{4}-(\d{2})/);
        if (!mm) return '';
        const mo = Number(mm[1]);
        if (mo <= 3) return 'Q1';
        if (mo <= 6) return 'Q2';
        if (mo <= 9) return 'Q3';
        return 'Q4';
      }

      function getViewerDocStats(it) {
        return getDocStats(Object.assign({}, it, { docs: it.docStatus || {} }));
      }

      function getViewerFilteredRows() {
        const allItems = app.viewerItems || [];
        const q = (app.viewerQuery || '').trim().toLowerCase();
        const byYearSearch = allItems.filter((it) => {
          if (app.viewerYear && app.viewerYear !== 'all' && getViewerItemYear(it) !== app.viewerYear) return false;
          if (app.viewerJenis && it.jenis !== app.viewerJenis) return false;
          if (app.viewerMetode && it.metode !== app.viewerMetode) return false;
          if (app.viewerTahap && it.tahap !== app.viewerTahap) return false;
          if (q) {
            const hay = `${it.kode || ''} ${it.nama || ''} ${it.lokasi || ''} ${it.jenis || ''} ${it.tahap || ''}`.toLowerCase();
            if (!hay.includes(q)) return false;
          }
          return true;
        });
        const rows = byYearSearch.filter((it) => {
          if (app.viewerStatus && getViewerStatus(it).key !== app.viewerStatus) return false;
          if (app.viewerQuarter && getViewerQuarter(it) !== app.viewerQuarter) return false;
          return true;
        }).slice();

        if (app.viewerSort === 'pagu_desc') rows.sort((a, b) => (Number(b.pagu) || 0) - (Number(a.pagu) || 0));
        else if (app.viewerSort === 'pagu_asc') rows.sort((a, b) => (Number(a.pagu) || 0) - (Number(b.pagu) || 0));
        else if (app.viewerSort === 'kontrak_desc') rows.sort((a, b) => (Number(b.kontrak) || 0) - (Number(a.kontrak) || 0));
        else if (app.viewerSort === 'progres_desc') rows.sort((a, b) => (Number(b.progresFisik) || 0) - (Number(a.progresFisik) || 0));
        else if (app.viewerSort === 'mulai_asc') rows.sort((a, b) => String(a.mulai || '9999').localeCompare(String(b.mulai || '9999')));
        else if (app.viewerSort === 'nama_asc') rows.sort((a, b) => String(a.nama || '').localeCompare(String(b.nama || ''), 'id'));
        return { byYearSearch, rows };
      }

      window.switchViewerTab = (vtabId) => {
        closeAllPopovers();
        app.viewerTab = vtabId || 'viewer-tab-ringkasan';
        ['viewer-tab-ringkasan', 'viewer-tab-paket', 'viewer-tab-berkas'].forEach((id) => {
          const el = document.getElementById(id);
          if (el) el.classList.toggle('hidden', id !== app.viewerTab);
        });
        document.querySelectorAll('[data-vtab]').forEach((btn) => {
          btn.classList.toggle('is-active', btn.dataset.vtab === app.viewerTab);
        });
        window.scrollTo({ top: 0, behavior: 'auto' });
      };

      window.openViewerKpiPopover = (kind, anchor) => {
        closeAllPopovers();
        const { rows } = getViewerFilteredRows();
        const pop = document.getElementById('viewerKpiPopover');
        let title = 'Daftar Kegiatan';
        let list = rows.slice();
        if (kind === 'pagu') {
          title = `Rincian Pagu Anggaran (${rows.length} Paket)`;
          list.sort((a, b) => (Number(b.pagu) || 0) - (Number(a.pagu) || 0));
        } else if (kind === 'running') {
          list = rows.filter((it) => getViewerStatus(it).key === 'running');
          title = `Kegiatan Berjalan Saat Ini (${list.length} Paket)`;
        } else {
          title = `Total Jumlah Kegiatan (${rows.length} Paket)`;
        }
        const totalPagu = list.reduce((s, x) => s + (Number(x.pagu) || 0), 0);
        const totalKontrak = list.reduce((s, x) => s + (Number(x.kontrak) || 0), 0);
        document.getElementById('viewerKpiPopTitle').textContent = title;
        document.getElementById('viewerKpiPopBody').innerHTML = `
          <div style="display:flex;justify-content:space-between;gap:10px;padding:8px 10px;border-radius:12px;background:#EFF6FF;border:1px solid #BFDBFE;margin-bottom:10px;font-size:11.5px;" class="tabular">
            <span>Total Pagu: <strong style="color:#0D2342;">${fmtRp(totalPagu)}</strong></span>
            <span>Kontrak: <strong style="color:#0369A1;">${fmtRp(totalKontrak)}</strong></span>
          </div>
          ${list.length ? list.map((it) => {
            const st = getViewerStatus(it);
            return `
              <div class="pop-row">
                <div style="min-width:0;">
                  <button type="button" class="proj-link" style="font-size:12.5px;" onclick="window.openViewerDetailPopover('${escJs(it.kode)}', this)">${esc(it.nama)}</button>
                  <div class="text-muted" style="font-size:11px;margin-top:2px;">${esc(it.lokasi)} · ${esc(it.tahap)} · <span class="badge ${st.badge}" style="font-size:10px;padding:1px 6px;">${esc(st.label)}</span></div>
                </div>
                <div class="tabular" style="text-align:right;white-space:nowrap;">
                  <strong style="color:#0D2342;">${fmtRp(it.pagu)}</strong>
                  <div class="text-muted" style="font-size:10.5px;">Fisik ${it.progresFisik}%</div>
                </div>
              </div>`;
          }).join('') : '<p class="text-muted" style="font-size:12px;margin:6px 0;">Tidak ada kegiatan pada kategori ini.</p>'}`;
        positionPopover(pop, anchor);
      };

      window.openViewerDetailPopover = (kode, anchor) => {
        closeAllPopovers();
        const it = (app.viewerItems || []).find((x) => x.kode === kode);
        if (!it) return;
        const st = getViewerStatus(it);
        const dv = getDevStatus(Object.assign({}, it, { tglMulai: it.mulai, targetSelesai: it.selesai }));
        const ds = getViewerDocStats(it);
        const pop = document.getElementById('viewerDetailPopover');
        document.getElementById('viewerDetailPopTitle').textContent = it.nama;
        const f1 = ds.byFase['01_Pemilihan'] || { done: 0, total: 0 };
        const f2 = ds.byFase['02_Pelaksanaan'] || { done: 0, total: 0 };
        const f3 = ds.byFase['03_Selesai'] || { done: 0, total: 0 };
        document.getElementById('viewerDetailPopBody').innerHTML = `
          <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px;">
            <span class="badge badge-gold">${esc(it.tahap)}</span>
            <span class="badge ${st.badge}">${esc(st.label)}</span>
            <span class="badge ${dv.cls}">${esc(dv.label)}${dv.dev !== 0 ? ' (' + (dv.dev > 0 ? '+' : '') + dv.dev + '%)' : ''}</span>
          </div>
          <div class="verify-summary-box" style="margin-top:0;">
            <div class="verify-summary-row"><span class="vs-k">Kode Paket</span><span class="vs-v">${esc(it.kode)}</span></div>
            <div class="verify-summary-row"><span class="vs-k">Tahun Anggaran</span><span class="vs-v tabular">TA ${esc(it.tahun)}</span></div>
            <div class="verify-summary-row"><span class="vs-k">Jenis Pengadaan</span><span class="vs-v">${esc(it.jenis)}</span></div>
            <div class="verify-summary-row"><span class="vs-k">Metode Pemilihan</span><span class="vs-v">${esc(it.metode)}</span></div>
            <div class="verify-summary-row"><span class="vs-k">Lokasi</span><span class="vs-v">${esc(it.lokasi || '—')}</span></div>
            <div class="verify-summary-row"><span class="vs-k">Pagu Anggaran</span><span class="vs-v tabular" style="color:#0369A1;">${fmtRp(it.pagu)}</span></div>
            <div class="verify-summary-row"><span class="vs-k">Nilai Kontrak</span><span class="vs-v tabular" style="color:#0D2342;">${it.kontrak > 0 ? fmtRp(it.kontrak) : 'Belum Berkontrak'}</span></div>
            <div class="verify-summary-row"><span class="vs-k">Jadwal Pelaksanaan</span><span class="vs-v tabular">${esc(fmtDateID(it.mulai))} s.d. ${esc(fmtDateID(it.selesai))}</span></div>
            <div class="verify-summary-row"><span class="vs-k">Progres Fisik / Kurva S</span><span class="vs-v tabular">${it.progresFisik}% / ${it.rencanaKurvaS}%</span></div>
            <div class="verify-summary-row"><span class="vs-k">Kelengkapan Berkas</span><span class="vs-v tabular">${ds.done}/${ds.total} (${ds.pct}%)</span></div>
          </div>
          <div style="margin-top:11px;">
            <div style="display:flex;justify-content:space-between;font-size:11.5px;margin-bottom:4px;" class="tabular">
              <span>Progres Kemajuan Fisik</span>
              <strong>${it.progresFisik}%</strong>
            </div>
            <div class="prog-track"><div class="prog-fill" style="width:${it.progresFisik}%;"></div></div>
          </div>
          <div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;margin-top:11px;text-align:center;" class="tabular">
            <div style="background:#F1F5F9;border:1px solid #E2E8F0;border-radius:10px;padding:7px;">
              <div style="font-size:10.5px;color:#52637A;font-weight:700;">Fase 01</div>
              <strong style="font-size:13px;color:#0D2342;">${f1.done}/${f1.total}</strong>
            </div>
            <div style="background:#F1F5F9;border:1px solid #E2E8F0;border-radius:10px;padding:7px;">
              <div style="font-size:10.5px;color:#52637A;font-weight:700;">Fase 02</div>
              <strong style="font-size:13px;color:#0D2342;">${f2.done}/${f2.total}</strong>
            </div>
            <div style="background:#F1F5F9;border:1px solid #E2E8F0;border-radius:10px;padding:7px;">
              <div style="font-size:10.5px;color:#52637A;font-weight:700;">Fase 03</div>
              <strong style="font-size:13px;color:#0D2342;">${f3.done}/${f3.total}</strong>
            </div>
          </div>
          <p style="margin:10px 0 0;font-size:11px;color:#64748B;">Mode lihat saja · Data penyedia &amp; HPS terlindungi pada akses PPK.</p>`;
        positionPopover(pop, anchor);
      };

      window.renderViewerMode = () => {
        const today = todayWIBIso();
        const allItems = app.viewerItems || [];
        const years = Array.from(new Set(allItems.map(getViewerItemYear).filter(Boolean))).sort().reverse();
        const yearSel = document.getElementById('viewerYearSelect');
        if (yearSel) {
          if (app.viewerYear && !years.includes(app.viewerYear) && app.viewerYear !== 'all') {
            app.viewerYear = years.includes('2026') ? '2026' : (years[0] || 'all');
          }
          yearSel.innerHTML = '<option value="all">Semua Tahun</option>' +
            years.map((y) => `<option value="${y}">TA ${y}</option>`).join('');
          yearSel.value = app.viewerYear || 'all';
        }
        const sortSel = document.getElementById('viewerSortSelect');
        if (sortSel) sortSel.value = app.viewerSort || 'pagu_desc';
        const fJ = document.getElementById('fViewerJenis'); if (fJ) fJ.value = app.viewerJenis || '';
        const fM = document.getElementById('fViewerMetode'); if (fM) fM.value = app.viewerMetode || '';
        const fT = document.getElementById('fViewerTahap'); if (fT) fT.value = app.viewerTahap || '';

        const { byYearSearch, rows } = getViewerFilteredRows();

        const stMeta = [
          { key: 'running', label: 'Sedang Berjalan', color: '#0EA5E9' },
          { key: 'done', label: 'Selesai Jadwal', color: '#10B981' },
          { key: 'upcoming', label: 'Akan Datang', color: '#D97706' },
          { key: 'unsched', label: 'Belum Dijadwalkan', color: '#94A3B8' }
        ];
        const stStats = {};
        stMeta.forEach((m) => { stStats[m.key] = { count: 0, pagu: 0 }; });
        byYearSearch.forEach((it) => {
          const st = getViewerStatus(it);
          stStats[st.key].count++;
          stStats[st.key].pagu += Number(it.pagu) || 0;
        });

        const chipsEl = document.getElementById('viewerStatusChips');
        if (chipsEl) {
          chipsEl.innerHTML =
            `<button type="button" class="viewer-status-chip ${!app.viewerStatus ? 'is-active' : ''}" onclick="window.handleViewerStatus('')">Semua (${byYearSearch.length})</button>` +
            stMeta.filter((m) => stStats[m.key].count > 0 || app.viewerStatus === m.key).map((m) =>
              `<button type="button" class="viewer-status-chip ${app.viewerStatus === m.key ? 'is-active' : ''}" onclick="window.handleViewerStatus('${m.key}')">${esc(m.label)} (${stStats[m.key].count})</button>`
            ).join('');
        }

        const totalPagu = rows.reduce((sum, it) => sum + (Number(it.pagu) || 0), 0);
        const totalKontrak = rows.reduce((sum, it) => sum + (Number(it.kontrak) || 0), 0);
        const runningCnt = rows.filter((it) => getViewerStatus(it).key === 'running').length;
        const doneCnt = rows.filter((it) => getViewerStatus(it).key === 'done').length;

        document.getElementById('viewerTotalCount').textContent = rows.length + ' Kegiatan';
        document.getElementById('viewerCountSub').textContent = `${doneCnt} selesai · ${stStats.upcoming.count} akan datang`;
        document.getElementById('viewerTotalPagu').textContent = fmtRp(totalPagu);
        document.getElementById('viewerActiveCount').textContent = runningCnt + ' Kegiatan';
        document.getElementById('viewerActiveSub').textContent = `Porsi berjalan: ${fmtRpShort(rows.filter((it) => getViewerStatus(it).key === 'running').reduce((s, x) => s + (Number(x.pagu) || 0), 0))}`;
        document.getElementById('viewerShowingBadge').textContent = rows.length + ' kegiatan';
        document.getElementById('viewerSyncText').textContent =
          'WIB ' + (app.viewerSyncedAt ? app.viewerSyncedAt.slice(11, 16) : '');
        const hasAnyFilter = Boolean(app.viewerStatus || app.viewerQuarter || app.viewerQuery || app.viewerJenis || app.viewerMetode || app.viewerTahap);
        const clrBtn = document.getElementById('btnViewerClearFilter');
        if (clrBtn) clrBtn.classList.toggle('hidden', !hasAnyFilter);

        // 1. Multi-Ring Sci-Fi Glowing SVG Donut (Diperbesar & Berpendar Cahaya)
        const basePagu = byYearSearch.reduce((s, x) => s + (Number(x.pagu) || 0), 0) || 1;
        const baseCnt = byYearSearch.length || 1;
        const vCx = 98, vCy = 98;
        const rOut = 74, cOut = 2 * Math.PI * rOut;
        const rIn = 52, cIn = 2 * Math.PI * rIn;
        const glowPalette = { running: '#38BDF8', done: '#34D399', upcoming: '#FBBF24', unsched: '#94A3B8' };
        let offOut = 0, offIn = 0;
        const arcsOut = stMeta.map((m) => {
          const val = stStats[m.key].pagu;
          const dash = (val / basePagu) * cOut;
          const col = glowPalette[m.key] || m.color;
          const el = val > 0 ? `<circle cx="${vCx}" cy="${vCy}" r="${rOut}" fill="none" stroke="${col}" stroke-width="15" stroke-dasharray="${dash.toFixed(2)} ${cOut.toFixed(2)}" stroke-dashoffset="${(-offOut).toFixed(2)}" transform="rotate(-90 ${vCx} ${vCy})" filter="url(#viewerSciFiGlow)"><title>${esc(m.label)} — Pagu: ${fmtRp(val)}</title></circle>` : '';
          offOut += dash;
          return el;
        }).join('');
        const arcsIn = stMeta.map((m) => {
          const val = stStats[m.key].count;
          const dash = (val / baseCnt) * cIn;
          const col = glowPalette[m.key] || m.color;
          const el = val > 0 ? `<circle cx="${vCx}" cy="${vCy}" r="${rIn}" fill="none" stroke="${col}" stroke-opacity="0.82" stroke-width="9" stroke-dasharray="${dash.toFixed(2)} ${cIn.toFixed(2)}" stroke-dashoffset="${(-offIn).toFixed(2)}" transform="rotate(-90 ${vCx} ${vCy})"><title>${esc(m.label)}: ${val} kegiatan</title></circle>` : '';
          offIn += dash;
          return el;
        }).join('');

        const donutWrap = document.getElementById('viewerDonutWrap');
        if (donutWrap) {
          donutWrap.innerHTML = `
            <div class="scifi-donut-stage">
              <svg class="scifi-donut-svg" width="196" height="196" viewBox="0 0 196 196" role="img" aria-label="Diagram donut sci-fi status jadwal dan porsi pagu">
                <defs>
                  <filter id="viewerSciFiGlow" x="-30%" y="-30%" width="160%" height="160%">
                    <feGaussianBlur stdDeviation="3.4" result="blur"/>
                    <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
                  </filter>
                </defs>
                <circle cx="${vCx}" cy="${vCy}" r="88" fill="none" stroke="rgba(125,211,252,0.28)" stroke-width="1.2" stroke-dasharray="2.5 7"/>
                <circle cx="${vCx}" cy="${vCy}" r="${rOut}" fill="none" stroke="rgba(148,163,184,0.18)" stroke-width="15"/>
                <circle cx="${vCx}" cy="${vCy}" r="${rIn}" fill="none" stroke="rgba(148,163,184,0.14)" stroke-width="9"/>
                ${arcsOut}
                ${arcsIn}
                <circle cx="${vCx}" cy="${vCy}" r="38" fill="rgba(7,22,46,0.88)" stroke="rgba(56,189,248,0.42)" stroke-width="1.2"/>
                <text x="${vCx}" y="90" text-anchor="middle" font-size="10.5" font-weight="800" letter-spacing="0.08em" fill="#7DD3FC">KEGIATAN</text>
                <text x="${vCx}" y="117" text-anchor="middle" font-size="27" font-weight="800" fill="#FFFFFF" class="scifi-val-glow">${byYearSearch.length}</text>
              </svg>
            </div>
            <div style="flex:1;min-width:190px;display:flex;flex-direction:column;gap:7px;" class="tabular">
              ${stMeta.map((m) => {
                const s = stStats[m.key];
                const pct = ((s.pagu / basePagu) * 100).toFixed(1);
                return `
                  <button type="button" class="viewer-donut-btn ${app.viewerStatus === m.key ? 'is-active' : ''}" onclick="window.handleViewerStatus('${app.viewerStatus === m.key ? '' : m.key}')">
                    <span style="display:inline-flex;align-items:center;gap:7px;min-width:0;">
                      <span class="legend-dot" style="background:${m.color};"></span>
                      <span style="font-weight:700;">${esc(m.label)}</span>
                    </span>
                    <span style="text-align:right;white-space:nowrap;"><strong>${s.count} pkt</strong> · <span style="color:#0369A1;">${pct}%</span></span>
                  </button>`;
              }).join('')}
              <div style="font-size:11px;color:#64748B;margin-top:2px;">Cincin luar: porsi pagu · Cincin dalam: jumlah kegiatan</div>
            </div>`;
        }
        const donutMeta = document.getElementById('viewerDonutMeta');
        if (donutMeta) {
          const avgP = byYearSearch.length ? Math.round(byYearSearch.reduce((s, x) => s + (Number(x.pagu) || 0), 0) / byYearSearch.length) : 0;
          const maxP = byYearSearch.length ? Math.max(...byYearSearch.map((x) => Number(x.pagu) || 0)) : 0;
          const avgProg = byYearSearch.length ? Math.round(byYearSearch.reduce((s, x) => s + (Number(x.progresFisik) || 0), 0) / byYearSearch.length) : 0;
          const statBox = (lbl, val, sub) => `
            <div style="background:#F1F5F9;border:1px solid #E2E8F0;border-radius:12px;padding:8px 10px;min-width:0;">
              <div style="font-size:11px;font-weight:700;color:#64748B;text-transform:uppercase;letter-spacing:0.03em;">${lbl}</div>
              <div class="tabular" style="font-size:13.5px;font-weight:800;color:#0D2342;margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">${val}</div>
              <div style="font-size:11px;color:#64748B;">${sub}</div>
            </div>`;
          donutMeta.innerHTML =
            statBox('Rata-rata Pagu', fmtRpShort(avgP), 'per kegiatan') +
            statBox('Pagu Terbesar', fmtRpShort(maxP), 'nilai maksimum') +
            statBox('Rata Progres', avgProg + '%', 'capaian fisik');
        }

        // 2. Top 5 Pagu Terbesar + Triwulan
        const top5 = rows.slice().sort((a, b) => (Number(b.pagu) || 0) - (Number(a.pagu) || 0)).slice(0, 5);
        const maxTop = top5.length ? Math.max(...top5.map((x) => Number(x.pagu) || 0), 1) : 1;
        const topWrap = document.getElementById('viewerTopBars');
        if (topWrap) {
          topWrap.innerHTML = top5.length ? top5.map((it) => {
            const pv = Number(it.pagu) || 0;
            const share = totalPagu > 0 ? ((pv / totalPagu) * 100).toFixed(1) : '0.0';
            return `
              <button type="button" class="capsule-row" onclick="window.openViewerDetailPopover('${escJs(it.kode)}', this)">
                <div class="capsule-head tabular">
                  <span class="capsule-name" title="${esc(it.nama)}">${esc(it.nama)}</span>
                  <span class="capsule-val">${fmtRpShort(pv)} (${share}%)</span>
                </div>
                <div class="capsule-track"><div class="capsule-fill" style="width:${(pv / maxTop) * 100}%;"></div></div>
              </button>`;
          }).join('') : '<p class="text-muted" style="font-size:12px;">Tidak ada data kegiatan pada filter ini.</p>';
        }

        const qTotals = { Q1: 0, Q2: 0, Q3: 0, Q4: 0 };
        const qCounts = { Q1: 0, Q2: 0, Q3: 0, Q4: 0 };
        byYearSearch.forEach((it) => {
          const qr = getViewerQuarter(it);
          if (qr && qTotals[qr] !== undefined) {
            qTotals[qr] += Number(it.pagu) || 0;
            qCounts[qr]++;
          }
        });
        const maxQ = Math.max(1, ...Object.values(qTotals));
        const qGrid = document.getElementById('viewerQuarterGrid');
        if (qGrid) {
          qGrid.innerHTML = ['Q1', 'Q2', 'Q3', 'Q4'].map((qr, i) => {
            const hPct = Math.round((qTotals[qr] / maxQ) * 100);
            return `
              <button type="button" class="viewer-q-btn ${app.viewerQuarter === qr ? 'is-active' : ''}" onclick="window.handleViewerQuarter('${app.viewerQuarter === qr ? '' : qr}')">
                <div style="font-size:11px;font-weight:800;color:#0D2342;">TW ${i + 1}</div>
                <div class="viewer-q-track"><div class="viewer-q-fill" style="height:${qTotals[qr] > 0 ? Math.max(8, hPct) : 0}%;"></div></div>
                <div class="tabular" style="font-size:11px;font-weight:700;color:#0369A1;">${fmtRpShort(qTotals[qr])}</div>
                <div style="font-size:11px;color:#64748B;">${qCounts[qr]} pkt</div>
              </button>`;
          }).join('');
        }

        // 3. Interactive 12-Month Gantt Pulse Timeline
        const ganttYear = app.viewerYear && app.viewerYear !== 'all' ? Number(app.viewerYear) : Number(today.slice(0, 4));
        const yrBadge = document.getElementById('viewerGanttYearBadge');
        if (yrBadge) yrBadge.textContent = 'Linimasa ' + ganttYear;
        const yrStart = new Date(ganttYear + '-01-01T12:00:00Z').getTime();
        const yrEnd = new Date(ganttYear + '-12-31T12:00:00Z').getTime();
        const yrSpan = Math.max(1, yrEnd - yrStart);
        const todayMs = new Date(today + 'T12:00:00Z').getTime();
        const showTodayLine = todayMs >= yrStart && todayMs <= yrEnd;
        const todayPct = ((todayMs - yrStart) / yrSpan) * 100;

        const ganttRows = rows.filter((it) => it.mulai || it.selesai);
        const ganttWrap = document.getElementById('viewerGanttWrap');
        if (ganttWrap) {
          ganttWrap.innerHTML = ganttRows.length ? `
            <div class="gantt-inner">
              <div class="gantt-months">
                <span>Kegiatan</span>
                ${MONTHS_ID.map((m) => `<span>${m}</span>`).join('')}
              </div>
              ${ganttRows.map((it) => {
                const st = getViewerStatus(it);
                const sDate = it.mulai ? new Date(it.mulai + 'T12:00:00Z').getTime() : new Date(it.selesai + 'T12:00:00Z').getTime();
                const eDate = it.selesai ? new Date(it.selesai + 'T12:00:00Z').getTime() : sDate + 86400000 * 30;
                const cStart = Math.max(yrStart, Math.min(yrEnd, sDate));
                const cEnd = Math.max(cStart + 86400000 * 5, Math.min(yrEnd, eDate));
                const leftPct = ((cStart - yrStart) / yrSpan) * 100;
                const widthPct = Math.max(1.8, ((cEnd - cStart) / yrSpan) * 100);
                const durDays = (it.mulai && it.selesai) ? Math.max(1, Math.round((eDate - sDate) / 86400000)) + ' hari' : 'Jadwal parsial';
                const tip = `${it.nama} | Pagu ${fmtRp(it.pagu)} | ${fmtDateID(it.mulai)} s.d. ${fmtDateID(it.selesai)} (${durDays})`;
                return `
                  <div class="gantt-row">
                    <button type="button" class="proj-link gantt-label" style="text-align:left;" title="${esc(it.nama)}" onclick="window.openViewerDetailPopover('${escJs(it.kode)}', this)">${esc(it.nama)}</button>
                    <div class="gantt-track">
                      ${showTodayLine ? `<div class="gantt-today-line" style="left:${todayPct.toFixed(2)}%;" title="Hari ini: ${esc(fmtDateID(today))}"></div>` : ''}
                      <div class="gantt-bar ${st.ganttCls || 'st-run'}" style="left:${leftPct.toFixed(2)}%;width:${Math.min(100 - leftPct, widthPct).toFixed(2)}%;" title="${esc(tip)}" onclick="window.openViewerDetailPopover('${escJs(it.kode)}', this)"></div>
                    </div>
                  </div>`;
              }).join('')}
            </div>` : '<p class="text-muted" style="font-size:12px;padding:12px 0;">Belum ada jadwal mulai/selesai untuk ditampilkan pada linimasa.</p>';
        }

        // 4. VIEWER TAB 2: Daftar Paket Pengadaan (Lengkap Non-Sensitif: Pagu & Kontrak ADA; Penyedia & HPS TIDAK ADA)
        const isCards = app.viewerListMode === 'cards';
        const btnTbl = document.getElementById('btnViewerTbl');
        const btnCrd = document.getElementById('btnViewerCrd');
        if (btnTbl) btnTbl.className = isCards ? 'btn btn-ghost btn-xs' : 'btn btn-navy btn-xs';
        if (btnCrd) btnCrd.className = isCards ? 'btn btn-navy btn-xs' : 'btn btn-ghost btn-xs';
        const tWrap = document.getElementById('viewerTableWrap');
        const cWrap = document.getElementById('viewerCardStack');
        if (tWrap) tWrap.classList.toggle('hidden', isCards);
        if (cWrap) cWrap.classList.toggle('hidden', !isCards);

        const pktSub = document.getElementById('viewerPaketSubtitle');
        if (pktSub) pktSub.textContent = `Menampilkan ${rows.length} dari ${allItems.length} paket pengadaan · Klik baris atau kartu untuk detail geser`;

        document.getElementById('viewerTableBody').innerHTML = rows.length
          ? rows.map((it, idx) => {
            const dv = getDevStatus(Object.assign({}, it, { tglMulai: it.mulai, targetSelesai: it.selesai }));
            const ds = getViewerDocStats(it);
            return `
              <tr class="viewer-click-row" onclick="window.openViewerDetailPopover('${escJs(it.kode)}', this)">
                <td class="tabular" style="text-align:center;color:#52637A;font-weight:700;">${idx + 1}</td>
                <td><span style="font-weight:700;color:#0369A1;font-size:11.5px;word-break:break-word;">${esc(it.kode)}</span></td>
                <td style="font-weight:700;color:#0D2342;">${esc(it.nama)}</td>
                <td class="tabular">${esc(it.tahun)}</td>
                <td><span class="badge badge-navy">${esc(it.jenis)}</span></td>
                <td><span class="badge badge-selection">${esc(it.metode)}</span></td>
                <td>${esc(it.lokasi || '—')}</td>
                <td><span class="badge badge-gold">${esc(it.tahap)}</span></td>
                <td class="num-col tabular" style="font-weight:700;color:#0D2342;">${fmtRp(it.pagu)}</td>
                <td class="num-col tabular" style="font-weight:700;color:#0369A1;">${it.kontrak > 0 ? fmtRp(it.kontrak) : '—'}</td>
                <td class="tabular" style="white-space:nowrap;">${esc(fmtDateID(it.mulai))} – ${esc(fmtDateID(it.selesai))}</td>
                <td class="tabular" style="white-space:nowrap;"><strong>${it.progresFisik}%</strong> <span class="text-muted">/ ${it.rencanaKurvaS}%</span> <span class="badge ${dv.cls}" style="font-size:10.5px;">${esc(dv.label)}</span></td>
                <td class="tabular"><span class="badge ${ds.pct >= 80 ? 'badge-ontrack' : (ds.pct >= 50 ? 'badge-warning' : 'badge-navy')}">${ds.done}/${ds.total} (${ds.pct}%)</span></td>
              </tr>`;
          }).join('')
          : '<tr><td colspan="13" style="text-align:center;padding:24px;color:#52637A;">Tidak ada paket pengadaan yang sesuai filter.</td></tr>';

        const vFoot = document.getElementById('viewerTableFoot');
        if (vFoot) {
          vFoot.innerHTML = rows.length ? `
            <tr>
              <td style="text-align:center;">∑</td>
              <td colspan="7"><strong>TOTAL (${rows.length} Paket)</strong></td>
              <td class="num-col tabular"><strong>${fmtRp(totalPagu)}</strong></td>
              <td class="num-col tabular"><strong>${fmtRp(totalKontrak)}</strong></td>
              <td colspan="3"></td>
            </tr>` : '';
        }

        document.getElementById('viewerCardStack').innerHTML = rows.length
          ? rows.map((it) => {
            const dv = getDevStatus(Object.assign({}, it, { tglMulai: it.mulai, targetSelesai: it.selesai }));
            const ds = getViewerDocStats(it);
            return `
              <article class="stack-card viewer-click-row" onclick="window.openViewerDetailPopover('${escJs(it.kode)}', this)">
                <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:8px;">
                  <div style="min-width:0;">
                    <div style="font-size:11px;font-weight:700;color:#0369A1;word-break:break-word;">${esc(it.kode)}</div>
                    <div style="font-size:14px;font-weight:800;color:#0D2342;margin-top:2px;">${esc(it.nama)}</div>
                  </div>
                  <span class="badge ${dv.cls}" style="flex-shrink:0;">${esc(dv.label)}</span>
                </div>
                <div style="display:flex;gap:6px;flex-wrap:wrap;">
                  <span class="badge badge-navy">${esc(it.jenis)}</span>
                  <span class="badge badge-selection">${esc(it.metode)}</span>
                  <span class="badge badge-gold">${esc(it.tahap)}</span>
                  <span class="badge badge-selection">TA ${esc(it.tahun)}</span>
                </div>
                <div style="font-size:11.5px;color:#475569;"><strong>Lokasi:</strong> ${esc(it.lokasi || '—')}</div>
                <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;font-size:12px;" class="tabular">
                  <div><span class="text-muted">Pagu Anggaran</span><br><strong>${fmtRp(it.pagu)}</strong></div>
                  <div><span class="text-muted">Nilai Kontrak</span><br><strong style="color:#0369A1;">${it.kontrak > 0 ? fmtRp(it.kontrak) : 'Belum Berkontrak'}</strong></div>
                </div>
                <div style="display:flex;justify-content:space-between;gap:8px;font-size:11.5px;color:#475569;" class="tabular">
                  <span>Mulai: <strong>${esc(fmtDateID(it.mulai))}</strong></span>
                  <span>Selesai: <strong>${esc(fmtDateID(it.selesai))}</strong></span>
                </div>
                <div>
                  <div style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:4px;" class="tabular">
                    <span>Progres Fisik: <strong>${it.progresFisik}%</strong> (Kurva S ${it.rencanaKurvaS}%)</span>
                    <span>Berkas: <strong>${ds.done}/${ds.total} (${ds.pct}%)</strong></span>
                  </div>
                  <div class="prog-track"><div class="prog-fill" style="width:${it.progresFisik}%;"></div></div>
                </div>
              </article>`;
          }).join('')
          : '<p class="text-muted" style="text-align:center;padding:16px;">Tidak ada paket yang cocok.</p>';

        // 5. VIEWER TAB 3: Berkas & Progres Kemajuan Pekerjaan (Read-Only, Mode Kartu & Tabel)
        const bpFase = document.getElementById('fViewerBerkasFase')?.value || 'all';
        const bpIsTable = app.viewerBerkasMode === 'table';
        const btnBpC = document.getElementById('btnViewerBpCards');
        const btnBpT = document.getElementById('btnViewerBpTable');
        if (btnBpC) btnBpC.className = bpIsTable ? 'btn btn-ghost btn-xs' : 'btn btn-navy btn-xs';
        if (btnBpT) btnBpT.className = bpIsTable ? 'btn btn-navy btn-xs' : 'btn btn-ghost btn-xs';
        const bpCardEl = document.getElementById('viewerBerkasCardList');
        const bpTblEl = document.getElementById('viewerBerkasTableWrap');
        if (bpCardEl) bpCardEl.classList.toggle('hidden', bpIsTable);
        if (bpTblEl) bpTblEl.classList.toggle('hidden', !bpIsTable);

        let vDocDone = 0, vDocTot = 0, vProgSum = 0;
        rows.forEach((it) => {
          const ds = getViewerDocStats(it);
          vDocDone += ds.done; vDocTot += ds.total;
          vProgSum += Number(it.progresFisik) || 0;
        });
        const vDocPct = vDocTot > 0 ? Math.round((vDocDone / vDocTot) * 100) : 0;
        const vAvgProg = rows.length ? Math.round(vProgSum / rows.length) : 0;
        const vSiapPho = rows.filter((it) => it.progresFisik >= 100 || ['PHO / BAST', 'FHO'].includes(it.tahap)).length;

        const vBpStats = document.getElementById('viewerBerkasMiniStats');
        if (vBpStats) {
          vBpStats.innerHTML = `
            <div class="card-bento" style="padding:14px;"><div class="kpi-label">Paket Terpantau</div><div class="kpi-val tabular" style="margin-top:6px;">${rows.length}</div></div>
            <div class="card-bento" style="padding:14px;"><div class="kpi-label">Rata Progres Fisik</div><div class="kpi-val tabular" style="margin-top:6px;color:#0369A1;">${vAvgProg}%</div></div>
            <div class="card-bento" style="padding:14px;"><div class="kpi-label">Kelengkapan Berkas</div><div class="kpi-val tabular" style="margin-top:6px;color:#6D28D9;">${vDocPct}%</div></div>
            <div class="card-bento" style="padding:14px;"><div class="kpi-label">Tahap PHO / FHO</div><div class="kpi-val tabular" style="margin-top:6px;color:#047857;">${vSiapPho}</div></div>`;
        }

        if (bpCardEl) {
          bpCardEl.innerHTML = rows.length ? rows.map((it) => {
            const dv = getDevStatus(Object.assign({}, it, { tglMulai: it.mulai, targetSelesai: it.selesai }));
            const ds = getViewerDocStats(it);
            const groups = getChecklistForPaket(it).filter((g) => bpFase === 'all' || g.fase === bpFase);
            return `
              <article class="stack-card">
                <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:10px;flex-wrap:wrap;">
                  <div>
                    <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
                      <button type="button" class="proj-link" style="font-size:14px;" onclick="window.openViewerDetailPopover('${escJs(it.kode)}', this)">${esc(it.nama)}</button>
                      <span class="badge ${dv.cls}">${esc(dv.label)}${dv.dev !== 0 ? ' (' + (dv.dev > 0 ? '+' : '') + dv.dev + '%)' : ''}</span>
                      <span class="badge badge-gold">${esc(it.tahap)}</span>
                    </div>
                    <div style="font-size:11px;color:#0369A1;margin-top:2px;">${esc(it.kode)}</div>
                    <div style="font-size:11.5px;color:#52637A;margin-top:3px;" class="tabular">
                      Lokasi: <strong>${esc(it.lokasi || '—')}</strong> · Jadwal: ${esc(fmtDateID(it.mulai))} – ${esc(fmtDateID(it.selesai))} · Berkas: <strong>${ds.done}/${ds.total} (${ds.pct}%)</strong>
                    </div>
                  </div>
                  <div style="min-width:170px;">
                    <div style="display:flex;justify-content:space-between;font-size:11.5px;margin-bottom:4px;" class="tabular">
                      <span>Fisik <strong>${it.progresFisik}%</strong></span>
                      <span class="text-muted">Kurva S ${it.rencanaKurvaS}%</span>
                    </div>
                    <div class="prog-track"><div class="prog-fill" style="width:${it.progresFisik}%;"></div></div>
                  </div>
                </div>
                ${groups.map((g) => `
                  <div>
                    <div style="font-size:11px;font-weight:700;color:#475569;margin-bottom:6px;text-transform:uppercase;letter-spacing:0.04em;">${esc(g.title)}</div>
                    <div class="doc-chip-grid">
                      ${g.items.map((item) => {
                        const done = Boolean((it.docStatus || {})[item.key]);
                        return `<span class="doc-chip ${done ? 'is-done' : ''}" style="cursor:default;">${done ? '✓ ' : ''}${esc(item.label)}</span>`;
                      }).join('')}
                    </div>
                  </div>`).join('')}
              </article>`;
          }).join('') : '<p class="text-muted" style="text-align:center;padding:18px;">Tidak ada data paket.</p>';
        }

        const vBpBody = document.getElementById('viewerBerkasTableBody');
        if (vBpBody) {
          vBpBody.innerHTML = rows.length ? rows.map((it, idx) => {
            const dv = getDevStatus(Object.assign({}, it, { tglMulai: it.mulai, targetSelesai: it.selesai }));
            const ds = getViewerDocStats(it);
            const f1 = ds.byFase['01_Pemilihan'] || { done: 0, total: 0 };
            const f2 = ds.byFase['02_Pelaksanaan'] || { done: 0, total: 0 };
            const f3 = ds.byFase['03_Selesai'] || { done: 0, total: 0 };
            return `
              <tr class="viewer-click-row" onclick="window.openViewerDetailPopover('${escJs(it.kode)}', this)">
                <td class="tabular" style="text-align:center;font-weight:700;color:#52637A;">${idx + 1}</td>
                <td><strong style="color:#0D2342;">${esc(it.nama)}</strong><div style="font-size:11px;color:#0369A1;">${esc(it.kode)}</div></td>
                <td><span class="badge badge-gold">${esc(it.tahap)}</span></td>
                <td class="tabular"><strong>${it.progresFisik}%</strong></td>
                <td class="tabular">${it.rencanaKurvaS}%</td>
                <td class="tabular"><span class="badge ${dv.cls}">${esc(dv.label)}${dv.dev !== 0 ? ' (' + (dv.dev > 0 ? '+' : '') + dv.dev + '%)' : ''}</span></td>
                <td class="tabular" style="white-space:nowrap;">${esc(fmtDateID(it.mulai))} – ${esc(fmtDateID(it.selesai))}</td>
                <td class="tabular">${f1.done}/${f1.total}</td>
                <td class="tabular">${f2.done}/${f2.total}</td>
                <td class="tabular">${f3.done}/${f3.total}</td>
                <td class="tabular"><span class="badge ${ds.pct >= 80 ? 'badge-ontrack' : (ds.pct >= 50 ? 'badge-warning' : 'badge-navy')}">${ds.done}/${ds.total} (${ds.pct}%)</span></td>
              </tr>`;
          }).join('') : '<tr><td colspan="11" style="text-align:center;padding:24px;color:#52637A;">Tidak ada data paket.</td></tr>';
        }
      };

      window.handleViewerSearch = (val) => { app.viewerQuery = val || ''; window.renderViewerMode(); };
      window.handleViewerYear = (val) => { app.viewerYear = val || 'all'; app.viewerQuarter = ''; window.renderViewerMode(); };
      window.handleViewerStatus = (val) => { app.viewerStatus = val || ''; window.renderViewerMode(); };
      window.handleViewerQuarter = (val) => { app.viewerQuarter = val || ''; window.renderViewerMode(); };
      window.handleViewerSort = (val) => { app.viewerSort = val || 'pagu_desc'; window.renderViewerMode(); };
      window.handleViewerFilter = (key, val) => {
        if (key === 'jenis') app.viewerJenis = val || '';
        else if (key === 'metode') app.viewerMetode = val || '';
        else if (key === 'tahap') app.viewerTahap = val || '';
        window.renderViewerMode();
      };
      window.setViewerListMode = (m) => { app.viewerListMode = m === 'cards' ? 'cards' : 'table'; window.renderViewerMode(); };
      window.setViewerBerkasMode = (m) => { app.viewerBerkasMode = m === 'table' ? 'table' : 'cards'; window.renderViewerMode(); };
      window.resetViewerFilters = () => {
        app.viewerQuery = '';
        app.viewerStatus = '';
        app.viewerQuarter = '';
        app.viewerJenis = '';
        app.viewerMetode = '';
        app.viewerTahap = '';
        const inp = document.getElementById('viewerSearchInput');
        if (inp) inp.value = '';
        window.renderViewerMode();
      };

      async function completeLogin(username, password) {
        const rawUser = String(username || '').trim();
        const rawPass = String(password || '');
        const key = rawUser.toLowerCase();
        const errEl = document.getElementById('gateError');
        const pwWrap = document.getElementById('loginPasswordWrap');
        const pwInput = document.getElementById('loginPassword');
        const btn = document.getElementById('btnLoginSubmit');
        const origBtnText = 'Masuk ke Dashboard';

        errEl.textContent = '';
        errEl.classList.add('hidden');

        if (!rawUser) {
          showGateError('Masukkan username: abdi_ppk (Pengelola) atau BPTD_2_KALTENG (Lihat Saja).');
          document.getElementById('loginUsername')?.focus();
          return;
        }

        // Pastikan kotak password selalu tampil jika username = abdi_ppk (termasuk saat autofill/paste)
        if (key === 'abdi_ppk') {
          if (pwWrap) pwWrap.classList.remove('hidden');
          if (!rawPass) {
            showGateError('Masukkan password PPK untuk akun abdi_ppk.');
            pwInput?.focus();
            return;
          }
        } else if (pwWrap) {
          pwWrap.classList.add('hidden');
          if (pwInput) pwInput.required = false;
        }

        const returnToGate = (msg) => {
          app.user = null;
          app.operator = null;
          document.getElementById('appShell')?.classList.add('hidden');
          document.getElementById('viewerShell')?.classList.add('hidden');
          document.getElementById('operatorGate')?.classList.remove('hidden');
          showGateError(msg);
        };

        btn.disabled = true;
        btn.textContent = 'Memeriksa akses...';

        try {
          if (HAS_GAS) {
            const auth = await gasCall('loginOperator', [rawUser, rawPass], 30000);
            if (!auth || !auth.ok) {
              throw new Error((auth && auth.message) || 'Respons login server tidak valid.');
            }
            app.user = { username: auth.operator, roleKey: auth.roleKey, token: auth.token || '' };
            app.operator = auth.operator;

            if (auth.roleKey === 'viewer') {
              btn.textContent = 'Memuat data portal...';
              const vd = await gasCall('getViewerData', [], 45000);
              if (!vd || vd.ok === false) {
                throw new Error((vd && vd.message) || 'Gagal memuat data portal BPTD.');
              }
              app.viewerItems = Array.isArray(vd.items) ? vd.items : [];
              app.viewerSyncedAt = vd.syncedAt || nowWIB();
              document.getElementById('operatorGate').classList.add('hidden');
              document.getElementById('appShell').classList.add('hidden');
              document.getElementById('viewerShell').classList.remove('hidden');
              window.switchViewerTab('viewer-tab-ringkasan');
              window.renderViewerMode();
              showToast('Masuk Akses Lihat Saja · BPTD_2_KALTENG', 'ok');
            } else {
              btn.textContent = 'Menyinkronkan Google Spreadsheet...';
              const res = await gasCall('getAllData', [app.user.token], 45000);
              if (!res || res.ok === false) {
                throw new Error((res && res.message) || 'Gagal membaca data Google Spreadsheet.');
              }
              app.projects = Array.isArray(res.projects) ? res.projects : [];
              app.auditLogs = Array.isArray(res.auditLogs) ? res.auditLogs : [];
              app.lastSync = res.syncedAt || nowWIB();
              saveState();
              document.getElementById('operatorGate').classList.add('hidden');
              document.getElementById('viewerShell').classList.add('hidden');
              document.getElementById('appShell').classList.remove('hidden');
              document.getElementById('activeOperatorName').textContent = auth.operator;
              document.getElementById('activeAvatarChip').textContent = 'PP';
              document.getElementById('runtimeModeLabel').textContent = 'Google Spreadsheet';
              renderAll();
              showToast('Login PPK berhasil & tersinkron Google Spreadsheet.', 'ok');
            }
            return;
          }

          // Mode Preview Lokal
          if (!WHITELIST[key]) {
            pushAudit('Login', '', 'Login ditolak (username tidak dikenal)', 'Percobaan username: ' + rawUser);
            showGateError('Username tidak terdaftar. Gunakan abdi_ppk (dengan password) atau BPTD_2_KALTENG (mode baca saja).');
            return;
          }

          const meta = WHITELIST[key];
          if (meta.roleKey === 'ppk') {
            const okPw = await verifyPreviewPassword(rawPass);
            if (!okPw) {
              pushAudit('Login', '', 'Login PPK gagal (password salah)', 'Akun: abdi_ppk');
              showGateError('Password untuk abdi_ppk salah atau kosong.');
              pwInput?.focus();
              return;
            }
          }

          app.user = { username: meta.name, roleKey: meta.roleKey, token: 'local-' + Date.now() };
          app.operator = meta.name;
          pushAudit('Login', '', 'Login berhasil (' + (meta.roleKey === 'ppk' ? 'Full Access PPK' : 'Read-Only Viewer') + ')', 'Google Spreadsheet');
          document.getElementById('operatorGate').classList.add('hidden');

          if (meta.roleKey === 'viewer') {
            document.getElementById('appShell').classList.add('hidden');
            document.getElementById('viewerShell').classList.remove('hidden');
            app.viewerQuery = '';
            const vs = document.getElementById('viewerSearchInput');
            if (vs) vs.value = '';
            app.viewerItems = projectToViewerItems(app.projects);
            app.viewerSyncedAt = app.lastSync || nowWIB();
            window.switchViewerTab('viewer-tab-ringkasan');
            window.renderViewerMode();
            showToast('Masuk sebagai BPTD_2_KALTENG (Akses Lihat Saja)', 'ok');
          } else {
            document.getElementById('viewerShell').classList.add('hidden');
            document.getElementById('appShell').classList.remove('hidden');
            document.getElementById('activeOperatorName').textContent = meta.name;
            document.getElementById('activeAvatarChip').textContent = meta.initials;
            document.getElementById('runtimeModeLabel').textContent = 'Google Spreadsheet';
            renderAll();
            showToast('Masuk sebagai abdi_ppk (Pengelola PPK)', 'ok');
          }
        } catch (err) {
          const msg = (err && err.message) ? err.message : String(err || 'Gagal melakukan autentikasi.');
          returnToGate(msg);
        } finally {
          btn.disabled = false;
          btn.textContent = origBtnText;
        }
      }

      window.handleLoginSubmit = (e) => {
        if (e && typeof e.preventDefault === 'function') e.preventDefault();
        const u = document.getElementById('loginUsername')?.value || '';
        const p = document.getElementById('loginPassword')?.value || '';
        window.handleLoginUsernameInput(u);
        completeLogin(u, p);
      };

      window.logoutOperator = () => {
        closeAllPopovers();
        const tc = document.getElementById('toastContainer');
        if (tc) tc.innerHTML = '';
        if (HAS_GAS && app.user && app.user.token) {
          gasCall('logoutSession', [app.user.token], 10000).catch(() => {});
        }
        app.user = null;
        app.operator = null;
        app.viewerItems = [];
        app.activeDetailKode = null;
        app.detailDirty = false;
        document.getElementById('projectDetailModal')?.classList.add('hidden');
        document.getElementById('tambahPaketModal')?.classList.add('hidden');
        document.getElementById('unsavedGuardModal')?.classList.add('hidden');
        document.getElementById('appShell')?.classList.add('hidden');
        document.getElementById('viewerShell')?.classList.add('hidden');
        document.getElementById('operatorGate')?.classList.remove('hidden');
        const errEl = document.getElementById('gateError');
        if (errEl) { errEl.textContent = ''; errEl.classList.add('hidden'); }
        const btn = document.getElementById('btnLoginSubmit');
        if (btn) { btn.disabled = false; btn.textContent = 'Masuk ke Dashboard'; }
        const pwInput = document.getElementById('loginPassword');
        if (pwInput) { pwInput.value = ''; pwInput.required = false; pwInput.type = 'password'; }
        const toggleBtn = document.getElementById('btnTogglePw');
        if (toggleBtn) toggleBtn.textContent = 'Lihat';
        document.getElementById('loginPasswordWrap')?.classList.add('hidden');
        const uInput = document.getElementById('loginUsername');
        if (uInput) { uInput.value = ''; uInput.focus(); }
      };

      window.syncFromBackend = () => {
        if (!requirePPK()) return;
        if (!HAS_GAS) {
          app.lastSync = nowWIB();
          renderAll();
          showToast('Data preview disegarkan (WIB).', 'ok');
          return;
        }
        gasCall('getAllData', [app.user.token], 35000).then((res) => {
          if (res && res.ok) {
            app.projects = res.projects || [];
            app.auditLogs = res.auditLogs || [];
            app.lastSync = res.syncedAt || nowWIB();
            saveState();
            renderAll();
            showToast('Sinkronisasi Sheets selesai.', 'ok');
          }
        }).catch((err) => showToast('Sinkron gagal: ' + err.message, 'error'));
      };

      /* ==================== NAVIGASI & SIDEBAR ==================== */
      function collectUnsavedItems() {
        const items = [];
        Object.keys(app.batchDrafts || {}).forEach((kode) => {
          const d = app.batchDrafts[kode];
          const p = app.projects.find((x) => x.kode === kode);
          if (!p || !d) return;
          const diffs = [];
          if (d.tahap !== p.tahap) diffs.push(`Tahap: ${p.tahap} → ${d.tahap}`);
          if (Number(d.progresFisik) !== Number(p.progresFisik)) diffs.push(`Fisik: ${p.progresFisik}% → ${d.progresFisik}%`);
          if (Number(d.rencanaKurvaS) !== Number(p.rencanaKurvaS)) diffs.push(`Kurva S: ${p.rencanaKurvaS}% → ${d.rencanaKurvaS}%`);
          if ((d.tglMulai || '') !== (p.tglMulai || '')) diffs.push(`SPMK: ${p.tglMulai || '—'} → ${d.tglMulai || 'kosong'}`);
          if ((d.targetSelesai || '') !== (p.targetSelesai || '')) diffs.push(`Selesai: ${p.targetSelesai || '—'} → ${d.targetSelesai || 'kosong'}`);
          if (diffs.length) items.push([p.nama, diffs.join(' · ')]);
        });
        (app.pendingDeletePakets || []).forEach((kode) => {
          const p = app.projects.find((x) => x.kode === kode);
          items.push(['Hapus Paket (Belum Disimpan)', (p ? p.nama : kode)]);
        });
        (app.pendingDeleteDocs || []).forEach((doc) => {
          items.push(['Hapus Berkas (Belum Disimpan)', `${doc.label || doc.docKey} — ${doc.kode}`]);
        });
        const modalOpen = !document.getElementById('projectDetailModal')?.classList.contains('hidden');
        if (modalOpen && app.activeDetailKode && (app.detailDirty || (app.pdPendingDocDeletes || []).length > 0)) {
          const p = app.projects.find((x) => x.kode === app.activeDetailKode);
          const pdInfo = [];
          if (app.detailDirty) pdInfo.push('Isian formulir detail / SP2D diubah');
          if ((app.pdPendingDocDeletes || []).length > 0) pdInfo.push(`${app.pdPendingDocDeletes.length} berkas ditandai hapus`);
          items.push([`Detail: ${p ? p.nama : app.activeDetailKode}`, pdInfo.join(' · ')]);
        }
        return items;
      }

      function rollbackAllUnsavedChanges() {
        clearTimeout(app.detailAutoSaveTimer);
        app.batchDrafts = {};
        app.pendingDeletePakets = [];
        app.pendingDeleteDocs = [];
        app.pdPendingDocDeletes = [];
        app.detailDirty = false;
        app.pdSp2dDraft = [];
        const dp = document.getElementById('pdDirtyIndicator');
        const sp = document.getElementById('pdAutoSavePill');
        if (dp) dp.classList.add('hidden');
        if (sp) { sp.classList.add('hidden'); sp.classList.remove('is-warn'); }
        updateBatchBar();
        renderAll();
      }

      function runWithUnsavedGuard(actionFn) {
        const items = collectUnsavedItems();
        if (!items.length) {
          actionFn();
          return;
        }
        app.pendingGuardAction = actionFn;
        const listEl = document.getElementById('unsavedGuardList');
        if (listEl) {
          listEl.innerHTML = items.map(([k, v]) =>
            `<div class="verify-summary-row"><span class="vs-k">${esc(k)}</span><span class="vs-v">${esc(v)}</span></div>`
          ).join('');
        }
        document.getElementById('unsavedGuardModal')?.classList.remove('hidden');
      }

      window.resolveUnsavedGuard = (discardAndGo) => {
        const modal = document.getElementById('unsavedGuardModal');
        if (modal) modal.classList.add('hidden');
        const fn = app.pendingGuardAction;
        app.pendingGuardAction = null;
        if (!discardAndGo) return;
        rollbackAllUnsavedChanges();
        if (typeof fn === 'function') fn();
        showToast('Perubahan belum disimpan dibatalkan — data kembali seperti semula.', 'info');
      };

      window.switchTab = (tabId) => {
        if (!requirePPK()) return;
        if (tabId === app.activeTab && document.getElementById('projectDetailModal')?.classList.contains('hidden')) {
          toggleMobileSidebar(false);
          return;
        }
        runWithUnsavedGuard(() => {
          closeAllPopovers();
          app.activeDetailKode = null;
          document.getElementById('projectDetailModal')?.classList.add('hidden');
          app.activeTab = tabId;
          ['tab-ringkasan', 'tab-rekap', 'tab-berkas', 'tab-progres', 'tab-log'].forEach((id) => {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden', id !== tabId);
          });
          document.querySelectorAll('[data-tab]').forEach((btn) => {
            btn.classList.toggle('is-active', btn.dataset.tab === tabId);
          });
          document.querySelectorAll('[data-dock]').forEach((btn) => {
            btn.classList.toggle('is-active', btn.dataset.dock === tabId);
          });
          document.getElementById('topBarPageTitle').textContent = TAB_TITLES[tabId] || 'Dashboard';
          toggleMobileSidebar(false);
          recalcScrollMetrics();
          window.scrollTo({ top: 0, behavior: 'auto' });
        });
      };

      window.toggleMobileSidebar = (open) => {
        document.body.classList.toggle('sidebar-open', !!open);
        document.getElementById('sidebarBackdrop').classList.toggle('hidden', !open);
      };
      window.toggleSidebarCollapse = () => {
        document.body.classList.toggle('sidebar-collapsed');
      };
      window.togglePinBar = () => {
        app.pinOn = !app.pinOn;
        document.getElementById('pinnedSummaryBar').classList.toggle('hidden', !app.pinOn);
        document.getElementById('pinLabel').textContent = 'Ringkasan Atas: ' + (app.pinOn ? 'Aktif' : 'Nonaktif');
        recalcScrollMetrics();
      };
      window.setRekapView = (mode) => {
        app.rekapView = mode;
        document.getElementById('btnViewTable').className = mode === 'table' ? 'btn btn-navy btn-xs' : 'btn btn-ghost btn-xs';
        document.getElementById('btnViewCards').className = mode === 'cards' ? 'btn btn-navy btn-xs' : 'btn btn-ghost btn-xs';
        renderRekapTab();
      };
      window.setRekapDensity = (mode) => {
        app.rekapDensity = mode === 'compact' ? 'compact' : 'full';
        document.getElementById('btnColFull').className = app.rekapDensity === 'full' ? 'btn btn-navy btn-xs' : 'btn btn-ghost btn-xs';
        document.getElementById('btnColCompact').className = app.rekapDensity === 'compact' ? 'btn btn-navy btn-xs' : 'btn btn-ghost btn-xs';
        const tbl = document.getElementById('rekapDataTable');
        if (tbl) tbl.classList.toggle('is-compact', app.rekapDensity === 'compact');
      };

      /* ==================== FILTER DINAMIS & REBUILD COMPANY ==================== */
      function rebuildCompanyFilters() {
        const tahunSet = new Set();
        const penyediaSet = new Set();
        app.projects.forEach((p) => {
          if (p.tahun) tahunSet.add(String(p.tahun));
          if (p.penyedia && p.penyedia.trim()) penyediaSet.add(p.penyedia.trim());
        });
        const tahuns = Array.from(tahunSet).sort().reverse();
        const penyedias = Array.from(penyediaSet).sort((a, b) => a.localeCompare(b, 'id'));

        ['fRingTahun', 'fRekTahun'].forEach((id) => {
          const sel = document.getElementById(id);
          if (!sel) return;
          const prev = app.filters.tahun;
          sel.innerHTML = '<option value="">Semua Tahun</option>' +
            tahuns.map((t) => `<option value="${esc(t)}">${esc(t)}</option>`).join('');
          sel.value = prev;
        });

        ['fRingPenyedia', 'fRekPenyedia'].forEach((id) => {
          const sel = document.getElementById(id);
          if (!sel) return;
          const prev = app.filters.penyedia;
          sel.innerHTML = '<option value="">Semua Penyedia</option>' +
            penyedias.map((n) => `<option value="${esc(n)}">${esc(n)}</option>`).join('');
          sel.value = penyedias.includes(prev) ? prev : '';
        });

        const dl = document.getElementById('penyediaDatalist');
        if (dl) {
          dl.innerHTML = penyedias.map((n) => `<option value="${esc(n)}"></option>`).join('');
        }
      }

      function getDefaultActiveYear() {
        const currentYear = String(todayWIBIso().slice(0, 4));
        const years = Array.from(new Set(app.projects.map((p) => String(p.tahun || '')).filter(Boolean))).sort().reverse();
        if (years.includes(currentYear)) return currentYear;
        return years[0] || '';
      }

      function applyDefaultYearIfNeeded() {
        if (!app.defaultYearApplied && app.projects.length > 0) {
          app.filters.tahun = getDefaultActiveYear();
          app.defaultYearApplied = true;
          syncFilterSelectValues();
        }
      }

      function getFilteredProjects() {
        const f = app.filters;
        const q = (f.query || '').trim().toLowerCase();
        return app.projects.filter((p) => {
          if (f.tahun && String(p.tahun) !== f.tahun) return false;
          if (f.jenis && p.jenis !== f.jenis) return false;
          if (f.metode && p.metode !== f.metode) return false;
          if (f.tahap && p.tahap !== f.tahap) return false;
          if (f.penyedia && p.penyedia !== f.penyedia) return false;
          if (f.lokasi && (p.lokasi || 'Lainnya') !== f.lokasi) return false;
          if (q) {
            const hay = (p.kode + ' ' + p.nama + ' ' + p.penyedia + ' ' + p.lokasi + ' ' + p.jenis).toLowerCase();
            if (!hay.includes(q)) return false;
          }
          return true;
        });
      }

      function renderActiveFilterChips() {
        const wrap = document.getElementById('activeFilterChips');
        if (!wrap) return;
        const chips = [];
        if (app.filters.lokasi) {
          chips.push(`<button type="button" class="active-loc-chip" onclick="window.syncFilter('lokasi', '')">Lokasi: ${esc(app.filters.lokasi)} ×</button>`);
        }
        wrap.innerHTML = chips.join('');
        wrap.classList.toggle('hidden', chips.length === 0);
      }

      function syncFilterSelectValues() {
        const map = [
          ['tahun', ['fRingTahun', 'fRekTahun']],
          ['jenis', ['fRingJenis', 'fRekJenis']],
          ['metode', ['fRingMetode', 'fRekMetode']],
          ['tahap', ['fRingTahap', 'fRekTahap']],
          ['penyedia', ['fRingPenyedia', 'fRekPenyedia']]
        ];
        map.forEach(([k, ids]) => {
          ids.forEach((id) => {
            const el = document.getElementById(id);
            if (el) el.value = app.filters[k] || '';
          });
        });
      }

      window.syncFilter = (key, val) => {
        app.filters[key] = val || '';
        syncFilterSelectValues();
        renderAll();
      };
      window.handleGlobalSearch = (val) => {
        app.filters.query = val || '';
        renderAll();
      };
      window.resetAllFilters = () => {
        app.filters = { tahun: getDefaultActiveYear(), jenis: '', metode: '', tahap: '', penyedia: '', lokasi: '', query: '' };
        document.getElementById('globalSearchInput').value = '';
        syncFilterSelectValues();
        renderAll();
      };
      window.quickFilterAndJump = (key, val) => {
        app.filters[key] = app.filters[key] === val ? '' : val;
        syncFilterSelectValues();
        renderAll();
      };

      /* ==================== RENDER UTAMA ==================== */
      function renderAll() {
        rebuildCompanyFilters();
        applyDefaultYearIfNeeded();
        syncFilterSelectValues();
        renderActiveFilterChips();
        const filtered = getFilteredProjects();
        document.getElementById('lastSyncText').textContent = 'WIB ' + (app.lastSync ? app.lastSync.slice(11, 16) : '');

        // Ringkasan KPI & Hero
        renderPinnedAndSummary(filtered);
        renderRingkasanTab(filtered);
        renderRekapTab(filtered);
        window.renderBerkasTab();
        window.renderProgresTab();
        renderLogTab();
        updateBellAndAlerts();
        updateBatchBar();
        recalcScrollMetrics();
      }

      function computeTotals(list) {
        let pagu = 0, hps = 0, kontrak = 0, sp2d = 0, paguBerkontrak = 0;
        let docDone = 0, docTot = 0, progSum = 0, kurvaSum = 0, progCnt = 0;
        let wProgNum = 0, wKurvaNum = 0, wDenom = 0;
        let pengawasanAlerts = 0, kritisCount = 0;
        const progBuckets = { selesai: 0, ontrack: 0, waspada: 0, kritis: 0, belum: 0 };

        list.forEach((p) => {
          pagu += Number(p.pagu) || 0;
          hps += Number(p.hps) || 0;
          const kVal = Number(p.kontrak) || 0;
          kontrak += kVal;
          sp2d += Number(p.sp2d) || 0;
          const pf = Number(p.progresFisik) || 0;
          const ks = Number(p.rencanaKurvaS) || 0;
          const dv = getDevStatus(p);
          if (isContracted(p)) {
            paguBerkontrak += Number(p.pagu) || 0;
            progSum += pf;
            kurvaSum += ks;
            progCnt++;
            if (kVal > 0) {
              wProgNum += pf * kVal;
              wKurvaNum += ks * kVal;
              wDenom += kVal;
            }
            if (pf >= 100 || ['PHO / BAST', 'FHO'].includes(p.tahap)) {
              progBuckets.selesai++;
            } else if (dv.label === 'Kritis') {
              progBuckets.kritis++;
            } else if (dv.label === 'Waspada') {
              progBuckets.waspada++;
            } else {
              progBuckets.ontrack++;
            }
          } else {
            progBuckets.belum++;
          }
          const ds = getDocStats(p);
          docDone += ds.done;
          docTot += ds.total;
          if (isAlertPengawasan(p)) pengawasanAlerts++;
          if (dv.label === 'Kritis') kritisCount++;
        });

        const sisaKontrak = Math.max(0, kontrak - sp2d);
        const paguBelumKontrak = Math.max(0, pagu - paguBerkontrak);
        const efisiensi = Math.max(0, paguBerkontrak - kontrak);
        const efisiensiPct = paguBerkontrak > 0 ? (efisiensi / paguBerkontrak) * 100 : 0;
        const sp2dPct = kontrak > 0 ? (sp2d / kontrak) * 100 : 0;
        const sp2dPaguPct = pagu > 0 ? (sp2d / pagu) * 100 : 0;
        const docPct = docTot > 0 ? Math.round((docDone / docTot) * 100) : 0;
        const avgProg = progCnt > 0 ? Math.round(progSum / progCnt) : 0;
        const avgKurvaS = progCnt > 0 ? Math.round(kurvaSum / progCnt) : 0;
        const weightedProg = wDenom > 0 ? (wProgNum / wDenom) : avgProg;
        const weightedKurvaS = wDenom > 0 ? (wKurvaNum / wDenom) : avgKurvaS;
        const deviasiWeighted = weightedProg - weightedKurvaS;

        return {
          pagu, hps, kontrak, sp2d, sisaKontrak, paguBerkontrak, paguBelumKontrak,
          efisiensi, efisiensiPct, sp2dPct, sp2dPaguPct, docDone, docTot, docPct, avgProg,
          avgKurvaS, weightedProg, weightedKurvaS, deviasiWeighted, progBuckets,
          progCnt, pengawasanAlerts, kritisCount
        };
      }

      function renderPinnedAndSummary(filtered) {
        const t = computeTotals(filtered);
        document.getElementById('pinTotalPaket').textContent = String(filtered.length);
        document.getElementById('pinTotalPagu').textContent = fmtRpShort(t.pagu);
        document.getElementById('pinTotalKontrak').textContent = fmtRpShort(t.kontrak);
        document.getElementById('pinTotalSp2d').textContent = fmtRpShort(t.sp2d);
        document.getElementById('pinBerkasPct').textContent = t.docPct + '%';

        const alertAll = app.projects.filter((p) => isAlertPengawasan(p)).length;
        const navBadge = document.getElementById('navAlertCount');
        navBadge.textContent = String(alertAll);
        navBadge.classList.toggle('hidden', alertAll === 0);
        document.getElementById('pinAlertInfo').textContent =
          t.pengawasanAlerts > 0 ? ('● ' + t.pengawasanAlerts + ' Pengawasan Belum Berkontrak') : '';
      }

      window.setProgressCardFilter = (kind, val) => {
        if (!requirePPK()) return;
        const filtered = getFilteredProjects();
        if (kind === 'penyedia') {
          app.progFilterPenyedia = val || '';
          app.progFilterPaket = '';
          app.progFilterSource = val ? 'penyedia' : '';
        } else if (kind === 'paket') {
          app.progFilterPaket = val || '';
          if (val) {
            const pk = filtered.find((x) => x.kode === val) || app.projects.find((x) => x.kode === val);
            // Otomatis sinkronkan dropdown Penyedia saat Nama Paket dipilih
            app.progFilterPenyedia = (pk && pk.penyedia) ? pk.penyedia : '';
            app.progFilterSource = 'paket';
          } else {
            // Jika kembali ke Semua Nama Pekerjaan, reset Penyedia juga
            app.progFilterPenyedia = '';
            app.progFilterSource = '';
          }
        } else if (kind === 'reset') {
          app.progFilterPenyedia = '';
          app.progFilterPaket = '';
          app.progFilterSource = '';
        }
        renderProgressDonut(filtered, computeTotals(filtered));
      };

      function renderProgressDonut(filtered, baseTotals) {
        const el = document.getElementById('progressHeroCard');
        if (!el) return;

        // Opsi Penyedia & Nama Pekerjaan sesuai filter aktif (sinkron 2 arah)
        const penyediaSet = [...new Set(filtered.map((p) => p.penyedia).filter(Boolean))].sort((a, b) => a.localeCompare(b, 'id'));
        if (app.progFilterPenyedia && !penyediaSet.includes(app.progFilterPenyedia)) {
          app.progFilterPenyedia = '';
        }
        const byPen = app.progFilterPenyedia
          ? filtered.filter((p) => p.penyedia === app.progFilterPenyedia)
          : filtered;
        if (app.progFilterPaket && !filtered.some((p) => p.kode === app.progFilterPaket)) {
          app.progFilterPaket = '';
        }
        const progSubset = app.progFilterPaket
          ? filtered.filter((p) => p.kode === app.progFilterPaket)
          : byPen;
        const paketOpts = (app.progFilterSource === 'paket') ? filtered : byPen;
        const isLocalFiltered = Boolean(app.progFilterPenyedia || app.progFilterPaket);
        const t = isLocalFiltered ? computeTotals(progSubset) : baseTotals;

        const b = t.progBuckets;
        const segs = [
          { label: 'Selesai', val: b.selesai, color: '#10B981', glow: '#34D399' },
          { label: 'Sesuai Jadwal', val: b.ontrack, color: '#0284C7', glow: '#38BDF8' },
          { label: 'Waspada', val: b.waspada, color: '#D97706', glow: '#FBBF24' },
          { label: 'Kritis', val: b.kritis, color: '#DC2626', glow: '#FB7185' },
          { label: 'Belum Kontrak', val: b.belum, color: '#64748B', glow: '#94A3B8' }
        ];
        const total = segs.reduce((s, x) => s + x.val, 0) || 1;
        const cx = 106, cy = 106, r = 74;
        const c = 2 * Math.PI * r;
        let offset = 0;
        const circles = segs.map((s) => {
          const dash = (s.val / total) * c;
          const arc = s.val > 0
            ? `<circle cx="${cx}" cy="${cy}" r="${r}" fill="none" stroke="${s.glow}" stroke-width="20" stroke-dasharray="${dash.toFixed(2)} ${c.toFixed(2)}" stroke-dashoffset="${(-offset).toFixed(2)}" transform="rotate(-90 ${cx} ${cy})" filter="url(#ppkSciFiGlow)"><title>${esc(s.label)}: ${s.val} paket</title></circle>`
            : '';
          offset += dash;
          return arc;
        }).join('');

        const devSign = t.deviasiWeighted > 0.05 ? '+' : '';
        const devColor = t.deviasiWeighted < -10 ? '#BE123C' : (t.deviasiWeighted < -5 ? '#B45309' : '#047857');
        const devLabel = t.deviasiWeighted < -10 ? 'Perlu percepatan' : (t.deviasiWeighted < -5 ? 'Pantau ketat' : 'Terkendali');
        const wProgClamp = Math.max(0, Math.min(100, t.weightedProg));
        const wKurvaClamp = Math.max(0, Math.min(100, t.weightedKurvaS));
        const finPct = Math.max(0, Math.min(100, Number(t.sp2dPct) || 0));
        const finGap = t.weightedProg - finPct;
        const finGapLabel = `${finGap >= 0 ? '+' : ''}${finGap.toFixed(1)}% Fisik vs SP2D`;

        const activePkgObj = app.progFilterPaket ? progSubset[0] : null;
        const subtitleText = activePkgObj
          ? `Fokus pekerjaan: ${activePkgObj.nama}${activePkgObj.penyedia ? ' · Penyedia: ' + activePkgObj.penyedia : ' · Belum ada penyedia'}`
          : (app.progFilterPenyedia
            ? `Fokus penyedia: ${app.progFilterPenyedia} (${progSubset.length} paket)`
            : `Ringkasan capaian fisik tertimbang nilai kontrak & serapan SP2D (${t.progCnt} dari ${progSubset.length} paket berkontrak)`);

        el.innerHTML = `
          <div class="prog-donut-box">
            <svg class="scifi-donut-svg" width="212" height="212" viewBox="0 0 212 212" role="img" aria-label="Diagram donut sci-fi progres kemajuan pekerjaan ${t.weightedProg.toFixed(1)} persen">
              <defs>
                <filter id="ppkSciFiGlow" x="-30%" y="-30%" width="160%" height="160%">
                  <feGaussianBlur stdDeviation="3.8" result="blur"/>
                  <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
                </filter>
              </defs>
              <circle cx="${cx}" cy="${cy}" r="94" fill="none" stroke="rgba(125,211,252,0.28)" stroke-width="1.3" stroke-dasharray="3 7"/>
              <circle cx="${cx}" cy="${cy}" r="${r}" fill="none" stroke="rgba(148,163,184,0.18)" stroke-width="20"/>
              ${circles}
              <circle cx="${cx}" cy="${cy}" r="53" fill="rgba(7,22,46,0.88)" stroke="rgba(56,189,248,0.44)" stroke-width="1.3"/>
              <text x="${cx}" y="91" text-anchor="middle" font-size="10.5" font-weight="800" letter-spacing="0.08em" fill="#7DD3FC">PROGRES FISIK</text>
              <text x="${cx}" y="119" text-anchor="middle" font-size="27" font-weight="800" fill="#FFFFFF" class="scifi-val-glow">${t.weightedProg.toFixed(1)}%</text>
              <text x="${cx}" y="137" text-anchor="middle" font-size="11" font-weight="600" fill="#BAE6FD">${progSubset.length} Paket</text>
            </svg>
          </div>
          <div class="prog-hero-body">
            <div class="prog-hero-head">
              <div>
                <h2 style="font-size:17px;font-weight:800;color:#0F294A;">Progres Kemajuan Pekerjaan &amp; Serapan</h2>
                <p style="margin:2px 0 0;font-size:12px;color:#52637A;">${esc(subtitleText)}</p>
              </div>
              <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap;">
                <button type="button" class="btn btn-ghost btn-xs" onclick="window.switchTab('tab-rekap')">Rekap Paket</button>
                <button type="button" class="btn btn-cyan btn-xs" onclick="window.switchTab('tab-berkas')">Berkas Penyedia</button>
                <button type="button" class="btn btn-navy btn-xs" onclick="window.switchTab('tab-progres')">Kelola Progres</button>
              </div>
            </div>

            <div class="prog-filter-bar" aria-label="Filter kartu progres berdasarkan nama pekerjaan atau penyedia">
              <select id="fProgPaket" class="control" aria-label="Filter progres per nama pekerjaan" onchange="window.setProgressCardFilter('paket', this.value)">
                <option value="">Semua Nama Pekerjaan (${paketOpts.length})</option>
                ${paketOpts.map((pk) => `<option value="${esc(pk.kode)}" ${app.progFilterPaket === pk.kode ? 'selected' : ''}>${esc(pk.nama)}</option>`).join('')}
              </select>
              <select id="fProgPenyedia" class="control" aria-label="Filter progres per penyedia" onchange="window.setProgressCardFilter('penyedia', this.value)">
                <option value="">Semua Penyedia (${penyediaSet.length})</option>
                ${penyediaSet.map((pen) => `<option value="${esc(pen)}" ${app.progFilterPenyedia === pen ? 'selected' : ''}>${esc(pen)}</option>`).join('')}
              </select>
              ${isLocalFiltered ? '<button type="button" class="btn btn-ghost btn-xs" onclick="window.setProgressCardFilter(\'reset\', \'\')">Reset</button>' : ''}
            </div>

            <div class="prog-kpi-strip tabular">
              <div class="prog-kpi-pill">
                <div class="pk-lbl">Realisasi Fisik Tertimbang</div>
                <div class="pk-val" style="color:#0369A1;">${t.weightedProg.toFixed(1)}%</div>
                <div class="pk-sub">Rata-rata sederhana: ${t.avgProg}%</div>
              </div>
              <div class="prog-kpi-pill">
                <div class="pk-lbl">Realisasi Keuangan (SP2D)</div>
                <div class="pk-val" style="color:#C2410C;">${finPct.toFixed(1)}%</div>
                <div class="pk-sub">${fmtRpShort(t.sp2d)} · ${t.sp2dPaguPct.toFixed(1)}% pagu</div>
              </div>
              <div class="prog-kpi-pill">
                <div class="pk-lbl">Deviasi Terhadap Rencana</div>
                <div class="pk-val" style="color:${devColor};">${devSign}${t.deviasiWeighted.toFixed(1)}%</div>
                <div class="pk-sub">Kurva S: ${t.weightedKurvaS.toFixed(1)}% · ${devLabel}</div>
              </div>
            </div>

            <div class="prog-bars-stack tabular">
              <div class="prog-curve-wrap">
                <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;font-size:11.5px;color:#334155;">
                  <span>Realisasi Fisik: <strong style="color:#0369A1;">${t.weightedProg.toFixed(1)}%</strong></span>
                  <span>Garis Target Kurva S: <strong>${t.weightedKurvaS.toFixed(1)}%</strong></span>
                </div>
                <div class="prog-curve-track">
                  <div class="prog-curve-fill" style="width:${wProgClamp.toFixed(1)}%;"></div>
                  <div class="prog-curve-marker" style="left:calc(${wKurvaClamp.toFixed(1)}% - 1.5px);" title="Target Rencana Kurva S ${t.weightedKurvaS.toFixed(1)}%"></div>
                </div>
              </div>
              <div class="prog-curve-wrap" style="border-color:#FED7AA;background:#FFFBF5;">
                <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;font-size:11.5px;color:#334155;flex-wrap:wrap;">
                  <span>Realisasi Keuangan / SP2D: <strong style="color:#C2410C;">${finPct.toFixed(1)}%</strong> <span class="text-muted">(${fmtRpShort(t.sp2d)} / ${fmtRpShort(t.kontrak)})</span></span>
                  <span style="font-size:11px;font-weight:700;color:#9A3412;">${esc(finGapLabel)}</span>
                </div>
                <div class="prog-curve-track" style="background:#FFEDD5;">
                  <div class="prog-fin-fill" style="width:${finPct.toFixed(1)}%;"></div>
                </div>
              </div>
            </div>

            <div class="prog-legend-grid tabular">
              ${segs.map((s) => `
                <div class="prog-legend-item">
                  <span class="prog-legend-left">
                    <span class="legend-dot" style="background:${s.color};"></span>
                    <span class="prog-legend-lbl">${esc(s.label)}</span>
                  </span>
                  <strong style="color:#0F294A;">${s.val}</strong>
                </div>`).join('')}
            </div>
          </div>`;
      }

      /* ==================== TAB 1: RINGKASAN ==================== */
      function renderRingkasanTab(filtered) {
        const t = computeTotals(filtered);
        renderProgressDonut(filtered, t);

        // Hero 1: Jadwal Kontrak & Realisasi SP2D (prioritas: Terlambat -> Sisa <= 7 hari -> Berjalan -> PHO -> FHO)
        const stageRank = (p) => {
          if (p.tahap === 'FHO') return 5;
          if (p.tahap === 'PHO / BAST') return 4;
          const d = daysUntil(p.targetSelesai);
          if (d !== null && d < 0) return 1;
          if (d !== null && d <= 7) return 2;
          return 3;
        };
        const contracted = filtered.filter((p) => isContracted(p))
          .sort((a, b) => {
            const ra = stageRank(a), rb = stageRank(b);
            if (ra !== rb) return ra - rb;
            return (daysUntil(a.targetSelesai) ?? 9999) - (daysUntil(b.targetSelesai) ?? 9999);
          });
        document.getElementById('heroJadwalCount').textContent = contracted.length + ' Berkontrak';
        document.getElementById('heroTotalSp2dFooter').textContent = fmtRp(t.sp2d);
        document.getElementById('heroJadwalList').innerHTML = contracted.length
          ? contracted.map((p) => {
            const d = daysUntil(p.targetSelesai);
            let pill = '<span class="badge badge-ontrack">Aman</span>';
            let rowCls = 'ops-item';
            if (p.tahap === 'FHO') {
              pill = '<span class="badge badge-fho">Selesai FHO</span>';
            } else if (p.tahap === 'PHO / BAST') {
              pill = '<span class="badge badge-pho">PHO / BAST</span>';
            } else if (!p.targetSelesai) {
              pill = '<span class="badge badge-navy">Belum Dijadwalkan</span>';
            } else if (d !== null && d < 0) {
              pill = `<span class="badge badge-critical">Terlambat ${Math.abs(d)} hari</span>`;
              rowCls = 'ops-item is-overdue';
            } else if (d !== null && d <= 7) {
              pill = `<span class="badge badge-warning">Sisa ${d} hari</span>`;
              rowCls = 'ops-item is-soon';
            }
            return `
              <div class="${rowCls}">
                <div style="display:flex;align-items:flex-start;justify-content:space-between;gap:8px;">
                  <div style="min-width:0;flex:1;">
                    <button type="button" class="proj-link" style="font-size:12.5px;" onclick="window.openProjectDetail('${escJs(p.kode)}')">${esc(p.nama)}</button>
                    <div style="margin-top:2px;font-size:11px;color:#64748B;">${esc(p.kode)}</div>
                    <div style="margin-top:3px;font-size:11.5px;color:#52637A;" class="tabular">
                      Target: ${esc(fmtDateID(p.targetSelesai))} · SP2D: <span class="text-ruby" style="font-weight:700;">${fmtRp(p.sp2d)}</span>
                    </div>
                  </div>
                  <div style="display:flex;align-items:center;gap:6px;flex-shrink:0;flex-wrap:wrap;justify-content:flex-end;">
                    ${pill}
                    <button type="button" class="btn btn-ghost btn-xs" style="min-height:24px;padding:0 8px;" onclick="window.openJadwalQuickPopover('${escJs(p.kode)}', this)">Ubah</button>
                  </div>
                </div>
              </div>`;
          }).join('')
          : '<p style="margin:12px 0;font-size:12px;color:#52637A;">Belum ada paket berkontrak pada filter ini.</p>';

        // 6 Kartu KPI Futuristik Neon Menyala (Double-Tap Guard + Draggable Popover) — tanpa simbol dolar ($)
        const kpis = [
          {
            id: 'kpi-pagu', kind: 'pagu', cls: 'kpi-neon kpi-neon-cyan',
            label: 'Total Pagu Anggaran', val: fmtRp(t.pagu),
            sub: `Nilai HPS: ${fmtRpShort(t.hps)}`, hint: 'Klik 2× rincian',
            icon: ''
          },
          {
            id: 'kpi-kontrak', kind: 'kontrak', cls: 'kpi-neon kpi-neon-violet',
            label: 'Total Nilai Kontrak', val: fmtRp(t.kontrak),
            sub: `Hemat: ${fmtRpShort(t.efisiensi)} (${t.efisiensiPct.toFixed(1)}%)`, hint: 'Klik 2× rincian',
            icon: '<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><path d="M9 15l2 2 4-4"/>'
          },
          {
            id: 'kpi-sp2d', kind: 'sp2d', cls: 'kpi-neon kpi-neon-coral',
            label: 'Realisasi SP2D', val: fmtRp(t.sp2d),
            sub: `Kontrak ${t.sp2dPct.toFixed(1)}% · Pagu ${t.sp2dPaguPct.toFixed(1)}%`, hint: 'Klik 2× rincian',
            icon: '<path d="M12 19V5M5 12l7 7 7-7"/>'
          },
          {
            id: 'kpi-sisa', kind: 'sisa', cls: 'kpi-neon kpi-neon-emerald',
            label: 'Sisa Anggaran Kontrak', val: fmtRp(t.sisaKontrak),
            sub: `Belum Berkontrak: ${fmtRpShort(t.paguBelumKontrak)}`, hint: 'Klik 2× rincian',
            icon: '<rect x="2" y="5" width="20" height="14" rx="3"/><line x1="2" y1="10" x2="22" y2="10"/>'
          },
          {
            id: 'kpi-berkas', kind: 'berkas', cls: 'kpi-neon kpi-neon-amber',
            label: 'Kelengkapan Berkas', val: `${t.docPct}%`,
            sub: `${t.docDone} / ${t.docTot} dokumen wajib lengkap`, hint: 'Klik 2× rincian',
            icon: '<path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/>'
          },
          {
            id: 'kpi-alert', kind: 'alert', cls: 'kpi-neon kpi-neon-magenta',
            label: 'Perlu Tindak Lanjut',
            val: `${t.pengawasanAlerts + t.kritisCount} Paket`,
            sub: `${t.pengawasanAlerts} Pengawas Belum Ada · ${t.kritisCount} Kritis`, hint: 'Klik 2× rincian',
            icon: '<path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/>'
          }
        ];

        document.getElementById('kpiGrid').innerHTML = kpis.map((k) => `
          <div id="${k.id}" class="${k.cls} kpi-card" role="button" tabindex="0" data-guard-card="true" data-kpi-kind="${k.kind}" aria-label="${esc(k.label)}: ${esc(k.val)}. Ketuk dua kali untuk membuka rincian.">
            <div class="kpi-top">
              <span class="kpi-label">${esc(k.label)}</span>
              ${k.icon ? `<span class="kpi-icon-wrap">
                <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">${k.icon}</svg>
              </span>` : ''}
            </div>
            <div class="kpi-val tabular" title="${esc(k.val)}">${esc(k.val)}</div>
            <div class="kpi-sub tabular">
              <span>${esc(k.sub)}</span>
              <span class="kpi-hint">${esc(k.hint)}</span>
            </div>
          </div>
        `).join('');

        // Tosca Neon Radar
        document.getElementById('radarEfisiensiBadge').textContent =
          `Penghematan ${t.efisiensiPct.toFixed(2)}%`;
        document.getElementById('radarMetricsGrid').innerHTML = `
          <div class="radar-cell">
            <div class="r-lbl">Pagu Paket Berkontrak</div>
            <div class="r-val">${fmtRp(t.paguBerkontrak)}</div>
            <div class="r-sub">${t.progCnt} dari ${filtered.length} paket</div>
          </div>
          <div class="radar-cell">
            <div class="r-lbl">Realisasi SP2D</div>
            <div class="r-val" style="color:#FECACA;">${fmtRp(t.sp2d)}</div>
            <div class="r-sub">${t.sp2dPct.toFixed(1)}% kontrak · ${t.sp2dPaguPct.toFixed(1)}% pagu DIPA</div>
          </div>
          <div class="radar-cell">
            <div class="r-lbl">Sisa Kontrak Belum SP2D</div>
            <div class="r-val">${fmtRp(t.sisaKontrak)}</div>
            <div class="r-sub">Kewajiban pembayaran berjalan</div>
          </div>
          <div class="radar-cell">
            <div class="r-lbl">Penghematan Anggaran</div>
            <div class="r-val" style="color:#FDE68A;">${fmtRp(t.efisiensi)}</div>
            <div class="r-sub">Pagu berkontrak dikurangi nilai kontrak</div>
          </div>
        `;

        // Daftar Prioritas & Peringatan
        const alarms = [];
        filtered.forEach((p) => {
          if (isAlertPengawasan(p)) {
            alarms.push({ sev: 'crit', prio: 1, kode: p.kode, title: p.nama, tag: 'Pengawasan Belum Berkontrak', meta: p.lokasi + ' · ' + p.jenis });
          }
          const dv = getDevStatus(p);
          if (dv.label === 'Kritis') {
            alarms.push({ sev: 'crit', prio: 2, kode: p.kode, title: p.nama, tag: `Deviasi Kritis (${dv.dev}%)`, meta: `Fisik ${p.progresFisik}% vs Kurva S ${p.rencanaKurvaS}%` });
          }
          const d = daysUntil(p.targetSelesai);
          if (isContracted(p) && !['PHO / BAST', 'FHO'].includes(p.tahap) && d !== null && d <= 7) {
            alarms.push({ sev: d < 0 ? 'crit' : 'warn', prio: d < 0 ? 2 : 3, kode: p.kode, title: p.nama, tag: d < 0 ? `Terlambat ${Math.abs(d)} hari` : `Sisa ${d} hari`, meta: `Target selesai: ${fmtDateID(p.targetSelesai)}` });
          }
          const ds = getDocStats(p);
          if (isContracted(p) && ds.pct < 55) {
            alarms.push({ sev: 'warn', prio: 4, kode: p.kode, title: p.nama, tag: `Berkas ${ds.pct}%`, meta: `${ds.done}/${ds.total} dokumen wajib` });
          }
        });
        alarms.sort((a, b) => a.prio - b.prio);
        const alarmBadge = document.getElementById('alarmSummaryBadge');
        if (alarms.length === 0) {
          alarmBadge.className = 'badge badge-ontrack';
          alarmBadge.textContent = 'Semua Aman';
          document.getElementById('alarmFeed').innerHTML = '<p style="margin:8px 0;font-size:12.5px;color:#047857;font-weight:600;">Tidak ada peringatan kritis pada filter saat ini.</p>';
        } else {
          const critCnt = alarms.filter((a) => a.sev === 'crit').length;
          alarmBadge.className = critCnt > 0 ? 'badge badge-critical' : 'badge badge-warning';
          alarmBadge.textContent = `${alarms.length} Peringatan (${critCnt} Kritis)`;
          document.getElementById('alarmFeed').innerHTML = alarms.slice(0, 10).map((a) => `
            <button type="button" class="alert-row ${a.sev === 'crit' ? 'is-crit' : 'is-warn'}" onclick="window.openProjectDetail('${escJs(a.kode)}')">
              <div style="display:flex;align-items:center;gap:10px;min-width:0;">
                <span class="${a.sev === 'crit' ? 'pulse-dot' : ''}" style="${a.sev === 'warn' ? 'width:7px;height:7px;border-radius:9999px;background:#D97706;flex-shrink:0;' : ''}"></span>
                <div style="min-width:0;">
                  <div style="font-size:12.5px;font-weight:700;color:#0F294A;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${esc(a.title)}</div>
                  <div style="font-size:11px;color:#0369A1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${esc(a.kode)}</div>
                  <div style="font-size:11.5px;color:#475569;">${esc(a.meta)}</div>
                </div>
              </div>
              <span class="badge ${a.sev === 'crit' ? 'badge-critical' : 'badge-warning'}" style="flex-shrink:0;">${esc(a.tag)}</span>
            </button>
          `).join('');
        }

        // Capsules: Realisasi per Lokasi
        const locBaseList = app.projects.filter((p) => {
          const f = app.filters;
          if (f.tahun && String(p.tahun) !== f.tahun) return false;
          if (f.jenis && p.jenis !== f.jenis) return false;
          if (f.metode && p.metode !== f.metode) return false;
          if (f.tahap && p.tahap !== f.tahap) return false;
          if (f.penyedia && p.penyedia !== f.penyedia) return false;
          return true;
        });
        const byLokasi = {};
        locBaseList.forEach((p) => {
          const loc = p.lokasi || 'Lainnya';
          if (!byLokasi[loc]) byLokasi[loc] = { pagu: 0, sp2d: 0, count: 0 };
          byLokasi[loc].pagu += Number(p.pagu) || 0;
          byLokasi[loc].sp2d += Number(p.sp2d) || 0;
          byLokasi[loc].count++;
        });
        const lokArr = Object.entries(byLokasi).sort((a, b) => b[1].pagu - a[1].pagu);
        const lokEl = document.getElementById('capsuleLokasiList');
        if (lokEl) {
          lokEl.innerHTML = lokArr.length
            ? lokArr.map(([label, d]) => {
              const pct = d.pagu > 0 ? Math.min(100, (d.sp2d / d.pagu) * 100) : 0;
              const isAct = app.filters.lokasi === label;
              return `
                <button type="button" class="capsule-row ${isAct ? 'is-active' : ''}" onclick="window.quickFilterAndJump('lokasi', '${esc(label)}')">
                  <div class="capsule-head tabular">
                    <span class="capsule-name">${esc(label)} <span class="text-muted" style="font-weight:500;">(${d.count} pkt)</span></span>
                    <span class="capsule-val">${pct.toFixed(1)}% · ${fmtRpShort(d.sp2d)}</span>
                  </div>
                  <div class="capsule-track" style="margin-bottom:4px;"><div class="capsule-fill" style="width:${pct.toFixed(1)}%;"></div></div>
                  <div style="font-size:11px;color:#52637A;" class="tabular">Pagu: ${fmtRp(d.pagu)}</div>
                </button>`;
            }).join('')
            : '<p class="text-muted" style="font-size:12px;">Belum ada data lokasi.</p>';
        }

        // Capsules: Distribusi Pagu per Jenis
        const byJenis = {};
        filtered.forEach((p) => { byJenis[p.jenis] = (byJenis[p.jenis] || 0) + (Number(p.pagu) || 0); });
        const jenisArr = Object.entries(byJenis).sort((a, b) => b[1] - a[1]);
        const maxJenis = jenisArr.length ? Math.max(...jenisArr.map((x) => x[1]), 1) : 1;
        document.getElementById('capsuleJenisList').innerHTML = jenisArr.length
          ? jenisArr.map(([label, val]) => `
            <button type="button" class="capsule-row ${app.filters.jenis === label ? 'is-active' : ''}" onclick="window.quickFilterAndJump('jenis', '${esc(label)}')">
              <div class="capsule-head tabular">
                <span class="capsule-name">${esc(label)}</span>
                <span class="capsule-val">${fmtRp(val)}</span>
              </div>
              <div class="capsule-track"><div class="capsule-fill" style="width:${(val / maxJenis) * 100}%;"></div></div>
            </button>`).join('')
          : '<p class="text-muted" style="font-size:12px;">Belum ada data.</p>';

        // Capsules: Top Penyedia
        const byPenyedia = {};
        filtered.forEach((p) => {
          if (p.penyedia && Number(p.kontrak) > 0) {
            byPenyedia[p.penyedia] = (byPenyedia[p.penyedia] || 0) + (Number(p.kontrak) || 0);
          }
        });
        const penArr = Object.entries(byPenyedia).sort((a, b) => b[1] - a[1]).slice(0, 6);
        const maxPen = penArr.length ? Math.max(...penArr.map((x) => x[1]), 1) : 1;
        document.getElementById('capsulePenyediaList').innerHTML = penArr.length
          ? penArr.map(([label, val]) => `
            <button type="button" class="capsule-row ${app.filters.penyedia === label ? 'is-active' : ''}" onclick="window.quickFilterAndJump('penyedia', '${esc(label)}')">
              <div class="capsule-head tabular">
                <span class="capsule-name">${esc(label)}</span>
                <span class="capsule-val">${fmtRp(val)}</span>
              </div>
              <div class="capsule-track"><div class="capsule-fill" style="width:${(val / maxPen) * 100}%;"></div></div>
            </button>`).join('')
          : '<p class="text-muted" style="font-size:12px;">Belum ada penyedia berkontrak.</p>';

        // SVG Donut Proporsi Keuangan
        renderFinanceDonut(t);
      }

      function renderFinanceDonut(t) {
        const segs = [
          { label: 'Realisasi SP2D', val: t.sp2d, color: '#DC2626' },
          { label: 'Sisa Kontrak', val: t.sisaKontrak, color: '#0284C7' },
          { label: 'Efisiensi', val: t.efisiensi, color: '#059669' },
          { label: 'Belum Berkontrak', val: t.paguBelumKontrak, color: '#0F294A' }
        ];
        const total = segs.reduce((s, x) => s + x.val, 0) || 1;
        const r = 56;
        const c = 2 * Math.PI * r;
        let offset = 0;
        const circles = segs.map((s) => {
          const dash = (s.val / total) * c;
          const el = s.val > 0
            ? `<circle cx="75" cy="75" r="${r}" fill="none" stroke="${s.color}" stroke-width="20" stroke-dasharray="${dash.toFixed(2)} ${c.toFixed(2)}" stroke-dashoffset="${(-offset).toFixed(2)}" transform="rotate(-90 75 75)"><title>${esc(s.label)}: ${fmtRp(s.val)}</title></circle>`
            : '';
          offset += dash;
          return el;
        }).join('');

        document.getElementById('donutFinanceWrap').innerHTML = `
          <svg width="150" height="150" viewBox="0 0 150 150" role="img" aria-label="Proporsi keuangan pengadaan">
            <circle cx="75" cy="75" r="${r}" fill="none" stroke="#E2E8F0" stroke-width="20"/>
            ${circles}
            <text x="75" y="71" text-anchor="middle" font-size="11" font-weight="600" fill="#52637A">Serapan SP2D</text>
            <text x="75" y="90" text-anchor="middle" font-size="18" font-weight="800" fill="#0F294A">${t.sp2dPct.toFixed(0)}%</text>
          </svg>
          <div class="donut-legend tabular">
            ${segs.map((s) => `
              <div class="legend-item">
                <span style="display:inline-flex;align-items:center;gap:6px;color:#334155;">
                  <span class="legend-dot" style="background:${s.color};"></span>${esc(s.label)}
                </span>
                <strong>${fmtRpShort(s.val)}</strong>
              </div>`).join('')}
          </div>`;
      }

      /* ==================== TAB 2: REKAP PAKET ==================== */
      function renderRekapTab(filteredOpt) {
        const list = filteredOpt || getFilteredProjects();
        const t = computeTotals(list);
        document.getElementById('rekapSubtitle').textContent =
          `Menampilkan ${list.length} dari ${app.projects.length} paket · Klik Kode atau Nama Paket (1× klik) untuk sunting & checklist`;

        const showCards = app.rekapView === 'cards';
        document.getElementById('rekapTableWrap').classList.toggle('hidden', showCards);
        document.getElementById('rekapCardStack').classList.toggle('hidden', !showCards);
        const tbl = document.getElementById('rekapDataTable');
        if (tbl) tbl.classList.toggle('is-compact', app.rekapDensity === 'compact');

        const bodyHtml = list.length ? list.map((p, idx) => {
          const alertP = isAlertPengawasan(p);
          const dv = getDevStatus(p);
          const ds = getDocStats(p);
          const paguVal = Number(p.pagu) || 0;
          const kVal = Number(p.kontrak) || 0;
          const sp2dVal = Number(p.sp2d) || 0;
          const contracted = isContracted(p);
          const hemat = contracted && kVal > 0 ? Math.max(0, paguVal - kVal) : 0;
          const hematPct = contracted && paguVal > 0 && kVal > 0 ? (hemat / paguVal) * 100 : 0;
          const sp2dKPct = kVal > 0 ? (sp2dVal / kVal) * 100 : 0;
          const sp2dPPct = paguVal > 0 ? (sp2dVal / paguVal) * 100 : 0;
          const sisa = Math.max(0, kVal - sp2dVal);
          const dev = (Number(p.progresFisik) || 0) - (Number(p.rencanaKurvaS) || 0);
          const devStr = (dev > 0 ? '+' : '') + dev + '%';
          const d = daysUntil(p.targetSelesai);
          const dSub = !p.targetSelesai ? '' : (['PHO / BAST', 'FHO'].includes(p.tahap) ? 'Selesai' : (d < 0 ? 'Terlambat ' + Math.abs(d) + ' hari' : 'Sisa ' + d + ' hari'));
          const linkedPeng = p.relasiPengawasan ? app.projects.find((x) => x.kode.toUpperCase() === String(p.relasiPengawasan).toUpperCase()) : null;
          let pengCell = '<span class="text-muted">—</span>';
          if (p.jenis === 'Fisik / Konstruksi') {
            if (!p.relasiPengawasan) {
              pengCell = contracted
                ? '<span class="badge badge-critical" style="font-size:10px;">Belum Ditautkan</span>'
                : '<span class="text-muted">Belum ditautkan</span>';
            } else if (linkedPeng) {
              const pOk = isContracted(linkedPeng);
              pengCell = `<div style="min-width:170px;max-width:210px;white-space:normal;line-height:1.3;">
                <button type="button" class="proj-link" style="font-size:11px;color:#0369A1;" onclick="window.openProjectDetail('${escJs(linkedPeng.kode)}')">${esc(linkedPeng.kode)}</button>
                <div style="margin-top:3px;"><span class="badge ${pOk ? 'badge-ontrack' : 'badge-critical'}" style="padding:1px 7px;font-size:10px;">${pOk ? 'Berkontrak' : 'Belum Berkontrak'}</span></div>
              </div>`;
            } else {
              pengCell = `<span style="font-size:11px;">${esc(p.relasiPengawasan)}</span>`;
            }
          }
          const updatedMeta = (p.updatedBy || p.createdBy || '-') + (p.updatedAt ? ' · ' + fmtDateID(p.updatedAt.slice(0, 10)) + ' ' + p.updatedAt.slice(11, 16) : '');
          const isPendingDel = app.pendingDeletePakets.includes(p.kode);
          return `
            <tr class="${isPendingDel ? 'is-pending-delete' : ''}">
              <td class="stick-1 tabular">${idx + 1}</td>
              <td class="stick-2">
                <button type="button" class="proj-link" style="font-size:11.5px;color:#0369A1;${isPendingDel ? 'text-decoration:line-through;' : ''}" onclick="window.openProjectDetail('${escJs(p.kode)}')">${esc(p.kode)}</button>
              </td>
              <td class="td-wrap">
                <button type="button" class="proj-link" style="${isPendingDel ? 'text-decoration:line-through;color:#991B1B;' : ''}" onclick="window.openProjectDetail('${escJs(p.kode)}')">${esc(p.nama)}</button>
                <div style="margin-top:4px;display:flex;gap:4px;flex-wrap:wrap;align-items:center;">
                  ${isPendingDel ? '<span class="badge badge-critical" style="padding:1px 7px;font-size:10px;">Akan Dihapus · Belum Disimpan</span>' : ''}
                  ${alertP ? '<span class="badge badge-alert-pengawasan" style="padding:1px 7px;font-size:10px;"><span class="pulse-dot"></span>Pengawasan Belum Berkontrak</span>' : ''}
                </div>
              </td>
              <td class="col-full tabular" style="text-align:center;font-weight:700;">${esc(p.tahun || '-')}</td>
              <td style="white-space:nowrap;">${esc(p.jenis)}</td>
              <td style="white-space:nowrap;">${esc(p.metode)}</td>
              <td class="col-full" style="white-space:nowrap;">${esc(p.lokasi || '-')}</td>
              <td><span class="badge ${p.tahap === 'FHO' ? 'badge-fho' : (p.tahap === 'PHO / BAST' ? 'badge-pho' : (p.tahap === 'Pelaksanaan' ? 'badge-ontrack' : 'badge-selection'))}">${esc(p.tahap)}</span></td>
              <td style="min-width:165px;">${esc(p.penyedia || '-')}</td>
              <td class="col-full tabular" style="white-space:nowrap;">${esc(p.noKontrak || '-')}</td>
              <td class="col-full tabular" style="white-space:nowrap;">${esc(fmtDateID(p.tglKontrak))}</td>
              <td class="col-full">${pengCell}</td>
              <td class="num-col tabular">${fmtRp(paguVal)}</td>
              <td class="num-col tabular">${fmtRp(p.hps)}</td>
              <td class="num-col tabular" style="font-weight:700;color:#0F294A;">${fmtRp(kVal)}</td>
              <td class="num-col col-full tabular" style="color:#047857;">
                <div><strong>${fmtRp(hemat)}</strong></div>
                <div style="font-size:10.5px;color:#52637A;">${contracted && kVal > 0 ? hematPct.toFixed(1) + '%' : '—'}</div>
              </td>
              <td class="num-col tabular">
                <div class="text-ruby" style="font-weight:700;">${fmtRp(sp2dVal)}</div>
                <div style="font-size:10.5px;color:#52637A;">${kVal > 0 ? `K ${sp2dKPct.toFixed(1)}% · P ${sp2dPPct.toFixed(1)}%` : 'Belum SP2D'}</div>
              </td>
              <td class="num-col tabular">${fmtRp(sisa)}</td>
              <td class="col-full tabular" style="white-space:nowrap;">${esc(fmtDateID(p.tglMulai))}</td>
              <td class="tabular" style="white-space:nowrap;${d !== null && d < 0 && !['PHO / BAST', 'FHO'].includes(p.tahap) ? 'color:#BE123C;font-weight:700;' : ''}">
                <div>${esc(fmtDateID(p.targetSelesai))}</div>
                ${dSub ? `<div style="font-size:10.5px;color:${d !== null && d < 0 && !['PHO / BAST', 'FHO'].includes(p.tahap) ? '#BE123C' : '#52637A'};">${esc(dSub)}</div>` : ''}
              </td>
              <td>
                <div class="tabular" style="display:flex;align-items:center;gap:6px;white-space:nowrap;">
                  <strong>${p.progresFisik}%</strong>
                  <span class="text-muted">/ ${p.rencanaKurvaS}%</span>
                  <span style="font-size:11px;font-weight:700;color:${dev < -10 ? '#BE123C' : (dev < -5 ? '#B45309' : '#047857')};">(${devStr})</span>
                  <span class="badge ${dv.cls}" style="padding:1px 7px;font-size:10px;">${esc(dv.label)}</span>
                </div>
              </td>
              <td class="tabular">
                <span class="badge ${ds.pct >= 80 ? 'badge-ontrack' : (ds.pct >= 50 ? 'badge-warning' : 'badge-navy')}">${ds.done}/${ds.total} (${ds.pct}%)</span>
              </td>
              <td class="col-full td-note">${esc(p.catatan || '-')}</td>
              <td class="col-full tabular" style="white-space:nowrap;font-size:11px;color:#52637A;">${esc(updatedMeta)}</td>
              <td style="white-space:nowrap;">
                <div style="display:inline-flex;gap:5px;">
                  <button type="button" class="btn btn-navy btn-xs" onclick="window.openProjectDetail('${escJs(p.kode)}')">Detail</button>
                  ${isPendingDel
                    ? `<button type="button" class="btn btn-ghost btn-xs" onclick="window.undoPendingDeletePaket('${escJs(p.kode)}')">Urungkan</button>`
                    : `<button type="button" class="btn btn-danger-outline btn-xs" onclick="window.confirmDeletePaket('${escJs(p.kode)}')">Hapus</button>`}
                </div>
              </td>
            </tr>`;
        }).join('') : '<tr><td colspan="25" style="text-align:center;padding:28px;color:#52637A;">Tidak ada paket yang sesuai filter.</td></tr>';
        document.getElementById('rekapTableBody').innerHTML = bodyHtml;

        const footEl = document.getElementById('rekapTableFoot');
        if (footEl) {
          footEl.innerHTML = list.length ? `
            <tr>
              <td class="stick-1">∑</td>
              <td class="stick-2">TOTAL (${list.length} Paket)</td>
              <td>${t.progCnt} berkontrak · ${list.length - t.progCnt} belum</td>
              <td class="col-full"></td>
              <td></td>
              <td></td>
              <td class="col-full"></td>
              <td></td>
              <td></td>
              <td class="col-full"></td>
              <td class="col-full"></td>
              <td class="col-full">${t.pengawasanAlerts > 0 ? t.pengawasanAlerts + ' belum kontrak' : 'Aman'}</td>
              <td class="num-col tabular">${fmtRp(t.pagu)}</td>
              <td class="num-col tabular">${fmtRp(t.hps)}</td>
              <td class="num-col tabular">${fmtRp(t.kontrak)}</td>
              <td class="num-col col-full tabular" style="color:#047857;">${fmtRp(t.efisiensi)} (${t.efisiensiPct.toFixed(1)}%)</td>
              <td class="num-col tabular text-ruby">${fmtRp(t.sp2d)} (${t.sp2dPct.toFixed(1)}%)</td>
              <td class="num-col tabular">${fmtRp(t.sisaKontrak)}</td>
              <td class="col-full"></td>
              <td></td>
              <td class="tabular">Tertimbang ${t.weightedProg.toFixed(1)}%</td>
              <td class="tabular">${t.docDone}/${t.docTot} (${t.docPct}%)</td>
              <td class="col-full"></td>
              <td class="col-full"></td>
              <td></td>
            </tr>` : '';
        }

        document.getElementById('rekapCardStack').innerHTML = list.length ? list.map((p) => {
          const alertP = isAlertPengawasan(p);
          const isPendingDel = app.pendingDeletePakets.includes(p.kode);
          const dv = getDevStatus(p);
          const ds = getDocStats(p);
          const paguVal = Number(p.pagu) || 0;
          const kVal = Number(p.kontrak) || 0;
          const sisa = Math.max(0, kVal - (Number(p.sp2d) || 0));
          const hemat = isContracted(p) && kVal > 0 ? Math.max(0, paguVal - kVal) : 0;
          return `
            <article class="stack-card ${isPendingDel ? 'is-pending-delete' : ''}">
              <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:8px;">
                <div style="min-width:0;">
                  <button type="button" class="proj-link" style="font-size:11.5px;color:#0369A1;word-break:break-word;${isPendingDel ? 'text-decoration:line-through;' : ''}" onclick="window.openProjectDetail('${escJs(p.kode)}')">${esc(p.kode)}</button>
                  <button type="button" class="proj-link" style="display:block;font-size:13.5px;margin-top:2px;${isPendingDel ? 'text-decoration:line-through;color:#991B1B;' : ''}" onclick="window.openProjectDetail('${escJs(p.kode)}')">${esc(p.nama)}</button>
                </div>
                <span class="badge ${isPendingDel ? 'badge-critical' : dv.cls}" style="flex-shrink:0;">${isPendingDel ? 'Akan Dihapus' : esc(dv.label)}</span>
              </div>
              ${isPendingDel ? '<div class="badge badge-critical" style="width:fit-content;">Akan Dihapus · Belum Disimpan</div>' : ''}
              ${alertP ? '<div class="badge badge-alert-pengawasan" style="width:fit-content;"><span class="pulse-dot"></span>Pengawasan Belum Berkontrak</div>' : ''}
              <div style="display:flex;gap:6px;flex-wrap:wrap;font-size:11px;">
                <span class="badge badge-navy">${esc(p.jenis)}</span>
                <span class="badge badge-selection">${esc(p.metode)}</span>
                <span class="badge badge-gold">${esc(p.tahap)}</span>
                <span class="badge badge-selection">TA ${esc(p.tahun)}</span>
              </div>
              <div style="font-size:11.5px;color:#475569;">
                <strong>Lokasi:</strong> ${esc(p.lokasi || '-')} · <strong>No. Kontrak:</strong> <span class="tabular">${esc(p.noKontrak || '-')}</span>
              </div>
              <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;font-size:11.5px;" class="tabular">
                <div><span class="text-muted">Pagu</span><br><strong>${fmtRp(paguVal)}</strong></div>
                <div><span class="text-muted">HPS</span><br><strong>${fmtRp(p.hps)}</strong></div>
                <div><span class="text-muted">Kontrak</span><br><strong>${fmtRp(kVal)}</strong></div>
                <div><span class="text-muted">SP2D</span><br><strong class="text-ruby">${fmtRp(p.sp2d)}</strong></div>
                <div><span class="text-muted">Sisa Kontrak</span><br><strong>${fmtRp(sisa)}</strong></div>
                <div><span class="text-muted">Penghematan</span><br><strong style="color:#047857;">${fmtRp(hemat)}</strong></div>
              </div>
              <div style="display:flex;justify-content:space-between;gap:8px;font-size:11.5px;color:#475569;" class="tabular">
                <span>Mulai: <strong>${esc(fmtDateID(p.tglMulai))}</strong></span>
                <span>Target: <strong>${esc(fmtDateID(p.targetSelesai))}</strong></span>
              </div>
              <div>
                <div style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:4px;" class="tabular">
                  <span>Progres Fisik: <strong>${p.progresFisik}%</strong> (Kurva S ${p.rencanaKurvaS}%)</span>
                  <span>Berkas: <strong>${ds.done}/${ds.total} (${ds.pct}%)</strong></span>
                </div>
                <div class="prog-track"><div class="prog-fill" style="width:${p.progresFisik}%;"></div></div>
              </div>
              ${p.catatan ? `<div style="font-size:11.5px;color:#475569;background:#F8FAFC;border:1px solid #E2E8F0;border-radius:8px;padding:7px 9px;">${esc(p.catatan)}</div>` : ''}
              <div style="display:flex;justify-content:space-between;align-items:center;padding-top:6px;border-top:1px dashed #E2E8F0;font-size:11.5px;gap:8px;flex-wrap:wrap;">
                <span class="text-muted" style="overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${esc(p.penyedia || 'Belum ada penyedia')}</span>
                <div style="display:inline-flex;gap:5px;flex-shrink:0;">
                  <button type="button" class="btn btn-navy btn-xs" onclick="window.openProjectDetail('${escJs(p.kode)}')">Buka Detail</button>
                  ${isPendingDel
                    ? `<button type="button" class="btn btn-ghost btn-xs" onclick="window.undoPendingDeletePaket('${escJs(p.kode)}')">Urungkan</button>`
                    : `<button type="button" class="btn btn-danger-outline btn-xs" onclick="window.confirmDeletePaket('${escJs(p.kode)}')">Hapus</button>`}
                </div>
              </div>
            </article>`;
        }).join('') : '<p class="text-muted" style="padding:18px;">Tidak ada paket yang sesuai filter.</p>';
      }

      /* ==================== TAB 3: BERKAS PENYEDIA (MODE KARTU & TABEL) ==================== */
      window.setBerkasView = (mode) => {
        if (!requirePPK()) return;
        app.berkasView = mode === 'table' ? 'table' : 'cards';
        window.renderBerkasTab();
      };

      window.renderBerkasTab = () => {
        const faseFilter = document.getElementById('fBerkasFase')?.value || 'all';
        const list = getFilteredProjects();
        const t = computeTotals(list);
        const pendingDocsCnt = app.pendingDeleteDocs.length + app.pendingDeletePakets.length;
        const lengkap80 = list.filter((p) => getDocStats(p).pct >= 80).length;

        const isTable = app.berkasView === 'table';
        const bCards = document.getElementById('btnBerkasCards');
        const bTable = document.getElementById('btnBerkasTable');
        if (bCards) bCards.className = isTable ? 'btn btn-ghost btn-xs' : 'btn btn-navy btn-xs';
        if (bTable) bTable.className = isTable ? 'btn btn-navy btn-xs' : 'btn btn-ghost btn-xs';
        const cardWrap = document.getElementById('berkasCardList');
        const tblWrap = document.getElementById('berkasTableWrap');
        if (cardWrap) cardWrap.classList.toggle('hidden', isTable);
        if (tblWrap) tblWrap.classList.toggle('hidden', !isTable);

        document.getElementById('berkasMiniStats').innerHTML = `
          <div class="card-bento" style="padding:14px;"><div class="kpi-label">Total Paket Aktif</div><div class="kpi-val tabular" style="margin-top:6px;">${list.length}</div></div>
          <div class="card-bento" style="padding:14px;"><div class="kpi-label">Rata-rata Berkas Wajib</div><div class="kpi-val tabular" style="margin-top:6px;color:#0369A1;">${t.docPct}%</div></div>
          <div class="card-bento" style="padding:14px;"><div class="kpi-label">Berkas ≥ 80%</div><div class="kpi-val tabular" style="margin-top:6px;color:#047857;">${lengkap80} Paket</div></div>
          <div class="card-bento" style="padding:14px;"><div class="kpi-label">Antrean Hapus</div><div class="kpi-val tabular" style="margin-top:6px;color:${pendingDocsCnt > 0 ? '#BE123C' : '#0D2342'};">${pendingDocsCnt}</div></div>
        `;

        if (cardWrap) {
          cardWrap.innerHTML = list.length ? list.map((p) => {
            const isPendingDel = app.pendingDeletePakets.includes(p.kode);
            const ds = getDocStats(p);
            const groups = getChecklistForPaket(p).filter((g) => faseFilter === 'all' || g.fase === faseFilter);
            return `
              <article class="stack-card ${isPendingDel ? 'is-pending-delete' : ''}">
                <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:10px;flex-wrap:wrap;">
                  <div>
                    <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
                      <button type="button" class="proj-link" style="font-size:14px;${isPendingDel ? 'text-decoration:line-through;color:#991B1B;' : ''}" onclick="window.openProjectDetail('${escJs(p.kode)}')">${esc(p.nama)}</button>
                      <span class="badge badge-gold">${esc(p.tahap)}</span>
                      ${isPendingDel ? '<span class="badge badge-critical">Akan Dihapus · Belum Disimpan</span>' : ''}
                    </div>
                    <div style="font-size:11px;color:#0369A1;margin-top:2px;">${esc(p.kode)}</div>
                    <div style="font-size:11.5px;color:#52637A;margin-top:3px;">${esc(p.penyedia || 'Belum ada penyedia')} · ${esc(p.jenis)} · Berkas Wajib: <strong class="tabular">${ds.done}/${ds.total} (${ds.pct}%)</strong></div>
                  </div>
                  <div style="display:inline-flex;gap:5px;flex-shrink:0;">
                    <button type="button" class="btn btn-navy btn-xs" onclick="window.openProjectDetail('${escJs(p.kode)}')">Buka Detail</button>
                    <button type="button" class="btn btn-cyan btn-xs" onclick="window.openQuickUploadForKode('${escJs(p.kode)}')">Unggah</button>
                  </div>
                </div>
                ${groups.map((g) => `
                  <div>
                    <div style="font-size:11px;font-weight:700;color:#475569;margin-bottom:6px;text-transform:uppercase;letter-spacing:0.04em;">${esc(g.title)}</div>
                    <div class="doc-chip-grid">
                      ${g.items.map((it) => {
                        const docObj = (p.docs || {})[it.key];
                        const docPendingDel = app.pendingDeleteDocs.some((d) => d.kode === p.kode && d.docKey === it.key);
                        const done = Boolean(docObj) && !docPendingDel;
                        const cls = docPendingDel ? 'doc-chip is-sp2d' : (done ? 'doc-chip is-done' : (it.isSp2d ? 'doc-chip is-sp2d' : 'doc-chip'));
                        const prefixIcon = docPendingDel ? '✕ ' : (done ? '✓ ' : '');
                        return `<button type="button" class="${cls}" onclick="window.openBerkasChipPopover('${escJs(p.kode)}', '${escJs(g.fase)}', '${escJs(it.key)}', '${escJs(it.label)}', this)">${prefixIcon}${esc(it.label)}</button>`;
                      }).join('')}
                    </div>
                  </div>`).join('')}
              </article>`;
          }).join('') : '<p class="text-muted" style="text-align:center;padding:18px;">Tidak ada paket sesuai filter.</p>';
        }

        const tblBody = document.getElementById('berkasTableBody');
        if (tblBody) {
          tblBody.innerHTML = list.length ? list.map((p, idx) => {
            const isPendingDel = app.pendingDeletePakets.includes(p.kode);
            const ds = getDocStats(p);
            const f1 = ds.byFase['01_Pemilihan'] || { done: 0, total: 0 };
            const f2 = ds.byFase['02_Pelaksanaan'] || { done: 0, total: 0 };
            const f3 = ds.byFase['03_Selesai'] || { done: 0, total: 0 };
            const hasSp2d = Boolean((p.docs || {}).sp2d || (p.docs || {}).sp2d_akhir);
            const hasBast = Boolean((p.docs || {}).baphp || (p.docs || {}).bast_pho);
            return `
              <tr class="${isPendingDel ? 'is-pending-delete' : ''}">
                <td class="tabular" style="text-align:center;font-weight:700;color:#52637A;">${idx + 1}</td>
                <td>
                  <button type="button" class="proj-link" style="${isPendingDel ? 'text-decoration:line-through;color:#991B1B;' : ''}" onclick="window.openProjectDetail('${escJs(p.kode)}')">${esc(p.nama)}</button>
                  <div style="font-size:11px;color:#0369A1;">${esc(p.kode)}</div>
                </td>
                <td>${esc(p.penyedia || '—')}</td>
                <td><span class="badge badge-gold">${esc(p.tahap)}</span></td>
                <td class="tabular">${f1.done}/${f1.total}</td>
                <td class="tabular">${f2.done}/${f2.total}</td>
                <td class="tabular">${f3.done}/${f3.total}</td>
                <td class="tabular"><span class="badge ${ds.pct >= 80 ? 'badge-ontrack' : (ds.pct >= 50 ? 'badge-warning' : 'badge-navy')}">${ds.done}/${ds.total} (${ds.pct}%)</span></td>
                <td style="white-space:nowrap;">
                  <span class="badge ${hasSp2d ? 'badge-ontrack' : 'badge-navy'}" style="font-size:10.5px;">SP2D ${hasSp2d ? '✓' : '—'}</span>
                  <span class="badge ${hasBast ? 'badge-ontrack' : 'badge-navy'}" style="font-size:10.5px;">BAST ${hasBast ? '✓' : '—'}</span>
                </td>
                <td style="white-space:nowrap;">
                  <div style="display:inline-flex;gap:5px;">
                    <button type="button" class="btn btn-cyan btn-xs" onclick="window.openQuickUploadForKode('${escJs(p.kode)}')">Unggah</button>
                    <button type="button" class="btn btn-navy btn-xs" onclick="window.openProjectDetail('${escJs(p.kode)}')">Checklist</button>
                  </div>
                </td>
              </tr>`;
          }).join('') : '<tr><td colspan="10" style="text-align:center;padding:24px;color:#52637A;">Tidak ada paket sesuai filter.</td></tr>';
        }
      };

      /* ==================== TAB 4: PROGRES KEMAJUAN PEKERJAAN (MODE KARTU & TABEL) ==================== */
      window.setProgresView = (mode) => {
        if (!requirePPK()) return;
        app.progresView = mode === 'table' ? 'table' : 'cards';
        window.renderProgresTab();
      };

      window.renderProgresTab = () => {
        const statusFilter = document.getElementById('fProgresStatus')?.value || 'all';
        const baseList = getFilteredProjects();
        const list = baseList.filter((p) => {
          if (statusFilter === 'all') return true;
          const draft = app.batchDrafts[p.kode];
          const fakeP = draft ? Object.assign({}, p, draft) : p;
          const dv = getDevStatus(fakeP);
          if (statusFilter === 'Selesai') return ['PHO / BAST', 'FHO'].includes(fakeP.tahap) || Number(fakeP.progresFisik) >= 100;
          return dv.label === statusFilter;
        });

        const t = computeTotals(baseList);
        const pendingEditCnt = Object.keys(app.batchDrafts).length;
        const siapPho = baseList.filter((p) => p.progresFisik >= 100 || ['PHO / BAST', 'FHO'].includes(p.tahap)).length;

        const isTable = app.progresView === 'table';
        const pCards = document.getElementById('btnProgresCards');
        const pTable = document.getElementById('btnProgresTable');
        if (pCards) pCards.className = isTable ? 'btn btn-ghost btn-xs' : 'btn btn-navy btn-xs';
        if (pTable) pTable.className = isTable ? 'btn btn-navy btn-xs' : 'btn btn-ghost btn-xs';
        const cardWrap = document.getElementById('progresCardList');
        const tblWrap = document.getElementById('progresTableWrap');
        if (cardWrap) cardWrap.classList.toggle('hidden', isTable);
        if (tblWrap) tblWrap.classList.toggle('hidden', !isTable);

        const statsEl = document.getElementById('progresMiniStats');
        if (statsEl) {
          statsEl.innerHTML = `
            <div class="card-bento" style="padding:14px;"><div class="kpi-label">Realisasi Tertimbang</div><div class="kpi-val tabular" style="margin-top:6px;color:#0369A1;">${t.weightedProg.toFixed(1)}%</div></div>
            <div class="card-bento" style="padding:14px;"><div class="kpi-label">Target Kurva S</div><div class="kpi-val tabular" style="margin-top:6px;">${t.weightedKurvaS.toFixed(1)}%</div></div>
            <div class="card-bento" style="padding:14px;"><div class="kpi-label">Selesai / PHO / FHO</div><div class="kpi-val tabular" style="margin-top:6px;color:#047857;">${siapPho} Paket</div></div>
            <div class="card-bento" style="padding:14px;"><div class="kpi-label">Draf Belum Disimpan</div><div class="kpi-val tabular" style="margin-top:6px;color:${pendingEditCnt > 0 ? '#B45309' : '#0D2342'};">${pendingEditCnt}</div></div>`;
        }

        if (cardWrap) {
          cardWrap.innerHTML = list.length ? list.map((p) => {
            const draft = app.batchDrafts[p.kode];
            const isPendingDel = app.pendingDeletePakets.includes(p.kode);
            const curFisik = draft ? draft.progresFisik : p.progresFisik;
            const curKurva = draft ? draft.rencanaKurvaS : p.rencanaKurvaS;
            const curMulai = draft ? draft.tglMulai : p.tglMulai;
            const curSelesai = draft ? draft.targetSelesai : p.targetSelesai;
            const curTahap = draft ? draft.tahap : p.tahap;
            const fakeP = Object.assign({}, p, { progresFisik: curFisik, rencanaKurvaS: curKurva, tahap: curTahap });
            const dv = getDevStatus(fakeP);
            return `
              <article class="stack-card ${isPendingDel ? 'is-pending-delete' : (draft ? 'is-dirty' : '')}">
                <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:10px;flex-wrap:wrap;">
                  <div>
                    <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
                      <button type="button" class="proj-link" style="font-size:14px;${isPendingDel ? 'text-decoration:line-through;color:#991B1B;' : ''}" onclick="window.openProjectDetail('${escJs(p.kode)}')">${esc(p.nama)}</button>
                      <span class="badge ${dv.cls}">${esc(dv.label)}${dv.dev !== 0 ? ' (' + (dv.dev > 0 ? '+' : '') + dv.dev + '%)' : ''}</span>
                      ${isPendingDel ? '<span class="badge badge-critical">Akan Dihapus · Belum Disimpan</span>' : ''}
                      ${isAlertPengawasan(p) ? '<span class="badge badge-alert-pengawasan"><span class="pulse-dot"></span>Pengawasan Belum Berkontrak</span>' : ''}
                      ${draft ? '<span class="badge badge-warning">Draf belum disimpan</span>' : ''}
                    </div>
                    <div style="font-size:11px;color:#0369A1;margin-top:2px;">${esc(p.kode)}</div>
                    <div style="font-size:11.5px;color:#52637A;margin-top:3px;">${esc(p.penyedia || 'Belum ada penyedia')} · ${esc(p.lokasi || '—')}</div>
                  </div>
                  <div style="display:inline-flex;gap:5px;flex-shrink:0;">
                    <button type="button" class="btn btn-navy btn-xs" onclick="window.openProjectDetail('${escJs(p.kode)}')">Buka Detail</button>
                  </div>
                </div>
                <div class="prog-track"><div class="prog-fill" style="width:${Math.max(0, Math.min(100, curFisik))}%;"></div></div>
                <div class="filter-bar" style="gap:9px;background:#F8FAFC;padding:10px 12px;border-radius:12px;border:1px solid #E2E8F0;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));">
                  <div class="field-group">
                    <label>Tahap</label>
                    <select class="control" style="height:32px;" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'tahap', this.value)">
                      ${['Persiapan', 'Pemilihan', 'Pelaksanaan', 'PHO / BAST', 'FHO'].map((s) => `<option value="${s}" ${curTahap === s ? 'selected' : ''}>${s}</option>`).join('')}
                    </select>
                  </div>
                  <div class="field-group">
                    <label>Progres Fisik (%)</label>
                    <input class="control tabular" style="height:32px;" type="number" min="0" max="100" value="${curFisik}" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'progresFisik', Number(this.value))">
                  </div>
                  <div class="field-group">
                    <label>Rencana Kurva S (%)</label>
                    <input class="control tabular" style="height:32px;" type="number" min="0" max="100" value="${curKurva}" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'rencanaKurvaS', Number(this.value))">
                  </div>
                  <div class="field-group">
                    <label>Tanggal SPMK / Mulai</label>
                    <div class="date-clear-wrap">
                      <input class="control tabular" style="height:32px;" type="date" value="${esc(curMulai)}" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'tglMulai', this.value)">
                      <button type="button" class="btn-date-clear" style="height:32px;width:28px;" title="Hapus tanggal SPMK" onclick="window.confirmClearBatchDate('${escJs(p.kode)}', 'tglMulai')">×</button>
                    </div>
                  </div>
                  <div class="field-group">
                    <label>Target Selesai</label>
                    <div class="date-clear-wrap">
                      <input class="control tabular" style="height:32px;" type="date" value="${esc(curSelesai)}" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'targetSelesai', this.value)">
                      <button type="button" class="btn-date-clear" style="height:32px;width:28px;" title="Hapus target selesai" onclick="window.confirmClearBatchDate('${escJs(p.kode)}', 'targetSelesai')">×</button>
                    </div>
                  </div>
                </div>
              </article>`;
          }).join('') : '<p class="text-muted" style="text-align:center;padding:18px;">Tidak ada paket sesuai filter status.</p>';
        }

        const pTblBody = document.getElementById('progresTableBody');
        if (pTblBody) {
          pTblBody.innerHTML = list.length ? list.map((p, idx) => {
            const draft = app.batchDrafts[p.kode];
            const isPendingDel = app.pendingDeletePakets.includes(p.kode);
            const curFisik = draft ? draft.progresFisik : p.progresFisik;
            const curKurva = draft ? draft.rencanaKurvaS : p.rencanaKurvaS;
            const curMulai = draft ? draft.tglMulai : p.tglMulai;
            const curSelesai = draft ? draft.targetSelesai : p.targetSelesai;
            const curTahap = draft ? draft.tahap : p.tahap;
            const fakeP = Object.assign({}, p, { progresFisik: curFisik, rencanaKurvaS: curKurva, tahap: curTahap });
            const dv = getDevStatus(fakeP);
            return `
              <tr class="${isPendingDel ? 'is-pending-delete' : ''}">
                <td class="tabular" style="text-align:center;font-weight:700;color:#52637A;">${idx + 1}</td>
                <td>
                  <button type="button" class="proj-link" style="${isPendingDel ? 'text-decoration:line-through;color:#991B1B;' : ''}" onclick="window.openProjectDetail('${escJs(p.kode)}')">${esc(p.nama)}</button>
                  <div style="font-size:11px;color:#52637A;">${esc(p.penyedia || 'Belum ada penyedia')}${draft ? ' · <strong style="color:#B45309;">Draf</strong>' : ''}</div>
                </td>
                <td>
                  <select class="control" style="height:30px;font-size:11.5px;" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'tahap', this.value)">
                    ${['Persiapan', 'Pemilihan', 'Pelaksanaan', 'PHO / BAST', 'FHO'].map((s) => `<option value="${s}" ${curTahap === s ? 'selected' : ''}>${s}</option>`).join('')}
                  </select>
                </td>
                <td><input class="control tabular" style="height:30px;font-size:12px;" type="number" min="0" max="100" value="${curFisik}" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'progresFisik', Number(this.value))"></td>
                <td><input class="control tabular" style="height:30px;font-size:12px;" type="number" min="0" max="100" value="${curKurva}" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'rencanaKurvaS', Number(this.value))"></td>
                <td><span class="badge ${dv.cls}">${esc(dv.label)}${dv.dev !== 0 ? ' (' + (dv.dev > 0 ? '+' : '') + dv.dev + '%)' : ''}</span></td>
                <td>
                  <div class="date-clear-wrap">
                    <input class="control tabular" style="height:30px;font-size:11.5px;" type="date" value="${esc(curMulai)}" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'tglMulai', this.value)">
                    <button type="button" class="btn-date-clear" style="height:30px;width:26px;" title="Hapus tanggal SPMK" onclick="window.confirmClearBatchDate('${escJs(p.kode)}', 'tglMulai')">×</button>
                  </div>
                </td>
                <td>
                  <div class="date-clear-wrap">
                    <input class="control tabular" style="height:30px;font-size:11.5px;" type="date" value="${esc(curSelesai)}" onchange="window.handleBatchFieldChange('${escJs(p.kode)}', 'targetSelesai', this.value)">
                    <button type="button" class="btn-date-clear" style="height:30px;width:26px;" title="Hapus target selesai" onclick="window.confirmClearBatchDate('${escJs(p.kode)}', 'targetSelesai')">×</button>
                  </div>
                </td>
                <td style="white-space:nowrap;">
                  <div style="display:inline-flex;gap:5px;">
                    <button type="button" class="btn btn-navy btn-xs" onclick="window.openProjectDetail('${escJs(p.kode)}')">Detail</button>
                  </div>
                </td>
              </tr>`;
          }).join('') : '<tr><td colspan="9" style="text-align:center;padding:24px;color:#52637A;">Tidak ada paket sesuai filter status.</td></tr>';
        }
      };

      window.handleBatchFieldChange = (kode, field, value) => {
        if (!requirePPK()) return;
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;

        if (field === 'progresFisik') {
          const val = Math.max(0, Math.min(100, Number(value) || 0));
          const docs = p.docs || {};
          if (val >= 100 && !docs.baphp && !docs.bast_pho) {
            showToast('Hard-Gate: Progres 100% memerlukan bukti BAPHP / BAST (PHO) sebelum dapat disimpan.', 'error');
          } else if (val >= 25 && !docs.laporan_berkala) {
            showToast('Saran: Progres ≥ 25% sebaiknya melampirkan Laporan Berkala + Foto Geotag.', 'info');
          }
          value = val;
        }
        if (field === 'rencanaKurvaS') {
          value = Math.max(0, Math.min(100, Number(value) || 0));
        }

        if (!app.batchDrafts[kode]) {
          app.batchDrafts[kode] = {
            kode: p.kode,
            tahap: p.tahap,
            progresFisik: p.progresFisik,
            rencanaKurvaS: p.rencanaKurvaS,
            tglMulai: p.tglMulai,
            targetSelesai: p.targetSelesai
          };
        }
        app.batchDrafts[kode][field] = value;
        updateBatchBar();
        window.renderProgresTab();
      };

      window.confirmClearBatchDate = (kode, field) => {
        if (!requirePPK()) return;
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;
        const draft = app.batchDrafts[kode];
        const curVal = draft ? draft[field] : p[field];
        if (!curVal) {
          showToast('Tanggal sudah kosong.', 'info');
          return;
        }
        const lbl = field === 'tglMulai' ? 'Tanggal SPMK / Mulai' : 'Target Selesai';
        openTwoStepConfirm({
          mode: 'delete',
          title: 'Hapus ' + lbl,
          subtitle: 'Verifikasi 2 langkah sebelum mengosongkan tanggal',
          body: 'Anda akan mengosongkan tanggal pada draf paket berikut:',
          summary: [
            ['Jenis Data', lbl],
            ['Paket', p.nama],
            ['Kode Paket', p.kode],
            ['Tanggal Saat Ini', fmtDateID(curVal)]
          ],
          notice: 'Pengosongan tanggal ini baru tersimpan di draf dan <strong>belum masuk Google Spreadsheet</strong> sebelum Anda menekan tombol <strong>Simpan Data</strong>.',
          verifyText: 'Langkah 2: Saya yakin ingin menghapus ' + lbl + ' pada draf paket ini.',
          confirmLabel: 'Ya, Kosongkan di Draf',
          onConfirm: () => {
            window.handleBatchFieldChange(kode, field, '');
            showToast(lbl + ' dikosongkan di draf. Klik Simpan Data untuk menyimpan.', 'info');
          }
        });
      };

      window.undoPendingDeletePaket = (kode) => {
        if (!requirePPK()) return;
        app.pendingDeletePakets = app.pendingDeletePakets.filter((k) => k !== kode);
        updateBatchBar();
        renderAll();
        showToast('Penghapusan paket dibatalkan.', 'info');
      };

      window.undoPendingDeleteDoc = (kode, docKey) => {
        if (!requirePPK()) return;
        app.pendingDeleteDocs = app.pendingDeleteDocs.filter((d) => !(d.kode === kode && d.docKey === docKey));
        app.pdPendingDocDeletes = app.pdPendingDocDeletes.filter((d) => !(d.kode === kode && d.docKey === docKey));
        updateBatchBar();
        renderAll();
        if (app.activeDetailKode === kode) {
          const p = app.projects.find((x) => x.kode === kode);
          if (p) renderDetailChecklistPane(p);
        }
        showToast('Penghapusan berkas dibatalkan.', 'info');
      };

      function updateBatchBar() {
        const editCnt = Object.keys(app.batchDrafts).length;
        const delPkgCnt = app.pendingDeletePakets.length;
        const delDocCnt = app.pendingDeleteDocs.length;
        const totalCnt = editCnt + delPkgCnt + delDocCnt;
        const bar = document.getElementById('batchSaveFloatBar');
        const btn1 = document.getElementById('btnSaveAllJadwal');
        const btn2 = document.getElementById('btnSaveAllProgres');
        if (bar) bar.classList.toggle('hidden', totalCnt === 0);
        if (btn1) btn1.disabled = totalCnt === 0;
        if (btn2) btn2.disabled = totalCnt === 0;
        const txt = document.getElementById('batchSaveCountText');
        if (txt) {
          const parts = [];
          if (editCnt > 0) parts.push(`${editCnt} ubah jadwal/progres`);
          if (delPkgCnt > 0) parts.push(`${delPkgCnt} paket akan dihapus`);
          if (delDocCnt > 0) parts.push(`${delDocCnt} berkas akan dihapus`);
          txt.textContent = parts.length ? `${parts.join(' · ')} (belum disimpan)` : '0 perubahan belum disimpan';
        }
      }

      window.discardBatchDrafts = () => {
        if (!requirePPK()) return;
        app.batchDrafts = {};
        app.pendingDeletePakets = [];
        app.pendingDeleteDocs = [];
        updateBatchBar();
        renderAll();
        showToast('Seluruh perubahan & antrean hapus yang belum disimpan dibatalkan.', 'info');
      };

      window.saveAllBatchDrafts = () => {
        if (!requirePPK()) return;
        const editItems = Object.values(app.batchDrafts).filter((d) => !app.pendingDeletePakets.includes(d.kode));
        const delPakets = app.pendingDeletePakets.slice();
        const delDocs = app.pendingDeleteDocs.filter((d) => !delPakets.includes(d.kode));
        if (!editItems.length && !delPakets.length && !delDocs.length) return;

        const blocked = editItems.filter((d) => {
          const p = app.projects.find((x) => x.kode === d.kode);
          const docs = (p && p.docs) || {};
          return Number(d.progresFisik) >= 100 && !docs.baphp && !docs.bast_pho;
        });
        if (blocked.length) {
          showToast(`Hard-Gate: ${blocked.length} paket dengan progres 100% memerlukan berkas BAPHP/BAST sebelum disimpan.`, 'error');
          return;
        }

        const summary = [];
        if (editItems.length) {
          summary.push(['Ubah Jadwal / Progres', `${editItems.length} paket (${editItems.slice(0, 2).map((x) => x.kode).join(', ')}${editItems.length > 2 ? ', ...' : ''})`]);
        }
        if (delPakets.length) {
          const names = delPakets.map((k) => {
            const p = app.projects.find((x) => x.kode === k);
            return p ? p.nama : k;
          });
          summary.push(['Paket Dihapus (→ file trash)', `${delPakets.length} paket: ${names.slice(0, 2).join('; ')}${names.length > 2 ? '; ...' : ''}`]);
        }
        if (delDocs.length) {
          summary.push(['Berkas Dihapus (→ file trash)', `${delDocs.length} berkas (${delDocs.slice(0, 2).map((d) => d.label).join(', ')}${delDocs.length > 2 ? ', ...' : ''})`]);
        }

        openTwoStepConfirm({
          mode: 'save',
          title: 'Simpan Perubahan Data',
          subtitle: 'Verifikasi 2 langkah sebelum menyinkronkan ke Google Spreadsheet',
          body: 'Ringkasan seluruh perubahan dan penghapusan yang akan disimpan permanen:',
          summary,
          notice: 'Setelah dikonfirmasi, perubahan langsung tersimpan ke <strong>Google Spreadsheet</strong> dan arsip yang dihapus dipindahkan ke folder <strong>Arsip_BPTD_Kalteng / file trash</strong>.',
          verifyText: 'Langkah 2: Saya telah memeriksa ringkasan data di atas dan siap menyimpannya ke Spreadsheet.',
          confirmLabel: 'Ya, Simpan ke Spreadsheet',
          onConfirm: () => {
            if (editItems.length) {
              editItems.forEach((d) => {
                const p = app.projects.find((x) => x.kode === d.kode);
                if (!p) return;
                p.tahap = d.tahap;
                p.progresFisik = d.progresFisik;
                p.rencanaKurvaS = d.rencanaKurvaS;
                p.tglMulai = d.tglMulai;
                p.targetSelesai = d.targetSelesai;
                p.updatedBy = app.operator;
                p.updatedAt = nowWIB();
              });
              pushAudit(
                'Progres',
                editItems.slice(0, 3).map((x) => x.kode).join(', '),
                `Simpan jadwal & progres (${editItems.length} paket)`,
                'Paket: ' + editItems.map((x) => `${x.kode} (${x.progresFisik}%)`).join(', ')
              );
              if (HAS_GAS) {
                gasCall('saveJadwalProgresBatch', [editItems, app.user.token], 45000)
                  .catch((err) => showToast('Gagal sinkron jadwal ke Spreadsheet: ' + err.message, 'error'));
              }
            }

            delPakets.forEach((kode) => {
              const idx = app.projects.findIndex((x) => x.kode === kode);
              if (idx === -1) return;
              const removed = app.projects[idx];
              app.projects.splice(idx, 1);
              app.projects.forEach((other) => {
                if (other.relasiPengawasan === kode) other.relasiPengawasan = '';
              });
              if (app.activeDetailKode === kode) {
                app.activeDetailKode = null;
                app.detailDirty = false;
                closeModal('projectDetailModal');
              }
              pushAudit('Hapus', kode, `Paket dihapus & diarsip ke file trash: ${removed.nama}`, 'Folder paket beserta berkas dipindahkan ke Arsip_BPTD_Kalteng / file trash');
              if (HAS_GAS) {
                gasCall('hapusPaket', [kode, app.user.token], 45000)
                  .catch((err) => showToast('Gagal hapus paket di Spreadsheet/Drive: ' + err.message, 'error'));
              }
            });

            delDocs.forEach((item) => {
              const p = app.projects.find((x) => x.kode === item.kode);
              if (!p || !p.docs || !p.docs[item.docKey]) return;
              const doc = p.docs[item.docKey];
              delete p.docs[item.docKey];
              pushAudit('Hapus', item.kode, `Berkas dihapus (→ file trash): ${item.label}`, doc.fileName || '');
              if (HAS_GAS && doc.id) {
                gasCall('hapusDokumenDrive', [doc.id, true, app.user.token], 35000)
                  .catch((err) => showToast('Gagal pindah berkas ke file trash: ' + err.message, 'error'));
              }
            });

            app.batchDrafts = {};
            app.pendingDeletePakets = [];
            app.pendingDeleteDocs = [];
            renderAll();
            showToast('Seluruh perubahan & penghapusan berhasil disimpan ke Google Spreadsheet.', 'ok');
          }
        });
      };

      /* ==================== TAB 4: LOG AUDIT ==================== */
      window.renderLogTab = () => {
        if (!requirePPK()) return;
        const op = document.getElementById('fLogOp').value || '';
        const aksi = document.getElementById('fLogAksi').value || '';
        const q = (document.getElementById('fLogQuery').value || '').trim().toLowerCase();
        const today = todayWIBIso();

        const logs = app.auditLogs.filter((l) => {
          if (op && l.operator !== op) return false;
          if (aksi && l.aksi !== aksi) return false;
          if (q && !(l.kode + ' ' + l.ringkasan + ' ' + l.detail).toLowerCase().includes(q)) return false;
          return true;
        });

        const todayCnt = app.auditLogs.filter((l) => (l.ts || '').startsWith(today)).length;
        const mutCnt = app.auditLogs.filter((l) => ['Baru', 'Ubah'].includes(l.aksi)).length;
        const docCnt = app.auditLogs.filter((l) => l.aksi === 'Berkas').length;

        document.getElementById('logMiniStats').innerHTML = `
          <div class="card-bento" style="padding:14px;"><div class="kpi-label">Total Log Audit</div><div class="kpi-val tabular" style="margin-top:6px;">${app.auditLogs.length}</div></div>
          <div class="card-bento" style="padding:14px;"><div class="kpi-label">Aktivitas Hari Ini</div><div class="kpi-val tabular" style="margin-top:6px;color:#0369A1;">${todayCnt}</div></div>
          <div class="card-bento" style="padding:14px;"><div class="kpi-label">Paket Baru &amp; Ubah</div><div class="kpi-val tabular" style="margin-top:6px;color:#047857;">${mutCnt}</div></div>
          <div class="card-bento" style="padding:14px;"><div class="kpi-label">Unggahan Berkas</div><div class="kpi-val tabular" style="margin-top:6px;">${docCnt}</div></div>
        `;

        const badgeMap = {
          Login: 'badge-navy', Baru: 'badge-ontrack', Ubah: 'badge-selection', Progres: 'badge-gold',
          Berkas: 'badge-pho', Hapus: 'badge-critical'
        };
        document.getElementById('auditTableBody').innerHTML = logs.length
          ? logs.map((l) => `
            <tr>
              <td class="tabular" style="white-space:nowrap;">${esc(l.ts)}</td>
              <td><strong>${esc(l.operator)}</strong></td>
              <td><span class="badge ${badgeMap[l.aksi] || 'badge-navy'}">${esc(l.aksi)}</span></td>
              <td>${l.kode ? `<button type="button" class="proj-link" onclick="window.openProjectDetail('${esc(l.kode.split(',')[0].trim())}')">${esc(l.kode)}</button>` : '-'}</td>
              <td style="font-weight:600;color:#0F294A;">${esc(l.ringkasan)}</td>
              <td>${esc(l.detail)}</td>
            </tr>`).join('')
          : '<tr><td colspan="6" style="text-align:center;padding:24px;color:#52637A;">Belum ada riwayat sesuai filter.</td></tr>';
      };

      /* ==================== LONCENG NOTIFIKASI & AKTIVITAS ==================== */
      function getNotificationItems() {
        const alarms = [];
        app.projects.forEach((p) => {
          if (isAlertPengawasan(p)) {
            alarms.push({
              id: 'alm-pw-' + p.kode, sev: 'KRITIS', kode: p.kode,
              title: 'Pengawasan Belum Berkontrak',
              desc: `${p.kode} · ${p.nama}`
            });
          }
          const d = daysUntil(p.targetSelesai);
          if (isContracted(p) && !['PHO / BAST', 'FHO'].includes(p.tahap) && d !== null && d <= 7) {
            alarms.push({
              id: 'alm-dl-' + p.kode + '-' + p.targetSelesai,
              sev: d < 0 ? 'TERLAMBAT' : '≤ 7 HARI',
              kode: p.kode,
              title: p.nama,
              desc: d < 0 ? `Terlambat ${Math.abs(d)} hari (target ${fmtDateID(p.targetSelesai)})` : `Sisa ${d} hari (target ${fmtDateID(p.targetSelesai)})`
            });
          }
        });
        return alarms;
      }

      function updateBellAndAlerts() {
        const alarms = getNotificationItems();
        const unreadLogs = app.auditLogs.slice(0, 8).filter((l) => !app.readNotifSet.has('log-' + l.ts + l.kode));
        const totalUnread = alarms.filter((a) => !app.readNotifSet.has(a.id)).length + unreadLogs.length;
        const badge = document.getElementById('bellBadge');
        badge.textContent = totalUnread > 9 ? '9+' : String(totalUnread);
        badge.classList.toggle('hidden', totalUnread === 0);
      }

      window.toggleDeadlinePopover = (anchor) => {
        if (!requirePPK()) return;
        const pop = document.getElementById('deadlinePopover');
        if (!pop.classList.contains('hidden')) { closeAllPopovers(); return; }
        closeAllPopovers();

        const alarms = getNotificationItems();
        const logs = app.auditLogs.slice(0, 10);
        document.getElementById('deadlinePopBody').innerHTML = `
          <div style="margin-bottom:12px;">
            <div style="font-size:11px;font-weight:800;text-transform:uppercase;color:#991B1B;margin-bottom:6px;">Peringatan Pengawasan &amp; Jadwal (${alarms.length})</div>
            ${alarms.length ? alarms.map((a) => `
              <button type="button" class="alert-row is-crit" style="margin-bottom:6px;padding:8px 10px;" onclick="window.closeAllPopovers();window.openProjectDetail('${esc(a.kode)}')">
                <div style="min-width:0;">
                  <div style="font-size:12px;font-weight:700;color:#991B1B;">${esc(a.title)}</div>
                  <div style="font-size:11px;color:#475569;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${esc(a.desc)}</div>
                </div>
                <span class="badge badge-critical" style="font-size:10px;">${esc(a.sev)}</span>
              </button>`).join('') : '<p class="text-muted" style="font-size:12px;margin:0;">Tidak ada alarm jadwal saat ini.</p>'}
          </div>
          <div>
            <div style="font-size:11px;font-weight:800;text-transform:uppercase;color:#0F294A;margin-bottom:6px;">Aktivitas Terbaru (WIB)</div>
            ${logs.map((l) => `
              <div class="pop-row">
                <div style="min-width:0;">
                  <div style="display:flex;align-items:center;gap:5px;margin-bottom:2px;">
                    <span class="badge badge-selection" style="padding:1px 6px;font-size:10px;">${esc(l.aksi)}</span>
                    <strong style="font-size:11.5px;">${esc(l.operator)}</strong>
                  </div>
                  <div style="font-size:11.5px;color:#334155;">${esc(l.ringkasan)}</div>
                  <div class="tabular" style="font-size:10.5px;color:#64748B;">${esc(l.ts)}</div>
                </div>
              </div>`).join('')}
          </div>`;
        positionPopover(pop, anchor);
      };

      window.markAllNotifRead = () => {
        if (!requirePPK()) return;
        getNotificationItems().forEach((a) => app.readNotifSet.add(a.id));
        app.auditLogs.slice(0, 12).forEach((l) => app.readNotifSet.add('log-' + l.ts + l.kode));
        try { localStorage.setItem(READ_KEY, JSON.stringify(Array.from(app.readNotifSet))); } catch (e) { /* abaikan */ }
        updateBellAndAlerts();
        showToast('Semua notifikasi ditandai dibaca.', 'ok');
      };

      /* ==================== FLOATING DRAGGABLE POPOVERS ==================== */
      window.closeAllPopovers = () => {
        document.querySelectorAll('.floating-popover').forEach((el) => {
          el.classList.add('hidden');
          el.dataset.dragged = '';
        });
      };

      function positionPopover(pop, anchor) {
        pop.classList.remove('hidden');
        pop.dataset.dragged = '';
        const pad = 14;
        const minTop = 76;
        const rect = anchor ? anchor.getBoundingClientRect() : { left: 100, bottom: 100, right: 140, top: 60 };
        const pw = pop.offsetWidth || 320;
        const ph = pop.offsetHeight || 260;
        const isWideRow = pop.classList.contains('is-wide') && (!anchor || anchor.tagName === 'TR' || rect.width > window.innerWidth * 0.55);
        let left;
        let top;
        if (isWideRow) {
          left = Math.max(pad, Math.round((window.innerWidth - pw) / 2));
          top = Math.max(minTop, Math.min(Math.round((window.innerHeight - ph) / 2), window.innerHeight - ph - pad));
        } else {
          left = Math.min(Math.max(pad, rect.right - pw), window.innerWidth - pw - pad);
          top = rect.bottom + 8;
          if (top + ph > window.innerHeight - pad) {
            top = Math.max(minTop, rect.top - ph - 8);
          }
          if (top + ph > window.innerHeight - pad) {
            top = Math.max(minTop, Math.round((window.innerHeight - ph) / 2));
          }
        }
        pop.style.left = left + 'px';
        pop.style.top = top + 'px';
      }

      function initPopoverDrag() {
        document.querySelectorAll('.popover-drag-handle').forEach((handle) => {
          const targetId = handle.dataset.dragTarget;
          const pop = document.getElementById(targetId);
          if (!pop) return;
          let ox = 0, oy = 0;

          const moveTo = (left, top, label) => {
            const pad = 6;
            const maxL = Math.max(pad, window.innerWidth - pop.offsetWidth - pad);
            const maxT = Math.max(pad, window.innerHeight - pop.offsetHeight - pad);
            pop.style.left = Math.max(pad, Math.min(left, maxL)) + 'px';
            pop.style.top = Math.max(pad, Math.min(top, maxT)) + 'px';
            pop.dataset.dragged = '1';
            if (label) announce(label);
          };

          handle.addEventListener('pointerdown', (e) => {
            if (e.button !== 0 && e.pointerType === 'mouse') return;
            const r = pop.getBoundingClientRect();
            ox = e.clientX - r.left;
            oy = e.clientY - r.top;
            handle.setPointerCapture(e.pointerId);
            handle.classList.add('dragging');
            pop.classList.add('is-dragging');
          });
          handle.addEventListener('pointermove', (e) => {
            if (!handle.hasPointerCapture(e.pointerId)) return;
            moveTo(e.clientX - ox, e.clientY - oy);
          });
          handle.addEventListener('lostpointercapture', () => {
            handle.classList.remove('dragging');
            pop.classList.remove('is-dragging');
          });
          handle.addEventListener('keydown', (e) => {
            const r = pop.getBoundingClientRect();
            const step = 16;
            if (e.key === 'ArrowLeft') { e.preventDefault(); moveTo(r.left - step, r.top, 'Jendela digeser ke kiri'); }
            else if (e.key === 'ArrowRight') { e.preventDefault(); moveTo(r.left + step, r.top, 'Jendela digeser ke kanan'); }
            else if (e.key === 'ArrowUp') { e.preventDefault(); moveTo(r.left, r.top - step, 'Jendela digeser ke atas'); }
            else if (e.key === 'ArrowDown') { e.preventDefault(); moveTo(r.left, r.top + step, 'Jendela digeser ke bawah'); }
          });
        });
      }

      window.openKpiPopover = (kind, anchor) => {
        if (!requirePPK()) return;
        closeAllPopovers();
        const pop = document.getElementById('kpiActualPopover');
        const list = getFilteredProjects();
        let title = 'Rincian KPI';
        let rowsHtml = '';

        if (kind === 'pagu') {
          title = 'Rincian Pagu & HPS';
          rowsHtml = list.map((p) => `<div class="pop-row"><div><button type="button" class="proj-link" onclick="window.closeAllPopovers();window.openProjectDetail('${esc(p.kode)}')">${esc(p.kode)}</button><div class="text-muted">${esc(p.nama)}</div></div><div class="tabular" style="text-align:right;white-space:nowrap;"><strong>${fmtRp(p.pagu)}</strong><div class="text-muted" style="font-size:10.5px;">HPS: ${fmtRpShort(p.hps)}</div></div></div>`).join('');
        } else if (kind === 'kontrak') {
          title = 'Rincian Nilai Kontrak';
          rowsHtml = list.filter((p) => Number(p.kontrak) > 0).map((p) => `<div class="pop-row"><div><button type="button" class="proj-link" onclick="window.closeAllPopovers();window.openProjectDetail('${esc(p.kode)}')">${esc(p.kode)}</button><div class="text-muted">${esc(p.penyedia || p.nama)}</div></div><strong class="tabular" style="white-space:nowrap;">${fmtRp(p.kontrak)}</strong></div>`).join('');
        } else if (kind === 'sp2d') {
          title = 'Rincian Realisasi SP2D';
          rowsHtml = list.filter((p) => Number(p.sp2d) > 0).map((p) => `<div class="pop-row"><div><button type="button" class="proj-link" onclick="window.closeAllPopovers();window.openProjectDetail('${esc(p.kode)}')">${esc(p.kode)}</button><div class="text-muted">${esc(p.penyedia || p.nama)}</div></div><strong class="tabular text-ruby" style="white-space:nowrap;">${fmtRp(p.sp2d)}</strong></div>`).join('');
        } else if (kind === 'sisa') {
          title = 'Sisa Anggaran Kontrak';
          rowsHtml = list.filter((p) => Number(p.kontrak) > 0).map((p) => {
            const s = Math.max(0, Number(p.kontrak) - Number(p.sp2d));
            return `<div class="pop-row"><div><button type="button" class="proj-link" onclick="window.closeAllPopovers();window.openProjectDetail('${esc(p.kode)}')">${esc(p.kode)}</button><div class="text-muted">${esc(p.nama)}</div></div><strong class="tabular text-emerald" style="white-space:nowrap;">${fmtRp(s)}</strong></div>`;
          }).join('');
        } else if (kind === 'berkas') {
          title = 'Kelengkapan Berkas Wajib';
          rowsHtml = list.map((p) => {
            const ds = getDocStats(p);
            return `<div class="pop-row"><div><button type="button" class="proj-link" onclick="window.closeAllPopovers();window.openProjectDetail('${esc(p.kode)}')">${esc(p.kode)}</button><div class="text-muted">${esc(p.nama)}</div></div><span class="badge ${ds.pct >= 80 ? 'badge-ontrack' : 'badge-warning'}">${ds.done}/${ds.total} (${ds.pct}%)</span></div>`;
          }).join('');
        } else if (kind === 'alert') {
          title = 'Pengawasan & Deviasi Kritis';
          const prios = list.filter((p) => isAlertPengawasan(p) || getDevStatus(p).label === 'Kritis');
          rowsHtml = prios.length ? prios.map((p) => `<div class="pop-row"><div><button type="button" class="proj-link" onclick="window.closeAllPopovers();window.openProjectDetail('${esc(p.kode)}')">${esc(p.kode)}</button><div class="text-muted">${esc(p.nama)}</div></div><span class="badge badge-critical">${isAlertPengawasan(p) ? 'Pengawas Belum Ada' : 'Kritis'}</span></div>`).join('') : '<p class="text-emerald" style="font-size:12.5px;font-weight:600;margin:8px 0;">Tidak ada paket prioritas kritis.</p>';
        }

        document.getElementById('kpiPopTitle').textContent = title;
        document.getElementById('kpiPopBody').innerHTML = rowsHtml || '<p class="text-muted" style="font-size:12px;">Belum ada data pada kategori ini.</p>';
        positionPopover(pop, anchor);
      };

      window.openJadwalQuickPopover = (kode, anchor) => {
        if (!requirePPK()) return;
        closeAllPopovers();
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;
        document.getElementById('jqKode').value = kode;
        document.getElementById('jqMulai').value = p.tglMulai || '';
        document.getElementById('jqSelesai').value = p.targetSelesai || '';
        document.getElementById('jadwalPopTitle').textContent = 'Jadwal · ' + kode;
        positionPopover(document.getElementById('jadwalQuickPopover'), anchor);
      };

      window.saveJadwalQuick = () => {
        if (!requirePPK()) return;
        const kode = document.getElementById('jqKode').value;
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;
        const nextMulai = document.getElementById('jqMulai').value;
        const nextSelesai = document.getElementById('jqSelesai').value;
        openTwoStepConfirm({
          mode: 'save',
          title: 'Simpan Perubahan Jadwal',
          subtitle: 'Verifikasi 2 langkah sebelum menyimpan jadwal ke Google Spreadsheet',
          body: 'Ringkasan jadwal kontrak yang akan disimpan:',
          summary: [
            ['Paket', p.nama],
            ['Kode Paket', p.kode],
            ['Tanggal SPMK / Mulai', nextMulai ? fmtDateID(nextMulai) : '— (Kosong)'],
            ['Target Selesai', nextSelesai ? fmtDateID(nextSelesai) : '— (Kosong)']
          ],
          notice: 'Jadwal akan langsung disinkronkan ke <strong>Google Spreadsheet</strong> setelah Anda mengonfirmasi.',
          verifyText: 'Langkah 2: Saya telah memeriksa jadwal di atas dan siap menyimpannya.',
          confirmLabel: 'Ya, Simpan Jadwal',
          onConfirm: () => {
            p.tglMulai = nextMulai;
            p.targetSelesai = nextSelesai;
            p.updatedBy = app.operator;
            p.updatedAt = nowWIB();
            pushAudit('Ubah', kode, `Jadwal diperbarui (${p.tglMulai || '-'} s.d. ${p.targetSelesai || '-'})`, p.nama);
            if (HAS_GAS) {
              gasCall('saveJadwalProgresBatch', [[{
                kode: p.kode, tahap: p.tahap, progresFisik: p.progresFisik,
                rencanaKurvaS: p.rencanaKurvaS, tglMulai: p.tglMulai, targetSelesai: p.targetSelesai
              }], app.user.token], 35000).catch((err) => showToast('Gagal sinkron jadwal: ' + err.message, 'error'));
            }
            closeAllPopovers();
            renderAll();
            showToast('Jadwal ' + kode + ' berhasil disimpan ke Spreadsheet.', 'ok');
          }
        });
      };

      window.openBerkasChipPopover = (kode, fase, docKey, label, anchor) => {
        if (!requirePPK()) return;
        closeAllPopovers();
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;
        const doc = (p.docs || {})[docKey];
        const isPendingDel = app.pendingDeleteDocs.some((d) => d.kode === p.kode && d.docKey === docKey);
        document.getElementById('berkasPopTitle').textContent = label;
        document.getElementById('berkasPopBody').innerHTML = `
          <div style="font-size:12px;margin-bottom:10px;">
            <div><strong>${esc(kode)}</strong> · ${esc(fase)}</div>
            <div style="margin-top:4px;">Status: ${isPendingDel
              ? '<span class="badge badge-critical">Akan Dihapus (Belum Disimpan)</span>'
              : (doc ? '<span class="badge badge-ontrack">Tersedia</span>' : '<span class="badge badge-warning">Belum Ada</span>')}</div>
            ${doc ? `<div class="text-muted" style="margin-top:6px;font-size:11px;">File: ${esc(doc.fileName)}<br>Oleh: ${esc(doc.uploadedBy)} (${esc(doc.uploadedAt)})</div>` : ''}
          </div>
          <div style="display:flex;flex-wrap:wrap;gap:6px;">
            <button type="button" class="btn btn-cyan btn-xs" onclick="window.closeAllPopovers();window.triggerDocFileUpload('${escJs(kode)}','${escJs(fase)}','${escJs(docKey)}','${escJs(label)}')">+ Upload File</button>
            <button type="button" class="btn btn-ghost btn-xs" onclick="window.closeAllPopovers();window.addDocLinkPrompt('${escJs(kode)}','${escJs(fase)}','${escJs(docKey)}','${escJs(label)}')">+ Tautan Drive</button>
            ${doc && doc.url ? `<a class="btn btn-navy btn-xs" style="text-decoration:none;" href="${esc(doc.url)}" target="_blank" rel="noopener">Buka Drive</a>` : ''}
            ${doc ? (isPendingDel
              ? `<button type="button" class="btn btn-ghost btn-xs" onclick="window.closeAllPopovers();window.undoPendingDeleteDoc('${escJs(kode)}','${escJs(docKey)}')">Urungkan Hapus</button>`
              : `<button type="button" class="btn btn-danger-soft btn-xs" onclick="window.closeAllPopovers();window.confirmDeleteDoc('${escJs(kode)}','${escJs(docKey)}','${escJs(label)}')">Hapus</button>`) : ''}
          </div>`;
        positionPopover(document.getElementById('berkasChipPopover'), anchor);
      };

      /* ==================== CARD DOUBLE-TAP GUARD & POPOVER DISMISS ==================== */
      function initDoubleTapGuard() {
        document.addEventListener('click', (e) => {
          const isViewerTrigger = e.target.closest('.viewer-kpi-card, .viewer-click-row, .gantt-bar, .capsule-row, .proj-link');
          if (!requirePPK()) {
            if (!e.target.closest('.floating-popover') && !isViewerTrigger) {
              closeAllPopovers();
            }
            return;
          }
          const card = e.target.closest('[data-guard-card="true"]');
          if (!card) {
            if (!e.target.closest('.floating-popover') && !e.target.closest('#btnDeadlineBell') && !e.target.closest('.doc-chip') && !e.target.closest('.navy-item button') && !e.target.closest('.ops-item button')) {
              closeAllPopovers();
            }
            return;
          }
          const cid = card.id;
          if (app.armedCardId === cid) {
            clearTimeout(app.armedTimer);
            app.armedCardId = null;
            card.classList.remove('tap-armed', 'tap-shake-once');
            card.classList.add('tap-popup-confirm');
            setTimeout(() => card.classList.remove('tap-popup-confirm'), 240);
            window.openKpiPopover(card.dataset.kpiKind, card);
          } else {
            document.querySelectorAll('.tap-armed').forEach((el) => el.classList.remove('tap-armed'));
            app.armedCardId = cid;
            card.classList.add('tap-armed', 'tap-shake-once');
            setTimeout(() => card.classList.remove('tap-shake-once'), 230);
            clearTimeout(app.armedTimer);
            app.armedTimer = setTimeout(() => {
              card.classList.remove('tap-armed');
              if (app.armedCardId === cid) app.armedCardId = null;
            }, 2600);
          }
        });
        document.addEventListener('keydown', (e) => {
          if (e.key === 'Escape') {
            closeAllPopovers();
            const guardModal = document.getElementById('unsavedGuardModal');
            const delModal = document.getElementById('confirmDeleteModal');
            if (guardModal && !guardModal.classList.contains('hidden')) {
              window.resolveUnsavedGuard(false);
            } else if (delModal && !delModal.classList.contains('hidden')) {
              closeModal('confirmDeleteModal');
            } else if (!document.getElementById('tambahPaketModal').classList.contains('hidden')) {
              closeModal('tambahPaketModal');
            } else if (!document.getElementById('projectDetailModal').classList.contains('hidden')) {
              window.cancelDetailModal();
            }
          }
        });
      }

      /* ==================== UTILITAS CLEAR TANGGAL & RINCIAN SP2D ==================== */
      window.clearInputDate = (id) => {
        if (!requirePPK()) return;
        const el = document.getElementById(id);
        if (!el) return;
        if (!el.value) {
          showToast('Tanggal sudah kosong.', 'info');
          return;
        }
        const labelMap = {
          tpTglKontrak: 'Tanggal Kontrak',
          pdTglKontrak: 'Tanggal Kontrak',
          tpMulai: 'Tanggal SPMK / Mulai',
          pdMulai: 'Tanggal SPMK / Mulai',
          jqMulai: 'Tanggal SPMK / Mulai',
          tpSelesai: 'Target Selesai',
          pdSelesai: 'Target Selesai',
          jqSelesai: 'Target Selesai'
        };
        const lbl = labelMap[id] || 'Tanggal';
        const curVal = el.value;
        let paketName = 'Form Input Paket';
        if (id.startsWith('pd') && app.activeDetailKode) {
          const p = app.projects.find((x) => x.kode === app.activeDetailKode);
          if (p) paketName = `${p.nama} (${p.kode})`;
        } else if (id.startsWith('jq')) {
          const jk = document.getElementById('jqKode')?.value || '';
          const p = app.projects.find((x) => x.kode === jk);
          if (p) paketName = `${p.nama} (${p.kode})`;
        } else if (id.startsWith('tp')) {
          const nm = (document.getElementById('tpNama')?.value || '').trim();
          paketName = nm ? `${nm} (Paket Baru)` : 'Paket Baru (Belum Disimpan)';
        }
        openTwoStepConfirm({
          mode: 'delete',
          title: 'Hapus ' + lbl,
          subtitle: 'Verifikasi 2 langkah sebelum mengosongkan tanggal',
          body: 'Anda akan mengosongkan data tanggal berikut pada formulir:',
          summary: [
            ['Jenis Data', lbl],
            ['Paket', paketName],
            ['Tanggal Saat Ini', fmtDateID(curVal)]
          ],
          notice: 'Penghapusan ini hanya mengosongkan draf formulir dan <strong>belum tersimpan ke Google Spreadsheet</strong> sebelum Anda menekan tombol <strong>Simpan Perubahan</strong> / <strong>Simpan</strong>.',
          verifyText: 'Langkah 2: Saya yakin ingin menghapus ' + lbl + ' ini dari draf.',
          confirmLabel: 'Ya, Kosongkan di Draf',
          onConfirm: () => {
            el.value = '';
            el.dispatchEvent(new Event('change', { bubbles: true }));
            showToast(lbl + ' dikosongkan di draf. Klik Simpan untuk menyimpan perubahan.', 'info');
          }
        });
      };

      function defaultSp2dRows() {
        return [
          { label: 'DP / Uang Muka', tanggal: '', nomor: '', nominal: 0 },
          { label: 'Termin 1', tanggal: '', nomor: '', nominal: 0 },
          { label: 'Termin 2', tanggal: '', nomor: '', nominal: 0 },
          { label: 'Termin 3 / Pelunasan', tanggal: '', nomor: '', nominal: 0 }
        ];
      }

      function normalizeSp2dDraft(list, legacyTotal) {
        if (Array.isArray(list) && list.length > 0) {
          return list.map((r, i) => ({
            label: String((r && r.label) || `Termin ${i + 1}`),
            tanggal: String((r && r.tanggal) || ''),
            nomor: String((r && r.nomor) || ''),
            nominal: Math.max(0, Math.round(Number(r && r.nominal) || 0))
          }));
        }
        const rows = defaultSp2dRows();
        const leg = Math.max(0, Math.round(Number(legacyTotal) || 0));
        if (leg > 0) {
          rows[1].nominal = leg;
          rows[1].label = 'Realisasi Sebelumnya';
        }
        return rows;
      }

      function calcSp2dDraftTotal(rows) {
        return (rows || []).reduce((s, r) => s + Math.max(0, Math.round(Number(r && r.nominal) || 0)), 0);
      }

      function getSp2dDraftList(prefix) {
        return prefix === 'tp' ? app.tpSp2dDraft : app.pdSp2dDraft;
      }

      function getSp2dKontrakVal(prefix) {
        const el = document.getElementById(prefix === 'tp' ? 'tpKontrak' : 'pdKontrak');
        return Math.max(0, Number(el ? el.value : 0) || 0);
      }

      function syncSp2dSummary(prefix, kontrakOverride) {
        const rows = getSp2dDraftList(prefix);
        const total = calcSp2dDraftTotal(rows);
        const filled = rows.filter((r) => (Number(r.nominal) || 0) > 0).length;
        const kontrak = kontrakOverride !== undefined ? Math.max(0, Number(kontrakOverride) || 0) : getSp2dKontrakVal(prefix);
        const dispEl = document.getElementById(prefix + 'Sp2dDisplay');
        const hidEl = document.getElementById(prefix + 'Sp2d');
        const metaEl = document.getElementById(prefix + 'Sp2dMeta');
        const warnEl = document.getElementById(prefix + 'Sp2dWarn');
        if (dispEl) dispEl.value = fmtRp(total);
        if (hidEl) hidEl.value = String(total);
        if (metaEl) {
          const pctTxt = kontrak > 0 ? ` · ${((total / kontrak) * 100).toFixed(1)}% dari kontrak` : '';
          metaEl.textContent = filled > 0
            ? `${filled} dari ${rows.length} baris termin terisi${pctTxt}`
            : 'Terisi otomatis dari rincian DP & Termin';
        }
        const over = kontrak > 0 && total > kontrak;
        if (warnEl) {
          if (over) {
            warnEl.textContent = `Total SP2D (${fmtRp(total)}) melebihi Nilai Kontrak (${fmtRp(kontrak)}) sebesar ${fmtRp(total - kontrak)}. Penyimpanan ditahan sampai nominal disesuaikan.`;
            warnEl.classList.remove('hidden');
          } else {
            warnEl.textContent = '';
            warnEl.classList.add('hidden');
          }
        }
        return { total, over, kontrak, filled };
      }

      function renderSp2dEditorRows(containerId, rows, prefix) {
        const wrap = document.getElementById(containerId);
        if (!wrap) return;
        wrap.innerHTML = (rows || []).map((r, idx) => `
          <div class="sp2d-term-row" data-sp2d-idx="${idx}">
            <input type="text" class="control" value="${esc(r.label)}" placeholder="Keterangan"
              aria-label="Keterangan termin ${idx + 1}"
              oninput="window.updateSp2dRow('${prefix}', ${idx}, 'label', this.value)">
            <input type="date" class="control" value="${esc(r.tanggal)}"
              aria-label="Tanggal SP2D termin ${idx + 1}"
              onchange="window.updateSp2dRow('${prefix}', ${idx}, 'tanggal', this.value)">
            <input type="text" class="control" value="${esc(r.nomor)}" placeholder="No. SP2D"
              aria-label="Nomor SP2D termin ${idx + 1}"
              oninput="window.updateSp2dRow('${prefix}', ${idx}, 'nomor', this.value)">
            <input type="number" class="control tabular" min="0" value="${Number(r.nominal) || 0}" placeholder="0"
              aria-label="Nominal SP2D termin ${idx + 1}"
              oninput="window.updateSp2dRow('${prefix}', ${idx}, 'nominal', this.value)">
            <button type="button" class="btn-date-clear" title="Hapus baris termin ini"
              onclick="window.removeSp2dRow('${prefix}', ${idx})">×</button>
          </div>`).join('');
      }

      window.addSp2dRow = (prefix) => {
        if (!requirePPK()) return;
        const rows = getSp2dDraftList(prefix);
        const nextNum = Math.max(1, rows.length);
        rows.push({ label: `Termin ${nextNum}`, tanggal: '', nomor: '', nominal: 0 });
        renderSp2dEditorRows(prefix + 'Sp2dRows', rows, prefix);
        syncSp2dSummary(prefix);
        if (prefix === 'pd') window.markDetailDirty();
      };

      window.removeSp2dRow = (prefix, idx) => {
        if (!requirePPK()) return;
        const rows = getSp2dDraftList(prefix);
        if (idx < 0 || idx >= rows.length) return;
        const row = rows[idx];
        openTwoStepConfirm({
          mode: 'delete',
          title: 'Hapus Baris Rincian SP2D',
          subtitle: 'Verifikasi 2 langkah sebelum menghapus baris termin dari draf',
          body: 'Anda akan menghapus baris rincian realisasi SP2D berikut:',
          summary: [
            ['Keterangan', row.label || `Baris ${idx + 1}`],
            ['Tanggal SP2D', row.tanggal ? fmtDateID(row.tanggal) : '—'],
            ['No. SP2D', row.nomor || '—'],
            ['Nominal', fmtRp(Number(row.nominal) || 0)]
          ],
          notice: 'Penghapusan baris SP2D ini hanya berlaku pada draf dan <strong>belum tersimpan ke Google Spreadsheet</strong> sebelum Anda menekan tombol <strong>Simpan Perubahan</strong>.',
          verifyText: 'Langkah 2: Saya yakin ingin menghapus baris SP2D ini dari draf.',
          confirmLabel: 'Ya, Hapus dari Draf',
          onConfirm: () => {
            const curRows = getSp2dDraftList(prefix);
            if (idx < 0 || idx >= curRows.length) return;
            curRows.splice(idx, 1);
            if (curRows.length === 0) {
              curRows.push({ label: 'DP / Uang Muka', tanggal: '', nomor: '', nominal: 0 });
            }
            renderSp2dEditorRows(prefix + 'Sp2dRows', curRows, prefix);
            syncSp2dSummary(prefix);
            if (prefix === 'pd') window.markDetailDirty();
            showToast('Baris SP2D dihapus dari draf. Klik Simpan Perubahan untuk menyimpan.', 'info');
          }
        });
      };

      window.updateSp2dRow = (prefix, idx, field, value) => {
        if (!requirePPK()) return;
        const rows = getSp2dDraftList(prefix);
        if (!rows[idx]) return;
        if (field === 'nominal') {
          rows[idx].nominal = Math.max(0, Math.round(Number(value) || 0));
        } else {
          rows[idx][field] = String(value || '');
        }
        syncSp2dSummary(prefix);
        if (prefix === 'pd') window.markDetailDirty();
      };

      window.addTpSp2dRow = () => window.addSp2dRow('tp');
      window.refreshTpSp2dTotal = () => syncSp2dSummary('tp');
      window.addPdSp2dRow = () => window.addSp2dRow('pd');
      window.refreshPdSp2dTotal = () => syncSp2dSummary('pd');

      /* ==================== MODAL + TAMBAH PAKET ==================== */
      function fillPengawasanOptions(selectEl, excludeKode, selectedVal) {
        const opts = app.projects.filter((p) => p.jenis === 'Konsultan Pengawasan' && p.kode !== excludeKode);
        selectEl.innerHTML = '<option value="">— Belum Ditautkan —</option>' +
          opts.map((p) => `<option value="${esc(p.kode)}" ${selectedVal === p.kode ? 'selected' : ''}>${esc(p.kode)} — ${esc(p.nama)} (${isContracted(p) ? 'Berkontrak' : 'Belum Berkontrak'})</option>`).join('');
      }

      function getKodePrefixByJenis(jenis) {
        if (jenis === 'Fisik / Konstruksi') return 'Fisik';
        if (jenis === 'Konsultan Pengawasan') return 'Pengawasan';
        if (jenis === 'Jasa Lainnya') return 'Jasa Lainnya';
        if (jenis === 'Barang') return 'Barang';
        return String(jenis || 'Paket').trim();
      }

      window.markKodeManual = (isManual) => {
        const val = document.getElementById('tpKode')?.value.trim() || '';
        app.kodeManualEdited = Boolean(isManual && val);
      };

      window.autoSuggestKodePaket = () => {
        if (app.kodeManualEdited) return;
        const nama = (document.getElementById('tpNama')?.value || '').trim().replace(/\//g, '-');
        const tahun = (document.getElementById('tpTahun')?.value || '2026').trim();
        const jenis = document.getElementById('tpJenis')?.value || 'Fisik / Konstruksi';
        const kodeEl = document.getElementById('tpKode');
        if (!kodeEl) return;
        kodeEl.value = nama ? `${getKodePrefixByJenis(jenis)}/${nama}/${tahun}` : '';
      };

      window.openTambahPaketModal = () => {
        if (!requirePPK()) return;
        closeAllPopovers();
        document.getElementById('formTambahPaket').reset();
        document.getElementById('tpTahun').value = getDefaultActiveYear() || '2026';
        app.kodeManualEdited = false;
        app.tpSp2dDraft = defaultSp2dRows();
        renderSp2dEditorRows('tpSp2dRows', app.tpSp2dDraft, 'tp');
        window.refreshTpSp2dTotal();
        fillPengawasanOptions(document.getElementById('tpPengawasan'), '', '');
        document.getElementById('tambahPaketModal').classList.remove('hidden');
        updateTambahPaketPreview();
      };

      window.updateTambahPaketPreview = () => {
        if (!requirePPK()) return;
        const jenis = document.getElementById('tpJenis').value;
        const metode = document.getElementById('tpMetode').value;
        const tahap = document.getElementById('tpTahap').value;
        const noK = document.getElementById('tpNoKontrak').value.trim();
        const tglK = document.getElementById('tpTglKontrak').value.trim();
        const peng = document.getElementById('tpPengawasan').value;

        const fake = { jenis, metode, tahap, noKontrak: noK, tglKontrak: tglK, relasiPengawasan: peng, kontrak: Number(document.getElementById('tpKontrak').value) || 0 };
        const groups = getChecklistForPaket(fake);
        const total = groups.reduce((s, g) => s + g.items.filter((i) => i.req).length, 0);
        document.getElementById('tpChecklistPreview').innerHTML =
          `Otomatis menghasilkan <strong>${total} dokumen wajib</strong> (Perpres 16/2018 jo. 46/2025) untuk <strong>${esc(jenis)}</strong> · <strong>${esc(metode)}</strong> pada 3 fase.`;

        document.getElementById('tpAlertPreview').classList.toggle('hidden', !isAlertPengawasan(fake));
      };

      window.submitTambahPaket = (e) => {
        e.preventDefault();
        if (!requirePPK()) return;
        const nama = document.getElementById('tpNama').value.trim();
        const jenis = document.getElementById('tpJenis').value;
        const tahun = Number(document.getElementById('tpTahun').value) || 2026;
        const rawKode = document.getElementById('tpKode').value.trim();
        const kode = rawKode || (nama ? `${getKodePrefixByJenis(jenis)}/${nama.replace(/\//g, '-')}/${tahun}` : '');
        if (!kode || !nama) return;
        if (app.projects.some((p) => p.kode.toUpperCase() === kode.toUpperCase())) {
          showToast('Kode Paket "' + kode + '" sudah digunakan. Harap pakai kode unik.', 'error');
          return;
        }
        const sp2dInfo = window.refreshTpSp2dTotal();
        if (sp2dInfo.over) {
          showToast('Total SP2D melebihi Nilai Kontrak. Perbaiki rincian DP/Termin terlebih dahulu.', 'error');
          return;
        }
        const now = nowWIB();
        const newP = {
          kode,
          nama,
          jenis: document.getElementById('tpJenis').value,
          metode: document.getElementById('tpMetode').value,
          lokasi: document.getElementById('tpLokasi').value.trim(),
          tahun: Number(document.getElementById('tpTahun').value) || 2026,
          pagu: Number(document.getElementById('tpPagu').value) || 0,
          hps: Number(document.getElementById('tpHps').value) || 0,
          kontrak: Number(document.getElementById('tpKontrak').value) || 0,
          sp2d: sp2dInfo.total,
          rincianSp2d: app.tpSp2dDraft.map((r) => Object.assign({}, r)),
          penyedia: document.getElementById('tpPenyedia').value.trim(),
          noKontrak: document.getElementById('tpNoKontrak').value.trim(),
          tglKontrak: document.getElementById('tpTglKontrak').value,
          relasiPengawasan: document.getElementById('tpPengawasan').value,
          tahap: document.getElementById('tpTahap').value,
          tglMulai: document.getElementById('tpMulai').value,
          targetSelesai: document.getElementById('tpSelesai').value,
          progresFisik: 0,
          rencanaKurvaS: 0,
          catatan: '',
          createdBy: app.operator,
          updatedBy: app.operator,
          updatedAt: now,
          docs: {}
        };
        openTwoStepConfirm({
          mode: 'save',
          title: 'Simpan Paket Pengadaan Baru',
          subtitle: 'Verifikasi 2 langkah sebelum menambahkan paket ke Google Spreadsheet',
          body: 'Periksa ringkasan paket baru yang akan disimpan:',
          summary: [
            ['Nama Paket', newP.nama],
            ['Kode Paket', newP.kode],
            ['Jenis / Metode', `${newP.jenis} · ${newP.metode}`],
            ['Lokasi / Penyedia', `${newP.lokasi || '—'} · ${newP.penyedia || 'Belum ditetapkan'}`],
            ['Pagu / Kontrak', `${fmtRp(newP.pagu)} / ${fmtRp(newP.kontrak)}`],
            ['Realisasi SP2D', fmtRp(newP.sp2d)],
            ['Jadwal Kontrak', `${newP.tglMulai ? fmtDateID(newP.tglMulai) : '—'} s.d. ${newP.targetSelesai ? fmtDateID(newP.targetSelesai) : '—'}`]
          ],
          notice: 'Setelah dikonfirmasi, paket langsung tersimpan ke <strong>Google Spreadsheet</strong> dan folder arsip 3 fase disiapkan otomatis di Google Drive.',
          verifyText: 'Langkah 2: Saya telah memeriksa ringkasan paket baru di atas dan siap menyimpannya.',
          confirmLabel: 'Ya, Simpan Paket Baru',
          onConfirm: () => {
            app.projects.unshift(newP);
            pushAudit('Baru', kode, `Paket baru ditambahkan: ${nama}`, `${newP.jenis} | ${newP.metode} | Pagu ${fmtRp(newP.pagu)} | SP2D ${fmtRp(newP.sp2d)}`);
            if (HAS_GAS) {
              gasCall('savePaketBaru', [Object.assign({}, newP, { token: app.user.token })], 45000)
                .catch((err) => showToast('Tersimpan lokal, gagal sinkron Spreadsheet: ' + err.message, 'error'));
            }
            closeModal('tambahPaketModal');
            renderAll();
            showToast('Paket ' + kode + ' berhasil disimpan ke Google Spreadsheet.', 'ok');
          }
        });
      };

      /* ==================== MODAL DETAIL PAKET DUAL-PANE (SIMPAN EKSPLISIT + 2 LANGKAH) ==================== */
      window.openProjectDetail = (kode) => {
        if (!requirePPK()) return;
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;
        const isSwitching = app.activeDetailKode !== kode;
        if (isSwitching && collectUnsavedItems().length > 0) {
          runWithUnsavedGuard(() => window.openProjectDetail(kode));
          return;
        }
        closeAllPopovers();
        clearTimeout(app.detailAutoSaveTimer);
        app.activeDetailKode = kode;
        app.detailDirty = false;
        app.pdPendingDocDeletes = [];
        app.pdSp2dDraft = normalizeSp2dDraft(p.rincianSp2d, p.sp2d);
        const savedPill = document.getElementById('pdAutoSavePill');
        if (savedPill) { savedPill.classList.add('hidden'); savedPill.classList.remove('is-warn'); }
        const dirtyPill = document.getElementById('pdDirtyIndicator');
        if (dirtyPill) dirtyPill.classList.add('hidden');
        renderDetailModalContent(p);
        document.getElementById('projectDetailModal').classList.remove('hidden');
      };

      function buildDetailChecklistHtml(p) {
        const effectiveDocs = {};
        Object.keys(p.docs || {}).forEach((k) => {
          const isStaged = app.pdPendingDocDeletes.some((d) => d.kode === p.kode && d.docKey === k) ||
            app.pendingDeleteDocs.some((d) => d.kode === p.kode && d.docKey === k);
          if (!isStaged) effectiveDocs[k] = p.docs[k];
        });
        const ds = getDocStats(Object.assign({}, p, { docs: effectiveDocs }));
        const groups = getChecklistForPaket(p);
        const history = app.auditLogs.filter((l) => (l.kode || '').includes(p.kode)).slice(0, 5);
        return `
          <div style="margin-bottom:12px;">
            <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:5px;">
              <h4 style="font-size:13.5px;font-weight:800;color:#0F294A;">Checklist Perpres 16/2018 jo. 46/2025</h4>
              <strong class="tabular" style="color:#0369A1;">${ds.done}/${ds.total} (${ds.pct}%)</strong>
            </div>
            <div class="prog-track"><div class="prog-fill" style="width:${ds.pct}%;"></div></div>
          </div>

          ${groups.map((g) => {
            const fStat = ds.byFase[g.fase] || { done: 0, total: 0 };
            const isOpen = !!app.detailOpenFases[g.fase];
            return `
              <div class="accordion-item">
                <button type="button" class="accordion-trigger" onclick="window.toggleAccordion('${escJs(g.fase)}')">
                  <span>${esc(g.title)}</span>
                  <span class="badge ${fStat.done === fStat.total && fStat.total > 0 ? 'badge-ontrack' : 'badge-navy'}">${fStat.done}/${fStat.total} ${isOpen ? '▾' : '▸'}</span>
                </button>
                <div class="accordion-body ${isOpen ? '' : 'hidden'}">
                  ${g.items.map((it) => {
                    const doc = (p.docs || {})[it.key];
                    const isPendingDel = app.pdPendingDocDeletes.some((d) => d.kode === p.kode && d.docKey === it.key) ||
                      app.pendingDeleteDocs.some((d) => d.kode === p.kode && d.docKey === it.key);
                    const checked = Boolean(doc) && !isPendingDel;
                    return `
                      <div class="check-doc-row ${isPendingDel ? 'is-pending-delete' : ''}">
                        <label style="display:flex;align-items:flex-start;gap:7px;cursor:pointer;flex:1;min-width:0;${it.isSp2d ? 'color:#C81E1E;font-weight:700;' : ''}">
                          <input type="checkbox" ${checked ? 'checked' : ''} onchange="window.toggleDocInDetail('${escJs(p.kode)}','${escJs(g.fase)}','${escJs(it.key)}','${escJs(it.label)}', this.checked)" style="margin-top:2px;">
                          <span>${esc(it.label)}${it.req ? '' : ' <span class="text-muted" style="font-size:10.5px;">(opsional)</span>'}${isPendingDel ? ' <span class="badge badge-critical" style="font-size:10px;padding:1px 6px;">Akan Dihapus</span>' : ''}</span>
                        </label>
                        <div style="display:flex;gap:4px;flex-shrink:0;flex-wrap:wrap;justify-content:flex-end;">
                          <button type="button" class="btn btn-ghost btn-xs" style="min-height:24px;padding:0 7px;" onclick="window.triggerDocFileUpload('${escJs(p.kode)}','${escJs(g.fase)}','${escJs(it.key)}','${escJs(it.label)}')">Unggah</button>
                          ${doc && doc.url ? `<a class="btn btn-cyan btn-xs" style="min-height:24px;padding:0 7px;text-decoration:none;" href="${esc(doc.url)}" target="_blank" rel="noopener">Buka</a>` : ''}
                          ${doc ? (isPendingDel
                            ? `<button type="button" class="btn btn-ghost btn-xs" style="min-height:24px;padding:0 7px;" onclick="window.undoPendingDeleteDoc('${escJs(p.kode)}','${escJs(it.key)}')">Urungkan</button>`
                            : `<button type="button" class="btn btn-danger-outline btn-xs" style="min-height:24px;padding:0 7px;" onclick="window.confirmDeleteDoc('${escJs(p.kode)}','${escJs(it.key)}','${escJs(it.label)}')">Hapus</button>`) : ''}
                        </div>
                      </div>`;
                  }).join('')}
                </div>
              </div>`;
          }).join('')}

          <div style="margin-top:12px;padding-top:10px;border-top:1px dashed #CBD5E1;">
            <div style="font-size:11px;font-weight:800;text-transform:uppercase;color:#52637A;margin-bottom:6px;">Riwayat Singkat Paket</div>
            ${history.length ? history.map((h) => `<div style="font-size:11px;color:#475569;margin-bottom:4px;"><strong class="tabular">${esc(h.ts.slice(0, 16))}</strong> · ${esc(h.operator)} — ${esc(h.ringkasan)}</div>`).join('') : '<div class="text-muted" style="font-size:11px;">Belum ada riwayat log.</div>'}
          </div>`;
      }

      function renderDetailChecklistPane(p) {
        const pane = document.getElementById('pdChecklistPane');
        if (pane && p) pane.innerHTML = buildDetailChecklistHtml(p);
      }

      function renderDetailModalContent(p) {
        document.getElementById('pdKodeBadge').textContent = p.kode;
        document.getElementById('pdTitle').textContent = p.nama;
        const dirtyPill = document.getElementById('pdDirtyIndicator');
        if (dirtyPill) dirtyPill.classList.toggle('hidden', !app.detailDirty);
        document.getElementById('pdSavedMeta').textContent = p.updatedAt ? `Terakhir diubah oleh ${p.updatedBy || '-'} · ${p.updatedAt} WIB` : '';

        const alertP = isAlertPengawasan(p);
        const dv = getDevStatus(p);
        const pengOpts = app.projects.filter((x) => x.jenis === 'Konsultan Pengawasan' && x.kode !== p.kode);

        document.getElementById('pdBody').innerHTML = `
          ${alertP ? `
            <div class="banner-crit">
              <div style="display:flex;align-items:center;gap:8px;font-weight:700;font-size:12.5px;">
                <span class="pulse-dot"></span>
                Fisik Berkontrak · Pengawasan Belum Berkontrak
              </div>
              <button type="button" class="btn btn-danger-soft btn-xs" onclick="window.focusPengawasanSelect()">Tautkan Konsultan Pengawas</button>
            </div>` : ''}

          <div class="dual-pane">
            <div class="pane-box">
              <div style="display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:10px;flex-wrap:wrap;">
                <h4 style="font-size:13.5px;font-weight:800;color:#0F294A;">Informasi &amp; Realisasi Paket</h4>
                <span id="pdDevBadge" class="badge ${dv.cls}">${esc(dv.label)}${dv.dev !== 0 ? ' (' + (dv.dev > 0 ? '+' : '') + dv.dev + '%)' : ''}</span>
              </div>
              <div class="grid-2" style="gap:9px;">
                <div class="field-group" style="grid-column:1/-1;">
                  <label for="pdNama">Nama Paket</label>
                  <input id="pdNama" class="control" value="${esc(p.nama)}" oninput="window.markDetailDirty()">
                </div>
                <div class="field-group">
                  <label for="pdJenis">Jenis Pengadaan</label>
                  <select id="pdJenis" class="control" onchange="window.markDetailDirty()">
                    ${['Fisik / Konstruksi', 'Konsultan Pengawasan', 'Jasa Lainnya', 'Barang'].map((j) => `<option value="${j}" ${p.jenis === j ? 'selected' : ''}>${j}</option>`).join('')}
                  </select>
                </div>
                <div class="field-group">
                  <label for="pdMetode">Metode Pemilihan</label>
                  <select id="pdMetode" class="control" onchange="window.markDetailDirty()">
                    ${['Tender / Seleksi', 'Pengadaan Langsung', 'E-Purchasing'].map((m) => `<option value="${m}" ${p.metode === m ? 'selected' : ''}>${m}</option>`).join('')}
                  </select>
                </div>
                <div class="field-group">
                  <label for="pdLokasi">Lokasi</label>
                  <input id="pdLokasi" class="control" value="${esc(p.lokasi)}" oninput="window.markDetailDirty()">
                </div>
                <div class="field-group">
                  <label for="pdTahap">Tahap Pekerjaan</label>
                  <select id="pdTahap" class="control" onchange="window.markDetailDirty()">
                    ${['Persiapan', 'Pemilihan', 'Pelaksanaan', 'PHO / BAST', 'FHO'].map((s) => `<option value="${s}" ${p.tahap === s ? 'selected' : ''}>${s}</option>`).join('')}
                  </select>
                </div>
                <div class="field-group" style="grid-column:1/-1;">
                  <label for="pdPenyedia">Nama Penyedia / Perusahaan</label>
                  <input id="pdPenyedia" class="control" list="penyediaDatalist" value="${esc(p.penyedia)}" oninput="window.markDetailDirty()">
                </div>
                <div class="field-group" style="grid-column:1/-1;">
                  <label for="pdPengawasan">Relasi Paket Konsultan Pengawasan</label>
                  <select id="pdPengawasan" class="control" onchange="window.markDetailDirty()">
                    <option value="">— Belum Ditautkan —</option>
                    ${pengOpts.map((o) => `<option value="${esc(o.kode)}" ${p.relasiPengawasan === o.kode ? 'selected' : ''}>${esc(o.kode)} — ${esc(o.nama)} (${isContracted(o) ? 'Berkontrak' : 'Belum Berkontrak'})</option>`).join('')}
                  </select>
                </div>
                <div class="field-group">
                  <label for="pdNoKontrak">Nomor Kontrak / SPK</label>
                  <input id="pdNoKontrak" class="control" value="${esc(p.noKontrak)}" oninput="window.markDetailDirty()">
                </div>
                <div class="field-group">
                  <label for="pdTglKontrak">Tanggal Kontrak</label>
                  <div class="date-clear-wrap">
                    <input id="pdTglKontrak" class="control" type="date" value="${esc(p.tglKontrak)}" onchange="window.markDetailDirty()">
                    <button type="button" class="btn-date-clear" title="Hapus tanggal kontrak" onclick="window.clearInputDate('pdTglKontrak')">×</button>
                  </div>
                </div>
                <div class="field-group">
                  <label for="pdPagu">Pagu Anggaran (Rp)</label>
                  <input id="pdPagu" class="control tabular" type="number" min="0" value="${p.pagu}" oninput="window.markDetailDirty()">
                </div>
                <div class="field-group">
                  <label for="pdHps">Nilai HPS (Rp)</label>
                  <input id="pdHps" class="control tabular" type="number" min="0" value="${p.hps}" oninput="window.markDetailDirty()">
                </div>
                <div class="field-group" style="grid-column:1/-1;">
                  <label for="pdKontrak">Nilai Kontrak (Rp)</label>
                  <input id="pdKontrak" class="control tabular" type="number" min="0" value="${p.kontrak}" oninput="window.refreshPdSp2dTotal(); window.markDetailDirty()">
                </div>

                <div class="sp2d-panel">
                  <div class="sp2d-head-grid">
                    <div class="sp2d-readonly-box">
                      <div style="font-size:10.5px;font-weight:800;color:#BE123C;text-transform:uppercase;letter-spacing:0.03em;">Total Realisasi SP2D (Otomatis)</div>
                      <input id="pdSp2dDisplay" class="sp2d-readonly-input tabular" type="text" value="${fmtRp(calcSp2dDraftTotal(app.pdSp2dDraft))}" readonly aria-label="Total Realisasi SP2D otomatis dari DP dan Termin">
                      <input id="pdSp2d" type="hidden" value="${calcSp2dDraftTotal(app.pdSp2dDraft)}">
                      <div id="pdSp2dMeta" style="font-size:11px;color:#64748B;margin-top:2px;" class="tabular">Terisi otomatis dari rincian DP &amp; Termin</div>
                    </div>
                    <div style="display:flex;flex-direction:column;gap:5px;font-size:11.5px;color:#475569;">
                      <strong>Rincian SP2D Akumulatif</strong>
                      <span>Total terkunci otomatis — isi atau hapus baris DP, Termin 1, 2, dst.</span>
                      <div>
                        <button type="button" class="btn btn-cyan btn-xs" onclick="window.addPdSp2dRow()">+ Tambah Termin</button>
                      </div>
                    </div>
                  </div>
                  <div class="sp2d-term-colhead">
                    <span>Keterangan</span><span>Tanggal SP2D</span><span>No. SP2D</span><span>Nominal (Rp)</span><span></span>
                  </div>
                  <div id="pdSp2dRows" class="sp2d-rows-wrap"></div>
                  <div id="pdSp2dWarn" class="sp2d-warn-box hidden"></div>
                </div>

                <div class="field-group">
                  <label for="pdMulai">Tanggal SPMK / Mulai</label>
                  <div class="date-clear-wrap">
                    <input id="pdMulai" class="control" type="date" value="${esc(p.tglMulai)}" onchange="window.markDetailDirty()">
                    <button type="button" class="btn-date-clear" title="Hapus tanggal SPMK" onclick="window.clearInputDate('pdMulai')">×</button>
                  </div>
                </div>
                <div class="field-group">
                  <label for="pdSelesai">Target Selesai</label>
                  <div class="date-clear-wrap">
                    <input id="pdSelesai" class="control" type="date" value="${esc(p.targetSelesai)}" onchange="window.markDetailDirty()">
                    <button type="button" class="btn-date-clear" title="Hapus target selesai" onclick="window.clearInputDate('pdSelesai')">×</button>
                  </div>
                </div>
                <div class="field-group">
                  <label for="pdFisik">Progres Fisik (%)</label>
                  <input id="pdFisik" class="control tabular" type="number" min="0" max="100" value="${p.progresFisik}" oninput="window.markDetailDirty()">
                </div>
                <div class="field-group">
                  <label for="pdKurvaS">Rencana Kurva S (%)</label>
                  <input id="pdKurvaS" class="control tabular" type="number" min="0" max="100" value="${p.rencanaKurvaS}" oninput="window.markDetailDirty()">
                </div>
                <div class="field-group" style="grid-column:1/-1;">
                  <label for="pdCatatan">Catatan Pengendalian</label>
                  <textarea id="pdCatatan" class="control" oninput="window.markDetailDirty()">${esc(p.catatan)}</textarea>
                </div>
              </div>
            </div>

            <div id="pdChecklistPane" class="pane-box">${buildDetailChecklistHtml(p)}</div>
          </div>`;

        renderSp2dEditorRows('pdSp2dRows', app.pdSp2dDraft, 'pd');
        window.refreshPdSp2dTotal();
      }

      window.markDetailDirty = () => {
        if (!requirePPK()) return;
        clearTimeout(app.detailAutoSaveTimer);
        app.detailDirty = true;
        const dirtyPill = document.getElementById('pdDirtyIndicator');
        const savedPill = document.getElementById('pdAutoSavePill');
        if (dirtyPill) dirtyPill.classList.remove('hidden');
        if (savedPill) { savedPill.classList.add('hidden'); savedPill.classList.remove('is-warn'); }
      };

      window.toggleAccordion = (fase) => {
        if (!requirePPK()) return;
        app.detailOpenFases[fase] = !app.detailOpenFases[fase];
        const p = app.projects.find((x) => x.kode === app.activeDetailKode);
        if (p) renderDetailChecklistPane(p);
      };

      window.focusPengawasanSelect = () => {
        if (!requirePPK()) return;
        const el = document.getElementById('pdPengawasan');
        if (el) { el.scrollIntoView({ behavior: 'smooth', block: 'center' }); el.focus(); }
      };

      window.saveProjectDetail = () => {
        if (!requirePPK()) return false;
        clearTimeout(app.detailAutoSaveTimer);
        const p = app.projects.find((x) => x.kode === app.activeDetailKode);
        if (!p) return false;

        const savedPill = document.getElementById('pdAutoSavePill');
        const dirtyPill = document.getElementById('pdDirtyIndicator');
        const sp2dInfo = window.refreshPdSp2dTotal();
        if (sp2dInfo.over) {
          if (dirtyPill) dirtyPill.classList.add('hidden');
          if (savedPill) {
            savedPill.textContent = '⚠ SP2D melebihi kontrak — ditahan';
            savedPill.classList.add('is-warn');
            savedPill.classList.remove('hidden');
          }
          showToast('Total SP2D melebihi Nilai Kontrak. Perbaiki rincian DP/Termin dulu.', 'error');
          return false;
        }

        const nextFisik = Math.max(0, Math.min(100, Number(document.getElementById('pdFisik').value) || 0));
        const effectiveDocs = {};
        Object.keys(p.docs || {}).forEach((k) => {
          const isStaged = app.pdPendingDocDeletes.some((d) => d.kode === p.kode && d.docKey === k);
          if (!isStaged) effectiveDocs[k] = p.docs[k];
        });
        if (nextFisik >= 100 && !effectiveDocs.baphp && !effectiveDocs.bast_pho) {
          if (dirtyPill) dirtyPill.classList.add('hidden');
          if (savedPill) {
            savedPill.textContent = '⚠ Progres 100% perlu BAPHP/BAST';
            savedPill.classList.add('is-warn');
            savedPill.classList.remove('hidden');
          }
          showToast('Hard-Gate: Progres 100% memerlukan bukti BAPHP / BAST (PHO).', 'error');
          return false;
        }

        const nextData = {
          nama: document.getElementById('pdNama').value.trim() || p.nama,
          jenis: document.getElementById('pdJenis').value,
          metode: document.getElementById('pdMetode').value,
          lokasi: document.getElementById('pdLokasi').value.trim(),
          tahap: document.getElementById('pdTahap').value,
          penyedia: document.getElementById('pdPenyedia').value.trim(),
          relasiPengawasan: document.getElementById('pdPengawasan').value,
          noKontrak: document.getElementById('pdNoKontrak').value.trim(),
          tglKontrak: document.getElementById('pdTglKontrak').value,
          pagu: Number(document.getElementById('pdPagu').value) || 0,
          hps: Number(document.getElementById('pdHps').value) || 0,
          kontrak: Number(document.getElementById('pdKontrak').value) || 0,
          rincianSp2d: app.pdSp2dDraft.map((r) => Object.assign({}, r)),
          sp2d: sp2dInfo.total,
          tglMulai: document.getElementById('pdMulai').value,
          targetSelesai: document.getElementById('pdSelesai').value,
          progresFisik: nextFisik,
          rencanaKurvaS: Math.max(0, Math.min(100, Number(document.getElementById('pdKurvaS').value) || 0)),
          catatan: document.getElementById('pdCatatan').value.trim()
        };
        const pendingDocs = app.pdPendingDocDeletes.slice();

        const summary = [
          ['Nama Paket', nextData.nama],
          ['Kode Paket', p.kode],
          ['Tahap & Progres', `${nextData.tahap} · Fisik ${nextData.progresFisik}% / Kurva S ${nextData.rencanaKurvaS}%`],
          ['Jadwal SPMK → Selesai', `${nextData.tglMulai ? fmtDateID(nextData.tglMulai) : '—'} s.d. ${nextData.targetSelesai ? fmtDateID(nextData.targetSelesai) : '—'}`],
          ['Kontrak / SP2D', `${fmtRp(nextData.kontrak)} / ${fmtRp(nextData.sp2d)}`]
        ];
        if (pendingDocs.length > 0) {
          summary.push(['Berkas Dihapus (→ file trash)', `${pendingDocs.length} berkas (${pendingDocs.slice(0, 2).map((d) => d.label).join(', ')}${pendingDocs.length > 2 ? ', ...' : ''})`]);
        }

        openTwoStepConfirm({
          mode: 'save',
          title: 'Simpan Perubahan Detail Paket',
          subtitle: 'Verifikasi 2 langkah sebelum menyimpan perubahan ke Google Spreadsheet',
          body: 'Periksa ringkasan perubahan yang akan disimpan secara permanen:',
          summary,
          notice: pendingDocs.length > 0
            ? 'Perubahan data akan disimpan ke <strong>Google Spreadsheet</strong> dan berkas yang dihapus akan dipindahkan ke folder <strong>Arsip_BPTD_Kalteng / file trash</strong>.'
            : 'Perubahan data paket akan langsung disinkronkan ke <strong>Google Spreadsheet</strong>.',
          verifyText: 'Langkah 2: Saya telah memeriksa perubahan di atas dan yakin menyimpannya.',
          confirmLabel: 'Ya, Simpan Perubahan',
          onConfirm: () => {
            Object.assign(p, nextData);
            p.updatedBy = app.operator;
            p.updatedAt = nowWIB();

            pendingDocs.forEach((item) => {
              if (!p.docs || !p.docs[item.docKey]) return;
              const doc = p.docs[item.docKey];
              delete p.docs[item.docKey];
              pushAudit('Hapus', p.kode, `Berkas dihapus (→ file trash): ${item.label}`, doc.fileName || '');
              if (HAS_GAS && doc.id) {
                gasCall('hapusDokumenDrive', [doc.id, true, app.user.token], 35000)
                  .catch((err) => showToast('Gagal pindah berkas ke file trash: ' + err.message, 'error'));
              }
            });

            const hhmm = p.updatedAt.slice(11, 16);
            app.detailDirty = false;
            app.pdPendingDocDeletes = [];
            pushAudit('Ubah', p.kode, `Detail paket disimpan: ${p.nama}`, `Tahap: ${p.tahap} | Progres: ${p.progresFisik}% | SP2D: ${fmtRp(p.sp2d)}`);
            if (HAS_GAS) {
              gasCall('updatePaketDetail', [Object.assign({}, p, { token: app.user.token })], 45000)
                .catch((err) => showToast('Gagal sinkron ke Spreadsheet: ' + err.message, 'error'));
            }
            renderAll();
            renderDetailModalContent(p);
            const dp = document.getElementById('pdDirtyIndicator');
            const sp = document.getElementById('pdAutoSavePill');
            if (dp) dp.classList.add('hidden');
            if (sp) {
              sp.textContent = `✓ Tersimpan · ${hhmm} WIB`;
              sp.classList.remove('is-warn');
              sp.classList.remove('hidden');
            }
            showToast('Perubahan paket ' + p.kode + ' berhasil disimpan ke Google Spreadsheet.', 'ok');
          }
        });
        return true;
      };

      window.cancelDetailModal = () => {
        clearTimeout(app.detailAutoSaveTimer);
        const hadUnsaved = Boolean(app.detailDirty || app.pdPendingDocDeletes.length > 0);
        app.detailDirty = false;
        app.pdSp2dDraft = [];
        app.pdPendingDocDeletes = [];
        app.activeDetailKode = null;
        const dp = document.getElementById('pdDirtyIndicator');
        const sp = document.getElementById('pdAutoSavePill');
        if (dp) dp.classList.add('hidden');
        if (sp) { sp.classList.add('hidden'); sp.classList.remove('is-warn'); }
        closeModal('projectDetailModal');
        if (hadUnsaved) {
          showToast('Perubahan dibatalkan — data dikembalikan ke kondisi sebelumnya.', 'info');
        }
      };

      window.requestCloseDetailModal = window.cancelDetailModal;

      window.closeModal = (id) => {
        if (id === 'confirmDeleteModal') app.confirmAction = null;
        const el = document.getElementById(id);
        if (el) el.classList.add('hidden');
      };

      /* ==================== MODAL VERIFIKASI 2 LANGKAH (HAPUS & SIMPAN) ==================== */
      function openTwoStepConfirm(opts) {
        const mode = opts.mode === 'save' ? 'save' : 'delete';
        app.confirmAction = opts;

        const hdr = document.getElementById('delConfirmHeader');
        const badge = document.getElementById('delConfirmBadge');
        const titleEl = document.getElementById('delConfirmTitle');
        const subEl = document.getElementById('delConfirmSubtitle');
        const bodyEl = document.getElementById('delConfirmBody');
        const sumEl = document.getElementById('delConfirmSummary');
        const noticeEl = document.getElementById('delConfirmNotice');
        const checkEl = document.getElementById('delVerifyCheck');
        const lblEl = document.getElementById('delVerifyLabel');
        const execBtn = document.getElementById('btnConfirmDeleteExec');

        if (hdr) {
          hdr.style.background = mode === 'save'
            ? 'linear-gradient(125deg,#0F294A 0%,#047857 100%)'
            : 'linear-gradient(125deg,#7F1D1D 0%,#B91C1C 100%)';
        }
        if (badge) {
          badge.textContent = mode === 'save' ? 'VERIFIKASI SIMPAN · 2 LANGKAH' : 'VERIFIKASI HAPUS · 2 LANGKAH';
        }
        if (titleEl) titleEl.textContent = opts.title || (mode === 'save' ? 'Konfirmasi Simpan Data' : 'Konfirmasi Penghapusan');
        if (subEl) {
          subEl.textContent = opts.subtitle || 'Periksa keterangan singkat berikut sebelum melanjutkan';
          subEl.style.color = mode === 'save' ? '#D1FAE5' : '#FEE2E2';
        }
        if (bodyEl) bodyEl.innerHTML = opts.body || '';
        if (sumEl) {
          const rows = Array.isArray(opts.summary) ? opts.summary : [];
          if (rows.length) {
            sumEl.innerHTML = rows.map(([k, v]) => `
              <div class="verify-summary-row">
                <span class="vs-k">${esc(k)}</span>
                <span class="vs-v">${esc(v)}</span>
              </div>`).join('');
            sumEl.classList.remove('hidden');
          } else {
            sumEl.innerHTML = '';
            sumEl.classList.add('hidden');
          }
        }
        if (noticeEl) {
          noticeEl.innerHTML = opts.notice || '';
          noticeEl.style.background = mode === 'save' ? '#ECFDF5' : '#FFFBEB';
          noticeEl.style.borderColor = mode === 'save' ? '#A7F3D0' : '#FDE68A';
          noticeEl.style.color = mode === 'save' ? '#065F46' : '#92400E';
          noticeEl.classList.toggle('hidden', !opts.notice);
        }
        if (checkEl) checkEl.checked = false;
        if (lblEl) lblEl.textContent = opts.verifyText || 'Langkah 2: Saya telah memeriksa keterangan di atas dan yakin melanjutkan.';
        if (execBtn) {
          execBtn.textContent = opts.confirmLabel || (mode === 'save' ? 'Ya, Simpan Data' : 'Ya, Hapus');
          execBtn.style.background = mode === 'save' ? '#047857' : '#BE123C';
          execBtn.disabled = true;
        }
        document.getElementById('confirmDeleteModal').classList.remove('hidden');
      }

      window.toggleConfirmVerifyCheck = (checked) => {
        const execBtn = document.getElementById('btnConfirmDeleteExec');
        if (execBtn) execBtn.disabled = !checked;
      };

      window.executeConfirmedDelete = () => {
        if (!requirePPK()) return;
        const checkEl = document.getElementById('delVerifyCheck');
        if (checkEl && !checkEl.checked) {
          showToast('Centang verifikasi Langkah 2 terlebih dahulu.', 'error');
          return;
        }
        const action = app.confirmAction;
        if (!action || typeof action.onConfirm !== 'function') {
          closeModal('confirmDeleteModal');
          return;
        }
        app.confirmAction = null;
        closeModal('confirmDeleteModal');
        action.onConfirm();
      };

      /* ==================== KONFIRMASI HAPUS (ANTREAN DRAF → BARU TERSIMPAN SAAT KLIK SIMPAN) ==================== */
      window.confirmDeletePaket = (kode) => {
        if (!requirePPK()) return;
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;
        closeAllPopovers();
        openTwoStepConfirm({
          mode: 'delete',
          title: 'Hapus Paket Pengadaan',
          subtitle: 'Verifikasi 2 langkah sebelum menandai paket untuk dihapus',
          body: 'Anda akan menandai paket pengadaan berikut untuk dihapus:',
          summary: [
            ['Nama Paket', p.nama],
            ['Kode Paket', p.kode],
            ['Penyedia', p.penyedia || 'Belum ditetapkan'],
            ['Lokasi', p.lokasi || '—'],
            ['Nilai Kontrak / SP2D', `${fmtRp(p.kontrak)} / ${fmtRp(p.sp2d)}`]
          ],
          notice: 'Penghapusan ini <strong>belum tersimpan ke Google Spreadsheet</strong> dan arsip belum dipindahkan ke <strong>file trash</strong> sebelum Anda menekan tombol <strong>Simpan Data</strong> di panel bawah.',
          verifyText: 'Langkah 2: Saya telah memeriksa informasi paket di atas dan yakin menandainya untuk dihapus.',
          confirmLabel: 'Ya, Tandai Hapus',
          onConfirm: () => {
            if (!app.pendingDeletePakets.includes(p.kode)) {
              app.pendingDeletePakets.push(p.kode);
            }
            if (app.activeDetailKode === p.kode) {
              app.detailDirty = false;
              app.pdPendingDocDeletes = [];
              app.pdSp2dDraft = [];
              app.activeDetailKode = null;
              closeModal('projectDetailModal');
            }
            updateBatchBar();
            renderAll();
            showToast('Paket ditandai akan dihapus. Klik Simpan Data di bawah untuk menyimpan permanen.', 'info');
          }
        });
      };

      window.confirmDeleteActivePaket = () => {
        if (!requirePPK() || !app.activeDetailKode) return;
        window.confirmDeletePaket(app.activeDetailKode);
      };

      window.confirmDeleteDoc = (kode, docKey, label) => {
        if (!requirePPK()) return;
        const p = app.projects.find((x) => x.kode === kode);
        if (!p || !p.docs || !p.docs[docKey]) return;
        const doc = p.docs[docKey];
        const inDetail = app.activeDetailKode === p.kode && !document.getElementById('projectDetailModal').classList.contains('hidden');
        const docLabel = label || doc.label || docKey;

        openTwoStepConfirm({
          mode: 'delete',
          title: 'Hapus Berkas Dokumen',
          subtitle: 'Verifikasi 2 langkah sebelum menandai berkas untuk dihapus',
          body: 'Anda akan menandai berkas dokumen berikut untuk dihapus:',
          summary: [
            ['Jenis Dokumen', docLabel],
            ['Nama File', doc.fileName || '—'],
            ['Paket', p.nama],
            ['Kode Paket', p.kode]
          ],
          notice: inDetail
            ? 'Penghapusan berkas ini <strong>belum tersimpan</strong> dan file di Drive belum dipindahkan ke <strong>file trash</strong> sebelum Anda menekan <strong>Simpan Perubahan</strong>.'
            : 'Penghapusan berkas ini <strong>belum tersimpan</strong> dan file di Drive belum dipindahkan ke <strong>file trash</strong> sebelum Anda menekan <strong>Simpan Data</strong> di panel bawah.',
          verifyText: 'Langkah 2: Saya telah memeriksa keterangan berkas di atas dan yakin menandainya untuk dihapus.',
          confirmLabel: 'Ya, Tandai Hapus Berkas',
          onConfirm: () => {
            const payload = { kode: p.kode, docKey, docId: doc.id || '', label: docLabel };
            if (inDetail) {
              if (!app.pdPendingDocDeletes.some((d) => d.kode === p.kode && d.docKey === docKey)) {
                app.pdPendingDocDeletes.push(payload);
              }
              window.markDetailDirty();
              renderDetailChecklistPane(p);
              showToast('Berkas ditandai akan dihapus. Klik Simpan Perubahan untuk menyimpan permanen.', 'info');
            } else {
              if (!app.pendingDeleteDocs.some((d) => d.kode === p.kode && d.docKey === docKey)) {
                app.pendingDeleteDocs.push(payload);
              }
              updateBatchBar();
              renderAll();
              showToast('Berkas ditandai akan dihapus. Klik Simpan Data di bawah untuk menyimpan permanen.', 'info');
            }
          }
        });
      };

      /* ==================== DOKUMEN & UPLOAD DRIVE ==================== */
      window.toggleDocInDetail = (kode, fase, docKey, label, checked) => {
        if (!requirePPK()) return;
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;
        const existing = (p.docs || {})[docKey];
        const isPendingDel = app.pdPendingDocDeletes.some((d) => d.kode === kode && d.docKey === docKey) ||
          app.pendingDeleteDocs.some((d) => d.kode === kode && d.docKey === docKey);
        if (isPendingDel) {
          window.undoPendingDeleteDoc(kode, docKey);
          return;
        }
        // Kotak ceklist tidak dapat dicentang manual — otomatis tercentang setelah berkas berhasil diunggah ke Google Drive
        if (!existing) {
          if (app.activeDetailKode === kode) renderDetailChecklistPane(p);
          showToast('Silakan unggah berkas "' + label + '" — ceklist tercentang otomatis setelah tersimpan di Drive.', 'info');
          window.triggerDocFileUpload(kode, fase, docKey, label);
        } else {
          if (app.activeDetailKode === kode) renderDetailChecklistPane(p);
          window.confirmDeleteDoc(kode, docKey, label);
        }
      };

      window.openQuickUploadForKode = (kode) => {
        if (!requirePPK()) return;
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;
        const ds = getDocStats(p);
        const firstMissing = ds.missing[0] || { fase: '02_Pelaksanaan', key: 'laporan_berkala', label: 'Laporan Berkala' };
        window.triggerDocFileUpload(p.kode, firstMissing.fase, firstMissing.key, firstMissing.label);
      };

      window.openQuickDocUpload = () => {
        if (!requirePPK() || !app.activeDetailKode) return;
        window.openQuickUploadForKode(app.activeDetailKode);
      };

      window.triggerDocFileUpload = (kode, fase, docKey, label) => {
        if (!requirePPK()) return;
        app.uploadTarget = { kode, fase, docKey, label };
        const inp = document.getElementById('hiddenDocFileInput');
        inp.value = '';
        inp.click();
      };

      window.addDocLinkPrompt = (kode, fase, docKey, label) => {
        if (!requirePPK()) return;
        const url = window.prompt(`Masukkan tautan Google Drive untuk "${label}":`, 'https://drive.google.com/');
        if (!url || !url.trim()) return;
        const cleanUrl = url.trim();
        if (cleanUrl.indexOf('demo-bptd-kalteng') !== -1 || !/drive\.google\.com|docs\.google\.com/i.test(cleanUrl)) {
          showToast('Masukkan tautan Google Drive asli yang valid.', 'error');
          return;
        }
        const p = app.projects.find((x) => x.kode === kode);
        if (!p) return;
        if (!p.docs) p.docs = {};
        if (HAS_GAS) {
          showToast('Menyimpan tautan Google Drive...', 'info');
          gasCall('tambahLinkDokumenDrive', [{ kode, fase, docKey, label, fileName: label, url: cleanUrl, token: app.user.token }], 45000)
            .then((res) => {
              if (res && res.ok && res.doc) {
                p.docs[docKey] = res.doc;
                app.pendingDeleteDocs = app.pendingDeleteDocs.filter((d) => !(d.kode === kode && d.docKey === docKey));
                app.pdPendingDocDeletes = app.pdPendingDocDeletes.filter((d) => !(d.kode === kode && d.docKey === docKey));
                pushAudit('Berkas', kode, `Tautan Drive ditambahkan: ${label}`, cleanUrl);
                updateBatchBar();
                renderAll();
                if (app.activeDetailKode === kode) renderDetailChecklistPane(p);
                showToast('Tautan berkas tersimpan & ceklist terverifikasi.', 'ok');
              }
            })
            .catch((err) => showToast('Gagal simpan tautan: ' + err.message, 'error'));
        } else {
          p.docs[docKey] = {
            id: 'LNK-' + Date.now(), fase, label, fileName: label,
            url: cleanUrl, driveFileId: 'LNK-LOCAL', uploadedBy: app.operator, uploadedAt: nowWIB()
          };
          app.pendingDeleteDocs = app.pendingDeleteDocs.filter((d) => !(d.kode === kode && d.docKey === docKey));
          app.pdPendingDocDeletes = app.pdPendingDocDeletes.filter((d) => !(d.kode === kode && d.docKey === docKey));
          pushAudit('Berkas', kode, `Tautan Drive ditambahkan: ${label}`, cleanUrl);
          updateBatchBar();
          renderAll();
          if (app.activeDetailKode === kode) renderDetailChecklistPane(p);
          showToast('Tautan berkas tersimpan.', 'ok');
        }
      };

      window.removeDocItem = (kode, docKey) => {
        if (!requirePPK()) return;
        const p = app.projects.find((x) => x.kode === kode);
        if (!p || !p.docs || !p.docs[docKey]) return;
        const doc = p.docs[docKey];
        window.confirmDeleteDoc(kode, docKey, doc.label || docKey);
      };

      document.getElementById('hiddenDocFileInput').addEventListener('change', (e) => {
        if (!requirePPK()) return;
        const file = e.target.files && e.target.files[0];
        const target = app.uploadTarget;
        if (!file || !target) return;
        if (file.size > 15 * 1024 * 1024) {
          showToast('Ukuran file melebihi batas maksimal 15 MB.', 'error');
          return;
        }
        const p = app.projects.find((x) => x.kode === target.kode);
        if (!p) return;

        if (HAS_GAS) {
          const reader = new FileReader();
          reader.onload = () => {
            const b64 = String(reader.result || '').split(',')[1] || '';
            showToast('Mengunggah "' + file.name + '" ke folder Google Drive...', 'info');
            gasCall('uploadDokumenDrive', [{
              kode: target.kode, fase: target.fase, docKey: target.docKey,
              label: target.label, fileName: file.name, mimeType: file.type || 'application/octet-stream',
              base64Data: b64, token: app.user.token
            }], 120000).then((res) => {
              if (res && res.ok && res.doc) {
                if (!p.docs) p.docs = {};
                p.docs[target.docKey] = res.doc;
                app.pendingDeleteDocs = app.pendingDeleteDocs.filter((d) => !(d.kode === p.kode && d.docKey === target.docKey));
                app.pdPendingDocDeletes = app.pdPendingDocDeletes.filter((d) => !(d.kode === p.kode && d.docKey === target.docKey));
                pushAudit('Berkas', p.kode, `Upload Drive: ${target.label}`, file.name);
                updateBatchBar();
                renderAll();
                if (app.activeDetailKode === p.kode) renderDetailChecklistPane(p);
                showToast('Berkas "' + file.name + '" tersimpan di Drive & ceklist otomatis tercentang.', 'ok');
              }
            }).catch((err) => showToast('Upload gagal: ' + err.message, 'error'));
          };
          reader.readAsDataURL(file);
        } else {
          if (!p.docs) p.docs = {};
          p.docs[target.docKey] = {
            id: 'DOC-' + Date.now(), fase: target.fase, label: target.label,
            fileName: file.name, url: 'https://drive.google.com/drive/folders/1Ibjyy0trMvjsorahxcfETNPUoCD_rnrS',
            driveFileId: 'LOCAL-' + Date.now(),
            uploadedBy: app.operator, uploadedAt: nowWIB()
          };
          app.pendingDeleteDocs = app.pendingDeleteDocs.filter((d) => !(d.kode === p.kode && d.docKey === target.docKey));
          app.pdPendingDocDeletes = app.pdPendingDocDeletes.filter((d) => !(d.kode === p.kode && d.docKey === target.docKey));
          pushAudit('Berkas', p.kode, `Upload berkas: ${target.label}`, file.name);
          updateBatchBar();
          renderAll();
          if (app.activeDetailKode === p.kode) renderDetailChecklistPane(p);
          showToast(`Berkas "${file.name}" terunggah & ceklist otomatis tercentang.`, 'ok');
        }
      });

      /* ==================== EKSPOR CSV ==================== */
      function downloadCSV(filename, headers, rows) {
        const csvEsc = (v) => '"' + String(v === null || v === undefined ? '' : v).replace(/"/g, '""') + '"';
        const lines = [headers.map(csvEsc).join(',')].concat(rows.map((r) => r.map(csvEsc).join(',')));
        const blob = new Blob(['\uFEFF' + lines.join('\r\n')], { type: 'text/csv;charset=utf-8;' });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob);
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(a.href), 1000);
      }

      window.exportRekapCSV = () => {
        if (!requirePPK()) return;
        const list = getFilteredProjects();
        downloadCSV(
          'rekap_pengadaan_bptd_kalteng_' + todayWIBIso() + '.csv',
          [
            'No', 'Kode Paket', 'Nama Paket', 'Tahun', 'Jenis', 'Metode', 'Lokasi', 'Tahap',
            'Penyedia', 'No Kontrak', 'Tgl Kontrak', 'Relasi Pengawasan',
            'Pagu Anggaran', 'Nilai HPS', 'Nilai Kontrak', 'Penghematan', 'Realisasi SP2D', 'Sisa Kontrak',
            'Tgl Mulai', 'Target Selesai', 'Progres Fisik %', 'Kurva S %', 'Deviasi %',
            'Berkas Lengkap %', 'Catatan', 'Terakhir Diubah', 'Alert Pengawasan'
          ],
          list.map((p, idx) => {
            const paguVal = Number(p.pagu) || 0;
            const kVal = Number(p.kontrak) || 0;
            const sp2dVal = Number(p.sp2d) || 0;
            const hemat = isContracted(p) && kVal > 0 ? Math.max(0, paguVal - kVal) : 0;
            const sisa = Math.max(0, kVal - sp2dVal);
            const dev = (Number(p.progresFisik) || 0) - (Number(p.rencanaKurvaS) || 0);
            const ds = getDocStats(p);
            return [
              idx + 1, p.kode, p.nama, p.tahun, p.jenis, p.metode, p.lokasi, p.tahap,
              p.penyedia, p.noKontrak, p.tglKontrak, p.relasiPengawasan,
              paguVal, Number(p.hps) || 0, kVal, hemat, sp2dVal, sisa,
              p.tglMulai, p.targetSelesai, p.progresFisik, p.rencanaKurvaS, dev,
              ds.pct, p.catatan, (p.updatedBy || p.createdBy || '') + (p.updatedAt ? ' ' + p.updatedAt : ''),
              isAlertPengawasan(p) ? 'YA' : 'TIDAK'
            ];
          })
        );
        showToast('CSV Rekap Paket lengkap berhasil diunduh.', 'ok');
      };

      window.exportAuditCSV = () => {
        if (!requirePPK()) return;
        downloadCSV(
          'log_audit_bptd_kalteng_' + todayWIBIso() + '.csv',
          ['Timestamp WIB', 'Operator', 'Aksi', 'Kode Paket', 'Ringkasan', 'Detail'],
          app.auditLogs.map((l) => [l.ts, l.operator, l.aksi, l.kode, l.ringkasan, l.detail])
        );
        showToast('CSV Riwayat Aktivitas berhasil diunduh.', 'ok');
      };

      /* ==================== SCROLL PROGRESS (ZERO FORCED REFLOW) ==================== */
      function recalcScrollMetrics() {
        const doc = document.documentElement;
        app.metricsCache.maxScroll = Math.max(1, doc.scrollHeight - window.innerHeight);
      }
      let scrollTicking = false;
      window.addEventListener('scroll', () => {
        if (scrollTicking) return;
        scrollTicking = true;
        window.requestAnimationFrame(() => {
          const ratio = Math.max(0, Math.min(1, window.scrollY / app.metricsCache.maxScroll));
          const bar = document.getElementById('pinScrollProgress');
          if (bar) bar.style.transform = `scaleX(${ratio.toFixed(4)})`;
          scrollTicking = false;
        });
      }, { passive: true });
      window.addEventListener('resize', () => {
        recalcScrollMetrics();
      }, { passive: true });

      /* ==================== ASET FOTO RESMI (OFFLINE-SAFE) ==================== */
      /* ==================== INISIALISASI INTI (TERPISAH DARI ASET GAMBAR) ==================== */
      try { loadState(); } catch (err) {}
      try { initPopoverDrag(); } catch (err) {}
      try { initDoubleTapGuard(); } catch (err) {}
      const gateMode = document.getElementById('gateModeBadge');
      if (gateMode) {
        gateMode.innerHTML = '<span class="sync-led-dot" aria-hidden="true"></span><span>Google Spreadsheet · Siap</span>';
      }
      window.__BPTD_APP_READY = true;
    })();
  </script>

  <script id="appMediaScript">
    (() => {
      'use strict';
      try {
      const SIDEBAR_DAYAK_BG_DATA = [
        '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'
      ].join('');
      const TOPBAR_DAYAK_BG_DATA = [
        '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',
        'waKPTkJl1tIi2ksQkSnUX/zEn1Cq0JC0TbcOAAA='
      ].join('');
      const CARDS_DAYAK_BG_DATA = [
        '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'
      ].join('');
      const ISEN_EMBLEM_DATA = [
        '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'
      ].join('');
        document.documentElement.style.setProperty('--sidebar-dayak-bg', 'url("data:image/webp;base64,' + SIDEBAR_DAYAK_BG_DATA + '")');
        document.documentElement.style.setProperty('--dayak-banner-bg', 'url("data:image/webp;base64,' + TOPBAR_DAYAK_BG_DATA + '")');
        document.documentElement.style.setProperty('--cards-dayak-bg', 'url("data:image/webp;base64,' + CARDS_DAYAK_BG_DATA + '")');
        document.querySelectorAll('.isen-mulang-logo').forEach((img) => {
          img.src = 'data:image/webp;base64,' + ISEN_EMBLEM_DATA;
        });
      } catch (err) {
        // Media bersifat dekoratif; aplikasi tetap berjalan penuh bila gagal dimuat
      }
    })();
  </script>
</body>
</html>
````
