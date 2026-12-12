# Kotten och vågen

Kotten och vågen is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kottenvagen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kottenvagen

> Peka på siffran som gör att vågen väger jämnt. Likhetstecknets betydelse, åk 1–3.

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

## About this app

Peka på siffran som gör att vågen väger jämnt. Likhetstecknets betydelse, åk 1–3.

![Kotten och vågen](public/kort.png)

**Spela:** https://kottenvagen.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenvagen](https://www.skolappar.org/app/kottenvagen) · öppen källkod (MIT)

## Om appen

Kotten och vågen är ett matematikspel om likhetstecknet för åk 1–3. En balansvåg står mitt på skärmen med två skålar, och ovanför står samma likhet med siffror: till exempel 4 + 4 = 2 + ?. På ena skålen ligger nötterna för den sidan, på den andra de nötter som redan finns där, och under skålen som saknar nötter står en streckad guldruta med ett frågetecken. Vågen tippar redan innan barnet svarar, så det syns vilken sida som väger för lite.

Tre stora sifferknappar längst ned (med lika många prickar under siffran) är det enda barnet behöver träffa. När barnet pekar faller nötterna i skålen och vågen svänger. Stämmer likheten stannar bommen vågrät, rutan fylls med talet och Kotten säger hela likheten på svenska: ”fyra plus fyra är lika med två plus sex. Båda sidor är åtta. Nu väger det lika!” Är det fel tippar vågen synligt, en röst säger ”för många nötter, prova igen” och nötterna plockas tillbaka – inget går förlorat, och barnet får en ny chans på samma uppgift.

Svårighetsgraden flyttar tomrummet i små steg: först hela antalet på ena sidan (9 = 4 + ?), sedan summa på båda sidor (4 + 3 = 2 + ?), och sist tomrummet först (? + 2 = 8) eller en helt tom höger sida (3 + 2 = ?). Svaret står aldrig redan på tavlan, så det går inte att skriva av – barnet måste räkna. En runda är åtta uppgifter och tar ungefär 3–5 minuter. Prickar och stjärnor visar hur det går, och resultatrutan säger hur många av åtta som blev rätt.

Vågen, nötterna och Kotten är ritade i koden – inga bildfiler och inga anrop till andra webbplatser. Frågan läses upp på svenska (webbläsarens talsyntes), så barnet behöver inte kunna läsa. Högtalarknappen läser om frågan och ljudknappen stänger av både tal och ljud. Gratis, ingen inloggning, inga annonser, inga länkar ut.

## Läroplanen

Kotten och vågen följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Algebra:** Matematiska likheter och likhetstecknets betydelse. (MA.1-3.2.1)

## Om Skolappar

Kotten och vågen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och vågen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.mjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
