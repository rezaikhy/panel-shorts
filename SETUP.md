# Setup gratis: login YouTube untuk Panel Shorts

Semua langkah ini gratis dan tidak butuh kartu kredit. Cukup dilakukan sekali.

1. Buka https://console.cloud.google.com, lalu login dengan akun Google pemilik channel.
2. Buat proyek baru, misalnya `panel-shorts`.
3. Buka **APIs & Services > Library**, cari **YouTube Data API v3**, lalu klik **Enable**.
4. Buka **APIs & Services > OAuth consent screen** (atau **Google Auth Platform**):
   - User type: **External**. Isi nama aplikasi dan email.
   - Status publikasi: biarkan **Testing**.
   - Di **Test users**, tambahkan email Google pemilik channel.
5. Buka **APIs & Services > Credentials > Create credentials > OAuth client ID**:
   - **Untuk panel online (GitHub Pages):** pilih tipe **Web application**. Di **Authorized JavaScript origins** isi `https://rezaikhy.github.io`. Salin **Client ID**, lalu tempel di tab **Setelan** pada panel.
   - **Untuk panel lokal / script `upload_yt.py`:** buat satu client lagi dengan tipe **Desktop app**. Klik **Download JSON**, lalu simpan sebagai `D:\shorts\yt\client_secret.json`. Jangan pernah meng-upload file ini ke GitHub.
6. Saat login pertama kali, Google akan menampilkan peringatan "Google hasn't verified this app". Klik **Continue**, karena aplikasinya milik Anda sendiri.

Catatan:
- Kuota gratisnya 10.000 unit per hari. Satu upload memakai 1.600 unit, jadi kira-kira 6 video per hari. Statistik hampir tidak memakai kuota.
- Proyek yang belum diaudit Google akan mengunggah video sebagai **privat**. Ubah ke publik di YouTube Studio, atau ajukan audit (gratis) di formulir YouTube API Services.
- Dalam status Testing, token login berlaku 7 hari. Setelah itu cukup login ulang.
