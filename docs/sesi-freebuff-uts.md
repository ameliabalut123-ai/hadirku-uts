# Bukti Penggunaan Freebuff pada UTS

**Catatan penting (kejujuran sumber):** berkas ini **bukan transkrip mentah** sesi terminal Freebuff. Transkrip lengkap tidak dapat diambil: terminal Freebuff berjalan layar penuh sehingga tidak bisa disalin utuh, dan berkas log lokal (`log.jsonl`) hanya menyimpan sebagian kecil sesi (1,62 KB untuk 13 Desember 2026), sedangkan sesi gratis berakhir sebelum seluruh riwayat dapat diekspor.

Berkas ini memuat tiga hal yang benar-benar ada:

1. Prompt yang dikirim ke Freebuff (disusun bersama Claude, ditempel ke Freebuff tanpa diubah).
2. Keluaran Freebuff yang berhasil disimpan: hasil `php tests/uji_cepat.php` dan tangkapan layar tiga menu aplikasi.
3. Tangkapan layar terminal Freebuff pada akhir sesi.

Percakapan dengan Claude ada di berkas terpisah (`chat-uts.pdf`).

| Item | Keterangan |
| --- | --- |
| Alat | Freebuff (CLI) |
| Model | DeepSeek V4.1 Flash |
| Folder kerja | `D:\TUGAS IPPL FREEBUFF\UTS\Cek Kehadiran Kuliah` |
| Tanggal | 13 sampai 16 Desember 2026 |
| Kata sandi dan token | Tidak ada pada berkas ini |

---

## 1. Prompt 1: dua fitur baru dan pemecahan fungsi

```
Lanjutkan aplikasi "HadirKu" di folder ini (PHP murni, tanpa framework, tanpa database, tanpa login). Tambahkan dua fitur baru sehingga total ada tiga fitur. JANGAN mengubah perilaku fitur 1 (Cek kelayakan UAS): aturan, pesan error, dan hasilnya harus sama persis seperti sekarang.

FITUR 1 (sudah ada): Cek kelayakan UAS. Tetap sama.

FITUR 2: Simulasi bolos.
Masukan: total pertemuan (1-32), pertemuan berlangsung (0-total), hadir (0-berlangsung), dan rencana absen berikutnya N (0 sampai total - berlangsung).
Perilaku: hitung kondisi seandainya mahasiswa absen N kali lagi. Berlangsung baru = berlangsung + N, hadir tetap. Gunakan aturan perhitungan dan status yang sama dengan Fitur 1. Tampilkan: sisa absen setelah simulasi, status, dan kalimat "Kamu masih boleh absen X kali lagi" atau "Rencana ini melewati batas absen". Validasi masukan sama seperti Fitur 1, ditambah N harus bilangan bulat 0 sampai total - berlangsung.
Buat fungsi murni simulasi_bolos($total, $berjalan, $hadir, $n) di includes/kehadiran.php, yang memanggil cek_kelayakan_uas(). Fungsi tidak boleh membaca $_POST atau mencetak apa pun.

FITUR 3: Rekap mata kuliah.
Masukan: daftar 1 sampai 8 mata kuliah. Tiap baris: nama mata kuliah (wajib, maks 40 karakter), total pertemuan, berlangsung, hadir. Formulir menyediakan 8 baris; baris yang nama dan semua angkanya kosong diabaikan.
Perilaku: untuk tiap baris terisi, panggil cek_kelayakan_uas() lalu tampilkan tabel: nama, persentase, minimal hadir, sisa absen, status (warna dan teks). Jika satu baris tidak valid, tampilkan pesan error di baris itu tanpa menghentikan baris lain. Di atas tabel, tampilkan ringkasan: jumlah mata kuliah aman, waspada, kritis, tidak layak, dan error. Jika tidak ada baris terisi, tampilkan pesan "Isi minimal satu mata kuliah." Maksimal 8 mata kuliah.
Buat fungsi murni rekap_mata_kuliah(array $daftar) di includes/kehadiran.php. Formulir terisi 3 mata kuliah contoh (nama bebas, mis. "Basis Data" 16/8/7, "Jaringan Komputer" 16/8/5, "Algoritma" 16/8/3).

STRUKTUR APLIKASI
- Tetap satu index.php. Navigasi tiga tab/menu di panel kanan atau atas: "Cek Kelayakan", "Simulasi Bolos", "Rekap Mata Kuliah", memakai parameter ?menu=cek|simulasi|rekap (default cek). Tampilan, palet warna, nama HadirKu, dan layout full layar tetap seperti sekarang. Tidak ada library, CDN, atau gambar eksternal.
- Semua keluaran di-escape dengan htmlspecialchars.
- Semua logika di includes/kehadiran.php sebagai fungsi murni. Pecah fungsi besar menjadi fungsi kecil yang masing-masing satu tugas, misalnya ubah_ke_bilangan_bulat($nilai) dan tentukan_status($sisa_absen), yang dipakai oleh cek_kelayakan_uas(). Tanda tangan dan hasil cek_kelayakan_uas() tidak boleh berubah.
- Tombol "Coba contoh" tetap ada untuk Fitur 1; berikan satu contoh cepat untuk Fitur 2.
- Perbarui README.md: sebut tiga fitur, aturan tiap fitur, dan struktur folder.

SETELAH SELESAI
1. Jalankan php -l pada semua file PHP.
2. Buat skrip uji CLI tests/uji_cepat.php (tanpa framework) yang memanggil fungsi langsung dan mencetak LULUS atau GAGAL untuk: Fitur 1: (16,8,7) aman, (16,8,5) waspada, (16,8,4) kritis, (16,8,3) tidak_layak, (33,1,1) error. Fitur 2: (16,8,7,N=2) dan (16,8,7,N=5) dengan hasil yang kamu hitung sendiri dari aturan. Fitur 3: tiga mata kuliah contoh plus satu baris tidak valid.
3. Jalankan skrip itu dan php -S localhost:8000, lalu tunjukkan hasilnya kepada saya.
```

