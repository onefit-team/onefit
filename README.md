# 🏋️ OneFit Terminal App (Dart)

## 📌 Loyiha haqida

**OneFit** — bu **pure Dart (Flutter emas)** asosida yaratilgan terminal ilova bo‘lib, foydalanuvchiga sport klub tanlash, sport turini ko‘rish, tarif tanlash va jadvalni ko‘rish imkonini beradi.

Ilova quyidagi oqim asosida ishlaydi:

```
Kirish → Viloyat → Klublar → Sport turlari
       → Batafsil → Narxlar → Jadval → Profil
```

---

## 🎯 Loyiha maqsadi

* Dart’da terminal ilova qurishni o‘rganish
* Modular arxitektura yaratish
* JSON bilan ishlashni o‘rganish
* Real loyiha strukturasini shakllantirish
* GitHub + Jira workflow bilan ishlash

---

## 🧱 Loyiha strukturasi

```
onefit/
├── main.dart
├── pubspec.yaml
├── assets/
│   └── data/
│       ├── regions.json
│       ├── clubs.json
│       ├── sports.json
│       ├── schedule.json
│       └── subscriptions.json
└── lib/
    ├── models/models.dart
    ├── services/data_service.dart
    └── screens/
        ├── ui_helper.dart
        ├── screen_kirish.dart
        ├── screen_viloyat.dart
        ├── screen_klublar.dart
        ├── screen_sport.dart
        ├── screen_batafsil.dart
        ├── screen_narxlar.dart
        ├── screen_jadval.dart
        └── screen_profil.dart
```

---

## ⚙️ Ishga tushirish

```bash
dart run main.dart
```

---

## 🧠 Arxitektura tushuntirish

### 🔹 main.dart

**Vazifasi:**

* dastur boshlanish nuqtasi
* barcha ekranlarni ketma-ket boshqaradi

```dart
Future<void> main() async {
  final dataService = DataService();
  final data = await dataService.loadAppData();
}
```

👉 Nega shunday yozilgan?

* barcha ma’lumotlar boshida yuklanadi
* keyin screenlarga uzatiladi

---

### 🔹 models.dart

**Vazifasi:**

* JSON ma’lumotlarni Dart objectga aylantirish

```dart
factory Region.fromJson(Map<String, dynamic> json)
```

👉 Nega kerak?

* JSON → object qilish uchun
* kodni toza va type-safe qilish uchun

---

### 🔹 data_service.dart

**Vazifasi:**

* JSON fayllarni o‘qish
* Dart objectlarga aylantirish

```dart
final file = File('assets/data/regions.json');
final content = await file.readAsString();
final data = jsonDecode(content);
```

### 📚 Ishlatilgan kutubxonalar:

#### `dart:io`

👉 Fayl o‘qish uchun

#### `dart:convert`

👉 JSON parsing uchun

---

### 🔹 ui_helper.dart

**Vazifasi:**

* terminal interfeysni boshqarish

```dart
static int askInt(String label)
```

👉 Nega kerak?

* input validation qilish uchun
* kodni qayta ishlatish uchun

---

## 📱 SCREENLAR

---

### 🔹 screen_kirish.dart

**Nima qiladi:**

* foydalanuvchidan ism, familiya, yosh oladi

👉 while ishlatilgan sababi:

* noto‘g‘ri input bo‘lsa qayta so‘rash

---

### 🔹 screen_viloyat.dart

**Nima qiladi:**

* viloyat tanlash

```dart
UIHelper.chooseFromList
```

👉 reusable function ishlatilgan

---

### 🔹 screen_klublar.dart

**Nima qiladi:**

* tanlangan viloyat bo‘yicha klub chiqaradi

```dart
clubs.where((c) => c.regionId == regionId)
```

👉 filter qilish uchun

---

### 🔹 screen_sport.dart

**Nima qiladi:**

* klub ichidagi sportlarni chiqaradi

---

### 🔹 screen_batafsil.dart

**Nima qiladi:**

* sport haqida ma’lumot beradi

---

### 🔹 screen_narxlar.dart

**Nima qiladi:**

* tariflarni chiqaradi
* foydalanuvchi tanlaydi

---

### 🔹 screen_jadval.dart

**Nima qiladi:**

* mashg‘ulot jadvalini chiqaradi

---

### 🔹 screen_profil.dart

**Nima qiladi:**

* barcha tanlovlarni jamlab chiqaradi

---

## 🔄 Navigation (MUHIM)

Har bir screen’da:

```
0 → Chiqish
9 → Orqaga
```

👉 bu UX uchun qo‘shilgan

---

## 📊 JSON qatlam

### regions.json

👉 viloyatlar

### clubs.json

👉 klublar

### sports.json

👉 sport turlari

### subscriptions.json

👉 tariflar

### schedule.json

👉 mashg‘ulot jadvali

---

## 🧠 Nega JSON ishlatildi?

* backend yo‘q → mock data sifatida
* test qilish oson
* keyin API bilan almashtirish mumkin

---

## 🔗 GitHub + Jira workflow

Commit yozishda:

```bash
git commit -m "KAN-4 main.dart yaratildi"
```

👉 Jira bilan bog‘lanadi

---

## 🚀 Keyingi rivojlantirish

* Navigation systemni yaxshilash
* Search qo‘shish
* Logging qo‘shish
* Flutter UI qilish
* API bilan ulash

---

## 📌 Xulosa

Bu loyiha:

✔ pure Dart
✔ modular structure
✔ JSON based
✔ terminal UI
✔ professional workflow

---

## 👩‍💻 Muallif

OneFit Team 🚀
