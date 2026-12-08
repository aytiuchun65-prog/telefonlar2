# Teleshop — Zamonaviy Smartfonlar Do'koni & Smart AI Yordamchi

Toza **HTML5**, **CSS3** va **Vanilla JavaScript** asosida yaratilgan zamonaviy telefonlar internet-do'koni.

## Asosiy imkoniyatlar
- **288 ta smartfon bazasi** (Apple, Samsung, Xiaomi, Redmi, POCO, Google, OnePlus, Realme, Huawei, Honor, Vivo, Oppo, Nothing, Sony, Motorola, Asus) — haqiqiy HTTPS rasm URL manzillari va SVG `onerror` himoyasi bilan.
- **Tun / Kun rejimi** (`Dark / Light mode`) — `localStorage` da saqlanadi.
- **3 ta til** (`UZ`, `EN`, `RU`) — butun interfeys, katalog tavsiflari, AI maslahatchi va savat matnlari darhol yangilanadi.
- **Smart Teleshop AI** — byudjet (USD/UZS), kamera, o'yin, batareya, ixchamlik bo'yicha tavsiyalar va 2 ta telefonni jadval ko'rinishida taqqoslash (`VS`).
- **Telegram Bot buyurtma tizimi** — Vercel Serverless Function (`/api/order`) orqali xavfsiz yuborish yoki `js/config.js` orqali to'g'ridan-to'g'ri ulash.

## Telegram Botni ulash
1. Telegram'da `@BotFather` orqali yangi bot yarating (`/newbot`) va **Bot Token** ni oling.
2. `@userinfobot` orqali o'zingizning **Chat ID** raqamingizni (yoki guruh ID sini) oling.
3. **Vercel (tavsiya etiladi):** Vercel Dashboard -> `Settings` -> `Environment Variables` bo'limiga `TELEGRAM_BOT_TOKEN` va `TELEGRAM_CHAT_ID` qo'shing.
4. **Lokal / Statik test:** `js/config.js` faylidagi `TELEGRAM_BOT_TOKEN` va `TELEGRAM_CHAT_ID` maydonlarini to'ldiring.
