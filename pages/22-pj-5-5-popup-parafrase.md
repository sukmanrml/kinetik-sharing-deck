# PJ (4/4): popup parafrase

<span v-click="1"></span><span v-click="2"></span><span v-click="3"></span><span v-click="4"></span>

<Shot id="pj-paraphrase" :clicks="$clicks" />

<!--
Menekan tombol Isi parafrase tadi membuka popup ini. PJ menulis satu parafrase atau lebih untuk satu RK. Tiap entri punya target, satuan, dan capaian sendiri, dan persen RK adalah rata-rata persen entrinya. Di Tabel Rapat, PJ, pimpinan, dan admin dapat mengklik RK untuk melihat kegiatan anggota; anggota hanya melihat hasil parafrase.
[click] Pertama, di kiri ada kontribusi tiap anggota. PJ membaca, lalu bisa mengambil kalimatnya.
[click] Kedua, di kanan PJ menulis parafrase sendiri. Tidak ada isi otomatis, karena ini memang butuh penilaian PJ.
[click] Ketiga, target, satuan, dan capaian untuk RK itu, berupa angka.
[click] Keempat, simpan. Tidak ada kunci: parafrase boleh diubah lagi kapan saja. Hanya PJ yang menulis. Teksnya dibaca semua anggota tim dan pimpinan sebagai hasil rapat. RK yang belum ditulis tidak muncul bagi mereka. Semua parafrase minggu itu juga bisa dibaca sekaligus di tab Tabel Rapat Mingguan, dengan susunan Rapat Mingguan yang sama seperti file Unduh Excel. Rekap bulanan punya tab serupa, Tabel Rapat Bulanan, yang juga memuat deadline, permasalahan, solusi, dan rencana tindak lanjut dari kendala yang ditulis PJ di popup RK yang sama.
-->
