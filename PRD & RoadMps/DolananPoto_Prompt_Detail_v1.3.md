# Prompt Pengerjaan DolananPoto

Salin satu blok per task, sesuai urutan. Lampirkan PRD v1.1.

## DP-001 — Penyelarasan PRD & Finalisasi Scope (Sprint 0)

```text
[DP-001] Penyelarasan PRD & Finalisasi Scope

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): -. Referensi PRD: -.

LANGKAH
1. Baca seluruh PRD; daftar setiap ambiguitas dan kontradiksi dengan nomor bagiannya.
2. Buat Decision Log: keputusan, opsi, dampak, rekomendasi, pemutus, tanggal.
3. Bahas minimal: Absensi & Tutup Kasir masuk MVP; FR-STK-003 vs booking mendatang; buffer antar sewa; ambang diskon, denda, selisih kas; kebijakan refund; minimal DP; jumlah developer; pilihan NestJS atau Laravel.
4. Perbarui PRD ke v1.1 setelah diputuskan.

ATURAN
Usulan awal: buffer 2 jam, minimal DP 10%, batas diskon tanpa approval 0%. Ambang yang tidak ada di PRD ditandai 'menunggu keputusan Owner', jangan diisi sendiri.

UJI WAJIB
- Setiap kontradiksi punya satu keputusan.
- Setiap keputusan punya nama pemutus dan tanggal.

LARANGAN
Jangan menganggap usulan sebagai sudah disetujui.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-002 — Setup Repository, Docker & Infrastruktur (Sprint 0)

```text
[DP-002] Setup Repository, Docker & Infrastruktur

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-001. Referensi PRD: -.

LANGKAH
1. Buat monorepo: apps/web (Next.js), apps/api (NestJS), packages/shared.
2. Docker Compose: PostgreSQL 16, Redis 7, MinIO, dengan healthcheck.
3. Migrasi awal mengaktifkan btree_gist dan pgcrypto.
4. .env.example, CI (lint, typecheck, test, build), Sentry, README.

ATURAN
Semua rahasia dari environment variable. Versi dependensi dikunci dengan lockfile. Waktu disimpan sebagai timestamptz (UTC), ditampilkan Asia/Jakarta.

UJI WAJIB
- Clone baru bisa jalan hanya dengan mengikuti README.
- CI gagal jika ada test gagal.

LARANGAN
Jangan commit .env atau password. Jangan pakai tag image 'latest'.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-003 — UI/UX Wireframe & Design System (Sprint 0)

```text
[DP-003] UI/UX Wireframe & Design System

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-001. Referensi PRD: -.

LANGKAH
1. Tetapkan design token dan badge 7 status unit.
2. Wireframe POS (tablet/PC), Pengembalian, Dashboard Owner (HP), antrian Approval, Absensi, Tutup Kasir.
3. Gambar kondisi kosong, loading, error, konflik booking, dan offline.
4. Uji dengan 1 kasir sambil diukur waktunya.

ATURAN
Bahasa Indonesia, format Rupiah, tombol sentuh minimal 44px. Status tidak boleh hanya dibedakan warna; sertakan teks.

UJI WAJIB
- Kasir menyelesaikan sewa 1 item dalam 3 menit atau kurang pada prototipe.

LARANGAN
Jangan menambah fitur di luar PRD.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-004 — Uji Awal Printer Thermal (Spike) (Sprint 0)

```text
[DP-004] Uji Awal Printer Thermal (Spike)

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): -. Referensi PRD: NFR 6.4.

LANGKAH
1. Catat model printer dan perangkat di tiap cabang.
2. Buat halaman uji 58mm dan 80mm: teks panjang, tabel item, serial number, total, QR.
3. Cetak di perangkat asli dan foto hasilnya.
4. Putuskan window.print() atau bridge ESC/POS.

ATURAN
Uji di browser dan perangkat yang benar-benar dipakai kasir, bukan hanya preview.

