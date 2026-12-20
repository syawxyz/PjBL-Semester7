# PjBL Semester 7 — Week 7

**Pengembangan Sistem Navigasi Otonom dan Kendali Ketinggian Fork pada AMR Forklift Menggunakan ROS 2**
Mitra industri: PT Integrasi Bisnis Eksekutif

## Daftar Isi

- [Logbook Minggu 7](#logbook-minggu-7)
- [Bukti Kegiatan](#bukti-kegiatan)

---

## Logbook Minggu 7

Periode 09/11/2026 s.d. 13/11/2026 (tahap Pengadaan), sesuai logbook individu DTEO ITS.

- Sen, 09/11 = Sinkronisasi dokumen dengan data PC robot: hasil uji minggu 6 dimasukkan ke logbook, DED (status T-01 sampai T-04), dan lembar uji; menyusun paket permintaan data ke PC robot dan mengolah kiriman baliknya: jejak waktu kerja (tanggal kalibrasi fork di logbook dikoreksi ke 02/11), pencocokan 42 nilai DED dengan konfigurasi robot (5 berbeda, 12 parameter baru), status git dan firmware, analisis skala gyro (koreksi 1,0068 baru diuji dengan simulasi), dan rekaman candump untuk T-03 (periode semua frame sesuai peta ID, tidak ada frame telemetry yang hilang); menyusun daftar pekerjaan minggu 7 (1,2 jam, 13.55 s/d 15.08)
- Sel, 10/11 = Persiapan uji E-stop: alat rekam dan analisis, membaca SLD; uji batal karena bus CAN robot mati (0,3 jam, 10.17 s/d 10.34)
- Sel, 10/11 = Rekaman 60 menit robot diam (SP-01, T-03): LiDAR 14,89 Hz, odometry dan IMU 30 Hz, kehilangan data maks 0,74% (1,0 jam, 12.13 s/d 13.13)
- Jum, 13/11 = Audit dokumen PjBL (Project Charter, DED, logbook) terhadap template, hasil uji, dan jejak git PC robot; temuan disusun sebagai daftar perbaikan berurutan prioritas (0,1 jam, 09.58 s/d 10.05)
- Jum, 13/11 = Menyusun desain kontroler tinggi fork di DED bagian 03 dari data uji step 02/11: model state-space dua state (konstanta waktu luncuran 0,32 s naik dan 0,065 s turun), uji controllability dan observability, syarat tanpa koreksi balik (menjelaskan 15 dari 24 step yang dikoreksi), early cut berbasis kecepatan, dan error budget SP-04 (sekitar 4,0 cm); rancangan tampilan GUI operator (Gambar 9 DED); README GitHub minggu 5 disamakan dengan logbook (0,4 jam, 10.05 s/d 10.30)
- Jum, 13/11 = [PjBL/PA, sementara] Perbaikan planner: inflation 1,70 m, footprint terukur, jaga_tapak; hitungan offline (2,5 jam, 09.48 s/d 12.49 dikurangi 0,5 jam baris 13/11 lain)
- Total = 5,5 jam

**Target minggu ini:** (1) Mengajukan revisi auto-stop dua lapis, pengesahan Project Charter (M1), dan review DED (M2) ke dosen; (2) pekerjaan lapangan: memeriksa wiring E-stop dan menguji fungsi manual fork dengan 50 perintah naik/turun (SP-08), mengulang uji putar 360° sebanyak 5 kali (SP-02), menetapkan titik ukur tinggi fork, memasang titik referensi P4 dan P5, mengukur ruang uji, lalu menguji localization (SP-06); (3) menyusun desain kendali fork dari model plant hasil uji step

**Capaian:** Sebagian: target (3) tercapai (desain kontroler tinggi fork di DED bagian 03); target (1) dan (2) belum

**Kendala dan solusi:** Pekerjaan lapangan minggu 7 belum dikerjakan; pada 10/11 robot hanya direkam 60 menit tanpa digerakkan dan uji E-stop batal karena bus CAN mati: wiring E-stop, SP-08 (50 perintah naik/turun), uji putar 360° dengan skala gyro 1,0068, titik ukur tinggi fork, titik referensi P4 dan P5, ukur ruang, dan uji localization (SP-06). Revisi auto-stop, pengesahan Project Charter (M1), dan review DED (M2) juga belum diajukan ke dosen. Solusi: dijadwalkan di awal minggu 8, dimulai dari pemeriksaan wiring E-stop sebelum forklift digerakkan. Desain kontroler menunjukkan sebaran error fork sekitar 3 cm terutama berasal dari update rate tinggi fork sekitar 0,6 s, dan early cut usulan (6,5/5,0 encoder) tidak bisa dipasang dengan deadband sekarang (3,0 encoder) karena akan menimbulkan chatter relay. Solusi: early cut berbasis kecepatan, diterapkan setelah keputusan perbaikan update rate tinggi fork; setting firmware sekarang tidak diubah.

**Rencana minggu 8:** Mengajukan revisi auto-stop dua lapis, pengesahan Project Charter (M1), dan review DED (M2) ke dosen serta mencatat arahan bimbingan; memeriksa wiring E-stop; menguji fungsi manual fork dengan 50 perintah naik/turun (SP-08) sekaligus mengukur arus pompa untuk power budget; mengulang uji putar 360° sebanyak 5 kali (SP-02); menetapkan titik ukur tinggi fork dan mengukur ulang selisih tampilan GUI terhadap meteran; memasang titik referensi P4 dan P5, mengukur ruang uji, lalu menguji localization (SP-06); memutuskan perbaikan update rate tinggi fork sebelum uji SP-04

Materi minggu sebelumnya:

- [Branch week1](https://github.com/syawxyz/PjBL-Semester7/tree/week1) = Diskusi dengan mitra, Nav2, RViz, algoritma A*, arsitektur dan skematik modul fork
- [Branch week2](https://github.com/syawxyz/PjBL-Semester7/tree/week2) = Simulasi Nav2 dan SLAM, Theta*, perakitan dan kalibrasi modul fork, CAN bus dasar dan CAN-bridge node, TF tree dan URDF, rosbag2
- [Branch week3](https://github.com/syawxyz/PjBL-Semester7/tree/week3) = CAN lanjutan dan data CAN forklift, FAST-LIO dan DLIO, Hybrid A*, desain kontrol forklift, draf DED bagian 01 sampai 03
- [Branch week4](https://github.com/syawxyz/PjBL-Semester7/tree/week4) = Driver LiDAR dan data /scan, DED bagian 04 sampai 10, flowchart, rencana pengujian, temuan desain
- [Branch week5](https://github.com/syawxyz/PjBL-Semester7/tree/week5) = Verifikasi bus CAN dan LiDAR /scan di forklift, ujian progres minggu 1 sampai 5
- [Branch week6](https://github.com/syawxyz/PjBL-Semester7/tree/week6) = Pengadaan, 02/11 s.d. 06/11 (13,6 jam)

---

## Bukti Kegiatan

Gambar bernomor sama dengan logbook.

**Gambar 7.1** (Sen, 09/11) Status uji T-01 di DED v1

![Status uji T-01 di DED v1](images/mg07-1.jpg)

**Gambar 7.2** (Sel, 10/11) SLD A-BOT, bagian driver motor dan relay

![SLD A-BOT, bagian driver motor dan relay](images/mg07-2.jpg)

**Gambar 7.3** (Sel, 10/11) Rate dan kehilangan data selama 60 menit

![Rate dan kehilangan data selama 60 menit](images/mg07-3.jpg)

**Gambar 7.4** (Jum, 13/11) daftar temuan audit 13-11-2026

![daftar temuan audit 13-11-2026](images/mg07-4.jpg)

**Gambar 7.5** (Jum, 13/11) Diagram blok dan model plant fork di DED v1

![Diagram blok dan model plant fork di DED v1](images/mg07-5.jpg)

**Gambar 7.6** (Jum, 13/11) Hasil hitungan offline planner: 30 contoh jalur bersih (kiri) dan 2 jalur yang menyentuh sel peta (kanan)

![Hasil hitungan offline planner: 30 contoh jalur bersih (kiri) dan 2 jalur yang menyentuh sel peta (kanan)](images/mg07-6.jpg)
