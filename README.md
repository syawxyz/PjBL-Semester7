# PjBL Semester 7 — Week 6

**Pengembangan Sistem Navigasi Otonom dan Kendali Ketinggian Fork pada AMR Forklift Menggunakan ROS 2**
Mitra industri: PT Integrasi Bisnis Eksekutif

## Daftar Isi

- [Logbook Minggu 6](#logbook-minggu-6)
- [Bukti Kegiatan](#bukti-kegiatan)

---

## Logbook Minggu 6

Periode 02/11/2026 s.d. 06/11/2026 (tahap Pengadaan), sesuai logbook individu DTEO ITS.

- Sen, 02/11 = Kalibrasi ulang tinggi fork: 12 titik ukur meteran dari posisi terendah sampai sekitar 200 cm, arah naik dan turun. Regresi dua arah menghasilkan tinggi = 0,9573 × encoder + 18,64 cm, selisih maksimal terhadap meteran 0,76 cm, histeresis mekanik 0,4 cm. Pada 12 target yang sama, error akhir kendali maksimal 4,0 cm terhadap meteran (0,6 jam, 16.42 s/d 17.19)
- Sen, 02/11 = Uji step fork tanpa muatan, 24 step dalam 2 putaran, forklift diam di tempat. Hasil step besar: kecepatan 10,9 cm/s naik dan 10,7 cm/s turun, overrun 3,5 cm naik dan 0,7 cm turun, delay perintah ke pompa aktif sekitar 0,1 s. Error akhir terhadap bacaan encoder maksimal 2,81 cm (0,5 jam, 17.19 s/d 17.51)
- Rab, 04/11 = Analisis rekaman uji gerak sebelumnya (kecepatan nyata sekitar 0,76 × perintah) dan pengukuran geometri forklift untuk model (tinggi LiDAR 0,20 m dari lantai, as roda). Pemeriksaan LiDAR dengan kardus uji di depan forklift: jarak terbaca 2,04 m dan 3,83 m, sesuai meteran (2,04 m dan 3,84 m dari pusat LiDAR); pada 1 m terbaca 8 cm lebih pendek, kemungkinan karena posisi kardus, belum diulang. LiDAR ternyata menunduk sekitar 3° sehingga lantai terbaca sebagai halangan di sekitar 4 m; LiDAR dipasang ulang lebih mendongak. Sektor pakai LiDAR −78° s.d. +95° (bagian lain tertutup badan forklift) (6,6 jam, 11.12 s/d 17.46)
- Kam, 05/11 = Pemetaan 2D ulang area uji dengan slam_toolbox mode mapping; forklift dijalankan pelan dengan joystick (625 s, lintasan 48,36 m). Peta disimpan sebagai peta_2026-11-05 dan dibandingkan dengan peta lama: 96% dinding peta lama berada dalam 0,20 m dari dinding peta baru (0,8 jam, 18.20 s/d 19.05)
- Jum, 06/11 = Uji odometry (SP-02) dengan joystick di titik referensi P1–P3: lurus 5 m 6 kali (3 maju, 3 mundur), error jarak terhadap meteran 0,60–1,51% (kriteria < 2%). Putar di tempat 360° 6 kali: odometry kurang 7,5–21,1° karena yaw rate di firmware STM32F407 dihitung dari 0,95 × gyro + 0,05 × roda. Firmware diperbaiki (yaw rate dari gyro saja) dan di-flash ulang; 3 putaran ulang masih kurang 2,4–3,7° (kriteria < 2°) (0,7 jam, 15.06 s/d 15.47)
- Jum, 06/11 = Uji gerak fork setelah flash firmware, 5 target dari GUI (30, 80, 130 cm naik; 80, 30 cm turun); tinggi diukur dengan meteran di atas bilah dekat ujung. Error akhir naik maksimal 2,0 cm, turun 5,0 cm dan 5,5 cm. Tampilan GUI rata-rata 2,7 cm di atas meteran (0,3 jam, 15.52 s/d 16.11)
- Jum, 06/11 = Analisis peta 05/11 (kesikuan dinding, konsistensi scan, letak rak), dokumentasi ruang uji, dan pengukuran rak palet dengan meteran (balok bawah 18,5–30 cm, tepi bawah balok atas 160 cm); rintangan lama di tengah area dipastikan sudah tidak ada. Pemetaan 2D ulang dengan firmware baru, koreksi arah pasang LiDAR (yaw −2,2°), dan skala odometry 1,016: 878 s, lintasan 81 m, 2 loop closure; disimpan sebagai peta_2026-11-06 (4,1 jam, 11.48 s/d 15.06; 16.12 s/d 16.58)
- Total = 13,6 jam

**Target minggu ini:** (1) Spesifikasi auto-stop direvisi menjadi dua lapis berdasarkan analisis jarak henti (watchdog bridge ≤ 1 s, watchdog firmware ≤ 1,5 s), menunggu persetujuan dosen; menggantikan rencana flash ulang firmware dengan watchdog paling lama 1 s; (2) pekerjaan lapangan: kalibrasi odometry pada lintasan lurus 5 m, uji step fork untuk mengukur overrun dan deadband pompa (dasar nilai early cut), mapping 2D area uji; (3) tindak lanjut arahan ujian progres

**Capaian:** Sebagian: target (2) tercapai (kalibrasi fork 12 titik, uji step fork, pemetaan 2D, dan odometry lurus 5 m dengan error maksimal 1,51%; uji putar 360° belum memenuhi < 2°); target (1) belum, revisi auto-stop target (3) belum, arahan ujian progres belum dicatat

**Kendala dan solusi:** Uji step: tinggi fork hanya di-update sekitar 0,6 s sekali, dan pada 15 dari 24 step pompa menyala lebih dari sekali karena fork melewati target. Tinggi meteran tidak dicatat, sehingga error akhir belum menjadi bukti SP-04. Solusi: uji SP-04 dengan 10 target acak dan catat meteran di tiap target. Pemetaan: pada peta 05/11 rak hanya terbaca sebagian karena sinar LiDAR (20 cm dari lantai) hampir setinggi tepi bawah balok rak (18,5 cm); pada peta 06/11 rak sudah tertutup penuh. Ukuran ruang (panjang sekitar 8,6 m, lebar 5,3–6,8 m) baru dibaca dari peta. Solusi: ukur ruang dengan meteran minimal 10 m dan pasang titik referensi P4 dan P5 sebelum uji localization (SP-06). Odometry: setelah perbaikan firmware, error putar 360° masih 2,4–3,7° (kriteria < 2°) dan baru 3 ulangan; skala odometry 1,016 dipasang setelah uji lurus sehingga belum diuji ulang. Solusi: periksa skala gyro, lalu ulangi uji putar 5 kali dan uji lurus dengan skala baru. Fork: tampilan GUI 2,7 cm di atas meteran dan error turun mencapai 5,5 cm, sedangkan titik ukur meteran pada kalibrasi tidak tercatat. Solusi: tetapkan dan catat titik ukur, ukur ulang beberapa titik sebelum uji SP-04.

**Rencana minggu 7:** Mengajukan revisi auto-stop dua lapis, pengesahan Project Charter (M1), dan review DED (M2) ke dosen; memeriksa wiring E-stop dan menguji fungsi manual fork dengan 50 perintah naik/turun (SP-08); memeriksa skala gyro lalu mengulang uji putar 360° sebanyak 5 kali (SP-02); menetapkan titik ukur tinggi fork dan mengukur ulang selisih tampilan GUI terhadap meteran; memasang titik referensi P4 dan P5, mengukur ruang uji dengan meteran, memakai peta_2026-11-06 sebagai peta navigasi, lalu menguji localization (SP-06); menyusun desain kendali fork dari model plant hasil uji step

Materi minggu sebelumnya:

- [Branch week1](https://github.com/syawxyz/PjBL-Semester7/tree/week1) = Diskusi dengan mitra, Nav2, RViz, algoritma A*, arsitektur dan skematik modul fork
- [Branch week2](https://github.com/syawxyz/PjBL-Semester7/tree/week2) = Simulasi Nav2 dan SLAM, Theta*, perakitan dan kalibrasi modul fork, CAN bus dasar dan CAN-bridge node, TF tree dan URDF, rosbag2
- [Branch week3](https://github.com/syawxyz/PjBL-Semester7/tree/week3) = CAN lanjutan dan data CAN forklift, FAST-LIO dan DLIO, Hybrid A*, desain kontrol forklift, draf DED bagian 01 sampai 03
- [Branch week4](https://github.com/syawxyz/PjBL-Semester7/tree/week4) = Driver LiDAR dan data /scan, DED bagian 04 sampai 10, flowchart, rencana pengujian, temuan desain
- [Branch week5](https://github.com/syawxyz/PjBL-Semester7/tree/week5) = Verifikasi bus CAN dan LiDAR /scan di forklift, ujian progres minggu 1 sampai 5

---

## Bukti Kegiatan

Gambar bernomor sama dengan logbook.

**Gambar 6.1** (Sen, 02/11) Pengukuran tinggi fork dengan meteran di titik 200 cm arah turun (198,4 cm)

![Pengukuran tinggi fork dengan meteran di titik 200 cm arah turun (198,4 cm)](images/mg06-1.jpg)

**Gambar 6.2** (Sen, 02/11) Tinggi fork, target, dan status pompa selama uji step

![Tinggi fork, target, dan status pompa selama uji step](images/mg06-2.jpg)

**Gambar 6.3** (Rab, 04/11) Kardus uji di depan LiDAR (sekitar 3,8 m), dilihat dari posisi LiDAR

![Kardus uji di depan LiDAR (sekitar 3,8 m), dilihat dari posisi LiDAR](images/mg06-3.jpg)

**Gambar 6.4** (Kam, 05/11) Peta 2D area uji dan lintasan pemetaan (garis merah)

![Peta 2D area uji dan lintasan pemetaan (garis merah)](images/mg06-4.jpg)

**Gambar 6.5** (Jum, 06/11) Error odometry lurus 5 m dan putar 360° sebelum dan sesudah perbaikan firmware

![Error odometry lurus 5 m dan putar 360° sebelum dan sesudah perbaikan firmware](images/mg06-5.jpg)

**Gambar 6.6** (Jum, 06/11) Selisih tinggi fork terhadap target (meteran dan GUI)

![Selisih tinggi fork terhadap target (meteran dan GUI)](images/mg06-6.jpg)

**Gambar 6.7** (Jum, 06/11) Peta 2D area uji 06-11-2026 dan lintasan pemetaan (garis merah)

![Peta 2D area uji 06-11-2026 dan lintasan pemetaan (garis merah)](images/mg06-7.jpg)
