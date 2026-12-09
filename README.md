# Nomzod anketasi — GitHub Pages’ga joylash

Bu papkada 2 ta fayl bor:

- `index.html` — nomzod ko‘radigan anketa sahifasi (Lotin / Кирилл).
- `config.json` — kompaniya, HR kontaktlari va vakansiyalar. Sahifa ma’lumotni shu fayldan oladi.

## 1. Birinchi marta joylash (10 daqiqa, bepul)

1. github.com saytida akkauntga kiring (yo‘q bo‘lsa — ro‘yxatdan o‘ting).
2. O‘ng yuqoridagi **+** → **New repository**.
   - Repository name: `anketa`
   - **Public** ni tanlang (GitHub Pages bepul tarifda faqat ochiq repozitoriyda ishlaydi).
   - **Create repository**.
3. Ochilgan sahifada **uploading an existing file** havolasini bosing.
4. `index.html` va `config.json` fayllarini sudrab tashlang → pastda **Commit changes**.
5. Repozitoriyda **Settings** → chapda **Pages**.
   - Source: **Deploy from a branch**
   - Branch: **main**, papka: **/ (root)** → **Save**.
6. 1–3 daqiqadan keyin sahifa manzili chiqadi:
   `https://<github-username>.github.io/anketa/`

## 2. HR markazini ulash

1. Nomzodlar markazi → **Sozlamalar** → «Anketa sahifasi manzili» ga yuqoridagi manzilni yozing → **Saqlash**.
2. **config.json tayyorlash** tugmasini bosing — fayl ochiq vakansiyalar va HR kontaktlari bilan yaratiladi.
3. GitHub’da repozitoriyga kiring → **Add file → Upload files** → yangi `config.json` ni tashlang → **Commit changes** (eski fayl almashadi).
4. **Havolalar va QR-kodlar** — har bir vakansiya va manba (Telegram kanal, OLX, Instagram, hh.uz) uchun tayyor havola va QR.

## 3. Qachon config.json’ni qayta yuklash kerak

- Yangi vakansiya ochilsa yoki yopilsa.
- HR qo‘shilsa, almashsa yoki o‘chirilsa.
- Kompaniya manzili yoki ish grafigi o‘zgarsa.

`index.html` ni qayta yuklash shart emas — faqat sahifaning o‘zi yangilansagina.

## 4. Anketa qanday keladi

1. Nomzod anketani to‘ldiradi → «Telegram orqali yuborish».
2. HR’ning Telegram chati tayyor xabar bilan ochiladi, nomzod ➤ ni bosadi.
3. HR xabarni to‘liq nusxalaydi → Nomzodlar markazi → **Anketa** tugmasi → joylashtiradi → **Qo‘shish**.
4. Kartochka «Yangi ariza»da paydo bo‘ladi; telefon skriningida anketadagi javoblar oldindan to‘ldirilgan bo‘ladi.

## Muhim

- Anketa sahifasi ma’lumotni hech qayerda saqlamaydi: hamma narsa nomzodning Telegram xabari orqali keladi.
- Anketada shaxsiy ma’lumotlarni qayta ishlashga rozilik belgisi bor. Pasport raqami, sog‘liq kabi ma’lumotlar so‘ralmaydi.
- GitHub repozitoriysi ochiq: unga hech qachon parol, token yoki nomzodlar ro‘yxatini yuklamang.
