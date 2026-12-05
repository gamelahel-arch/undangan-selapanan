# Cara Buat Undangan Digital Tasyakuran Selapanan — Tiruan Pola Lovable

Sumber pola: undangan Lovable Bos yang live `https://seven-blessings-suite.lovable.app`
(TanStack Start + Vite + React + TS + Tailwind). Template hasil: `index.html` — satu file,
tanpa npm, tanpa akun Lovable, bisa di-host gratis.

## Pembaruan 2026-12-02 (KWI-3)

- Buku tamu **tidak lagi localStorage**: tersimpan di Supabase tabel `ucapan_selamat`
  (kolom `nama`, `ucapan`, `created_at`) via REST dengan kunci publishable yang sudah ada
  di `CONFIG.SUPABASE_ANON` + `SUPABASE_URL`. Baris terbaru tampil di S5, fallback lokal
  dipakai hanya saat REST gagal.
- Semua nama anak di S1/S5 diambil dari `CONFIG.child.name` — tidak ada nama hardcoded.
- `?tamu=Nama` mengisi sapaan splash, fallback `Bapak/Ibu/Saudara/i`.
- Foto splash otomatis dipakai jika `CONFIG.photos.hero` diisi (auto, bukan lazy);
  jika kosong tampil ornamen ✦ (bukan teks "placeholder").
- Baris tanggal lahir (`#bornLine`) dan tombol WA (`#waBtn`) hanya muncul jika field
  `CONFIG.child.bornDate` / `CONFIG.contact.wa` berisi — tidak ada `...` yang terekspos
  ke tamu. Tombol WA memakai `https://wa.me/<nomor>` + pesan berisi nama tamu.
- Perbaikan mobile 390×844: `min-height:100svh`, kartu sesi seragam 72px, waktu WIB
  tidak orphan, grid CTA 2 kolom (1 kolom saat WA kosong), tap target ≥48px,
  ruang aman FAB, `overflow-wrap` untuk nama panjang, kontras eyebrow dinaikkan.
- QA browser lokal: `python -m http.server 8765`, buka `?tamu=Keluarga%20Test`,
  klik BUKA UNDANGAN → semua reveal masuk; submit buku tamu → baris masuk Supabase
  (data uji sudah dihapus). Tidak ada overflow horizontal di 390×844.

## Pembaruan 2026-12-04 (KWI-3)

PATCH OLEH: Gito/KWI-3/2026-12-04/Alasan: menyelaraskan panduan dengan versi yang sudah live/Versi 2026-12-04

- Repo kanonik satu-satunya: `gamelahel-arch/undangan-selapanan` (branch `main`); jangan buat repo baru.
- Live: Vercel `https://undangan-selapanan.vercel.app/` dan GitHub Pages
  `https://gamelahel-arch.github.io/undangan-selapanan/`. Deploy Vercel:
  `npx vercel --prod --yes --cwd .`. Setiap perubahan wajib di-commit/di-push dan di-deploy,
  bukan berhenti di file lokal.
- `index.html` tetap satu file tanpa build. ES5 wajib: dilarang `?.` / `??`
  (gate: `grep -nE '\?\.|\?\?' index.html` harus kosong).
- CONFIG saat ini: `schedule.time` **11.00 & 17.00 WIB**; `sessions` 11.00 WIB
  (SDN Jeruk Surabaya) dan 17.00 WIB (PT Karya Warna Indonesia), keduanya "+ DAN KERABAT";
  `schedule.iso` `2026-12-16T11:00:00+07:00`. File `host/index.html` juga sudah 11/17.
- Cover splash: satu tombol `#openBtn` di bawah foto `media/hero-loretta.jpg`;
  `#archCover` hanya dekorasi. Label "Undangan Digital Selapanan" sudah dihapus.
- S1 pembuka: foto `media/hero-candy.jpg` tampil **penuh, tidak transparan**, di atas blok
  teks (object-fit contain, max-height 52svh, lebar maks 380px).
- Backsound: `media/lagu-selapanan.mp3` (1:58, mono 96 kbps), autoplay setelah klik Buka,
  loop, toggle ♪.
- Galeri S4: 7 foto nyata di `media/gallery/`, auto-scroll kiri→kanan ala Seven Blessings
  (`scrollLeft` via `requestAnimationFrame`, pause saat interaksi, klik buka lightbox).
  `scroll-snap` sengaja dimatikan karena mengganggu auto-scroll.
