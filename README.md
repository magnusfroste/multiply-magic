# MultiplyMagic

Hur många tal hinner du på 60 sekunder? Välj tabeller, fyll i det som saknas och slå ditt eget rekord.

![MultiplyMagic](public/kort.png)

**Spela:** https://multiply-magic.skolappar.org · **På Skolappar:** [skolappar.org/app/multiply-magic](https://www.skolappar.org/app/multiply-magic) · öppen källkod (MIT)

## Läroplanen

MultiplyMagic följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** De fyra räknesättens egenskaper och samband samt användning i olika situationer. (MA.1-3.1.6)

## Om Skolappar

MultiplyMagic är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. MultiplyMagic körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **60 sekunder per runda**, med nedräkning 3–2–1 innan start. Bakgrunden byter färg när
  tio sekunder återstår.
- **Välja tabeller**: 1–10, alla eller bara de du vill fokusera på.
- **Välja frågetyp**: gissa första talet, andra talet eller produkten (`? × 7 = 42`,
  `6 × ? = 42`, `6 × 7 = ?`) – eller blanda.
- **Fem svarsalternativ** per fråga. Rätt eller fel visas direkt med ljud och en peppande text.
- **Poäng, svit och rekord**: aktuell svit, bästa svit i rundan och ditt högsta resultat.
- **Resultathistorik** som linjediagram över tidigare rundor.
- Ljudet går att stänga av.

## Kom igång

```bash
npm install
npm run dev        # utvecklingsserver
npm run build      # produktionsbygge till dist/
npm run build:dev  # bygge i utvecklingsläge
npm run preview    # förhandsgranska bygget
npm run lint       # eslint
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t multiplymagic .
docker run --rm -p 8080:8080 multiplymagic
```

Servern ligger bakom nginx med `deploy/nginx.conf`.

## Integritet

- Ingen spårning, inga kakor, ingen analys, inget konto, ingen AI, inga nätverksanrop.
- Typsnittet Fredoka ligger i appen (`public/fonts/`). Ljuden skapas i webbläsaren med
  Web Audio.
- Det som sparas ligger i `localStorage`:
  - `matte-kul-scores` – resultathistoriken
  - `matte-kul-high-score` – rekordet
  - `soundMuted` – om ljudet är avstängt

  Rensa webbläsardata så är det borta.

## Struktur

```
src/
  pages/Index.tsx               spelsidan
  hooks/useGameLogic.ts         timer, frågor, poäng, svit, rekord
  lib/gameUtils.ts              svarsalternativ och peppande texter
  lib/scoreStorage.ts           historik och rekord i localStorage
  lib/sounds.ts                 ljudeffekter (Web Audio)
  lib/confetti.ts               konfetti
  components/GameQuestion.tsx   frågan och svarsknapparna
  components/GameHeader.tsx     poäng, tid, svit och inställningar
  components/SettingsContent.tsx välj tabeller och frågetyper
  components/ScoreHistory.tsx   diagram över tidigare rundor
deploy/nginx.conf               nginx-konfiguration för Docker
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
