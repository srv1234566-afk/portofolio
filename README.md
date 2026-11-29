# Website Biodata

Website biodata diri satu halaman dengan menu bawah bergaya liquid glass. Dibuat dengan HTML, CSS, dan JavaScript biasa, tanpa framework dan tanpa proses build.

## Fitur

- Tab **Home**: profil, tentang saya, daftar website yang dibuat, donasi dan saweran, media sosial.
- Tab **Penghargaan**: daftar penghargaan.
- Tab **Galeri**: kumpulan foto dengan tampilan layar penuh.
- Tab **Edit**: ubah semua isi di atas setelah login.
- Tema Terang, Gelap, dan Otomatis, serta tampilan khusus layar landscape.

## Cara memasang di GitHub Pages

1. Buat repositori baru di GitHub, atur ke **Public**.
2. Klik **Add file > Upload files**, lalu tarik semua file di folder ini (`index.html`, `README.md`, `.nojekyll`) ke halaman itu.
3. Klik **Commit changes**.
4. Buka **Settings > Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
6. Tunggu beberapa menit. Alamat websitenya muncul di halaman Pages, biasanya berbentuk `https://NAMAKAMU.github.io/NAMA-REPOSITORI/`.

Tampilan menu GitHub bisa berubah. Kalau berbeda, cek dokumentasi GitHub Pages.

## Cara memasang di Vercel

Website ini hanya satu file `index.html`, jadi tidak perlu build dan tidak perlu file pengaturan.

**Lewat GitHub (disarankan)**

1. Unggah file ke repositori GitHub seperti langkah di atas.
2. Buka vercel.com, masuk, lalu klik **Add New > Project**.
3. Pilih repositori tadi pada **Import Git Repository**.
4. Pada **Framework Preset** pilih **Other**. Kosongkan **Build Command** dan **Output Directory**.
5. Klik **Deploy**. Alamat webnya berakhiran `.vercel.app`.

**Lewat terminal**

1. Pasang Node.js, lalu jalankan `npm i -g vercel`.
2. Masuk ke folder yang berisi `index.html`, jalankan `vercel`, dan ikuti pertanyaannya.
3. Jalankan `vercel --prod` untuk rilis final.

Tampilan menu Vercel bisa berubah. Kalau berbeda, cek dokumentasi Vercel.

## Cara mengubah isi

- Isi menu Edit tersimpan di browser perangkat yang dipakai mengedit, jadi pengunjung lain tidak melihat perubahan itu.
- Supaya semua pengunjung melihat isi yang sama, ubah isi awalnya langsung di `index.html`. Cari tulisan berikut:
  - `var DEF=` untuk nama, peran, dan tentang saya
  - `var DEFS=` untuk daftar website
  - `var DEFA=` untuk penghargaan awal
- Setelah mengubah file di GitHub, klik ikon pensil pada `index.html`, edit, lalu **Commit changes**.

## Cara mengganti kata sandi login

1. Buka website, tekan F12, buka tab **Console**, lalu tempel kode ini (ganti `nama:sandi` dengan nama pengguna dan kata sandi barumu, dipisah titik dua):

   ```js
   crypto.subtle.digest('SHA-256',new TextEncoder().encode('nama:sandi')).then(b=>console.log([...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')))
   ```

2. Salin deretan huruf dan angka yang muncul.
3. Di `index.html`, cari `var HASH=` dan ganti isi di dalam tanda kutip dengan deretan tadi.

## Catatan

- Login hanya penghalang sederhana yang berjalan di browser, bukan keamanan yang kuat. Jangan dipakai untuk melindungi data rahasia.
- Repositori publik berarti semua isi `index.html` bisa dibaca siapa pun. Jangan menulis data pribadi yang tidak ingin dibagikan.
- Font dimuat dari Google Fonts dan kode QR dari cdnjs, jadi halaman butuh internet.
