# Gambaran teknis dalam satu slide

<div class="flow">
<div class="step"><span class="n">1</span><b>Frontend</b>Vue 3 dan TypeScript, komponen shadcn-vue, Tailwind.</div>
<div class="step"><span class="n">2</span><b>Backend</b>Laravel 13 dengan Inertia: satu codebase, tanpa API terpisah untuk frontend.</div>
<div class="step"><span class="n">3</span><b>Database</b>PostgreSQL di production, SQLite untuk development dan CI.</div>
<div class="step goal"><span class="n">4</span><b>kipApp</b>Dibaca dan ditulis lewat satu layer khusus.</div>
</div>

<div class="card warn" style="margin-top:1rem"><b>Kendala hosting:</b> shared hosting, tanpa akses SSH, versi PHP dan OpenSSL ditentukan penyedia. Banyak keputusan yang mempertimbangkan hal-hal ini.</div>

<!--
Gambaran teknis dalam satu slide. Tidak perlu hafal, yang penting polanya.
Frontend memakai Vue dengan TypeScript. Backend-nya Laravel, dengan Inertia, yaitu cara menghubungkan Laravel dan Vue tanpa membuat API terpisah untuk frontend. Database-nya PostgreSQL di production. Untuk development dan CI kami pakai SQLite, jadi tes berjalan cepat, dan karena itu kami menjaga agar semua query bisa jalan di dua jenis database.
Layer terakhir, kipApp, tidak dipanggil dari mana-mana, hanya lewat satu layer khusus. Itu inti slide berikutnya.
Satu kendala yang membentuk banyak keputusan: kami memakai shared hosting. Tidak ada SSH, dan versi PHP serta OpenSSL ditentukan penyedia. Nanti kita lihat dampaknya pada deploy dan keamanan.
-->