## 2. Hasil dari Freebuff untuk Prompt 1

Keluaran `php tests/uji_cepat.php` yang dijalankan di folder UTS (disalin dari terminal):

```
D:\TUGAS IPPL FREEBUFF\UTS\Cek Kehadiran Kuliah>php tests/uji_cepat.php
== Fitur 1: Cek kelayakan UAS ==
LULUS  aman (16,8,7) -> aman
LULUS  waspada (16,8,5) -> waspada
LULUS  kritis (16,8,4) -> kritis
LULUS  tidak layak (16,8,3) -> tidak_layak
LULUS  error (33,1,1) -> pesan total pertemuan

== Fitur 2: Simulasi bolos ==
LULUS  simulasi (16,8,7,N=2) -> sisa 1, waspada
LULUS  simulasi (16,8,7,N=5) -> sisa -2, tidak layak, lewat batas
LULUS  simulasi N di luar batas (16,8,7,N=9) -> error

== Fitur 3: Rekap mata kuliah ==
LULUS  rekap: 4 baris terisi, baris kosong diabaikan
LULUS  rekap: ringkasan aman/waspada/kritis/tidak_layak/error = 1/1/0/1/1
LULUS  rekap: status tiap mata kuliah sesuai aturan
LULUS  rekap: tanpa baris terisi -> "Isi minimal satu mata kuliah."

Total: 12 uji, 0 gagal.
```

Berkas yang dihasilkan Freebuff dan kini ada di repositori: `index.php`, `includes/kehadiran.php`, `tests/uji_cepat.php`, dan `README.md`.

Pemeriksaan manual di browser (`http://localhost:8000`): ketiga menu (Cek Kelayakan, Simulasi Bolos, Rekap Mata Kuliah) tampil, dan lima kasus Fitur 1 menghasilkan nilai yang sama seperti pada Tugas.

## 3. Prompt 2: Mode Tema (tampilan)

