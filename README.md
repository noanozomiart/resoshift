# ResoShift

Pengubah resolusi layar Android untuk tampilan iPad view. Gratis, tanpa iklan, semua fitur terbuka.

**[Unduh ResoShift 1.5.5 (APK)](https://github.com/noanozomiart/resoshift/raw/main/ResoShift-1.5.5.apk)**

Tautannya diketuk tapi tidak terjadi apa-apa? Kalau halaman ini terbuka di dalam TikTok, ketuk titik tiga di pojok atas, pilih buka di browser, lalu unduh dari Chrome.

Perlu Android 8 ke atas dan aplikasi [Shizuku](https://shizuku.rikka.app/). Mode **Direct** perlu Android 12 ke atas. Di Android 16 ke atas, pakai Shizuku 13.6 atau yang lebih baru. Kalau Shizuku tidak bisa dipakai di HP kamu, lihat [Shizuku sering mati](#shizuku-sering-mati).

## Cara pakai

1. Pasang dan jalankan Shizuku. Di Android 11 ke atas bisa tanpa komputer.
2. Pasang APK ResoShift, buka, lalu ketuk **Beri Izin**.
3. Pilih bentuk layar dan game, lalu ketuk **MULAI**.
4. Selesai main di mode **Layar penuh**, buka daftar aplikasi terakhir lalu geser ResoShift sampai tertutup. Kalau game tertutup sendiri, ResoShift kembali ke halaman utamanya.
5. Selesai main di mode **Direct**, tutup game dari daftar aplikasi terakhir.
6. Selesai main di mode **Bingkai hitam**, ketuk **RESET** supaya layar kembali normal.

Kalau tombol **RESET** tampil, ketuk dulu sebelum menghapus aplikasi. Menghapus aplikasi tidak mengembalikan layar.

## Game lag atau HP panas?

Nyalakan **Mode ringan**. Game jadi lebih ringan, tapi gambarnya lebih buram. Kalau dimatikan, gambar di mode **Layar penuh** setajam layar biasa.

## Gambar burik atau pecah?

Di bentuk 4:3, PUBG menggambar lebih sedikit titik daripada di layar biasa, lalu gambarnya ditarik selebar layar. Itu sebabnya terlihat lebih burik, walau grafiknya sudah HD.

- Nyalakan **Mode tajam** di ResoShift. Garis tepi jadi lebih jelas, tetapi HP bekerja lebih berat. Hanya berlaku di **Layar penuh**.
- Atau pilih bentuk yang lebih lebar, misalnya 16:10 atau 16:9. Pandangannya lebih sempit dari 4:3, tetapi gambarnya lebih jelas.

## Angka FPS dan kondisi HP

Halaman utama menampilkan memori, suhu, RAM, dan baterai HP. Kalau **Angka FPS saat main** dinyalakan, FPS, suhu, RAM, dan baterai juga tampil kecil di atas game. Geser untuk memindahkannya.

## Mode Direct (uji coba)

Perlu Android 12 ke atas. Game dibuka langsung di layar HP lalu ditarik sampai penuh, jadi FPS tidak dibatasi 60. Layar utama dan aplikasi lain tetap berukuran normal.

- Baru dicoba di Infinix GT 30 Pro dengan Android 16.
- Layar PUBG kadang hitam sebentar kalau kamu pindah aplikasi waktu game masih loading. Tunggu beberapa detik.
- Di HP dengan prosesor MediaTek, Direct menjaga batas kecepatan khusus game yang sudah ada di HP, supaya FPS tidak anjlok lama waktu ramai. HP bisa terasa lebih hangat.
- Kalau muncul pesan **Direct tidak bisa dipakai di HP ini**, ketuk **Salin laporan** lalu kirim lewat Issues, dan main dulu di **Layar penuh**.

## Kapan tidak memakai Layar penuh

- **Android 13 ke bawah:** **Layar penuh** paling tinggi 60 FPS. Untuk 90 FPS ke atas, coba **Direct** atau **Bingkai hitam**.
- **HP yang tidak mengizinkan game dibuka di layar kedua**, umumnya HP RAM kecil: **Layar penuh** tidak bisa dipakai. Coba **Direct** atau **Bingkai hitam**.
- **Huawei dengan Android 10:** HP bisa memindahkan game kembali ke layar biasa. ResoShift mencoba menariknya lagi. Kalau tetap ditolak, muncul pesan untuk memakai **Bingkai hitam**.

## Layar hitam setelah logo game?

Nyalakan **Mode cadangan** di ResoShift, lalu ketuk **MULAI** lagi. Gerakan di layar bisa sedikit terlambat. Cara ini belum tentu berhasil di semua HP.

Kalau masih hitam, tunggu 1 menit, buka lagi ResoShift, lalu ketuk **Salin laporan** di bawah tombol MULAI. Tempel laporannya di Issues.

## Game tidak terbuka?

Buka aplikasi Shizuku sebentar, kembali ke ResoShift, lalu ketuk **MULAI** lagi. Kalau muncul tulisan error, foto layarnya dan kirim lewat Issues.

## Game tertutup sendiri di tengah main?

Nyalakan juga **Debugging USB** di Opsi pengembang, lalu pastikan Shizuku masih berjalan. Kalau hanya Debugging nirkabel yang nyala, Android menghentikan Shizuku begitu WiFi putus, dan game di **Layar penuh** ikut tertutup.

Kalau masih terjadi, buka lagi ResoShift, ketuk **Salin laporan** di bawah tombol MULAI, lalu tempel di Issues.

## Shizuku sering mati?

ResoShift bisa dinyalakan tanpa Shizuku. Nyalakan dulu **Debugging USB** di Opsi pengembang. Di Xiaomi, Redmi, dan Poco nyalakan juga **Debugging USB (Setelan keamanan)**.

**Dari HP**, pakai aplikasi yang punya akses ADB, misalnya Brevent:

1. Buka ResoShift, ketuk **Nyalakan tanpa Shizuku**, lalu salin perintah untuk HP.
2. Tempel di Brevent lewat menu **Exec Command**, lalu jalankan.

**Dari PC** yang sudah ada [ADB](https://developer.android.com/tools/releases/platform-tools)-nya, colok HP lalu jalankan:

```
adb shell "content read --uri content://com.resoshift.app.vscreen | sh"
```

Kalau berhasil, status di ResoShift menjadi **Terhubung lewat ADB**. Kabelnya boleh dicabut, tetapi Debugging USB harus tetap nyala. Ulangi setiap HP dinyalakan ulang.

## Sentuhan tidak masuk di Xiaomi, Redmi, atau Poco?

Buka Opsi pengembang, nyalakan **Debugging USB (Setelan keamanan)**, nyalakan ulang HP, lalu jalankan Shizuku lagi. Bisa juga pakai mode **Direct**.

## Perlu diketahui

- Dikembangkan di Infinix GT 30 Pro. Hasil di HP lain bisa berbeda.
- Pembuat game bisa saja melarang pengubah resolusi. Risiko pada akun game ditanggung sendiri.
- ResoShift tidak berafiliasi dengan pembuat game mana pun.

## Donasi

Kalau terbantu, boleh berdonasi seikhlasnya di [Saweria](https://saweria.co/noanozomi).

Ada masalah? Tulis di [Issues](https://github.com/noanozomiart/resoshift/issues). Sebutkan merek HP dan versi Androidnya. [Kebijakan privasi](kebijakan-privasi.html).
