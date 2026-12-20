# PjBL Semester 7 — Week 12

**Pengembangan Sistem Navigasi Otonom dan Kendali Ketinggian Fork pada AMR Forklift Menggunakan ROS 2**
Mitra industri: PT Integrasi Bisnis Eksekutif

## Daftar Isi

- [Logbook Minggu 12](#logbook-minggu-12)
- [Bukti Kegiatan](#bukti-kegiatan)

---

## Logbook Minggu 12

Periode 14/12/2026 s.d. 18/12/2026 (tahap Implementasi, milestone M4 Prototipe berfungsi), sesuai logbook individu DTEO ITS.

- Sel, 15/12 = Pemeriksaan awal robot dan validasi peta_desember (telemetry pulih, scan cocok skor 0,99) (0,3 jam, 09.14 s/d 09.31)
- Sel, 15/12 = [PjBL/PA] Persiapan misi di peta_desember: panduan tanda lantai SP-06, program misi SP-07, uji misi policy RL HOME–SA–ST–HOME bertahap (1,5 jam, 09.32 s/d 11.01)
- Sel, 15/12 = SP-07: seri 1 dua percobaan gagal lalu program diperbaiki (cek tiga LiDAR, fork diam sebelum berjalan); seri 2 8 dari 10 siklus berhasil, 2 gagal karena USB LiDAR belakang kiri diputus hub saat pompa mulai (1,2 jam, 11.08 s/d 12.22)
- Sel, 15/12 = SP-05 20 percobaan G1–G5 (peta_desember, follower policy RL): 20 dari 20; 7 dinilai meteran, 13 pose ROS; henti kardus 1,70 dan 2,00 m (1,5 jam, 14.03 s/d 15.30)
- Sel, 15/12 = SP-09 E-stop fisik 15 kali (roda, fork naik, fork turun): 15 berhenti, pompa mati, 0 gerak sesudah lepas. SP-03 dibatalkan (meteran 150 cm); usulan CR-05 SP-03 ≤ 2,5 cm (2,2 jam, 16.12 s/d 18.26)
- Sel, 15/12 = SP-09 watchdog navigasi 5 dari 5 (0,65 s); watchdog link 0 dari 5 (1,51–1,60 s, batas 1,5 s); kecepatan joystick 0,58 m/s (0,4 jam, 18.36 s/d 19.00)
- Sel, 15/12 = Salin data robot ke laptop; Kurva S minggu 15, (CR-05), LHP v1, LAK v1, poster v1, logbook v12. (0,1 jam 19.09 s/d 19.18))
- Sel, 15/12 = Telemetry MQTT dijalankan di PC robot dari folder uji (tanpa sudo, prioritas terendah, robot diam); uji T-03 langkah 1 lewat Wi-Fi: 1201 dari 1201 pesan dalam 10 menit, latency median 111 ms; hak akses broker benar; proses dihentikan sesudah uji (0,3 jam, 19.25 s/d 19.41)
- Sel, 15/12 = Kurva S minggu 15 diperbarui (81,7%); LHP v1, LAK v1, logbook v12 memuat hasil telemetry (0,1 jam)
- Sel, 15/12 = T-03 langkah 2: Wi-Fi laptop diputus 12 s, data pulih sendiri 4,0 s sesudah tersambung. Simulasi switching line fork arah turun dan pembanding data SP-07. Draf video demo 4 menit 1 detik. Koreksi cara nilai SP-05 di LHP, LAK, dan poster (0,4 jam, 19.49 s/d 20.12)
- Sel, 15/12 = T-06 interlock arming: tanpa ARM, ARM tanpa perintah, dan ARM ulang sesudah E-stop software, robot diam 3 dari 3 (satu kali per kasus). T-03 candump 10 menit dengan stack navigasi hidup: 277.301 frame, 0 hilang. Keputusan: firmware tidak diubah, watchdog link dan kecepatan joystick dilaporkan apa adanya (0,2 jam, 19.02 s/d 19.22)
- Sel, 15/12 = Audit seluruh dokumen terhadap data mentah; koreksi LHP, LAK, manual pengguna, dan video demo; panduan uji SP-09, SP-06, dan telemetry; Kurva S 83,3% (0,4 jam, 20.50 s/d 21.12)
- Sel, 15/12 = DED v1 status T-01 sampai T-06, dua LiDAR belakang di BOM, wiring, dan Gambar 8, E-stop dan prosedur sesudahnya, hasil ukur watchdog, koreksi power budget (belum pernah diukur), perbedaan desain dan kondisi terpasang; Kurva S 83,7% (0,2 jam, 21.55 s/d 22.05)
- Sel, 15/12 = Refleksi B.1 sampai B.3 di LAK v1 disusun dari jawaban sendiri dan disahkan; Gambar 9 DED v1 diganti tangkapan layar GUI asli; Kurva S 84,0% (0,2 jam, 22.37 s/d 22.50)
- Sel, 15/12 = Sunting bahasa semua dokumen: istilah teknis memakai bentuk yang biasa dipakai teknisi, kalimat panjang dipecah, angka hasil uji tidak diubah; simulasi switching line arah turun dimasukkan ke DED bagian 03 (0,4 jam, 22.50 s/d 23.15)
- Rab, 16/12 = SP-09 diperbaiki di firmware STM32F407: backup firmware lama, watchdog link 1,5 → 1,2 s, kecepatan stik penuh dibatasi. Uji dengan roda terangkat, lalu di lantai: watchdog link 5 dari 5 (1,20–1,29 s). Joystick versi pertama puncak 0,515 m/s, diturunkan lagi menjadi 0,482–0,485 m/s pada 3 rekaman. E-stop dicoba dua kali sesudah flash terakhir (0,7 jam, 08.52 s/d 09.31)
- Rab, 16/12 = Pembaruan dokumen dengan hasil uji ulang SP-09; Kurva S 85,7% (0,2 jam, 09.32 s/d 09.45)
- Rab, 16/12 = Gerak otonom dengan firmware baru (heading follower, peta_desember): 2 tujuan, keduanya tiba; jeda perintah PC maks 0,087 s, watchdog link tidak pernah aktif (0,1 jam, 09.42 s/d 09.49)
- Rab, 16/12 = Bimbingan lisan dengan dosen pembimbing: CR-04 (batas putar SP-02, metode SP-06) dan CR-05 (batas SP-03) disetujui; hasil SP-05, SP-06 (empat titik), dan SP-09 diterima (0,2 jam, 09.50 s/d 10.00)
- Rab, 16/12 = Pembaruan dokumen sesudah persetujuan: target SP-02 dan SP-03 serta metode SP-06; Kurva S 92,1% (0,3 jam, 10.00 s/d 10.20)
- Rab, 16/12 = T-03 langkah 3 (sebagian): lima tugas tercatat di riwayat tugas robot, yaitu empat fork dan satu navigasi ke HOME (selesai, error 0,051 m). Satu tugas fork ke 0 cm tercatat gagal karena bacaan terendah encoder 16 cm. Tugas navigasi yang dibatalkan belum diuji (0,2 jam, 11.40 s/d 11.50)
- Rab, 16/12 = Draf proposal PKM-KC, artikel, hitungan usaha, business plan, landing page, LAK B.4 dan B.5 (refleksi belum), formulir serah terima, dan paket expo; Kurva S 93,9% (0,5 jam, 10.20 s/d 10.50)
- Total = 11,6 jam

**Target minggu ini:** Uji SP-07 (10 siklus), SP-05 (20 percobaan), dan SP-09 (E-stop dengan pompa, watchdog, kecepatan); keputusan SP-03

**Capaian:** Tercapai: SP-07 tercapai (8 dari 10); SP-05 20 dari 20 dengan catatan metode; T-06 3 dari 3; SP-09 memenuhi batas sesudah firmware diperbaiki 16/12; SP-02, SP-03, dan SP-06 memenuhi menurut CR-04 dan CR-05; M4 tercapai (hasil diterima dosen secara lisan 16/12); telemetry jalan di PC robot, T-03 langkah 1 dan 2 lulus, langkah 3 sebagian (lima tugas tercatat, pembatalan navigasi belum)

**Kendala dan solusi:** USB LiDAR belakang kiri diputus hub saat pompa mulai (3 dari 11 kali); STM32 boot 1–4 kali saat E-stop dilepas sehingga bacaan tinggi fork kadang freeze; watchdog link melewati 1,5 s karena batas firmware tepat 1,5 s dan joystick 0,58 m/s (keduanya diperbaiki dan memenuhi pada 16/12); meteran hanya 150 cm sehingga SP-03 batal. Solusi: program misi berhenti aman bila scan stale; CR-05 untuk SP-03; watchdog link dan joystick diperbaiki di firmware pada 16/12.

**Rencana minggu 13:** lengkapi T-03 langkah 3 (tiga tugas navigasi lagi, satu dibatalkan) bersama operator; isi refleksi LAK B.4 dan B.5; lengkapi identitas tim PKM; formulir mitra dan nota; rapikan kabel USB LiDAR; narasi video; minta paraf CR-01, CR-04, dan CR-05, keputusan CR-02, dan tanda tangan DED (M2)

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
- [Branch week11](https://github.com/syawxyz/PjBL-Semester7/tree/week11) = Implementasi, 07/12 s.d. 11/12 (0,1 jam)

---

## Bukti Kegiatan

Gambar bernomor sama dengan logbook.

**Gambar 12.1** (Sel, 15/12) Peta area uji peta_desember dengan kisi 1 m

![Peta area uji peta_desember dengan kisi 1 m](images/mg12-1.jpg)

**Gambar 12.2** (Sel, 15/12) Tanda lakban di lantai area uji

![Tanda lakban di lantai area uji](images/mg12-2.jpg)

**Gambar 12.3** (Sel, 15/12) Siklus 1 uji SP-07 di titik A, 15-12-2026

![Siklus 1 uji SP-07 di titik A, 15-12-2026](images/mg12-3.jpg)

**Gambar 12.4** (Sel, 15/12) Seri uji SP-05 15-12-2026: (a) GUI operator, (b) robot tiba di titik plus, (c) meteran sisi kiri, (d) meteran sisi kanan, (e) robot berhenti karena kardus

![Seri uji SP-05 15-12-2026: (a) GUI operator, (b) robot tiba di titik plus, (c) meteran sisi kiri, (d) meteran sisi kanan, (e) robot berhenti karena kardus](images/mg12-4.jpg)

**Gambar 12.5** (Sel, 15/12) Putaran motor sebelum E-stop ditekan dan sesudah dilepas (percobaan 1)

![Putaran motor sebelum E-stop ditekan dan sesudah dilepas (percobaan 1)](images/mg12-5.jpg)

**Gambar 12.6** (Sel, 15/12) Waktu henti watchdog navigasi dan watchdog link PC

![Waktu henti watchdog navigasi dan watchdog link PC](images/mg12-6.jpg)

**Gambar 12.7** (Sel, 15/12) LHP v1, LAK v1, dan Poster v1

![LHP v1, LAK v1, dan Poster v1](images/mg12-7.jpg)

**Gambar 12.8** (Sel, 15/12) Halaman monitoring menerima data robot lewat Wi-Fi

![Halaman monitoring menerima data robot lewat Wi-Fi](images/mg12-8.jpg)

**Gambar 12.9** (Sel, 15/12) Kurva S di LHP v5 (81,7%)

![Kurva S di LHP v5 (81,7%)](images/mg12-9.jpg)

**Gambar 12.10** (Sel, 15/12) Pesan telemetry saat Wi-Fi laptop diputus lalu pulih

![Pesan telemetry saat Wi-Fi laptop diputus lalu pulih](images/mg12-10.jpg)

**Gambar 12.11** (Sel, 15/12) Putaran motor pada tiga uji interlock arming T-06

![Putaran motor pada tiga uji interlock arming T-06](images/mg12-11.jpg)

**Gambar 12.12** (Sel, 15/12) Panduan uji robot 15-12-2026

![Panduan uji robot 15-12-2026](images/mg12-12.jpg)

**Gambar 12.13** (Sel, 15/12) Arsitektur sistem di DED v1

![Arsitektur sistem di DED v1](images/mg12-13.jpg)

**Gambar 12.14** (Sel, 15/12) Tangkapan layar GUI asli untuk Gambar 9 DED v1

![Tangkapan layar GUI asli untuk Gambar 9 DED v1](images/mg12-14.jpg)

**Gambar 12.15** (Sel, 15/12) Analisis switching line di DED v1

![Analisis switching line di DED v1](images/mg12-15.jpg)

**Gambar 12.16** (Rab, 16/12) Waktu henti watchdog link PC sebelum dan sesudah ganti firmware

![Waktu henti watchdog link PC sebelum dan sesudah ganti firmware](images/mg12-16.jpg)

**Gambar 12.17** (Rab, 16/12) Kurva S di LHP v1 (85,7%)

![Kurva S di LHP v1 (85,7%)](images/mg12-17.jpg)

**Gambar 12.18** (Rab, 16/12) Lintasan odometry gerak otonom dengan firmware baru

![Lintasan odometry gerak otonom dengan firmware baru](images/mg12-18.jpg)

**Gambar 12.19** (Rab, 16/12) CR-04 dan CR-05 di Project Charter

![CR-04 dan CR-05 di Project Charter](images/mg12-19.jpg)

**Gambar 12.20** (Rab, 16/12) Poster v1

![Poster v1](images/mg12-20.jpg)

**Gambar 12.21** (Rab, 16/12) Riwayat tugas yang tercatat di robot

![Riwayat tugas yang tercatat di robot](images/mg12-21.jpg)

**Gambar 12.22** (Rab, 16/12) Proposal PKM-KC, Poster PKM-KC, dan paket expo

![Proposal PKM-KC, Poster PKM-KC, dan paket expo](images/mg12-22.jpg)
