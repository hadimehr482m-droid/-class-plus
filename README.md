# کلاس‌پلاس (CLASS PLUS)

این پوشه نسخه آغازین رابط وب کلاس‌پلاس است؛ برای اجرای کامل به تنظیمات Supabase و میزبانی وب نیاز دارد.

## اتصال Supabase
1. فایل `.env.example` را به `.env.local` تغییر نام دهید.
2. مقدار `NEXT_PUBLIC_SUPABASE_URL` را با Project URL جایگزین کنید.
3. مقدار `NEXT_PUBLIC_SUPABASE_ANON_KEY` را با Publishable key یا anon public key جایگزین کنید.
4. کلید `service_role` یا secret key را هرگز در مرورگر یا این فایل قرار ندهید.

## اجرا در محیط توسعه
```bash
npm install
npm run dev
```

این نسخه فقط صفحه ورود و اتصال اولیه Supabase را دارد. پنل‌های مدیر/معلم/دانش‌آموز، تماس صوتی‌وتصویری، تخته زنده، پیام‌رسانی، PDF و تکالیف هنوز به رابط کاربری و منطق کامل نیاز دارند.
