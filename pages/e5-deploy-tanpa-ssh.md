# Deploy tanpa SSH: lima langkah yang bisa diulang

<div class="flow">
<div class="step"><span class="n">1</span><b>Migration</b>Perubahan schema database dijalankan dari komputer lokal ke database production.</div>
<div class="step"><span class="n">2</span><b>Build</b>Satu script membuat file zip: asset hasil build, dependency, config production.</div>
<div class="step"><span class="n">3</span><b>Upload</b>Zip di-upload dan di-extract lewat panel hosting.</div>
<div class="step"><span class="n">4</span><b>Setup</b>Satu URL khusus menjalankan cache dan storage link, lalu menghapus dirinya.</div>
<div class="step goal"><span class="n">5</span><b>Periksa</b>Buka halaman, lihat apakah jalan.</div>
</div>

<p class="small" style="margin-top:1rem">Scheduled job (sinkronisasi, pengingat) memakai Task Scheduler hosting yang memanggil satu perintah tiap lima menit.</p>

<!--
Deploy tanpa SSH. Dengan shared hosting, kami tidak bisa masuk ke server dan menjalankan perintah seenaknya. Jadi prosesnya kami buat tetap sederhana dan bisa diulang.
Satu, migration. Perubahan schema database dijalankan dari komputer lokal langsung ke database production. Dua, satu script membuat file zip berisi asset hasil build, dependency, dan config production. Tiga, zip di-upload dan di-extract lewat panel hosting. Empat, kami membuka satu URL setup yang menjalankan cache, lalu menghapus dirinya sendiri. Lima, kami membuka aplikasi dan memeriksa.
Satu pesan buat siapa pun yang sering deploy manual: tulis langkahnya jadi script. Setelah script itu ada, deploy berhenti menjadi acara menegangkan.
Scheduled job, seperti sinkronisasi dan pengingat, memakai Task Scheduler hosting yang memanggil satu perintah tiap lima menit.
-->
