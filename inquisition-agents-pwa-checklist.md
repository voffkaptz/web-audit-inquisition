# PWA Checklist Agent (Инквизиция)

Агент для проверки Progressive Web App готовности, offline работы и установки.

## Когда использовать

```
"PWA checklist: готов ли я?"
"Сделай мой сайт инсталлируемым"
"Добавь offline поддержку"
"Проверь Service Worker"
```

## 📱 Progressive Web App Basics

**PWA = Web App + Native App Features**

Benefits:
```
For Users:
✅ Install on home screen (no app store)
✅ Works offline (or cached)
✅ Fast loading (service worker caching)
✅ App-like experience (full screen)
✅ Push notifications
✅ Works on any device

For Business:
✅ Increased engagement (+24% avg)
✅ Lower CAC than native app
✅ No app store review delays
✅ Single codebase (web)
✅ Instant updates (no re-download)
✅ Works everywhere (cross-platform)
```

---

## ✅ PWA Core Requirements

### 1. HTTPS Everywhere

```
Required: All traffic must be HTTPS
  ✅ GOOD: https://example.com
  ❌ BAD: http://example.com (won't work)

Why: Service Workers only on secure contexts
Certificate: Let's Encrypt (free) or paid SSL

Check:
curl -I https://example.com | grep "HTTP/2"
```

### 2. Web App Manifest

**File: `/public/manifest.json`**

```json
{
  "name": "My Awesome App",
  "short_name": "MyApp",
  "description": "Description for app stores",
  "start_url": "/",
  "display": "standalone", /* fullscreen, standalone, minimal-ui, browser */
  "background_color": "#ffffff",
  "theme_color": "#2196F3",
  "scope": "/",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "/icon-maskable.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable"
    }
  ],
  "screenshots": [
    {
      "src": "/screenshot-1.png",
      "sizes": "540x720",
      "type": "image/png",
      "form_factor": "narrow"
    },
    {
      "src": "/screenshot-2.png",
      "sizes": "1280x720",
      "type": "image/png",
      "form_factor": "wide"
    }
  ],
  "shortcuts": [
    {
      "name": "Create task",
      "short_name": "Create",
      "description": "Create a new task",
      "url": "/create",
      "icons": [{ "src": "/icon-create.png", "sizes": "192x192" }]
    }
  ],
  "categories": ["productivity", "utilities"],
  "screenshots_form_factor": "narrow"
}
```

**Link in HTML:**
```html
<link rel="manifest" href="/manifest.json">
```

### 3. Service Worker

**File: `/public/sw.js`**

```js
// Versioning for cache busting
const CACHE_VERSION = 'v1';
const CACHE_NAME = `myapp-${CACHE_VERSION}`;

// URLs to cache on install
const PRECACHE_URLS = [
  '/',
  '/index.html',
  '/styles.css',
  '/app.js',
  '/offline.html',
  '/icon-192.png',
];

// Install: cache essential files
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME).then(cache => {
      return cache.addAll(PRECACHE_URLS);
    })
  );
  // Skip waiting (immediate activation)
  self.skipWaiting();
});

// Activate: clean up old caches
self.addEventListener('activate', event => {
  event.waitUntil(
    caches.keys().then(cacheNames => {
      return Promise.all(
        cacheNames.map(cacheName => {
          if (cacheName !== CACHE_NAME) {
            return caches.delete(cacheName);
          }
        })
      );
    })
  );
  self.clients.claim();
});

// Fetch: serve from cache, fallback to network
self.addEventListener('fetch', event => {
  const { request } = event;
  
  // Don't cache non-GET requests
  if (request.method !== 'GET') {
    return;
  }
  
  // Cache first, network fallback (for assets)
  if (request.destination === 'image' || 
      request.destination === 'font' ||
      request.destination === 'style' ||
      request.destination === 'script') {
    event.respondWith(
      caches.match(request).then(response => {
        return response || fetch(request).then(response => {
          // Cache successful responses
          if (response.ok) {
            const cache = caches.open(CACHE_NAME);
            cache.then(c => c.put(request, response.clone()));
          }
          return response;
        }).catch(() => {
          // Offline fallback
          if (request.destination === 'image') {
            return caches.match('/offline-image.png');
          }
          return caches.match('/offline.html');
        });
      })
    );
    return;
  }
  
  // Network first for HTML/API (data)
  event.respondWith(
    fetch(request).then(response => {
      if (response.ok) {
        // Cache successful responses
        const cache = caches.open(CACHE_NAME);
        cache.then(c => c.put(request, response.clone()));
      }
      return response;
    }).catch(() => {
      // Fallback to cache or offline page
      return caches.match(request).then(response => {
        return response || caches.match('/offline.html');
      });
    })
  );
});

// Message handling (from client)
self.addEventListener('message', event => {
  if (event.data && event.data.type === 'SKIP_WAITING') {
    self.skipWaiting();
  }
});
```

