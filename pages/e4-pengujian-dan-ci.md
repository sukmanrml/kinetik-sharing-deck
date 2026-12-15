# Testing: test ikut dalam perubahan yang sama

<div class="flow">
<div class="step"><span class="n">1</span><b>Tulis test</b>Bersama kode fitur, dalam commit yang sama. Tidak ditunda.</div>
<div class="step"><span class="n">2</span><b>Pull request</b>Setiap perubahan lewat PR. Tidak ada yang langsung ke main branch.</div>
<div class="step"><span class="n">3</span><b>CI otomatis</b>Lint PHP dan frontend, type check, test, build, vulnerability scan.</div>
<div class="step goal"><span class="n">4</span><b>Approval orang lain</b>Akun yang berbeda memberi approval, lalu di-merge.</div>
</div>

<div class="card" style="margin-top:1rem"><b>Aturan praktis:</b> tidak ada panggilan langsung ke kipApp production untuk menguji. Kami mengikuti parameter yang dipakai API itu sendiri, dan memastikannya dengan Mock.</div>

<!--
Testing. Kami menulis test bersama kode fitur, dalam commit yang sama. Tidak ditunda ke nanti, karena nanti biasanya tidak pernah datang.
Setiap perubahan lewat pull request. Server CI menjalankan enam check: lint PHP, lint frontend, type check TypeScript, test, build, dan vulnerability scan. Satu yang gagal, perubahan tidak bisa di-merge.
Lalu orang lain, atau akun lain, memberi approval. Aturan ini terasa lambat di awal, tapi menyelamatkan kami beberapa kali.
Satu aturan praktis yang penting: kami tidak menguji dengan memanggil kipApp production. Fitur yang menulis ke kipApp ditulis mengikuti parameter yang dipakai API itu sendiri, diperiksa dengan Mock, dan baru dinyalakan lewat saklar saat siap.
-->
