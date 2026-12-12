# Aplikasi Gratis UMKM — Pradana JP

Rumah permanen aplikasi gratis Seri Bisnis Harian (channel Pradana JP).
Dihosting gratis di GitHub Pages, jadi link di deskripsi video tidak pernah mati
dan kamera HP bisa jalan (HTTPS).

## Isi repo

| Folder | Aplikasi | Alamat setelah Pages aktif |
|---|---|---|
| `index.html` | Halaman depan daftar aplikasi | `https://pradanajp.github.io/pradana-jp-aplikasi/` |
| `pos-kelontong/` | POS toko kelontong: kasir, scan barcode kamera/scanner eksternal, stok, laporan — gratis tanpa batas produk | `https://pradanajp.github.io/pradana-jp-aplikasi/pos-kelontong/` |
| `kalkulator-depot-air/` | Kalkulator HPP depot air isi ulang (kode akses gratis di video) | `https://pradanajp.github.io/pradana-jp-aplikasi/kalkulator-depot-air/` |

## Cara mengaktifkan (sekali saja)

1. Buat repo publik baru bernama `pradana-jp-aplikasi` di akun GitHub `pradanajp`.
2. Upload semua isi folder ini ke repo (Add file → Upload files), commit.
3. Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.
4. Tunggu ±1 menit, alamat di tabel atas langsung hidup.

## Menambah aplikasi episode berikutnya

1. Buat folder baru, misalnya `kalkulator-ayam-geprek/`, isi `index.html` aplikasinya.
2. Tambahkan kartunya di `index.html` halaman depan.
3. Commit — link deskripsi video episode itu: `https://pradanajp.github.io/pradana-jp-aplikasi/kalkulator-ayam-geprek/`

## Kode akses

Kode akses tiap episode disimpan sebagai hash SHA-256 di dalam file aplikasi,
jadi tidak terbaca dari view-source/GitHub. Kode aslinya hanya muncul di video
menjelang akhir, di menit yang acak.
