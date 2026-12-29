# Video AI Studio

Aplikasi web satu file (`index.html`) untuk membuat video total **30 detik sampai 5 menit**
memakai API key video milikmu sendiri: **Google Gemini Omni 1.2 Flash** (provider utama)
atau **Veo 3.1 lewat fal.ai**. Storyboard per scene bisa ditulis otomatis oleh **Claude** (opsional).

Tidak ada server dan tidak ada backend. Semua berjalan di browser, jadi cocok di-hosting
gratis di **GitHub Pages**.

## Perubahan provider (per 29 Des 2026)

- **OpenAI Sora 2 / Videos API sudah dimatikan 24 Sep 2026** dan tidak ada pengganti
  satu-satu dari OpenAI. Karena itu aplikasi ini **tidak lagi menyediakan provider Sora**
  dan tidak meminta API key OpenAI.
- **Semua model Veo di Gemini Developer API (Veo 2.0/3.0/3.1 Preview) dimatikan
  22 Okt 2026**; endpoint lama untuk model `veo-*` mengembalikan 404.
- Pengganti resmi di Gemini API adalah **`gemini-omni-1.2-flash`** lewat Interactions API:
  klip **3–15 detik** (bilangan bulat, bawaan 10 detik), rasio 16:9 / 9:16,
  resolusi 360p / 720p / 1080p / 4k, audio bawaan, dan **hanya untuk Paid Tier**
  (billing Google harus aktif).
- **Veo 3.1 lewat fal.ai** (`fal-ai/veo3.1/fast`, `fal-ai/veo3.1`) masih menjadi jalur
  yang hidup menurut halaman model fal, jadi tetap disediakan sebagai pilihan kedua.

Project lama yang tersimpan di browser dengan provider Veo/Sora dimigrasikan otomatis
(Veo → Omni, Sora → fal.ai) tanpa menghapus storyboard; job lama tidak bisa dilanjutkan,
jadi scene perlu digenerate ulang. API key Google lama yang tersimpan dipakai untuk Omni;
key Sora lama dibuang.

## Kenapa video panjang = banyak klip?

API video hanya membuat klip pendek per panggilan:

| Provider | Durasi per klip |
|---|---|
| Google Gemini Omni 1.2 Flash | 3–15 detik |
| fal.ai (Veo 3.1) | 4 / 6 / 8 detik |

Aplikasi ini memecah durasi total menjadi beberapa *scene*/klip (misalnya 30 detik =
15+15 di Omni, 5 menit = 20 klip × 15 detik), menggenerate-nya **satu per satu**
(agar tidak kena rate limit), lalu menggabungkannya menjadi satu MP4 dengan
ffmpeg.wasm langsung di browser.

Konsekuensinya:

- **Biaya per detik.** Video 5 menit = 300 detik yang ditagihkan provider.
  Perkiraan harga Omni: sekitar $0,023/detik (360p), $0,07/detik (720p),
  $0,104/detik (1080p), $0,209/detik (4k) — jadi 300 detik pada 720p kira-kira $21.
  Aplikasi menampilkan perkiraan sebelum generate, tetapi selalu cek harga resmi Google/fal.
- **Kontinuitas antar-klip tidak sempurna.** Karakter, pakaian, dan latar bisa sedikit
  berubah antar-scene. Storyboard yang konsisten (atau storyboard Claude) membantu,
  tetapi tidak menjamin hasil mulus seperti satu video utuh.
- Untuk fal.ai, total aktual bisa berbeda beberapa detik dari target karena durasi
  klip diskret (4/6/8 detik). Untuk Omni totalnya tepat sesuai target.

## Bisakah API key Claude dipakai membuat video?

**Tidak.** Claude (Anthropic) tidak punya model pembuat video, jadi API key Claude
tidak bisa menggenerate video.

Di aplikasi ini Claude dipakai secara opsional hanya untuk **menulis storyboard**:
judul dan prompt Bahasa Inggris per scene dengan kontinuitas visual (karakter, gaya,
pencahayaan sama), termasuk dialog/narasi bila kamu memintanya. Setelah storyboard jadi,
pembuatan videonya tetap membutuhkan API key **Gemini (Omni) atau fal.ai**.

## Cara pakai

1. Buka `index.html` (dari GitHub Pages atau file lokal).
2. **Langkah 1** — Pilih provider video dan masukkan API key-nya.
   Untuk Omni, akun Google harus **Paid Tier** (billing aktif).
   Key Claude (opsional) diisi hanya bila ingin storyboard otomatis.
   Centang "Simpan API key" hanya di komputer pribadi.
3. **Langkah 2** — Pilih model, rasio 16:9 / 9:16, resolusi, durasi total (30–300 detik),
   tulis prompt utama, gaya visual, negative prompt, dan bahasa dialog/narasi.
4. **Langkah 3** — Klik **Buat storyboard** (manual) atau
   **Storyboard otomatis dengan Claude**. Edit prompt tiap scene bila perlu.
   Tombol **Uji tampilan (tanpa API)** membuat storyboard contoh tanpa panggilan API,
   untuk melihat alurnya dulu.
