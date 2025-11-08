# Nma-Gap Bot 🤖

Telegram orqali buyurtma berish va foydalanuvchilarni boshqarish uchun mo'ljallangan Python bot.

## 📋 Tavsif

Nma-Gap Bot - bu Telegram platformasida ishlaydigan maxsus bot bo'lib, foydalanuvchilarga:
- 🛍️ Mahsulotlar buyurtma berish
- 📦 O'z buyurtmalarini ko'rish
- ⚙️ Shaxsiy sozlamalarni boshqarish
- 🌐 Tilni tanlash (O'zbekcha, Ruscha, English)
- 📞 Telefon raqamni yangilash
- ✍️ Fikr va mulohazalar qoldirish
- ℹ️ Biz haqimizda ma'lumot olish

## 🚀 Xususiyatlar

- **Foydalanuvchilarni boshqarish**: Avtomatik ro'yxatdan o'tkazish va ma'lumotlar saqlash
- **Kontaktlar saqlash**: Telefon raqamlarni avtomatik yig'ish
- **Web App integratsiyasi**: Buyurtma berish uchun veb ilova bilan ulanish
- **Ko'p tilli interfeys**: 3 turli tilni qo'llab-quvvatlash
- **Fikr-mulohazalar tizimi**: Foydalanuvchilardan fikr yig'ish
- **Xavfsizlik**: Foydalanuvchi ma'lumotlari xavfsiz saqlanadi

## 📁 Loyiha tuzilishi

```
Nma-Gap-Bot/
├── app/                          # Asosiy ilova katalogi
│   ├── __init__.py              # Python paket fayli
│   ├── config.py                # Konfiguratsiya sozlamalari
│   ├── config_simple.py         # Oddiy konfiguratsiya (muqobil)
│   ├── db.py                    # Ma'lumotlar bazasi operatsiyalari
│   └── handlers.py              # Telegram bot handlerlari
├── database/                    # Ma'lumotlar bazasi katalogi
│   ├── database.json           # Foydalanuvchilar ma'lumotlari
│   └── dataphone.json          # Telefon raqamlar bazasi
├── bot.py                      # Bot asosiy fayli
├── README.md                   # Ushbu hujjat
└── .gitignore                  # Git ignore fayli
```

## 🔧 O'rnatish va sozlash

### Talablar

- Python 3.7+
- python-telegram-bot kutubxonasi

### O'rnatish bosqichlari

1. **Loyihani klonlash:**
```bash
git clone https://github.com/your-username/Nma-Gap-Bot.git
cd Nma-Gap-Bot
```

2. **Talab qilinadigan kutubxonalarni o'rnatish:**
```bash
pip install python-telegram-bot
```

3. **Konfiguratsiya sozlash:**
- `app/config.py` faylini oching
- `Token` o'zgaruvchisiga o'z bot tokeningizni yozing
- Kerak bo'lsa `WEB_APP_URL` manzilini o'zgartiring

4. **Botni ishga tushirish:**
```bash
python bot.py
```

## ⚙️ Konfiguratsiya

### config.py fayli

```python
Token = 'SIZNING_BOT_TOKENINGIZ'  # @BotFather dan olgan tokeningiz
File_Name = 'database/database.json'  # Foydalanuvchilar bazasi
DP_File_Name = 'database/dataphone.json'  # Telefon raqamlar bazasi
WEB_APP_URL = "https://productstorebydaler.netlify.app/"  # Web App manzili
wep_app_btn = KeyboardButton(text='🛍️ Buyurtma berish', web_app=WebAppInfo(url=WEB_APP_URL))
```

## 🤖 Bot komandalar

Bot quyidagi komandalarni qo'llab-quvvatlaydi:

- `/start` - Botni ishga tushirish va boshlash
- `/help` - Yordam olish

## 📱 Handlerlar va funksiyalar

### Asosiy funksiyalar

- `start()` - Botni boshlash, foydalanuvchini ro'yxatdan o'tkazish
- `help()` - Yordam xabarini ko'rsatish
- `sendMessage()` - Xabar yuborish
- `saveContact()` - Kontaktni saqlash
- `myOrders()` - Buyurtmalarni ko'rsatish
- `settings()` - Sozlamalar menyusi
- `editLanguage()` - Tilni o'zgartirish
- `editPhone()` - Telefon raqamni o'zgartirish
- `about()` - Biz haqimizda ma'lumot
- `feedback()` - Fikr qoldirish
- `feedbackEnding()` - Fikrni yakunlash

## 💾 Ma'lumotlar bazasi

Bot ikkita JSON fayl yordamida ma'lumotlarni saqlaydi:

1. **database.json** - Foydalanuvchilar haqidagi ma'lumotlar:
   - Foydalanuvchi ID
   - To'liq ism
   - Username

2. **dataphone.json** - Telefon raqamlar:
   - Foydalanuvchi ID
   - Telefon raqam
   - Ism

## 🌐 Web App integratsiyasi

Bot Web App orqali buyurtma berish imkonini beradi. Web App quyidagi xususiyatlarga ega:

- Mahsulotlar katalogi
- Savatga mahsulot qo'shish
- Buyurtma rasmiylashtirish
- To'lov turlari

## 🔒 Xavfsizlik

- Foydalanuvchi ma'lumotlari maxfiy saqlanadi
- JSON fayllar maxsus katalogda joylashtirilgan
- Token va maxfiy ma'lumotlar konfiguratsiya faylida saqlanadi

## 🐛 Xatolarni bartaraf etish

### Oddiy muammolar va yechimlari

1. **Bot ishlamayapti:**
   - Token to'g'riligini tekshiring
   - Internet ulanishini tekshiring

2. **Ma'lumotlar saqlanmayapti:**
   - `database` katalogi mavjudligini tekshiring
   - Yozish huquqlarini tekshiring

3. **Web App ochilmayapti:**
   - `WEB_APP_URL` manzilini tekshiring
   - SSL sertifikat mavjudligini tekshiring

## 🤝 Hissa qo'shish

1. Ushbu repozitoriyani fork qiling
2. O'z o'zgarishingizni yarating (`git checkout -b yangi-xususiyat`)
3. O'zgarishlaringizni commit qiling (`git commit -m 'Yangi xususiyat qo\'shildi'`)
4. Branchingizga push qiling (`git push origin yangi-xususiyat`)
5. Pull so'rov yuboring

## 📞 Aloqa

Agar muammo yoki savollaringiz bo'lsa:

- Email: abror4work@gmail.com
- Telegram: @abror4work

## 📄 Litsenziya

Ushbu loyiha ochiq manbali va bepul tarqatiladi.

## 🎉 Minnatdorchilik

- [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) jamoasiga
- Telegram platformasiga
- Barcha test qiluvchi va hissa qo'shuvchilarga

---

**Yodda tuting:** Botni ishga tushirishdan oldin o'z bot tokeningizni va konfiguratsiya sozlamalarini kiriting.