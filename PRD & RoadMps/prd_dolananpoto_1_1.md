# Product Requirements Document (PRD) – DolananPoto

| Atribut | Detail |
| :--- | :--- |
| **Nama Produk/Proyek** | DolananPoto |
| **Tanggal** | 30 Desember 2026 |
| **Versi** | 1.1 (Draft, menunggu persetujuan Owner) |
| **Status** | Functional Requirement |

---

## 1. Product Overview & Tujuan Bisnis

### 1.1 Latar Belakang
Bisnis rental perlengkapan fotografi/videografi (kamera, lensa, drone, proyektor, HP, paket, dan jasa fotografer) beroperasi di beberapa cabang. Pencatatan manual atau terpisah per cabang menyebabkan: stok tidak terlihat lintas cabang, sulit melacak unit dan kondisinya (pernah terjadi kehilangan stok), denda keterlambatan dihitung manual, dan laporan ke Owner tidak akurat.

### 1.2 Problem Statement
Owner tidak memiliki satu sumber data terpusat untuk memantau transaksi, kas, stok, dan absensi seluruh cabang, sementara kasir membutuhkan alat cepat untuk memproses sewa, pengembalian, denda, dan cetak nota tanpa risiko *double booking*.

### 1.3 Tujuan Produk
* Menyediakan POS sewa *end-to-end* (booking → pembayaran → pengembalian → pelunasan → nota).
* Melacak setiap unit fisik via *serial number*: lokasi cabang, status, dan riwayat kondisi.
* Mengendalikan diskon dan mutasi stok melalui *approval* Owner yang tercatat (*audit trail*).
* Mengotomatiskan perhitungan denda dan pencegahan *double booking*.
* Memberikan laporan harian dan *dashboard real-time* seluruh cabang untuk Owner.

### 1.4 Success Metrics (KPI)
| KPI | Target (6 bulan setelah go-live) |
| :--- | :--- |
| Waktu input transaksi sewa (dari pilih cabang sampai nota cetak) | $\le 3$ menit untuk item satuan |
| Kasus *double booking* unit/fotografer | $0$ |
| Laporan harian terkirim ke Owner maksimal 1 jam setelah toko tutup | $\ge 95\%$ hari operasional |
| Selisih kas yang tidak terjelaskan | $< 0,5\%$ dari total kas harian |
| Diskon yang diterapkan tanpa *approval* | $0$ |
| Waktu respons *approval* mutasi (median) | $\le 4$ jam kerja |
| Akurasi stok sistem vs fisik (*stock opname*) | $\ge 98\%$ |

### 1.5 Ruang Lingkup
* **In-scope (MVP):** manajemen cabang, kasir, stok unit & paket, jasa fotografer, POS sewa & pengembalian, DP dan pelunasan, denda otomatis, diskon dengan *approval*, mutasi antar cabang, absensi, tutup kasir harian, laporan Owner, cetak nota (thermal 58/80mm & PDF).
* **Out-of-scope (MVP):** portal/aplikasi untuk penyewa, pembayaran online/*payment gateway*, integrasi akuntansi, integrasi WhatsApp otomatis (hanya tombol kirim nota/PDF manual), aplikasi *mobile native*, perhitungan pajak kompleks.

### 1.6 Roadmap Fase
| Fase | Cakupan |
| :--- | :--- |
| **MVP (Fase 1)** | Master data, stok & *serial number*, POS sewa/kembali, denda, DP/pelunasan, diskon *approval*, pembatalan, mutasi, absensi, tutup kasir, laporan dasar, nota. **[USULAN v1.1, menunggu Owner]**: absensi & tutup kasir pindah dari Fase 2 |
| **Fase 2** | *Stock opname*, import CSV, analitik lanjutan, mode *draft offline*, penanda lupa tutup kasir |
| **Fase 3** | Portal booking penyewa, *payment gateway*/QRIS, integrasi akuntansi, *blacklist* penyewa lintas cabang |

---

## 2. User Personas & Matrix Hak Akses (RBAC)

### 2.1 Persona
**Owner – "Owner"**
* **Tujuan:** memantau seluruh cabang tanpa harus hadir, menjaga stok tidak hilang, mengendalikan diskon, memutuskan mutasi stok.
* **Pain points:** laporan manual terlambat, tidak tahu unit sedang di mana, sulit mengontrol pemberian diskon, sulit membandingkan performa cabang.
* **Kebiasaan:** mengecek dari HP/laptop, butuh ringkasan cepat dan notifikasi *approval*.

**Kasir (Admin Cabang) – "Kasir Cabang"**
* **Tujuan:** melayani penyewa cepat, tidak salah hitung denda, tidak bentrok jadwal, tutup kas tanpa selisih.
* **Pain points:** harus cek stok manual ke cabang lain, hitung denda manual, antrean di konter, nota tulis tangan.
* **Kebiasaan:** bekerja di tablet/PC konter, berinteraksi dengan penyewa via WhatsApp/telepon/langsung, menggunakan printer thermal.

### 2.2 Matrix Hak Akses
Keterangan: ✔ = diizinkan, ✖ = tidak diizinkan, (A) = perlu *approval* Owner, (C) = hanya cabang sendiri, (R) = *read-only*.

