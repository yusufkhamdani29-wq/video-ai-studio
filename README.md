# Video AI Studio

Aplikasi web satu file (`index.html`) untuk membuat video total **30 detik sampai 5 menit**
memakai API key video milikmu sendiri: **Google Veo**, **OpenAI Sora**, atau **fal.ai**.
Storyboard per scene bisa ditulis otomatis oleh **Claude** (opsional).

Tidak ada server dan tidak ada backend. Semua berjalan di browser, jadi cocok di-hosting
gratis di **GitHub Pages**.

## Kenapa video panjang = banyak klip?

API video saat ini hanya membuat klip pendek per panggilan:

| Provider | Durasi per klip |
|---|---|
| Google Veo | 4 / 6 / 8 detik |
| OpenAI Sora | 4 / 8 / 12 / 16 / 20 detik (tergantung model) |
| fal.ai (Veo) | 4 / 6 / 8 detik |

Aplikasi ini memecah durasi total menjadi beberapa *scene*/klip, menggenerate-nya
**satu per satu** (agar tidak kena rate limit), lalu menggabungkannya menjadi satu MP4
dengan ffmpeg.wasm langsung di browser.

Konsekuensinya:

- **Biaya per detik.** Video 5 menit = 300 detik yang ditagihkan provider.
  Contoh kasar: Sora-2 sekitar $0,10/detik (720p) → 300 detik ≈ $30.
  Veo dan fal.ai tergantung model. Aplikasi menampilkan estimasi sebelum generate,
  tetapi selalu cek harga resmi provider.
- **Kontinuitas antar-klip tidak sempurna.** Karakter, pakaian, dan latar bisa sedikit
  berubah antar-scene. Storyboard yang konsisten (atau storyboard Claude) membantu,
  tetapi tidak menjamin hasil mulus seperti satu video utuh.
- **Total aktual bisa berbeda beberapa detik** dari target, karena durasi klip diskret
  (misalnya kelipatan 4 atau 8 detik).

## Bisakah API key Claude dipakai membuat video?

**Tidak.** Claude (Anthropic) tidak punya model pembuat video, jadi API key Claude
tidak bisa menggenerate video.

Di aplikasi ini Claude dipakai secara opsional hanya untuk **menulis storyboard**:
judul dan prompt Bahasa Inggris per scene dengan kontinuitas visual (karakter, gaya,
pencahayaan sama), termasuk dialog/narasi bila kamu memintanya. Setelah storyboard jadi,
pembuatan videonya tetap membutuhkan API key **Veo, Sora, atau fal.ai**.

## Cara pakai

1. Buka `index.html` (dari GitHub Pages atau file lokal).
2. **Langkah 1** — Pilih provider video dan masukkan API key-nya.
   Key Claude (opsional) diisi hanya bila ingin storyboard otomatis.
   Centang "Simpan API key" hanya di komputer pribadi.
3. **Langkah 2** — Pilih model, rasio 16:9 / 9:16, resolusi, durasi total (30–300 detik),
   tulis prompt utama, gaya visual, negative prompt, dan bahasa dialog/narasi.
4. **Langkah 3** — Klik **Buat storyboard** (manual) atau
   **Storyboard otomatis dengan Claude**. Edit prompt tiap scene bila perlu.
   Tombol **Uji tampilan (tanpa API)** membuat storyboard contoh tanpa panggilan API,
   untuk melihat alurnya dulu.
5. **Langkah 4** — Klik **Generate semua scene**, baca konfirmasi jumlah klip + estimasi
   biaya, lalu tunggu. Klip dibuat satu per satu; ada progress, tombol **Berhenti**,
   **Ulangi scene gagal saja**, dan **Lanjutkan yang belum selesai**.
   Setiap klip yang selesai bisa dipreview dan diunduh satuan.
6. **Langkah 5** — Klik **Gabungkan jadi satu MP4**, lalu download hasil gabungannya.
7. **Langkah 6** — Ekspor/impor project JSON (tanpa API key) bila perlu.
   Storyboard dan ID job juga tersimpan otomatis di browser, jadi refresh tidak
   menghilangkan pekerjaan (file klip tidak tersimpan — unduh klip yang sudah jadi).

