# SPEC.md — Spesifikasi Fungsional & Teknis

> **Proyek:** Dashboard Rekapitulasi Data Pengadaan — BPTD Wilayah 2 Kalimantan Tengah
> **Versi Backend:** `Code.gs v6.5` · **Versi Frontend:** `Index.html v8.3`

---

## 1. Spesifikasi Hak Akses (RBAC)

| Aspek | `abdi_ppk` (Pengelola PPK) | `BPTD_2_KALTENG` (Viewer / Lihat Saja) |
| :--- | :--- | :--- |
| Autentikasi | Username + Password (diverifikasi di server lewat `PPK_PASSWORD`) | Tanpa password (akses informasi publik) |
| Sesi Server | Token acak `CacheService` TTL **6 jam** (`21.600` detik) | Endpoint read-only tanpa mutasi |
| Jumlah Tab | **5 Tab:** Ringkasan, Rekap Paket, Berkas Penyedia, Progres Pekerjaan, Riwayat Aktivitas | **3 Tab:** Ringkasan, Daftar Paket Pengadaan, Berkas & Progres Kemajuan |
| Tambah / Ubah / Unggah | ✅ Penuh (dengan verifikasi 2 langkah) | ❌ Tidak diizinkan |
| Hapus Paket Pengadaan | ✅ **Hanya di Tab Rekap Paket** (verifikasi 2 langkah + pindah berkas ke folder `file trash`) | ❌ Tidak diizinkan |
| Pagu & Nilai Kontrak | ✅ Tampil | ✅ Tampil |
| Nama Penyedia | ✅ Tampil | ❌ **Diblokir ketat di server & client** |
| HPS, SP2D, Rincian SP2D | ✅ Tampil | ❌ **Diblokir ketat di server & client** |
| No. Kontrak, Tgl. Kontrak, Catatan, Audit Log, URL Drive | ✅ Tampil | ❌ **Diblokir ketat di server & client** |

---

## 2. Skema Basis Data Google Sheets

### 2.1 Sheet `Rekap Paket` (24 Kolom)

`Kode Paket` · `Nama Paket` · `Jenis Pengadaan` · `Metode Pemilihan` · `Lokasi` · `Tahun Anggaran` · `Pagu Anggaran` · `Nilai HPS` · `Nilai Kontrak` · `Realisasi SP2D` · `Penyedia` · `No Kontrak` · `Tgl Kontrak` · `Relasi Pengawasan` · `Tahap` · `Tgl Mulai` · `Target Selesai` · `Progres Fisik` · `Rencana Kurva S` · `Catatan` · `Created By` · `Updated By` · `Updated At` · `Rincian SP2D`

- **Format Kode Paket:** `Jenis/Nama Pekerjaan/Tahun` (mis. `Fisik/Rehabilitasi Gedung Terminal Tipe A W.A. Gara Palangka Raya/2026`).
- **Aturan Realisasi SP2D:** Bersifat **akumulatif dan read-only**; dihitung otomatis dari penjumlahan `Rincian SP2D` (DP / Uang Muka, Termin 1, Termin 2, Termin 3 / Pelunasan, atau baris tambahan).
- **Hard-Gate Progres 100%:** Progres fisik `100%` ditolak simpan bila belum memiliki bukti `BAPHP` atau `BAST / PHO`.

### 2.2 Sheet `Dokumen Paket` (10 Kolom)

`Doc ID` · `Kode Paket` · `Doc Key` · `Fase` · `Nama Dokumen` · `Nama File` · `URL File` · `Drive File ID` · `Uploaded By` · `Uploaded At`

- Kotak checklist **dimulai tidak terceklist** dan otomatis terceklist **hanya jika** dokumen memiliki `Doc ID`, `URL File`, dan `Drive File ID` valid hasil unggah nyata (`isValidUploadedDocRow_`).

### 2.3 Sheet `Log Audit` (6 Kolom)

`Timestamp WIB` · `Operator` · `Aksi` · `Kode Paket` · `Ringkasan` · `Detail`

---

## 3. Struktur Folder Arsip Google Drive

Folder induk terkunci ke `DEFAULT_ROOT_ARCHIVE_FOLDER_ID` (`1Ibjyy0trMvjsorahxcfETNPUoCD_rnrS`):

```text
Arsip_BPTD_Kalteng/
├── [Kode_Paket] - [Nama_Paket]/
│   ├── 01_Pemilihan/
│   ├── 02_Pelaksanaan/
│   └── 03_Selesai/
└── file trash/
    └── (arsip otomatis saat paket atau dokumen dihapus)
```

---

## 4. Kontrak Endpoint Server (`Code.gs`)

