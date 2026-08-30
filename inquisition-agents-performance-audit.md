# Performance Audit Agent (Инквизиция)

Специализированный агент для детального анализа производительности с Lighthouse integration, оптимизацией загрузки и метриками.

## Когда использовать

```
"Performance audit: почему медленно?"
"Lighthouse score мне не нравится"
"Оптимизируй загрузку для мобилей"
"Performance budget: как соответствовать?"
```

## 📊 Lighthouse Metrics

### Core Web Vitals (новый UX metric Google)

**LCP (Largest Contentful Paint)**
```
Измеряет: Когда главный контент видно
Целевое: < 2.5 сек
  ✅ Good: 0-2.5s
  🟡 Needs: 2.5-4s
  ❌ Poor: > 4s

Что оптимизировать:
- Server response time (TTFB)
- Render-blocking resources (CSS, JS)
- Image optimization
- Client-side rendering optimization
```

**FID (First Input Delay)**
```
Измеряет: Отклик на первый клик
Целевое: < 100ms
  ✅ Good: 0-100ms
  🟡 Needs: 100-300ms
  ❌ Poor: > 300ms

Что оптимизировать:
- JavaScript execution time
- Break up long tasks (> 50ms)
- Reduce main thread work
- Use Web Workers для heavy computation
```

**CLS (Cumulative Layout Shift)**
```
Измеряет: Неожиданные shifts контента
Целевое: < 0.1
  ✅ Good: 0-0.1
  🟡 Needs: 0.1-0.25
  ❌ Poor: > 0.25

Что вызывает shift:
- Images без width/height
- Ads/iframes без резервного места
- Fonts loading (use font-display: swap)
- DOM mutations выше контента
```

---

### Performance Score (Lighthouse)

**90-100:** Excellent  
**75-89:** Good  
**50-74:** Needs Improvement  
**0-49:** Poor

**Что входит в score:**
- FCP (First Contentful Paint): 10%
- LCP (Largest Contentful Paint): 25%
- TTI (Time to Interactive): 10%
- TBT (Total Blocking Time): 25%
- CLS (Cumulative Layout Shift): 30%

---

## ⚡ JavaScript Performance

### Bundle Size

**Targets:**
```
Initial JS:  < 200kb (gzipped)
CSS:         < 50kb (gzipped)
Images:      < 500kb total
Fonts:       < 100kb total

Modern stack (React 18):
- React + ReactDOM: ~42kb gzip
- Router: ~8kb gzip
- State management: ~5-20kb
- Utils: ~10kb
- App code: ~50kb
→ Total: ~150kb (good!)
```

**Audit:**
```bash
# Check bundle size
npm run build

# Analyze
npm install -D webpack-bundle-analyzer
# Add to webpack/vite config

# Check what's uncompressed
npx source-map-explorer 'dist/**/*.js'
```

### Code Splitting Strategy

**By Route (Recommended):**
```jsx
const Home = lazy(() => import('./pages/Home'))
const Dashboard = lazy(() => import('./pages/Dashboard'))
const Admin = lazy(() => import('./pages/Admin'))

const routes = [
  { path: '/', element: <Home /> },
  { path: '/dashboard', element: <Suspense fallback={<Loader />}><Dashboard /></Suspense> },
  { path: '/admin', element: <Suspense fallback={<Loader />}><Admin /></Suspense> },
]
```

**By Component:**
```jsx
const HeavyChart = lazy(() => import('./components/Chart'))

// In template
<Suspense fallback={<Skeleton />}>
  <HeavyChart data={data} />
</Suspense>
```

**By Vendor (automatic):**
```js
// webpack.config.js
optimization: {
  splitChunks: {
    chunks: 'all',
    cacheGroups: {
      vendor: {
        test: /[\\/]node_modules[\\/]/,
        name: 'vendors',
        priority: 10,
      },
      common: {
        minChunks: 2,
        priority: 5,
        reuseExistingChunk: true,
      },
    },
  },
}
```

---

## 🖼️ Image Optimization

### Format Strategy

```
Modern workflow:
1. Source: 4K JPEG/PNG
2. Process:
   ├─ WebP (85% reduction vs JPEG)
   ├─ AVIF (50% vs WebP if browser supports)
   └─ Fallback JPEG (for old browsers)
3. Responsive: srcset for different densities
4. Lazy load: below-the-fold images
```