| Fitur | Owner | Kasir |
| :--- | :---: | :---: |
| Login & ubah password sendiri | ✔ | ✔ |
| Dashboard seluruh cabang (*real-time* & periode) | ✔ | ✖ |
| Dashboard ringkas cabang sendiri | ✔ | ✔ (C) |
| Tambah/edit/nonaktifkan cabang | ✔ | ✖ |
| Tambah/edit/nonaktifkan akun kasir & penempatan cabang | ✔ | ✖ |
| Tambah/edit item, unit (*serial number*), paket, tarif jasa | ✔ | ✖ |
| Ubah status unit manual (servis/rusak/hilang) | ✔ | ✔ saat pengecekan kondisi (C) |
| Lihat stok cabang sendiri | ✔ | ✔ |
| Lihat stok cabang lain | ✔ | ✔ (R) |
| Ajukan mutasi/peminjaman stok antar cabang | ✖ (Owner dapat membuat langsung) | ✔ |
| Setujui/tolak mutasi stok | ✔ | ✖ |
| Buat booking & transaksi sewa | ✔ (opsional) | ✔ (C) |
| Proses pengembalian, denda, pelunasan | ✔ (opsional) | ✔ (C) |
| Ajukan diskon | ✖ | ✔ (A) |
| Setujui/tolak diskon (atau terbitkan kode otorisasi) | ✔ | ✖ |
| Batalkan transaksi / refund DP | ✔ | ✔ pengajuan (A) |
| Cetak ulang nota | ✔ | ✔ (tercatat di *audit log*) |
| Absensi *clock-in/out* | ✖ | ✔ (C) |
| Lihat & koreksi absensi seluruh kasir | ✔ | ✖ |
| Tutup kasir harian & kirim laporan | ✖ | ✔ (C) |
| Lihat seluruh laporan & export | ✔ | ✔ laporan cabang sendiri (C) |
| Lihat *audit log* | ✔ | ✖ |

---

## 3. Functional Requirements per Modul

Prioritas menggunakan **MoSCoW**: **M** = Must, **S** = Should, **C** = Could. Setiap *requirement* memiliki *Acceptance Criteria* (AC) yang dapat diuji.

### 3.1 Manajemen Cabang & Master Data (FR-MST)
| ID | Requirement | Prioritas | Acceptance Criteria |
| :--- | :--- | :---: | :--- |
| FR-MST-001 | Owner dapat menambah dan mengedit cabang (nama, kode cabang, alamat, telepon, jam operasional, status aktif) | M | Cabang baru langsung tersedia di pilihan stok dan penempatan kasir. Kode cabang unik. Cabang nonaktif tidak bisa dipilih di transaksi baru. |
| FR-MST-002 | Owner dapat menambah, mengedit, menonaktifkan akun kasir dan menetapkan cabang penempatan | M | Password disimpan ter-hash. Kasir nonaktif tidak bisa login. Satu kasir ditempatkan pada satu cabang aktif pada satu waktu. |
| FR-MST-003 | Owner mengelola kategori (Kamera, Lensa, Drone, Proyektor, HP, Aksesori, Jasa) | M | Kategori tidak dapat dihapus jika masih memiliki item aktif. |
| FR-MST-004 | Owner mengelola tarif sewa per item: harga per hari, opsional per jam/per 12 jam, dan nominal deposit/jaminan | M | Tarif tersimpan dengan riwayat perubahan. Perubahan tarif tidak mengubah transaksi yang sudah dibuat (harga di-*snapshot*). |
| FR-MST-005 | Owner mengatur kebijakan denda: persentase/nominal per jam atau per hari, *grace period*, batas maksimum denda, aturan pembulatan | M | Parameter tersimpan global dan dapat di-*override* per kategori. Perubahan hanya berlaku untuk transaksi baru. |
| FR-MST-006 | Pengaturan template nota (logo, alamat cabang, catatan syarat sewa) | S | Pratinjau nota tersedia sebelum disimpan. |

