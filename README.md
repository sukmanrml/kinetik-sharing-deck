# Dari spreadsheet ke aplikasi: cerita Kinetik

Deck Slidev (Bahasa Indonesia, 16:9, 91 slide, sekitar 90 menit) untuk Sharing Session BPS Provinsi Sulawesi Tengah, Rabu 16 Desember 2026. Benang merahnya: insight dan nilai tambah Kinetik dibanding kipApp.
Penyaji: Sukma Nirmala Dewi, S.Tr.Stat., Tim Metodologi dan Teknologi Informasi (MTI).

Bagian: 1 masalah dan gagasan, 2 walkthrough fitur dengan demo, 3 di balik layar, 4 evaluasi dan rencana tindak lanjut.

## Perintah

```bash
pnpm install
pnpm dev     # pratinjau di http://localhost:3030; catatan penyaji tampil di /presenter
pnpm build   # situs statis di dist/
pnpm export  # PDF
```

## Catatan penyaji

Naskah lisan ada di komentar HTML di akhir tiap berkas di `pages/`. Pada situs yang dipublikasikan, catatan hanya tampil bila alamatnya memakai `?showNotes=1`, misalnya `https://<pengguna>.github.io/kinetik-sharing-deck/?showNotes=1`. Alamat itu membuka tampilan presenter, dan parameternya terbawa saat pindah slide. Tanpa parameter, rute presenter dialihkan kembali ke slide.

Ini hanya menyembunyikan catatan dari pembaca biasa. Catatan tetap ada di berkas JavaScript dan di repositori publik, jadi jangan menaruh rahasia di dalamnya. Logikanya ada di `setup/main.ts`.

Bagian demo (slide 45) memakai akun contoh, bukan akun pegawai.
