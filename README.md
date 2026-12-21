# Star Catcher (Unity 6 — Web Browser Game)

Proyek UAS Web Browser Game (**Pertemuan 14–16**) yang dibuat ulang dari versi HTML5 ke **Unity 6 (2D)** dan dipublikasikan ke **GitHub Pages** melalui Unity Web Export.

- **Nama:** Serafim Kinasih Putri
- **NIM:** 02423147395
- **Mainkan Online (GitHub Pages):** https://seraphism.github.io/StarCatcherUnity/
- **Repository GitHub:** https://github.com/seraphism/StarCatcherUnity
- **Versi Pembanding HTML5:** https://seraphism.github.io/StarCatcher/ (Repo: https://github.com/seraphism/StarCatcher)

## Fitur Tambahan dari Game Awal
1. **Efek suara (`AudioSource` + `PlayOneShot`):** memutar suara chime (`Assets/Audio/star_catch.wav`) setiap kali bintang berhasil tertangkap.
2. **Efek partikel:** memunculkan percikan partikel emas (`Assets/Prefabs/StarCatchParticle.prefab` dengan `StarParticleMat.mat`) di posisi bintang yang tertangkap.
3. **Skor tertinggi (`PlayerPrefs`):** menyimpan dan menampilkan skor tertinggi secara otomatis pada `MessagePanel` dan teks status di layar.
4. **Publikasi Unity Web Export:** build WebGL (`800×450`, template `Default`, kompresi `Gzip` + `Decompression Fallback`) ke folder `docs/` agar dapat langsung dimainkan di GitHub Pages.

## Kontrol
- **Keyboard:** Panah kiri/kanan atau `A` / `D` untuk menggerakkan wadah, `Enter` untuk mulai ulang.
- **Layar sentuh / HP:** tahan tombol **Kiri** atau **Kanan** di layar.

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
