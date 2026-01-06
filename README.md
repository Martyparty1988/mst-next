# ☀️ MST - Martyho Solar Tracker - Ultimate Edition

**MST Ultimate** je nejpokročilejší progresivní webová aplikace (PWA) pro efektivní správu výstavby solárních parků. Kombinuje nejlepší funkce ze všech předchozích verzí s přidáním AI asistenta a dalšími vylepšeními.

![App Screenshot](https://image.pollinations.ai/prompt/dashboard%20ui%20design%20solar%20panel%20management%20system%20dark%20mode%20neon%20glassmorphism?width=1280&height=720&nologo=true)

---

## 🌟 Klíčové Funkce

### 🤖 AI Asistent (Powered by Gemini 2.0 & 3.0)
- **AICommandBar**: Globální AI příkazová lišta dostupná všude v aplikaci
- **Multimodální vstup**: Analýza fotografií ze stavby, OCR štítků
- **Hlasové příkazy**: "Zapiš 8 hodin Martinovi na Zarasai"
- **Insight Engine**: Dotazování nad databází v přirozeném jazyce
- **ImageAnalyzer**: Analýza kvality instalace z fotek
- **ImageGenerator**: Vizualizace solárních parků pomocí AI
- **AIInsights**: Inteligentní statistiky a doporučení

### 🏗️ Projekty & Plány
- **Interaktivní mapy**: Vizualizace projektů s barevným odlišením stavů stolů
- **PDF Plány**: Nahrávání a prohlížení PDF plánů s Canvas renderingem
- **Field Plans**: Kompletní správa terénních plánů s anotacemi
- **Marker System**: Označování stolů v terénu, podpora pro závady
- **Google Sheets Integration**: Synchronizace dat s Google tabulkami

### 💼 Práce & Mzdy
- **Dva režimy vykazování**:
  1. **Hodinová sazba**: Klasické sledování času (Start/Stop)
  2. **Úkolová mzda (Stringy)**: Automatický výpočet stringů podle typu stolu (S/M/L = 1/1.5/2)
- **Pokročilé mzdy**: Přehledný mzdový list oddělující hodinovou mzdu od úkolové
- **Payroll**: Kompletní systém výplat s exporty
- **My Tasks**: Osobní přehled úkolů pro každého pracovníka
- **Time Records**: Detailní záznamy odpracované doby

### 📱 Mobile-First & PWA
- **Responzivní design**: Optimalizováno pro iPhone a Android
- **Touch-friendly**: Větší ovládací prvky, gesta pro kontextové menu
- **Offline režim**: Plná funkčnost bez internetu díky IndexedDB
- **PWA Install**: Možnost instalace jako nativní aplikace

### 👥 Správa Týmu
- **Profily pracovníků**: Barevné kódování, přiřazení rolí (Admin/User)
- **Docházka**: Sledování příchodů a odchodů
- **Statistiky**: Grafy výkonnosti jednotlivců i celého projektu
- **Worker Detail**: Detailní přehled práce každého pracovníka
- **Attendance Tracking**: Kompletní evidence docházky

### 💬 Komunikace
- **Team Chat**: Real-time chat s podporou reakcí emoji
- **Daily Reports**: Denní reporty pro manažery
- **Notification System**: Push notifikace pro důležité události

### 🛠️ Nástroje & Vybavení
- **Tool Manager**: Správa nářadí a vybavení
- **Inventory Tracking**: Sledování zásob
- **Tool Assignment**: Přiřazování nástrojů pracovníkům

### 💾 Data & Cloud
- **Hybridní úložiště**: 
  - Lokální: IndexedDB (Dexie.js) pro rychlost a offline režim
  - Cloud: Firebase Realtime Database pro týmovou synchronizaci
- **Smart Backup**: Automatické i manuální zálohy s LZ compression
- **Data Import**: Import z Excel/CSV/JSON s AI mapováním sloupců
- **Export Reports**: Export dat do různých formátů

### 📊 Reporty & Statistiky
- **Dashboard**: Přehledný dashboard s klíčovými metrikami
- **Statistics**: Detailní statistiky výkonu a nákladů
- **Reports**: Generování reportů pro management
- **Charts**: Interaktivní grafy pomocí Recharts

---

## 🛠️ Technický Stack

| Kategorie | Technologie | Účel |
|-----------|-------------|------|
| **Frontend** | React 18, TypeScript | UI logika a moderní komponenty |
| **Build** | Vite | Rychlý bundler a vývojové prostředí |
| **Routing** | React Router v6 | SPA navigace |
| **Local Data** | Dexie.js (IndexedDB) | Lokální offline-first databáze |
| **Sync/Auth** | Firebase (Auth + Database) | Přihlašování a real-time synchronizace |
| **AI** | Google GenAI SDK (Gemini 2.0/3.0) | AI asistent a analýzy |
| **Styling** | Tailwind CSS | Utility-first CSS, Custom Glassmorphism |
| **Vizualizace** | Recharts | Grafy mezd a výkonu |
| **PDF** | PDF.js | Renderování stavebních plánů |
| **Utils** | LZ-string, XLSX, PapaParse | Komprese, Import/Export |
| **Icons** | Lucide React | Moderní SVG ikony |
| **PWA** | Vite PWA Plugin | Progressive Web App funkce |

### 📂 Struktura Projektu

```bash
src/
├── components/       # UI Komponenty
│   ├── icons/        # SVG Ikony
│   ├── features/     # Komplexní funkční bloky
│   └── ui/           # Základní UI komponenty
├── contexts/         # React Context
│   ├── AuthContext.tsx
│   ├── AIContext.tsx
│   ├── BackupContext.tsx
│   └── ToastContext.tsx
├── services/         # Business logika
│   ├── db.ts         # Dexie databázové schéma
│   ├── firebaseService.ts # Firebase integrace
│   └── backupService.ts   # Logika zálohování
├── hooks/            # Custom React hooks
├── i18n/             # Překlady (CS/EN)
├── types/            # TypeScript definice
├── utils/            # Utility funkce
└── App.tsx           # Hlavní routování a Layout
```

---

## 🚀 Instalace a Spuštění

### Požadavky
- Node.js (v18 nebo vyšší)
- npm nebo yarn
- Google Gemini API klíč (pro AI funkce)
- Firebase projekt (pro synchronizaci)

### Instalace

1. **Naklonovat repozitář:**
   ```bash
   git clone https://github.com/martyparty1988/mst-ultimate.git
   cd mst-ultimate
   ```

2. **Instalace závislostí:**
   ```bash
   npm install
   ```

3. **Nastavení Firebase:**
   - Vytvořte `firebaseConfig.json` s vašimi Firebase údaji:
   ```json
   {
     "apiKey": "your-api-key",
     "authDomain": "your-auth-domain",
     "databaseURL": "your-database-url",
     "projectId": "your-project-id",
     "storageBucket": "your-storage-bucket",
     "messagingSenderId": "your-sender-id",
     "appId": "your-app-id"
   }
   ```

4. **Spuštění (Dev):**
   ```bash
   npm run dev
   ```

5. **Build (Prod):**
   ```bash
   npm run build
   ```

6. **Preview buildu:**
   ```bash
   npm run preview
   ```

---

## 💡 Návody k použití

### Aktivace AI funkcí
1. Jděte do **Nastavení**
2. V sekci "AI Konfigurace" vložte váš Gemini API klíč
3. Klikněte na **Připojit Gemini API**
4. Nyní máte přístup ke všem AI funkcím

### Použití AICommandBar
- Stiskněte `Ctrl+K` (nebo `Cmd+K` na Mac) kdekoli v aplikaci
- Zadejte příkaz v přirozeném jazyce, např.:
  - "Zapiš 8 hodin Martinovi na projekt Zarasai"
  - "Kolik jsem odpracoval tento týden?"
  - "Analýzuj tuto fotku" (s přiložením obrázku)
  - "Vygeneruj report za minulý měsíc"

### Nahlášení závady
1. Otevřete **Field Plans**
2. Dlouze stiskněte na konkrétní stůl
3. Zvolte **"Nahlásit závadu"**
4. Vyplňte poznámku a potvrďte

### Zápis úkolové práce
1. Jděte do **My Tasks** nebo **Time Records**
2. Klikněte na **"Přidat záznam"**
3. Přepněte typ práce na **"Úkol"**
4. Vyberte projekt a typy stolů
5. Aplikace automaticky spočítá stringy

### Práce s PDF plány
1. Vytvořte projekt a nahrajte PDF
2. Otevřete **Field Plans**
3. Použijte nástroje pro anotace a markery
4. Markery se automaticky přiřadí pracovníkům

### Zálohování dat
- **Automaticky**: Aplikace tvoří zálohu každých 30 minut
- **Manuálně**: Nastavení -> Správce záloh -> "Vytvořit zálohu"
- Stažený soubor obsahuje komprimovaná data celé databáze

---

## 🎯 Hlavní Rozdíly Oproti Předchozím Verzím

### Co je nové v Ultimate Edition:
- ✨ **AI Asistent**: Kompletní integrace Gemini AI
- 🎨 **Unified UI**: Jednotný design system
- 🔄 **Lepší synchronizace**: Optimalizovaný Firebase sync
- 📱 **PWA Improvements**: Vylepšené PWA funkce
- 🛠️ **Tool Management**: Nový systém správy nástrojů
- 💬 **Team Chat**: Real-time komunikace
- 📊 **Advanced Analytics**: Pokročilé analýzy s AI insights
- 🌐 **Multi-language**: Podpora češtiny a angličtiny
- 🔒 **Enhanced Security**: Vylepšené zabezpečení
- 📱 **Better Mobile**: Optimalizované pro mobily

---

## ⚙️ Konfigurace

### Nastavení AI
```typescript
// V Settings můžete konfigurovat:
- Gemini API klíč
- Model preference (Flash vs Pro)
- AI funkce (zapnout/vypnout)
```

### Nastavení Firebase
```typescript
// firebaseConfig.json
{
  "apiKey": "...",
  "authDomain": "...",
  "databaseURL": "...",
  "projectId": "...",
  "storageBucket": "...",
  "messagingSenderId": "...",
  "appId": "..."
}
```

### Nastavení Backup
```typescript
// V BackupContext můžete změnit:
- Frekvenci automatických záloh
- Počet uchovávaných verzí
- Kompresi (zapnuto/vypnuto)
```

---

## 🐛 Troubleshooting

**Aplikace se nenačítá**
- Vyčistěte cache prohlížeče
- Odregistrujte Service Worker
- Zkontrolujte konzoli pro chyby

**AI neodpovídá**
- Zkontrolujte připojení k internetu
- Ověřte platnost API klíče
- Zkuste jiný model (Flash místo Pro)

**Firebase synchronizace nefunguje**
- Zkontrolujte Firebase konfiguraci
- Ověřte Firestore pravidla
- Zkontrolujte síťové připojení

**Problém s importem dat**
- Ujistěte se, že první řádek obsahuje záhlaví
- Data nesmí obsahovat sloučené buňky
- Zkontrolujte formát dat

---

## 📄 Licence

Proprietary software - Created by Martin
© 2024 Martyho Solar Tracker - All rights reserved

---

## 🤝 Podpora

Pro technickou podporu nebo dotazy:
- Email: martin@mst-solar.cz
- GitHub Issues: https://github.com/martyparty1988/mst-ultimate/issues

---

## 🎉 Poděkování

Děkujeme všem, kteří přispěli k vývoji této aplikace a poskytli cennou zpětnou vazbu.

**Vytvořeno s ❤️ pro efektivnější správu solárních projektů**