- Tipografi mobile: label sesi `clamp(11px,2.9vw,13px)`; angka "16" di S3
  `clamp(3rem,13.5vw,4.4rem)` (52.65px pada lebar 390px); confetti di belakang konten
  (z-index 1) agar tidak menutupi teks.
- Urutan kerja: edit → gate ES5 → cek viewport 390×844 (lokal + live) → commit/push →
  deploy Vercel → verifikasi alias publik.

Data yang **masih kosong / perlu diisi dari sumber sah** sebelum dibagikan:
 `child.bornDate`, `child.bornTime`, `event.quote` (ayat), `prayer.text`,
dan `guest` (jika sapaan khusus dipakai). `contact.wa`, `photos.hero`,
`schedule.iso`, galeri, dan backsound sudah terisi di versi live.
Dilarang mengarang nilai.

## Resep 8 langkah

1. Satu file `index.html`; jangan buat `node_modules`, `vite.config`, atau build step.
2. Taruh **satu objek `CONFIG`** di awal `<script>`; semua teks diambil dari situ, jangan
   disebar ke dalam HTML.
3. Susun `<main>` dengan 5 `<section>` bernomor S1–S5 sesuai urutan SSOT.
4. Splash "BUKA UNDANGAN" menutup overlay dan membuka scroll; **jangan simpan status buka
   di `sessionStorage`** — setiap tamu yang dapat link harus melihat splash lagi.
5. Warna didefinisikan sebagai CSS variables: krem `#F5EEDD`, emas `#C9A227`, sage
   `#A8C3A0`, coklat tua `#5A3A1A` (SSOT `log.md:11558-11570`).
6. Pakai satu animasi signature: `.reveal` + IntersectionObserver bawaan. Jangan muat AOS,
   Swiper, atau library animasi lain.
7. RSVP dan buku tamu dibangun dari `CONFIG.contact.wa`; link WhatsApp dibuat saat runtime
   dengan pesan yang menyertakan nama tamu dari `?tamu=`.
8. Uji di viewport HP: klik Buka → semua section harus terlihat; `?tamu=Nama` harus muncul;
   tombol WA dan Maps harus aktif setelah data diisi.

## Pemetaan config Lovable → Selapanan

| Lovable (fakta dari bundle `index-rSSkvazO.js`) | Selapanan (template ini) |
|---|---|
| `event {name, subtitle, tagline, quote}` | `event {title, tagline}` |
| `parents {father, mother}` | tidak dipakai (bisa ditambahkan bila mau) |
| — | `child {name, bornDate, bornTime}` |
| — | `prayer {reference, text, doaAnanda}` |
| `schedule {day, date, time, iso}` | sama |
| `location {name, address, mapsUrl}` | sama |
| `contact {whatsapp, whatsappDisplay}` | `contact {wa, display}` |
| `dressCode {boy, girl, note}` | dihapus (bukan gender reveal) |
| `music`, `photos`, `gallery`, `story` | `music`, `photos.hero` + 7 foto galeri nyata |

Isi semua nilai `...` sendiri. Dilarang mengarang nama, tanggal, nomor WA, alamat, atau ayat.

## Urutan section (SSOT 5 slide)

- **S1 Sampul/Salam** — Bismillah, nama anak, tagline; interaksi: splash → konten.
- **S2 Ayat** — label `QS. Al-Furqan:74`, teks ayat diisi sendiri (`...`).
- **S3 Data Acara** — hari/tanggal/waktu/tempat + tombol Google Maps; countdown hanya
  muncul jika `schedule.iso` diisi.
- **S4 Doa Ananda** — doa + galeri 7 foto nyata dengan auto-scroll horizontal.
- **S5 Penutup** — terima kasih, RSVP WhatsApp, buku tamu Supabase, footer.

## 5 jebakan yang sudah dihindari

1. **Konflik opacity** — di versi static Bos, `.stag`/`.reveal` tertinggal `opacity:0`
   setelah splash karena aturan CSS dari library animasi. Di sini tidak ada library eksternal,
   dan S1 dipaksa `.in` setelah tombol diklik.
2. **Autoplay musik** — browser memblokir autoplay; musik hanya dipicu dari klik trusted pada
   tombol Buka (dan tombol toggle).
3. **Foto hero lazy-load** — foto pertama tidak boleh `loading="lazy"`; di template ini photo
   splash memakai placeholder eksplisit, bukan `<img>` lazy.
