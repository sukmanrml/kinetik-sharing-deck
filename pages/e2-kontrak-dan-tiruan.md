# Pola yang menyelamatkan kami: contract dan mock

<div class="grid2">
<div class="card"><b>Contract.</b> Satu daftar "apa yang bisa dilakukan": ambil RK, kirim kegiatan, nilai SKP. Tidak peduli siapa yang menjalankannya.</div>
<div class="card"><b>Dua implementasi.</b> <i>Api</i> bicara dengan kipApp sungguhan. <i>Mock</i> berpura-pura, dengan data contoh, untuk test dan development.</div>
</div>

<div class="flow" style="margin-top:1rem">
<div class="step"><span class="n">1</span><b>Kode aplikasi</b>Memanggil contract, tidak tahu implementasinya.</div>
<div class="step goal"><span class="n">2</span><b>Satu nilai config</b>Memilih Api atau Mock saat aplikasi menyala.</div>
<div class="step"><span class="n">3</span><b>Test dan screenshot</b>Selalu memakai Mock, tidak pernah menyentuh kipApp.</div>
</div>

<!--
Ini pola yang paling menyelamatkan kami. Namanya contract dan mock.
Contract itu daftar apa yang bisa dilakukan: ambil RK, kirim kegiatan, nilai SKP. Aplikasi hanya tahu contract ini. Di belakangnya ada dua implementasi. Api berbicara dengan kipApp sungguhan. Mock berpura-pura, dengan data contoh.
Satu nilai config memilih yang mana saat aplikasi menyala. Test dan screenshot buku pedoman selalu memakai Mock.
Manfaatnya ada tiga. Pertama, kami tidak pernah menguji dengan data pegawai sungguhan. Kedua, kami bisa membangun fitur sebelum API-nya jelas. Ketiga, ketika kipApp berubah, yang perlu diperbaiki hanya satu tempat.
Ini bukan trik khusus Laravel. Pola yang sama bisa dipakai di tim mana pun yang bergantung pada sistem milik pihak lain.
-->