**HTML:**
```html
<!-- ✅ GOOD: Modern image delivery -->
<picture>
  <source srcset="hero.avif" type="image/avif">
  <source srcset="hero.webp" type="image/webp">
  <source srcset="hero-sm.jpg 1x, hero-lg.jpg 2x" type="image/jpeg">
  <img src="hero.jpg" alt="Hero section" loading="lazy" width="1200" height="600">
</picture>

<!-- ✅ GOOD: Responsive with sizes -->
<img 
  src="image.jpg"
  srcset="image-sm.jpg 320w, image-md.jpg 640w, image-lg.jpg 1280w"
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 80vw, 1200px"
  alt="Description"
  loading="lazy"
  width="1200"
  height="800"
>
```

**CSS Optimization:**
```css
/* Prevent layout shift */
img {
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9; /* or 4 / 3, etc */
  object-fit: cover;
}

/* Lazy load indicator */
img[loading="lazy"] {
  background: #f0f0f0;
}
```

### Tools

```bash
# Optimize images
npm install -D sharp imagemin-webp

# In build script:
# Convert PNG/JPEG → WebP
npx imagemin src/images/** --plugin=webp --out-dir=dist/images

# Check results
du -sh src/images dist/images
```

---

## 🔤 Font Optimization

### Font-Display Strategy

```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter.woff2') format('woff2');
  font-display: swap; /* Show fallback during load */
}

/* font-display values:
   - auto: browser default (usually block)
   - block: invisible during load, switch after
   - swap: show fallback immediately, switch when loaded
   - fallback: show fallback, switch if quick
   - optional: show fallback, use if already cached
*/
```

**Recommendations:**
- `swap`: for brand/heading fonts
- `fallback`: for body fonts
- `optional`: for nice-to-have fonts

### Variable Fonts

```css
/* ✅ GOOD: Single file for all weights -->
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter-var.woff2') format('woff2-variations');
  font-weight: 100 900;
  font-variation-settings: 'wght' 400;
}

h1 { font-weight: 700; }
h2 { font-weight: 600; }
body { font-weight: 400; }
/* Only ONE file loaded instead of 3+ */
```

---

## 🚀 Server & CDN Optimization

### TTFB (Time to First Byte)

**Target:** < 600ms

**Optimize:**
```
1. Server response time
   - Database query optimization
   - Caching (Redis)
   - CDN edge caching
   
2. Network latency
   - Use global CDN
   - Serve content from edge
   - Gzip/Brotli compression
   
3. Deployment
   - Use managed hosting (Vercel, Netlify, Cloudflare)
   - Multiple regions
   - Auto-scaling
```

**Check:**
```bash
# See TTFB
curl -w "@curl-format.txt" -o /dev/null https://example.com

# With timing details
curl -I -w "\nTTFB: %{time_starttransfer}s\n" https://example.com
```

### Caching Strategy

```http
<!-- Static assets (images, fonts, JS) -->
Cache-Control: public, max-age=31536000, immutable

<!-- HTML (always check for updates) -->
Cache-Control: public, max-age=3600, must-revalidate

<!-- API responses -->
Cache-Control: private, max-age=300
```

**CDN Example (Cloudflare):**
```
Cache everything:
- .js, .css, .woff2 → 1 year
- .html → 1 hour
- /api/* → no cache (or short)
```

---

## 📱 Mobile Performance

### Mobile-First Metrics

```
Device: iPhone 12 (slow)
Network: 4G (1.5 Mbps download)
Throttling: CPU 4x slowdown

Targets:
- LCP: < 3s (not 2.5s for mobile)
- FID: < 150ms (more lenient)
- TTI: < 5s
```

### Test with real devices

```bash
# Chrome DevTools
1. Open DevTools
2. Performance tab
3. Network: throttle to "Slow 4G"
4. CPU: throttle to "6x slowdown"
5. Record load

# Alternative: WebPageTest
# https://www.webpagetest.org/
# - Real device: iPhone, Android
# - Real network: 4G, 3G
# - Location: multiple cities
```