UJI WAJIB
- Tidak ada teks terpotong.
- QR bisa dipindai.
- Angka rata dan terbaca.

LARANGAN
Jangan menyatakan lolos tanpa cetak fisik.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-101 — Skema Database Inti & Audit Log Immutable (Sprint 1)

```text
[DP-101] Skema Database Inti & Audit Log Immutable

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-002. Referensi PRD: FR-MST, FR-STK (skema).

LANGKAH
1. Migrasi: branches, users, categories, items, item_units, bundles, bundle_items, photographers, penalty_policies, settings, audit_logs.
2. Tambah foreign key, unique, check constraint, indeks (branch_id,status) dan (item_id,status).
3. Buat seed data: 2 cabang, 1 owner, 2 kasir, beberapa unit.
4. Sertakan rollback migrasi.

ATURAN
Ikuti skema PRD 5.2. Uang = integer rupiah. serial_number unik global. Role aplikasi database tidak punya hak UPDATE/DELETE pada audit_logs.

UJI WAJIB
- Migrasi naik dan turun berhasil.
- Serial number ganda ditolak.
- UPDATE dan DELETE pada audit_logs ditolak database.

LARANGAN
Jangan pakai float untuk uang. Jangan cascade delete pada data riwayat.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-102 — Autentikasi, Sesi & RBAC Server-Side (Sprint 1)

```text
[DP-102] Autentikasi, Sesi & RBAC Server-Side

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-101. Referensi PRD: FR-MST-002; NFR 6.1.

LANGKAH
1. Login username/email + password (argon2id).
2. Sesi 8 jam, logout otomatis idle 30 menit, rate limit login.
3. Guard RBAC sesuai matrix PRD 2.2.
4. Ubah password; catat login gagal di audit_logs.

ATURAN
branch_id dan role diambil dari sesi di server, tidak pernah dari body request. Password minimal 8 karakter. Akun nonaktif langsung kehilangan sesi.

UJI WAJIB
- Kasir A menulis data cabang B = 403.
- Kasir memanggil endpoint Owner = 403.
- Akun nonaktif tidak bisa login.
- Percobaan login beruntun kena rate limit.

LARANGAN
Jangan mengandalkan menu yang disembunyikan. Jangan log password atau token.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-103 — CRUD Master Data (Cabang, Kasir, Tarif, Denda) (Sprint 1)

```text
[DP-103] CRUD Master Data (Cabang, Kasir, Tarif, Denda)

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-102. Referensi PRD: FR-MST-001..005.

LANGKAH
1. API dan UI Owner: cabang, akun kasir, kategori, tarif item (harian, per jam/12 jam, deposit).
2. Pengaturan denda global dan override per kategori: tipe, tarif, grace, pembulatan, batas maksimum.
3. Pengaturan minimal DP, buffer, ambang denda dan selisih kas.

ATURAN
Kode cabang unik. Satu kasir satu cabang aktif. Kategori dengan item aktif tidak bisa dihapus. Perubahan tarif disimpan riwayatnya dan tidak mengubah transaksi lama. Gunakan nonaktifkan, bukan hapus.

UJI WAJIB
- Kode cabang ganda ditolak.
- Cabang nonaktif tidak muncul di transaksi baru.
- Minimal DP di bawah 10% ditolak.

LARANGAN
Jangan hardcode tarif, denda, atau ambang di kode.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-201 — Absensi Kasir (Clock-in/out & Blokir Transaksi) (Sprint 1)

```text
[DP-201] Absensi Kasir (Clock-in/out & Blokir Transaksi)

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-102. Referensi PRD: FR-ABS-001..003, 005.

LANGKAH
1. Tabel attendances dengan partial unique index (user_id WHERE clock_out_at IS NULL).
2. Clock-in/out, guard yang memblokir transaksi sebelum clock-in.
3. Job auto-close 23:59 per zona waktu cabang.
4. Koreksi oleh Owner dan rekap ekspor CSV/PDF.