5. **Langkah 4** — Klik **Generate semua scene**, baca konfirmasi jumlah klip + perkiraan
   biaya, lalu tunggu. Klip dibuat satu per satu; ada progress, tombol **Berhenti**,
   **Ulangi scene gagal saja**, dan **Lanjutkan yang belum selesai**.
   Setiap klip yang selesai bisa dipreview dan diunduh satuan.
6. **Langkah 5** — Klik **Gabungkan jadi satu MP4**, lalu download hasil gabungannya.
7. **Langkah 6** — Ekspor/impor project JSON (tanpa API key) bila perlu.
   Storyboard dan ID job juga tersimpan otomatis di browser, jadi refresh tidak
   menghilangkan pekerjaan (file klip tidak tersimpan — unduh klip yang sudah jadi).

## Cara mendapatkan API key

- **Google Gemini Omni:** <https://aistudio.google.com/apikey>
  Model bawaan aplikasi: `gemini-omni-1.2-flash`. **Paid Tier saja** — pastikan
  billing akun Google aktif, kalau tidak panggilan akan ditolak.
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

- **Generate asli belum teruji tanpa API key berbayar.** Jalur Omni mengikuti bentuk
  REST Interactions API yang terverifikasi (`POST /v1beta/interactions`, respons sinkron
  berisi video base64 di `steps[].content[]`), dan jalur fal mengikuti queue API fal,
  tetapi hasil akhirnya bergantung pada akun, kuota, dan kebijakan provider.
- **Omni sinkron:** satu panggilan menunggu sampai klip jadi (bisa beberapa menit).
  Menekan Berhenti membatalkan penantian di browser, tetapi provider mungkin tetap
  memproses dan menagihnya. Klip Omni yang sudah selesai pada sesi sebelumnya tidak
  bisa diambil ulang dari ID — tombol Lanjutkan akan menggenerate ulang (berbayar lagi).
  Untuk fal.ai, job yang sudah terkirim bisa dilanjutkan polling-nya dari ID job.
- **Penggabungan di browser itu berat.** Video 5 menit pada 1080p/4k bisa lambat atau
  kehabisan memori, terutama di HP. **720p lebih disarankan** untuk video panjang.
  Bila ffmpeg gagal dimuat (CDN/offline), klip satuan tetap bisa diunduh dan
  digabungkan dengan editor video lain.
- **Kontinuitas antar-klip tidak sempurna** (lihat penjelasan di atas).
- **Biaya nyata** ditentukan provider; perkiraan di aplikasi hanya perkiraan kasar.
- Nama model, batas durasi, dan harga provider bisa berubah; kolom model di aplikasi
  sengaja bisa diedit manual.

## Lisensi / catatan

Kode aplikasi ini bebas kamu pakai dan ubah untuk kebutuhanmu.
Hasil video tunduk pada syarat layanan provider yang kamu gunakan.

## Versi gabungan (30 Des 2026)

Versi ini menggabungkan versi live sebelumnya dengan fitur terbaik dari file
"Layar — AI Video Studio" hasil ChatGPT, setelah keduanya diuji dan dibandingkan:

- **Klip tersimpan di IndexedDB** (dari file ChatGPT): hasil generate dan MP4
  gabungan bertahan setelah refresh; tidak perlu generate ulang berbayar.
- **Impor klip MP4 lokal** (dari file ChatGPT): klip yang sudah punya bisa
  dimasukkan ke storyboard dan digabung tanpa panggilan API.
- **Content-Security-Policy + validasi URL provider** (dari file ChatGPT):
  API key hanya dikirim ke domain resmi provider; URL hasil dari respons API
  diperiksa domainnya sebelum key dikirim / file diunduh. Key juga disamarkan
  dari log dan pesan error.
- **Model fal tambahan** dengan skema request disesuaikan per keluarga model:
  Seedance 2.6 (`bytedance/seedance-2.6/text-to-video`, klip s.d. 30 detik),
  Kling 2.6 Pro (`fal-ai/kling-video/v2.6/pro/text-to-video`, klip 5/10 detik),
  Wan 3.0 Prime (`alibaba/wan-3.0-prime/text-to-video`, klip s.d. 30 detik).
  ID model tetap bisa diedit manual; bila memilih model klip panjang, atur
  "detik per klip" ke 15 agar jumlah klip lebih sedikit.
- **Gambar referensi opsional untuk Gemini Omni** (satu gambar, hanya di
  memori browser, tidak disimpan) untuk menjaga konsistensi subjek.
- **Paralel terbatas 1–3 klip** (bawaan 1 = paling aman dari rate limit).
- **Merge tetap ffmpeg.wasm dari CDN (lazy)**, bukan tertanam: file ChatGPT
  menanam FFmpeg (13,8 MB, lisensi GPL) sehingga setiap pengunjung mengunduhnya
  walau belum tentu menggabung. Versi ini hanya memuat ffmpeg saat tombol
  gabung ditekan; bila CDN gagal, klip satuan tetap bisa diunduh.
- Konektor mati dari file ChatGPT (Sora, Veo Gemini API) **tidak** dibawa:
  hanya provider hidup — Gemini Omni 1.2 Flash dan fal.ai. Key hanya disimpan
  di localStorage bila dicentang (file ChatGPT menyimpannya otomatis).
