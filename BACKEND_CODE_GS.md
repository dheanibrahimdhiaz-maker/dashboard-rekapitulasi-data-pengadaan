# Backend Google Apps Script (`Code.gs` — v6.5)

> **BPTD WILAYAH 2 KALIMANTAN TENGAH** — Dashboard Rekap Pengadaan & Monitoring Progres
> - **Akun Pemilik Target:** `rekapitulasidatappk@gmail.com`
> - **Spreadsheet ID:** `1iWjt1k9ArD1hHy8f7W8H6f3hJ7u4TfZGZs0B-OjE5rg`
> - **Folder Arsip Google Drive:** `1Ibjyy0trMvjsorahxcfETNPUoCD_rnrS`
> - **Perbaikan v6.5:** `doGet()` otomatis mendukung nama file `Index.html` maupun `index.html`, `.trim()` otomatis pada `PPK_PASSWORD`, serta proteksi error `CacheService`.

Salin seluruh isi blok kode di bawah ini ke file `Code.gs` pada editor Google Apps Script:

```javascript
/**
 * ============================================================================
 * BACKEND GOOGLE APPS SCRIPT — DASHBOARD REKAP PROYEK PENGADAAN PEMERINTAH
 * BPTD WILAYAH 2 KALIMANTAN TENGAH (Perpres 16/2018 jo. 46/2025)
 * ============================================================================
 * Pasang file ini sebagai "Code.gs" bersama "Index.html" di Google Apps Script.
 *
 * PENGATURAN DEPLOY:
 *   1. Klik "Deploy" -> "New deployment" -> jenis "Web app"
 *   2. Execute as       : Me (Saya)
 *   3. Who has access   : Anyone with Google account / Only myself (sesuai kebijakan)
 *   4. Set Script Property "SPREADSHEET_ID" atau isi DEFAULT_SPREADSHEET_ID
 *      (jika standalone). Jika container-bound, otomatis membaca spreadsheet aktif.
 *   5. Jalankan getSessionInfo() 1x dari editor untuk menyetujui izin Sheets & Drive.
 *
 * INTEGRITAS DATA & WAKTU:
 *   - Zona waktu wajib WIB: Asia/Jakarta (anti bug tanggal -1 hari).
 *   - RBAC ketat:
 *       * abdi_ppk  (password di Script Property PPK_PASSWORD) -> Full Access (PPK)
 *       * BPTD_2_KALTENG  (tanpa password) -> Read-Only Viewer (3 tab non-sensitif; tanpa penyedia & HPS)
 *   - Helper getSpreadsheet_() mendukung standalone maupun container-bound.
 *   - Struktur folder Google Drive otomatis:
 *       Arsip_BPTD_Kalteng/
 *         [Kode_Paket] - [Nama_Paket]/
 *           01_Pemilihan/
 *           02_Pelaksanaan/
 *           03_Selesai/
 * ============================================================================
 */

const SHEET_PAKET   = 'Rekap Paket';
const SHEET_DOKUMEN = 'Dokumen Paket';
const SHEET_AUDIT   = 'Log Audit';

// ID Google Spreadsheet & Folder Arsip Drive target (akun pemilik baru: rekapitulasidatappk@gmail.com)
const DEFAULT_SPREADSHEET_ID = '1iWjt1k9ArD1hHy8f7W8H6f3hJ7u4TfZGZs0B-OjE5rg';
const ROOT_ARCHIVE_FOLDER_ID_PROP_KEY = 'ROOT_ARCHIVE_FOLDER_ID';
const DEFAULT_ROOT_ARCHIVE_FOLDER_ID = '1Ibjyy0trMvjsorahxcfETNPUoCD_rnrS';
const DEFAULT_TIMEZONE = 'Asia/Jakarta';
const ROOT_ARCHIVE_FOLDER_NAME = 'Arsip_BPTD_Kalteng';
const TRASH_ARCHIVE_FOLDER_NAME = 'file trash';
const MAX_UPLOAD_BYTES = 15 * 1024 * 1024; // 15 MB
const SESSION_TTL_SECONDS = 21600; // 6 jam

// Konfigurasi RBAC: simpan password produksi pada Project Settings -> Script Properties:
//   Key: PPK_PASSWORD
const PPK_PASSWORD_PROP_KEY = 'PPK_PASSWORD';
const DEFAULT_PPK_PASSWORD = 'berang2';

const WHITELIST_OPERATORS = {
  'abdi_ppk': { display: 'abdi_ppk', roleKey: 'ppk', role: 'Pejabat Pembuat Komitmen (PPK)' },
  'bptd_2_kalteng': { display: 'BPTD_2_KALTENG', roleKey: 'viewer', role: 'Akses Lihat Saja' }
};

const SUBFOLDER_MAP = {
  '01_Pemilihan': '01_Pemilihan',
  '02_Pelaksanaan': '02_Pelaksanaan',
  '03_Selesai': '03_Selesai'
};

const PAKET_HEADERS = [
  'Kode Paket',
  'Nama Paket',
  'Jenis Pengadaan',
  'Metode Pemilihan',
  'Lokasi',
  'Tahun Anggaran',
  'Pagu Anggaran',
  'Nilai HPS',
  'Nilai Kontrak',
  'Realisasi SP2D',
  'Penyedia',
  'No Kontrak',
  'Tgl Kontrak',
  'Relasi Pengawasan',
  'Tahap',
  'Tgl Mulai',
  'Target Selesai',
  'Progres Fisik',
  'Rencana Kurva S',
  'Catatan',
  'Created By',
  'Updated By',
  'Updated At',
  'Rincian SP2D'
];

const DOKUMEN_HEADERS = [
  'Doc ID',
  'Kode Paket',
  'Doc Key',
  'Fase',
  'Nama Dokumen',
  'Nama File',
  'URL File',
  'Drive File ID',
  'Uploaded By',
  'Uploaded At'
];

const AUDIT_HEADERS = [
  'Timestamp WIB',
  'Operator',
  'Aksi',
  'Kode Paket',
  'Ringkasan',
  'Detail'
];

function doGet() {
  let out;
  try {
    out = HtmlService.createHtmlOutputFromFile('Index');
  } catch (e) {
    out = HtmlService.createHtmlOutputFromFile('index');
  }
  return out
    .setTitle('BPTD WILAYAH 2 KALIMANTAN TENGAH — Dashboard Pengadaan')
    .addMetaTag(
      'viewport',
      'width=device-width, initial-scale=1, maximum-scale=1, viewport-fit=cover'
    )
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}

/* ==================== HELPER SPREADSHEET, WAKTU & VALIDASI ==================== */

function getSpreadsheet_() {
  let ss = null;
  try {
    ss = SpreadsheetApp.getActiveSpreadsheet();
  } catch (e) {
    ss = null;
  }
  if (ss) return ss;

  const propId = PropertiesService.getScriptProperties().getProperty('SPREADSHEET_ID');
  if (propId) {
    try {
      return SpreadsheetApp.openById(propId.trim());
    } catch (e) {
      // lanjut ke fallback berikutnya
    }
  }

  if (DEFAULT_SPREADSHEET_ID) {
    try {
      return SpreadsheetApp.openById(DEFAULT_SPREADSHEET_ID.trim());
    } catch (e) {
      // lanjut ke pencarian Drive
    }
  }

  const files = DriveApp.searchFiles(
    "mimeType = 'application/vnd.google-apps.spreadsheet' and trashed = false " +
    "and title contains 'BPTD'"
  );
  while (files.hasNext()) {
    const file = files.next();
    try {
      const candidate = SpreadsheetApp.openById(file.getId());
      if (candidate.getSheetByName(SHEET_PAKET)) {
        PropertiesService.getScriptProperties().setProperty('SPREADSHEET_ID', file.getId());
        return candidate;
      }
    } catch (e) {
      // lewati file yang tidak bisa dibuka
    }
  }

  throw new Error(
    'Spreadsheet BPTD tidak ditemukan. Set Script Property SPREADSHEET_ID atau ' +
    'isi DEFAULT_SPREADSHEET_ID pada Code.gs.'
  );
}

function getTz_(ss) {
  try {
    const tz = ss ? ss.getSpreadsheetTimeZone() : '';
    return tz || DEFAULT_TIMEZONE;
  } catch (e) {
    return DEFAULT_TIMEZONE;
  }
}

function safeEquals_(a, b) {
  const sa = String(a || '');
  const sb = String(b || '');
  if (sa.length !== sb.length) return false;
  let diff = 0;
  for (let i = 0; i < sa.length; i++) {
    diff |= sa.charCodeAt(i) ^ sb.charCodeAt(i);
  }
  return diff === 0;
}

function getExpectedPpkPassword_() {
  try {
    const val = PropertiesService.getScriptProperties().getProperty(PPK_PASSWORD_PROP_KEY);
    if (val && String(val).trim().length > 0) return String(val).trim();
  } catch (e) {
    // fallback ke konstanta default
  }
  return DEFAULT_PPK_PASSWORD;
}

function createSessionToken_(operatorKey) {
  const meta = WHITELIST_OPERATORS[operatorKey];
  const token = Utilities.getUuid().replace(/-/g, '') + '-' + new Date().getTime();
  try {
    CacheService.getScriptCache().put(
      'sess_' + token,
      JSON.stringify({ operator: meta.display, roleKey: meta.roleKey, createdAt: new Date().getTime() }),
      SESSION_TTL_SECONDS
    );
  } catch (e) {
    throw new Error('Gagal membuat sesi server (CacheService). Jalankan ulang otorisasi di editor Apps Script.');
  }
  return token;
}

function assertPpkToken_(token) {
  const t = String(token || '').trim();
  if (!t) {
    throw new Error('Sesi tidak ditemukan. Silakan login ulang sebagai abdi_ppk.');
  }
  const raw = CacheService.getScriptCache().get('sess_' + t);
  if (!raw) {
    throw new Error('Sesi kedaluwarsa atau tidak valid. Silakan login ulang sebagai abdi_ppk.');
  }
  const sess = JSON.parse(raw);
  if (!sess || sess.roleKey !== 'ppk') {
    throw new Error('Akses ditolak. Fitur ini khusus akun PPK (abdi_ppk).');
  }
  return sess.operator;
}

function assertOperator_(username) {
  const clean = String(username || '').trim().toLowerCase();
  if (!Object.prototype.hasOwnProperty.call(WHITELIST_OPERATORS, clean)) {
    throw new Error(
      'Akses ditolak. Gunakan username "abdi_ppk" (dengan password) atau "BPTD_2_KALTENG" (baca saja).'
    );
  }
  return clean;
}

function safeText_(val) {
  if (val === null || val === undefined) return '';
  return String(val).trim();
}

function toNum_(val) {
  if (typeof val === 'number') return isFinite(val) ? val : 0;
  const s = String(val || '').replace(/[^\d,-]/g, '').replace(',', '.');
  const n = Number(s);
  return isFinite(n) ? n : 0;
}

function parseDateInput_(str, tz) {
  const s = safeText_(str);
  if (!s) return '';
  if (/^\d{4}-\d{2}-\d{2}$/.test(s)) {
    return Utilities.parseDate(s + ' 12:00:00', tz || DEFAULT_TIMEZONE, 'yyyy-MM-dd HH:mm:ss');
  }
  const d = new Date(s);
  if (isNaN(d.getTime())) return '';
  const iso = Utilities.formatDate(d, tz || DEFAULT_TIMEZONE, 'yyyy-MM-dd');
  return Utilities.parseDate(iso + ' 12:00:00', tz || DEFAULT_TIMEZONE, 'yyyy-MM-dd HH:mm:ss');
}

function fmtDate_(val, tz) {
  if (!val) return '';
  if (Object.prototype.toString.call(val) === '[object Date]' && !isNaN(val.getTime())) {
    return Utilities.formatDate(val, tz || DEFAULT_TIMEZONE, 'yyyy-MM-dd');
  }
  const s = safeText_(val);
  if (/^\d{4}-\d{2}-\d{2}$/.test(s)) return s;
  const parsed = new Date(s);
  if (!isNaN(parsed.getTime())) {
    return Utilities.formatDate(parsed, tz || DEFAULT_TIMEZONE, 'yyyy-MM-dd');
  }
  return '';
}

function fmtDateTime_(val, tz) {
  if (!val) return '';
  const d = (Object.prototype.toString.call(val) === '[object Date]')
    ? val
    : new Date(val);
  if (isNaN(d.getTime())) return safeText_(val);
  return Utilities.formatDate(d, tz || DEFAULT_TIMEZONE, 'yyyy-MM-dd HH:mm:ss');
}

function sanitizeFileSegment_(str, maxLen) {
  const cleaned = safeText_(str)
    .replace(/[\\/:*?"<>|]+/g, ' ')
    .replace(/\s+/g, ' ')
    .trim();
  const limit = maxLen || 60;
  return cleaned.length > limit ? cleaned.substring(0, limit).trim() : (cleaned || 'Tanpa_Nama');
}

function sanitizeFileNamePreserveExt_(fileName, fallbackBase) {
  const raw = safeText_(fileName);
  const dotIdx = raw.lastIndexOf('.');
  let base = raw;
  let ext = '';
  if (dotIdx > 0 && dotIdx < raw.length - 1 && (raw.length - dotIdx) <= 8) {
    base = raw.substring(0, dotIdx);
    ext = raw.substring(dotIdx).replace(/[^a-zA-Z0-9.]/g, '').toLowerCase();
  }
  const cleanBase = sanitizeFileSegment_(base || fallbackBase || 'Dokumen', 72);
  return cleanBase + (ext || '');
}

function normalizeKodeKey_(kode) {
  return safeText_(kode)
    .replace(/[\u2012\u2013\u2014\u2015]/g, '-')
    .replace(/\s+/g, ' ')
    .toUpperCase();
}

function ensureSheetWithHeaders_(ss, sheetName, headers, headerBg) {
  let ws = ss.getSheetByName(sheetName);
  if (!ws) {
    ws = ss.insertSheet(sheetName);
    ws.getRange(1, 1, 1, headers.length).setValues([headers]);
    const hdr = ws.getRange(1, 1, 1, headers.length);
    hdr.setBackground(headerBg || '#0F294A');
    hdr.setFontColor('#FFFFFF');
    hdr.setFontWeight('bold');
    ws.setFrozenRows(1);
    return ws;
  }
  if (ws.getLastRow() === 0) {
    ws.getRange(1, 1, 1, headers.length).setValues([headers]);
    const hdr = ws.getRange(1, 1, 1, headers.length);
    hdr.setBackground(headerBg || '#0F294A');
    hdr.setFontColor('#FFFFFF');
    hdr.setFontWeight('bold');
    ws.setFrozenRows(1);
    return ws;
  }
  const lastCol = ws.getLastColumn();
  if (lastCol < headers.length) {
    const missing = headers.slice(lastCol);
    const rng = ws.getRange(1, lastCol + 1, 1, missing.length);
    rng.setValues([missing]);
    rng.setBackground(headerBg || '#0F294A');
    rng.setFontColor('#FFFFFF');
    rng.setFontWeight('bold');
  }
  return ws;
}

function appendAudit_(ss, tz, operator, aksi, kode, ringkasan, detail) {
  const ws = ensureSheetWithHeaders_(ss, SHEET_AUDIT, AUDIT_HEADERS, '#0F294A');
  const nowStr = Utilities.formatDate(new Date(), tz || DEFAULT_TIMEZONE, 'yyyy-MM-dd HH:mm:ss');
  const nextRow = ws.getLastRow() + 1;
  ws.getRange(nextRow, 1, 1, AUDIT_HEADERS.length).setValues([[
    nowStr,
    operator || 'abdi_ppk',
    aksi || 'Ubah',
    safeText_(kode),
    safeText_(ringkasan),
    safeText_(detail)
  ]]);
}

/* ==================== SESI & PENGAMBILAN DATA ==================== */

function getSessionInfo() {
  let email = '';
  try {
    email = Session.getActiveUser().getEmail() || '';
  } catch (e) {
    email = '';
  }
  return {
    ok: true,
    email: email,
    timezone: DEFAULT_TIMEZONE,
    hasPpkPasswordProp: Boolean(
      PropertiesService.getScriptProperties().getProperty(PPK_PASSWORD_PROP_KEY)
    ),
    serverTime: Utilities.formatDate(new Date(), DEFAULT_TIMEZONE, 'yyyy-MM-dd HH:mm:ss')
  };
}

function loginOperator(username, password) {
  const rawUser = safeText_(username);
  const key = rawUser.toLowerCase();
  let ss = null;
  let tz = DEFAULT_TIMEZONE;
  try {
    ss = getSpreadsheet_();
    tz = getTz_(ss);
  } catch (e) {
    ss = null;
  }

  if (!Object.prototype.hasOwnProperty.call(WHITELIST_OPERATORS, key)) {
    if (ss) {
      try {
        appendAudit_(ss, tz, rawUser || '(kosong)', 'Login', '', 'Login ditolak (username tidak dikenal)', 'Username: ' + rawUser);
      } catch (e) { /* abaikan */ }
    }
    throw new Error('Username tidak terdaftar. Gunakan abdi_ppk (dengan password) atau BPTD_2_KALTENG (mode baca saja).');
  }

  const meta = WHITELIST_OPERATORS[key];
  if (meta.roleKey === 'ppk') {
    const expected = getExpectedPpkPassword_();
    if (!safeEquals_(String(password || ''), expected)) {
      if (ss) {
        try {
          appendAudit_(ss, tz, meta.display, 'Login', '', 'Login PPK gagal (password salah)', 'Percobaan login ditolak oleh server');
        } catch (e) { /* abaikan */ }
      }
      throw new Error('Password untuk abdi_ppk salah atau kosong.');
    }
  }

  const token = createSessionToken_(key);
  if (ss) {
    try {
      appendAudit_(
        ss,
        tz,
        meta.display,
        'Login',
        '',
        'Login berhasil (' + (meta.roleKey === 'ppk' ? 'Full Access PPK' : 'Read-Only Viewer') + ')',
        'Autentikasi server terverifikasi'
      );
      SpreadsheetApp.flush();
    } catch (e) { /* abaikan */ }
  }

  return {
    ok: true,
    operator: meta.display,
    roleKey: meta.roleKey,
    role: meta.role,
    token: token,
    verifiedAt: Utilities.formatDate(new Date(), DEFAULT_TIMEZONE, 'yyyy-MM-dd HH:mm:ss')
  };
}

function logoutSession(token) {
  const t = String(token || '').trim();
  if (t) {
    CacheService.getScriptCache().remove('sess_' + t);
  }
  return { ok: true };
}

/**
 * Endpoint Read-Only untuk Viewer (BPTD_2_KALTENG).
 * Strict Allowlist non-sensitif: Kode, Nama, Jenis, Metode, Lokasi, Tahun,
 * Pagu, Nilai Kontrak, Tahap, Jadwal (Mulai–Selesai), Progres Fisik/Kurva S,
 * serta status kelengkapan berkas (tanpa tautan file Drive).
 * DILARANG keras mengirim: penyedia, hps, sp2d, rincianSp2d, noKontrak,
 * tglKontrak, catatan internal, auditLogs, maupun URL file Drive.
 */
function getViewerData() {
  const ss = getSpreadsheet_();
  const tz = getTz_(ss);
  const wsPaket = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');
  const wsDok   = ensureSheetWithHeaders_(ss, SHEET_DOKUMEN, DOKUMEN_HEADERS, '#0F294A');
  const lastRow = wsPaket.getLastRow();
  const items = [];
  const byKode = {};
  if (lastRow >= 2) {
    const rows = wsPaket.getRange(2, 1, lastRow - 1, PAKET_HEADERS.length).getValues();
    for (let i = 0; i < rows.length; i++) {
      const r = rows[i];
      const kode = safeText_(r[0]);
      const nama = safeText_(r[1]);
      if (!nama) continue;
      const obj = {
        kode: kode,
        nama: nama,
        jenis: safeText_(r[2]) || 'Fisik / Konstruksi',
        metode: safeText_(r[3]) || 'Tender / Seleksi',
        lokasi: safeText_(r[4]),
        tahun: toNum_(r[5]) || new Date().getFullYear(),
        pagu: toNum_(r[6]),
        kontrak: toNum_(r[8]),
        tahap: safeText_(r[14]) || 'Persiapan',
        mulai: fmtDate_(r[15], tz),
        selesai: fmtDate_(r[16], tz),
        progresFisik: Math.max(0, Math.min(100, toNum_(r[17]))),
        rencanaKurvaS: Math.max(0, Math.min(100, toNum_(r[18]))),
        updatedAt: fmtDateTime_(r[22], tz),
        docStatus: {}
      };
      items.push(obj);
      if (kode) byKode[normalizeKodeKey_(kode)] = obj;
    }
  }

  const dokLastRow = wsDok.getLastRow();
  if (dokLastRow >= 2) {
    const drows = wsDok.getRange(2, 1, dokLastRow - 1, DOKUMEN_HEADERS.length).getValues();
    for (let i = 0; i < drows.length; i++) {
      const d = drows[i];
      const docId   = safeText_(d[0]);
      const kode    = safeText_(d[1]);
      const key     = safeText_(d[2]);
      const url     = safeText_(d[6]);
      const driveId = safeText_(d[7]);
      const target  = byKode[normalizeKodeKey_(kode)];
      if (!docId || !kode || !key || !target) continue;
      if (!isValidUploadedDocRow_(docId, url, driveId)) continue;
      target.docStatus[key] = {
        fase: safeText_(d[3]),
        label: safeText_(d[4]),
        uploadedAt: fmtDateTime_(d[9], tz)
      };
    }
  }

  return {
    ok: true,
    timezone: tz,
    items: items,
    syncedAt: Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd HH:mm:ss')
  };
}

function getAuditLogs(token) {
  assertPpkToken_(token);
  const ss = getSpreadsheet_();
  const tz = getTz_(ss);
  const wsAudit = ensureSheetWithHeaders_(ss, SHEET_AUDIT, AUDIT_HEADERS, '#0F294A');
  const auditLogs = [];
  const auditLastRow = wsAudit.getLastRow();
  if (auditLastRow >= 2) {
    const startRow = Math.max(2, auditLastRow - 299);
    const count = auditLastRow - startRow + 1;
    const arows = wsAudit.getRange(startRow, 1, count, AUDIT_HEADERS.length).getValues();
    for (let i = arows.length - 1; i >= 0; i--) {
      const a = arows[i];
      if (!safeText_(a[0]) && !safeText_(a[4])) continue;
      auditLogs.push({
        ts: fmtDateTime_(a[0], tz),
        operator: safeText_(a[1]),
        aksi: safeText_(a[2]),
        kode: safeText_(a[3]),
        ringkasan: safeText_(a[4]),
        detail: safeText_(a[5])
      });
    }
  }
  return { ok: true, auditLogs: auditLogs };
}

function parseSp2dBreakdown_(raw, fallbackTotal) {
  let list = [];
  if (Array.isArray(raw)) {
    list = raw;
  } else {
    const s = safeText_(raw);
    if (s) {
      try {
        const parsed = JSON.parse(s);
        if (Array.isArray(parsed)) list = parsed;
      } catch (e) {
        list = [];
      }
    }
  }
  const clean = normalizeSp2dList_(list);
  if (clean.length === 0 && toNum_(fallbackTotal) > 0) {
    return [{ label: 'SP2D 1', tanggal: '', nomor: '', nominal: toNum_(fallbackTotal) }];
  }
  return clean;
}

function normalizeSp2dList_(rawList) {
  if (!Array.isArray(rawList)) return [];
  const out = [];
  for (let i = 0; i < rawList.length; i++) {
    const it = rawList[i] || {};
    const label = safeText_(it.label) || ('Termin ' + (i + 1));
    const tanggal = safeText_(it.tanggal);
    const nomor = safeText_(it.nomor);
    const nominal = Math.max(0, toNum_(it.nominal));
    if (!nominal && !tanggal && !nomor && rawList.length > 4) continue;
    out.push({ label: label, tanggal: tanggal, nomor: nomor, nominal: nominal });
  }
  return out;
}

function calcSp2dTotal_(list, fallbackVal) {
  if (Array.isArray(list) && list.length > 0) {
    let sum = 0;
    for (let i = 0; i < list.length; i++) {
      sum += Math.max(0, toNum_(list[i] && list[i].nominal));
    }
    return sum;
  }
  return Math.max(0, toNum_(fallbackVal));
}

function getAllData(token) {
  assertPpkToken_(token);
  const ss = getSpreadsheet_();
  const tz = getTz_(ss);

  const wsPaket = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');
  const wsDok   = ensureSheetWithHeaders_(ss, SHEET_DOKUMEN, DOKUMEN_HEADERS, '#0F294A');
  const wsAudit = ensureSheetWithHeaders_(ss, SHEET_AUDIT, AUDIT_HEADERS, '#0F294A');

  const paketLastRow = wsPaket.getLastRow();
  const projects = [];
  if (paketLastRow >= 2) {
    const rows = wsPaket.getRange(2, 1, paketLastRow - 1, PAKET_HEADERS.length).getValues();
    for (let i = 0; i < rows.length; i++) {
      const r = rows[i];
      const kode = safeText_(r[0]);
      if (!kode) continue;
      const rawSp2dNum = toNum_(r[9]);
      const rincianSp2d = parseSp2dBreakdown_(r[23], rawSp2dNum);
      const sp2dTotal = rincianSp2d.length > 0 ? calcSp2dTotal_(rincianSp2d, rawSp2dNum) : rawSp2dNum;
      projects.push({
        kode: kode,
        nama: safeText_(r[1]),
        jenis: safeText_(r[2]) || 'Fisik / Konstruksi',
        metode: safeText_(r[3]) || 'Tender / Seleksi',
        lokasi: safeText_(r[4]),
        tahun: toNum_(r[5]) || new Date().getFullYear(),
        pagu: toNum_(r[6]),
        hps: toNum_(r[7]),
        kontrak: toNum_(r[8]),
        sp2d: sp2dTotal,
        rincianSp2d: rincianSp2d,
        penyedia: safeText_(r[10]),
        noKontrak: safeText_(r[11]),
        tglKontrak: fmtDate_(r[12], tz),
        relasiPengawasan: safeText_(r[13]),
        tahap: safeText_(r[14]) || 'Persiapan',
        tglMulai: fmtDate_(r[15], tz),
        targetSelesai: fmtDate_(r[16], tz),
        progresFisik: Math.max(0, Math.min(100, toNum_(r[17]))),
        rencanaKurvaS: Math.max(0, Math.min(100, toNum_(r[18]))),
        catatan: safeText_(r[19]),
        createdBy: safeText_(r[20]),
        updatedBy: safeText_(r[21]),
        updatedAt: fmtDateTime_(r[22], tz),
        docs: {}
      });
    }
  }

  const byKode = {};
  for (let i = 0; i < projects.length; i++) {
    byKode[normalizeKodeKey_(projects[i].kode)] = projects[i];
  }

  const dokLastRow = wsDok.getLastRow();
  if (dokLastRow >= 2) {
    const drows = wsDok.getRange(2, 1, dokLastRow - 1, DOKUMEN_HEADERS.length).getValues();
    for (let i = 0; i < drows.length; i++) {
      const d = drows[i];
      const docId = safeText_(d[0]);
      const kode  = safeText_(d[1]);
      const key   = safeText_(d[2]);
      const url   = safeText_(d[6]);
      const driveId = safeText_(d[7]);
      const targetProj = byKode[normalizeKodeKey_(kode)];
      if (!docId || !kode || !key || !targetProj) continue;
      // Kotak ceklist hanya dianggap terceklist jika berkas nyata sudah terunggah ke Drive (Drive File ID valid)
      if (!isValidUploadedDocRow_(docId, url, driveId)) continue;
      targetProj.docs[key] = {
        id: docId,
        fase: safeText_(d[3]),
        label: safeText_(d[4]),
        fileName: safeText_(d[5]),
        url: url,
        driveFileId: driveId,
        uploadedBy: safeText_(d[8]),
        uploadedAt: fmtDateTime_(d[9], tz)
      };
    }
  }

  const auditLogs = [];
  const auditLastRow = wsAudit.getLastRow();
  if (auditLastRow >= 2) {
    const startRow = Math.max(2, auditLastRow - 299);
    const count = auditLastRow - startRow + 1;
    const arows = wsAudit.getRange(startRow, 1, count, AUDIT_HEADERS.length).getValues();
    for (let i = arows.length - 1; i >= 0; i--) {
      const a = arows[i];
      if (!safeText_(a[0]) && !safeText_(a[4])) continue;
      auditLogs.push({
        ts: fmtDateTime_(a[0], tz),
        operator: safeText_(a[1]),
        aksi: safeText_(a[2]),
        kode: safeText_(a[3]),
        ringkasan: safeText_(a[4]),
        detail: safeText_(a[5])
      });
    }
  }

  return {
    ok: true,
    timezone: tz,
    spreadsheetName: ss.getName(),
    projects: projects,
    auditLogs: auditLogs,
    syncedAt: Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd HH:mm:ss')
  };
}

function isValidUploadedDocRow_(docId, url, driveFileId) {
  const idStr = safeText_(docId).toUpperCase();
  const urlStr = safeText_(url);
  const driveStr = safeText_(driveFileId);
  if (!driveStr) return false;
  if (idStr.indexOf('CHK-') === 0 || idStr.indexOf('SIM-') === 0 || idStr.indexOf('LOC-') === 0) return false;
  if (urlStr.indexOf('demo-bptd-kalteng') !== -1) return false;
  return true;
}

/* ==================== CRUD PAKET ==================== */

function findPaketRow_(ws, kode) {
  const target = normalizeKodeKey_(kode);
  if (!target) return -1;
  const lastRow = ws.getLastRow();
  if (lastRow < 2) return -1;
  const colA = ws.getRange(2, 1, lastRow - 1, 1).getValues();
  for (let i = 0; i < colA.length; i++) {
    if (normalizeKodeKey_(colA[i][0]) === target) {
      return i + 2;
    }
  }
  return -1;
}

function savePaketBaru(payload) {
  const lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    const op = assertPpkToken_(payload && payload.token);
    const ss = getSpreadsheet_();
    const tz = getTz_(ss);
    const ws = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');

    const kode = safeText_(payload.kode);
    const nama = safeText_(payload.nama);
    if (!kode || !nama) {
      throw new Error('Kode Paket dan Nama Paket wajib diisi.');
    }
    if (findPaketRow_(ws, kode) !== -1) {
      throw new Error('Kode Paket "' + kode + '" sudah ada. Gunakan kode unik.');
    }

    const rincianSp2d = normalizeSp2dList_(payload.rincianSp2d || []);
    const sp2dTotal = calcSp2dTotal_(rincianSp2d, payload.sp2d);
    const nowStr = Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd HH:mm:ss');
    const rowValues = [
      kode,
      nama,
      safeText_(payload.jenis) || 'Fisik / Konstruksi',
      safeText_(payload.metode) || 'Tender / Seleksi',
      safeText_(payload.lokasi),
      toNum_(payload.tahun) || new Date().getFullYear(),
      toNum_(payload.pagu),
      toNum_(payload.hps),
      toNum_(payload.kontrak),
      sp2dTotal,
      safeText_(payload.penyedia),
      safeText_(payload.noKontrak),
      parseDateInput_(payload.tglKontrak, tz),
      safeText_(payload.relasiPengawasan),
      safeText_(payload.tahap) || 'Persiapan',
      parseDateInput_(payload.tglMulai, tz),
      parseDateInput_(payload.targetSelesai, tz),
      Math.max(0, Math.min(100, toNum_(payload.progresFisik))),
      Math.max(0, Math.min(100, toNum_(payload.rencanaKurvaS))),
      safeText_(payload.catatan),
      op,
      op,
      nowStr,
      rincianSp2d.length ? JSON.stringify(rincianSp2d) : ''
    ];

    const targetRow = ws.getLastRow() + 1;
    ws.getRange(targetRow, 1, 1, PAKET_HEADERS.length).setValues([rowValues]);

    try {
      getOrCreatePaketFolders_(ss, kode, nama, '01_Pemilihan');
    } catch (driveErr) {
      // tetap simpan paket meski izin Drive belum diaktifkan
    }

    appendAudit_(
      ss,
      tz,
      op,
      'Baru',
      kode,
      'Paket baru ditambahkan: ' + nama,
      'Jenis: ' + rowValues[2] + ' | Metode: ' + rowValues[3] + ' | Pagu: ' + rowValues[6]
    );
    SpreadsheetApp.flush();

    return {
      ok: true,
      kode: kode,
      sp2d: sp2dTotal,
      savedAt: nowStr
    };
  } finally {
    lock.releaseLock();
  }
}

function updatePaketDetail(payload) {
  const lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    const op = assertPpkToken_(payload && payload.token);
    const ss = getSpreadsheet_();
    const tz = getTz_(ss);
    const ws = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');

    const rawKode = safeText_(payload.kode);
    const rowIdx = findPaketRow_(ws, rawKode);
    if (rowIdx === -1) {
      throw new Error('Kode Paket "' + rawKode + '" tidak ditemukan di sheet Rekap Paket.');
    }

    const oldRow = ws.getRange(rowIdx, 1, 1, PAKET_HEADERS.length).getValues()[0];
    const kode = safeText_(oldRow[0]) || rawKode;
    const nowStr = Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd HH:mm:ss');

    const hasBreakdown = Array.isArray(payload.rincianSp2d);
    const rincianSp2d = hasBreakdown
      ? normalizeSp2dList_(payload.rincianSp2d)
      : parseSp2dBreakdown_(oldRow[23], oldRow[9]);
    const sp2dTotal = hasBreakdown
      ? calcSp2dTotal_(rincianSp2d, 0)
      : (payload.sp2d !== undefined ? toNum_(payload.sp2d) : toNum_(oldRow[9]));

    const updatedRow = [
      kode,
      safeText_(payload.nama) || safeText_(oldRow[1]),
      safeText_(payload.jenis) || safeText_(oldRow[2]),
      safeText_(payload.metode) || safeText_(oldRow[3]),
      payload.lokasi !== undefined ? safeText_(payload.lokasi) : safeText_(oldRow[4]),
      payload.tahun !== undefined ? toNum_(payload.tahun) : toNum_(oldRow[5]),
      payload.pagu !== undefined ? toNum_(payload.pagu) : toNum_(oldRow[6]),
      payload.hps !== undefined ? toNum_(payload.hps) : toNum_(oldRow[7]),
      payload.kontrak !== undefined ? toNum_(payload.kontrak) : toNum_(oldRow[8]),
      sp2dTotal,
      payload.penyedia !== undefined ? safeText_(payload.penyedia) : safeText_(oldRow[10]),
      payload.noKontrak !== undefined ? safeText_(payload.noKontrak) : safeText_(oldRow[11]),
      payload.tglKontrak !== undefined ? parseDateInput_(payload.tglKontrak, tz) : oldRow[12],
      payload.relasiPengawasan !== undefined
        ? safeText_(payload.relasiPengawasan)
        : safeText_(oldRow[13]),
      payload.tahap !== undefined ? safeText_(payload.tahap) : safeText_(oldRow[14]),
      payload.tglMulai !== undefined ? parseDateInput_(payload.tglMulai, tz) : oldRow[15],
      payload.targetSelesai !== undefined
        ? parseDateInput_(payload.targetSelesai, tz)
        : oldRow[16],
      payload.progresFisik !== undefined
        ? Math.max(0, Math.min(100, toNum_(payload.progresFisik)))
        : toNum_(oldRow[17]),
      payload.rencanaKurvaS !== undefined
        ? Math.max(0, Math.min(100, toNum_(payload.rencanaKurvaS)))
        : toNum_(oldRow[18]),
      payload.catatan !== undefined ? safeText_(payload.catatan) : safeText_(oldRow[19]),
      safeText_(oldRow[20]) || op,
      op,
      nowStr,
      rincianSp2d.length ? JSON.stringify(rincianSp2d) : ''
    ];

    ws.getRange(rowIdx, 1, 1, PAKET_HEADERS.length).setValues([updatedRow]);

    const changed = [];
    if (safeText_(oldRow[10]) !== safeText_(updatedRow[10])) changed.push('Penyedia');
    if (toNum_(oldRow[8]) !== toNum_(updatedRow[8])) changed.push('Nilai Kontrak');
    if (toNum_(oldRow[9]) !== toNum_(updatedRow[9])) changed.push('Realisasi SP2D');
    if (safeText_(oldRow[13]) !== safeText_(updatedRow[13])) changed.push('Relasi Pengawasan');
    if (safeText_(oldRow[14]) !== safeText_(updatedRow[14])) changed.push('Tahap');
    if (toNum_(oldRow[17]) !== toNum_(updatedRow[17])) changed.push('Progres Fisik');
    if (fmtDate_(oldRow[15], tz) !== fmtDate_(updatedRow[15], tz)) changed.push('Tgl SPMK');
    if (fmtDate_(oldRow[16], tz) !== fmtDate_(updatedRow[16], tz)) changed.push('Target Selesai');

    appendAudit_(
      ss,
      tz,
      op,
      'Ubah',
      kode,
      'Detail paket diperbarui: ' + updatedRow[1],
      changed.length ? 'Perubahan: ' + changed.join(', ') : 'Pembaruan data paket'
    );
    SpreadsheetApp.flush();

    return {
      ok: true,
      kode: kode,
      sp2d: sp2dTotal,
      savedAt: nowStr
    };
  } finally {
    lock.releaseLock();
  }
}

function saveJadwalProgresBatch(items, token) {
  const lock = LockService.getScriptLock();
  lock.waitLock(25000);
  try {
    const op = assertPpkToken_(token);
    if (!Array.isArray(items) || items.length === 0) {
      return { ok: true, updatedCount: 0 };
    }

    const ss = getSpreadsheet_();
    const tz = getTz_(ss);
    const ws = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');
    const lastRow = ws.getLastRow();
    if (lastRow < 2) {
      return { ok: true, updatedCount: 0 };
    }

    const rowMap = {};
    const colA = ws.getRange(2, 1, lastRow - 1, 1).getValues();
    for (let i = 0; i < colA.length; i++) {
      const k = safeText_(colA[i][0]).toUpperCase();
      if (k) rowMap[k] = i + 2;
    }

    const nowStr = Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd HH:mm:ss');
    let updatedCount = 0;
    const summaryKodes = [];

    for (let i = 0; i < items.length; i++) {
      const item = items[i] || {};
      const kode = safeText_(item.kode);
      const rowIdx = rowMap[kode.toUpperCase()];
      if (!rowIdx) continue;

      if (item.tahap !== undefined) {
        ws.getRange(rowIdx, 15).setValue(safeText_(item.tahap));
      }
      if (item.tglMulai !== undefined) {
        ws.getRange(rowIdx, 16).setValue(parseDateInput_(item.tglMulai, tz));
      }
      if (item.targetSelesai !== undefined) {
        ws.getRange(rowIdx, 17).setValue(parseDateInput_(item.targetSelesai, tz));
      }
      if (item.progresFisik !== undefined) {
        ws.getRange(rowIdx, 18).setValue(Math.max(0, Math.min(100, toNum_(item.progresFisik))));
      }
      if (item.rencanaKurvaS !== undefined) {
        ws.getRange(rowIdx, 19).setValue(Math.max(0, Math.min(100, toNum_(item.rencanaKurvaS))));
      }
      ws.getRange(rowIdx, 22, 1, 2).setValues([[op, nowStr]]);
      updatedCount++;
      summaryKodes.push(kode);
    }

    if (updatedCount > 0) {
      appendAudit_(
        ss,
        tz,
        op,
        'Progres',
        summaryKodes.slice(0, 4).join(', '),
        'Batch Save jadwal & progres (' + updatedCount + ' paket)',
        'Paket: ' + summaryKodes.join(', ')
      );
      SpreadsheetApp.flush();
    }

    return {
      ok: true,
      updatedCount: updatedCount,
      savedAt: nowStr
    };
  } finally {
    lock.releaseLock();
  }
}

/* ==================== GOOGLE DRIVE ARSIP & DOKUMEN ==================== */

function getSpreadsheetParentFolder_(ss) {
  try {
    const file = DriveApp.getFileById(ss.getId());
    const parents = file.getParents();
    if (parents.hasNext()) return parents.next();
  } catch (e) {
    // fallback ke Drive Root
  }
  return DriveApp.getRootFolder();
}

function getOrCreateRootArchiveFolder_(ss) {
  const props = PropertiesService.getScriptProperties();
  const propFolderId = safeText_(props.getProperty(ROOT_ARCHIVE_FOLDER_ID_PROP_KEY));
  const lockedId = propFolderId || safeText_(DEFAULT_ROOT_ARCHIVE_FOLDER_ID);

  if (lockedId) {
    let targetFolder;
    try {
      targetFolder = DriveApp.getFolderById(lockedId);
    } catch (e) {
      throw new Error(
        'Folder arsip Drive (ID: ' + lockedId + ') tidak dapat diakses oleh akun yang menjalankan Web App. ' +
        'Pastikan Google Apps Script dibuat & di-deploy dari akun rekapitulasidatappk@gmail.com (Execute as: Me) ' +
        'atau berikan izin Editor ke folder tersebut.'
      );
    }
    const folderName = safeText_(targetFolder.getName()).toLowerCase();
    const isAlreadyArchiveRoot =
      folderName === ROOT_ARCHIVE_FOLDER_NAME.toLowerCase() ||
      propFolderId === lockedId;
    const archiveRoot = isAlreadyArchiveRoot
      ? targetFolder
      : getOrCreateFolder_(targetFolder, ROOT_ARCHIVE_FOLDER_NAME);
    if (propFolderId !== archiveRoot.getId()) {
      props.setProperty(ROOT_ARCHIVE_FOLDER_ID_PROP_KEY, archiveRoot.getId());
    }
    return archiveRoot;
  }

  const rootParent = getSpreadsheetParentFolder_(ss);
  const archiveRoot = getOrCreateFolder_(rootParent, ROOT_ARCHIVE_FOLDER_NAME);
  props.setProperty(ROOT_ARCHIVE_FOLDER_ID_PROP_KEY, archiveRoot.getId());
  return archiveRoot;
}

/**
 * Jalankan 1x dari editor Apps Script (akun rekapitulasidatappk@gmail.com)
 * untuk mengunci SPREADSHEET_ID, ROOT_ARCHIVE_FOLDER_ID, dan menyiapkan folder "file trash".
 */
function siapkanFolderArsipUtama() {
  const ss = getSpreadsheet_();
  const props = PropertiesService.getScriptProperties();
  props.setProperty('SPREADSHEET_ID', ss.getId());
  const archiveRoot = getOrCreateRootArchiveFolder_(ss);
  const trashFolder = getOrCreateFolder_(archiveRoot, TRASH_ARCHIVE_FOLDER_NAME);
  const info = {
    ok: true,
    spreadsheetId: ss.getId(),
    spreadsheetName: ss.getName(),
    archiveRootId: archiveRoot.getId(),
    archiveRootName: archiveRoot.getName(),
    archiveRootUrl: archiveRoot.getUrl(),
    trashFolderId: trashFolder.getId(),
    trashFolderUrl: trashFolder.getUrl(),
    executedBy: safeText_(Session.getEffectiveUser().getEmail())
  };
  Logger.log(JSON.stringify(info, null, 2));
  return info;
}

function getOrCreateFolder_(parentFolder, name) {
  const iter = parentFolder.getFoldersByName(name);
  if (iter.hasNext()) return iter.next();
  return parentFolder.createFolder(name);
}

function getOrCreatePaketFolders_(ss, kode, namaPaket, fase) {
  const archiveRoot = getOrCreateRootArchiveFolder_(ss);
  const rawKode = safeText_(kode);
  const folderName = rawKode.indexOf('/') !== -1
    ? sanitizeFileSegment_(rawKode, 84)
    : (sanitizeFileSegment_(rawKode, 24) + ' - ' + sanitizeFileSegment_(namaPaket, 56));
  const paketFolder = getOrCreateFolder_(archiveRoot, folderName);

  const subPemilihan   = getOrCreateFolder_(paketFolder, SUBFOLDER_MAP['01_Pemilihan']);
  const subPelaksanaan = getOrCreateFolder_(paketFolder, SUBFOLDER_MAP['02_Pelaksanaan']);
  const subSelesai     = getOrCreateFolder_(paketFolder, SUBFOLDER_MAP['03_Selesai']);

  let target = subPemilihan;
  if (fase === '02_Pelaksanaan') target = subPelaksanaan;
  else if (fase === '03_Selesai') target = subSelesai;

  return {
    rootUrl: paketFolder.getUrl(),
    targetFolder: target
  };
}

function ensurePaketDriveFolder(kode, token) {
  assertPpkToken_(token);
  const ss = getSpreadsheet_();
  const ws = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');
  const rowIdx = findPaketRow_(ws, kode);
  if (rowIdx === -1) throw new Error('Paket tidak ditemukan: ' + kode);
  const storedKode = safeText_(ws.getRange(rowIdx, 1).getValue()) || safeText_(kode);
  const nama = safeText_(ws.getRange(rowIdx, 2).getValue());
  const folders = getOrCreatePaketFolders_(ss, storedKode, nama, '01_Pemilihan');
  return {
    ok: true,
    kode: storedKode,
    url: folders.rootUrl
  };
}

function findExistingDocRow_(wsDok, kode, docKey) {
  const kTarget = normalizeKodeKey_(kode);
  const keyTarget = safeText_(docKey).toLowerCase();
  const lastRow = wsDok.getLastRow();
  if (lastRow < 2) return null;
  const rows = wsDok.getRange(2, 1, lastRow - 1, DOKUMEN_HEADERS.length).getValues();
  for (let i = rows.length - 1; i >= 0; i--) {
    if (normalizeKodeKey_(rows[i][1]) === kTarget && safeText_(rows[i][2]).toLowerCase() === keyTarget) {
      return {
        rowNum: i + 2,
        docId: safeText_(rows[i][0]),
        fileName: safeText_(rows[i][5]),
        driveFileId: safeText_(rows[i][7])
      };
    }
  }
  return null;
}

function extractDriveIdFromUrl_(url) {
  const s = safeText_(url);
  const m1 = s.match(/\/(?:file\/d|document\/d|spreadsheets\/d|presentation\/d|folders)\/([a-zA-Z0-9_-]{15,})/);
  if (m1 && m1[1]) return m1[1];
  const m2 = s.match(/[?&]id=([a-zA-Z0-9_-]{15,})/);
  if (m2 && m2[1]) return m2[1];
  return '';
}

function uploadDokumenDrive(payload) {
  const lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    const op = assertPpkToken_(payload && payload.token);
    const ss = getSpreadsheet_();
    const tz = getTz_(ss);

    const rawKode = safeText_(payload.kode);
    const docKey = safeText_(payload.docKey);
    const fase = SUBFOLDER_MAP[payload.fase] ? payload.fase : '01_Pemilihan';
    const label = safeText_(payload.label) || docKey;
    const rawName = sanitizeFileNamePreserveExt_(payload.fileName || (docKey + '.pdf'), docKey);
    const mimeType = safeText_(payload.mimeType) || 'application/octet-stream';
    let base64Data = safeText_(payload.base64Data);
    if (base64Data.indexOf(',') !== -1 && base64Data.indexOf('base64,') !== -1) {
      base64Data = base64Data.split('base64,').pop().trim();
    }

    if (!rawKode || !docKey || !base64Data) {
      throw new Error('Data unggahan dokumen tidak lengkap.');
    }

    const decoded = Utilities.base64Decode(base64Data);
    if (!decoded || !decoded.length) {
      throw new Error('Isi file kosong atau tidak terbaca.');
    }
    if (decoded.length > MAX_UPLOAD_BYTES) {
      throw new Error('Ukuran file melebihi batas 15 MB.');
    }

    const wsPaket = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');
    const rowIdx = findPaketRow_(wsPaket, rawKode);
    if (rowIdx === -1) throw new Error('Paket tidak ditemukan di Spreadsheet: ' + rawKode);
    const kode = safeText_(wsPaket.getRange(rowIdx, 1).getValue()) || rawKode;
    const namaPaket = safeText_(wsPaket.getRange(rowIdx, 2).getValue());

    const folders = getOrCreatePaketFolders_(ss, kode, namaPaket, fase);
    const blob = Utilities.newBlob(decoded, mimeType, rawName);
    const file = folders.targetFolder.createFile(blob);
    const fileUrl = file.getUrl();
    const fileId = file.getId();

    const docId = 'DOC-' + new Date().getTime() + '-' + Math.floor(Math.random() * 1000);
    const nowStr = Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd HH:mm:ss');

    const wsDok = ensureSheetWithHeaders_(ss, SHEET_DOKUMEN, DOKUMEN_HEADERS, '#0F294A');
    const existing = findExistingDocRow_(wsDok, kode, docKey);
    let replacedInfo = '';
    if (existing) {
      if (existing.driveFileId && existing.driveFileId !== fileId) {
        try {
          const dirs = getOrCreateTrashFolder_(ss);
          const pkgTrash = getOrCreateFolder_(dirs.trashFolder, getPaketFolderName_(kode, namaPaket));
          const oldFile = DriveApp.getFileById(existing.driveFileId);
          const stamp = Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd_HHmm');
          oldFile.setName('[' + stamp + ' lama] ' + (existing.fileName || oldFile.getName()));
          oldFile.moveTo(pkgTrash);
          replacedInfo = ' | Versi lama dipindah ke file trash';
        } catch (e) {
          // abaikan bila file lama sudah tidak ada
        }
      }
      wsDok.getRange(existing.rowNum, 1, 1, DOKUMEN_HEADERS.length).setValues([[
        docId, kode, docKey, fase, label, rawName, fileUrl, fileId, op, nowStr
      ]]);
    } else {
      const nextRow = wsDok.getLastRow() + 1;
      wsDok.getRange(nextRow, 1, 1, DOKUMEN_HEADERS.length).setValues([[
        docId, kode, docKey, fase, label, rawName, fileUrl, fileId, op, nowStr
      ]]);
    }

    appendAudit_(
      ss,
      tz,
      op,
      'Berkas',
      kode,
      'Unggah berkas: ' + label,
      'File: ' + rawName + ' | Fase: ' + fase + replacedInfo
    );
    SpreadsheetApp.flush();

    return {
      ok: true,
      doc: {
        id: docId,
        fase: fase,
        label: label,
        fileName: rawName,
        url: fileUrl,
        driveFileId: fileId,
        uploadedBy: op,
        uploadedAt: nowStr
      }
    };
  } finally {
    lock.releaseLock();
  }
}

function tambahLinkDokumenDrive(payload) {
  const lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    const op = assertPpkToken_(payload && payload.token);
    const ss = getSpreadsheet_();
    const tz = getTz_(ss);

    const rawKode = safeText_(payload.kode);
    const docKey = safeText_(payload.docKey);
    const fase = SUBFOLDER_MAP[payload.fase] ? payload.fase : '01_Pemilihan';
    const label = safeText_(payload.label) || docKey;
    const url = safeText_(payload.url);
    const fileName = safeText_(payload.fileName) || label;

    if (!rawKode || !docKey || !url) {
      throw new Error('Kode Paket, item dokumen, dan tautan URL wajib diisi.');
    }
    if (url.indexOf('demo-bptd-kalteng') !== -1) {
      throw new Error('Tautan simulasi tidak diperbolehkan. Masukkan tautan Google Drive asli.');
    }
    const driveId = extractDriveIdFromUrl_(url);
    if (!driveId) {
      throw new Error('Tautan harus berupa link file/folder Google Drive yang valid agar checklist terverifikasi.');
    }

    const wsPaket = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');
    const rowIdx = findPaketRow_(wsPaket, rawKode);
    if (rowIdx === -1) throw new Error('Paket tidak ditemukan di Spreadsheet: ' + rawKode);
    const kode = safeText_(wsPaket.getRange(rowIdx, 1).getValue()) || rawKode;

    const docId = 'LNK-' + new Date().getTime() + '-' + Math.floor(Math.random() * 1000);
    const nowStr = Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd HH:mm:ss');

    const wsDok = ensureSheetWithHeaders_(ss, SHEET_DOKUMEN, DOKUMEN_HEADERS, '#0F294A');
    const existing = findExistingDocRow_(wsDok, kode, docKey);
    if (existing) {
      wsDok.getRange(existing.rowNum, 1, 1, DOKUMEN_HEADERS.length).setValues([[
        docId, kode, docKey, fase, label, fileName, url, driveId, op, nowStr
      ]]);
    } else {
      const nextRow = wsDok.getLastRow() + 1;
      wsDok.getRange(nextRow, 1, 1, DOKUMEN_HEADERS.length).setValues([[
        docId, kode, docKey, fase, label, fileName, url, driveId, op, nowStr
      ]]);
    }

    appendAudit_(
      ss,
      tz,
      op,
      'Berkas',
      kode,
      'Tautan berkas ditambahkan: ' + label,
      'URL: ' + url
    );
    SpreadsheetApp.flush();

    return {
      ok: true,
      doc: {
        id: docId,
        fase: fase,
        label: label,
        fileName: fileName,
        url: url,
        driveFileId: driveId,
        uploadedBy: op,
        uploadedAt: nowStr
      }
    };
  } finally {
    lock.releaseLock();
  }
}

/**
 * Helper 1x klik untuk membersihkan baris placeholder/simulasi di sheet Dokumen Paket
 * yang belum memiliki Drive File ID nyata (tidak menghapus file Google Drive).
 */
function bersihkanChecklistPlaceholder() {
  const ss = getSpreadsheet_();
  const tz = getTz_(ss);
  const wsDok = ensureSheetWithHeaders_(ss, SHEET_DOKUMEN, DOKUMEN_HEADERS, '#0F294A');
  const lastRow = wsDok.getLastRow();
  if (lastRow < 2) return { ok: true, removed: 0 };
  const rows = wsDok.getRange(2, 1, lastRow - 1, DOKUMEN_HEADERS.length).getValues();
  let removed = 0;
  for (let i = rows.length - 1; i >= 0; i--) {
    if (!isValidUploadedDocRow_(rows[i][0], rows[i][6], rows[i][7])) {
      wsDok.deleteRow(i + 2);
      removed++;
    }
  }
  if (removed > 0) {
    appendAudit_(ss, tz, 'SISTEM', 'Hapus', '', 'Bersihkan checklist placeholder', 'Baris dihapus: ' + removed);
    SpreadsheetApp.flush();
  }
  Logger.log('Checklist placeholder dibersihkan: ' + removed);
  return { ok: true, removed: removed };
}

function getOrCreateTrashFolder_(ss) {
  const archiveRoot = getOrCreateRootArchiveFolder_(ss);
  return {
    archiveRoot: archiveRoot,
    trashFolder: getOrCreateFolder_(archiveRoot, TRASH_ARCHIVE_FOLDER_NAME)
  };
}

function getPaketFolderName_(kode, namaPaket) {
  const rawKode = safeText_(kode);
  return rawKode.indexOf('/') !== -1
    ? sanitizeFileSegment_(rawKode, 84)
    : (sanitizeFileSegment_(rawKode, 24) + ' - ' + sanitizeFileSegment_(namaPaket, 56));
}

function hapusPaket(kode, token) {
  const lock = LockService.getScriptLock();
  lock.waitLock(30000);
  try {
    const op = assertPpkToken_(token);
    const ss = getSpreadsheet_();
    const tz = getTz_(ss);
    const wsPaket = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');
    const wsDok = ensureSheetWithHeaders_(ss, SHEET_DOKUMEN, DOKUMEN_HEADERS, '#0F294A');

    const rawKode = safeText_(kode);
    const rowIdx = findPaketRow_(wsPaket, rawKode);
    if (rowIdx === -1) {
      throw new Error('Kode Paket "' + rawKode + '" tidak ditemukan.');
    }

    const rowData = wsPaket.getRange(rowIdx, 1, 1, PAKET_HEADERS.length).getValues()[0];
    const storedKode = safeText_(rowData[0]) || rawKode;
    const namaPaket = safeText_(rowData[1]);
    const nowStamp = Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd_HHmm');
    const folderName = getPaketFolderName_(storedKode, namaPaket);

    let trashUrl = '';
    let movedCount = 0;
    let movedFolderRef = null;
    try {
      const dirs = getOrCreateTrashFolder_(ss);
      trashUrl = dirs.trashFolder.getUrl();
      const existing = dirs.archiveRoot.getFoldersByName(folderName);
      if (existing.hasNext()) {
        const pkgFolder = existing.next();
        pkgFolder.setName('[' + nowStamp + '] ' + folderName);
        pkgFolder.moveTo(dirs.trashFolder);
        movedFolderRef = pkgFolder;
        movedCount++;
      }
      // Pindahkan juga file dengan Drive File ID milik paket ini jika berada di luar folder paket
      const dokLast = wsDok.getLastRow();
      if (dokLast >= 2) {
        const drows = wsDok.getRange(2, 1, dokLast - 1, DOKUMEN_HEADERS.length).getValues();
        for (let i = 0; i < drows.length; i++) {
          if (safeText_(drows[i][1]).toUpperCase() !== storedKode.toUpperCase()) continue;
          const fileId = safeText_(drows[i][7]);
          if (!fileId) continue;
          try {
            if (!movedFolderRef) {
              movedFolderRef = getOrCreateFolder_(dirs.trashFolder, '[' + nowStamp + '] ' + folderName);
            }
            const f = DriveApp.getFileById(fileId);
            let insideMoved = false;
            const parents = f.getParents();
            while (parents.hasNext()) {
              const par = parents.next();
              if (par.getId() === movedFolderRef.getId()) { insideMoved = true; break; }
            }
            if (!insideMoved && !movedFolderRef.getId) {
              f.moveTo(movedFolderRef);
              movedCount++;
            } else if (!insideMoved) {
              // Pastikan tidak memindahkan file yang sudah berada di subfolder fase dalam paket
              const fParents = f.getParents();
              let underPkg = false;
              while (fParents.hasNext()) {
                const subPar = fParents.next();
                const grandPars = subPar.getParents();
                while (grandPars.hasNext()) {
                  if (grandPars.next().getId() === movedFolderRef.getId()) { underPkg = true; break; }
                }
              }
              if (!underPkg) {
                f.moveTo(movedFolderRef);
                movedCount++;
              }
            }
          } catch (moveErr) {
            // abaikan bila file tidak ditemukan/sudah dipindah
          }
        }
      }
    } catch (driveErr) {
      // lanjut hapus baris sheet bila izin Drive belum diaktifkan
    }

    // Hapus baris dokumen terkait dari sheet Dokumen Paket (dari bawah ke atas)
    const dokLastRow = wsDok.getLastRow();
    let deletedDocs = 0;
    if (dokLastRow >= 2) {
      const dokVals = wsDok.getRange(2, 1, dokLastRow - 1, 2).getValues();
      for (let i = dokVals.length - 1; i >= 0; i--) {
        if (safeText_(dokVals[i][1]).toUpperCase() === storedKode.toUpperCase()) {
          wsDok.deleteRow(i + 2);
          deletedDocs++;
        }
      }
    }

    // Hapus baris paket dari sheet Rekap Paket
    wsPaket.deleteRow(rowIdx);

    // Kosongkan relasiPengawasan di paket Fisik lain yang menautkan paket ini
    const newLast = wsPaket.getLastRow();
    if (newLast >= 2) {
      const relVals = wsPaket.getRange(2, 14, newLast - 1, 1).getValues();
      for (let i = 0; i < relVals.length; i++) {
        if (safeText_(relVals[i][0]).toUpperCase() === storedKode.toUpperCase()) {
          wsPaket.getRange(i + 2, 14).setValue('');
        }
      }
    }

    appendAudit_(
      ss,
      tz,
      op,
      'Hapus',
      storedKode,
      'Paket dihapus & arsip dipindah ke file trash: ' + namaPaket,
      'Berkas dihapus dari sheet: ' + deletedDocs + ' | Arsip Drive dipindah: ' + movedCount + (trashUrl ? ' | Folder: ' + trashUrl : '')
    );
    SpreadsheetApp.flush();

    return {
      ok: true,
      kode: storedKode,
      deletedDocs: deletedDocs,
      movedCount: movedCount,
      trashUrl: trashUrl
    };
  } finally {
    lock.releaseLock();
  }
}

function hapusDokumenDrive(docId, moveToFileTrash, token) {
  const lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    const op = assertPpkToken_(token);
    const ss = getSpreadsheet_();
    const tz = getTz_(ss);
    const wsDok = ensureSheetWithHeaders_(ss, SHEET_DOKUMEN, DOKUMEN_HEADERS, '#0F294A');
    const wsPaket = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');

    const lastRow = wsDok.getLastRow();
    if (lastRow < 2) throw new Error('Dokumen tidak ditemukan.');

    const rows = wsDok.getRange(2, 1, lastRow - 1, DOKUMEN_HEADERS.length).getValues();
    for (let i = 0; i < rows.length; i++) {
      if (safeText_(rows[i][0]) === safeText_(docId)) {
        const kode = safeText_(rows[i][1]);
        const label = safeText_(rows[i][4]);
        const fileName = safeText_(rows[i][5]);
        const driveId = safeText_(rows[i][7]);
        let movedInfo = '';
        if (moveToFileTrash !== false && driveId) {
          try {
            const pRow = findPaketRow_(wsPaket, kode);
            const namaPaket = pRow !== -1 ? safeText_(wsPaket.getRange(pRow, 2).getValue()) : '';
            const dirs = getOrCreateTrashFolder_(ss);
            const pkgTrash = getOrCreateFolder_(dirs.trashFolder, getPaketFolderName_(kode, namaPaket));
            const file = DriveApp.getFileById(driveId);
            const stamp = Utilities.formatDate(new Date(), tz, 'yyyy-MM-dd_HHmm');
            file.setName('[' + stamp + '] ' + (fileName || file.getName()));
            file.moveTo(pkgTrash);
            movedInfo = ' | Dipindah ke file trash';
          } catch (e) {
            // abaikan bila file sudah tidak ada
          }
        }
        wsDok.deleteRow(i + 2);
        appendAudit_(
          ss,
          tz,
          op,
          'Hapus',
          kode,
          'Berkas dihapus: ' + label,
          'Doc ID: ' + docId + movedInfo
        );
        SpreadsheetApp.flush();
        return { ok: true, docId: docId };
      }
    }
    throw new Error('Doc ID tidak ditemukan: ' + docId);
  } finally {
    lock.releaseLock();
  }
}

/**
 * Helper Migrasi 1x Klik (resumable) untuk menyalin file arsip dari Drive akun lama ke akun baru
 * dan memperbarui URL File + Drive File ID di sheet Dokumen Paket secara otomatis.
 */
function migrasiArsipDriveDariAkunLama(oldRootFolderId) {
  const ss = getSpreadsheet_();
  const tz = getTz_(ss);
  const wsDok = ensureSheetWithHeaders_(ss, SHEET_DOKUMEN, DOKUMEN_HEADERS, '#0F294A');
  const wsPaket = ensureSheetWithHeaders_(ss, SHEET_PAKET, PAKET_HEADERS, '#0F294A');
  const props = PropertiesService.getScriptProperties();
  const mapKey = 'DRIVE_MIGRATION_MAP_V1';
  let fileMap = {};
  try { fileMap = JSON.parse(props.getProperty(mapKey) || '{}'); } catch (e) { fileMap = {}; }

  const startMs = new Date().getTime();
  const maxMs = 4.5 * 60 * 1000;
  let copied = 0;
  let skipped = 0;

  if (oldRootFolderId) {
    // Pastikan root folder lama dapat diakses oleh akun baru (minimal Viewer)
    DriveApp.getFolderById(safeText_(oldRootFolderId));
  }

  const lastRow = wsDok.getLastRow();
  if (lastRow < 2) return { ok: true, copied: 0, skipped: 0, done: true };

  const rows = wsDok.getRange(2, 1, lastRow - 1, DOKUMEN_HEADERS.length).getValues();
  for (let i = 0; i < rows.length; i++) {
    if (new Date().getTime() - startMs > maxMs) {
      props.setProperty(mapKey, JSON.stringify(fileMap));
      return { ok: true, copied: copied, skipped: skipped, done: false, note: 'Jalankan ulang fungsi untuk melanjutkan sisa file.' };
    }
    const oldFileId = safeText_(rows[i][7]);
    if (!oldFileId) { skipped++; continue; }
    if (fileMap[oldFileId]) { skipped++; continue; }

    try {
      const oldFile = DriveApp.getFileById(oldFileId);
      const kode = safeText_(rows[i][1]);
      const fase = SUBFOLDER_MAP[rows[i][3]] ? rows[i][3] : '01_Pemilihan';
      const pRow = findPaketRow_(wsPaket, kode);
      const namaPaket = pRow !== -1 ? safeText_(wsPaket.getRange(pRow, 2).getValue()) : '';
      const dest = getOrCreatePaketFolders_(ss, kode, namaPaket, fase);
      const newFile = oldFile.makeCopy(safeText_(rows[i][5]) || oldFile.getName(), dest.targetFolder);
      wsDok.getRange(i + 2, 7, 1, 2).setValues([[newFile.getUrl(), newFile.getId()]]);
      fileMap[oldFileId] = newFile.getId();
      copied++;
    } catch (err) {
      // lanjut ke file berikutnya
    }
  }
  props.setProperty(mapKey, JSON.stringify(fileMap));
  appendAudit_(ss, tz, 'SISTEM', 'Ubah', '', 'Migrasi arsip Drive selesai', 'Disalin: ' + copied + ' | Dilewati: ' + skipped);
  SpreadsheetApp.flush();
  return { ok: true, copied: copied, skipped: skipped, done: true };
}

```