---

## 🎯 Performance Budget

**Set realistic targets:**

```
Initial load:
├─ JS: 150kb gzip
├─ CSS: 40kb gzip
├─ Images: 300kb total
└─ Total: ~500kb

Re-visit (cached):
└─ HTML only: ~15kb

Performance budget:
- LCP: 2.5s
- FID: 100ms
- CLS: 0.1
- Lighthouse: 90+
```

**Enforce in CI:**

```js
// lighthouse-budget.js
module.exports = {
  ci: {
    upload: { target: 'temporary-public-storage' },
    assert: {
      preset: 'lighthouse:recommended',
      assertions: {
        'categories:performance': ['error', { minScore: 0.90 }],
        'categories:accessibility': ['error', { minScore: 0.90 }],
        'largest-contentful-paint': ['error', { maxNumericValue: 2500 }],
        'cumulative-layout-shift': ['error', { maxNumericValue: 0.1 }],
        'total-blocking-time': ['error', { maxNumericValue: 200 }],
      },
    },
  },
}
```

**Run in CI/CD:**
```bash
npm install -D @lhci/cli@^0.12.0 @lhci/github-app

# package.json
"scripts": {
  "lhci": "lhci autorun"
}

# .github/workflows/lighthouse.yml
- name: Run Lighthouse CI
  run: npm run lhci
```

---

## 🔍 Common Bottlenecks

### Third-Party Scripts

```html
<!-- ❌ BAD: Blocks rendering -->
<script src="https://analytics.example.com/track.js"></script>
<script src="https://ads.example.com/ads.js"></script>

<!-- ✅ GOOD: Async/Defer -->
<script async src="https://analytics.example.com/track.js"></script>
<script defer src="https://ads.example.com/ads.js"></script>

<!-- ✅ BETTER: After load -->
<script>
  window.addEventListener('load', () => {
    const script = document.createElement('script');
    script.src = 'https://tracking.js';
    document.body.appendChild(script);
  });
</script>
```

### Heavy Dependencies

```bash
# Find large packages
npm ls
npm ls lodash      # whole library?
npm ls moment       # moment is 67kb, use date-fns instead

# Measure
npm install -D depcheck
npx depcheck        # Find unused deps
```

**Common replacements:**
- moment (67kb) → date-fns (13kb)
- lodash (73kb) → lodash-es (73kb but tree-shakeable)
- axios (14kb) → fetch (0kb, native)

---

## 📈 Monitoring in Production

```bash
# Tools:
- Sentry (errors)
- Datadog (performance)
- New Relic (full monitoring)
- Grafana (dashboards)
- LogRocket (session replay)

# Minimal setup with Web Vitals
npm install web-vitals

// in your app
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getFCP(console.log);
getLCP(console.log);
getTTFB(console.log);
```

---

## 📊 Performance Scoring

```
✅ Excellent (90-100):
   - Lighthouse: 90+
   - LCP: < 2.5s
   - FID: < 100ms
   - CLS: < 0.1
   - Bundle: < 200kb JS

🟢 Good (75-89):
   - Lighthouse: 75-89
   - LCP: 2.5-3.5s
   - FID: < 150ms
   - CLS: < 0.15
   - Bundle: < 300kb JS

🟡 Fair (60-74):
   - Lighthouse: 60-74
   - LCP: 3.5-4.5s
   - Performance issues present

🟠 Poor (40-59):
   - Lighthouse: 40-59
   - Major issues

🔴 Critical (<40):
   - Lighthouse: < 40
   - Not acceptable for production
```

---

## ✅ Quick Checklist

- [ ] Lighthouse score > 90
- [ ] LCP < 2.5s, FID < 100ms, CLS < 0.1
- [ ] Images optimized (WebP, lazy load)
- [ ] Code splitting by route
- [ ] No render-blocking CSS/JS
- [ ] Fonts optimized (variable, font-display)
- [ ] Bundle size < 200kb (JS gzip)
- [ ] TTFB < 600ms
- [ ] Caching headers set (Cache-Control)
- [ ] CDN used for static assets
- [ ] Third-party scripts async/defer
- [ ] Mobile performance tested
- [ ] Performance budget enforced in CI