4. **`?tamu=`** — dibaca dengan `URLSearchParams(location.search)`, fallback `...`.
5. **Terlalu banyak animasi** — cukup satu fade-up; gunakan `transform`/`opacity`, bukan
   `margin`/`width`.

## Cara pakai

1. Buka `index.html`, edit blok `CONFIG` (paling atas bagian `<script>`).
2. Taruh foto bayi di folder `/media` (cover: `hero-loretta.jpg`, pembuka: `hero-candy.jpg`,
   galeri: `media/gallery/01..07-*.jpg`) dan isi `photos.hero` / `photos.gallery`.
3. Preview lokal: buka file di browser, atau `python -m http.server 8000` lalu
   `http://localhost:8000/`.
4. Deploy gratis: commit/push ke repo yang **sudah ada**
   (`gamelahel-arch/undangan-selapanan`, branch `main`) lalu aktifkan GitHub Pages, atau
   `npx vercel --prod --yes --cwd .`. Domain `*.lovable.app` tidak diperlukan.
5. Bagikan link personal: `https://<domain>/?tamu=Nama%20Tamu`.

Fakta pendukung: selapanan = 35 hari setelah kelahiran, berupa kenduri/bancakan dan doa
syukur dalam tradisi Jawa (via `9r-web.sh search` tavily,
`https://swcuhistory.wordpress.com/2019/04/11/tradisi-kelahiran-di-palembang-dayak-dan-jawa`).

---

## Lampiran A — Prompt final yang dijalankan

Peran: Kamu adalah senior front-end engineer sekaligus information architect untuk undangan digital Indonesia. Kamu sangat teliti membedakan fakta dari placeholder dan terbiasa membongkar aplikasi Lovable/TanStack menjadi resep yang bisa dibuat ulang tanpa akun Lovable.

Konteks: Pekerjaan ini untuk Bos Ardi, dijalankan di node Joni (Windows, git-bash/MSYS). Ia sudah punya undangan digital Lovable yang live di https://seven-blessings-suite.lovable.app (TanStack Start + Vite + React + TS + Tailwind, data terpusat di satu objek config). Sekarang ia ingin "pelajari dan tiru cara buatnya" untuk undangan digital **Tasyakuran Selapanan** anaknya. Data pribadi BELUM diberikan — SSOT obsidian-vault/log.md:11558-11570 menegaskan: template kosong, semua titik-titik, dilarang mengarang data, dilarang memakai bus/kendaraan. Fakta tervalidasi: selapanan = 35 hari setelah kelahiran dalam tradisi Jawa, berupa bancakan/kenduri dan doa syukur (sumber: 9r-web.sh search tavily, https://swcuhistory.wordpress.com/2019/04/11/tradisi-kelahiran-di-palembang-dayak-dan-jawa). Urutan 5 slide dari SSOT: S1 Sampul, S2 Salam + Bismillah + QS Al-Furqan:74, S3 Data acara, S4 Doa Ananda, S5 Penutup. Palet SSOT: krem #F5EEDD, emas #C9A227, sage #A8C3A0, coklat tua #5A3A1A, melati.

Tugas (kata kerja konkret):
1. Rangkai "resep 8 langkah" mereproduksi pola Lovable itu menjadi satu file HTML mandiri (tanpa build, tanpa npm, tanpa CDN berbayar) — dari config terpusat sampai deploy.
2. Petakan objek config asli di bawah ini ke struktur config versi selapanan: ganti field yang tidak relevan (gender reveal, dress code tim biru/pink, story kehamilan) dengan field tasyakuran (nama anak, tanggal lahir, tanggal selapanan, doa, aqiqah opsional), tetap kosongkan semua nilainya dengan "...".
3. Tulis urutan section web selapanan yang mengikuti 5 slide SSOT tetapi mempertahankan pola interaksi Lovable (splash "Buka Undangan" → konten → RSVP WA → buku tamu → penutup).
4. Sebutkan 5 jebakan teknis yang harus dihindari saat meniru, termasuk konflik aturan opacity antara animasi reveal kustom dan library animasi eksternal (bug nyata yang ditemukan di versi static: konten opacity 0 setelah splash), autoplay musik, dan lazy-load gambar.

Batasan: maksimal 900 kata; Bahasa Indonesia; Markdown; JANGAN mengarang nama orang, tanggal, nomor WhatsApp, alamat, atau ayat tambahan; gunakan literal "..." untuk semua data; jangan menyertakan kode lebih dari 25 baris; jangan menyarankan fitur berbayar; jangan pakai template AI generik simetris (ungu gradient, font sistem, 10 animasi sekaligus).