```
Tambahkan fitur TAMPILAN "Mode Tema" pada index.php. Ini hanya perubahan visual. JANGAN mengubah includes/kehadiran.php, nama field formulir, alur POST, parameter ?menu=, aturan perhitungan, maupun hasil di ketiga menu. Semua fungsi dan hasil uji sebelumnya harus tetap sama.

MODE (5): terang, gelap, aurora, senja, kontras.
- terang: tampilan saat ini.
- gelap: latar #0A1220, kartu #121C2E, teks #E6EEF5, teks sekunder #94A7B8, aksen mint #34D399, tombol aksen #FFB547 dengan teks gelap.
- aurora: latar gelap #070B1A dengan 3 gumpalan cahaya blur (hijau #34D399, teal #22D3EE, ungu #8B5CF6) yang bergerak sangat pelan memakai CSS animation; kartu semi-transparan dengan backdrop-filter blur dan border tipis bercahaya; judul dengan gradasi teks.
- senja: gradasi hero #1E1B4B -> #C026D3 -> #FB923C; kartu terang hangat #FFF7ED; tombol aksen #1E1B4B dengan teks putih.
- kontras: latar #000, teks #FFF, aksen kuning #FFE600, border putih 2px, tanpa gradasi dan tanpa animasi.

IMPLEMENTASI
- Seluruh warna memakai CSS custom properties di :root[data-tema="..."]. Komponen (hero, kartu, tombol, lingkaran persentase, kotak status, tabel rekap) hanya membaca variabel, tidak ada warna yang ditulis langsung.
- Pemilih tema: satu kontrol di pojok atas (tombol dengan menu pilihan atau lima tombol bulat kecil berlabel). Bisa dioperasikan dengan keyboard, ada label teks (jangan hanya warna atau ikon), dan menandai tema aktif.
- Simpan pilihan di localStorage ("hadirku-tema"). Terapkan tema lewat skrip kecil inline di <head> sebelum halaman digambar agar tidak berkedip. Bungkus akses localStorage dengan try/catch. Tanpa pilihan tersimpan: ikuti prefers-color-scheme (gelap atau terang).
- Warna status (aman, waspada, kritis, tidak_layak) harus tetap terbaca dan kontras di semua tema (minimal 4.5:1 untuk teks). Status tetap memakai teks selain warna.
- Animasi hanya: perpindahan tema yang halus (transition warna 250ms), cahaya aurora yang bergerak pelan, dan lingkaran persentase terisi. Matikan semua animasi dengan @media (prefers-reduced-motion: reduce) dan pada tema kontras.
- Tanpa library, tanpa CDN, tanpa gambar eksternal. Tetap satu index.php dengan CSS dan JS inline. Semua keluaran tetap di-escape dengan htmlspecialchars.
- Pastikan tema berfungsi di ketiga menu (cek, simulasi, rekap) dan di lebar HP.

SETELAH SELESAI
1. php -l index.php dan php tests/uji_cepat.php. Semua harus tetap LULUS.
2. Uji ulang via curl POST untuk (16,8,7) aman, (16,8,5) waspada, (16,8,4) kritis, (16,8,3) tidak_layak, (33,1,1) error, dan tunjukkan bahwa nilainya sama seperti sebelumnya.
3. Tambahkan satu paragraf "Mode Tema" di README.md.
```

## 4. Hasil dari Freebuff untuk Prompt 2

Hasil yang terlihat pada aplikasi (tangkapan layar `localhost:8000`): pemilih **Mode Tema** dengan lima pilihan (Terang, Gelap, Aurora, Senja, Kontras) tampil di pojok atas, dan tema Aurora serta Gelap berfungsi di menu Cek Kelayakan, Simulasi Bolos, dan Rekap Mata Kuliah.

Pada tangkapan layar terminal akhir sesi, Freebuff terlihat menjalankan perintah pembuatan lima berkas tema (keluaran: `terang dibuat`, `gelap dibuat`, `aurora dibuat`, `senja dibuat`, `kontras dibuat`), lalu menjalankan server sementara di port 8001 untuk menguji tema. Setelah itu muncul pesan:

```
Error
Your free session ended, so the agent stopped here. Send a message to start a new session and continue.
```

Artinya sesi gratis berakhir di tengah pengujian tema oleh Freebuff. Pengujian akhir tema (kelima kasus Fitur 1 dan `php tests/uji_cepat.php`) dilakukan ulang secara manual oleh mahasiswa setelah itu, dan hasilnya sesuai (lihat bagian 2).

## 5. Pengujian Analisis Nilai Batas (UTS)

Pengujian nilai batas pada laporan UTS (enam kasus total pertemuan 0, 1, 2, 31, 32, 33) **dijalankan sendiri oleh mahasiswa** lewat antarmuka browser, bukan oleh Freebuff. Bukti tangkapan layarnya ada di folder `docs/bukti/`.
