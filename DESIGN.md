# DESIGN.md — Sistem Desain Heritage Batik Dayak × Sci-Fi Neon

> **Identitas Visual:** BPTD Wilayah 2 Kalimantan Tengah — Neo-Gov Futuristic Pop × Ornamen Budaya Dayak Kalimantan Tengah
> **Prinsip Utama:** Berkarakter lokal yang berwibawa, futuristik namun bersih (*anti-slop*), kontras tinggi (WCAG AA), transisi halus, dan **0 kata `"AI"`** pada seluruh antarmuka.

---

## 1. Aset Visual Resmi & Penempatannya

| Aset | Penempatan | Perlakuan Visual |
| :--- | :--- | :--- |
| **Gambar 1** (`SIDEBAR_DAYAK_BG_DATA`) | Latar `#appSidebar` (vertikal) | `background-size: cover`, `opacity: 0.46` di balik gradient navy agar menu navigasi tetap sangat tajam terbaca. |
| **Gambar 2** (`TOPBAR_DAYAK_BG_DATA`) | Banner full memanjang `#stickyTopChrome` (PPK) & `.viewer-header` (Viewer) | Perisai Talawang simetris di sisi kiri–kanan, lambang tengah menyatu halus, border emas tipis di bawah. |
| **Gambar 3** (`CARDS_DAYAK_BG_DATA`) | Latar halus kartu-kartu putih (`.card-bento`, `.card-ops-clean`, `.prog-hero-card`, `.stack-card`, `.viewer-glass-card`, `.viewer-nav-tabs`) | Ditutup gradient putih transparan (`0.86`–`0.91`) sehingga corak Batik Dayak tampil elegan tanpa mengganggu keterbacaan teks maupun angka. |
| **Logo Isen Mulang** (`ISEN_EMBLEM_DATA`) | Di samping judul pada header PPK & Viewer | Cutout transparan WebP (`drop-shadow` gelap + glow emas lembut). |

*(Keempat aset disimpan terpisah di `<script id="appMediaScript">` menggunakan format array `.join('')` dengan total ukuran hanya `~103 KB`.)*

---

## 2. Tipografi

| Peran | Font Family | Ukuran & Bobot |
| :--- | :--- | :--- |
| **Headline & Judul Tab** | `'Bricolage Grotesque', 'Manrope', sans-serif` | `clamp(1.18rem, 1.65vw, 1.44rem)`, weight `800`, tight tracking `-0.025em` |
| **Body & Label UI** | `'Manrope', system-ui, sans-serif` | `12px`–`14px`, weight `500`–`700` |
| **Angka, Rupiah & Persen (`.tabular`)** | `'JetBrains Mono', monospace` (`tabular-nums`) | Rata kanan pada tabel, konsisten lebar digit |

---

## 3. Palet Warna & Tema Kartu Neon Menyala

### 3.1 Token Dasar
- **Canvas:** `#EEF3FA` dengan dot-grid halus `rgba(15, 41, 74, 0.065)`
- **Sidebar & Header Navy:** `#07172C` → `#0D2342` (aksen border emas `rgba(212, 175, 55, 0.48)`)
- **Sinkronisasi Google Spreadsheet:** Pill hijau + LED hijau berdenyut (`#34D399` — `Google Spreadsheet · Siap`)
- **Teks Utama / Sekunder / Muted:** `#0D2342` / `#2B3B52` / `#51647D`

### 3.2 Kartu KPI Neon PPK (Tab Ringkasan — 6 Tema Berbeda)
| Kartu | Kelas CSS | Gradasi Neon |
| :--- | :--- | :--- |
| Total Pagu Anggaran *(tanpa simbol `$`)* | `.kpi-neon-cyan` | `#063970 → #0284C7 → #06B6D4` |
| Total Nilai Kontrak | `.kpi-neon-violet` | `#2E1065 → #5B21B6 → #7C3AED` |
| Realisasi SP2D | `.kpi-neon-coral` | `#881337 → #BE123C → #F43F5E` |
| Sisa Anggaran Kontrak | `.kpi-neon-emerald` | `#064E3B → #047857 → #10B981` |
| Kelengkapan Berkas | `.kpi-neon-amber` | `#78350F → #B45309 → #EA580C` |
| Perlu Tindak Lanjut | `.kpi-neon-magenta` | `#581C87 → #A21CAF → #EC4899` |

