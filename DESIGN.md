# DESIGN.md — Website Company Profile Masjid (Ibadah & Kegiatan Lingkungan)

Bahasa visual diambil dari kualitas rasa referensi: hangat, hijau alami, tenang, lapang. Layout dan konten referensi tidak disalin. Dokumen ini hanya mengatur *rasa*, *warna*, *huruf*, dan *bentuk komponen*.

---

## 1. Identity

**Produk:** Website company profile masjid. Isinya profil, jadwal ibadah, dan kegiatan keumatan, terutama program lingkungan (bank sampah, penghijauan, panel surya, hemat air, kebun masjid).

**Rasa:** Teduh seperti pelataran masjid di pagi hari. Tenang, terpercaya, hangat, dan dekat dengan alam. Bukan korporat dingin, bukan dekoratif ramai.

**Tiga kata kunci:** `teduh` · `lapang` · `bersahaja`

**Kepribadian visual:**
- Tampil seperti majalah alam yang rapi: foto besar berkabut lembut, tipografi ringan, banyak ruang kosong.
- Kesan religius lewat ketenangan dan kehangatan, bukan lewat ornamen berat. Ornamen Islami hanya sebagai tekstur halus, opsional.
- Hijau dipakai sebagai warna kepercayaan dan alam. Krem dipakai sebagai warna "kertas" yang hangat.

**Bukan:** neon, gradien ungu/biru, glassmorphism, bayangan tebal, ikon kartun, foto stok orang tersenyum yang kaku.

---

## 2. Palette

Semua warna bernuansa hangat dan sedikit kehijauan. Tidak ada putih murni dan tidak ada hitam murni.

| Token | Hex | Peran | Kapan dipakai |
|---|---|---|---|
| `parchment` | `#EFEBDD` | Latar halaman | Background utama semua halaman. Dominan, ±60% area. |
| `linen` | `#E6E1CE` | Permukaan | Card, panel, kolom input, blok yang perlu terangkat tipis dari latar. |
| `sand` | `#D5CFB6` | Garis dan track | Divider, border, track meter/chart, state hover permukaan. |
| `forest` | `#223A20` | Primer gelap | Tombol utama, footer, card sorotan (inverted), teks di atas foto yang digelapkan, isi bar/meter. ±15%. |
| `moss` | `#5E6B3A` | Sekunder | Panel kedua yang bernuansa alam, ikon, link sekunder, seri kedua di chart. |
| `meadow` | `#A5B47C` | Aksen terang | Isi bar/meter di atas latar gelap, highlight angka di atas `forest`. Bukan untuk teks di atas `parchment`. |
| `earth` | `#3A2A12` | Hangat gelap | Satu panel sorotan per halaman (kegiatan sosial/keumatan), seri ketiga di chart. Jangan bersaing dengan `forest` di satu viewport. |
| `gold` | `#B8923A` | Aksen langka | Garis ornamen tipis, bintang/penanda, satu titik fokus kecil. Maksimal 1–2 kemunculan per layar. |
| `ink` | `#1B2616` | Teks utama | Judul dan body di atas `parchment` / `linen`. |
| `ink-muted` | `#5A6350` | Teks sekunder | Caption, label, metadata. Kontras ≥ 4.5:1 di atas `parchment`. |
| `on-dark` | `#EFEBDD` | Teks di atas gelap | Teks di atas `forest`, `earth`, dan foto yang digelapkan. |

**Status (fungsional saja):** sukses `moss` · peringatan `#8A6A1F` · galat `#8C3B2A`.

**Aturan pakai:**
1. Satu layar = satu warna gelap dominan. Pilih `forest` atau `earth`, jangan keduanya berdampingan.
2. Teks dan elemen interaktif tidak pernah memakai `gold` atau `meadow` di atas `parchment`, karena kontrasnya kurang.
3. Foto selalu diberi grading hangat agar menyatu dengan palet, misalnya hijau sedikit ditekan dan krem diangkat.
4. Untuk teks di atas foto, pakai scrim gradien `forest` 0% → 55% dari atas ke bawah. Jangan pakai kotak semi-transparan putih.

```css
:root {
  --parchment:#EFEBDD; --linen:#E6E1CE; --sand:#D5CFB6;
  --forest:#223A20;    --moss:#5E6B3A;   --meadow:#A5B47C;
  --earth:#3A2A12;     --gold:#B8923A;
  --ink:#1B2616;       --ink-muted:#5A6350; --on-dark:#EFEBDD;
}
```

---

## 3. Typography

**Satu keluarga font: Instrument Sans** (fallback: `Inter, system-ui, sans-serif`). Tidak ada font kedua untuk teks Latin.