ATURAN
Waktu dari server. Clock-in hanya di cabang penempatan. Sesi otomatis ditandai needs_correction. Koreksi wajib beralasan dan tercatat.

UJI WAJIB
- Dua clock-in bersamaan hanya menghasilkan 1 sesi.
- API transaksi tanpa clock-in ditolak.
- Jam perangkat diubah tidak memengaruhi data.

LARANGAN
Jangan menerima timestamp dari browser.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-104 — Manajemen Stok, Serial Number & Paket (Sprint 2)

```text
[DP-104] Manajemen Stok, Serial Number & Paket

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-103. Referensi PRD: FR-STK-001, 003..006, 008.

LANGKAH
1. CRUD unit fisik dan paket.
2. Riwayat unit (lokasi, kondisi, sewa, mutasi, servis).
3. Daftar stok per cabang, kategori, status.
4. Tampilan read-only stok cabang lain.

ATURAN
Serial number unik global. Status fisik mengikuti FR-STK-003 pada PRD v1.1. Jangan membuat pencarian per tanggal di task ini (dikerjakan di DP-105).

UJI WAJIB
- Serial number ganda ditolak.
- Respons API untuk kasir tidak memuat purchase_price.
- Perubahan status muncul di riwayat unit.

LARANGAN
Jangan menyediakan hapus riwayat.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-116 — Master Fotografer, Tarif Jasa & Jadwal (Sprint 2)

```text
[DP-116] Master Fotografer, Tarif Jasa & Jadwal

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-103. Referensi PRD: FR-POS-002; Skema 5.2.

LANGKAH
1. CRUD fotografer dan tarif per jam/sesi.
2. Kalender jadwal.
3. Endpoint cek ketersediaan fotografer.

ATURAN
Hanya Owner yang mengubah master. Jadwal bentrok memakai aturan mulaiA < selesaiB dan selesaiA > mulaiB.

UJI WAJIB
- Jadwal bertumpuk ditolak.
- Jadwal berurutan tepat (10:00 selesai, 10:00 mulai) diterima jika tanpa buffer.

LARANGAN
Jangan menghapus fotografer yang punya riwayat.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-105 — Anti Double Booking & Ketersediaan per Tanggal (Sprint 2)

```text
[DP-105] Skema Transaksi & Mesin Anti Double Booking

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-104, DP-116. Referensi PRD: FR-POS-003; FR-STK-005, 007; Edge #1, #2.

LANGKAH
1. Migrasi customers, rentals, rental_lines, payments, photographer_schedules, invoice_counters.
2. Di rental_lines tambahkan is_blocking dan blocked_period (tstzrange '[)' termasuk buffer).
3. EXCLUDE USING gist (item_unit_id WITH =, blocked_period WITH &&) WHERE is_blocking; hal serupa untuk fotografer.
4. Fungsi checkout atomik: lock unit FOR UPDATE dengan urutan id, cek ulang, simpan, buat nomor nota.
5. Kembalikan HTTP 409 dengan unit alternatif.
6. Pencarian stok per rentang tanggal, termasuk ketersediaan paket.

ATURAN
Paket dipecah menjadi 1 baris per unit fisik. Draft yang menunggu approval diskon tetap menahan unit. Selesai/batal/sudah kembali: is_blocking=false. Unit yang telat kembali dianggap tidak tersedia untuk pengambilan baru dan booking berikutnya ditandai perlu unit pengganti.

UJI WAJIB
- 20 request bersamaan untuk unit dan periode sama: tepat 1 sukses.
- Periode tidak bertumpuk diterima.
- Gagal di tengah checkout tidak meninggalkan data.
- Unit yang disewa hari ini bisa dibooking di periode tidak bentrok.
- Paket dengan 1 komponen habis = tidak tersedia.

LARANGAN
Jangan hanya cek di aplikasi tanpa constraint database.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-110 — Approval System Terpusat (Diskon, Denda, Refund) (Sprint 3)

```text
[DP-110] Approval System Terpusat (Diskon, Denda, Refund)

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-102. Referensi PRD: FR-APR-001, 002, 004, 005.