Format output eksplisit:
```
## Resep 8 Langkah
1. ... (maks 2 kalimat per langkah)
...
## Config Selapanan (placeholder)
<blok kode <= 25 baris>
## Urutan Section
<S1..S5 + catatan interaksi>
## 5 Jebakan
<daftar bernomor>
```

Contoh acuan — objek config asli hasil ekstraksi bundle Lovable `/assets/index-rSSkvazO.js` (fakta, bukan karangan):
```
event:{name, subtitle, tagline, quote}
parents:{father, mother}
schedule:{day, date, time, iso}
location:{name, address, mapsUrl}
contact:{whatsapp, whatsappDisplay}
music:"/media/lagu-lahir.m4a"
dressCode:{boy:{label,desc,color}, girl:{label,desc,color}, note}
photos:{hero, opening, story, closing}
gallery:[11 path /media/foto-*.jpg]
story:[{title,text}, {title,text}, {title,text}]
```
Interaksi nyata yang terverifikasi: `?tamu=Nama` mengganti "Kepada Yth."; tombol RSVP membuka wa.me/<contact.whatsapp>?text=...; musik mulai setelah klik trusted; splash ditutup dengan transisi opacity; guestbook menyimpan 4 ucapan.

Kriteria sukses (1 kalimat): Bos Ardi bisa menyalin resep ini, mengisi titik-titik di config, dan mendapatkan undangan selapanan yang tampil benar di HP tanpa harus login Lovable.

Asumsi yang kuambil supaya bisa dikoreksi dalam 1 kata: acara bersifat tasyakuran/selapanan Islami-Jawa (bukan gender reveal), template dibuat sebagai satu file HTML statis yang bisa di-host gratis, dan seluruh data sensitif diisi sendiri oleh Bos setelah template jadi.


---

## Lampiran B — Jawaban AI (mentah, sudah dikoreksi di template)

## Resep 8 Langkah
1. **Ekstrak Pola**: Buka bundle `index-rSSkvazO.js` Lovable asli, identifikasi objek `config` pusat dan komponen React-nya; salin struktur data, hapus logika Lovable.
2. **Terjemahkan ke Vanilla JS**: Buat satu file `index.html` berisi CSS Tailwind via CDN (gratis) dan JS ES Module; ubah komponen React menjadi fungsi render DOM biasa.
3. **Pindahkan Config**: Pindahkan seluruh data dari objek config Lovable ke objek `const CONFIG` di puncak file HTML; pastikan semua nilai sensitif diganti `...`.
4. **Terapkan Palet & Tipografi**: Ganti warna default dengan hex #F5EEDD (bg), #C9A227 (accent), #5A3A1A (text); gunakan font serif elegan via Google Fonts (gratis) agar tidak terlihat template AI generik.
5. **Bangun Interaksi Lovable**: Implementasi splash screen dengan transisi opacity, deteksi query param `?tamu=`, dan tombol RSVP yang mengarah ke `wa.me`; pastikan musik hanya play setelah user interact.
6. **Ubah Konten Selapanan**: Ganti tema "Gender Reveal" menjadi "Tasyakuran Selapanan"; hapus field `dressCode` biru/pink dan `story` kehamilan; ganti dengan field doa, aqiqah opsional, dan ucapan syukur.
7. **Optimasi Aset**: Kompres gambar `hero.jpg` dan `foto-*.jpg` ke ukuran <200KB; gunakan `loading="lazy"` untuk semua gambar di luar fold pertama untuk mempercepat load di HP.
8. **Deploy Statis**: Commit file HTML ke repository Git; hubungkan ke hosting statis gratis (Netlify/Vercel/GitHub Pages); verifikasi di HP nyata bahwa tidak ada konten yang stuck opacity 0.

## Config Selapanan (placeholder)
```javascript
const CONFIG = {
  event: {
    name: "...", // Nama Acara: Tasyakuran Selapanan [Nama Anak]
    subtitle: "...", // Subjudul
    quote: "...", // QS Al-Furqan:74
    day: "...", // Hari
    date: "...", // Tanggal
    time: "..." // Waktu
  },
  dataAnak: {
    nama: "...",
    tanggalLahir: "...",
    tanggalSelapanan: "..."
  },
  doa: "...", // Teks doa khusus
  aqiqah: { status: "...", catatan: "..." },
  location: { name: "...", address: "...", mapsUrl: "..." },
  contact: { whatsapp: "...", whatsappDisplay: "..." },
  music: "/media/lagu-syukurlahir.mp3",
  gallery: ["/media/foto-selapanan-1.jpg", "/media/foto-selapanan-2.jpg"],
  photos: { hero: "/media/foto-hero.jpg", closing: "/media/foto-penutup.jpg" }
};
```

