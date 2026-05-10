# hv-studentweb
# HV Studentweb - React/Vite Projekt

Detta är ett React-projekt som använder **Vite** som byggverktyg. Projektet är ett exempel på en webbapplikation som kan köras lokalt eller deployas på en server.

---

## Förutsättningar

Innan du kan köra projektet behöver du:

1. **Node.js** installerat (version 18 eller senare rekommenderas).  
   Ladda ner från [https://nodejs.org](https://nodejs.org)

2. **npm** (Node Package Manager) som följer med Node.js.  
   Alternativt kan du använda **yarn** om du föredrar det.

3. Git för att klona repot (valfritt om du redan har koden lokalt).

---

## Installation

1. Klona repot från GitHub (eller navigera till projektmappen om du redan har koden):

```bash
git clone https://github.com/AshaJama-lab/hv-studentweb.git
cd hv-studentweb
Installera beroenden med npm:

bash
Copy code
npm install
Detta laddar ner alla paket som behövs för projektet.

Köra projektet lokalt
När installationen är klar kan du starta utvecklingsservern:

bash
Copy code
npm run dev
Efter några sekunder ser du i terminalen något i stil med:

arduino
Copy code
  VITE v4.x.x  ready in 300 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
Öppna webbläsaren och gå till den lokala adressen (vanligtvis http://localhost:5173/).
Nu ska du se din React-webbsida köras live med hot-reload, vilket betyder att ändringar sparas och uppdateras automatiskt i webbläsaren.

Bygga projekt för produktion
Om du vill skapa en produktionsversion som kan laddas upp på en server:

bash
Copy code
npm run build
Detta genererar en dist/-mapp med färdiga filer som kan hostas.

För att köra den lokalt och testa produktionen kan du använda Vite:s preview:

bash
Copy code
npm run preview
Vanliga kommandon
Kommando	Beskrivning
npm install	Installerar alla projektets beroenden
npm run dev	Startar utvecklingsservern med live-reload
npm run build	Skapar produktionsfärdiga filer
npm run preview	Förhandsgranskar byggda filer lokalt

Tips / Felsökning
Om du får problem med porten är upptagen, ändra port med:

bash
Copy code
npm run dev -- --port=5174
Om npm install misslyckas, kontrollera att du har rätt Node-version och en stabil internetanslutning.

För problem med Git i OneDrive (dubious ownership), se Git safe.directory eller kör:

bash
Copy code
git config --global --add safe.directory "C:/Users/asja0008/OneDrive - Högskolan Väst