LANGKAH
1. Tabel approvals dan API ajukan, setujui, tolak.
2. Antrian terpusat berfilter jenis, cabang, status (termasuk mutasi).
3. Job kedaluwarsa 24 jam.
4. Audit setiap keputusan.

ATURAN
Hanya Owner memutuskan. Status berpindah dari pending satu kali saja. Keputusan dan total transaksi diperbarui dalam satu transaksi database. Nilai dihitung ulang di server.

UJI WAJIB
- Kasir menyetujui sendiri = 403.
- Dua keputusan bersamaan: hanya 1 berlaku.
- Pengajuan kedaluwarsa tidak bisa disetujui.

LARANGAN
Jangan menerapkan diskon sebelum status approved.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-106 — UI & API POS Transaksi Sewa End-to-End (Sprint 3)

```text
[DP-106] UI & API POS Transaksi Sewa End-to-End

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-105, DP-110, DP-201. Referensi PRD: FR-POS-001, 002, 004, 005, 007; FR-APR-001.

LANGKAH
1. Halaman Transaksi Baru dan POST /rentals.
2. Cari/buat penyewa via no. HP; pilih jadwal, unit, paket, fotografer.
3. Hitung durasi dan subtotal; ajukan diskon.
4. Pembayaran DP/Lunas, Cash/Transfer.
5. Nomor nota KODECABANG-YYMMDD-NNNN.

ATURAN
Semua harga dihitung di server dan disimpan sebagai snapshot. DP minimal sesuai pengaturan; bayar tidak boleh melebihi tagihan. Transfer wajib nomor referensi atau bukti. No. identitas dienkripsi dan dimasking untuk kasir. Request memakai idempotency key. Nomor nota tidak dipakai ulang. Tetapkan aturan pembulatan durasi dari keputusan Owner; jika belum ada, tanyakan.

UJI WAJIB
- Klik Simpan dua kali = 1 transaksi.
- Harga yang dimanipulasi dari browser diabaikan.
- DP kurang dari minimal ditolak.
- Input 1 item selesai dalam 3 menit.

LARANGAN
Jangan percaya total dari klien.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-107 — Template Cetak Nota Thermal 58/80mm & PDF (Sprint 4)

```text
[DP-107] Template Cetak Nota Thermal 58/80mm & PDF

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-004, DP-106. Referensi PRD: FR-POS-006; FR-MST-006.

LANGKAH
1. Komponen nota Awal, Parsial, Akhir untuk 58mm, 80mm, PDF A4/A5.
2. Pengaturan template dengan pratinjau.
3. Cetak ulang dan kirim/unduh PDF manual.

ATURAN
Isi mengikuti PRD 6.4 dan 8.1. Data berasal dari server. Cetak ulang diberi watermark SALINAN dan dicatat; status salinan ditentukan server. Gunakan hasil DP-004.

UJI WAJIB
- Item banyak dan nama panjang tidak terpotong.
- Total nota sama dengan database.
- Cetak ulang muncul di audit_logs.

LARANGAN
Jangan menampilkan no. identitas lengkap. Jangan cetak transaksi yang belum tersimpan.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-108 — Alur Pengembalian, Kondisi Unit & Denda Otomatis (Sprint 4)

