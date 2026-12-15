# Infrastruktur: shared hosting yang membatasi desain

<p class="lead" style="margin:.1rem 0 .4rem">Tanpa SSH, tanpa background process yang menyala terus. Itu menentukan cara kerja semua scheduled job.</p>

```mermaid {scale: 0.55}
flowchart TB
  GH["GitHub: CI lint, tsc, test, build, audit"] --> DEV["Laptop developer: deploy.sh membuat zip"]
  DEV -->|"upload lewat panel hosting"| PHP["Shared hosting tanpa SSH: PHP 8.4, OpenSSL penyedia usang"]
  SCH["Task Scheduler tiap 5 menit"] --> QW["queue:work sampai kosong, tanpa daemon"]
  PHP --> PG[("PostgreSQL: data, cache, queue")]
  QW --> PG
```

<!--
Aplikasi berjalan di shared hosting tanpa SSH. Pembaruan dikirim sebagai zip lewat panel. Tidak ada worker yang menyala terus, jadi Task Scheduler menjalankan schedule:run tiap lima menit dan queue dikerjakan sampai kosong. PostgreSQL menyimpan data, cache, dan queue. OpenSSL penyedia sudah usang, jadi CA bundle dikirim bersama aplikasi. Bila integrasi BKN butuh job yang berjalan lama, hosting perlu dipikirkan ulang.
-->
