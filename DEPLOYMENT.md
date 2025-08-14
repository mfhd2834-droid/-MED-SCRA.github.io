# دليل النشر

## 📋 نظرة عامة

هذا الدليل يوضح كيفية نشر موقع إحصائيات الهلال الأحمر على منصات مختلفة مع ضمان الأمان والأداء الأمثل.

## 🚀 خيارات النشر

### 1. Vercel (موصى به)

#### المزايا:
- نشر سريع وسهل
- دعم ممتاز لـ React و Vite
- CDN عالمي
- SSL مجاني
- نطاقات مخصصة

#### خطوات النشر:

1. **تثبيت Vercel CLI**
```bash
npm i -g vercel
```

2. **تسجيل الدخول**
```bash
vercel login
```

3. **النشر**
```bash
vercel
```

4. **إعداد متغيرات البيئة**
```bash
vercel env add VITE_CONVEX_URL
vercel env add CONVEX_DEPLOYMENT
```

5. **النشر للإنتاج**
```bash
vercel --prod
```

### 2. Netlify

#### خطوات النشر:

1. **تثبيت Netlify CLI**
```bash
npm i -g netlify-cli
```

2. **بناء المشروع**
```bash
npm run build
```

3. **النشر**
```bash
netlify deploy --prod --dir=dist
```

4. **إعداد متغيرات البيئة في لوحة التحكم**

### 3. GitHub Pages

#### خطوات النشر:

1. **إنشاء workflow في `.github/workflows/deploy.yml`**
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '18'
        
    - name: Install dependencies
      run: npm install
      
    - name: Build
      run: npm run build
      env:
        VITE_CONVEX_URL: ${{ secrets.VITE_CONVEX_URL }}
        
    - name: Deploy
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./dist
```

### 4. Firebase Hosting

#### خطوات النشر:

1. **تثبيت Firebase CLI**
```bash
npm i -g firebase-tools
```

2. **تسجيل الدخول**
```bash
firebase login
```

3. **إعداد المشروع**
```bash
firebase init hosting
```

4. **النشر**
```bash
npm run build
firebase deploy
```

## ⚙️ إعداد Convex للإنتاج

### 1. إنشاء deployment للإنتاج

```bash
npx convex deploy --prod
```

### 2. إعداد متغيرات البيئة

في لوحة تحكم Convex:
1. اذهب إلى Settings
2. اختر Environment Variables
3. أضف المتغيرات المطلوبة

### 3. إعداد النطاقات المسموحة

في إعدادات Convex، أضف نطاق موقعك إلى قائمة النطاقات المسموحة.

## 🔒 إعدادات الأمان للإنتاج

### 1. متغيرات البيئة الآمنة

```env
# Production Environment Variables
VITE_CONVEX_URL=https://your-production-convex-url
CONVEX_DEPLOYMENT=your-production-deployment
NODE_ENV=production
```

### 2. إعدادات HTTPS

تأكد من تفعيل HTTPS على جميع المنصات:

**Vercel:** تلقائي
**Netlify:** تلقائي  
**Firebase:** تلقائي
**GitHub Pages:** يتطلب إعداد يدوي

### 3. إعدادات الأمان الإضافية

```javascript
// vite.config.ts
export default defineConfig({
  // ... other config
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          convex: ['convex/react']
        }
      }
    }
  },
  server: {
    headers: {
      'X-Frame-Options': 'DENY',
      'X-Content-Type-Options': 'nosniff',
      'Referrer-Policy': 'strict-origin-when-cross-origin'
    }
  }
})
```

## 📊 مراقبة الأداء

### 1. إعداد Analytics

```typescript
// src/analytics.ts
export const trackEvent = (eventName: string, properties?: any) => {
  if (typeof window !== 'undefined' && window.gtag) {
    window.gtag('event', eventName, properties);
  }
};
```

### 2. مراقبة الأخطاء

```typescript
// src/errorTracking.ts
export const logError = (error: Error, context?: string) => {
  console.error(`Error in ${context}:`, error);
  
  // إرسال إلى خدمة مراقبة الأخطاء
  if (process.env.NODE_ENV === 'production') {
    // Sentry, LogRocket, etc.
  }
};
```

## 🔧 تحسين الأداء

### 1. تحسين البناء

```json
{
  "scripts": {
    "build": "vite build",
    "build:analyze": "vite build --mode analyze",
    "preview": "vite preview"
  }
}
```

### 2. ضغط الملفات

```javascript
// vite.config.ts
import { defineConfig } from 'vite'
import { compression } from 'vite-plugin-compression'

export default defineConfig({
  plugins: [
    compression({
      algorithm: 'gzip'
    })
  ]
})
```

### 3. تحسين الصور

```javascript
// vite.config.ts
import { defineConfig } from 'vite'
import { imageOptimize } from 'vite-plugin-imagemin'

export default defineConfig({
  plugins: [
    imageOptimize({
      gifsicle: { optimizationLevel: 7 },
      mozjpeg: { quality: 80 },
      pngquant: { quality: [0.65, 0.8] }
    })
  ]
})
```

## 🌐 إعداد النطاق المخصص

### Vercel
```bash
vercel domains add your-domain.com
```

### Netlify
1. اذهب إلى Domain settings
2. أضف النطاق المخصص
3. اتبع تعليمات DNS

### Cloudflare (موصى به للأمان الإضافي)
1. أضف موقعك إلى Cloudflare
2. غيّر nameservers
3. فعّل SSL/TLS
4. اضبط قواعد الأمان

## 📋 قائمة مراجعة ما قبل النشر

### ✅ الكود
- [ ] اختبار جميع الوظائف
- [ ] مراجعة الكود للثغرات الأمنية
- [ ] تحديث التبعيات
- [ ] إزالة console.log من الإنتاج

### ✅ الإعدادات
- [ ] إعداد متغيرات البيئة
- [ ] تفعيل HTTPS
- [ ] إعداد النطاق المخصص
- [ ] اختبار الأداء

### ✅ الأمان
- [ ] مراجعة صلاحيات المستخدمين
- [ ] تفعيل سجل المراجعة
- [ ] اختبار المصادقة
- [ ] فحص الثغرات الأمنية

### ✅ المراقبة
- [ ] إعداد Analytics
- [ ] إعداد مراقبة الأخطاء
- [ ] إعداد تنبيهات الأداء
- [ ] اختبار النسخ الاحتياطية

## 🆘 استكشاف الأخطاء

### مشاكل شائعة:

1. **خطأ في متغيرات البيئة**
```bash
# التحقق من المتغيرات
echo $VITE_CONVEX_URL
```

2. **مشاكل في البناء**
```bash
# مسح cache وإعادة البناء
rm -rf node_modules dist .convex
npm install
npm run build
```

3. **مشاكل في Convex**
```bash
# إعادة نشر Convex
npx convex deploy --prod
```

## 📞 الدعم

في حالة مواجهة مشاكل:

1. راجع سجلات الأخطاء
2. تحقق من إعدادات DNS
3. اتصل بفريق الدعم: support@redcrescent.org.sa

---

**ملاحظة:** تأكد من اختبار النشر في بيئة staging قبل النشر للإنتاج.