```text
[DP-108] Alur Pengembalian, Kondisi Unit & Denda Otomatis

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-106, DP-110. Referensi PRD: FR-POS-008..011.

LANGKAH
1. Cari via nomor nota atau serial number.
2. Cek kondisi per unit, catatan, foto.
3. Hitung denda telat dan input denda kerusakan/hilang.
4. Perbarui status unit.

ATURAN
menit_telat = waktu_kembali - jatuh_tempo - grace; jika <= 0 denda 0; jika > 0 bulatkan sesuai kebijakan, kalikan tarif, batasi maksimum. Waktu dari server. Simpan rincian di calc_detail. Denda di atas ambang berstatus pending_approval. Kebijakan yang dipakai adalah snapshot saat transaksi dibuat.

UJI WAJIB
- Jatuh tempo 10:00, grace 60 menit, kembali 12:30, 10% harga harian per jam: 2 jam (harian Rp100.000 = Rp20.000).
- Kembali 11:00 = Rp0.
- Kembali 11:01 = 1 jam.
- Denda tidak melebihi maksimum.

LARANGAN
Jangan biarkan kasir mengubah denda otomatis tanpa approval.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-109 — Pelunasan, Pembayaran Parsial & Tanggungan (Sprint 4)

```text
[DP-109] Pelunasan, Pembayaran Parsial & Tanggungan

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-108. Referensi PRD: FR-POS-012..014.

LANGKAH
1. Hitung tagihan akhir dan tampilkan rinciannya.
2. Pelunasan penuh/parsial, daftar tanggungan, cetak nota sesuai status.

ATURAN
tagihan = total sewa + denda disetujui - diskon disetujui - terbayar. Pembayaran hanya ditambah, tidak diubah/dihapus. completed hanya jika semua unit kembali, sisa 0, dan tidak ada denda pending; jika masih ada sisa = outstanding.

UJI WAJIB
- Bayar melebihi sisa ditolak.
- Dua pelunasan bersamaan tidak membuat bayar ganda.
- Sisa 0 tetapi 1 unit belum kembali: belum completed.

LARANGAN
Jangan menyimpan sisa tagihan tanpa bisa dicocokkan dengan jumlah payments.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-112 — Mutasi / Peminjaman Stok Antar Cabang (Sprint 5)

```text
[DP-112] Mutasi / Peminjaman Stok Antar Cabang

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-105, DP-110. Referensi PRD: FR-MUT-001..007.

LANGKAH
1. Migrasi stock_transfers dan items; state machine sesuai PRD 3.3.
2. Konfirmasi kirim dan terima beserta kondisi.
3. Mutasi langsung oleh Owner; penanda terlambat.

ATURAN
Tolak jika unit disewa atau punya booking pada periode mutasi (sementara: sampai tanggal kembali; permanen: semua booking mendatang di cabang asal). Hanya cabang asal mengirim, hanya tujuan menerima. Transisi di luar urutan ditolak. Pengembalian mutasi sementara melewati kirim dan terima.

UJI WAJIB
- Unit ber-booking ditolak.
- Unit Dalam Mutasi tidak bisa disewa.
- Terima tanpa kirim ditolak.
- Kondisi berbeda memunculkan flag.

LARANGAN
Jangan pindahkan branch_id sebelum status diterima.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-117 — Pembatalan Booking, Refund DP & Reversal Pembayaran (Sprint 5)

```text
[DP-117] Pembatalan Booking, Refund DP & Reversal Pembayaran

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-109, DP-110. Referensi PRD: FR-POS-016; Edge #4, #15.

LANGKAH
1. Pembatalan booking, hitung refund, approval refund di luar kebijakan.
2. Reversal pembayaran.
3. Bebaskan unit dan jadwal.

ATURAN
Contoh kebijakan PRD (konfirmasi di DP-001): lebih dari 24 jam sebelum mulai refund 100%; kurang dari 24 jam DP hangus 50%. Tepat 24 jam harus diputuskan Owner. Alasan wajib. Refund dan reversal adalah entri baru.

UJI WAJIB
- Batal 25 jam dan 23 jam sebelumnya menghasilkan refund benar.
- Reversal tanpa approval ditolak.
- Unit bisa dibooking lagi setelah batal.

LARANGAN
Jangan hapus transaksi atau pembayaran.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-202 — Tutup Kasir Harian & Laporan Harian PDF (Sprint 5)

