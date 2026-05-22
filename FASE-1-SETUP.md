# FASE 1 — Panduan Setup & Launch

## ✅ Apa yang Sudah Selesai (Fase 1 - WAJIB)

### 1. Homepage (`index.html`)
Halaman utama dengan 5 section utama:
- **Section 1 (Hero):** Foto konsultan, tagline, 2 CTA buttons (WhatsApp + Pricelist)
- **Section 2 (Identitas & Kepercayaan):** Bio, pengalaman, jangkauan area
- **Section 3 (Model BYD):** 3 model terlaris dengan link ke halaman detail
- **Section 4 (Keunggulan):** 6 poin mengapa beli lewat Jordan (Bonus, Tukar Tambah, dll)
- **Section 5 (Promo):** Banner promo dengan deadline dan CTA

### 2. Halaman Detail 3 Model Terlaris
- `/model/atto1/` - BYD Atto 1 (Rp 289 juta) → entry-level
- `/model/dolphin/` - BYD Dolphin (Rp 179 juta) → hatchback termurah
- `/model/atto3/` - BYD Atto 3 (Rp 419 juta) → mid-range populer

Setiap halaman mencakup:
- Foto gallery (placeholder siap untuk images)
- Spesifikasi lengkap (range, tenaga, torsi, dll)
- Varian & harga
- Pilihan warna
- Keunggulan model
- CTA sticky bar (Tanya Harga, Test Drive, Simulasi Kredit)

### 3. WhatsApp CTA Integration
- Fixed floating button di kanan bawah (mobile-friendly)
- Pre-fill text yang disesuaikan per halaman
- Tombol WhatsApp di header, section, dan CTA bar
- Semua link di `assets/js/utils.js`

### 4. Mobile-First Design
- Responsive untuk semua ukuran layar (mobile, tablet, desktop)
- Tailwind CSS untuk styling modern
- Hamburger-ready header (siap untuk mobile nav)
- Optimized untuk traffic dari HP (mayoritas)

### 5. SEO Meta Tags
- Title tag unik per halaman
- Meta description untuk semua halaman
- Theme color dan favicon
- Open Graph ready (tinggal tambah image)

---

## ⚙️ SETUP AWAL - Sebelum Launch

### 1. Update Informasi Pribadi
Edit file berikut untuk mengganti placeholder:

#### `index.html` (homepage)
- Line 49: Ganti `"Jordan Hue"` dengan nama Anda
- Line 50: Ganti `"Brand Consultant BYD Batam"` dengan jabatan/kota Anda
- Line 60: Tagline - sesuaikan dengan keunikan Anda
- Line 82: Ganti foto placeholder dengan foto profesional
- Footer: Ganti nomor WhatsApp, telepon, email, alamat dealer

#### `assets/js/utils.js`
- Line 4: Ganti `'62812345678'` dengan nomor WhatsApp Anda (tanpa +62, langsung 62)

#### Model pages (`/model/atto1/`, `/model/dolphin/`, `/model/atto3/`)
- Ganti harga sesuai promo bulan ini
- Update varian & fitur sesuai yang tersedia
- Sesuaikan foto placeholder dengan foto mobil sungguhan

### 2. Tambah Gambar Berkualitas
Buat folder `assets/img/` dan simpan:
```
assets/
├── img/
│   ├── hero-photo.jpg          (foto diri Anda)
│   ├── profile-photo.jpg       (foto profil untuk section 2)
│   ├── atto1-hero.jpg          (hero gambar Atto 1)
│   ├── dolphin-hero.jpg        (hero gambar Dolphin)
│   ├── atto3-hero.jpg          (hero gambar Atto 3)
│   └── color-swatches/         (foto varian warna untuk setiap model)
```

**Catatan:** Tekan Ctrl+F "bg-gray-300" untuk menemukan placeholder gambar.

### 3. Update Meta Tags untuk Google Search Console
Di setiap halaman, pastikan sudah ada:
- Title tag yang mengandung keyword (sudah ada ✓)
- Meta description (sudah ada ✓)
- Canonical URL (tambahkan nanti di Fase 2)

### 4. Domain & SSL
- ✅ Siap deploy ke Vercel (sudah ada `vercel.json`)
- Gunakan domain seperti: `bydbatam-jordan.com` atau `jordan-bydbatam.com`
- SSL otomatis aktif di Vercel (HTTPS ✓)

---

## 🚀 Testing Sebelum Launch

### 1. Test Lokal
Buka file `index.html` langsung di browser:
```bash
# Windows
start index.html

# atau buka folder di File Explorer dan double-click index.html
```

### 2. Test Responsive
- Buka DevTools (F12) → Toggle Device Toolbar (Ctrl+Shift+M)
- Test di: iPhone (375px), iPad (768px), Desktop (1920px)
- Pastikan semua tombol clickable dan layout tidak broken

### 3. Test WhatsApp Links
- Klik semua tombol WhatsApp di semua halaman
- Pastikan chat dibuka dengan pre-fill text yang tepat
- Nomor WhatsApp harus valid (arahkan ke nomor Anda)

### 4. Test Navigation
- Klik link dari homepage ke halaman model
- Klik "Kembali ke Home" di footer model pages
- Link di navbar berfungsi

---

## 📤 DEPLOYMENT ke Vercel

### Step 1: Persiapan Git
```bash
cd /path/to/bydaristajordan
git init
git add .
git commit -m "Initial commit - Phase 1 BYD Sales Website"
```

### Step 2: Push ke GitHub
```bash
git remote add origin https://github.com/YOUR_USERNAME/bydaristajordan.git
git branch -M main
git push -u origin main
```

### Step 3: Deploy ke Vercel
1. Buka https://vercel.com
2. Click "New Project"
3. Pilih repository dari GitHub
4. Import settings dari `vercel.json` (sudah auto-detect)
5. Deploy!

**Domain:** Vercel akan kasih URL gratis, atau beli custom domain di sana.

---

## 🔄 Fase 2 (Segera Setelah Launch) - Checklist

- [ ] Simulasi kredit interaktif (calculator form)
- [ ] Halaman Testimoni dengan foto serah terima
- [ ] FAQ section
- [ ] Semua halaman model lengkap (M6, Seal, Sealion 7, Denza)
- [ ] Google Analytics integration (tracking lead)
- [ ] WhatsApp Chat widget (bukan hanya link)
- [ ] Gallery delivery (foto unit yang sudah diserahterimakan)

---

## 📌 Checklist Final Sebelum Launch

- [ ] Semua placeholder info sudah diganti (nama, nomor, foto)
- [ ] Harga sudah update sesuai promo bulan ini
- [ ] Semua gambar berkualitas tinggi sudah replace placeholder
- [ ] Test responsive di semua device (mobile, tablet, desktop)
- [ ] Test semua WhatsApp links berfungsi
- [ ] Test semua navigation/links berfungsi
- [ ] Google Search Console & Google My Business sudah setup
- [ ] Domain sudah terdaftar (atau gunakan default Vercel)
- [ ] Domain sudah pointing ke Vercel (CNAME record)
- [ ] SSL aktif (automatic di Vercel)
- [ ] Loading speed < 3 detik (test di GTmetrix)

---

## 📞 Kontak & Support

Hubungi untuk custom development atau troubleshooting.

---

**Versi:** 1.0 — Fase 1 (15 May 2026)
**Status:** ✅ Ready for Launch (dengan update info di atas)
