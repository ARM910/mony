<div dir="rtl">

# خطوات التشغيل
1. من console.firebase.google.com أنشئ مشروعاً، ثم أضف تطبيق Web وانسخ إعداداته مكان `firebaseConfig` في `index.html`.
2. Authentication ← Sign-in method ← فعّل Email/Password، ثم من Users أضف حسابك وانسخ الـ UID.
3. Firestore Database ← Create database (Production mode) ← تبويب Rules: الصق محتوى `firestore.rules` واضغط Publish.
4. في Data أنشئ مجموعة `users`، ووثيقة اسمها هو الـ UID، وفيها `name` (اسمك) و `role` = `admin`.
5. للنشر: ضع `index.html` و`logo.jpg` في مجلد `public`، ثم `npm i -g firebase-tools` و `firebase login` و `firebase init hosting` (لا توافق على استبدال index.html) و `firebase deploy`.
6. على الأندرويد افتح الرابط في Chrome ثم "إضافة إلى الشاشة الرئيسية".

## جرّب قبل الاعتماد
لاعب تجريبي، اشتراك بدفعة جزئية، إكمال الدفعة، طباعة الإيصال، ثم دخول بحساب موظف. يفضّل عمل التجربة في مشروع Firebase منفصل، لأن السجلات المالية لا تُحذف من التطبيق.
</div>