```text
[DP-202] Tutup Kasir Harian & Laporan Harian PDF

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-109, DP-117, DP-201. Referensi PRD: FR-RPT-001..003.

LANGKAH
1. Tabel daily_closings; rekap Cash, Transfer, DP, pelunasan, denda, refund.
2. Input kas fisik, catatan selisih, submit, PDF.

ATURAN
Unik per cabang dan tanggal bisnis. cash_expected = seluruh uang tunai masuk - refund/reversal tunai pada tanggal itu (modal awal laci: tanyakan Owner). Selisih tidak nol wajib catatan. Setelah submit terkunci; koreksi oleh Owner tercatat.

UJI WAJIB
- Transfer tidak masuk kas tunai.
- Selisih tanpa catatan ditolak.
- Submit kedua ditolak.
- Total laporan sama dengan jumlah payments.

LARANGAN
Jangan mengizinkan kasir mengedit angka hasil hitung.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-113 — Notifikasi In-App & Pengingat Jatuh Tempo (Sprint 5)

```text
[DP-113] Notifikasi In-App & Pengingat Jatuh Tempo

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-110, DP-112. Referensi PRD: FR-NTF-001, 002.

LANGKAH
1. Notifikasi in-app dengan badge belum dibaca.
2. Pengingat 2 jam sebelum dan saat lewat jatuh tempo.

ATURAN
Penerima mengikuti role dan cabang. Setiap kejadian hanya sekali (kunci unik). Job aman dijalankan ulang.

UJI WAJIB
- Job dijalankan dua kali tidak menggandakan notifikasi.
- Kasir tidak menerima notifikasi cabang lain.

LARANGAN
Jangan membuat WhatsApp/email di task ini.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-111 — Kode OTP Otorisasi, Perpanjangan & Partial Return (Sprint 6)

```text
[DP-111] Kode OTP Otorisasi, Perpanjangan & Partial Return

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-106, DP-110, DP-108. Referensi PRD: FR-APR-003; FR-POS-015, 017.

LANGKAH
1. Kode OTP otorisasi.
2. Perpanjangan sewa.
3. Pengembalian sebagian.

ATURAN
OTP acak, disimpan sebagai hash, 10 menit, sekali pakai, terikat transaksi dan nominal maksimum, percobaan salah dibatasi. Perpanjangan memperbarui blocked_period dalam satu transaksi. Unit yang kembali dibebaskan; sisanya tetap berjalan dendanya.

UJI WAJIB
- OTP kedaluwarsa, dipakai ulang, atau melebihi nominal ditolak.
- Perpanjangan yang bentrok ditolak.
- Partial return tidak menyelesaikan transaksi.

LARANGAN
Jangan menyimpan atau log OTP dalam bentuk asli.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-114 — Dashboard Owner Real-Time, Laporan Dasar & Audit Log (Sprint 6)

```text
[DP-114] Dashboard Owner Real-Time, Laporan Dasar & Audit Log

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-109, DP-112, DP-202. Referensi PRD: FR-RPT-004..006, 008, 009.

LANGKAH
1. Dashboard Owner semua cabang.
2. Laporan periode, keuangan, piutang dan umurnya, stok, mutasi, absensi; ekspor.
3. Halaman audit log khusus Owner.

ATURAN
Data diperbarui maksimal 1 menit. Definisikan tertulis: omzet, pendapatan, dan kas diterima adalah tiga angka berbeda. Batas hari memakai Asia/Jakarta.

UJI WAJIB
- Total laporan cocok dengan penjumlahan manual data contoh.
- Transaksi 23:59 dan 00:01 masuk hari yang benar.
- Kasir membuka audit log = 403.

LARANGAN
Jangan menghitung DP dua kali atau memasukkan transaksi batal sebagai omzet.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-118 — Keamanan, Backup & Deployment Produksi (Sprint 6)