### 3.2 Manajemen Stok (FR-STK)
| ID | Requirement | Prioritas | Acceptance Criteria |
| :--- | :--- | :---: | :--- |
| FR-STK-001 | Owner menambah item master (merek, model, kategori, tarif) dan unit fisik dengan *serial number* unik | M | *Serial number* unik secara global. Satu unit selalu terikat tepat satu cabang saat ini. |
| FR-STK-002 | Penambahan stok massal (*bulk*) via form beberapa unit atau import CSV | S | Baris tidak valid ditolak dengan pesan per baris. Baris valid tetap tersimpan. |
| FR-STK-003 | Status fisik unit: Tersedia, Disewa, Dalam Mutasi, Servis, Rusak, Hilang, Nonaktif. **[USULAN v1.1, menunggu Owner]**: ketersediaan ditentukan per rentang tanggal | M | Unit Servis, Rusak, Hilang, Nonaktif, dan Dalam Mutasi tidak dapat dipilih. Unit yang sedang Disewa boleh dibooking untuk periode yang tidak bentrok (termasuk *buffer*). Perubahan status tercatat di riwayat unit. |
| FR-STK-004 | Setiap unit memiliki riwayat: lokasi cabang, kondisi, transaksi sewa, mutasi, servis | M | Riwayat dapat dilihat per unit dan tidak dapat dihapus. |
| FR-STK-005 | Pembuatan paket/*bundling*: daftar item (kategori/model) dan harga paket per hari | M | Paket dapat berisi beberapa item. Ketersediaan paket dihitung dari ketersediaan seluruh komponen di cabang yang sama. |
| FR-STK-006 | Saat paket disewa, sistem mengunci satu unit untuk setiap komponen (dipilih kasir berdasarkan *serial number*) | M | Unit komponen tidak dapat disewa terpisah pada periode yang sama. |
| FR-STK-007 | Pencarian stok per cabang, kategori, status, dan rentang tanggal ketersediaan | M | Hasil pencarian menampilkan jumlah tersedia pada rentang tanggal yang dipilih. |
| FR-STK-008 | Kasir melihat stok cabang lain secara *read-only* (jumlah tersedia, tanpa harga modal) | M | Kasir tidak melihat tombol ubah/hapus pada stok cabang lain. |
| FR-STK-009 | *Stock opname* per cabang (hitung fisik vs sistem, selisih tercatat) | C | Selisih menghasilkan laporan dan memerlukan persetujuan Owner untuk penyesuaian. |

### 3.3 Mutasi / Peminjaman Antar Cabang (FR-MUT)
| ID | Requirement | Prioritas | Acceptance Criteria |
| :--- | :--- | :---: | :--- |
| FR-MUT-001 | Kasir mengajukan permohonan mutasi: cabang asal, unit/item, alasan, tanggal dibutuhkan, tipe (pindah permanen / pinjam sementara + tanggal kembali) | M | Pengajuan tersimpan dengan status Menunggu Persetujuan dan Owner menerima notifikasi. |
| FR-MUT-002 | Owner menyetujui atau menolak dengan catatan | M | Keputusan tercatat di *audit log* (siapa, kapan, alasan). |
| FR-MUT-003 | Alur status: Diajukan → Disetujui → Dikirim → Diterima → (Dikembalikan jika sementara); atau Ditolak/Dibatalkan | M | Status Dikirim membuat unit berstatus Dalam Mutasi dan tidak dapat disewa. Saat Diterima, lokasi unit berubah ke cabang tujuan. |
| FR-MUT-004 | Unit yang sedang disewa atau memiliki booking pada periode mutasi tidak dapat diajukan | M | Sistem menolak dengan pesan alasan konflik dan menampilkan unit alternatif. |
| FR-MUT-005 | Kasir cabang asal mengonfirmasi pengiriman dan kasir cabang tujuan mengonfirmasi penerimaan beserta kondisi | M | Selisih kondisi/jumlah saat penerimaan memunculkan *flag* untuk Owner. |
| FR-MUT-006 | Owner dapat membuat mutasi langsung tanpa pengajuan kasir | S | Tercatat sebagai mutasi oleh Owner di *audit log*. |
| FR-MUT-007 | Mutasi sementara yang melewati tanggal kembali ditandai Terlambat dan memicu notifikasi | S | Muncul di *dashboard* Owner. |

### 3.4 POS Transaksi, Pengembalian & Denda (FR-POS)
| ID | Requirement | Prioritas | Acceptance Criteria |
| :--- | :--- | :---: | :--- |
| FR-POS-001 | Kasir membuat transaksi: pilih cabang (*default* cabang tugas), cari/buat data penyewa (nama, no. HP, no. identitas, alamat, jaminan) | M | Data penyewa tersimpan dan dapat dicari ulang via no. HP. Data identitas hanya terlihat oleh *role* Owner. |
| FR-POS-002 | Kasir memilih item satuan, paket, dan/atau jasa fotografer beserta tanggal & jam mulai dan selesai | M | Sistem menghitung durasi dan subtotal otomatis berdasarkan tarif. Item tidak tersedia pada rentang tersebut tidak dapat dipilih. |
| FR-POS-003 | Pemeriksaan ketersediaan *real-time* saat input dan saat simpan | M | Jika dua kasir memilih unit yang sama bersamaan, hanya satu transaksi yang berhasil. Kasir lain menerima pesan konflik. |
| FR-POS-004 | Pembayaran Lunas atau DP; metode Cash atau Transfer (input nomor referensi/bukti transfer) | M | Minimal DP dapat dikonfigurasi (minimal 10% dari total tagihan). Total terbayar tidak boleh melebihi tagihan. |
| FR-POS-005 | Nomor nota unik dan berurutan dengan format `KODECABANG-YYMMDD-NNNN` | M | Nomor tidak pernah dipakai ulang, termasuk untuk transaksi batal. |
| FR-POS-006 | Cetak/kirim Nota Penyewaan Awal (item, *serial number*, periode, total, terbayar, sisa) | M | Tersedia format thermal 58/80mm dan PDF. Setiap cetak ulang tercatat. |
| FR-POS-007 | Status transaksi: Draft, Booking (belum diambil), Aktif (disewa), Jatuh Tempo/Terlambat, Selesai, Belum Lunas (Tanggungan), Dibatalkan | M | Perubahan status otomatis mengikuti aksi dan waktu. |
| FR-POS-008 | Pengembalian: kasir mencari via Nomor Nota (atau scan/ketik *serial number*) | M | Hanya transaksi di cabang kasir (atau ditandai lintas cabang) yang dapat diproses. |
| FR-POS-009 | Pengecekan kondisi per unit: Baik, Rusak Ringan, Rusak Berat, Hilang, beserta catatan dan foto opsional | M | Unit Baik kembali Tersedia. Rusak/Hilang mengubah status unit dan membuat denda kerusakan. |
| FR-POS-010 | Denda keterlambatan otomatis: `(waktu kembali aktual − jatuh tempo − grace period) × tarif denda`, dibulatkan sesuai kebijakan, dibatasi batas maksimum | M | Contoh uji: sewa berakhir 10:00, *grace* 60 menit, kembali 12:30, tarif denda 10% harga harian per jam, pembulatan ke atas per jam → denda 2 jam. |
| FR-POS-011 | Denda kerusakan/kehilangan diinput kasir (nominal + alasan), dapat memerlukan persetujuan Owner jika melebihi batas yang ditentukan | M | Denda di atas batas ambang menghasilkan status Menunggu Persetujuan. |
| FR-POS-012 | Perhitungan tagihan akhir: `total sewa + denda − diskon − total terbayar` | M | Rumus ditampilkan rinci pada layar dan nota. |
| FR-POS-013 | Pelunasan dengan Cash/Transfer; mendukung pembayaran parsial | M | Lunas 100% → status Selesai dan cetak Nota Akhir (Lunas). |
| FR-POS-014 | Jika masih ada sisa, cetak Nota Pembayaran Parsial dan status Belum Lunas (Tanggungan) | M | Pelunasan berikutnya dapat dilakukan dari daftar tanggungan dan mencetak nota lanjutan. |
| FR-POS-015 | Perpanjangan sewa sebelum jatuh tempo | S | Sistem mengecek bentrok dengan booking berikutnya. Jika bentrok, perpanjangan ditolak atau ditawarkan unit pengganti. |
| FR-POS-016 | Pembatalan booking dengan kebijakan *refund* DP yang dapat dikonfigurasi | S | Pembatalan memerlukan alasan. *Refund* di luar kebijakan memerlukan *approval* Owner. |
| FR-POS-017 | Pengembalian sebagian (*partial return*) | S | Item yang belum kembali tetap berstatus Disewa dan denda terus berjalan. |

### 3.5 Approval System (FR-APR)
| ID | Requirement | Prioritas | Acceptance Criteria |
| :--- | :--- | :---: | :--- |
| FR-APR-001 | Kasir mengajukan diskon (nominal atau persen) dengan alasan; transaksi berstatus Menunggu Persetujuan Diskon | M | Diskon belum diterapkan ke total sebelum disetujui. |
| FR-APR-002 | Owner menyetujui/menolak dari *dashboard* atau notifikasi | M | Keputusan dan alasan tercatat; total otomatis diperbarui jika disetujui. |
| FR-APR-003 | Alternatif: Owner menerbitkan kode otorisasi sekali pakai (OTP) yang dimasukkan kasir | S | Kode berlaku 10 menit, sekali pakai, terikat ke nomor transaksi dan nominal maksimum. |
| FR-APR-004 | Pengajuan kedaluwarsa otomatis jika tidak diproses dalam SLA (*default* 24 jam, atau saat transaksi dibatalkan) | M | Status berubah Kedaluwarsa; kasir dapat mengajukan ulang. |
| FR-APR-005 | Antrian *approval* terpusat (mutasi, diskon, denda kerusakan besar, *refund*) | M | Daftar dapat difilter per jenis, cabang, dan status. |
| FR-APR-006 | Batas diskon otomatis tanpa *approval* (opsional, *default* 0%) | C | Dapat dikonfigurasi Owner. |

### 3.6 Absensi Kasir (FR-ABS)
| ID | Requirement | Prioritas | Acceptance Criteria |
| :--- | :--- | :---: | :--- |
| FR-ABS-001 | *Clock-in* dan *clock-out* harian di cabang penempatan | M | Waktu dicatat di server (bukan jam perangkat); satu kasir hanya punya satu sesi aktif. |
| FR-ABS-002 | Transaksi hanya dapat diproses setelah *clock-in* | M | Kasir belum *clock-in* diarahkan ke halaman absensi. |
| FR-ABS-003 | Lupa *clock-out*: sesi otomatis ditutup saat tutup kasir atau tengah malam dan ditandai Perlu Koreksi | M | Owner dapat mengoreksi dengan alasan tercatat. |
| FR-ABS-004 | Validasi lokasi (IP kantor atau geolokasi) | C | Dapat diaktifkan per cabang. |
| FR-ABS-005 | Rekap absensi (jam kerja, keterlambatan) per kasir per periode | S | Ekspor CSV/PDF. |

### 3.7 Tutup Kasir Harian & Laporan (FR-RPT)
| ID | Requirement | Prioritas | Acceptance Criteria |
| :--- | :--- | :---: | :--- |
| FR-RPT-001 | Tutup kasir: sistem menampilkan total penerimaan Cash dan Transfer, DP, pelunasan, denda, *refund* | M | Kasir menginput kas fisik; sistem menghitung selisih. |
| FR-RPT-002 | Selisih kas wajib diberi catatan; selisih di atas ambang ditandai untuk Owner | M | Tidak bisa dikirim jika catatan kosong saat ada selisih. |
| FR-RPT-003 | Kirim Laporan Harian ke Owner (tersimpan di sistem + notifikasi, PDF) | M | Setelah dikirim, laporan terkunci; koreksi lewat Owner. |
| FR-RPT-004 | Tampilan Owner: *dashboard real-time* seluruh cabang (omzet hari ini, transaksi aktif, jatuh tempo, stok tersedia/disewa, tanggungan) | M | Data diperbarui paling lambat 1 menit. |
| FR-RPT-005 | Laporan periode: harian, mingguan, bulanan, per cabang, per kasir, per kategori | M | Ekspor PDF dan Excel/CSV. |
| FR-RPT-006 | Laporan keuangan: pendapatan sewa, jasa, denda, diskon, metode bayar | M | Total laporan sama dengan jumlah transaksi sumber. |
| FR-RPT-007 | Laporan utilisasi unit dan unit terlaris | S | Persentase hari tersewa per unit. |
| FR-RPT-008 | Laporan piutang/tanggungan dan umur tanggungan | M | Daftar penyewa dengan sisa bayar dan lama tunggakan. |
| FR-RPT-009 | Laporan stok, mutasi, dan absensi seluruh cabang | M | Filter cabang dan periode. |

### 3.8 Notifikasi (FR-NTF)
| ID | Requirement | Prioritas | Acceptance Criteria |
| :--- | :--- | :---: | :--- |
| FR-NTF-001 | Notifikasi *in-app*: pengajuan *approval* baru, keputusan *approval*, laporan harian masuk, mutasi dikirim/diterima | M | *Badge* jumlah belum dibaca. |
| FR-NTF-002 | Pengingat jatuh tempo pengembalian (2 jam sebelum dan saat lewat) | S | Muncul di *dashboard* kasir. |
| FR-NTF-003 | Notifikasi email/WhatsApp ke Owner | C | Fase 2. |

---

## 4. User Flow & Edge Cases

### 4.1 Flow Transaksi Sewa
1. Kasir *clock-in*, lalu memilih menu **Transaksi Baru** dan memilih cabang (*default* cabang tugas).
2. Kasir mencari atau membuat data penyewa (nama, no. HP, no. identitas, jaminan).
3. Kasir memilih tanggal/jam mulai dan selesai, lalu menambahkan item satuan, paket, dan/atau jasa fotografer.
4. Sistem memeriksa ketersediaan; unit yang bentrok disembunyikan atau diberi tanda **Tidak Tersedia**.
5. Sistem menghitung subtotal dan total.
6. Jika ada diskon: kasir mengajukan diskon, status **Menunggu Persetujuan Diskon**, Owner menyetujui/menolak atau menerbitkan kode otorisasi, lalu total diperbarui.
7. Penyewa memilih Lunas atau DP dan metode Cash/Transfer; kasir menginput pembayaran (nomor referensi untuk transfer).
8. Sistem mengunci unit (atomik), membuat nomor nota, dan mengubah status transaksi menjadi **Booking** atau **Aktif**.
9. Kasir mencetak atau mengirim **Nota Penyewaan Awal**.

### 4.2 Flow Pengembalian & Pelunasan
1. Penyewa datang mengembalikan barang; kasir memasukkan **Nomor Nota**.
2. Sistem menampilkan item, periode sewa, dan status pembayaran.
3. Kasir memeriksa kondisi tiap unit (Baik, Rusak Ringan, Rusak Berat, Hilang) dan mencatat catatan/foto.
4. Sistem menghitung denda keterlambatan otomatis; kasir menambahkan denda kerusakan/kehilangan bila ada (di atas ambang → menunggu *approval* Owner).
5. Sistem menampilkan $\text{Tagihan Akhir} = \text{total sewa} + \text{denda} - \text{diskon} - \text{terbayar}$.
6. Penyewa membayar; jika lunas 100%: status **Selesai**, unit Baik kembali **Tersedia**, cetak **Nota Akhir (Lunas)**.
7. Jika belum lunas: cetak **Nota Pembayaran Parsial**, status **Belum Lunas (Tanggungan)**, masuk daftar piutang.

### 4.3 Flow Mutasi Stok
1. Kasir cabang peminta melihat stok cabang lain dan memilih unit → mengisi tanggal butuh, tipe (permanen/sementara), alasan → **Diajukan**.
2. Owner menerima notifikasi → **Setujui** atau **Tolak** (dengan catatan).
3. Jika disetujui: kasir cabang asal mengonfirmasi pengiriman → unit berstatus **Dalam Mutasi**.
4. Kasir cabang tujuan mengonfirmasi penerimaan dan kondisi → lokasi unit berubah, status **Tersedia**.
5. Untuk mutasi sementara: pada tanggal kembali, alur dibalik; jika terlambat, ditandai **Terlambat**.

### 4.4 Flow Approval Diskon
1. Kasir mengisi nominal/persen dan alasan → transaksi ditahan (diskon belum berlaku).
2. Owner menyetujui dari *dashboard* atau menerbitkan kode otorisasi sekali pakai.
3. Disetujui: total diperbarui dan tercatat di *audit log*. Ditolak/Kedaluwarsa: total tetap, kasir dapat melanjutkan tanpa diskon atau mengajukan ulang.

### 4.5 Edge Cases
| # | Skenario | Penanganan |
| :--- | :--- | :--- |
| 1 | Konflik jadwal booking (unit atau fotografer sama, tanggal bertumpuk) | Cek ketersediaan berbasis rentang waktu: dua rentang bentrok jika $\text{mulai}_A < \text{selesai}_B$ dan $\text{selesai}_A > \text{mulai}_B$ (ditambah *buffer* persiapan/pembersihan, *default* 2 jam `[ASUMSI]`). Penguncian pada level database (transaksi + *constraint/row lock*) agar dua kasir tidak lolos bersamaan; kasir kedua menerima pesan konflik dan saran unit/slot alternatif. |
| 2 | Unit sedang dimutasi atau disewa saat ada permintaan baru | Unit Dalam Mutasi tidak dapat dipilih. Unit Disewa hanya ditolak jika periode bentrok **[USULAN v1.1, menunggu Owner]**. Unit yang terlambat kembali tidak dapat diambil penyewa baru, dan booking berikutnya ditandai perlu unit pengganti. Mutasi unit yang punya booking pada periode tersebut ditolak dengan alasan. |
| 3 | Perpanjangan sewa | Cek bentrok dengan booking berikutnya; jika bentrok, tawarkan unit pengganti atau tolak. Tambahan biaya dihitung dan dibayar saat perpanjangan atau saat pengembalian. |
| 4 | Pembatalan booking | *Refund* DP mengikuti kebijakan (contoh: $>24$ jam sebelum mulai = *refund* 100%, $<24$ jam = DP hangus 50%); *refund* di luar kebijakan butuh *approval* Owner; semua tercatat di *audit log*. |
| 5 | Denda otomatis (telat) | Sistem menghitung dari jatuh tempo + *grace period*; denda dibatasi maksimum; nominal terhitung dan formulanya ditampilkan rinci. Kasir tidak dapat mengubah denda otomatis tanpa alasan; perubahan wajib *approval* Owner. |
| 6 | Barang rusak/hilang | Kasir mengubah kondisi unit, input nominal denda dan foto; unit otomatis berstatus Servis/Rusak/Hilang sehingga tidak dapat disewa; denda melebihi ambang menunggu *approval* Owner. |
| 7 | Pengembalian sebagian (paket atau multi-item) | Item yang kembali dibebaskan; item lain tetap Disewa dan denda terus berjalan; transaksi baru Selesai setelah seluruh item kembali dan lunas. |
| 8 | Penyewa belum melunasi tanggungan | Transaksi tetap Belum Lunas dan masuk laporan piutang; sistem memberi peringatan pada transaksi berikutnya dengan penyewa yang sama dan dapat memblokir (*blacklist* ringan) atas keputusan Owner. |
| 9 | Diskon ditolak/kedaluwarsa saat menunggu *approval* | Transaksi kembali ke harga normal; kasir memilih lanjut tanpa diskon atau menunggu; booking tidak hilang. |
| 10 | Kasir lupa *clock-out* | Sesi ditutup otomatis saat tutup kasir atau pukul 23:59 dan ditandai Perlu Koreksi; Owner mengoreksi dengan alasan. |
| 11 | Kasir lupa tutup kasir | Dashboard Owner menandai cabang Belum Tutup Kasir; transaksi hari berikutnya diingatkan menutup hari sebelumnya terlebih dahulu. |
| 12 | Selisih kas saat tutup hari | Selisih wajib diberi catatan; di atas ambang ditandai merah untuk Owner; laporan terkunci setelah dikirim, koreksi via Owner dengan *audit log*. |
| 13 | Koneksi internet terputus saat transaksi | *Draft* transaksi disimpan lokal di browser; tombol Simpan dinonaktifkan sampai koneksi kembali; ketersediaan dicek ulang saat sinkronisasi; cetak nota *offline* tidak diizinkan untuk transaksi belum tersimpan di server. |
| 14 | Pergantian kasir di tengah transaksi | Transaksi dicatat atas kasir pembuat; kasir lain dapat memproses pengembalian dan tercatat sebagai kasir pengembalian. |
| 15 | Salah input pembayaran | Pembayaran tidak dapat dihapus; dikoreksi dengan entri pembalik (*reversal*) yang membutuhkan *approval* Owner. |

---

## 5. Rancangan Skema Database

Database relasional (**PostgreSQL** direkomendasikan). Seluruh tabel memiliki `created_at`, `updated_at`; tabel transaksional memakai *soft delete*. Nominal uang disimpan sebagai `integer` (rupiah) atau `numeric(14,2)`.

### 5.1 Relasi Utama (ERD Tekstual)
* `branches` 1 → N `users` (kasir ditempatkan di cabang)
* `branches` 1 → N `item_units` (lokasi unit saat ini)
* `items` 1 → N `item_units`; `categories` 1 → N `items`
* `bundles` 1 → N `bundle_items` → `items`
* `customers` 1 → N `rentals`; `branches` 1 → N `rentals`; `users` (kasir) 1 → N `rentals`
* `rentals` 1 → N `rental_lines` (`item_unit` / `bundle` / `service`)
* `rentals` 1 → N `payments`; `rentals` 1 → N `penalties`
* `rentals` 1 → N `approvals` (diskon, denda, *refund*)
* `stock_transfers` 1 → N `stock_transfer_items` → `item_units`; `stock_transfers` → `branches` (asal & tujuan)
* `users` 1 → N `attendances`; `branches` 1 → N `daily_closings`
* `photographers` 1 → N `photographer_schedules` → `rental_lines`
* `audit_logs` mencatat aksi seluruh entitas (polimorfik: `entity_type`, `entity_id`)

### 5.2 Tabel Utama

**`users`**
| Kolom | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `uuid PK` | |
| `name` | `varchar(100)` | |
| `email` / `username` | `varchar(100)` | unik |
| `password_hash` | `varchar(255)` | bcrypt/argon2 |
| `role` | `enum(owner, cashier)` | |
| `branch_id` | `uuid FK branches` | null untuk owner (indeks) |
| `is_active` | `boolean` | |

* **`branches`**: `id PK`, `code` (unik), `name`, `address`, `phone`, `open_time`, `close_time`, `is_active`.
* **`categories`**: `id PK`, `name` (unik), `type enum(unit, service)`.
* **`items`**: `id PK`, `category_id FK`, `brand`, `model`, `name`, `daily_rate`, `hourly_rate` (null), `deposit_amount`, `is_active`.
* **`item_units`**: `id PK`, `item_id FK`, `serial_number` (unik global), `branch_id FK` (lokasi saat ini), `status enum(available, rented, in_transfer, service, damaged, lost, inactive)`, `condition_note`, `purchase_date`, `purchase_price`. Indeks: `(branch_id, status)`, `(item_id, status)`.
* **`bundles`**: `id PK`, `name`, `daily_rate`, `is_active`.
* **`bundle_items`**: `id PK`, `bundle_id FK`, `item_id FK`, `qty`. Unik `(bundle_id, item_id)`.
* **`photographers`**: `id PK`, `name`, `phone`, `hourly_rate`, `session_rate`, `is_active`.
* **`photographer_schedules`**: `id PK`, `photographer_id FK`, `rental_line_id FK`, `start_at`, `end_at`, `location`, `status enum(booked, ongoing, done, cancelled)`. *Constraint exclusion* pada `(photographer_id, tstzrange(start_at, end_at))` untuk status aktif.
* **`customers`**: `id PK`, `name`, `phone` (indeks), `id_number` (terenkripsi), `id_type`, `address`, `notes`, `is_blacklisted`.
* **`rentals`**: `id PK`, `invoice_no` (unik), `branch_id FK`, `customer_id FK`, `cashier_id FK`, `start_at`, `end_at`, `returned_at` (null), `status enum(draft, booked, active, overdue, completed, outstanding, cancelled)`, `subtotal`, `discount_amount`, `penalty_total`, `grand_total`, `paid_total`, `balance_due`, `collateral_note`, `cancel_reason`. Indeks: `invoice_no`, `(branch_id, status)`, `(start_at, end_at)`.
* **`rental_lines`**: `id PK`, `rental_id FK`, `line_type enum(unit, bundle, service)`, `item_unit_id FK` (null), `bundle_id FK` (null), `photographer_id FK` (null), `unit_price` (snapshot), `qty`, `start_at`, `end_at`, `line_total`, `return_status enum(pending, returned, damaged, lost)`, `return_condition`, `return_note`, `returned_at`. Untuk paket, dibuat satu baris per unit komponen dengan `bundle_group_id` yang sama. Indeks `(item_unit_id, start_at, end_at)` untuk pengecekan bentrok. Ditambah `is_blocking` (boolean) dan `blocked_period` (`tstzrange` `[)` termasuk *buffer*).
* **`payments`**: `id PK`, `rental_id FK`, `type enum(down_payment, full, settlement, refund, reversal)`, `method enum(cash, transfer)`, `amount`, `reference_no`, `proof_url`, `paid_at`, `cashier_id FK`, `receipt_type enum(initial, partial, final)`.
* **`penalties`**: `id PK`, `rental_id FK`, `rental_line_id FK` (null), `type enum(late, damage, lost)`, `amount`, `calc_detail` (`jsonb`: jam telat, tarif, grace), `reason`, `status enum(auto, pending_approval, approved, rejected)`, `approved_by FK users` (null).
* **`approvals`**: `id PK`, `type enum(discount, penalty, refund, payment_reversal)`, `rental_id FK`, `requested_by FK`, `requested_value`, `reason`, `status enum(pending, approved, rejected, expired)`, `decided_by FK`, `decided_at`, `decision_note`, `expires_at`, `auth_code_hash` (null), `auth_code_used_at` (null).
* **`stock_transfers`**: `id PK`, `request_no` (unik), `from_branch_id FK`, `to_branch_id FK`, `type enum(permanent, temporary)`, `needed_date`, `return_due_date` (null), `reason`, `status enum(requested, approved, rejected, shipped, received, returned, cancelled)`, `requested_by FK`, `decided_by FK`, `decided_at`, `decision_note`.
* **`stock_transfer_items`**: `id PK`, `transfer_id FK`, `item_unit_id FK`, `condition_sent`, `condition_received`.
* **`attendances`**: `id PK`, `user_id FK`, `branch_id FK`, `clock_in_at`, `clock_out_at` (null), `status enum(normal, needs_correction, corrected)`, `correction_note`, `corrected_by FK`. Unik parsial: satu sesi aktif per user (`clock_out_at IS NULL`).
* **`daily_closings`**: `id PK`, `branch_id FK`, `cashier_id FK`, `business_date`, `cash_expected`, `cash_actual`, `cash_difference`, `transfer_total`, `total_revenue`, `difference_note`, `status enum(draft, submitted, corrected)`, `submitted_at`. Unik `(branch_id, business_date)`.
* **`audit_logs`**: `id PK`, `actor_id FK`, `action`, `entity_type`, `entity_id`, `old_value` (`jsonb`), `new_value` (`jsonb`), `ip_address`, `created_at`. *Append-only* (tanpa UPDATE/DELETE via *permission* database).
* **`invoice_counters`**: `branch_id`, `business_date`, `last_number`. Unik `(branch_id, business_date)`.
* **`penalty_policies`**: `id PK`, `category_id` (null = global), `rate_type`, `rate`, `grace_minutes`, `rounding`, `max_amount`.
* **`settings`**: `key`, `value` (minimal DP, *buffer*, ambang denda, ambang selisih kas, batas diskon).

### 5.3 Strategi Pencegahan Double Booking
* Tabel `rental_lines` menyimpan `start_at` dan `end_at` per unit; transaksi berstatus aktif (`booked`, `active`, `overdue`) dianggap memblokir unit.
* Pengecekan bentrok saat simpan dilakukan dalam satu transaksi database dengan penguncian baris unit (`SELECT ... FOR UPDATE`) **dan** *exclusion constraint* pada `(item_unit_id, blocked_period)` untuk baris `is_blocking`. *Constraint* tidak dapat membaca status dari tabel `rentals`, sehingga penanda disimpan di `rental_lines`.
* Kegagalan *constraint* dikembalikan ke UI sebagai pesan konflik yang ramah beserta alternatif unit.
* Hal yang sama berlaku untuk `photographer_schedules`.

---

## 6. Non-Functional Requirements

### 6.1 Keamanan
* Autentikasi username/email + password; password di-hash (argon2/bcrypt); kebijakan password minimum 8 karakter; opsional 2FA untuk Owner.
* Session/token dengan masa berlaku (misal 8 jam kasir) dan logout otomatis saat tidak aktif 30 menit.
* RBAC ditegakkan di server (bukan hanya menyembunyikan menu); kasir hanya dapat memodifikasi data cabangnya.
* Data identitas penyewa (no. KTP, foto jaminan) dienkripsi saat disimpan dan hanya ditampilkan sebagian (*masking*) kecuali untuk Owner.
* HTTPS wajib; proteksi CSRF, XSS, SQL injection; *rate limiting* pada login.
* Kepatuhan pelindungan data pribadi (UU PDP) `[ASUMSI, perlu tinjauan hukum]`: pemberitahuan dan persetujuan penyewa dicatat saat data dibuat, masa simpan data identitas ditetapkan Owner, permintaan akses/koreksi/penghapusan dapat diproses, dan riwayat transaksi yang wajib disimpan dianonimkan alih-alih dihapus.

### 6.2 Audit Log Immutable
* Mencatat: *approval*/penolakan diskon, denda, *refund*, mutasi, perubahan tarif, perubahan status unit, pembatalan transaksi, *reversal* pembayaran, cetak ulang nota, koreksi absensi dan laporan, login gagal.
* Setiap entri berisi aktor, waktu server, nilai sebelum/sesudah, IP. Tidak dapat diubah atau dihapus oleh aplikasi; hanya Owner yang dapat melihat dan mengekspor.

