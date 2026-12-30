# نظام إدارة الشركة

## تركيبه على حساب جديد
1. أنشئ مشروع Supabase جديد وفارغ، وفعّل "Grant API access to new tables automatically".
2. SQL Editor: الصق `database/setup.sql` كله واضغط Run (مرة واحدة، على قاعدة فارغة فقط).
3. في `config.js` ضع رابط المشروع ومفتاح Publishable الجديدين.
4. Authentication > Users > Add user: إيميلك وباسورد قوي مع Auto Confirm User.
5. SQL Editor: `update profiles set is_admin = true where email = 'إيميلك';`
6. Authentication > Sign In / Providers: أغلق "Allow new users to sign up" واترك Email مفعّلاً.
7. GitHub: repository جديد، ارفع الملفات كلها، ثم Settings > Pages > main.
8. Authentication > URL Configuration: ضع رابط GitHub Pages في Site URL.

## ملاحظات
- لا تشغّل setup.sql على قاعدة البيانات الحالية.
- البيانات والموظفين والصور لا تنتقل مع الكود.
- لا تضع أبداً المفتاح السري (sb_secret) في أي ملف.