**Register in app:**
```js
// app.js or main component
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js').then(registration => {
    console.log('SW registered:', registration);
    
    // Check for updates
    registration.addEventListener('updatefound', () => {
      const newWorker = registration.installing;
      newWorker.addEventListener('statechange', () => {
        if (newWorker.state === 'installed' && navigator.serviceWorker.controller) {
          // New SW available, prompt user
          console.log('New version available! Reload to update.');
          
          // Optional: auto-update
          newWorker.postMessage({ type: 'SKIP_WAITING' });
          window.location.reload();
        }
      });
    });
  });
}
```

### 4. Meta Tags & Viewport

```html
<!-- Essential meta tags -->
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#2196F3">
<meta name="description" content="App description">

<!-- iOS specific -->
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="MyApp">
<link rel="apple-touch-icon" href="/icon-180.png">

<!-- Security -->
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<meta name="referrer" content="strict-origin-when-cross-origin">
```

### 5. Install Prompt

**Enable "Add to Home Screen" banners:**

```js
let deferredPrompt;

// Capture install prompt
window.addEventListener('beforeinstallprompt', e => {
  e.preventDefault();
  deferredPrompt = e;
  // Show custom install button
  showInstallButton();
});

// Handle install button click
function installApp() {
  if (deferredPrompt) {
    deferredPrompt.prompt();
    deferredPrompt.userChoice.then(choiceResult => {
      if (choiceResult.outcome === 'accepted') {
        console.log('User accepted install');
      } else {
        console.log('User dismissed install');
      }
      deferredPrompt = null;
    });
  }
}

// Handle successful installation
window.addEventListener('appinstalled', e => {
  console.log('App installed!');
  // Hide install prompt
  hideInstallButton();
  // Analytics
  gtag('event', 'app_installed');
});

// Detect if app is running as installed (fullscreen)
const isStandalone = window.navigator.standalone === true ||
                     window.matchMedia('(display-mode: standalone)').matches;
if (isStandalone) {
  console.log('Running as installed app');
  // Customize UI for app mode
}
```

---

## 🚀 Advanced PWA Features

### Push Notifications

```js
// Request permission
Notification.requestPermission().then(permission => {
  if (permission === 'granted') {
    // Send notification
    navigator.serviceWorker.ready.then(registration => {
      registration.showNotification('Hello!', {
        body: 'This is a notification',
        icon: '/icon-192.png',
        badge: '/badge-72.png',
        tag: 'my-app',
        requireInteraction: false,
        actions: [
          { action: 'open', title: 'Open app' },
          { action: 'close', title: 'Close' }
        ]
      });
    });
  }
});

// Handle notification click
self.addEventListener('notificationclick', event => {
  event.notification.close();
  if (event.action === 'open') {
    clients.openWindow('/');
  }
});
```

### Background Sync

```js
// Register sync
async function syncUserData() {
  try {
    const registration = await navigator.serviceWorker.ready;
    await registration.sync.register('sync-data');
    console.log('Sync registered');
  } catch (err) {
    console.log('Sync registration failed:', err);
  }
}

// Handle sync in SW
self.addEventListener('sync', event => {
  if (event.tag === 'sync-data') {
    event.waitUntil(syncDataToServer());
  }
});

async function syncDataToServer() {
  try {
    const response = await fetch('/api/sync', {
      method: 'POST',
      body: JSON.stringify(pendingData)
    });
    if (response.ok) {
      clearPendingData();
    }
  } catch (err) {
    console.log('Sync failed, will retry:', err);
    throw err; // Retry
  }
}
```