```text
[DP-118] Keamanan, Backup & Deployment Produksi

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-002. Referensi PRD: NFR 6.1..6.3.

LANGKAH
1. Staging dan produksi terpisah, HTTPS, hardening.
2. Backup harian retensi 30 hari dan mingguan offsite.
3. Monitoring dan alert.
4. Uji restore.

ATURAN
RPO <= 24 jam, RTO <= 4 jam. Database tidak terbuka ke internet. Kunci enkripsi disimpan terpisah dari backup.

UJI WAJIB
- Restore di server kosong berhasil dan waktunya dicatat.
- Port database tidak bisa diakses dari luar.

LARANGAN
Jangan memakai data penyewa asli di staging tanpa disamarkan.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-121 — Pelindungan Data Penyewa (Persetujuan, Retensi, Hapus) (Sprint 6)

```text
[DP-121] Pelindungan Data Penyewa (Persetujuan, Retensi, Hapus)

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-106. Referensi PRD: NFR 6.1.

LANGKAH
1. Teks pemberitahuan dan pencatatan persetujuan (waktu, versi teks).
2. Pengaturan masa simpan dan job anonimisasi.
3. Alur permintaan akses, koreksi, hapus oleh Owner.
4. Daftar pertanyaan untuk peninjau hukum.

ATURAN
Masa simpan dan teks persetujuan diputuskan Owner setelah tinjauan hukum; jangan dikarang. Transaksi dan kas tidak dihapus, identitasnya dianonimkan. Semua tindakan tercatat tanpa menyalin data identitas ke log.

UJI WAJIB
- Anonimisasi menghapus identitas tetapi total laporan tidak berubah.
- Penyewa dengan sewa aktif atau tanggungan tidak dianonimkan.
- Kasir tidak bisa menjalankan penghapusan.

LARANGAN
Jangan menyatakan sistem sudah patuh UU PDP tanpa tinjauan hukum.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-115 — QA, Uji Konkurensi & UAT Printer Thermal (Sprint 6)

```text
[DP-115] QA, Uji Konkurensi & UAT Printer Thermal

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-114, DP-117. Referensi PRD: KPI 1.4.

LANGKAH
1. Test plan yang memetakan setiap FR prioritas Must ke test case.
2. Test otomatis (Jest, Playwright, k6).
3. UAT bersama Owner dan kasir; catat bug dengan tingkat keparahan.

ATURAN
Uji 20 kasir bersamaan, POS < 2 detik, cek ketersediaan < 1 detik. Test memakai database PostgreSQL asli, bukan mock.

UJI WAJIB
- Alur penuh booking sampai tutup kasir lolos.
- Uji konkurensi, denda, RBAC, printer fisik lolos.
- Tidak ada bug kritis terbuka.

LARANGAN
Jangan menonaktifkan atau melemahkan test agar lolos.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-120 — Migrasi Data Awal, Pelatihan, Masa Paralel & Go-Live (Sprint 6)

```text
[DP-120] Migrasi Data Awal, Pelatihan, Masa Paralel & Go-Live

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-115, DP-118. Referensi PRD: Risiko 8.3.

LANGKAH
1. Template CSV unit awal dan stock opname.
2. Panduan dan pelatihan Kasir & Owner.
3. Masa paralel 1-2 minggu, kriteria go/no-go, rencana rollback.

ATURAN
Data diimpor ke staging dulu dan diverifikasi per cabang. Booking yang sudah berjalan di catatan lama wajib dimasukkan sebelum go-live.

UJI WAJIB
- Jumlah dan serial number sistem cocok dengan hitung fisik.
- Kas sistem cocok dengan catatan lama selama paralel.

LARANGAN
Jangan go-live di hari ramai atau tanpa rencana rollback.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-119 — Penanganan Koneksi Putus & Lupa Tutup Kasir (Sprint 7)

