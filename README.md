# lir-starter

Kerangka proyek Laravel yang dipasang oleh [lir-kit](https://github.com/susantokun/lir-kit): Inertia, React, Tailwind v4, shadcn (Base UI), dan Fortify.

```bash
laravel new nama-proyek --using=susantokun/lir-starter
cd nama-proyek
composer run dev
```

Tanpa pertanyaan sama sekali (Laravel Boost disetel hanya untuk Claude Code lewat `boost.json`; ganti `--boost` dengan `--no-boost` bila tidak mau):

```bash
laravel new nama-proyek --using=susantokun/lir-starter --database=sqlite --pest --npm --boost --no-interaction
```

`laravel new` sendiri yang menanyakan Boost, sebelum kerangka ini diunduh, jadi tidak bisa diatur dari sini: pakai `--boost` atau `--no-boost` agar tidak ditanya.

Saat `APP_ENV=local`, akun demo `superadmin@example.com` (kata sandi `password`) dibuat dan ditampilkan di halaman masuk. **Hapus akun itu sebelum aplikasi dipakai sungguhan.**

Database bawaannya SQLite. Untuk MySQL (`--database=mysql`), **buat databasenya dulu, sebelum `laravel new`**; namanya nama folder dengan `-` menjadi `_`, tanpa itu muncul `Unknown database`:

```sql
CREATE DATABASE nama_proyek;
```

Setelah terpasang jalankan `php artisan db:seed`, karena data awal dari pemasangan masuk ke SQLite. Database belum sempat dibuat: buat sekarang, lalu `php artisan migrate` dan `php artisan db:seed`.

Repo ini hanya berisi Laravel polos. Tampilan dan fiturnya berasal dari `lir-kit`, jadi perubahan dibuat di sana.
