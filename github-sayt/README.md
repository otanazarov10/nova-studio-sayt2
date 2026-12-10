# Nova Studio — HTML + CSS sayt

GitHub Pages uchun tayyor, bitta sahifali zamonaviy veb-sayt.
**Faqat HTML va CSS** ishlatilgan — JavaScript yo'q, tashqi kutubxonalar yo'q.

## 📁 Tuzilma

```
github-sayt/
├── index.html
├── css/
│   └── style.css
├── images/
│   ├── aurora-coffee.jpg
│   ├── nomad-travel.jpg
│   ├── finly-app.jpg
│   └── oziq-dokon.jpg
├── README.md
└── .nojekyll
```

## 🚀 GitHub'ga yuklash

### 1-usul: GitHub veb-sayti orqali (eng oson)

1. [github.com](https://github.com) ga kiring va **New repository** tugmasini bosing.
2. Repozitoriyga nom bering (masalan `nova-studio`), **Public** tanlang va **Create repository** bosing.
3. **uploading an existing file** havolasini bosing.
4. `index.html`, `css` papkasi va `.nojekyll` faylini sudrab tashlang (drag & drop).
5. **Commit changes** tugmasini bosing.

### 2-usul: Git orqali (terminal)

```bash
cd github-sayt
git init
git add .
git commit -m "Birinchi versiya"
git branch -M main
git remote add origin https://github.com/FOYDALANUVCHI/nova-studio.git
git push -u origin main
```

> `FOYDALANUVCHI` o'rniga GitHub username'ingizni yozing.

## 🌐 GitHub Pages'ni yoqish

1. Repozitoriy → **Settings** → **Pages**.
2. **Source** bo'limida **Deploy from a branch** tanlang.
3. Branch: **main**, papka: **/ (root)** → **Save**.
4. 1–2 daqiqadan so'ng sayt manzilda ochiladi:

```
https://FOYDALANUVCHI.github.io/nova-studio/
```

## 🖼️ Rasmlar

Portfolio kartochkalaridagi rasmlar [Unsplash](https://unsplash.com) dan olingan
(bepul foydalanish litsenziyasi) va `images/` papkasiga saqlangan — GitHub Pages'da
internet uzilsa ham sayt bilan birga ishlaydi.

O'z rasmlaringizni qo'yish uchun `images/` papkasidagi fayllarni **xuddi shu nom
bilan** almashtiring yoki `index.html` dagi `src` yo'llarini o'zgartiring.

## ✏️ O'zgartirish

- **Matnlar** — `index.html` faylida.
- **Ranglar** — `css/style.css` faylining boshidagi `:root` bo'limida:
  ```css
  --brand: #6c5ce7;   /* asosiy rang */
  --brand-2: #00d2ff; /* ikkinchi rang */
  --bg: #1b1b1e;      /* fon rangi (to'q kulrang) */
  ```
- **Logotip va nom** — `index.html` ichidagi `Nova` so'zini almashtiring.
- **Aloqa ma'lumotlari** — `mailto:` va `tel:` havolalarini o'zgartiring.

## ✅ Xususiyatlar

- To'liq moslashuvchan (mobil, planshet, kompyuter)
- JavaScript'siz mobil menyu
- Zamonaviy gradient va glassmorphism dizayn
- `prefers-reduced-motion` qo'llab-quvvatlanadi
- Tez yuklanadi — tashqi fayllar yo'q
- Semantik HTML va ARIA atributlari
