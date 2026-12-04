# Firebase ulash (natijalar barcha qurilmalarda umumiy bo'lishi uchun)

Firebase ulanmasa, sayt **faqat shu qurilmada** ishlaydi. Firebase ulangandan keyin:
- o'qituvchi barcha o'quvchilarning natijalarini o'z kompyuteridan ko'radi;
- o'qituvchi qo'shgan mavzu, test va formulalar hamma o'quvchida chiqadi;
- sinf paroli va o'quvchilar hisoblari (shaxsiy login va parol) hamma qurilmada ishlaydi.

Firebase'ning bepul tarifi (Spark) bitta maktab uchun yetarli.

## 1. Loyiha yaratish
1. https://console.firebase.google.com saytiga Google akkaunt bilan kiring.
2. **Add project** → nom bering (masalan `fizika-platforma`) → Google Analytics shart emas.

## 2. Veb-ilova qo'shish
1. Loyiha sahifasida **</>** (Web) belgisini bosing → nom bering → **Register app**.
2. Ekranda `const firebaseConfig = { apiKey: ..., authDomain: ..., projectId: ..., appId: ... }` chiqadi.
3. `index.html` faylini oching va shu qatorni toping:
   ```js
   const FIREBASE=null;
   ```
   Uni quyidagicha o'zgartiring (qiymatlarni o'zingiznikidan ko'chiring):
   ```js
   const FIREBASE={apiKey:"AIza...",authDomain:"fizika-platforma.firebaseapp.com",projectId:"fizika-platforma",appId:"1:...:web:..."};
   ```
   `apiKey` maxfiy emas: uni sahifada ochiq turishi normal. Himoyani pastdagi qoidalar ta'minlaydi.

## 3. O'qituvchi hisobi
1. Chap menyu: **Build → Authentication → Get started**.
2. **Sign-in method** → **Email/Password** → yoqing (Enable) → Save.
3. Shu yerda **Anonymous** usulini ham yoqing (Enable) → Save.
   Bu «umumiy sinf paroli» rejimida o'quvchilarni xavfsiz kiritish uchun kerak. Usiz test topshirib bo'lmaydi.
4. **Users** → **Add user** → o'qituvchi emaili va parolini yozing.
   Kirishda shu email va parol ishlatiladi.

O'quvchilar hisoblarini o'qituvchi saytning o'zida yaratadi (**Sozlamalar → O'quvchi hisoblari**).
Ular Firebase'da `...@students.example.com` ko'rinishidagi ichki email bilan saqlanadi. Bu manzillarga xat yuborilmaydi.

## 4. Ma'lumotlar bazasi
1. **Build → Firestore Database → Create database** → joylashuv: `eur3` (Yevropa) → **production mode**.
2. **Rules** yorlig'iga o'ting, borini o'chirib, quyidagini qo'ying.
   `ustoz@example.com` o'rniga 3-qadamdagi o'qituvchi emailini yozing. Keyin **Publish** bosing.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isTeacher() {
      return request.auth != null && request.auth.token.email == 'ustoz@example.com';
    }
    function mode() {
      return get(/databases/$(database)/documents/meta/cfg).data.get('mode', 'class');
    }
    function account() {
      return get(/databases/$(database)/documents/accounts/$(request.auth.uid)).data;
    }
    function activeStudent() {
      return request.auth != null
        && exists(/databases/$(database)/documents/accounts/$(request.auth.uid))
        && account().on == true;
    }

    // Mavzular, testlar, formulalar va sozlamalar: hamma o'qiydi, faqat o'qituvchi yozadi
    match /meta/{doc} {
      allow read: if true;
      allow write: if isTeacher();
    }
    // Login -> ichki email (faqat aniq login bo'yicha o'qiladi, ro'yxatini olib bo'lmaydi)
    match /logins/{login} {
      allow get: if true;
      allow write: if isTeacher();
    }
    // O'quvchi hisoblari
    match /accounts/{uid} {
      allow read: if isTeacher() || (request.auth != null && request.auth.uid == uid);
      allow write: if isTeacher();
    }
    // Test natijalari
    match /results/{id} {
      allow create: if request.auth != null
                    && request.resource.data.keys().hasOnly(['id','k','n','f','c','s','t','tid','tn','ts','uid'])
                    && request.resource.data.s is int && request.resource.data.t is int
                    && request.resource.data.s <= request.resource.data.t
                    && (mode() != 'personal'
                        || (activeStudent()
                            && request.resource.data.uid == request.auth.uid
                            && request.resource.data.k == account().k));
      allow read, delete: if isTeacher();
    }
    // O'quvchilar ro'yxati (oxirgi kirish vaqti)
    match /students/{id} {
      allow create, update: if request.auth != null
                            && request.resource.data.keys().hasOnly(['k','n','f','c','ts'])
                            && (mode() != 'personal' || (activeStudent() && id == account().k));
      allow read, delete: if isTeacher();
    }
  }
}
```

## 5. Tekshirish
1. Saytni hostingga qayta yuklang (masalan, Netlify'ga yangi `index.html`).
2. O'qituvchi sifatida email va parol bilan kiring. Birinchi kirishda standart mavzu, test va formulalar bazaga avtomatik yoziladi.
3. **Sozlamalar** bo'limida kirish usulini tanlang:
   - **Umumiy sinf paroli** – sinf parolini o'rnating;
   - **Shaxsiy login va parol** – avval o'quvchilar ro'yxatini kiritib hisob yarating, loginlar kartochkasini chop eting.
4. Boshqa telefondan o'quvchi bo'lib kiring va test topshiring. Natija o'qituvchi sahifasida darhol chiqishi kerak.

## Cheklovlar
- **Umumiy sinf paroli** usulida parol brauzerda tekshiriladi. Dasturlashni biladigan o'quvchi soxta natija yubora olishi mumkin.
  **Shaxsiy login** usulida natijani faqat haqiqiy hisob egasi va faqat o'z nomidan yubora oladi.
- Firebase bir soatda bitta manzildan ~100 tadan ortiq hisob yaratishga ruxsat bermasligi mumkin. Katta ro'yxatni sinflarga bo'lib kiriting.
- Hisob o'chirilsa yoki yangi parol berilsa, eski kirish ma'lumoti ishlamay qoladi. Firebase Authentication'dagi eski yozuv qolib ketadi, lekin u zararsiz.
- O'quvchi o'z natijalarini faqat test topshirgan qurilmasida ko'radi.
