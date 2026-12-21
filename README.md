# PixelElectro — الموقع (Website)

ملفات ثابتة (HTML/CSS/JS) بدون Build. ترفع على GitHub ثم Vercel (أو أي استضافة).

## الرفع (مهم)
1. ارفع **كل** محتويات المجلد بنفس ترتيبها على GitHub: `index.html` و`config.js` ومجلدات `js` و`fonts` و`img` و`logos`.
   لو رفعت `index.html` لوحده الموقع هيظهر من غير صور وخطوط وحركة.
2. لازم `index.html` يكون في **جذر** الريبو (مش جوه مجلد فرعي).
3. في Vercel: Framework = Other، Build Command فاضي، Output Directory فاضي.

## الربط بالداش بورد
افتح `config.js` واكتب عنوان الداش بورد: `window.PE_API = "https://your-dashboard.vercel.app";`
وعلى الداش بورد ضيف متغير البيئة `PE_SITE_ORIGIN` بعنوان الموقع. لو سيبته فاضي الموقع يشتغل بمحتواه المدمج.

## الحركة والسكرول
الحركات والسكرول الناعم شغالين افتراضيًا. في آخر الموقع زر صغير "Animations on · Turn off" لإيقافها لمن يحتاج ذلك.

## مهم: رفع الصور / Important: uploading images
- GitHub بيرفض أكتر من **100 ملف في المرة الواحدة** عند الرفع من المتصفح. الموقع فيه حوالي 113 ملف، فارفع على دفعتين (مثلاً: `img` لوحده، وبعدين الباقي) أو استخدم GitHub Desktop.
- بعد النشر افتح `https://موقعك/check.html` — بيفحص كل ملف ويقولك إيه الناقص. لو في ملفات صور ناقصة هتلاقي الموقع فاضي مكان الصور.
- GitHub's web uploader accepts at most 100 files at once; this site has ~113. Upload in two batches or use GitHub Desktop, then open `/check.html` to see any missing file.
