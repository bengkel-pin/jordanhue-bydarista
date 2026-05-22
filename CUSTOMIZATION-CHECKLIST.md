# CUSTOMIZATION CHECKLIST — Apa yang Perlu Diganti Sebelum Launch

## 📋 Informasi Pribadi (WAJIB)

### Nama & Kontak
- [ ] **File:** `index.html`, line 49 & `model/atto1/index.html` line 39
  - Ubah: `"Jordan Hue"` → Nama Anda
  - Ubah: `"Brand Consultant BYD Batam"` → Jabatan/lokasi Anda

- [ ] **File:** `assets/js/utils.js`, line 4
  - Ubah: `'62812345678'` → Nomor WhatsApp Anda (format: 628XXXXXXXXXXX)

- [ ] **File:** `index.html`, footer (line 319-326)
  - Ubah: Email: `jordan@bydbatam.com` → Email Anda
  - Ubah: WhatsApp link, phone link, alamat dealer

### Foto Konsultan
- [ ] **File:** `index.html`, line 82-87 (HERO section)
  - Ganti: Placeholder grey box → Foto profesional diri Anda
  
- [ ] **File:** `index.html`, line 105-112 (Section 2 - Identitas)
  - Ganti: Placeholder box → Foto profil lebih besar

- [ ] **File:** Semua `/model/*/index.html`
  - Ganti semua "Foto Slider" placeholder → Foto mobil sungguhan
  - Ganti color swatches → Foto warna mobil sebenarnya

---

## 💰 Harga & Promosi (Update Bulanan)

### Harga Dasar (Atto 1)
- [ ] **File:** `index.html`, line 173
  - Current: `Rp 289 juta` → Update sesuai harga bulan ini

- [ ] **File:** `model/atto1/index.html`, line 54
  - Update harga Atto 1 Core dan Plus

### Harga Dolphin
- [ ] **File:** `index.html`, line 188
  - Current: `Rp 179 juta` → Update sesuai harga bulan ini

- [ ] **File:** `model/dolphin/index.html`, line 54
  - Update harga Dolphin Joy dan Fashion

### Harga Atto 3
- [ ] **File:** `index.html`, line 203
  - Current: `Rp 419 juta` → Update sesuai harga bulan ini

- [ ] **File:** `model/atto3/index.html`, line 54
  - Update harga Atto 3 Motion dan Vision

### Promo Section (Homepage)
- [ ] **File:** `index.html`, line 265-283
  - Ubah: Batas waktu promo ("31 Mei 2026")
  - Ubah: Detail promo (cicilan %, DP, bonus)
  - Update setiap bulan agar selalu fresh!

---

## 📞 Informasi Dealer (WAJIB)

### Contact Details
```
Cari: "62812345678"  → Ganti SEMUA dengan nomor Anda
Cari: "jordan@bydbatam.com" → Ganti dengan email Anda
Cari: "Batam" → Ganti dengan kota/lokasi Anda (jika berbeda)
Cari: "Dealer BYD Resmi" → Update nama dealer yang sebenarnya
```

### Jam Operasional
- [ ] **File:** `index.html`, footer
  - Ubah: Senin-Jumat 08:00-17:00 → Jam buka Anda
  - Ubah: Sabtu 08:00-16:00 → Jam buka Sabtu
  - Ubah: Minggu libur → Status libur Anda

---

## 📊 Data Statistik (Section 2 - Identitas)

- [ ] **File:** `index.html`, line 109-123 (Section 2)
  - Ubah: `[Tahun]` → Berapa tahun Anda menjadi konsultan BYD
  - Ubah: `[Jumlah]` → Berapa unit mobil sudah terjual
  - Ubah: Jangkauan area sesuai lokasi Anda

**Catatan:** Kalau data masih kosong, jangan fill dengan angka random. Lebih baik abaikan section ini untuk sementara (Fase 2 bisa ditambah nanti).

---

## 🎨 Logo & Branding

- [ ] **File:** `logo.svg` di root folder
  - Sudah ada file logo BYD
  - Bisa replace dengan logo custom/personal Anda jika mau

- [ ] **Color Palette:**
  - Lihat file `byd-arista-colour-palette.md` untuk reference warna
  - Kalau mau custom warna, edit Tailwind CSS class di HTML

---

## 📍 Social Media & Links

- [ ] **Instagram/Facebook/LinkedIn links** (jika ingin ditambah)
  - Cari di footer section untuk menambah social media links
  - Format: `<a href="https://instagram.com/yourusername">Instagram</a>`

---

## 🔗 Domain & URL

- [ ] Pilih domain (misal: `bydbatam-jordan.com`)
- [ ] Register di provider (GoDaddy, Niagahoster, dll)
- [ ] Setup di Vercel (kalau pakai custom domain)
- [ ] Update semua internal links jika domain berubah dari default Vercel

---

## ✅ Testing Checklist

Setelah update semua data di atas, test:

- [ ] Buka homepage di browser → Lihat apakah semua data sudah update
- [ ] Klik WhatsApp button → Chat Anda terbuka dengan pre-fill text
- [ ] Buka halaman model → Harga sudah update
- [ ] Scroll di mobile (375px) → Layout responsive, tidak broken
- [ ] Scroll di tablet (768px) → Semua tombol mudah di-klik
- [ ] Test di desktop (1920px) → Spacing dan layout balanced

---

## 📝 File Summary

| File | Apa yang perlu di-update | Priority |
|------|--------------------------|----------|
| `index.html` | Nama, foto, harga, promo, kontak | 🔴 HIGH |
| `model/atto1/index.html` | Harga varian, fitur | 🔴 HIGH |
| `model/dolphin/index.html` | Harga varian, fitur | 🔴 HIGH |
| `model/atto3/index.html` | Harga varian, fitur | 🔴 HIGH |
| `assets/js/utils.js` | Nomor WhatsApp | 🔴 HIGH |
| `logo.svg` | Logo (optional, bisa custom) | 🟡 MEDIUM |
| `vercel.json` | Hanya jika custom domain | 🟡 MEDIUM |

---

**Total waktu update:** ~30 menit (tergantung tersedia foto berkualitas)

**Deadline rekomendasi:** Update semua sebelum upload ke Vercel