## Urutan Section
**S1 Sampul**: Tampilan penuh dengan foto hero, judul acara, dan tombol "Buka Undangan". *Interaksi*: Klik tombol memicu play musik (trusted gesture) dan fade-out overlay splash.
**S2 Salam & Doa**: Teks Bismillah, salam pembuka, kutipan QS Al-Furqan:74, dan ayat pendek. *Interaksi*: Animasi fade-in teks saat scroll ke area ini.
**S3 Data Acara**: Kartu info hari, tanggal, jam, lokasi, dan tautan Google Maps. *Interaksi*: Tombol "Lihat Lokasi" membuka map baru; query param `?tamu=` mengubah sapaan "Kepada Yth. [Nama]".
**S4 Doa & Aqiqah**: Teks doa khusus selapanan, info status aqiqah (jika ada), dan galeri foto keluarga/kenduri. *Interaksi*: Lazy-load gambar galeri; hover efek halus pada foto.
**S5 Penutup & RSVP**: Ucapan terima kasih, tombol WhatsApp RSVP ("Kirim Ucapan Selamat"), dan buku tamu sederhana. *Interaksi*: Klik RSVP membuka `wa.me/[nomor]?text=[pesan]`; form buku tamu (opsional) menyimpan 4 ucapan terakhir.

## 5 Jebakan
1. **Konflik Opacity Animasi**: Jika pakai library animasi eksternal (seperti AOS) bersama custom CSS transition, konten bisa tertinggal di `opacity: 0` setelah splash ditutup. *Solusi*: Hapus library animasi berat; gunakan hanya CSS transition native atau pastikan library diinisialisasi ulang setelah splash selesai.
2. **Autoplay Musik Ditolak Browser**: Chrome/Safari memblokir autoplay tanpa interaksi user. *Solusi*: Pasang event listener `click` pada tombol "Buka Undangan" untuk memicu `audio.play()`.
3. **Lazy-Load Gambar Hero**: Jika gambar S1 (hero) diberi `loading="lazy"`, ia mungkin tidak muncul saat halaman load awal karena dianggap di luar fold. *Solusi*: Hapus `lazy` dari gambar pertama; terapkan hanya untuk S3-S5.
4. **Query Param `?tamu=` Tidak Terparse**: Jika menggunakan `location.href` tanpa memisahkan hash, nilai tamu bisa hilang. *Solusi*: Gunakan `new URLSearchParams(window.location.search).get('tamu')` dan sediakan fallback "...".
5. **Jumlah Animasi Berlebihan**: Menjalankan 10+ animasi CSS/JS sekaligus di HP entry-level menyebabkan jank (lag) dan konsumsi baterai. *Solusi*: Batasi maksimal 2-3 animasi aktif per viewport; gunakan `transform` dan `opacity` (kompositable) hindari `margin`/`width`.

---

## Lampiran C — Sumber riset internet (2026-12-02, dicek HTTP)

Fakta selapanan = selamatan hari ke-35 setelah kelahiran (bukan anniversary ke-35),
berupa doa syukur/kenduri; pada sebagian keluarga ada pemotongan rambut/kuku bayi.
Sumber: `https://id.theasianparent.com/ab00002-selapanan`,
`https://journal.ugm.ac.id/v3/sasdaya/article/download/6114/2249`,
`https://wedomartanisid.slemankab.go.id/home/data-kebudayaan/upacara-kelahiran/` (talaksan situs 403 saat dicek ulang, tetap dicantumkan sebagai rujukan).

Acuan produk/urutan undangan digital (semua HTTP 200 saat dicek):
`https://invitato.id/` (link personal per tamu, kuota RSVP),
`https://marryio.id/` (urutan cover → info + Maps → RSVP → buku tamu),
`https://memulaikembali.com/` (tema, musik, Maps, kalender),
`https://www.tamuspecial.com/demo/` (57+ contoh desain).

