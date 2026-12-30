# PLAN.md — Rencana Arsitektur & Implementasi Dashboard Rekapitulasi Data Pengadaan

> **Instansi:** BPTD Wilayah 2 Kalimantan Tengah (Ditjen Perhubungan Darat — Kemenhub RI)
> **Arsitektur:** Google Apps Script (`Code.gs` v6.5) + Single-Page HTML (`Index.html` v8.3) + Google Sheets (`Asia/Jakarta` WIB) + Google Drive
> **Akun Pemilik Target:** `rekapitulasidatappk@gmail.com`

---

## 1. Tujuan & Ruang Lingkup Proyek

Membangun dashboard rekapitulasi dan monitoring pengadaan pemerintah yang:
- Terintegrasi langsung dengan **Google Spreadsheet** dan **Google Drive** milik akun pemilik baru (`rekapitulasidatappk@gmail.com`).
- Menerapkan pemisahan hak akses (**RBAC**) ketat antara **Pengelola PPK (`abdi_ppk`)** dan **Portal Publik / Lihat Saja (`BPTD_2_KALTENG`)**.
- Menyajikan antarmuka modern **Heritage Batik Dayak × Sci-Fi Neon** yang responsif (desktop, tablet, dan mobile `412px`), cepat, bebas kata `"AI"`, dan aman dari error khas iframe Google Apps Script (`HtmlService`).

---

## 2. Peta Jalan & Status Milestone

| Fase | Ruang Lingkup Utama | Status |
| :--- | :--- | :---: |
| **Fase 1 — Pondasi Data & Backend** | Skema 3 sheet (`Rekap Paket`, `Dokumen Paket`, `Log Audit`), helper timezone WIB (`Asia/Jakarta`), koneksi hybrid standalone/container-bound, struktur folder Drive otomatis + arsip `file trash`. | ✅ Selesai |
| **Fase 2 — RBAC & Keamanan Server** | Autentikasi token `CacheService` 6 jam (`abdi_ppk` via Script Property `PPK_PASSWORD` + `BPTD_2_KALTENG` tanpa password), allowlist ketat `getViewerData()`. | ✅ Selesai |
| **Fase 3 — 5 Tab PPK & Workflow Draf** | Pemisahan Tab `Ringkasan`, `Rekap Paket`, `Berkas Penyedia`, `Progres Pekerjaan`, `Riwayat Aktivitas`; mode Kartu & Tabel; verifikasi 2 langkah untuk Hapus & Simpan; `SP2D` akumulatif read-only dari rincian DP/Termin; penghapusan paket dipusatkan hanya di Tab Rekap Paket. | ✅ Selesai |
| **Fase 4 — Viewer 3 Tab & Popover Geser** | Portal `BPTD_2_KALTENG` 3 tab (`Ringkasan`, `Daftar Paket Pengadaan`, `Berkas & Progres Kemajuan`), 3 kartu neon teratas dapat diklik, popover detail geser & gulir, tampilkan Pagu & Nilai Kontrak namun blokir ketat Nama Penyedia, HPS, SP2D, dan URL Drive. | ✅ Selesai |
| **Fase 5 — Heritage Batik Dayak × Sci-Fi Neon** | Sidebar lipat → Floating Bottom Toolbar desktop, Gambar 1 (sidebar), Gambar 2 (banner top dashboard penuh + Logo Isen Mulang transparan), Gambar 3 (latar halus kartu putih), diagram Donut Sci-Fi berpendar (`212px` PPK & `196px` Viewer), bar `Realisasi Keuangan / SP2D`, sinkronisasi otomatis filter Paket → Penyedia. | ✅ Selesai |
| **Fase 6 — Hardening Anti-Blank GAS & Audit** | Proteksi perubahan belum disimpan (**Opsi 2** popup 2 tombol + rollback), penggantian `<form>` login menjadi `<div role="form">` + `type="button"`, pemisahan `#appCoreScript` & `#appMediaScript` (array `.join('')`, AST depth 1), penghapusan komentar HTML dalam `<script>`, fallback `Index`/`index` pada `doGet()`, audit Chrome E2E desktop/iframe/mobile (`0` console/page error). | ✅ Selesai |

---

## 3. Konfigurasi Sumber Daya Target

| Sumber Daya | Nilai Konfigurasi |
| :--- | :--- |
| Akun Pemilik Google | `rekapitulasidatappk@gmail.com` |
| Spreadsheet ID | `1iWjt1k9ArD1hHy8f7W8H6f3hJ7u4TfZGZs0B-OjE5rg` |
| Folder Arsip Google Drive ID | `1Ibjyy0trMvjsorahxcfETNPUoCD_rnrS` |
| Script Property Wajib (Produksi) | `PPK_PASSWORD` (override password default), opsional `SPREADSHEET_ID`, `ROOT_ARCHIVE_FOLDER_ID` |
| Zona Waktu | `Asia/Jakarta` (WIB) |

---

## 4. Rencana Deployment ke Google Apps Script

1. Buka Google Spreadsheet target di akun `rekapitulasidatappk@gmail.com` → **Ekstensi → Apps Script**.
2. Salin isi [`Code.gs`](./Code.gs) ke file `Code.gs`.
3. Tambahkan file HTML bernama `Index` (huruf besar `I`), salin seluruh isi [`Index.html`](./Index.html) dan pastikan baris terakhir adalah `</html>`.
4. Di **Setelan Proyek → Properti Skrip**, tambahkan `PPK_PASSWORD` dengan password PPK produksi Anda.
5. Jalankan fungsi `getSessionInfo` **1×** di editor Apps Script untuk menyetujui izin Google Sheets & Google Drive.
6. Klik **Deploy → Deployment Baru (atau Kelola Deployment → Versi Baru)**:
   - **Jenis:** Aplikasi web (*Web app*)
   - **Jalankan sebagai (*Execute as*):** `Saya (rekapitulasidatappk@gmail.com)`
   - **Yang memiliki akses (*Who has access*):** `Siapa saja` (direkomendasikan agar tidak bentrok multi-akun Gmail di browser).
7. Uji link Web App di tab Incognito; pastikan lencana hijau menampilkan **`Google Spreadsheet · Siap`**.

---

## 5. Rencana Migrasi Akun di Masa Depan

Jika kelak ingin memindahkan seluruh arsip ke akun Google Drive lain:
1. Bagikan Spreadsheet & Folder Arsip lama ke akun baru, lalu salin/transfer kepemilikan.
2. Perbarui `SPREADSHEET_ID` dan `ROOT_ARCHIVE_FOLDER_ID` melalui **Setelan Proyek → Properti Skrip** (tanpa perlu menulis ulang kode utama).
3. Jalankan `getSessionInfo` 1× di akun baru dan terbitkan **Versi baru** pada deployment yang ada.

---

## 6. Standar Alur Revisi Selanjutnya

- **Ringkas Dulu, Eksekusi Kemudian:** Pada setiap permintaan revisi baru, rangkum perubahan + berikan masukan/rekomendasi UX/keamanan/data terlebih dahulu sebelum mengubah kode.
- **Audit Wajib Sebelum Rilis:** Selalu verifikasi `node --check` pada `Code.gs` & kedua `<script>` di `Index.html`, bebas komentar `<!--` di dalam `<script>`, uji E2E iframe sandbox + desktop `1280×920` + mobile `412×915`, serta sinkronisasi lossless ke [`BACKEND_CODE_GS.md`](./BACKEND_CODE_GS.md) dan [`FRONTEND_INDEX_HTML.md`](./FRONTEND_INDEX_HTML.md).