### 3.3 Kartu Neon Portal Viewer (Tab 1 — 3 Kartu Teratas Klik Popover)
| Kartu | Kelas CSS | Gradasi Neon |
| :--- | :--- | :--- |
| Total Jumlah Kegiatan | `.vk-neon-violet` | `#2E1065 → #5B21B6 → #7C3AED` |
| Total Pagu Anggaran | `.vk-neon-cyan` | `#063970 → #0284C7 → #06B6D4` |
| Kegiatan Berjalan Saat Ini | `.vk-neon-emerald` | `#064E3B → #047857 → #10B981` |

---

## 4. Komponen Khas

1. **Diagram Donut Sci-Fi Berpendar Cahaya**
   - **PPK (`#progressHeroCard`):** `212×212px` di dalam panggung gelap `.prog-donut-box` (`#102B54 → #07162E → #040C1B`), cincin orbital putus-putus, filter glow `#ppkSciFiGlow`, angka tengah `Bricolage Grotesque` putih berpendar cyan.
   - **Viewer (`#viewerDonutWrap`):** `196×196px` multi-cincin (cincin luar: porsi pagu; cincin dalam: jumlah kegiatan) di dalam `.scifi-donut-stage`, filter glow `#viewerSciFiGlow`.
2. **Dua Bar Pembanding di Kartu Utama Ringkasan**
   - **Bar Realisasi Fisik:** Gradasi navy → cyan → emerald dengan garis vertikal penanda **Target Kurva S**.
   - **Bar Realisasi Keuangan / SP2D:** Gradasi amber → orange → pink (`.prog-fin-fill`) lengkap dengan nominal & selisih `Fisik vs SP2D`.
3. **Navigasi Adaptif & Floating Dock**
   - Desktop sidebar terbuka (`254px`) dengan tombol lipat di pojok kanan atas.
   - Desktop sidebar terlipat → bilah melayang `#desktopFloatDock` di tengah bawah (5 tab PPK + tombol **Sidebar**); toast & floating batch save bar otomatis naik di atasnya.
   - Mobile (`<= 767px`) → bottom dock 5 tab (`Ringkas`, `Rekap`, `Berkas`, `Progres`, `Riwayat`) tanpa overflow horizontal.
4. **Popover Geser & Gulir**
   - Setiap popover (`.floating-popover`, `.is-wide` untuk detail Viewer) memiliki `.popover-drag-handle` (`⋮⋮`), tombol tutup `×` di kanan atas, dan `.pop-body` dengan `max-height: min(62vh, 430px); overflow-y: auto;`.
   - Popover lebar otomatis terpusat secara vertikal & horizontal di bawah sticky header agar tidak pernah terpotong.
5. **Modal Verifikasi 2 Langkah & Proteksi Perubahan Belum Disimpan (Opsi 2)**
   - `#confirmDeleteModal`: ringkasan `vs-k` / `vs-v` + checkbox verifikasi sebelum eksekusi Hapus/Simpan.
   - `#unsavedGuardModal`: header amber peringatan + daftar perubahan yang belum disimpan + 2 tombol tegas (`Kembali & Lanjutkan Edit` / `Batalkan Perubahan & Pindah`).

---

## 5. Animasi & Transisi

- **Easing Standar:** `cubic-bezier(0.22, 1, 0.36, 1)` (spring lembut).
- **Perpindahan Tab:** `@keyframes tabReveal` ringan tanpa jank.
- **Tombol `Kartu`/`Tabel`:** transisi `background-color` dan `color` disinkronkan (`0.14s ease`) agar bebas kedipan teks.
- **Elevation Bento 3D:** bayangan berlapis halus (`0 5px 0 -1px ...` + ambient shadow) dan pengangkatan tipis saat hover.

---

## 6. Breakpoint Responsif

- **Desktop Lebar (`>= 1180px`):** grid analitik penuh, sidebar `254px` (atau floating dock saat dilipat), tabel horizontal-scroll dengan kolom beku kiri.
- **Tablet / Fold (`768px – 1179px`):** grid KPI & analitik menyesuaikan 2 kolom, filter wrap rapi.
- **Mobile (`<= 767px`, diuji pada `412×915`):** mode kartu otomatis pada Viewer/Rekap, bottom dock 5 tab, `0` horizontal overflow.
