# Kotten och vågen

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
