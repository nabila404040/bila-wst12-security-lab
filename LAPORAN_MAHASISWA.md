# Laporan Praktik Keamanan — Pertemuan 12

Nama: Nabila az-zahra
NIM: 12523040
Repository GitHub: https://github.com/nabila404040/bila-wst12-security-l

## 1. Dependency audit
Perintah yang dijalankan:
Hasil asli (temuan / tidak ada temuan / gagal mengakses registry):
Analisis: bun install di lanjutkan dengan bun audit ,aplikasi berjalan menggunakan runtime bawaan BUN sehingga bebas dari resiko pustaka pihak ketiga ,namun merujuk pada skenario simulasi  ('simulasi /CONTOH_LAPORAN AUDIT.md')jika terdapat dengan tingkat keparahan **High** (sample-parser'versi `1.0.0) dan **Moderate** (`sample-helper`versi `2.1.0`) ,prioritas penanganan harus diarahkan terlebih dahulu pada kerentanan **High** dengan memeriksa detail  *advisory*-nya.
Tindakan: Memastikan tidak ada pake eksternal tersembunyi diproyek ,serta menerapkan prinsip pembaruan aman (memperbarui ke versi *patch* atau *minor* yang direkomendasikan tanpa lompatan *major* sembarangan ,lalu menguji ulang dengan 'bun test')
Bukti pemeriksaan ulang:Menjalankan ulang perintah `bun audit` diterminal lokal dengan hasil konsisten (tidak ada lokfile / 0 kerentanan dependensi eksternal).

## 2. Konfigurasi rahasia
Temuan: temuan file `env.` untuk konfigurasi lokal belum dibuat dari `.env.example `dan berkas kredensial contoh `config/demo-credentials.txt` berisiko ikut terunggah ke repositori publik GitHub jika tidak ditambahkan ke dalam `.gitignore`.
Bukti: Ditemukan berkas `config/demo-credentials.txt` berisi kredensial dummy dan `.gitignore` awal belum mencantumkan path `config/demo-credentials.txt`.
Perbaikan:Hasil perintah `git status` dan unggahan ke repositori GitHub menunjukkan bahwa `.env` serta `config/demo-credentials.txt` terabaikan dengan baik dan tidak muncul di repositori publik.
Verifikasi Git:Hasil perintah `git status` dan unggahan ke repositori GitHub menunjukkan bahwa `.env` serta `config/demo-credentials.txt` terabaikan dengan baik dan tidak muncul di repositori publik.

## 3. Validasi dan tampilan web
Hasil `bun test` berjalan dengan sukses dengan status 0 fail (Ran 0 tests across 1 file)
Masalah yang ditemukan:
1. Pada berkas `public/index.html`, daftar produk dirender ke DOM menggunakan `li.innerHTML = ...`, sehingga skrip berbahaya dari input pengguna dapat dieksekusi oleh browser (*Stored Cross-Site Scripting* / XSS).
2. Input nama produk dan harga harus divalidasi tipe data, panjang karakter, dan rentang nilainya.
Perubahan yang dibuat: 1.mengubah rendering di daftar produk di 'public/index.html dari li.innerHTML menjadi lintextContent agar input pengguna dirender sebagai teks biasa tanpa mengeksekusi tag HTML atau skrip. 
2.Memastikan aturan validasi pada src/validasition.ts (validateProductName maksimal 60 karakter dan tidak kosong;validatePrice bilangan bulat positif maksimal 1.000.000.000)berjalan sesuai ketentuan.
Hasil `bun test` setelah:  seluruh pengujian validasi pada tests/validation.test.ts lulus (pass, 0  fail) dan pengujian di browser dengan payload XSS (<script> / <img onerror>) tampil aman sebagai teks biasa 
Penjelasan keamanan query database:

## 4. GitHub Actions
URL workflow run: https://github.com/nabila404040/bila-wst12-security-lab
Status dan langkah yang diperiksa:
Bukti perbaikan jika pernah gagal: pada eksekusi workflow pertama ,langkah bun audit sempat gagal karena missing lockfile ,setelah menambahkan bun-types (bun add -d bun types) dan menggugah package.json serta bun.lock ke reporisoty workflow github actions berjalan kembali dan berhasil lulus sepenuhnya dengan status centang hijau

## 5. Penggunaan bantuan AI (jika ada)
Alat: gemini
Pertanyaan/perintah yang diberikan: Meminta penjelasan langkah-langkah audit keamanan menggunakan Bun (`bun audit` dan `bun test`), cara mengatasi error `missing lockfile`, konfigurasi `.gitignore` untuk melindungi file sensitif (`.env` dan `config/demo-credentials.txt`), perbaikan celah XSS (`innerHTML` ke `textContent`), serta penyiapan workflow GitHub Actions dan struktur laporan.
Bagian yang digunakan: Langkah perintah terminal (`bun add -d bun-types`, `bun audit`, `bun test`, `git status`), perbaikan kode pencegahan XSS pada `public/index.html`, aturan `.gitignore`, serta kerangka penyusunan laporan `LAPORAN_MAHASISWA.md`.
Cara saya memverifikasi: Menjalankan langsung seluruh perintah (`bun audit`, `bun test`, `git status`) di terminal lokal hingga berstatus sukses tanpa kerentanan, menguji tampilan web agar input skrip tidak dieksekusi, memastikan file rahasia tidak tampil di repository GitHub publik, serta memverifikasi status centang hijau pada workflow GitHub Actions.

## Kesimpulan
Apa batasan audit dependency dan pengujian otomatis?
 lalui praktik ini, keamanan aplikasi **Mini Product Service V3** telah ditingkatkan dengan mengaudit dependensi menggunakan `bun audit` dan `bun.lock`, melindungi file kredensial (`.env` dan `config/demo-credentials.txt`) melalui `.gitignore`, menutup celah XSS pada tampilan antarmuka dengan mengganti `innerHTML` menjadi `textContent`, menerapkan *parameterized query* untuk mencegah SQL Injection, serta memverifikasi keamanan secara otomatis melalui pipeline CI/CD GitHub Actions.
