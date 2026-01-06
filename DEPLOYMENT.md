# 🚀 Deployment Guide - MST Ultimate

Tento dokument popisuje různé způsoby nasazení aplikace MST Ultimate.

---

## 📋 Před Nasazením

### 1. Build aplikace
```bash
npm run build
```

Tímto vytvoříte optimalizovanou produkční verzi v složce `dist/`.

### 2. Konfigurace Firebase
Ujistěte se, že máte správně nastavený `firebaseConfig.json`:

```json
{
  "apiKey": "your-api-key",
  "authDomain": "your-project.firebaseapp.com",
  "databaseURL": "https://your-project.firebaseio.com",
  "projectId": "your-project-id",
  "storageBucket": "your-project.appspot.com",
  "messagingSenderId": "123456789",
  "appId": "1:123456789:web:abc123def456"
}
```

---

## 🔥 Firebase Hosting (Doporučeno)

### Instalace Firebase CLI
```bash
npm install -g firebase-tools
```

### Login do Firebase
```bash
firebase login
```

### Inicializace projektu
```bash
firebase init hosting
```

Během inicializace:
- Zvolte existující Firebase projekt
- Jako public directory zadejte: `dist`
- Configure as single-page app: **Yes**
- Automatic builds with GitHub: **No** (nebo Yes pokud chcete CI/CD)

### Deploy
```bash
npm run build
firebase deploy --only hosting
```

### Nastavení Custom Domain (volitelné)
1. V Firebase Console jděte do **Hosting**
2. Klikněte na **Add custom domain**
3. Následujte instrukce pro nastavení DNS

---

## 🌐 Vercel

### Quick Deploy
```bash
npm install -g vercel
vercel
```

### Konfigurace
V `vercel.json`:
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

### Deploy
```bash
vercel --prod
```

---

## 🌊 Netlify

### Quick Deploy
```bash
npm install -g netlify-cli
netlify deploy
```

### Konfigurace
V `netlify.toml`:
```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Deploy
```bash
netlify deploy --prod
```

---

## 🐳 Docker

### Vytvoření Docker Image
```bash
docker build -t mst-ultimate .
```

### Spuštění kontejneru
```bash
docker run -p 8080:80 mst-ultimate
```

### Docker Compose
```yaml
version: '3.8'
services:
  mst-ultimate:
    build: .
    ports:
      - "8080:80"
    environment:
      - NODE_ENV=production
```

Spuštění:
```bash
docker-compose up -d
```

---

## 🖥️ VPS / Vlastní Server

### Nginx Configuration
```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/mst-ultimate/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
    gzip_comp_level 6;

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # SSL (Let's Encrypt)
    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
}
```

### Instalace na server
```bash
# Upload buildu
scp -r dist/* user@your-server:/var/www/mst-ultimate/

# Nebo s rsync
rsync -avz dist/ user@your-server:/var/www/mst-ultimate/
```

---

## 🔒 Zabezpečení

### Environment Variables
Nikdy necommitujte citlivé údaje! Použijte environment variables:

```bash
# .env.production
VITE_FIREBASE_API_KEY=your-api-key
VITE_GEMINI_API_KEY=your-gemini-key
```

### HTTPS
Vždy používejte HTTPS v produkci. Pro Let's Encrypt:
```bash
sudo certbot --nginx -d your-domain.com
```

### Firestore Rules
Zabezpečte Firebase databázi pomocí security rules v `firestore.rules`:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    match /projects/{projectId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
                     get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
  }
}
```

---

## 📊 Monitoring

### Firebase Analytics
```typescript
import { analytics } from './services/firebaseService';
import { logEvent } from 'firebase/analytics';

logEvent(analytics, 'page_view', {
  page_path: window.location.pathname
});
```

### Error Tracking (Sentry)
```bash
npm install @sentry/react
```

```typescript
import * as Sentry from '@sentry/react';

Sentry.init({
  dsn: "your-sentry-dsn",
  integrations: [new Sentry.BrowserTracing()],
  tracesSampleRate: 1.0,
});
```

---

## 🔄 CI/CD

### GitHub Actions
`.github/workflows/deploy.yml`:
```yaml
name: Deploy to Firebase

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Build
        run: npm run build
      
      - name: Deploy to Firebase
        uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: '${{ secrets.GITHUB_TOKEN }}'
          firebaseServiceAccount: '${{ secrets.FIREBASE_SERVICE_ACCOUNT }}'
          channelId: live
          projectId: your-project-id
```

---

## 🧪 Testing Before Deploy

### 1. Local Production Build
```bash
npm run build
npm run preview
```

### 2. Performance Testing
Použijte Lighthouse:
```bash
npm install -g lighthouse
lighthouse http://localhost:4173 --view
```

### 3. PWA Testing
- Otevřete DevTools → Application → Service Workers
- Zkontrolujte Manifest
- Otestujte offline funkčnost

---

## 📱 PWA Considerations

### Service Worker
Ujistěte se, že service worker je správně nakonfigurován:
```javascript
// service-worker.js
const CACHE_NAME = 'mst-ultimate-v1';
const urlsToCache = [
  '/',
  '/index.html',
  '/assets/index.css',
  '/assets/index.js'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => cache.addAll(urlsToCache))
  );
});
```

### Manifest
Zkontrolujte `manifest.json`:
```json
{
  "name": "MST - Martyho Solar Tracker",
  "short_name": "MST",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#020617",
  "theme_color": "#0ea5e9",
  "icons": [
    {
      "src": "/icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

---

## 🐛 Troubleshooting

### Build Failed
```bash
# Clear cache
rm -rf node_modules
rm package-lock.json
npm install
npm run build
```

### Firebase Deploy Errors
```bash
# Relogin
firebase logout
firebase login
firebase use your-project-id
```

### Service Worker Not Updating
```bash
# In browser console
navigator.serviceWorker.getRegistrations().then(function(registrations) {
  for(let registration of registrations) {
    registration.unregister();
  }
});
```

---

## 📞 Support

Pro pomoc s deploymentem:
- Email: martin@mst-solar.cz
- GitHub Issues: https://github.com/martyparty1988/mst-ultimate/issues

---

**Happy Deploying! 🚀**
