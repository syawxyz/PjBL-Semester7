# PjBL Semester 7 — Week 8

**Pengembangan Sistem Navigasi Otonom dan Kendali Ketinggian Fork pada AMR Forklift Menggunakan ROS 2**
Mitra industri: PT Integrasi Bisnis Eksekutif

## Daftar Isi

- [Logbook Minggu 8](#logbook-minggu-8)
- [Bukti Kegiatan](#bukti-kegiatan)

---

## Logbook Minggu 8

Periode 16/11/2026 s.d. 20/11/2026 (tahap Evaluasi tengah, milestone M3 Evaluasi tengah semester), sesuai logbook individu DTEO ITS.

- Sel, 17/11 = Penggantian firmware joystick ESP32 ke Bluepad32; semua tombol menjadi toggle (1,5 jam, 16.01 s/d 17.28)
- Sel, 17/11 = Uji putar 360° 5 kali, skala gyro 1,0068: 4 dari 5 di bawah 2°, putaran 5 3,70° (0,1 jam, 17.40 s/d 17.48)
- Kam, 19/11 = [PjBL/PA, sementara] Identifikasi gerak: 142 lari perintah tetap, gain belok 0,847 dan putar 0,803 (0,5 jam, 11.49 s/d 12.20)
- Kam, 19/11 = Uji lurus 2 m 3 kali terhadap meteran (pemeriksaan skala odometry, bukan uji SP-02) (0,2 jam, 14.42 s/d 14.56)
- Kam, 19/11 = Titik ukur fork bertanda, 5 pengukuran: selisih GUI maks 1,54 cm (0,2 jam, 15.16 s/d 15.26)
- Kam, 19/11 = 50 perintah fork naik/turun dari PC: 48 berhasil, 2 hunting (0,1 jam, 15.27 s/d 15.33)
- Total = 2,6 jam

**Target minggu ini:** (1) Uji putar 360° dengan skala gyro 1,0068; (2) titik ukur tinggi fork bertanda dan kendali fork; (3) pemeriksaan wiring E-stop dan SP-08 lewat remote

**Capaian:** Sebagian: target (1) dan (2) sebagian; target (3) belum

**Kendala dan solusi:** Putaran 360° ke-5 melebihi 2° dan penyebabnya belum ditelusuri. Dua gerak naik fork hunting 56–64 cm. Robot digerakkan 17/11 dan 19/11 tanpa catatan pemeriksaan E-stop; foto dan video tidak ada. Solusi: uji E-stop sebelum uji bergerak berikutnya; update rate tinggi fork dianalisis sebelum early cut diubah.

**Rencana minggu 9:** Analisis kiriman PC robot dan status SP; uji E-stop; analisis kontrol fork; telemetry MQTT; draf LHP dan LAK

Materi minggu sebelumnya:

- [Branch week1](https://github.com/syawxyz/PjBL-Semester7/tree/week1) = Diskusi dengan mitra, Nav2, RViz, algoritma A*, arsitektur dan skematik modul fork
- [Branch week2](https://github.com/syawxyz/PjBL-Semester7/tree/week2) = Simulasi Nav2 dan SLAM, Theta*, perakitan dan kalibrasi modul fork, CAN bus dasar dan CAN-bridge node, TF tree dan URDF, rosbag2
- [Branch week3](https://github.com/syawxyz/PjBL-Semester7/tree/week3) = CAN lanjutan dan data CAN forklift, FAST-LIO dan DLIO, Hybrid A*, desain kontrol forklift, draf DED bagian 01 sampai 03
- [Branch week4](https://github.com/syawxyz/PjBL-Semester7/tree/week4) = Driver LiDAR dan data /scan, DED bagian 04 sampai 10, flowchart, rencana pengujian, temuan desain
- [Branch week5](https://github.com/syawxyz/PjBL-Semester7/tree/week5) = Verifikasi bus CAN dan LiDAR /scan di forklift, ujian progres minggu 1 sampai 5
- [Branch week6](https://github.com/syawxyz/PjBL-Semester7/tree/week6) = Pengadaan, 02/11 s.d. 06/11 (13,6 jam)
- [Branch week7](https://github.com/syawxyz/PjBL-Semester7/tree/week7) = Pengadaan, 09/11 s.d. 13/11 (5,5 jam)

---

## Bukti Kegiatan

Gambar bernomor sama dengan logbook.

**Gambar 8.1** (Sel, 17/11) Catatan firmware joystick ESP32 sesudah penggantian

![Catatan firmware joystick ESP32 sesudah penggantian](images/mg08-1.jpg)

**Gambar 8.2** (Sel, 17/11) Error heading odometry terhadap LiDAR, putar 360° 5 kali

![Error heading odometry terhadap LiDAR, putar 360° 5 kali](images/mg08-2.jpg)

**Gambar 8.3** (Kam, 19/11) Rasio sudut odometry terhadap perintah saat maju sambil belok

![Rasio sudut odometry terhadap perintah saat maju sambil belok](images/mg08-3.jpg)

**Gambar 8.4** (Kam, 19/11) Selisih jarak /odom terhadap meteran, lurus 2 m 3 kali

![Selisih jarak /odom terhadap meteran, lurus 2 m 3 kali](images/mg08-4.jpg)

**Gambar 8.5** (Kam, 19/11) Selisih tinggi fork GUI terhadap meteran di titik ukur bertanda

![Selisih tinggi fork GUI terhadap meteran di titik ukur bertanda](images/mg08-5.jpg)

**Gambar 8.6** (Kam, 19/11) Tinggi akhir fork pada 50 perintah dari PC

![Tinggi akhir fork pada 50 perintah dari PC](images/mg08-6.jpg)