> Pengecualian skrip: teks Arab (ayat, doa, kaligrafi) memakai `Noto Naskh Arabic` karena butuh dukungan aksara. Ini bukan font dekoratif tambahan. Ukurannya ~1.15× teks Latin di sekitarnya dan line-height 1.9.

**Karakter:** ringan dan lapang. Judul besar berbobot normal dengan tracking rapat, sehingga elegan, bukan "berteriak".

| Peran | Ukuran (desktop / mobile) | Weight | Line-height | Tracking |
|---|---|---|---|---|
| Display | 72 / 44 | 400 | 0.98 | -0.035em |
| H1 | 52 / 36 | 400 | 1.05 | -0.03em |
| H2 | 36 / 28 | 400 | 1.15 | -0.02em |
| H3 | 24 / 20 | 500 | 1.25 | -0.01em |
| Body | 16–17 / 16 | 400 | 1.6 | 0 |
| Body kecil | 14 | 400 | 1.55 | 0 |
| Label / tombol | 14 | 500 | 1 | 0 |
| Eyebrow | 12 | 500 | 1 | +0.06em, uppercase |

**Angka besar** (statistik kegiatan, jadwal waktu, target donasi):
- Weight **400 (normal)**, jangan bold.
- `font-variant-numeric: tabular-nums`, tracking -0.04em.
- Ukuran 64–96px untuk angka utama. Satuan (kg, pohon, kWh, m³) diperkecil ke 16–20px, weight 500, `ink-muted`, sejajar baseline.

**Aturan:**
- Judul memakai sentence case. Uppercase hanya untuk eyebrow dan satu hero opsional.
- Teks terkecil 12px, hanya untuk eyebrow dan caption. Referensi memakai teks abu sangat kecil dan pucat. **Jangan ditiru**, karena aksesibilitasnya buruk. Body minimum 14px dengan kontras ≥ 4.5:1.
- Lebar baris body maksimal ±62 karakter.
- Boleh menonjolkan satu kata dalam judul dengan `moss`, bukan dengan bold.

---

## 4. Komponen

**Prinsip bentuk:** datar, lembut, dan berlapis tint. Tidak ada drop shadow. Kedalaman datang dari selisih warna permukaan (`parchment` → `linen`) dan dari foto.

### Radius
| Elemen | Radius |
|---|---|
| Card / panel besar | 20px |
| Foto di dalam card, thumbnail | 14px |
| Tombol, input | 8px |
| Chip / tag | 6px (outline) |
| Switcher bahasa, pill status | 999px |
| Tombol ikon bulat (panah carousel) | 999px |

### Card
- **Card standar:** isi `linen`, tanpa border, padding 24–32px. Judul H3, deskripsi `ink-muted`, tindakan di bawah.
- **Card sorotan (inverted):** isi `forest`, teks `on-dark`, tombol berbalik (isi `parchment`). Hanya satu per kelompok card, sebagai penanda "yang aktif/unggulan".
- **Card foto:** foto penuh dengan radius 14–20px, scrim `forest` di bawah, teks `on-dark` di atasnya. Label kecil (chip) di pojok atas.
- **Panel tematik:** blok lebar berisi `earth` atau `moss` dengan teks `on-dark`, dipakai bergantian sebagai penanda bagian.
- Hover: isi naik satu tingkat tint (`linen` → `sand` 40%). Foto zoom 1.02 dalam 600ms.

### Tombol
- **Primer:** isi `forest`, teks `on-dark`, tinggi 40–44px, padding 20px, label 14/500. Hover: `ink`.
- **Sekunder:** transparan, border 1px `forest`, teks `forest`. Hover: isi `linen`.
- **Ikon-kotak:** kotak 28–32px radius 6px, isi `ink` / `forest`, ikon panah-diagonal putih. Dipakai di ujung link "Selengkapnya".
- **Ikon-bulat (carousel):** 36px, satu berisi `forest` (aktif), satu outline `sand` (nonaktif).
- Fokus: ring 2px `moss` + offset 2px. Selalu terlihat.

### Chip, label, input
- **Chip outline:** border 1px `sand`, teks 12px `ink-muted`, radius 6px. Untuk kategori seperti *Lingkungan*, *Pendidikan*, *Sosial*.
- **Eyebrow:** chip kecil di atas judul seksi, uppercase 12px.
- **Input:** isi `linen`, border 1px `sand`, fokus border `forest`. Label di atas, bukan placeholder-only.

### Accordion / daftar tanya-jawab
- Baris dipisah garis 1px `sand`, tanpa card. Pertanyaan 16/500, penanda berupa lingkaran 28px outline berisi chevron. Terbuka: lingkaran jadi `forest`.

