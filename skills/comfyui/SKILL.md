---
name: comfyui
description: Referensi ComfyUI (Comfy-Org/ComfyUI), engine generate gambar/video/audio AI lokal berbasis node graph. Pakai saat merancang workflow diffusion lokal (Flux, SDXL, Wan, LTX-Video, dsb.), workflow JSON yang bisa diulang, atau pipeline generate lewat API lokal.
---

# ComfyUI (referensi library)

Sumber: https://github.com/Comfy-Org/ComfyUI (GPL-3.0; lisensi tiap model
yang diunduh terpisah dan harus dicek sendiri sebelum pemakaian komersial).

ComfyUI adalah GUI + backend + API lokal dengan antarmuka node graph:
tiap langkah (load model, encode prompt, sampler, VAE decode, save) adalah
node yang disambung kabel. Keunggulannya kontrol penuh dan reproduksibilitas,
bukan kemudahan sekali klik.

## Pola pemakaian

- Workflow disimpan sebagai JSON dan bisa dimuat ulang; file gambar/video
  hasil ComfyUI membawa workflow + seed di metadata, jadi bisa di-drag
  kembali ke canvas untuk mereproduksi hasil yang sama.
- Model dipisah per komponen: checkpoint/diffusion model, VAE, text encoder,
  LoRA, ControlNet, upscaler. Lokasi model tambahan diatur lewat
  `extra_model_paths.yaml`.
- Eksekusi efisien untuk hardware konsumen: antrean asinkron, re-eksekusi
  sebagian graph saja, offloading VRAM/RAM, model terkuantisasi. Klaim repo:
  model besar bisa jalan mulai sekitar 4 GB VRAM + 8 GB RAM (lebih lambat).
- Selain GUI, workflow bisa diekspos lewat API lokal untuk pipeline produksi,
  dan workflow rumit bisa dibungkus jadi UI sederhana (App Mode).
- Bisa jalan offline penuh; node partner berbayar (model tertutup) bisa
  dimatikan. Custom node dikelola lewat ComfyUI-Manager — periksa sumbernya
  sebelum install, karena custom node adalah kode pihak ketiga.

## Install (per proyek, dicatat saja)

Jangan install global/berat tanpa kebutuhan proyek yang jelas. Jalur resmi:
aplikasi desktop, portable install, `comfy-cli`, atau manual dari source
(clone repo, buat venv khusus proyek, install requirements, jalankan
`main.py`, buka UI lokalnya). Model diunduh terpisah ke folder models dan
ukurannya besar — cek ruang disk dan lisensi model dulu. Render berat
lebih masuk akal di GPU (mis. Colab) daripada VM lokal yang lambat.

## Hubungan dengan skill lokal

- Untuk visual brand produk/channel edukasi yang cukup sekali generate, jalur
  image generation biasa lebih cepat; ComfyUI dipilih saat butuh workflow
  berulang yang konsisten (karakter sama, batch variasi, video Wan/LTX).
- Hasil generate tetap dirakit jadi video final dengan `short-form-ffmpeg-cookbook`
  (referensi umum FFmpeg juga di sana), dan animasi HTML tetap wilayah `hyperframes`.
- Repo ini juga menampung node audio (termasuk ACE Music V1 Flash), jadi
  bisa jadi alternatif antarmuka untuk skill `ace-music`.
- Alternatif hosted tanpa GPU lokal: model gambar/video lewat varg
  (`flux-3-1-image`, `happy-wan`) dan arahan gambar marketing umum di
  skill `image`; ComfyUI dipilih justru saat workflow lokal yang bisa
  diulang itu yang dibutuhkan, bukan sekadar satu hasil generate.
