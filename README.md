# 💖 موقع خلود — Love Website

موقع رومانسي عصري بـ React + Vite + Framer Motion.

---

## 🚀 طريقة التشغيل (خطوة بخطوة)

### الخطوة 1: تثبيت Node.js
لازم يكون عندك **Node.js** على جهازك. لو مش متثبت:
- نزّليه من: https://nodejs.org (اختاري نسخة LTS)

### الخطوة 2: فتح المشروع في VS Code
```bash
code .
```
أو افتحي VS Code → File → Open Folder → اختاري مجلد `love-site`

### الخطوة 3: تثبيت المكتبات
افتحي الترمنال في VS Code (Ctrl + `) واكتبي:
```bash
npm install
```
استني شوية لحد ما يخلص (هياخد دقيقة أو اتنين أول مرة).

### الخطوة 4: تشغيل الموقع
```bash
npm run dev
```
هيفتح الموقع تلقائياً على: **http://localhost:3000**

---

## 📸 إضافة الصور

حطّي الـ 4 صور في مجلد `public/images` وسميهم بالظبط:
`photo1.jpg`, `photo2.jpg`, `photo3.jpg`, `photo4.jpg`
(بالإضافة لصورة بروفايل باسم `profile.jpg`)

مفيش أي تعديل تاني مطلوب في الكود — الموقع هياخدهم تلقائي.

---

## 🎬 إضافة الفيديوهات

حطّي الفيديوهين في مجلد `public/video` وسميهم بالظبط:
`our-video1.mp4` و `our-video2.mp4`

---

## 🎵 إضافة الموسيقى

1. حطّي ملف الأغنية (mp3) في: `src/assets/music/`
2. افتحي ملف: `src/components/MusicPlayer.jsx`
3. شيلي التعليق من السطر:
   ```jsx
   import song from '../assets/music/our-song.mp3'
   ```
4. غيّري السطر:
   ```jsx
   const songSrc = null
   ```
   إلى:
   ```jsx
   const songSrc = song
   ```

---

## ✏️ تخصيص الكلام والمحتوى

| الملف | المحتوى |
|------|---------|
| `HeroSection.jsx` | الاسم الكبير + اللقب "خوخة الدلع" + الجملة الأولى |
| `LoveCardsSection.jsx` | الكروت التفاعلية ورسايلها |
| `MessageSection.jsx` | الرسالة الكبيرة |
| `GallerySection.jsx` | تسميات الصور (4 صور) |
| `VideoMessageSection.jsx` | الفيديوهين ورسايلهم |
| `PasswordGate.jsx` | الباسورد (حالياً: 4/4/2008) |
| `MusicPlayer.jsx` | اسم الأغنية |

---

## 🎨 تخصيص الألوان

افتحي أي ملف CSS وغيّري الألوان دي:
- `#ec4899` → الوردي الأساسي
- `#a855f7` → البنفسجي
- `#f472b6` → الوردي الفاتح
- `#0a0a14` → خلفية سوداء غامقة

---

## 📦 رفع الموقع على الإنترنت

```bash
npm run build
```
هيظهرلك مجلد `dist/` ارفعيه على:
- **Netlify** (مجاني): اسحبي مجلد `dist` في netlify.com
- **Vercel** (مجاني): vercel.com
- **GitHub Pages** (مجاني)

---

ربنا يخليكوا لبعض ♥
