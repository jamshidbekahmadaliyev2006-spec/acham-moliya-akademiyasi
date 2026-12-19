# Aqcham Moliya akademiyasi — landing

Mobilga mos statik landing: `index.html` va `assets/`. HTML’ni Instagram post matniga qo‘yilmaydi — avval hostingga chiqarib, keyin ommaviy URL’ni Instagram bio, Story link-sticker yoki reklamadagi Website URL sifatida ishlating.

## GitHub Pages orqali ommaga chiqarish

1. GitHub’da **Public** yangi repository yarating.
2. Shu paket ichidagi `index.html` va `assets/` papkasini repo’ning eng yuqori darajasiga yuklang (ichma-ich loyiha papkasiga emas). `index.html` root’da bo‘lishi kerak.
3. Repository’da **Settings → Pages → Build and deployment** bo‘limini oching. **Deploy from a branch** ni tanlab, `main` branch va `/(root)` papkasini saqlang.
4. Actions/Pages deployment muvaffaqiyatli tugashini kuting. GitHub ko‘rsatgan `https://<username>.github.io/<repository>/` manzili ommaviy landing URL bo‘ladi. Repo URL’i bilan live landing URL’i boshqa-boshqa manzillar.
5. Saytni telefonda ham tekshiring; GitHub Pages birinchi deploy’da bir necha daqiqa olishi mumkin.

`aqcham-landing-final.zip` — shu sayt va assetlarning to‘plami. Zipni ochib, uning ichidagi `index.html` hamda `assets/` ni repo root’ga yuklang.

## Ariza va tracking

Barcha **Ariza qoldirish** tugmalari foydalanuvchi bergan Google Formga bevosita olib boradi. `assets/config.js` ichida Telegram, GA4 va Meta Pixel qiymatlarini sozlash mumkin. Bo‘sh tracking ID bo‘lsa, tracker yuklanmaydi. Tashqi Google Formning yuborilishi landing tomonidan aniqlanmaydi — hozir forma ochilishi qayd etiladi.

## Publish oldidan tekshiring

- Google Formda manzil Orion Plaza; oldingi taqdimot materialida Millat Umidi xalqaro universiteti, Bunyodkor 7G ko‘rsatilgan. To‘g‘ri manzilni tasdiqlang.
- Kurs sanasi, narx va shartlarni menejer bilan tasdiqlang; sahifada narx va sana menejer orqali berilishi aytilgan.
- Production domeni ma’lum bo‘lgach Open Graph rasmiga absolute URL va canonical URL qo‘shing.
