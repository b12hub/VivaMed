# 📊 VivaMed — Flow 2: Daily ROI & Meta Conversions API (CAPI)

---

## 🎯 Bu Workflow Qaysi Muammoni Hal Qiladi?

VivaMed marketing strategiyasida eng katta muammo — reklama xarajatlari (Spend) va klinika daromadi (Revenue) o‘rtasidagi bog‘liqlikni aniq ko‘ra olish edi. Meta (Instagram/Facebook) pikseli har doim ham to‘liq ma’lumotni yetkazib berolmaydi (ayniqsa, iOS foydalanuvchilari uchun).

| ❌ Muammo | 💥 Oqibati |
| --- | --- |
| Meta Pixel ma'lumotlari to'liq emas (Tracking yo'qolishi) | Reklama algoritmlari noto'g'ri o'rganadi, narx qimmatlaydi |
| ROI (daromadlilik) kunlik hisoblanmaydi | Marketing byudjeti samarasiz yo‘naltiriladi |
| CRM (Odoo) va Reklama platformasi alohida yashaydi | Qaysi reklama kompaniyasi pul olib kelayotganini aniqlash qiyin |
| 24/7 nazorat yo'q | Kech qolgan qarorlar biznes zarariga ishlaydi |

**Ushbu workflow — bu muammolarni hal qiladi:** har kuni avtomatik tarzda Odoo'dan daromad ma'lumotlarini yig'adi, ROI ni hisoblaydi va natijalarni **Meta Conversions API (CAPI)** orqali Facebook'ga yuboradi, shuningdek, rahbariyatga Telegram orqali "Kunlik hisobot" yuboradi.

---

## ⚙️ Workflow Nima Qiladi? (Qadam-baqadam)

1. ⏰ **Schedule (Cron)** — Har kuni ertalab (yoki kerakli vaqtda) ishga tushadi.
2. 🗄️ **Odoo CRM/Sales (HTTP Request)** — O'tgan kun bo'yicha yopilgan kelishuvlar va daromad summasini tortib oladi.
3. 🧮 **Code Node (ROI Calculation)** — Reklama xarajatlari (Meta API'dan) va Odoo daromadlarini solishtirib, aniq ROI va ROAS foizlarini hisoblaydi.
4. 🌐 **Meta Conversions API (CAPI)** — Hisoblangan konversiyalarni Meta serveriga "offline event" sifatida yuboradi (bu pikselga qaraganda ancha ishonchli usul).
5. 📊 **Telegram Report** — Qabulxona va marketing bo'limiga ixcham xulosa yuboradi:
* Jami daromad 💰
* Jami xarajat 📉
* Kunlik ROI 📈
* Optimallashtirish bo'yicha tavsiya.



---

## 🏗️ Texnik Tuzilma (Workflow Node'lari)

| Guruh | Node'lar |
| --- | --- |
| 🔵 **Trigger** | Schedule (Kunlik) |
| 🟡 **Ma'lumot yig'ish** | Odoo API (Search/Read) · Meta Ads Insights API |
| 🟢 **Hisob-kitob** | Code (ROI formula: `(Revenue - Cost) / Cost`) |
| 🟣 **Integratsiya** | Meta Conversions API (Server-side tracking) |
| 🔴 **Xabarnoma** | Telegram – Rahbariyat hisoboti |

---

## 🆚 Avtomatik CAPI vs 👤 Qo'lda Hisoblash

---

## ⚖️ Xulosa — Nega Bu Workflow Muhim?

Bu workflow shunchaki hisobot emas, bu **Marketingni Optimallashtirish tizimi**:

* **Server-side (CAPI)** — Reklama algoritmlariga "qaysi mijoz haqiqatan ham sotib oldi" degan aniq signalni beradi. Bu esa Facebook'ga o'xshash mijozlarni (Lookalike) tezroq va aniqroq topishga yordam beradi.
* **ROI nazorati** — Har qanday noaniq reklama byudjeti darhol aniqlanadi va to'xtatiladi.

Natija: **Marketing samaradorligi oshadi**, reklama xarajatlari kamayadi va har bir sarflangan so'm qancha daromad keltirayotgani raqamlar bilan tasdiqlanadi.