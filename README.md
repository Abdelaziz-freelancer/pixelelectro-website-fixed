# PixelElectro — الموقع (نسخة الملف الواحد / single-file build)

كل الصور والخطوط والمكتبات (GSAP / ScrollTrigger / Lenis) **جوه `index.html` نفسه**. مفيش مجلدات صور ولا js، فمستحيل حاجة تتنسى في الرفع.

## الرفع / Upload
1. على GitHub: احذف كل الملفات القديمة في الريبو (مهم، عشان مفيش ملفات قديمة تتلخبط).
2. ارفع **ملفين بس**: `index.html` و `config.js`.
3. Vercel: Framework = Other، من غير Build Command. اعمل Redeploy.
4. افتح الموقع بـ Ctrl+F5 عشان تتخطى الكاش القديم.

Upload only `index.html` and `config.js` (delete the old files first), redeploy on Vercel, then hard-refresh.

## ربط الداش بورد
افتح `config.js` وغيّر: `window.PE_API = "https://رابط-الداش.vercel.app";` (سيبه فاضي لو مش متوصل).

## الأنيميشن
الأنيميشن والسكرول الناعم شغالين دايمًا. في زرار في الفوتر لإيقافهم.
