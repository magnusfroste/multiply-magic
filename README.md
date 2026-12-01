# MultiplyMagic

Gångertabellerna på tid för barn som tränar multiplikation. Barnet svarar på så många
multiplikationsfrågor det hinner på 60 sekunder, väljer vilka tabeller det vill träna och
försöker slå sitt eget rekord.

**Spela:** https://gangertabellen.skolappar.org · En del av [Skolappar](https://www.skolappar.org) – pedagogiska appar av föräldrar · öppen källkod (MIT)

![MultiplyMagic](public/kort.png)

Körs fristående.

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

## Licens

MIT – se [LICENSE](LICENSE).

## Play it

**https://multiply-magic.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/2ec0d482-559a-4860-aa48-5d3dbc99a1e5

> Hur många tal hinner du på 60 sekunder? Välj tabeller, fyll i det som saknas och slå ditt eget rekord.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