Acuan motion/desain: `https://www.awwwards.com/sites/michelle-tonye-wedding-day`,
`https://www.awwwards.com/sites/zane-zoe`,
`https://dribbble.com/tags/digital-wedding-invitation`,
`https://gsap.com/docs/v3/Plugins/ScrollTrigger/`,
`https://swiperjs.com/get-started`,
`https://github.com/darkroomengineering/lenis`.

Keamanan buku tamu: `https://supabase.com/docs/guides/database/postgres/row-level-security`
— tabel wajib RLS, `anon` hanya `select`/`insert`, jangan pakai `service_role` di klien.

**Keputusan:** resep eksperimen memakai GSAP + ScrollTrigger + Swiper + Lenis dari CDN,
tetapi **tidak diadopsi** ke `index.html` ini: SSOT repo menetapkan satu file tanpa build
dan satu animasi signature (`.reveal` + IntersectionObserver). Menambah 4 CDN demi efek
parallax/slider akan merusak prinsip itu dan berisiko pada HP entry-level. Pola yang tetap
diambil dari riset: link personal `?tamu=`, urutan S1–S5, tombol Maps, RSVP WA, buku tamu
realtime, dan pengaman `prefers-reduced-motion` / `<noscript>` (dua terakhir sudah ada).

---

## Lampiran D — Cara meniru undangan digital profesional (riset 2026-12-02)

**Pola pembuka (opening veil/seal)**  
- Pakai **segel/kaca tertutup** yang bergeser/terangkat saat klik — bukan fade biasa. Contoh: Wedsy demo *luxury* menampilkan segel monogram yang berputar halus lalu tirai clip-path naik (1). ForeverTale gunakan veil transparan dengan animasi shear (2).

**Rasa bahan (paper/foil feel)**  
- Latar `background: var(--noise) + radial gradient` meniru tekstur kertas; emas sebagai **foil gradient** (`linear-gradient 115°`) bukan warna flat (3). Awwwards sites *Zane & Zoe* & *Michelle & Tonye* memakai noise halus + foil teks headline (4)(5).

**Tipografi editorial**  
- Serif display (Playfair/Cormorant) untuk judul & numeral besar; sans ringan (Jost/Inter) untuk body. Numeral `"35"` jadi hero visual, bukan kartu (3)(4). Hindari >2 font; hindari font sistem.

**Satu gerakan per momen (restrained motion)**  
- Hanya **satu animasi signature**: reveal saat scroll (IntersectionObserver) + micro-sheen pada tombol emas. Jangan pakai parallax, GSAP, Swiper, Lenis — biarkan halaman diam agar terasa premium (4)(5). `prefers-reduced-motion` wajib.

**Layout asimetris & white space**  
- Grid editorial 2 kolom tak simetris (numeral kiri, copy kanan) — bukan 3 kartu simetris (3)(4). Ruang putih meluas: padding atas/bawah ≥ 64px, max-width 980px.

**Personalisasi per tamu**  
- Query param `?tamu=` mengubah sapaan, pesan WA, dan judul dokumen — bukan copy-paste statis (1)(2). Tambahkan `?src=` untuk tracking jika perlu.

**Checklist implementasi single-file (tanpa build)**  
1. `CONFIG` tunggal di atas file; semua teks dari situ.  
2. CSS variables untuk palet, foil, noise (data-URI SVG).  
3. Splash: segel `#archCover` + `clip-path:inset` curtain; tombol foil sheen.  
4. S1–S5 pakai `<section min-height:100svh>` + grid asimetris.  
5. Numeral hero (`font-size:clamp(7rem,25vw,12rem)`) dengan foil.  
6. Timeline sesi dengan border-left + dot, bukan kartu.  
7. Foto: frame putih + border emas tipis; placeholder ornamen ✦.  
8. Buku tamu: form underline + daftar quote cards; Supabase RLS.  
9. `prefers-reduced-motion` menonaktifkan transition/animation; `<noscript>` tampilkan konten.  
10. Deploy: GitHub Pages / Vercel statis — nol build step.

**Sumber (dicek HTTP 200 pada 2026-12-02)**  
[1] `https://veiloria.app/blog/luxury-digital-wedding-invitations`  
[2] `https://theforevertale.com/blog/digital-wedding-invitations-2026-trends`  
[3] `https://wedsy.co/i/demo-luxury` (demo interaktif, pola segel/foil/veil)  
[4] `https://marryio.id/blog/trend-desain-undangan-digital-2026`  
[5] `https://www.awwwards.com/sites/zane-zoe` & `https://www.awwwards.com/sites/michelle-tonye-wedding-day`