```text
[DP-119] Penanganan Koneksi Putus & Lupa Tutup Kasir

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-106, DP-202. Referensi PRD: Edge #11, #13.

LANGKAH
1. Draft lokal saat offline, sinkronisasi saat online.
2. Penanda cabang Belum Tutup Kasir dan pengingat.

ATURAN
Draft offline tidak menahan unit dan tidak punya nomor nota. Jangan simpan no. identitas di browser. Cek ulang ketersediaan dan harga saat online.

UJI WAJIB
- Putus koneksi saat Simpan lalu kirim ulang tidak menggandakan transaksi.
- Unit yang sudah diambil kasir lain menampilkan konflik.

LARANGAN
Jangan cetak nota sebelum server mengonfirmasi.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-203 — Stock Opname, Bulk Import CSV & Analitik Lanjutan (Sprint 7)

```text
[DP-203] Stock Opname, Bulk Import CSV & Analitik Lanjutan

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-120. Referensi PRD: FR-STK-002, 009; FR-RPT-007; FR-NTF-003.

LANGKAH
1. Stock opname dengan approval penyesuaian.
2. Import CSV unit.
3. Laporan utilisasi dan unit terlaris.
4. Rencanakan notifikasi email/WhatsApp sebagai task terpisah.

ATURAN
Baris CSV tidak valid ditolak dengan nomor baris dan alasan; baris valid tersimpan. Stok tidak berubah sebelum Owner menyetujui. Definisikan rumus utilisasi.

UJI WAJIB
- CSV campuran valid/tidak valid sesuai harapan.
- Serial ganda dalam satu file ditolak.

LARANGAN
Jangan menimpa unit yang sudah ada.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-301 — Portal Booking Penyewa & Payment Gateway (QRIS) (Backlog)

```text
[DP-301] Portal Booking Penyewa & Payment Gateway (QRIS)

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-203. Referensi PRD: -.

LANGKAH
1. Buat rancangan dulu: API publik, katalog, booking, QRIS, webhook.
2. Minta persetujuan sebelum coding.

ATURAN
Webhook diverifikasi tanda tangannya dan idempotent. Booking belum dibayar punya batas waktu. Pakai mesin anti double booking yang sama. Cek dokumentasi resmi payment gateway terbaru.

UJI WAJIB
- Webhook ganda tidak mencatat bayar ganda.
- Signature salah ditolak.

LARANGAN
Jangan menyimpan data kartu atau kunci rahasia di frontend.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```

## DP-302 — Integrasi Akuntansi & Blacklist Lintas Cabang (Backlog)

```text
[DP-302] Integrasi Akuntansi & Blacklist Lintas Cabang

KONTEKS
Proyek DolananPoto: POS rental alat foto/video multi-cabang. Role: Owner dan Kasir. Stack: Next.js + TypeScript + Tailwind, NestJS, PostgreSQL 16, Redis. Lampirkan PRD DolananPoto v1.1; PRD adalah acuan utama.
Prasyarat (harus sudah selesai): DP-203. Referensi PRD: -.

LANGKAH
1. Buat rancangan mapping akun (COA) dan blacklist lintas cabang.
2. Minta persetujuan sebelum coding.

ATURAN
Software akuntansi dan COA harus ditentukan Owner. Blacklist hanya diputuskan Owner, beralasan, bisa dicabut, dan tercatat. Perhatikan UU PDP.

UJI WAJIB
- Jurnal seimbang debit dan kredit.
- Penyewa blacklist memunculkan peringatan di semua cabang.

LARANGAN
Jangan blacklist otomatis tanpa keputusan Owner.

CARA KERJA (WAJIB)
1. Sebelum coding: baca PRD dan kode yang ada, lalu tulis rencana, daftar file, dan hal yang ambigu. Tunggu persetujuan.
2. Jika aturan bisnis tidak ada di PRD, tanyakan. Jangan mengarang.
3. Kerjakan bertahap. Jangan mengubah hal di luar task ini.
4. Tulis test, jalankan, dan tampilkan hasil aslinya. Jangan menyatakan selesai jika belum dijalankan.
5. Laporan akhir: yang dibuat, hasil tiap uji, yang belum selesai, asumsi.
```