### Chart
- Gaya **tipis dan tenang**: bar dengan ujung atas membulat 4px, garis 2px, titik 6px. Tanpa gradien, tanpa 3D, tanpa bayangan.
- Hanya garis dasar hairline `sand`. Tidak ada gridline penuh.
- Label langsung pada data (direct label), legenda hanya bila seri > 2.
- Urutan warna seri: `forest` → `moss` → `earth` → `gold`. Maksimal 4 seri. Satu seri = satu warna `forest`.
- Di atas latar gelap: bar `meadow`, sumbu `on-dark` 30%.
- Angka ringkasan di kepala chart memakai gaya angka besar (weight 400).

### Meter / progres
- **Bar:** tinggi 8px, track `sand`, isi `forest`, radius penuh. Nilai di kanan atas sebagai angka besar + satuan kecil.
- **Cincin:** stroke 6px, track `sand`, isi `forest`, ujung bulat, angka di tengah.
- **Tersegmen:** 10–12 segmen kecil dengan jarak 3px untuk target bertahap (misalnya target pohon). Segmen terisi `forest`, kosong `sand`.
- Dipakai untuk target donasi/infak, pohon ditanam, sampah terkumpul, dan penghematan air/listrik.

### Foto dan ornamen
- Foto: cahaya alami, berkabut lembut, pelataran, taman, lengkung arsitektur, kegiatan gotong royong. Hindari tampilan stok yang kaku.
- Ornamen Islami (opsional): pola geometris garis tunggal 1px `sand` pada opasitas 40–60% sebagai tekstur latar blok besar. Jangan dipakai di belakang teks body.
- Ikon: garis 1.5px, sudut membulat, warna `forest` / `moss`.

---

## 5. Density

**Longgar (lapang).** Seperti galeri, bukan dasbor.

- Satu seksi = satu ide, maksimal 3–4 elemen utama.
- Jarak antar seksi 120–160px (desktop), 72–96px (mobile). Jarak antar card 16–24px. Padding card 24–32px.
- Kontainer maksimal 1200px, margin sisi 24px (mobile) / 48px (desktop).
- Teks pendek: judul ≤ 2 baris, deskripsi ≤ 3 baris di card.
- Ruang kosong dianggap bagian dari desain dan tidak perlu "diisi".
- Pengecualian: halaman data kegiatan (laporan lingkungan) boleh sedikit lebih padat, tapi tetap dengan ritme card yang sama.

---

## 6. Dials

Skala 1–3: **1** = tenang, **2** = seimbang, **3** = ekspresif.

| Dial | Nilai | Arti di proyek ini |
|---|---|---|
| **ENERGY** | **1** | Warna redup-hangat, kontras lembut, aksen sangat hemat. Hero dan judul tampil percaya diri lewat ukuran, bukan lewat warna mencolok. |
| **RHYTHM** | **2** | Ritme bergantian yang teratur: terang ↔ gelap, ruang kosong ↔ foto penuh, kolom simetris ↔ geser sedikit. Ada variasi, tapi tetap bisa diprediksi dan tertib. |
| **MOTION** | **1** | Nyaris diam. Fade + naik 12px (300ms, `ease-out`), hover halus, tanpa parallax berat dan tanpa carousel otomatis. Hormati `prefers-reduced-motion`. |

---

## 7. Do / Don't

**Do**
- Biarkan foto alam dan arsitektur membawa suasana.
- Pakai angka besar berbobot normal untuk data kegiatan dan jadwal.
- Pertahankan satu warna gelap per layar.
- Cek kontras dan ukuran teks sebelum hand-off.

**Don't**
- Jangan pakai bold untuk judul besar.
- Jangan tambah font kedua untuk teks Latin.
- Jangan pakai bayangan, gradien warna-warni, atau emoji sebagai ikon.
- Jangan menyalin susunan seksi atau teks dari referensi.
- Jangan pakai gambar makhluk hidup sebagai ornamen. Pola geometris dan tumbuhan sudah cukup.

---

## 8. Cek cepat sebelum hand-off

- [ ] Hanya ada satu keluarga font (plus aksara Arab bila perlu).
- [ ] Angka besar weight 400, `tabular-nums`.
- [ ] Tidak ada putih/hitam murni dan tidak ada drop shadow.
- [ ] Kontras teks ≥ 4.5:1, target sentuh ≥ 44px.
- [ ] Maksimal satu panel gelap dominan per viewport.
- [ ] Tampilan RTL untuk teks Arab sudah dicek.