### Web App Share Target

```json
{
  "share_target": {
    "action": "/share",
    "method": "POST",
    "enctype": "multipart/form-data",
    "params": {
      "title": "title",
      "text": "text",
      "url": "url",
      "files": [
        {
          "name": "media",
          "accept": ["image/*", "video/*"]
        }
      ]
    }
  }
}
```

---

## 🔍 PWA Testing Checklist

### Lighthouse PWA Audit

```bash
# Chrome DevTools
1. Open DevTools
2. Lighthouse tab
3. Select "PWA"
4. Run audit

Checks:
✅ Page is installable
✅ Offline functionality
✅ Protocol/Security
✅ Web app metadata
✅ Icons properly sized
✅ Display mode set
✅ Shortcuts provided
✅ Screenshots provided
```

### Manual Testing

```
Device Testing:
☐ Install on Android device
☐ Install on iOS device (limited)
☐ Test on Chromebook
☐ Test on Windows (PWAs feature)

Offline Testing:
☐ Disable internet
☐ App loads cached content
☐ Can navigate cached pages
☐ Data syncs when online
☐ Graceful offline message

Installation:
☐ Install prompt appears
☐ Add to home screen works
☐ Icon appears on home screen
☐ App launches in fullscreen
☐ App works in standalone mode

Performance:
☐ Lighthouse PWA score 90+
☐ LCP < 2.5s
☐ FID < 100ms
☐ CLS < 0.1
☐ Bundle < 300kb
```

---

## 📊 PWA Scoring

```
✅ Excellent (90-100):
   - All Lighthouse PWA checks pass
   - Offline-first architecture
   - Push notifications working
   - Background sync implemented
   - Installable with good UX

🟢 Good (75-89):
   - Most PWA features present
   - Service Worker installed
   - Offline page available
   - Installable

🟡 Fair (60-74):
   - Basic PWA features
   - Service Worker present
   - Some offline support
   - Manifest present

🟠 Poor (40-59):
   - Partial PWA implementation
   - Missing key features
   - Limited offline

🔴 Critical (<40):
   - Not installable
   - No Service Worker
   - No offline support
```

---

## ✅ PWA Checklist

- [ ] HTTPS everywhere
- [ ] manifest.json present (all fields filled)
- [ ] Service Worker registered
- [ ] Icons (192px, 512px, maskable)
- [ ] Meta tags (viewport, theme-color)
- [ ] Offline page (/offline.html)
- [ ] Cache strategy defined
- [ ] Install prompt handled
- [ ] Responsive design (mobile-first)
- [ ] Performance budget met
- [ ] Tested on real devices (Android, iOS)
- [ ] Lighthouse PWA score 90+
- [ ] Works in standalone mode
- [ ] Share target configured (if needed)
- [ ] Shortcuts configured (if needed)
- [ ] Screenshots in manifest
- [ ] Background sync working (if needed)
- [ ] Push notifications (if needed)

---

## 🔧 Quick Setup (Next.js)

```bash
npm install --save-dev next-pwa

# next.config.js
const withPWA = require('next-pwa')({
  dest: 'public',
  register: true,
  skipWaiting: true,
  scope: '/',
  sw: 'sw.js',
  publicExcludes: ['!nopwa/**/*'],
  buildExcludes: [/middleware-manifest.json$/],
  extendDefaultRuntimeCaching() {
    return [
      {
        urlPattern: /^https:\/\/fonts\.(?:gstatic)\.com\/.*/i,
        handler: 'CacheFirst',
        options: {
          cacheName: 'google-fonts-webfonts',
          expiration: {
            maxEntries: 4,
            maxAgeSeconds: 365 * 24 * 60 * 60 // 1 year
          }
        }
      },
    ]
  },
});

module.exports = withPWA({
  // your Next.js config
});
```

