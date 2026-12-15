# Tukang Sepatu yang Merampok Balai Kota (Kapten Köpenick, 1906)

Proyek animasi stickman-advanced dengan narasi bahasa Indonesia. Durasi video 63,5 detik, 1.914 frame, 30 fps, vertikal 1080x1920.

## Status jujur
- Scene sudah dibangun dengan sukses di Blender 4.0.2 (16.272 objek, 32 shot). Semua 269 kata penanda waktu sudah cocok dengan `timing.json`.
- **Belum ada satu pun frame yang dirender.** VM tempat saya bekerja hanya punya 4 GB RAM dan tanpa GPU, jadi Blender kehabisan memori saat mulai merender. Tidak ada still yang sudah saya periksa.
- Timing kata dihitung dari jeda rekaman, bukan Whisper. Batas jeda tepat, kata di dalam frasa bisa meleset 0,1 sampai 0,2 detik.
- Art pack buatan AI dipakai atas persetujuan Anda untuk video ini. Video ini hanya uji, jangan diunggah ke mana pun sebelum dinilai.

## Cara 1: di PC dengan GPU (disarankan, sekitar 2 jam di RTX 3070)
Ganti `PY` dengan python Anda dan `BLENDER` dengan lokasi blender dari `kit/env.json`.
1. `python kit/setup.py` (mengunduh Blender 5.2 portabel, model suara Kokoro yang tidak dipakai di sini, dan font)
2. `PY kit/assets.py fetch` lalu `PY kit/assets.py kenney`
3. Folder `story/cast/` sudah ada. Kalau ingin menggambar ulang: `PY kit/chars.py story` lalu `PY kit/chars_art2.py story`
4. **Still dulu:** `BLENDER -b --factory-startup --python kit/render.py -- story --stills auto --v3b`. Buka `story/stills/` dan periksa satu per satu: kepala terpotong, kamera di dalam dinding, wajah di bawah area caption.
5. Kalau still sudah baik:
   - `BLENDER -b --factory-startup --python kit/render.py -- story --v3b`
   - `BLENDER -b --factory-startup --python kit/render.py -- story --handles --v3b`
   - `PY kit/finish.py story` menghasilkan `story/final.mp4`
   - `PY kit/check.py story`. Satu baris FAIL tentang "engine kokoro" memang wajar, karena suaranya rekaman Anda.

## Cara 2: GitHub Actions (belum diuji)
1. Unggah isi folder ini ke repositori GitHub milik Anda (publik memberi runner 16 GB RAM, privat hanya 7 GB).
2. Buka tab Actions, jalankan `render-kapten-koepenick` dengan mode `stills` dulu, lalu unduh artifact `stills`.
3. Kalau still baik, jalankan lagi dengan mode `full`. Frame dibagi 48 potong, 20 job berjalan bersamaan, lalu job `finish` merakit `final.mp4`.
Risiko: render CPU tanpa GPU jauh lebih lambat dari GPU. Waktu per frame belum saya ukur. Kalau satu potong lewat 340 menit, perkecil `size` di langkah `plan` pada `.github/workflows/render.yml`.

## Isi folder
- `story/script.json`, `captions.json`, `timing.json`, `voice.wav` (rekaman Anda, judul dibuang, jeda dipadatkan, tempo 1,26 kali)
- `story/scene.py`: scene contoh yang kata penandanya sudah diganti ke kata Indonesia
- `story/cast.json`, `cast_art2.json`, `cast/`, `sources.md`
- `kit/`: kit stickman-advanced beserta art pack
- `ci/setup.sh`, `.github/workflows/render.yml`

## Kompromi pada penanda kata (kata Inggris menjadi kata Indonesia)
Urutan kata Indonesia berbeda, jadi beberapa penanda saya pindahkan agar urutannya tetap maju:
- Baris 0: "helped" menjadi "sungguhan", "ten" menjadi "sepuluh".
- Baris 2: "piece by piece" menjadi "bekas / sepotong / sepotong".
- Baris 5: "range" menjadi "lagi" (adegan lapangan tembak mulai dari awal baris, jadi tidak terlalu terasa).
- Baris 9: "warden's" menjadi "nama", "name" menjadi "sipir".
- Baris 10: "told / stand / half" menjadi "Para / disuruh / tetap". Shot jam hanya sekitar 1 detik.
- Baris 1: "fifty-seven" menjadi "Voigt", karena usia tidak lagi disebut.
Kalau saat melihat still ada shot yang terasa meleset dari kata, ubah pemetaannya di `story/scene.py`.
