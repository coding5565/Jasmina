# 🎀 Taklifnoma — Jasmin & Shukrona

Regency (Bridgerton) uslubidagi, mobil dizaynli, animatsiyali **tug'ilgan kun taklifnomasi**. Vue 3 + Vite bilan qurilgan, faqat frontend.

## ✨ Xususiyatlar

- **1-sahifa** — Mum muhrli o'ralgan xat (envelope); bosilganda animatsiya bilan asta ochiladi va elegant taklif matni chiqadi.
- **2-sahifa** — Bayram sharlari va choy dasturxoni fonida sana, vaqt, manzil va dress-code.
- **3-sahifa** — Gulli choynak, kapalak va konfetti bilan yakuniy tabrik xabari.
- 🎵 Fon musiqasi (avtomatik ijro + yoqish/o'chirish tugmasi).
- Barcha bezaklar (sharlar, choynak, gullar, kapalak) qo'lda chizilgan **SVG** — tashqi rasm yo'q.
- Yumshoq sahifa o'tishlari va ko'plab animatsiyalar.

## 🚀 Ishga tushirish

```bash
npm install
npm run dev
```

Keyin brauzerda `http://localhost:5173` manzilini oching (mobil ko'rinishda eng chiroyli).

## 🏗️ Build

```bash
npm run build
npm run preview
```

## 🛠️ Texnologiyalar

- [Vue 3](https://vuejs.org/) (`<script setup>`)
- [Vite](https://vitejs.dev/)
- Google Fonts: Cormorant Garamond, Great Vibes, EB Garamond
- Sof CSS animatsiyalar va SVG grafika

## 📁 Tuzilma

```
src/
├── App.vue                    # Sahifalar boshqaruvi + musiqa
├── main.js
├── assets/main.css            # Global uslublar
└── components/
    ├── SectionInvite.vue      # 1-sahifa: xat/konvert
    ├── SectionDetails.vue     # 2-sahifa: ma'lumotlar
    ├── SectionClosing.vue     # 3-sahifa: yakuniy tabrik
    ├── WisteriaTop.vue        # Yuqoridagi sharlar
    ├── TeaSet.vue             # Choy dasturxoni
    ├── TeapotHero.vue         # Choynak + kapalak
    └── FlowerBed.vue          # Pastdagi gullar
```

---

💙🤍 Muhabbat bilan yaratilgan.
