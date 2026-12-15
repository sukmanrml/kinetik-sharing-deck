# Arsitektur target: tambah adapter, bukan rewrite

<p class="lead" style="margin:.1rem 0 .4rem">Contract (interface) yang sudah ada memisahkan fitur dari sumber datanya.</p>

```mermaid {scale: 0.6}
flowchart TB
  UI["Layar dan aksi Kinetik"] --> PORT["Contract: activity source, structure source, writer"]
  PORT --> KA["Adapter kipApp (ada)"]
  PORT --> MK["Adapter mock (ada)"]
  PORT --> FA["Adapter file: arsip Excel dan impor e-Kinerja (dibangun sekarang)"]
  PORT -.-> EA["Adapter API e-Kinerja (hanya bila BKN memberi akses)"]
  PORT --> DB[("Database Kinetik: catatan riwayat")]
```

<!--
Fitur Kinetik tidak berbicara langsung ke kipApp. Semuanya lewat contract: activity source, structure source, dan writer, dengan implementasi kipApp dan mock. Migrasi ke e-Kinerja berarti menambah adapter. Adapter file bisa dibangun sekarang: arsip Excel dan impor laporan e-Kinerja. Adapter API e-Kinerja hanya mungkin bila BKN memberi akses resmi. Database Kinetik menjadi catatan riwayat yang tidak hilang bila kipApp dimatikan.
-->
