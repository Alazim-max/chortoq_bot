# Bolalar Harakati Chortoq — Telegram Bot loyihasi (to'liq qo'llanma)

## 1. Umumiy ma'lumot

| Nima | Qiymat |
|---|---|
| Bot nomi | @ChortoqBT_bot |
| Bot havolasi | t.me/ChortoqBT_bot |
| Bot tokeni | 8935258584:AAFOD1h6uk1c8TU05nvXHvjyRGH_T6lpWjM |
| Admin (sizning) chat ID | 8235586769 |
| Admin ismi | Al'azim Qobuljanov (@Qabuljanov_A) |
| Sayt manzili | https://bolalar-harakati-chortoq.vercel.app/ |
| Sayt joylangan joy | Vercel |
| Telefon | +998 94 352 01 23 / +998 93 262 74 75 |
| Email | oyinuchun47@gmail.com |
| Manzil (Google Maps) | https://maps.app.goo.gl/4jux4vcTBozj5kMv7 |
| Instagram | https://www.instagram.com/chortoq.yoshlari |
| Telegram kanal | https://t.me/chortoq_sardorlari |
| Mas'ul shaxslar | Sayyodbek Sanjarbekov (Bosh sardor), Al'azim Qobuljanov (Mas'ul) |
| Dasturlash tili | Python |
| Kutubxona | python-telegram-bot 21.6 |
| Ishga tushirish usuli | Polling (webhook emas) |
| Joylashtiriladigan server | Railway.app (bepul, 24/7) |

## 2. Botning vazifasi

Bot faqat **savol-javob** rejimida ishlaydi (bildirishnoma emas):
- `/start` bosilganda salomlashib, tugmali menyu chiqaradi
- Foydalanuvchi tugmani bossa — tayyor javob qaytaradi:
  - 📋 Yo'nalishlar
  - 📞 Aloqa
  - 📝 Ariza qanday topshiriladi
  - ℹ️ Tashkilot haqida
  - 🌐 Saytga o'tish
  - 🙋 Savolim bor
- Agar foydalanuvchi menyudagi tugmalarga mos kelmaydigan matn yozsa — bu xabar avtomatik sizning Telegram akkauntingizga (chat ID: 8235586769) forward qilinadi, foydalanuvchiga esa "qabul qilindi" deb javob beriladi.

## 3. Tayyor fayllar

Uchta fayl tayyorlangan (yuqorida yuklab olingan):

1. **bot.py** — botning asosiy kodi (to'liq tayyor, sayt manzili va telefon raqamlar allaqachon kiritilgan)
2. **requirements.txt** — kerakli Python kutubxonasi ro'yxati
3. **Procfile** — Railway'ga botni qanday ishga tushirishni ko'rsatadigan fayl

Tokendan tashqari hech narsa qo'shimcha sozlash talab qilmaydi — token esa kodda emas, Railway'ning "Variables" bo'limida alohida saqlanadi (xavfsizlik uchun).

## 4. Joylashtirish qadamlari (Railway.app)

### 4.1 — GitHub'ga yuklash
1. github.com'da hisobingiz bo'lishi kerak (yo'q bo'lsa, ro'yxatdan o'ting — bepul)
2. Yangi repository yarating: nomi masalan `chortoq-bot`, ko'rinishi **Private** qilib belgilang
3. `bot.py`, `requirements.txt`, `Procfile` fayllarini shu repository'ga yuklang

### 4.2 — Railway'da loyiha yaratish
1. railway.app saytiga kiring, **"Login with GitHub"** orqali ro'yxatdan o'ting
2. **"New Project"** → **"Deploy from GitHub repo"** ni tanlang
3. `chortoq-bot` repositoryingizni tanlang — Railway avtomatik `requirements.txt` va `Procfile`'ni o'qib, botni o'rnatishni boshlaydi

### 4.3 — Tokenni qo'shish
1. Loyiha ichida **"Variables"** bo'limiga o'ting
2. Yangi o'zgaruvchi qo'shing:
   - Nomi: `BOT_TOKEN`
   - Qiymati: `8935258584:AAFOD1h6uk1c8TU05nvXHvjyRGH_T6lpWjM`
3. Saqlang — Railway avtomatik qayta ishga tushiradi (redeploy)

### 4.4 — Tekshirish
1. Railway'da **"Deployments"** yoki **"Logs"** bo'limini oching
2. Loglarda shunday yozuv chiqishi kerak: `Bot ishga tushdi...`
3. Telegram ilovasida @ChortoqBT_bot'ga o'ting, `/start` yozing
4. Tugmali menyu chiqishi va har bir tugma to'g'ri javob berishi kerak

## 5. Muhim eslatmalar

- **Xavfsizlik**: Token endi kodda ochiq emas — faqat Railway'ning maxfiy o'zgaruvchilar (Variables) bo'limida saqlanadi. GitHub repository'ni albatta **Private** qilib qo'ying, bu qo'shimcha himoya.
- **24/7 ishlash**: Railway bepul rejada ham botni doimiy ishlab turadi (polling rejimida bot o'zi Telegram'dan yangiliklarni so'rab turadi, tashqi so'rov kutmaydi).
- **Bepul limit**: Railway'ning bepul rejasida oylik foydalanish chegarasi bor (odatda kichik botlar uchun yetarli). Agar limit tugasa, Railway sizga xabar beradi, kerak bo'lsa to'lovli rejaga o'tishingiz mumkin.
- **Kelajakda o'zgartirish**: Agar yangi tugma/javob qo'shmoqchi bo'lsangiz, `bot.py` ichidagi `RESPONSES` va `MENU_BUTTONS` qismlarini tahrirlab, GitHub'ga qayta yuklasangiz bo'ldi — Railway avtomatik yangilaydi.

## 6. Oldingi bosqichda qilingan ish (tarix uchun)

Bundan oldin, saytdagi (Vercel) ariza formasi uchun alohida Telegram bildirishnoma tizimi ham tuzilgan edi — bu sayt orqali ariza yuborilganda sizga avtomatik xabar keladigan qism, va u JavaScript orqali to'g'ridan-to'g'ri saytda ishlagan. Hozirgi Python bot esa **alohida, mustaqil loyiha** — faqat Telegram ichida savol-javob uchun ishlaydi, saytga bog'liq emas.