## Cara mendapatkan API key

- **Google Veo (Gemini API):** <https://aistudio.google.com/apikey>
  Model bawaan aplikasi: `veo-3.1-fast-generate-preview`
  (alternatif: `veo-3.1-generate-preview`, `veo-3.1-lite-generate-preview`).
  Akses Veo berbayar; pastikan billing akun Google aktif.
- **OpenAI Sora:** <https://platform.openai.com/api-keys>
  Model: `sora-2` dan `sora-2-pro`. Ukuran 1920×1080 / 1080×1920 hanya untuk `sora-2-pro`.
- **fal.ai:** <https://fal.ai/dashboard/keys>
  Model bawaan: `fal-ai/veo3.1/fast` (alternatif: `fal-ai/veo3.1`).
- **Claude (opsional, storyboard saja):** <https://console.anthropic.com/settings/keys>
  Model bawaan: `claude-sonnet-4-5` (bisa diedit di aplikasi).

Semua provider di atas berbayar sesuai pemakaian. Jaga API key seperti kata sandi:
jangan commit key ke GitHub, jangan bagikan ke orang lain.

## Deploy ke GitHub Pages

1. Buat repo baru di GitHub (misalnya `video-ai-studio`), publik atau privat
   (Pages untuk repo privat butuh paket berbayar).
2. Upload `index.html` dan `README.md` ke repo tersebut
   (lewat web GitHub: **Add file → Upload files**, atau `git push`).
3. Buka **Settings → Pages** di repo.
4. Pada **Build and deployment**, pilih **Deploy from a branch**,
   branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit. Situsmu tayang di
   `https://<username>.github.io/<nama-repo>/`.

Catatan: GitHub Pages tidak bisa mengatur header COOP/COEP, jadi aplikasi ini memakai
ffmpeg.wasm **single-thread** (`@ffmpeg/core`, bukan `core-mt`) yang tidak membutuhkan
header tersebut. Library ffmpeg dimuat dari CDN jsdelivr hanya saat tombol gabung ditekan.

## Privasi API key

- Key hanya dipakai dari browser kamu untuk memanggil provider yang kamu pilih.
- Key tidak pernah masuk URL query, tidak ditulis ke log, dan tidak ikut ekspor project.
- Key hanya disimpan di `localStorage` bila kamu mencentang "Simpan API key";
  tombol **Hapus semua API key** menghapusnya dari halaman dan penyimpanan browser.
- Siapa pun yang bisa membuka browser/profilmu bisa memakai key yang tersimpan.
  Di komputer bersama, jangan centang simpan.

## Batasan yang jujur

- **CORS OpenAI:** panggilan langsung dari browser ke API OpenAI dapat diblokir CORS.
  Bila generate Sora gagal dengan pesan jaringan/CORS, gunakan Veo atau fal.ai,
  atau jalankan proxy milikmu sendiri. Aplikasi ini tidak menyediakan proxy.
- **Penggabungan di browser itu berat.** Video 5 menit pada 1080p bisa lambat atau
  kehabisan memori, terutama di HP. **720p lebih disarankan** untuk video panjang.
  Bila ffmpeg gagal dimuat (CDN/offline), klip satuan tetap bisa diunduh dan
  digabungkan dengan editor video lain.
- **Kontinuitas antar-klip tidak sempurna** (lihat penjelasan di atas).
- **Biaya nyata** ditentukan provider; estimasi di aplikasi hanya perkiraan kasar.
- Job provider yang sudah terkirim tetap bisa ditagihkan provider walaupun kamu
  menekan Berhenti di tengah jalan. ID job tersimpan agar bisa dilanjutkan polling-nya.
- Nama model, batas durasi, dan harga provider bisa berubah; kolom model di aplikasi
  sengaja bisa diedit manual.

## Lisensi / catatan

Kode aplikasi ini bebas kamu pakai dan ubah untuk kebutuhanmu.
Hasil video tunduk pada syarat layanan provider yang kamu gunakan.
