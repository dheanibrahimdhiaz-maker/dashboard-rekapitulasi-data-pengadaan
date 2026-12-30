# Dashboard Rekapitulasi Data Pengadaan — BPTD Wilayah 2 Kalimantan Tengah

Web app **Google Apps Script** terintegrasi **Google Sheets** dan **Google Drive** untuk memantau pagu, nilai kontrak, realisasi SP2D akumulatif, progres fisik/Kurva S, kelengkapan berkas 3 fase, dan portal informasi publik non-sensitif.

> **Versi Saat Ini:** Backend [`Code.gs`](./Code.gs) **v6.5** · Frontend [`Index.html`](./Index.html) **v8.3**

---

## Fitur Utama

- **Dual-Role RBAC Aman:**
  - **`abdi_ppk` (Pengelola PPK):** 5 tab lengkap (`Ringkasan`, `Rekap Paket`, `Berkas Penyedia`, `Progres Pekerjaan`, `Riwayat Aktivitas`), unggah & arsip berkas otomatis ke Google Drive, SP2D akumulatif read-only dari rincian DP/Termin, verifikasi 2 langkah untuk Hapus & Simpan.
  - **`BPTD_2_KALTENG` (Portal Publik / Lihat Saja):** 3 tab futuristik (`Ringkasan`, `Daftar Paket Pengadaan`, `Berkas & Progres Kemajuan`) dengan 3 kartu neon teratas klik popover dan popover detail geser & gulir. Menampilkan **Pagu & Nilai Kontrak** serta memblokir ketat **Nama Penyedia, HPS, SP2D, No./Tgl. Kontrak, Catatan, Audit Log, dan URL Drive** sejak dari server (`getViewerData()`).
- **Heritage Batik Dayak × Sci-Fi Neon:**
  - Sidebar berlatar ornamen Batik Dayak & lambang Hubdat (bisa dilipat → berubah menjadi **Floating Bottom Toolbar** di desktop).
  - Header penuh memanjang berlatar **Perisai Talawang & Batik Dayak** dilengkapi **Logo Isen Mulang** transparan.
  - Kartu putih berlatar Batik Dayak halus dengan keterbacaan tinggi, plus 6 kartu KPI neon menyala pada PPK & 3 kartu neon klikable pada Viewer.
  - **Diagram Donut Sci-Fi Berpendar Cahaya** (`212px` PPK & `196px` Viewer) + bar **Realisasi Fisik** & **Realisasi Keuangan / SP2D** + sinkronisasi otomatis filter **Nama Paket → Penyedia**.
- **Proteksi Data & Anti-Blank Google Apps Script:**
  - Tombol **Hapus Paket** dipusatkan **hanya di Tab Rekap Paket**.
  - **Proteksi Perubahan Belum Disimpan (Opsi 2):** popup peringatan daftar perubahan + pilihan *Kembali & Lanjutkan Edit* atau *Batalkan Perubahan & Pindah* (rollback otomatis).
  - Gerbang login bebas `<form>` submit native, pemisahan skrip inti (`#appCoreScript`) & aset gambar WebP (`#appMediaScript`, array `.join('')`), dan indikator **`Google Spreadsheet · Siap`**.

---

## Struktur Berkas Repository

| Berkas | Keterangan |
| :--- | :--- |
| [`Code.gs`](./Code.gs) | Backend Google Apps Script **v6.5** (Sheets, Drive, WIB `Asia/Jakarta`, RBAC) |
| [`Index.html`](./Index.html) | Frontend SPA lengkap **v8.3** (siap salin ke editor Apps Script) |
| [`BACKEND_CODE_GS.md`](./BACKEND_CODE_GS.md) | Dokumentasi & blok kode siap salin `Code.gs` |
| [`FRONTEND_INDEX_HTML.md`](./FRONTEND_INDEX_HTML.md) | Dokumentasi & blok kode siap salin `Index.html` |
| [`PLAN.md`](./PLAN.md) | Peta jalan arsitektur, deployment & migrasi akun |
| [`SPEC.md`](./SPEC.md) | Spesifikasi fungsional, skema Sheets, Drive, RBAC & kontrak API |
| [`DESIGN.md`](./DESIGN.md) | Sistem desain Heritage Batik Dayak × Sci-Fi Neon |
| [`skills/dashboard-rekapitulasi-data-pengadaan/SKILL.md`](./skills/dashboard-rekapitulasi-data-pengadaan/SKILL.md) | Skill reusable untuk memelihara/mengembangkan dashboard ini |

---

## Cara Pasang Cepat di Google Apps Script

1. Buka Google Spreadsheet target (`rekapitulasidatappk@gmail.com`) → **Ekstensi → Apps Script**.
2. Salin [`Code.gs`](./Code.gs) ke file `Code.gs`.
3. Buat file HTML bernama `Index`, salin seluruh [`Index.html`](./Index.html) (pastikan diakhiri `</html>`).
4. Tambahkan Script Property **`PPK_PASSWORD`** di **Setelan Proyek → Properti Skrip** *(wajib untuk produksi — menggantikan fallback default di kode)*.
5. Jalankan `getSessionInfo` **1×** untuk otorisasi Google Sheets & Drive.
6. Klik **Deploy → Deployment Baru** (Web App): **Jalankan sebagai** `Saya`, **Yang memiliki akses** `Siapa saja`.

> **Catatan Keamanan:** Jangan pernah menaruh password produksi secara plaintext di repository publik. Selalu atur `PPK_PASSWORD` melalui **Script Properties** di editor Google Apps Script.
