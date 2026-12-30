---
name: dashboard-rekapitulasi-data-pengadaan
description: Blueprint lengkap, aturan keamanan RBAC, arsitektur Google Apps Script (Code.gs v6.5 + Index.html v8.3), sistem desain Heritage Batik Dayak x Sci-Fi Neon, proteksi anti-blank HtmlService, dan checklist audit E2E untuk membangun, memelihara, atau mengembangkan Dashboard Rekapitulasi Data Pengadaan BPTD Wilayah 2 Kalimantan Tengah (repo dashboard-rekapitulasi-data-pengadaan).
---
# Dashboard Rekapitulasi Data Pengadaan — Skill Proyek

Gunakan skill ini setiap kali merawat, merevisi, atau mengembangkan **Dashboard Rekapitulasi Data Pengadaan — BPTD Wilayah 2 Kalimantan Tengah** (`Code.gs` v6.5 + `Index.html` v8.3).

## 1. Sumber Daya & Arsitektur Wajib
- **Platform:** Google Apps Script (`HtmlService`), Google Sheets (`Asia/Jakarta` WIB), Google Drive.
- **3 Sheet Baku:** `Rekap Paket` (24 kolom termasuk `Rincian SP2D`), `Dokumen Paket` (10 kolom — checklist hanya terceklist bila `Drive File ID` valid), `Log Audit` (6 kolom).
- **Struktur Drive:** `Arsip_BPTD_Kalteng/[Kode_Paket] - [Nama_Paket]/{01_Pemilihan, 02_Pelaksanaan, 03_Selesai}` dan `file trash/` untuk arsip hapus otomatis.
- **Konfigurasi:** Utamakan Script Properties (`PPK_PASSWORD`, `SPREADSHEET_ID`, `ROOT_ARCHIVE_FOLDER_ID`). Jangan pernah memodifikasi Spreadsheet produksi secara langsung saat audit kode.

## 2. Invarian Keamanan & RBAC
- **`abdi_ppk` (PPK Full Access):** 5 tab (`Ringkasan`, `Rekap Paket`, `Berkas Penyedia`, `Progres Pekerjaan`, `Riwayat Aktivitas`). Password diverifikasi di server (`CacheService` TTL 6 jam, `.trim()` otomatis). **Jangan pernah** menaruh password plaintext di `Index.html` maupun file dokumentasi.
- **`BPTD_2_KALTENG` (Viewer 3 Tab):** `Ringkasan`, `Daftar Paket Pengadaan`, `Berkas & Progres Kemajuan`.
  - **BOLEH tampil:** `kode`, `nama`, `jenis`, `metode`, `lokasi`, `tahun`, `pagu`, `kontrak`, `tahap`, `mulai`, `selesai`, `progresFisik`, `rencanaKurvaS`, `updatedAt`, dan status checklist (`docStatus` tanpa URL Drive).
  - **WAJIB DIBLOKIR di server (`getViewerData()`) & client:** `penyedia`, `hps`, `sp2d`, `rincianSp2d`, `noKontrak`, `tglKontrak`, `catatan`, `auditLogs`, dan tautan file Drive.

## 3. Aturan Bisnis & Alur Kerja UI
- **Hapus Paket:** Tombol **Hapus Paket** hanya boleh ada di **Tab Rekap Paket** (Tabel & Kartu). Dilarang menambahkannya di Tab Berkas, Tab Progres, maupun Modal Detail.
- **SP2D Akumulatif:** Read-only, selalu dihitung otomatis dari penjumlahan baris `Rincian SP2D` (DP, Termin 1, Termin 2, dst.).
- **Verifikasi 2 Langkah:** Gunakan `#confirmDeleteModal` (zero `window.confirm()`) untuk aksi Hapus dan Simpan.
- **Proteksi Perubahan Belum Disimpan (Opsi 2):** Perpindahan tab atau klik detail paket lain saat ada draf/antrean hapus harus memicu `#unsavedGuardModal` berisi daftar rinci perubahan dengan 2 opsi: **Kembali & Lanjutkan Edit** dan **Batalkan Perubahan & Pindah** (rollback otomatis).
- **Tab Ringkasan PPK (`#progressHeroCard`):** Bar `Realisasi Fisik` (vs Target Kurva S) + bar `Realisasi Keuangan / SP2D` (+ selisih `Fisik vs SP2D`), serta sinkronisasi otomatis filter `Nama Pekerjaan → Nama Penyedia`.

## 4. Sistem Desain Heritage Batik Dayak × Sci-Fi Neon
- **Tipografi:** `Bricolage Grotesque` (headline), `Manrope` (body), `JetBrains Mono` (`.tabular`).
- **Aset Visual:** Sidebar (Gambar 1), Banner Top Dashboard full memanjang PPK & Viewer (Gambar 2 + Logo Isen Mulang transparan), Latar halus kartu putih (Gambar 3 di balik gradient putih 0.86–0.91 agar teks tetap kontras tinggi).
- **Kartu Neon & Donut Sci-Fi:** 6 kartu KPI neon PPK (tanpa simbol `$`), 3 kartu neon klikable Viewer, Donut Sci-Fi berpendar (`212px` PPK & `196px` Viewer) di panggung gelap.
- **Interaksi:** Sidebar desktop terlipat → `#desktopFloatDock` di bawah; semua popover geser (`.popover-drag-handle`) & gulir; `0` kata `"AI"` berdiri sendiri di seluruh UI.

## 5. Aturan Anti-Blank Google Apps Script (`HtmlService`)
1. **Dilarang memakai `<form>` submit native** pada gerbang login; selalu gunakan `<div id="loginForm" role="form">` + `<button type="button">` + keydown `Enter`.
2. **Pisahkan `<script id="appCoreScript">`** (murni logika aplikasi, 0 base64) dari **`<script id="appMediaScript">`** (aset WebP memakai `[ ... ].join('')` dengan AST depth = 1).
3. **Dilarang ada komentar HTML `<!-- -->`** di dalam blok `<script>`.
4. **Penangkap Error Global:** Pertahankan listener `error` / `unhandledrejection` dan indikator **`Google Spreadsheet · Siap`** pada layar login; jangan sembunyikan `#operatorGate` sebelum `getAllData()`/`getViewerData()` berhasil.
5. **Fallback `doGet()`:** Tetap dukung `Index` maupun `index`.

## 6. Checklist Audit Wajib Sebelum Rilis
- Jalankan `node --check` pada salinan `Code.gs` dan masing-masing blok `<script>` di `Index.html`.
- Pastikan `0` duplikat ID DOM, `0` `window.confirm()`, `0` komentar `<!--` di `<script>`, `0` kata `"AI"` di teks UI, dan `maxLine < 800`.
- Uji E2E headless Chrome di dalam **sandboxed iframe (`userHtmlFrame`)**, desktop `1280×920`, dan mobile `412×915` (`0` console error, `0` page error, `0` horizontal overflow).
- Sinkronkan `Code.gs` → `BACKEND_CODE_GS.md` dan `Index.html` → `FRONTEND_INDEX_HTML.md` secara lossless (verifikasi round-trip identik).
