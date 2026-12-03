# Arabventure — Arabic Mountain Adventure

Website pembelajaran Bahasa Arab berbentuk game petualangan 2D. Dibuat menggunakan HTML, CSS, dan JavaScript murni; tidak memerlukan backend, API key, atau database.

## Fitur
- 5 pos pendakian dengan 10 tantangan per pos (50 soal).
- Empat maharah: Istima', Kalam, Qira'ah, dan Kitabah.
- Audio pelafalan Bahasa Arab menggunakan Web Speech API / speechSynthesis (bergantung dukungan suara Arab pada perangkat/browser).
- Progres, XP, dan nama petualang disimpan di LocalStorage browser.
- Sertifikat digital yang dapat dicetak atau disimpan sebagai PDF melalui dialog Print.
- Desain responsif untuk ponsel, tablet, dan laptop.

## Struktur
```text
arabic-mountain-adventure/
├── index.html
├── style.css
├── script.js
├── README.md
├── vercel.json
└── assets/
    ├── audio/
    ├── icons/
    │   └── favicon.svg
    └── images/
```

## Menjalankan secara lokal
1. Ekstrak ZIP.
2. Buka folder proyek.
3. Klik dua kali `index.html` untuk membuka website di browser.
4. Untuk pengalaman paling konsisten, gunakan ekstensi Live Server pada VS Code atau jalankan server lokal statis.

## Publikasi dengan GitHub dan Vercel
1. Buat akun di https://github.com/ jika belum punya.
2. Buat repository baru, misalnya `arabic-mountain-adventure`.
3. Unggah seluruh isi folder proyek (bukan folder ZIP) ke repository.
4. Buat akun / masuk ke https://vercel.com/ menggunakan akun GitHub.
5. Pilih **Add New → Project**, lalu **Import** repository GitHub tadi.
6. Pada konfigurasi proyek:
   - Framework Preset: **Other**
   - Build Command: kosongkan
   - Output Directory: `.`
   - Install Command: kosongkan
7. Klik **Deploy**. Setelah selesai, Vercel memberikan URL `https://....vercel.app`.
8. Setiap `git push` atau perubahan yang diunggah ke branch production di GitHub akan memicu deployment baru otomatis.

## Memperbarui website
Edit file yang diperlukan, lalu unggah/commit perubahan ke repository GitHub. Vercel akan membangun ulang dan menerbitkan versi terbaru secara otomatis.

## Catatan penting
- Tidak ada API key atau kredensial rahasia di proyek.
- Tidak ada backend atau server berbayar yang dibutuhkan untuk versi statis.
- LocalStorage tersimpan per browser dan perangkat. Progres di HP tidak otomatis tersinkron ke laptop.
- Audio menggunakan suara Arab yang tersedia di sistem operasi/browser. Jika suara Arab tidak tersedia, tombol audio mungkin tidak mengeluarkan suara; dukungan suara berbeda antarperangkat.
- Audio memakai `speechSynthesis`, bukan file rekaman. Folder `assets/audio/` disediakan jika kelak ingin menambahkan rekaman sendiri.
- Sertifikat menggunakan fitur cetak browser. Pilih **Save as PDF** untuk menyimpannya.
- Soal adalah materi awal yang dapat disunting pada array `questions` di `script.js`.


## Evaluasi peserta dan dashboard guru
- Peserta mengisi nama lengkap dan username sebelum bermain; kelas opsional.
- Jawaban, kunci, pembahasan, XP, dan progres disimpan di LocalStorage.
- Nilai empat maharah dihitung dari proporsi jawaban benar per maharah; nilai akhir adalah rata-rata berbobot sama (25% per maharah).
- Review My Answers menampilkan jawaban peserta, kunci, status, dan pembahasan.
- Hall of Fame mengurutkan berdasarkan nilai akhir, XP, lalu waktu selesai tercepat.
- Riwayat, dashboard guru, dan ekspor CSV tersedia. PIN awal guru: `2468`; ubah konstanta `ADMIN_PIN` pada `script.js` sebelum publikasi.

**Batasan:** LocalStorage hanya menyimpan data pada browser/perangkat yang digunakan. Leaderboard dan dashboard tidak menyinkronkan data lintas perangkat. PIN sisi-klien bukan keamanan kuat; jangan simpan data sensitif. Pengumpulan terpusat lintas HP/laptop membutuhkan backend atau database online.
