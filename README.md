# PjBL Semester 7 — Week 11

**Pengembangan Sistem Navigasi Otonom dan Kendali Ketinggian Fork pada AMR Forklift Menggunakan ROS 2**
Mitra industri: PT Integrasi Bisnis Eksekutif

## Daftar Isi

- [Logbook Minggu 11](#logbook-minggu-11)
- [Bukti Kegiatan](#bukti-kegiatan)

---

## Logbook Minggu 11

Periode 07/12/2026 s.d. 11/12/2026 (tahap Implementasi), sesuai logbook individu DTEO ITS.

- Sel, 08/12 = Perapian dokumen: Charter revisi 10 (footer dan ringkasan pemetaan 22 CPMK dari 5 mata kuliah), LAK B.3.3 (risiko arming saat E-stop dan patch dengan switch on/off), logbook v21. Skrip penilai otomatis kirim balik (SP-03, SP-05, SP-06, SP-07, SP-09) sesuai aturan yang ditetapkan sebelum uji, diuji dengan data contoh (0,1 jam)
- Total = 0,1 jam

**Target minggu ini:** Sesi uji robot paket 04/12 (SP-03, SP-05 dan SP-06, SP-07, SP-09); pengajuan CR-02 dan CR-04 ke dosen pembimbing

**Capaian:** Belum: tidak ada uji robot minggu ini; perapian dokumen dan skrip penilai

**Kendala dan solusi:** PC robot tidak dapat dihubungi dari laptop pada 08/12 (SSH timeout); uji paket 04/12 belum dijalankan. M4 di CR-02 (minggu 14 semester = minggu ini) bergantung pada sesi uji ini.

**Rencana minggu 12:** Sesi uji robot: SP-07, SP-05, SP-09; usulan CR-05 untuk SP-03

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
- [Branch week10](https://github.com/syawxyz/PjBL-Semester7/tree/week10) = Implementasi, 30/11 s.d. 04/12 (11,6 jam)

---

## Bukti Kegiatan

Gambar bernomor sama dengan logbook.

**Gambar 11.1** (Sel, 08/12) Pemetaan CPMK di Project Charter revisi 10

![Pemetaan CPMK di Project Charter revisi 10](images/mg11-1.jpg)
