1. Identitas
Nama	Edwardus Jonathan Immanuel
NIM	2510512113
Kelas & Kelompok	PBI – Kelompok 05
Akun GitHub	jonathanedwardus4-sketch
Bagian	Anggota 4 — Pemulihan data / restore (scripts/04_restore.sh)
Lingkungan uji	Ubuntu Desktop 26.04 LTS (VM), 2 vCPU, 6 GB RAM, user vboxuser
Fork pribadi	[ISI: tautan fork, mis. https://github.com/jonathanedwardus4-sketch/final-project-so-group5]

2. Ringkasan Kontribusi
Saya bertanggung jawab atas modul pemulihan data. 04_restore.sh memulihkan isi arsip .tar.gz ke direktori uji restore_test/ hanya setelah arsip lolos pemeriksaan integritas. Arsip yang rusak ditolak sebelum ada berkas yang diekstrak.

Yang saya kerjakan:
Membuat scripts/04_restore.sh.
Menjalankan skenario uji positif dan negatif (TC-04).
Menyimpan bukti di evidence/bukti_04_restore.txt.
Menulis analisis konsep SO bagian proses dan konsistensi data (Bab III.4), Bab V.4 (TC-04), serta Bab VI dan VII laporan akhir.
3. Bukti Commit & Berkas
Item	Rincian
Commit modul restore	9f69b9d — "Add data restoration script for backup archives"
Commit bukti uji	2d647e4
Skrip	scripts/04_restore.sh
Bukti terminal	evidence/bukti_04_restore.txt
Log	logs/backup.log
Verifikasi di GitHub: git log --author="jonathanedwardus4-sketch" --oneline

4. Cara Kerja 04_restore.sh
./scripts/04_restore.sh <path_arsip> [direktori_pemulihan]

Alur dan kode keluar:
Parameter kosong atau berkas arsip tidak ada → log ERROR, exit 5.
Memanggil 03_verify.sh check <arsip> sebagai proses anak, lalu membaca $?. Hasil bukan 0 → log Restore ABORTED, exit 5, tanpa menyentuh restore_test/.
mkdir -p direktori pemulihan, lalu tar -xzf <arsip> -C <direktori>. Gagal → exit 5.
Menghitung item hasil pemulihan, mencatat log INFO, lalu exit 0.

5. Analisis Konsep Sistem Operasi
Siklus hidup proses. Setiap eksekusi 04_restore.sh membuat proses baru dengan PID sendiri. Saat skrip memanggil 03_verify.sh, shell membuat proses anak (fork), menjalankan skrip itu (exec), lalu menunggu sampai selesai (wait). Status keluar anak ($?) kembali ke proses induk dan menentukan lanjut atau berhenti. Keputusan induk bergantung pada exit status anak, bukan pada teks yang tampil di layar.
Konsistensi data. Verifikasi checksum dilakukan sebelum ekstraksi, jadi restore_test/ tidak pernah berisi data dari arsip yang rusak. Prinsip ini sama dengan prinsip "validasi dulu, baru ubah keadaan" pada sistem berkas: operasi yang mengubah data hanya jalan bila prasyaratnya terpenuhi.
Sistem berkas dan I/O. tar -xzf membaca arsip secara sekuensial, mendekompresi aliran data dengan gzip, lalu membuat berkas dan direktori lewat VFS. Hak akses mengikuti metadata di dalam arsip dan umask pengguna yang menjalankan.

6. Skenario Uji Individu (TC-04)
Jenis	Kondisi	Hasil yang diharapkan	Bukti
Positif (+)	Arsip valid dengan checksum cocok	Data pulih identik di restore_test/, exit 0	bukti_04_restore.txt
Negatif (−)	Arsip rusak atau checksum tidak valid	Restore ditolak sebelum ekstraksi, exit 5	bukti_04_restore.txt

Cuplikan log (dari Lampiran B laporan akhir):
[2026-12-06 15:20:10] [INFO]  [User:vboxuser] [PID:8105] Verifikasi integritas LOLOS untuk 'backups/backup_20261206_151142.tar.gz'.
[2026-12-06 15:20:10] [INFO]  [User:vboxuser] [PID:8100] Restore succeeded: 3 item(s) successfully restored to '.../restore_test'.
[2026-12-06 15:24:15] [ERROR] [User:vboxuser] [PID:8167] Verifikasi gagal: Berkas checksum '/tmp/arsip_rusak.tar.gz.sha256' tidak ditemukan.
[2026-12-06 15:24:15] [ERROR] [User:vboxuser] [PID:8158] Restore ABORTED: Archive '/tmp/arsip_rusak.tar.gz' is corrupted or failed checksum verification.
Catatan kejujuran: pada skenario negatif di atas, penolakan terjadi karena berkas .sha256 untuk arsip rusak tidak ada, bukan karena checksum berbeda. Kedua kasus berakhir di jalur yang sama (verifikasi gagal → exit 5).
Pemulihan kondisi uji:
bash
rm -rf restore_test/*
./tests/setup_dummy.sh

7. Kendala & Pembelajaran
Sisa berkas lama di restore_test/. Hasil diff -r jadi menyesatkan. Perbaikan: rm -rf restore_test/* sebelum tiap uji.

8. Refleksi Pribadi
Saya memahami bahwa 04_restore.sh adalah proses induk yang memanggil 03_verify.sh sebagai proses anak, dan keputusannya diambil dari exit status ($?), bukan dari teks di layar.
Batasan modul yang saya sadari: 04_restore.sh menghitung hanya item tingkat atas di restore_test/, dan tidak membandingkan isi dengan sumber di dalam skrip. Pembandingan dilakukan manual dengan diff -r tests/data_dummy/ restore_test/.

9. Pernyataan
Seluruh pengujian dijalankan di VM Linux dengan data dummy tanpa rekayasa keluaran. Sumber atau referensi pihak lain telah dicantumkan di laporan akhir.