### 6.3 Performa & Ketersediaan
* Halaman POS dimuat $< 2$ detik pada koneksi 4G; pengecekan ketersediaan $< 1$ detik.
* Mendukung minimal 20 kasir bersamaan dan 20 cabang pada MVP; dapat ditingkatkan tanpa perombakan arsitektur.
* Ketersediaan target $99,5\%$ pada jam operasional.
* Backup database harian otomatis (retensi 30 hari) dan backup mingguan *offsite*; RPO $\le 24$ jam, RTO $\le 4$ jam.

### 6.4 Cetak Nota
* Format thermal 58mm dan 80mm (CSS `@page` khusus/ESC-POS via browser print atau *bridge*) serta PDF A5/A4.
* Nota memuat nomor nota, cabang, kasir, data penyewa, rincian item + *serial number*, periode, tarif, diskon, denda, total, terbayar, sisa, QR/barcode nomor nota, syarat sewa.
* Tiga jenis nota: Awal, Parsial, Akhir (Lunas). Cetak ulang diberi *watermark* **SALINAN** dan tercatat di *audit log*.

### 6.5 Usability, Responsivitas, Kompatibilitas
* Responsif untuk tablet dan desktop (kasir) dan HP (Owner/*dashboard*).
* Browser: Chrome, Edge, Safari, Firefox dua versi terakhir.
* Seluruh teks dalam Bahasa Indonesia; format Rupiah dan zona waktu WIB per cabang.

---

## 7. Rekomendasi Tech Stack & Arsitektur

| Lapisan | Rekomendasi | Alasan |
| :--- | :--- | :--- |
| **Frontend** | React/Next.js + TypeScript + Tailwind | Komponen UI cepat, PWA untuk tablet |
| **Backend** | Node.js (NestJS) atau Laravel | Ekosistem matang, RBAC dan validasi mudah |
| **Database** | PostgreSQL | *Exclusion constraint* untuk anti *double booking*, `jsonb` untuk audit |
| **Cache & Queue** | Redis | Antrian notifikasi dan laporan |
| **Storage** | S3-compatible | Foto kondisi unit dan bukti transfer |
| **Hosting** | VPS/Cloud (Docker) di region Indonesia/Singapura | Latensi rendah, backup terkelola |
| **Cetak thermal** | `window.print()` dengan CSS thermal; opsi WebUSB/QZ Tray untuk ESC/POS | Mendukung printer 58/80mm tanpa aplikasi tambahan |
| **Monitoring** | Sentry + log terpusat | Deteksi *error* produksi |

**Arsitektur:** SPA/PWA → REST API (JWT/session) → PostgreSQL; *job scheduler* untuk status terlambat, kedaluwarsa *approval*, pengingat, dan *auto-close* absensi.

---

## 8. Lampiran

### 8.1 Template Nota
* **Nota Penyewaan Awal:** logo & nama cabang · nomor nota · tanggal · kasir · nama & no. HP penyewa · daftar item (nama, *serial number*, tarif, durasi, subtotal) · diskon · total · DP/terbayar & metode · sisa tagihan · periode sewa & jatuh tempo · syarat & denda · QR nomor nota.
* **Nota Pembayaran Parsial:** nomor nota · ringkasan tagihan (sewa + denda − diskon) · riwayat pembayaran · pembayaran saat ini · sisa tanggungan · tanggal jatuh tempo pelunasan.
* **Nota Akhir (Lunas):** nomor nota · rincian akhir (sewa, denda telat, denda kerusakan, diskon) · total bayar · kondisi barang saat kembali · tanda **LUNAS** · tanggal selesai.

### 8.2 Template Laporan Harian
* **Header:** cabang, tanggal, kasir, jam *clock-in/out*.
* **Ringkasan:** jumlah transaksi baru, pengembalian, transaksi aktif, jatuh tempo/terlambat.
* **Keuangan:** DP, pelunasan, denda, *refund*, diskon; total Cash dan Transfer; kas diharapkan vs kas aktual; selisih + catatan.
* **Stok:** unit keluar/masuk, unit rusak/hilang, mutasi hari ini.
* **Tanggungan:** daftar transaksi Belum Lunas.
* **Catatan kasir.**

### 8.3 Risiko & Mitigasi
| Risiko | Dampak | Mitigasi |
| :--- | :--- | :--- |
| *Double booking* akibat input bersamaan | Penyewa kecewa, kerugian reputasi | *Constraint* database + transaksi atomik + uji konkurensi |
| Kasir menyalahgunakan diskon/denda | Kebocoran pendapatan | *Approval* Owner, kode OTP sekali pakai, *audit log* |
| Koneksi internet tidak stabil di cabang | Transaksi terhambat | *Draft* lokal, validasi ulang saat *online*, rencana mode *offline* di fase lanjut |
| *Serial number* tidak konsisten | Stok tidak akurat | *Stock opname* berkala |
| Printer thermal tidak kompatibel | Nota gagal cetak | Uji pada model printer target sejak awal, *fallback* PDF |
| Resistensi pengguna terhadap sistem baru | Adopsi rendah | Pelatihan singkat, UI sederhana, masa paralel dengan pencatatan lama |
| Kebocoran data identitas penyewa | Risiko hukum | Enkripsi, *masking*, pembatasan akses |

### 8.4 Persetujuan dan Catatan Revisi
| Keputusan Review Owner | Catatan |
| :--- | :--- |
| ☐ Disetujui &nbsp; ☐ Disetujui dengan revisi &nbsp; ☐ Perlu perubahan ide | |
| **Tanggal review** | |

---

## 9. Keputusan Menunggu Owner
| # | Pertanyaan | Usulan | Keputusan |
| :--- | :--- | :--- | :--- |
| 1 | Absensi & Tutup Kasir masuk MVP? | Ya | |
| 2 | Unit yang sedang disewa boleh dibooking untuk tanggal lain? | Ya, jika tidak bentrok | |
| 3 | *Refund* jika batal tepat 24 jam sebelum mulai? | 100% | |
| 4 | Ambang denda kerusakan yang butuh *approval*? | Ditentukan Owner | |
| 5 | Ambang selisih kas yang ditandai merah? | Ditentukan Owner | |
| 6 | Pembulatan durasi sewa (contoh 25 jam)? | Ditentukan Owner, sesuai tarif per jam/12 jam | |
| 7 | Modal awal laci ikut dihitung saat tutup kasir? | Dicatat terpisah, tidak dihitung pendapatan | |
| 8 | Masa simpan data identitas penyewa? | Ditentukan setelah tinjauan hukum | |

## 10. Riwayat Revisi
| Versi | Perubahan |
| :--- | :--- |
| 1.0 | Draft awal (14 November 2026) |
| 1.1 | Usulan: fase absensi & tutup kasir, ketersediaan per rentang tanggal, kolom anti *double booking*, tabel pengaturan, pelindungan data |
