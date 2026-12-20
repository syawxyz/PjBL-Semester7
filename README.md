# PjBL Semester 7 — Week 10

**Pengembangan Sistem Navigasi Otonom dan Kendali Ketinggian Fork pada AMR Forklift Menggunakan ROS 2**
Mitra industri: PT Integrasi Bisnis Eksekutif

## Daftar Isi

- [Logbook Minggu 10](#logbook-minggu-10)
- [Bukti Kegiatan](#bukti-kegiatan)

---

## Logbook Minggu 10

Periode 30/11/2026 s.d. 04/12/2026 (tahap Implementasi), sesuai logbook individu DTEO ITS.

- Rab, 02/12 = Uji E-stop GUI 10 kali saat robot otonom 0,16 m/s: berhenti 0,34–0,46 s (0,2 jam, 15.25 s/d 15.39)
- Rab, 02/12 = Validasi LiDAR sebagai acuan waktu henti; uji E-stop fisik 3 kali: berhenti 0,18–0,32 s; perbaikan odometry sesudah STM32 boot ulang (0,7 jam, 16.33 s/d 17.17)
- Rab, 02/12 = Uji akurasi localization: lakban 5 titik dan pasangan botol; sisi timur 2–4 cm, sisi barat 14–18 cm (1,5 jam, 18.25 s/d 19.55)
- Rab, 02/12 = Uji tinggi fork: putaran 1 SP-03 (+2,4 cm), koreksi offset 18,64 → 16,22 cm, 10 target acak SP-04 maks 2,5 cm (0,7 jam, 20.05 s/d 20.45)
- Sel–Rab, 01–02/12 = Audit progres; pembaruan Kurva S, LHP v1, logbook v10, DED v1, dan Project Charter revisi 9 (1,8 jam)
- Kam, 03/12 = Cek kemiringan LiDAR; pemetaan ulang peta_2026-12-03 (sisi barat dan selatan ruang ternyata barang yang bergeser, bukan tembok); mutu peta: tebal dinding median 10 cm, kabur 13,6% (1,2 jam, 08.48 s/d 10.00)
- Kam, 03/12 = Uji botol B2 di peta baru: scan cocok 93% < 10 cm, pose terbaik 2 cm / 1°; acuan meteran 10 cm sehingga error 27 cm / 7° belum dapat dinilai (0,8 jam, 10.00 s/d 10.45)
- Kam, 03/12 = SP-03 putaran 2 dengan rumus 16,22: 10 dari 11 titik < 2 cm, titik 90 cm naik +2,4 cm (0,1 jam, 10.45 s/d 10.52)
- Kam, 03/12 = SP-08 fungsi manual 50 perintah lewat remote: 50 dari 50 berhasil (26 naik, 24 turun) (0,1 jam, 10.52 s/d 10.57)
- Kam, 03/12 = [PjBL/PA, sementara] Uji policy RL di peta baru, rute A–B–C 3 putaran: 9 dari 9 tiba 9–12 cm (bukan uji SP-05) (0,3 jam, 11.18 s/d 11.36)
- Kam, 03/12 = Analisis kiriman balik PC robot; pembaruan Kurva S, LHP v1, LAK v1, logbook v10, poster v1 (1,0 jam 14.15 s/d 15.15))
- Jum, 04/12 = Membahas tanggapan PC robot atas paket 03b (early cut ditunda, patch CAN-bridge dengan switch on/off, cadangan firmware sebelum flash). Keputusan standar SP: SP-03, SP-05, SP-07, SP-09 tetap revisi 9; target SP-02 dan metode SP-06 diajukan lewat CR-04 (Charter revisi 10). Panduan uji operator (PDF) dan paket ekspor_pjbl_2026-12-04 disalin ke PC robot, checksum cocok (0,9 jam 09.01 s/d 09.52))
- Jum, 04/12 = Uji robot: alat acuan dua dinding untuk SP-06 (validasi bag 3/12), SP-05 seri pertama dengan heading follower di peta_2026-12-03: 12 dari 25 tiba ≤ 15 cm (tidak memenuhi); SP-06 metode usulan CR-04 18 dari 19 sampel ≤ 10 cm dan ≤ 3°. Analisis penyebab (ujung path Smac di pusat sel) dan simulasi perbaikan (2,3 jam 10.03 s/d 12.18 dan 11.15 s/d 11.47))
- Total = 11,6 jam

**Target minggu ini:** (1) Uji E-stop; (2) SP-03 dan SP-04 dengan titik ukur bertanda; (3) percobaan SP-06; (4) pembaruan dokumen

**Capaian:** Sebagian: SP-04 dan SP-08 tercapai; SP-03 10 dari 11 titik; E-stop 3 dari 5; SP-05 seri pertama 12 dari 25; SP-06 18 dari 19 (metode usulan CR-04)

**Kendala dan solusi:** E-stop fisik ternyata memutus daya STM32 sehingga odometry melompat sesudah boot ulang; diperbaiki di PC robot. Localization sisi barat meleset 10–18 cm; pemetaan ulang 03/12 menunjukkan sisi barat dan selatan berupa barang yang bergeser, bukan tembok, sehingga acuan meteran hanya 10 cm dan SP-06 belum dapat dinilai. Titik 90 cm naik SP-03 terbaca +2,4 cm. Pompa saat E-stop, watchdog, SP-02, dan ukur daya belum. Solusi: titik referensi dari tembok permanen; ukur ulang titik 80–100 cm dengan foto; lengkapi uji E-stop dengan pompa.

