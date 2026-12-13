# Flowork Slint Theme Workspace

Repositori ini berisi sumber visual desktop Flowork yang aman untuk dikerjakan
bersama Gemini: komponen Slint di `ui/` dan wallpaper di `assets/`. Kode Rust,
binary, token, dan data sistem tidak disalin ke sini.

Sumber utama aplikasi tetap berada di repositori privat
`pujikhikmah1-collab/DESKTOP-AGENT`, pada
`core/engine/flowork-slint-preview/`. Isi `ui/` dan `assets/` di repo ini adalah
salinan desain saat ini agar dapat ditinjau dan diubah terpisah.

## Alur desain

1. Edit file `.slint` di `ui/` dan aset visual di `assets/`.
2. Pertahankan callback, property, dan nama komponen yang dipakai oleh aplikasi,
   kecuali perubahan API memang diperlukan.
3. Terapkan perubahan ke crate privat, lalu jalankan `cargo test` dan build
   release sebelum dipasang.

Panel atas menampilkan aplikasi yang sedang terbuka. Judul dibatasi maksimal
10 karakter; klik nama untuk fokus, tombol `×` atau klik tengah untuk menutup.

`theme.slint` menyimpan token warna dan radius bersama. Komponen UI lain masih
memakai beberapa warna langsung, jadi perubahan desain dapat mencakup file
Slint terkait, bukan hanya token tersebut.
