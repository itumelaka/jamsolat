# 🕌 Jam Waktu Solat Surau Institut Teknologi Unggas

Paparan jam waktu solat untuk TV surau Institut Teknologi Unggas (ITU), Masjid Tanah, Melaka. Data dari [api.waktusolat.app](https://api.waktusolat.app) (sumber JAKIM e-Solat).

**Live:** https://jamsolat.vercel.app · Zon lalai: **MLK01** (Melaka)

---

## ✨ Ciri-ciri

| Ciri | Status |
|------|--------|
| 5 waktu solat + Imsak & Syuruk, data live JAKIM | ✅ |
| Tarikh Masihi + tarikh Hijrah | ✅ |
| Countdown ke waktu seterusnya | ✅ |
| Alarm: beep 20 saat sebelum waktu, kriing 3x masuk waktu | ✅ |
| Skrin Iqamah (10 minit) + "Luruskan Saf" (1 minit) | ✅ |
| Mod Jumaat — Zohor jadi "Jumaat", tiada skrin Iqamah | ✅ |
| Pengumuman bergerak (edit `public/pengumuman.json`) | ✅ |
| Mod malam automatik (Maghrib → Subuh) | ✅ |
| Cuaca semasa (Open-Meteo) | ✅ |
| Pilih negeri → daerah (200+ daerah, semua zon JAKIM) | ✅ |
| Hadith / Ayat / Doa bergilir | ✅ |
| Tarik data baru bila hari bertukar + auto-reload harian (00:05) | ✅ |

---

## 📺 Guna kat TV surau

1. Buka https://jamsolat.vercel.app dalam browser TV / Android box (skrin penuh).
2. **Ketik skrin sekali** untuk hidupkan bunyi alarm (syarat browser).
3. Biarkan je. App tarik data hari baru sendiri dan reload sekali sehari lepas 12:05 malam.

---

## 📢 Tukar pengumuman

Edit fail [`public/pengumuman.json`](public/pengumuman.json) kat GitHub. Satu baris = satu pengumuman:

```json
[
  "Kuliah Maghrib malam Khamis bersama Ustaz ...",
  "Jagalah kebersihan surau bersama-sama"
]
```

Commit → Vercel deploy auto → TV ambil teks baru dalam masa ≤10 minit. Kosongkan senarai (`[]`) untuk sorok bar pengumuman.

---

## ⚙️ Tetapan dalam kod (`src/WaktuSolat.jsx`)

| Pemboleh ubah | Maksud | Lalai |
|---|---|---|
| `IQAMAH_MINIT` | Minit antara azan dan iqamah | `10` |
| `useState("Melaka")` / `useState("Masjid Tanah")` | Negeri & daerah lalai | Melaka / Masjid Tanah |

---

## 🗂️ Struktur

```
api/solat.js          # Vercel serverless — proxy ke api.waktusolat.app (elak CORS)
public/pengumuman.json
public/sw.js          # service worker network-only (tiada cache)
src/WaktuSolat.jsx    # komponen utama
vercel.json
```

## 🚀 Dev

```bash
npm install
npm run dev      # http://localhost:5173 (api/solat.js hanya jalan kat Vercel)
npm run build
```

---

## 🛠️ Tech Stack

React + Vite · Vercel (hosting + serverless) · Web Audio API (alarm) · api.waktusolat.app · Open-Meteo

## 🙏 Credit

- Data waktu solat: [api.waktusolat.app](https://api.waktusolat.app) oleh [@mptwaktusolat](https://github.com/mptwaktusolat)
- Sumber asal: [JAKIM e-Solat](https://www.e-solat.gov.my/)

MIT License.