**Rencana minggu 11:** Sesi uji paket 04/12: cadangan firmware (A0), patch CAN-bridge dan watchdog 1,2 s dengan uji emas, SP-03 putaran 3 dan 4, SP-09 (E-stop dengan pompa, watchdog, arming, kecepatan), SP-05 20 percobaan beserta data SP-06, SP-07 10 siklus; kirim pesan CR-02 dan CR-04 ke dosen

Materi minggu sebelumnya:

- [Branch week1](https://github.com/syawxyz/PjBL-Semester7/tree/week1) = Diskusi dengan mitra, Nav2, RViz, algoritma A*, arsitektur dan skematik modul fork
- [Branch week2](https://github.com/syawxyz/PjBL-Semester7/tree/week2) = Simulasi Nav2 dan SLAM, Theta*, perakitan dan kalibrasi modul fork, CAN bus dasar dan CAN-bridge node, TF tree dan URDF, rosbag2
- [Branch week3](https://github.com/syawxyz/PjBL-Semester7/tree/week3) = CAN lanjutan dan data CAN forklift, FAST-LIO dan DLIO, Hybrid A*, desain kontrol forklift, draf DED bagian 01 sampai 03
- [Branch week4](https://github.com/syawxyz/PjBL-Semester7/tree/week4) = Driver LiDAR dan data /scan, DED bagian 04 sampai 10, flowchart, rencana pengujian, temuan desain
- [Branch week5](https://github.com/syawxyz/PjBL-Semester7/tree/week5) = Verifikasi bus CAN dan LiDAR /scan di forklift, ujian progres minggu 1 sampai 5
- [Branch week6](https://github.com/syawxyz/PjBL-Semester7/tree/week6) = Pengadaan, 02/11 s.d. 06/11 (13,6 jam)
- [Branch week7](https://github.com/syawxyz/PjBL-Semester7/tree/week7) = Pengadaan, 09/11 s.d. 13/11 (5,5 jam)
- [Branch week8](https://github.com/syawxyz/PjBL-Semester7/tree/week8) = Evaluasi tengah, 16/11 s.d. 20/11, milestone M3 Evaluasi tengah semester (2,6 jam)
- [Branch week9](https://github.com/syawxyz/PjBL-Semester7/tree/week9) = Implementasi, 23/11 s.d. 27/11 (14,8 jam)

---

## Bukti Kegiatan

Gambar bernomor sama dengan logbook.

**Gambar 10.1** (Rab, 02/12) Waktu henti E-stop GUI, 10 percobaan

![Waktu henti E-stop GUI, 10 percobaan](images/mg10-1.jpg)

**Gambar 10.2** (Rab, 02/12) Waktu henti E-stop fisik, 3 percobaan

![Waktu henti E-stop fisik, 3 percobaan](images/mg10-2.jpg)

**Gambar 10.3** (Rab, 02/12) Error localization terhadap tanda lakban dan pasangan botol

![Error localization terhadap tanda lakban dan pasangan botol](images/mg10-3.jpg)

**Gambar 10.4** (Rab, 02/12) Selisih GUI terhadap meteran sebelum dan sesudah koreksi offset

![Selisih GUI terhadap meteran sebelum dan sesudah koreksi offset](images/mg10-4.jpg)

**Gambar 10.5** (Sel–Rab, 01–02/12) Kurva S per 02-12-2026

![Kurva S per 02-12-2026](images/mg10-5.jpg)

**Gambar 10.6** (Kam, 03/12) Peta area uji 03-12-2026

![Peta area uji 03-12-2026](images/mg10-6.jpg)

**Gambar 10.7** (Kam, 03/12) Posisi pasangan botol B2 di peta 03-12-2026

![Posisi pasangan botol B2 di peta 03-12-2026](images/mg10-7.jpg)

**Gambar 10.8** (Kam, 03/12) SP-03 putaran 2: selisih GUI terhadap meteran

![SP-03 putaran 2: selisih GUI terhadap meteran](images/mg10-8.jpg)

**Gambar 10.9** (Kam, 03/12) SP-08: 50 perintah fork lewat remote

![SP-08: 50 perintah fork lewat remote](images/mg10-9.jpg)

**Gambar 10.10** (Kam, 03/12) Jarak tiba policy RL di titik A, B, dan C (bukan uji SP-05)

![Jarak tiba policy RL di titik A, B, dan C (bukan uji SP-05)](images/mg10-10.jpg)

**Gambar 10.11** (Kam, 03/12) Realisasi lingkup pekerjaan di LHP v1

![Realisasi lingkup pekerjaan di LHP v1](images/mg10-11.jpg)

**Gambar 10.12** (Jum, 04/12) Panduan uji robot 04-12-2026

![Panduan uji robot 04-12-2026](images/mg10-12.jpg)

**Gambar 10.13** (Jum, 04/12) SP-05 seri pertama: jarak tiba 25 percobaan, batas 15 cm

![SP-05 seri pertama: jarak tiba 25 percobaan, batas 15 cm](images/mg10-13.jpg)
