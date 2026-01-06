# ⚡ Quick Start Guide - MST Ultimate

Tento návod vás provede rychlým zprovozněním aplikace MST Ultimate.

---

## 🚀 Rychlý Start (5 minut)

### 1. Instalace
```bash
# Klonování repozitáře
git clone https://github.com/martyparty1988/mst-ultimate.git
cd mst-ultimate

# Instalace závislostí
npm install
```

### 2. Konfigurace

#### Firebase (Pro synchronizaci)
Vytvořte soubor `firebaseConfig.json` v root složce:
```json
{
  "apiKey": "AIzaSy...",
  "authDomain": "your-project.firebaseapp.com",
  "databaseURL": "https://your-project.firebaseio.com",
  "projectId": "your-project-id",
  "storageBucket": "your-project.appspot.com",
  "messagingSenderId": "123456789",
  "appId": "1:123456789:web:abc123"
}
```

> 💡 **Tip**: Firebase config získáte v [Firebase Console](https://console.firebase.google.com/) → Project Settings → Your apps

#### Gemini AI (Pro AI funkce)
API klíč nastavíte po prvním spuštění v aplikaci v Nastavení.

> 💡 **Tip**: API klíč získáte na [Google AI Studio](https://aistudio.google.com/app/apikey)

### 3. Spuštění
```bash
npm run dev
```

Aplikace běží na: http://localhost:5173

---

## 📱 První Přihlášení

### Výchozí Admin Účet
- **Username**: `admin`
- **Password**: `admin123`

> ⚠️ **Důležité**: Po prvním přihlášení změňte heslo v Nastavení!

### Vytvoření Pracovníka
1. Přihlaste se jako admin
2. Jděte do **Workers** (Pracovníci)
3. Klikněte na **+ Nový Pracovník**
4. Vyplňte údaje:
   - Jméno
   - Hodinová sazba
   - Ceny za úkoly (stringy, panely, metry)
5. Přiřaďte přihlašovací údaje pro samostatné přihlášení

---

## 🏗️ Vytvoření Prvního Projektu

### Krok 1: Základní Údaje
1. Jděte do **Projects** (Projekty)
2. Klikněte na **+ Nový Projekt**
3. Vyplňte:
   - Název projektu
   - Lokace
   - Popis
   - Datum zahájení
   - Status (Active)

### Krok 2: Nahrání Plánu (volitelné)
- Nahrajte PDF plán projektu
- Plán můžete později otevřít v **Field Plans**
- Můžete na něj kreslit a označovat hotové stoly

### Krok 3: Přiřazení Pracovníků
- Vyberte pracovníky, kteří budou na projektu pracovat
- Každý pracovník uvidí projekt ve svém **My Tasks**

---

## ⏱️ První Záznam Práce

### Hodinová Práce
1. Jděte do **Time Records** (Záznamy práce)
2. Klikněte na **+ Nový Záznam**
3. Vyberte:
   - Pracovník
   - Projekt
   - Typ práce: **Hodinová**
   - Čas od - do
4. Přidejte popis
5. Uložte

### Úkolová Práce (Stringy)
1. **Time Records** → **+ Nový Záznam**
2. Vyberte typ práce: **Úkol**
3. Zadejte:
   - Typ stolu (S/M/L)
   - Počet kusů
4. Aplikace automaticky vypočítá stringy:
   - Small (S) = 1 string
   - Medium (M) = 1.5 stringu
   - Large (L) = 2 stringy
5. Uložte

---

## 🤖 Aktivace AI Asistenta

### 1. Získání API Klíče
1. Jděte na [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Klikněte na **Get API key**
3. Zkopírujte vygenerovaný klíč

### 2. Nastavení v Aplikaci
1. V MST Ultimate jděte do **Settings** (Nastavení)
2. Sekce **AI Konfigurace**
3. Vložte API klíč
4. Klikněte na **Připojit Gemini API**
5. ✅ AI funkce jsou aktivní!

### 3. První Použití AI
- Stiskněte `Ctrl+K` (nebo `Cmd+K` na Mac)
- Objeví se **AICommandBar**
- Zkuste:
  - "Zobraz mi přehled dnešní práce"
  - "Kolik hodin jsem odpracoval tento týden?"
  - "Vytvoř report za minulý měsíc"

---

## 📊 Přehledy a Statistiky

### Dashboard
- Hlavní přehled všech projektů
- Dnešní statistiky
- Rychlé akce

### Statistics
- Detailní grafy výkonu
- Porovnání pracovníků
- Trendy v čase
- Export do Excel/PDF

### Reports
- Měsíční reporty
- Projektové reporty
- Mzdové výkazy
- Custom reporty

---

## 💾 Zálohování

### Automatické Zálohy
- Aplikace automaticky zálohuje každých **30 minut**
- Uloží posledních **10 verzí**
- Ukládá se do IndexedDB

### Manuální Záloha
1. **Settings** → **Backup Manager**
2. Klikněte na **Create Backup**
3. Stáhne se komprimovaný JSON soubor
4. Uložte na bezpečné místo!

### Obnovení ze Zálohy
1. **Settings** → **Backup Manager**
2. Klikněte na **Restore from File**
3. Vyberte záložní soubor
4. Potvrďte obnovení

> ⚠️ **Varování**: Obnovení ze zálohy přepíše všechna aktuální data!

---

## 📱 PWA - Instalace na Mobil

### iOS (iPhone/iPad)
1. Otevřete aplikaci v Safari
2. Klikněte na ikonu **Share** (čtverec se šipkou)
3. Zvolte **Add to Home Screen**
4. Pojmenujte (např. "MST")
5. Klikněte **Add**
6. 🎉 Aplikace je nainstalována jako nativní app!

### Android
1. Otevřete aplikaci v Chrome
2. Klikněte na tři tečky (⋮)
3. Zvolte **Install app** nebo **Add to Home screen**
4. Potvrďte
5. 🎉 Hotovo!

---

## 🔄 Offline Režim

Aplikace funguje **plně offline**:
- ✅ Všechna data uložena lokálně
- ✅ Můžete přidávat záznamy
- ✅ Prohlížet projekty a statistiky
- ✅ Používat většinu funkcí

### Co nefunguje offline:
- ❌ AI funkce (vyžadují internet)
- ❌ Synchronizace s Firebase
- ❌ Nahrávání fotek na cloud

### Synchronizace
- Při připojení k internetu se data **automaticky synchronizují**
- Vidíte notifikaci o synchronizaci
- Všechny změny se nahrají do cloudu

---

## 🎨 Přizpůsobení

### Téma
- **Settings** → **Appearance**
- Zvolte: Light / Dark / Auto
- Auto používá systémové nastavení

### Jazyk
- **Settings** → **Language**
- Zvolte: Čeština / English

### Notifikace
- **Settings** → **Notifications**
- Zapněte/vypněte různé typy notifikací

---

## 🆘 Časté Problémy

### Aplikace se nenačítá
```bash
# Vyčistit cache
Ctrl+Shift+R (nebo Cmd+Shift+R)

# Nebo v konzoli prohlížeče:
localStorage.clear()
location.reload()
```

### Firebase synchronizace nefunguje
1. Zkontrolujte `firebaseConfig.json`
2. Ověřte Firebase projekt v console
3. Zkontrolujte Firestore rules

### AI neodpovídá
1. Zkontrolujte API klíč v Settings
2. Ověřte připojení k internetu
3. Zkontrolujte kvótu na Google AI Studio

### Data se neukládají
1. Zkontrolujte, zda máte dostatek místa
2. IndexedDB může být zablokována
3. Zkuste jiný prohlížeč

---

## 📚 Další Kroky

Teď když máte základy, prozkoumejte:

1. **[Kompletní Dokumentace](./README.md)** - Detailní popis všech funkcí
2. **[Deployment Guide](./DEPLOYMENT.md)** - Nasazení na server
3. **AI Funkce** - Vyzkoušejte všechny AI možnosti
4. **Field Plans** - Práce s PDF plány
5. **Team Chat** - Týmová komunikace

---

## 💡 Tipy pro Efektivní Používání

### 1. Používejte Klávesové Zkratky
- `Ctrl+K` / `Cmd+K` - AI Command Bar
- `Ctrl+/` - Rychlé akce
- `Escape` - Zavřít modály

### 2. Nastavte Denní Rutinu
- Ráno: Check-in v Attendance
- Během dne: Zaznamenávejte práci průběžně
- Večer: Check-out a kontrola záznamů

### 3. Využívejte AI
- Automatické generování reportů
- Analýza fotek z terénu
- Dotazy na statistiky

### 4. Pravidelné Zálohy
- Týdně exportujte zálohu
- Ukládejte na Google Drive / Dropbox
- Mějte vždy aktuální kopii

---

## 🎉 Gratuluji!

Nyní víte, jak používat MST Ultimate! 

Pro další pomoc:
- 📧 Email: martin@mst-solar.cz
- 🐛 Issues: [GitHub](https://github.com/martyparty1988/mst-ultimate/issues)
- 📖 Dokumentace: [README.md](./README.md)

**Happy tracking! ☀️**
