# Byt sista ljudet

Byt sista ljudet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://sistaljudet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/sistaljudet

> Kotten visar mus och säger ordet. Barnet drar en bricka till ordets slut och hör ett nytt ord växa fram — mur, mun — eller ett som inte är något ord alls. Här ligger ljudet där det hörs svagast: sist i ordet.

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

## Lgr22

- Svenska årskurs 1–3, Läsa och skriva: ”Gemensam och enskild läsning. Sambandet mellan ljud och bokstav. Strategier för att avkoda, förstå och tolka ord, begrepp och texter.” (SV.1-3.1.1)

## About this app

Kotten visar ett ord i bild och säger det: **mus**. Under bilden står ordet med det sista
ljudet i en egen ruta, och i bricklådan ligger brickor med sista ljud. Barnet drar en bricka
till ordets slut och hör ett helt nytt ord bli till: **mus → mur → mun**.

Sista ljudet hörs svagare än det första, så det är nästa steg efter *Vänd på ordet* (första
ljudet). Bara några brickor bildar riktiga ord; `k` + `mu` blir `muk`, och appen säger vänligt
att det inte blev något ord. Ingen förlust, ingen tidspress, inga minuspoäng.

## Familjerna

| stam | ord |
| --- | --- |
| mu- | mus, mur, mun |
| bo- | bok, bom, boj |
| ka- | kaj, kam |

Åtta ord i tre familjer, sedan fest där alla ord kan tryckas på och höras igen.

## Filer

- `index.html` — skal, iPad-metataggar, manifest, og-bild
- `app.js` — allt spel: canvas, ljud (WebAudio), röst, drag och släpp, testkrok `window.__sl`
- `kotten.js` — figuren (KOTTEN.drawAtFeet)
- `ljud/` — 20 färdiga röstfiler från Shipholm + `lines.js` (mening → fil)
- `sw.js` — cache-first, `kotten-sistaljudet-v1`

## AI

Innehållet (ord, bilder, repliker) skrevs av AI när spelet byggdes och ligger färdigt i
`app.js`. Inget skickas till AI när barnet spelar, inget barns data lämnar enheten och barnet
kan inte få ett oväntat svar.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
