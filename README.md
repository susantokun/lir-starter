# lir-starter

Kerangka proyek Laravel yang dipasang oleh [lir-kit](https://github.com/susantokun/lir-kit): Inertia, React, Tailwind v4,
shadcn (Base UI), dan Fortify. Repo ini hanya berisi Laravel polos; tampilan dan fiturnya datang dari lir-kit.

## Buat proyek

```bash
laravel new nama-proyek --using=susantokun/lir-starter --database=sqlite --pest --npm --boost --no-interaction
cd nama-proyek
composer run dev
```

Buka `/login` dan masuk dengan `superadmin@example.com` / `password`.

- Akun demo hanya dibuat saat `APP_ENV=local`. **Hapus sebelum aplikasi dipakai sungguhan.**
- Tidak mau Laravel Boost: ganti `--boost` dengan `--no-boost`.

## Pakai MySQL

```bash
laravel new nama-proyek --using=susantokun/lir-starter --database=mysql --pest --npm --boost
cd nama-proyek
php artisan db:seed
```

- Tanpa `--no-interaction`, `laravel new` menawarkan membuat databasenya bila belum ada (namanya nama folder dengan `-`
  menjadi `_`, mis. `nama_proyek`).
- `db:seed` mengisi akun demo dan peran di MySQL.