| Fungsi | Hak Akses | Deskripsi |
| :--- | :--- | :--- |
| `doGet()` | Publik | Menyajikan `Index.html` (fallback `index.html`) dengan viewport responsif & `XFrameOptionsMode.ALLOWALL`. |
| `getSessionInfo()` | Editor/Tes | Cek konektivitas, email aktif, timezone WIB, status `PPK_PASSWORD`. |
| `loginOperator(username, password)` | Publik | Validasi whitelist & password (`.trim()`), buat token `CacheService`. |
| `logoutSession(token)` | Publik | Menghapus token sesi dari `CacheService`. |
| `getViewerData()` | Publik | Strict allowlist non-sensitif (tanpa `penyedia`, `hps`, `sp2d`, `rincianSp2d`, `noKontrak`, `tglKontrak`, `catatan`, `auditLogs`, URL Drive). |
| `getAllData(token)` | PPK | Mengambil seluruh paket, dokumen terverifikasi, dan maks. 300 log audit terbaru. |
| `getAuditLogs(token)` | PPK | Mengambil riwayat audit terbaru. |
| `savePaketBaru(payload)` | PPK | Simpan paket pengadaan baru + log audit. |
| `updatePaketDetail(payload)` | PPK | Simpan pembaruan detail paket, rincian SP2D, dan jadwal. |
| `saveJadwalProgresBatch(payload)` | PPK | Simpan massal perubahan tahap, fisik, Kurva S, dan jadwal SPMK–Selesai. |
| `hapusPaket(payload)` | PPK | Hapus paket dari sheet & pindahkan arsip berkas ke folder `file trash`. |
| `uploadDokumenDrive(payload)` | PPK | Unggah file (maks. 15 MB) ke subfolder fase Drive & catat di `Dokumen Paket`. |
| `tambahLinkDokumenDrive(payload)` | PPK | Tautkan dokumen eksternal ke checklist paket. |
| `hapusDokumenDrive(payload)` | PPK | Hapus entri dokumen & pindahkan file Drive ke `file trash`. |

---

## 5. Spesifikasi Perilaku Frontend (`Index.html v8.3`)

1. **Tab Ringkasan PPK:**
   - Kartu utama **`#progressHeroCard`** paling atas berisi **Diagram Donut Sci-Fi (`212px`)**, **2 bar** (`Realisasi Fisik` vs Garis Target Kurva S, dan `Realisasi Keuangan / SP2D` + selisih `Fisik vs SP2D`), serta **filter Nama Pekerjaan ↔ Penyedia** (memilih paket otomatis menyesuaikan dropdown penyedia).
   - 6 kartu KPI neon menyala berbeda (tanpa simbol `$` pada kartu pagu).
2. **Tab Rekap Paket:**
   - Mode **Tabel Lengkap** & **Kartu**, filter multi-dimensi, tanpa tombol **Unggah**.
   - **Satu-satunya tab** yang memiliki tombol **Hapus Paket**.
3. **Tab Berkas Penyedia & Tab Progres Kemajuan Pekerjaan:**
   - Berdiri sendiri (keduanya mendukung mode **Kartu** & **Tabel**).
   - Tidak memiliki tombol **Hapus Paket**.
4. **Sidebar Lipat → Floating Bottom Toolbar Desktop:**
   - Saat tombol lipat pojok kanan atas sidebar diklik, sidebar tertutup penuh, workspace melebar 100%, dan muncul `#desktopFloatDock` di bawah dengan 5 tab + tombol **Sidebar**.
5. **Proteksi Perubahan Belum Disimpan (Opsi 2):**
   - Menahan perpindahan tab atau pembukaan detail paket lain bila masih ada perubahan belum disimpan (`batchDrafts`, `pendingDeletePakets`, `pendingDeleteDocs`, atau form detail/SP2D kotor).
   - Menampilkan `#unsavedGuardModal` berisi daftar rinci perubahan dengan 2 opsi: **Kembali & Lanjutkan Edit** atau **Batalkan Perubahan & Pindah** (rollback otomatis ke nilai semula).
6. **Semua Popover Geser & Gulir:**
   - Seluruh popover memiliki gagang geser (`.popover-drag-handle`, mouse/sentuh/keyboard), isi bergulir vertikal (`max-height: min(62vh, 430px)`), tombol tutup `×` kanan atas, dan penutupan lewat klik luar / `Esc`.
7. **Arsitektur Anti-Blank Google Apps Script:**
   - Gerbang login memakai `<div id="loginForm" role="form">` + `<button type="button">` (tanpa `<form>` submit native yang rawan mengosongkan iframe GAS).
   - Skrip dipisah menjadi **`#appCoreScript`** (tanpa data gambar) dan **`#appMediaScript`** (4 aset WebP pakai `[ ... ].join('')`, AST depth 1).
   - **0 komentar HTML (`<!-- -->`)** di dalam `<script>`.
   - Penangkap error global menampilkan kendala langsung di `#gateError`, dan lencana hijau menampilkan **`Google Spreadsheet · Siap`** saat skrip siap digunakan.
   - Ukuran total `Index.html`: **`~543 KB`** (`maxLine <= 510`).

---

## 6. Kriteria Lulus Audit (Acceptance Criteria)

- `node --check` lulus pada `Code.gs`, `#appCoreScript`, dan `#appMediaScript`.
- `0` duplikat ID DOM, `0` `window.confirm()`, `0` komentar `<!--` dalam `<script>`, `0` kata `"AI"` berdiri sendiri di teks antarmuka.
- Uji Chrome E2E pada iframe sandbox (`userHtmlFrame`) & mobile `412×915`: seluruh tombol login dapat diklik, login `abdi_ppk` & `BPTD_2_KALTENG` sukses, `0` overflow horizontal, `0` console/page error.
- `getViewerData()` dan `#viewerShell` terverifikasi `0` kebocoran `penyedia` maupun `hps`.
