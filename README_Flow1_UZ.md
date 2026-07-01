# 🏥 VivaMed — Flow 1: Lead Qabul Qilish va AI Triaj Tizimi

![Status](https://img.shields.io/badge/Holat-Productionga_tayyor-2ECC71?style=for-the-badge)
![Trigger](https://img.shields.io/badge/Trigger-Meta%20Webhook-1877F2?style=for-the-badge&logo=meta&logoColor=white)
![AI](https://img.shields.io/badge/AI-OpenAI%20GPT--4o--mini-10A37F?style=for-the-badge&logo=openai&logoColor=white)
![CRM](https://img.shields.io/badge/CRM-Odoo-714B67?style=for-the-badge&logo=odoo&logoColor=white)
![Notify](https://img.shields.io/badge/Bildirishnoma-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

---

## 🎯 Bu Workflow Qaysi Muammoni Hal Qiladi?

VivaMed — bir nechta yo'nalishli klinika (Laboratoriya, Massaj, Hijoma, Umumiy terapiya). Meta (Instagram/Facebook) reklama orqali kuniga o'nlab, ba'zan yuzlab lead (mijoz so'rovi) tushadi. Muammo shundaki:

| ❌ Muammo | 💥 Oqibati |
|---|---|
| Qabulxona xodimi darhol javob berolmaydi (band, tushlik, tunda ishlamaydi) | Mijoz 30–60 daqiqada sovib, raqobatchiga ketadi |
| Lead qaysi bo'limga tegishli ekanligi qo'lda aniqlanadi | Xato bo'limga yo'naltirilib, vaqt yo'qotiladi |
| Ma'lumotlar CRM'ga qo'lda kiritiladi | Kechikish, terish xatolari, ba'zi leadlar butunlay yo'qolib qoladi |
| 24/7 nazorat yo'q | Kechqurun/dam olish kunlaridagi leadlar ertasiga qadar "sovib qoladi" |

**Ushbu workflow — shu muammoni butunlay avtomatlashtiradi:** lead kelgan zahoti (soniyalar ichida) uni o'qiydi, qaysi bo'limga tegishli ekanini sun'iy intellekt yordamida aniqlaydi, Odoo CRM'ga to'g'ri teglar bilan yozadi va qabulxonaga Telegram orqali xabar yuboradi.

---

## ⚙️ Workflow Nima Qiladi? (Qadam-baqadam)

1. 📥 **Webhook** — Meta Lead Ads formasi to'ldirilishi bilanoq `leadgen_id` ni real vaqtda qabul qiladi (hub.challenge tekshiruvi bilan xavfsiz ulanish).
2. 🌐 **HTTP Request → Meta Graph API (v23.0)** — `leadgen_id` orqali mijozning to'liq ma'lumotini (ism, telefon, savol, kampaniya ID) tortib oladi.
3. 🧩 **Code Node** — Metadan kelgan xom `field_data` massivini toza JSON obyektga aylantiradi.
4. 🧠 **AI Triaj (OpenAI)** — mijozning savolini o'qib:
   - qaysi bo'lim kerakligini (`Laboratoriya / Massaj / Hijoma / Umumiy terapiya`),
   - shoshilinchlik darajasini (`Past / O'rta / Yuqori`),
   - ishonch darajasini (`0–100%`)
   aniqlaydi va qisqa xulosa yozadi.
5. 🚦 **IF — Ishonch > 80%?**
   - ✅ **Ha** → avtomatik yo'naltiriladi.
   - ⚠️ **Yo'q** → "Qo'lda ko'rib chiqish kerak" deb belgilanadi (xavfsizlik zanjiri — AI shubhali bo'lsa, inson qaror qabul qiladi).
6. 🗂️ **Odoo CRM** (JSON-RPC orqali) — lead avtomatik ravishda `crm.lead` sifatida yaratiladi: bo'lim, shoshilinchlik, AI ishonch foizi va kampaniya (`campaign_id`) teglari bilan.
7. 📲 **Telegram** — qabulxonaga bir zumda mijoz ismi, telefoni, bo'limi va AI xulosasi bilan xabar boradi. Agar Odoo'ga yozishda xatolik bo'lsa, alohida ⚠️ xato xabari administratorga yuboriladi (workflow hech qachon "yiqilib qolmaydi").

---

## 🏗️ Texnik Tuzilma (16 ta Node)

| Guruh | Node'lar |
|---|---|
| 🔵 **Kirish (Trigger)** | Webhook (GET tekshiruv) · Webhook (POST lead) |
| 🟡 **Ma'lumot qayta ishlash** | Extract Leadgen IDs · Parse Lead Fields |
| 🟢 **AI Tahlil** | OpenAI Triage Analysis (to'g'ridan-to'g'ri `httpRequest` orqali) |
| 🟣 **Qaror qabul qilish** | IF – Confidence > 80 · Set – Auto/Manual teglash |
| 🟤 **CRM** | Odoo Create CRM Lead (JSON-RPC, `this.helpers.httpRequest`) |
| 🔴 **Xabarnoma** | Telegram – Qabulxona · Telegram – Xato haqida ogohlantirish |

---

## 🆚 AI Workflow vs 👤 Inson-Qabulxona Xodimi

<table>
<tr><th>Mezon</th><th>🤖 AI Workflow</th><th>👤 Inson-mutaxassis</th></tr>
<tr><td>⏱️ Javob tezligi</td><td>🟢 2–5 soniya</td><td>🔴 5–60+ daqiqa (band bo'lsa)</td></tr>
<tr><td>🕐 Ish vaqti</td><td>🟢 24/7, dam olish kunisiz</td><td>🔴 Odatda 9:00–18:00</td></tr>
<tr><td>📈 Bir vaqtda nechta lead</td><td>🟢 Cheksiz (parallel)</td><td>🔴 Bittadan, navbat bilan</td></tr>
<tr><td>🎯 Bo'lim aniqlash aniqligi</td><td>🟡 Yuqori, lekin murakkab holatlarda ishonchsiz (shu sabab 80% chegarasi bor)</td><td>🟢 Kontekstni chuqur tushunadi, tajriba bilan aniqroq</td></tr>
<tr><td>😴 Charchoq / diqqat pasayishi</td><td>🟢 Yo'q — har doim bir xil sifat</td><td>🔴 Kun oxirida xatolar ko'payadi</td></tr>
<tr><td>💰 Xarajat (1000 lead uchun)</td><td>🟢 Bir necha dollar (AI so'rovlari)</td><td>🔴 Oylik maosh + ish joyi + ta'til</td></tr>
<tr><td>❤️ Hissiy holatni his qilish, ishonch o'rnatish</td><td>🔴 Yo'q — faqat matnni tahlil qiladi</td><td>🟢 Ovoz ohangi, xavotirni sezish, tinchlantirish</td></tr>
<tr><td>🧩 Noodatiy / murakkab holatlar</td><td>🔴 "Ishonch past" deb belgilaydi, qaror qabul qilmaydi</td><td>🟢 Ijodiy yechim topadi, moslashadi</td></tr>
<tr><td>📊 Ma'lumot kiritish xatosi</td><td>🟢 Deyarli nolga teng (struktura JSON)</td><td>🔴 Charchoq/e'tiborsizlikdan xatolar</td></tr>
</table>

---

## ⚖️ Xulosa — Nega Bu "Gibrid" Model Eng To'g'risi

Bu workflow AI'ni insonning **o'rniga emas, yordamchisi** sifatida ishlatadi:

- 🤖 **AI** — tezlik, 24/7 mavjudlik va bir xil sifatni ta'minlaydi (leadni "ushlab qolish").
- 👤 **Inson** — ishonch darajasi past bo'lgan (`<80%`) yoki hissiy jihatdan nozik holatlarda oxirgi so'zni aytadi, chunki Telegram orqali qabulxona xodimi har bir leadni ko'radi va zarur bo'lsa aralashadi.

Natija: **hech bir lead yo'qolmaydi**, javob vaqti daqiqalardan soniyalarga tushadi, va inson e'tibori faqat haqiqatan ham kerak bo'lgan murakkab holatlarga yo'naltiriladi — bu esa qabulxona xodimining vaqtini va energiyasini eng qimmatli ishga (mijoz bilan muloqot) sarflashga imkon beradi.
