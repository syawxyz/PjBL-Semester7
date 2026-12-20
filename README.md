# PjBL Semester 7 — Week 9

**Pengembangan Sistem Navigasi Otonom dan Kendali Ketinggian Fork pada AMR Forklift Menggunakan ROS 2**
Mitra industri: PT Integrasi Bisnis Eksekutif

## Daftar Isi

- [Logbook Minggu 9](#logbook-minggu-9)
- [Bukti Kegiatan](#bukti-kegiatan)

---

## Logbook Minggu 9

Periode 23/11/2026 s.d. 27/11/2026 (tahap Implementasi), sesuai logbook individu DTEO ITS.

- Sen, 23/11 = Analisis kiriman balik PC robot: SP-01 memenuhi (rekaman 10/11), status SP-02 sampai SP-09, usulan pembaruan logbook dan DED (6,8 jam)
- Sen, 23/11 = Draf Riwayat Pekerjaan dan Lingkup PjBL; draf wiring E-stop; panduan dan program uji lapangan (diuji dengan CAN virtual) (6,8 jam)
- Sen, 23/11 = Riwayat tugas dan telemetry MQTT (16 uji lulus di laptop); Bode, simulasi on-off, dan state feedback fork (6,8 jam)
- Sen, 23/11 = Draf LHP v1, LAK v1 (Bab I–IV, B.0–B.3), dan poster A3 v1 (6,8 jam)
- Sel–Jum, 24–27/11 = Simulasi dan latihan navigasi RL di Isaac Lab (Runpod) dan agv_sim; hasil simulasi (8 jam)
- Total = 14,8 jam

**Target minggu ini:** (1) Analisis kiriman PC robot dan status SP; (2) persiapan uji E-stop; (3) telemetry MQTT, analisis kontrol, draf LHP dan LAK

**Capaian:** Sebagian: target (1) dan (3) tercapai di laptop; target (2) belum

**Kendala dan solusi:** Tidak ada uji robot untuk PjBL minggu ini; E-stop belum diuji. Jam kerja 23–27/11 belum dicatat saat itu. Solusi: jam diisi dari catatan sendiri; uji E-stop menjadi prioritas minggu 10.

**Rencana minggu 10:** Uji E-stop; SP-03 dan SP-04 dengan titik ukur bertanda; percobaan SP-06; pembaruan dokumen

Materi minggu sebelumnya:

- [Branch week1](https://github.com/syawxyz/PjBL-Semester7/tree/week1) = Diskusi dengan mitra, Nav2, RViz, algoritma A*, arsitektur dan skematik modul fork
- [Branch week2](https://github.com/syawxyz/PjBL-Semester7/tree/week2) = Simulasi Nav2 dan SLAM, Theta*, perakitan dan kalibrasi modul fork, CAN bus dasar dan CAN-bridge node, TF tree dan URDF, rosbag2
- [Branch week3](https://github.com/syawxyz/PjBL-Semester7/tree/week3) = CAN lanjutan dan data CAN forklift, FAST-LIO dan DLIO, Hybrid A*, desain kontrol forklift, draf DED bagian 01 sampai 03
- [Branch week4](https://github.com/syawxyz/PjBL-Semester7/tree/week4) = Driver LiDAR dan data /scan, DED bagian 04 sampai 10, flowchart, rencana pengujian, temuan desain
- [Branch week5](https://github.com/syawxyz/PjBL-Semester7/tree/week5) = Verifikasi bus CAN dan LiDAR /scan di forklift, ujian progres minggu 1 sampai 5
- [Branch week6](https://github.com/syawxyz/PjBL-Semester7/tree/week6) = Pengadaan, 02/11 s.d. 06/11 (13,6 jam)
- [Branch week7](https://github.com/syawxyz/PjBL-Semester7/tree/week7) = Pengadaan, 09/11 s.d. 13/11 (5,5 jam)
- [Branch week8](https://github.com/syawxyz/PjBL-Semester7/tree/week8) = Evaluasi tengah, 16/11 s.d. 20/11, milestone M3 Evaluasi tengah semester (2,6 jam)

---

## Bukti Kegiatan

Gambar bernomor sama dengan logbook.

**Gambar 9.1** (Sen, 23/11) Ringkasan status SP hasil analisis kiriman balik

![Ringkasan status SP hasil analisis kiriman balik](images/mg09-1.jpg)

**Gambar 9.2** (Sen, 23/11) Draf wiring E-stop 23-11-2026

![Draf wiring E-stop 23-11-2026](images/mg09-2.jpg)

**Gambar 9.3** (Sen, 23/11) Halaman monitoring MQTT saat uji di laptop (atas) dan diagram Bode plant fork (bawah)

![Halaman monitoring MQTT saat uji di laptop (atas) dan diagram Bode plant fork (bawah)](images/mg09-3.jpg)

**Gambar 9.4** (Sen, 23/11) LHP v1, LAK v1, dan Poster v1

![LHP v1, LAK v1, dan Poster v1](images/mg09-4.jpg)

**Gambar 9.5** (Sel–Jum, 24–27/11) Lintasan policy RL di simulasi Gazebo 26-11-2026 (bukan uji robot)

![Lintasan policy RL di simulasi Gazebo 26-11-2026 (bukan uji robot)](images/mg09-5.jpg)
