# Star Catcher (Unity) — Paket Starter

Paket ini berisi script dan sprite untuk membuat ulang game Star Catcher (HTML5) di Unity 6 (2D).
Scene dan prefab dibuat sendiri di kelas mengikuti slide.

## Isi

| File | Fungsi | Padanan di versi HTML5 |
|---|---|---|
| Assets/Scripts/GameManager.cs | CONFIG, skor, nyawa, waktu, spawn, mulai/selesai | `CONFIG`, `startGame()`, `step()`, `endGame()` |
| Assets/Scripts/PlayerController.cs | Gerak wadah kiri/kanan | blok `keys` + `player` di `step()` |
| Assets/Scripts/FallingItem.cs | Bintang/meteor jatuh dan tabrakan | objek di array `items` |
| Assets/Scripts/HoldButton.cs | Tombol layar Kiri/Kanan (HP) | tombol `#left` / `#right` |
| Assets/Sprites/*.png | Star, Meteor, Paddle | `star.svg` + gambar canvas |
| .gitignore | Folder Unity yang tidak di-commit | — |

## Cara pakai

1. Buat proyek baru di Unity Hub: template **Universal 2D**, nama `StarCatcherUnity`.
2. Salin folder `Assets/Scripts` dan `Assets/Sprites` ke folder `Assets` proyek.
3. Salin `.gitignore` ke folder akar proyek (sejajar dengan folder `Assets`).
4. Pastikan **Edit > Project Settings > Player > Active Input Handling** = `Input System Package (New)` atau `Both`.
5. Ikuti langkah di slide "Star Catcher di Unity".

## Pengaturan sprite

Pilih ketiga PNG, lalu di Inspector: Texture Type = `Sprite (2D and UI)`, Pixels Per Unit = `100`, klik Apply.
Dengan kamera Orthographic Size 5, ukuran sprite sudah menyerupai versi HTML5 (800 x 450).

## Hak penggunaan

Kode dan aset ini boleh dipakai, dimodifikasi, dan dipublikasikan untuk pembelajaran.
